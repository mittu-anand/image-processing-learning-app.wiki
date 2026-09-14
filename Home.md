"""
Two jobs:
 1. Reconstruct visual "lines" from word bounding boxes (grouping by y-band,
    then sorting by x within the band) -- this is what fixes the reading-
    order garbling problem seen in the real AQA paper, e.g. the sidebar
    "Do not write / outside the / box" text interleaving into question 6's
    body text when read as a raw text stream. Grouping by actual y-position
    keeps each visual line intact regardless of PDF stream order.
 2. Detect boilerplate lines (headers/footers/paper codes) that repeat
    across most pages, so they can be excluded before question-boundary
    segmentation runs. Frequency-based detection is cross-checked against
    an allowlist so real repeating content (e.g. "[2 marks]", "Answer")
    is never accidentally stripped.
"""

import re
from collections import Counter
from dataclasses import dataclass

from app.pdf_loader import Word

LINE_Y_TOLERANCE_PX = 6        # words within this many px of vertical center are candidates for the same line
COLUMN_GAP_MULTIPLIER = 4.0    # a gap is a column break if it exceeds this multiple of the
                               # page's own median intra-line word gap. Adaptive rather than a
                               # fixed page-width ratio, so it scales correctly with whatever
                               # font size / DPI the specific PDF uses -- a fixed ratio proved
                               # miscalibrated in testing (real sidebar-to-body gaps are often
                               # small in absolute terms, just consistently larger than normal
                               # word spacing).
COLUMN_GAP_MIN_PX = 20.0       # absolute floor, in case a page has too few words to get a
                               # stable median (avoids a near-zero threshold on sparse pages)


@dataclass
class Line:
    text: str
    x0: float
    y0: float
    x1: float
    y1: float
    words: list  # list[Word]


def reconstruct_lines(words: list, page_width_px: float) -> list:
    """Groups words into visual lines by y-position, not PDF stream order --
    but also splits a y-band into separate lines wherever there's a large
    x-gap, so a sidebar column (e.g. AQA's "Do not write outside the box"
    running down the right margin) never gets merged into the main
    question-body column just because they share a y-range."""
    if not words:
        return []

    sorted_words = sorted(words, key=lambda w: (round(w.y0 / LINE_Y_TOLERANCE_PX), w.x0))

    bands = []
    current_band = []
    current_y_center = None

    for w in sorted_words:
        y_center = (w.y0 + w.y1) / 2
        if current_y_center is None or abs(y_center - current_y_center) <= LINE_Y_TOLERANCE_PX:
            current_band.append(w)
            current_y_center = (
                y_center if current_y_center is None
                else (current_y_center + y_center) / 2
            )
        else:
            bands.append(current_band)
            current_band = [w]
            current_y_center = y_center

    if current_band:
        bands.append(current_band)

    column_gap_px = _adaptive_column_gap_threshold(bands)
    lines = []
    for band in bands:
        for column_group in _split_by_column_gap(band, column_gap_px):
            lines.append(_band_to_line(column_group))

    return lines


def _adaptive_column_gap_threshold(bands: list) -> float:
    """Computes the median normal intra-line word gap across the whole page,
    then sets the column-break threshold as a multiple of it. This adapts
    automatically to the PDF's actual font size / DPI, rather than assuming
    a fixed page-width ratio (which proved wrong in testing -- a sidebar
    column can sit only ~90px from the body text in absolute terms, which
    is small relative to page width but still clearly larger than the
    ~5-15px gaps between ordinary words on the same line)."""
    gaps = []
    for band in bands:
        band_sorted = sorted(band, key=lambda w: w.x0)
        for prev, cur in zip(band_sorted, band_sorted[1:]):
            gap = cur.x0 - prev.x1
            if gap > 0:
                gaps.append(gap)

    if not gaps:
        return COLUMN_GAP_MIN_PX

    gaps.sort()
    median_gap = gaps[len(gaps) // 2]
    return max(median_gap * COLUMN_GAP_MULTIPLIER, COLUMN_GAP_MIN_PX)


def _split_by_column_gap(band: list, column_gap_px: float) -> list:
    """Splits a same-y-band word group into separate column groups wherever
    the horizontal gap between consecutive words is unusually large."""
    band_sorted = sorted(band, key=lambda w: w.x0)
    groups = [[band_sorted[0]]]
    for prev, cur in zip(band_sorted, band_sorted[1:]):
        gap = cur.x0 - prev.x1
        if gap > column_gap_px:
            groups.append([cur])
        else:
            groups[-1].append(cur)
    return groups


def _band_to_line(band: list) -> Line:
    band_sorted = sorted(band, key=lambda w: w.x0)
    text = " ".join(w.text for w in band_sorted)
    return Line(
        text=text,
        x0=min(w.x0 for w in band_sorted),
        y0=min(w.y0 for w in band_sorted),
        x1=max(w.x1 for w in band_sorted),
        y1=max(w.y1 for w in band_sorted),
        words=band_sorted,
    )


MIN_PAGES_FOR_FREQUENCY_DETECTION = 3
# Below this page count, frequency-based stripping is unreliable -- with
# e.g. a single page, any unique line trivially appears on "100% of pages"
# and would otherwise be wrongly stripped as boilerplate. Only the
# known-pattern regexes are applied in that regime; frequency detection
# is skipped entirely rather than producing false positives.


def detect_boilerplate(
    pages_lines: list,          # list[list[Line]], one list per page
    known_patterns: list,
    allowlist_patterns: list,
    min_page_ratio: float,
) -> set:
    """Returns the set of exact line-text strings to treat as boilerplate."""
    num_pages = len(pages_lines)
    known_re = [re.compile(p) for p in known_patterns]
    allow_re = [re.compile(p) for p in allowlist_patterns]
    use_frequency_detection = num_pages >= MIN_PAGES_FOR_FREQUENCY_DETECTION

    def is_allowlisted(text: str) -> bool:
        return any(r.search(text) for r in allow_re)

    def matches_known(text: str) -> bool:
        return any(r.search(text) for r in known_re)

    counter = Counter()
    for lines in pages_lines:
        seen_this_page = set()
        for line in lines:
            norm = line.text.strip()
            if norm and norm not in seen_this_page:
                counter[norm] += 1
                seen_this_page.add(norm)

    boilerplate = set()
    for text, count in counter.items():
        if is_allowlisted(text):
            continue
        if matches_known(text):
            boilerplate.add(text)
            continue
        if use_frequency_detection and (count / num_pages) >= min_page_ratio:
            boilerplate.add(text)

    return boilerplate
--------------------------------------
"""
Crops each detected QuestionRegion out of its page's rasterized image.
Padding is applied outward and clamped to page bounds -- a small, deliberate
safety margin (see design doc Section 3.3) since even well-detected text
boundaries can clip a character's ascender/descender or an adjoining
diagram if cropped exactly at the text bbox.
"""

import os

from PIL import Image


def crop_region(page_image: Image.Image, region, padding_px: int) -> Image.Image:
    x0 = max(0, region.x0 - padding_px)
    y0 = max(0, region.y0 - padding_px)
    x1 = min(page_image.width, region.x1 + padding_px)
    y1 = min(page_image.height, region.y1 + padding_px)
    return page_image.crop((x0, y0, x1, y1))


def region_filename(region) -> str:
    part = f"{region.sub_part}" if region.sub_part else ""
    return f"q{region.question_number}{part}_p{region.page_number}.png"


def save_crops(pages, regions, output_dir: str, padding_px: int) -> list:
    """Returns a list of dicts describing each saved crop (for the manifest)."""
    crops_dir = os.path.join(output_dir, "crops")
    os.makedirs(crops_dir, exist_ok=True)

    page_image_by_number = {p.page_number: p.image for p in pages}
    saved = []

    for region in regions:
        page_image = page_image_by_number[region.page_number]
        cropped = crop_region(page_image, region, padding_px)
        filename = region_filename(region)
        path = os.path.join(crops_dir, filename)
        cropped.save(path, "PNG")
        saved.append(
            {
                "region": region,
                "filename": filename,
                "relative_path": os.path.join("crops", filename),
                "crop_width_px": cropped.width,
                "crop_height_px": cropped.height,
            }
        )

    return saved
---------------------------------------------------------

"""
Draws detected region boxes onto a copy of each page image, color-coded by
confidence, and saves them to output_dir/debug_overlays/. This is the single
most useful artifact for a human reviewing whether the parser got a paper
right before trusting its output -- much faster to eyeball 28 annotated
page images than to cross-reference JSON coordinates by hand.

Color scale: green (>=0.9 confidence) -> amber (0.7-0.9) -> red (<0.7).
"""

import os

from PIL import ImageDraw, ImageFont


def _color_for_confidence(confidence: float):
    if confidence >= 0.9:
        return (0, 170, 0)
    if confidence >= 0.7:
        return (230, 150, 0)
    return (210, 0, 0)


def save_debug_overlays(pages, regions, output_dir: str):
    overlays_dir = os.path.join(output_dir, "debug_overlays")
    os.makedirs(overlays_dir, exist_ok=True)

    regions_by_page = {}
    for r in regions:
        regions_by_page.setdefault(r.page_number, []).append(r)

    try:
        font = ImageFont.load_default()
    except Exception:
        font = None

    for page in pages:
        img = page.image.copy()
        draw = ImageDraw.Draw(img)
        for r in regions_by_page.get(page.page_number, []):
            color = _color_for_confidence(r.confidence)
            draw.rectangle([r.x0, r.y0, r.x1, r.y1], outline=color, width=3)
            label = f"Q{r.question_number}{r.sub_part} ({r.confidence:.2f}) {r.detection_method}"
            draw.text((r.x0 + 4, max(0, r.y0 - 14)), label, fill=color, font=font)

        out_path = os.path.join(overlays_dir, f"page_{page.page_number:02d}.png")
        img.save(out_path, "PNG")

--------------------------------------------------------------------------------

import logging
import os
import uuid

import click
import yaml

from app.boilerplate import detect_boilerplate, reconstruct_lines
from app.cropper import save_crops
from app.debug_overlay import save_debug_overlays
from app.manifest import build_manifest, write_manifest
from app.mapper import build_paired_manifest
from app.ms_parser import parse_mark_scheme
from app.pdf_loader import load_pdf
from app.segmenter import segment_pages

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logger = logging.getLogger("qp-parser")


@click.group()
def cli():
    pass


@cli.command()
@click.option("--input", "input_path", required=True, type=click.Path(exists=True),
              help="Path to the source PDF (mount into the container, e.g. /input/paper.pdf)")
@click.option("--output", "output_dir", required=True, type=click.Path(),
              help="Directory to write manifest.json, crops/, and debug_overlays/ (e.g. /output)")
@click.option("--config", "config_path", default="sample_config.yaml", type=click.Path(exists=True),
              help="YAML config with regex patterns and thresholds")
@click.option("--ingestion-id", default=None, help="Override the generated ingestion_id")
@click.option("--debug-overlays/--no-debug-overlays", default=True,
              help="Save annotated page images showing detected regions (recommended for QA)")
def parse(input_path, output_dir, config_path, ingestion_id, debug_overlays):
    """Parse an externally-sourced question paper PDF into a proposed
    layout manifest + cropped question images, per MM-LLD-IMAGE-PIPELINE-001
    Flow C (External Structured PDF Ingestion)."""
    with open(config_path, "r") as f:
        config = yaml.safe_load(f)

    os.makedirs(output_dir, exist_ok=True)
    ingestion_id = ingestion_id or f"ING-{uuid.uuid4().hex[:8].upper()}"

    logger.info("Loading PDF: %s", input_path)
    pages = load_pdf(input_path, render_dpi=config["render_dpi"])
    logger.info("Loaded %d pages", len(pages))

    for p in pages:
        logger.info(
            "  page %2d: %-18s %4d words  (%dx%d px)",
            p.page_number, p.extraction_method, len(p.words), p.page_width_px, p.page_height_px,
        )

    logger.info("Reconstructing visual lines (y-band grouping + column-gap splitting)...")
    pages_lines_raw = [reconstruct_lines(p.words, p.page_width_px) for p in pages]

    logger.info("Detecting boilerplate (headers/footers/paper codes)...")
    boilerplate = detect_boilerplate(
        pages_lines_raw,
        known_patterns=config["known_boilerplate_patterns"],
        allowlist_patterns=config["boilerplate_allowlist_patterns"],
        min_page_ratio=config["boilerplate_min_page_ratio"],
    )
    logger.info("Boilerplate lines excluded (%d): %s", len(boilerplate), sorted(boilerplate))

    pages_lines_filtered = [
        sorted([l for l in lines if l.text.strip() not in boilerplate], key=lambda l: l.y0)
        for lines in pages_lines_raw
    ]

    logger.info("Segmenting questions...")
    page_dims = [(p.page_width_px, p.page_height_px) for p in pages]
    regions = segment_pages(pages_lines_filtered, page_dims, config)
    logger.info("Detected %d question regions", len(regions))
    for r in regions:
        logger.info(
            "  Q%s%s (p%d) conf=%.2f method=%s marks=%s",
            r.question_number, f"({r.sub_part})" if r.sub_part else "",
            r.page_number, r.confidence, r.detection_method, r.marks_available,
        )

    logger.info("Cropping regions...")
    saved_crops = save_crops(pages, regions, output_dir, padding_px=config["crop_padding_px"])

    if debug_overlays:
        logger.info("Saving debug overlays for visual QA...")
        save_debug_overlays(pages, regions, output_dir)

    logger.info("Building manifest...")
    manifest = build_manifest(input_path, ingestion_id, pages, boilerplate, saved_crops, config)
    manifest_path = write_manifest(manifest, output_dir)

    low_confidence = [r for r in regions if r.confidence < 0.85]
    logger.info("=" * 60)
    logger.info("Done. Manifest: %s", manifest_path)
    logger.info("Crops: %s", os.path.join(output_dir, "crops"))
    if debug_overlays:
        logger.info("Debug overlays: %s", os.path.join(output_dir, "debug_overlays"))
    logger.info(
        "%d / %d regions below 0.85 confidence -- review these first in the admin UI.",
        len(low_confidence), len(regions),
    )
    logger.info("requires_admin_review: True (this manifest is a PROPOSAL, not a committed layout)")


@cli.command("parse-pair")
@click.option("--question-paper", "qp_path", required=True, type=click.Path(exists=True),
              help="Path to the question paper PDF")
@click.option("--mark-scheme", "ms_path", required=True, type=click.Path(exists=True),
              help="Path to the mark scheme PDF")
@click.option("--output", "output_dir", required=True, type=click.Path(),
              help="Directory to write all output (manifest, crops, paired_manifest)")
@click.option("--config", "config_path", default="sample_config.yaml", type=click.Path(exists=True),
              help="YAML config with regex patterns and thresholds")
@click.option("--ingestion-id", default=None, help="Override the generated ingestion_id")
@click.option("--debug-overlays/--no-debug-overlays", default=True,
              help="Save annotated page images showing detected regions")
def parse_pair(qp_path, ms_path, output_dir, config_path, ingestion_id, debug_overlays):
    """Parse a question paper AND its mark scheme, then produce a paired
    manifest mapping each cropped question to its marking criteria."""
    import json

    with open(config_path, "r") as f:
        config = yaml.safe_load(f)

    os.makedirs(output_dir, exist_ok=True)
    ingestion_id = ingestion_id or f"ING-{uuid.uuid4().hex[:8].upper()}"

    # --- Step 1: Parse the question paper (same as `parse` command) ---
    logger.info("=" * 60)
    logger.info("STEP 1: Parsing question paper...")
    logger.info("=" * 60)

    pages = load_pdf(qp_path, render_dpi=config["render_dpi"])
    logger.info("Loaded %d pages from question paper", len(pages))

    pages_lines_raw = [reconstruct_lines(p.words, p.page_width_px) for p in pages]

    boilerplate = detect_boilerplate(
        pages_lines_raw,
        known_patterns=config["known_boilerplate_patterns"],
        allowlist_patterns=config["boilerplate_allowlist_patterns"],
        min_page_ratio=config["boilerplate_min_page_ratio"],
    )
    logger.info("Boilerplate lines excluded (%d)", len(boilerplate))

    pages_lines_filtered = [
        sorted([l for l in lines if l.text.strip() not in boilerplate], key=lambda l: l.y0)
        for lines in pages_lines_raw
    ]

    page_dims = [(p.page_width_px, p.page_height_px) for p in pages]
    regions = segment_pages(pages_lines_filtered, page_dims, config)
    logger.info("Detected %d question regions", len(regions))

    saved_crops = save_crops(pages, regions, output_dir, padding_px=config["crop_padding_px"])

    if debug_overlays:
        save_debug_overlays(pages, regions, output_dir)

    manifest = build_manifest(qp_path, ingestion_id, pages, boilerplate, saved_crops, config)
    write_manifest(manifest, output_dir)

    # --- Step 2: Parse the mark scheme ---
    logger.info("=" * 60)
    logger.info("STEP 2: Parsing mark scheme...")
    logger.info("=" * 60)

    ms_entries = parse_mark_scheme(ms_path, render_dpi=200, output_dir=output_dir)
    logger.info("Extracted %d mark scheme entries", len(ms_entries))

    # --- Step 3: Build the paired manifest ---
    logger.info("=" * 60)
    logger.info("STEP 3: Building paired manifest (question <-> answer mapping)...")
    logger.info("=" * 60)

    paired_manifest = build_paired_manifest(manifest, ms_entries, output_dir, qp_path=qp_path, ms_path=ms_path)

    # Log per-question pairing details
    for q in paired_manifest.get("questions", []):
        qm = q.get("question_metadata", {})
        am = q.get("answer_metadata", {})
        logger.info(
            "  PAIRED %s | match=%s | QP crops=%s | MS crop=%s | answer='%s' | marks=%s",
            q["label"],
            q["match_quality"],
            qm.get("crop_paths", []),
            am.get("crop_path", ""),
            (am.get("text", "") or "")[:40],
            am.get("mark_codes", []),
        )

    # Summary
    stats = paired_manifest.get("match_stats", {})
    logger.info("=" * 60)
    logger.info("DONE. Paired manifest written.")
    logger.info("  Source Paper ID: %s", paired_manifest.get("source_paper_id", ""))
    logger.info("  Total questions: %d", paired_manifest.get("total_questions", 0))
    logger.info("  Exact matches: %d", stats.get("exact", 0))
    logger.info("  Number-only matches: %d", stats.get("number_only", 0))
    logger.info("  Unmatched questions (no MS entry): %d", stats.get("unmatched_question", 0))
    logger.info("  Unmatched answers (no QP region): %d", stats.get("unmatched_answer", 0))
    logger.info("Output: %s", output_dir)


if __name__ == "__main__":
    cli()

---------------------------------------------------------------------
"""
Builds the "proposed manifest" JSON -- matching the external_import schema
(pre-admin-confirmation) from MM-LLD-IMAGE-PIPELINE-001. This is deliberately
NOT the same trust level as a native MistakeMap-generated manifest: every
region carries ingestion_confidence and confirmed_by_admin: false, and the
whole document is flagged requires_admin_review: true, because boundary
detection here is inference, not lookup (see design doc Section 1).
"""

import hashlib
import json
import os
from datetime import datetime, timezone


def build_manifest(
    pdf_path: str,
    ingestion_id: str,
    pages,
    boilerplate_lines: set,
    saved_crops: list,
    config: dict,
) -> dict:
    with open(pdf_path, "rb") as f:
        file_hash = hashlib.sha256(f.read()).hexdigest()

    pages_by_number = {}
    for saved in saved_crops:
        region = saved["region"]
        pages_by_number.setdefault(region.page_number, []).append((region, saved))

    manifest_pages = []
    for page in pages:
        page_regions = pages_by_number.get(page.page_number, [])
        regions_json = []
        expected_numbers = []

        for region, saved in sorted(
            page_regions, key=lambda rs: (rs[0].question_number, rs[0].sub_part, rs[0].y0)
        ):
            qnum_label = f"{region.question_number}{region.sub_part}" if region.sub_part else str(region.question_number)
            expected_numbers.append(qnum_label)
            regions_json.append(
                {
                    "region_id": f"ext_q{qnum_label}_p{region.page_number}",
                    "question_number_guess": qnum_label,
                    "region_type": "question_body",
                    "bounding_box": {
                        "x": round(region.x0, 1),
                        "y": round(region.y0, 1),
                        "width": round(region.x1 - region.x0, 1),
                        "height": round(region.y1 - region.y0, 1),
                    },
                    "marks_available_guess": region.marks_available,
                    "boundary_detection_method": region.detection_method,
                    "ingestion_confidence": round(region.confidence, 2),
                    "confirmed_by_admin": False,
                    "m_code_refs": [],
                    "crop_relative_path": saved["relative_path"],
                    "notes": region.notes,
                }
            )

        manifest_pages.append(
            {
                "page_number": page.page_number,
                "page_role_guess": "question_content" if regions_json else "unclassified",
                "extraction_method": page.extraction_method,
                "page_width_px": page.page_width_px,
                "page_height_px": page.page_height_px,
                "expected_question_numbers": expected_numbers,
                "regions": regions_json,
            }
        )

    manifest = {
        "manifest_version": "1.0",
        "source": "external_import",
        "original_filename": os.path.basename(pdf_path),
        "source_file_sha256": file_hash,
        "document_kind": "question_paper",
        "ingestion_id": ingestion_id,
        "exam_id": None,
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "render_dpi": config["render_dpi"],
        "coordinate_origin": "top_left",
        "requires_admin_review": True,
        "boilerplate_lines_excluded": sorted(boilerplate_lines),
        "pages": manifest_pages,
    }
    return manifest


def write_manifest(manifest: dict, output_dir: str) -> str:
    path = os.path.join(output_dir, "manifest.json")
    with open(path, "w", encoding="utf-8") as f:
        json.dump(manifest, f, indent=2, ensure_ascii=False)
    return path
------------------------------------------------
"""
Question-to-MarkScheme Mapper.

Produces a structured JSON with:
  - source_paper_id (UUID for this paper pair)
  - PDF paths for both question paper and mark scheme
  - Per-question entries, each with:
    - question_id (UUID)
    - question_metadata: text extraction, crop path, page info
    - answer_metadata: answer text, mark codes, crop path, comments

This is the authoritative data model for downstream consumers.
"""

import json
import logging
import os
import uuid
import hashlib
from dataclasses import dataclass
from datetime import datetime, timezone

from app.ms_parser import MarkSchemeEntry

logger = logging.getLogger(__name__)


def build_paired_manifest(
    question_manifest: dict,
    ms_entries: list,
    output_dir: str,
    qp_path: str = "",
    ms_path: str = "",
) -> dict:
    """
    Build the enriched paired manifest with source_paper_id, per-question
    UUIDs, and separate question_metadata / answer_metadata objects.
    """
    # Generate a source_paper_id from the question paper hash if available,
    # otherwise generate a new UUID
    source_file_hash = question_manifest.get("source_file_sha256", "")
    if source_file_hash:
        source_paper_id = f"SP-{source_file_hash[:12].upper()}"
    else:
        source_paper_id = f"SP-{uuid.uuid4().hex[:12].upper()}"

    # Extract question regions with their text content
    question_regions = []
    for page in question_manifest.get("pages", []):
        for region in page.get("regions", []):
            question_regions.append({
                "question_number_guess": region.get("question_number_guess", ""),
                "crop_relative_path": region.get("crop_relative_path", ""),
                "ingestion_confidence": region.get("ingestion_confidence", 0),
                "marks_available_guess": region.get("marks_available_guess", 0),
                "page_number": page.get("page_number", 0),
                "bounding_box": region.get("bounding_box", {}),
                "notes": region.get("notes", ""),
            })

    # Parse question labels into (int, str) tuples
    parsed_regions = []
    for r in question_regions:
        qnum, subpart = _parse_question_label(r["question_number_guess"])
        if qnum is not None:
            parsed_regions.append({**r, "qnum": qnum, "subpart": subpart})

    # Build lookups
    regions_by_key = {}
    for r in parsed_regions:
        key = (r["qnum"], r["subpart"])
        regions_by_key.setdefault(key, []).append(r)

    ms_by_key = {}
    for entry in ms_entries:
        key = (entry.question_number, entry.sub_part)
        ms_by_key[key] = entry

    # --- SEQUENTIAL ASSIGNMENT ---
    # The mark scheme blocks are in the same order as the question paper.
    # Build an ordered list of unique question keys from the QP regions,
    # then assign MS blocks to them by position (1:1 mapping by index).
    
    # Get unique question keys in order of appearance
    seen_keys = set()
    ordered_qp_keys = []
    for r in parsed_regions:
        key = (r["qnum"], r["subpart"])
        if key not in seen_keys:
            seen_keys.add(key)
            ordered_qp_keys.append(key)

    # Remove "parent" questions that also have sub-parts.
    # E.g., if we have (9, ""), (9, "a"), (9, "b"), remove (9, "")
    # because the mark scheme won't have a separate entry for the intro stem.
    keys_with_subparts = set()
    for qnum, subpart in ordered_qp_keys:
        if subpart:  # has a sub-part letter
            keys_with_subparts.add(qnum)

    ordered_qp_keys_filtered = [
        key for key in ordered_qp_keys
        if not (key[1] == "" and key[0] in keys_with_subparts)
    ]

    logger.info(
        "QP has %d unique questions (%d after removing parent stems with sub-parts)",
        len(ordered_qp_keys), len(ordered_qp_keys_filtered)
    )

    # Sort MS entries by block_index (they're already in document order)
    sorted_ms_entries = sorted(ms_entries, key=lambda e: e.block_index)

    # Assign MS blocks sequentially to QP questions
    # This is the core mapping: block 0 → first question, block 1 → second, etc.
    ms_sequential_map = {}  # key: (qnum, subpart) -> MarkSchemeEntry
    for i, ms_entry in enumerate(sorted_ms_entries):
        if i < len(ordered_qp_keys_filtered):
            key = ordered_qp_keys_filtered[i]
            ms_sequential_map[key] = ms_entry
            # Update the entry's question number for logging/crop naming
            ms_entry.question_number = key[0]
            ms_entry.sub_part = key[1]

    # Now build the paired output — use ALL QP keys (including parents)
    all_keys = ordered_qp_keys

    questions = []
    stats = {"exact": 0, "number_only": 0, "unmatched_question": 0, "unmatched_answer": 0}

    for key in all_keys:
        qnum, subpart = key
        label = f"Q{qnum}{f'({subpart})' if subpart else ''}"

        regions = regions_by_key.get(key, [])
        ms_entry = ms_sequential_map.get(key)

        # Determine match quality
        if regions and ms_entry:
            match_quality = "exact"
        elif regions and not ms_entry:
            match_quality = "unmatched_question"
        else:
            match_quality = "unmatched_answer"

        stats[match_quality] += 1

        # Generate a deterministic UUID for this question
        # (based on source_paper_id + question label for reproducibility)
        question_id = str(uuid.uuid5(
            uuid.NAMESPACE_DNS,
            f"{source_paper_id}:{qnum}:{subpart}"
        ))

        # Build question_metadata
        crop_files = [r["crop_relative_path"] for r in regions if r["crop_relative_path"]]
        pages = sorted(set(r["page_number"] for r in regions)) if regions else []
        confidence = round(
            sum(r["ingestion_confidence"] for r in regions) / len(regions), 2
        ) if regions else 0
        marks_from_paper = max(
            (r["marks_available_guess"] for r in regions), default=0
        )

        # Extract question text from the region notes / label
        # (The full text extraction would come from reconstructed lines
        # within the bounding box — for now we use what the segmenter detected)
        question_text = _build_question_text(regions)

        question_metadata = {
            "text": question_text,
            "crop_paths": crop_files,
            "pages": pages,
            "marks_available": marks_from_paper,
            "confidence": confidence,
            "bounding_boxes": [r.get("bounding_box", {}) for r in regions],
        }

        # Build answer_metadata
        answer_metadata = {
            "text": ms_entry.answer if ms_entry else "",
            "crop_path": ms_entry.crop_filename if ms_entry else "",
            "mark_codes": ms_entry.marks if ms_entry else [],
            "total_marks": ms_entry.total_marks if ms_entry else 0,
            "comments": ms_entry.comments if ms_entry else "",
            "marking_method": ms_entry.method if ms_entry else "",
        }

        questions.append({
            "question_id": question_id,
            "question_number": qnum,
            "sub_part": subpart,
            "label": label,
            "match_quality": match_quality,
            "question_metadata": question_metadata,
            "answer_metadata": answer_metadata,
        })

    logger.info(
        "Pairing complete: %d exact, %d number_only, %d unmatched questions, %d unmatched answers",
        stats["exact"], stats["number_only"],
        stats["unmatched_question"], stats["unmatched_answer"],
    )

    # Build the full manifest
    paired_manifest = {
        "source_paper_id": source_paper_id,
        "question_paper_path": qp_path,
        "mark_scheme_path": ms_path,
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "ingestion_id": question_manifest.get("ingestion_id", ""),
        "total_questions": len(questions),
        "match_stats": stats,
        "questions": questions,
    }

    # Write to disk
    output_path = os.path.join(output_dir, "paired_manifest.json")
    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(paired_manifest, f, indent=2, ensure_ascii=False)

    logger.info("Paired manifest written to: %s", output_path)
    return paired_manifest


def _parse_question_label(label: str):
    """Parse '1a' or '7' or '22b' into (int, str) tuple."""
    import re
    if not label:
        return None, ""
    m = re.match(r'^(\d+)\s*\(?([a-z])?\)?$', str(label).strip())
    if m:
        return int(m.group(1)), m.group(2) or ""
    m = re.match(r'^(\d+)$', str(label).strip())
    if m:
        return int(m.group(1)), ""
    return None, ""


def _build_question_text(regions: list) -> str:
    """Build a text representation of the question from region data.
    For now this uses the question number label — full text extraction
    from within the bounding box would be added as an enhancement."""
    if not regions:
        return ""
    # Use notes if available, otherwise just the label
    texts = []
    for r in regions:
        if r.get("notes"):
            texts.append(r["notes"])
    return " ".join(texts) if texts else ""
------------------------------------------------
"""
Mark Scheme PDF Parser — Table-Header Segmentation Approach.

AQA mark schemes have a repeating structure: each question gets its own
table block with a "Q | Answer | Mark | Comments" header row. The key
insight is that this header row is the TRUE boundary between question
blocks — NOT the question number text (which can appear in the middle
of the table).

Approach:
  1. Load the MS PDF, render each page, extract words with bounding boxes
  2. Reconstruct visual lines (same as question paper)
  3. Find ALL lines matching the "Q Answer Mark Comments" table header
     pattern — these are the SEGMENTATION ANCHORS
  4. Each anchor marks the TOP of a question table block
  5. Crop from each anchor's y-position to the next anchor's y-position
     (or page bottom for the last one)
  6. Within each block, find the question number and extract answer/marks
"""

import os
import re
import logging
from dataclasses import dataclass

from PIL import Image

from app.pdf_loader import load_pdf
from app.boilerplate import reconstruct_lines, Line

logger = logging.getLogger(__name__)


@dataclass
class MarkSchemeEntry:
    """One marking block for a question or sub-part."""
    question_number: int      # Assigned by mapper (0 = unassigned)
    sub_part: str             # Assigned by mapper
    answer: str
    marks: list
    total_marks: int
    comments: str
    method: str
    page_number: int
    y0: float = 0.0
    y1: float = 0.0
    crop_filename: str = ""
    block_index: int = 0      # Sequential index (0-based) across the whole MS
    page_number: int
    y0: float = 0.0
    y1: float = 0.0
    crop_filename: str = ""


# Pattern to detect the table header row
# This is the PRIMARY segmentation signal
# Made very flexible — the words may have varying whitespace between them
TABLE_HEADER_RE = re.compile(r'Q\s+Answer\s+Mark\s+Comment', re.IGNORECASE)

# Alternative patterns the header might appear as (after word reconstruction)
TABLE_HEADER_ALT_PATTERNS = [
    re.compile(r'\bAnswer\b.*\bMark\b.*\bComment', re.IGNORECASE),
    re.compile(r'^Q\s+Answer', re.IGNORECASE),
    re.compile(r'Answer\s+Mark\s+Comment', re.IGNORECASE),
]

# Question number in content (to identify which question a block belongs to)
Q_NUMBER_RE = re.compile(r'^(\d{1,2})\s*\(?([a-z])?\)?$')

# Mark codes
MARK_CODE_RE = re.compile(r'\b(B\d|M\d(?:dep)?|A\d(?:ft)?|SC\d)\b')

# Page-level boilerplate to skip entirely
PAGE_BOILERPLATE_RE = re.compile(
    r'^MARK SCHEME|^GCSE MATHEMATICS|^8300/1F|^JUNE 2024|^PMT$|^\d+$'
)


def parse_mark_scheme(pdf_path: str, render_dpi: int = 200, output_dir: str = None) -> list:
    """
    Parse a mark scheme PDF using table-header segmentation.
    Returns a list of MarkSchemeEntry objects.
    If output_dir is provided, crops each question's table block as an image.
    """
    logger.info("=== MS PARSER v2 (table-header segmentation) ===")
    logger.info("Loading mark scheme PDF: %s (DPI=%d)", pdf_path, render_dpi)
    pages = load_pdf(pdf_path, render_dpi=render_dpi)
    logger.info("Mark scheme has %d pages", len(pages))

    all_entries = []

    for page in pages:
        # Skip first few pages (cover, glossary, marking principles)
        # AQA mark schemes have content starting around page 5
        # But we'll detect by checking if table headers exist on the page

        page_lines = reconstruct_lines(page.words, page.page_width_px)
        if not page_lines:
            continue

        # Log first few lines of each page for diagnostics
        if page.page_number <= 7:
            logger.info("  Page %d: %d lines. First 5:", page.page_number, len(page_lines))
            for l in page_lines[:5]:
                logger.info("    y=%.0f: '%s'", l.y0, l.text[:80])

        # Find all table header positions on this page.
        # Due to column-gap splitting, "Q", "Answer", "Mark", "Comments"
        # appear as SEPARATE lines at the same y-position. So we detect
        # the header by finding lines with text exactly "Q" that have
        # a sibling line "Answer" at the same y-position.
        header_positions = []
        q_column_right_x = None  # right edge of "Q" header word — defines Q column boundary
        
        # Build a y-position lookup: which lines appear at each y?
        lines_by_y = {}
        for line in page_lines:
            y_key = round(line.y0 / 10) * 10  # bucket by ~10px
            lines_by_y.setdefault(y_key, []).append(line)
        
        for y_key, y_lines in lines_by_y.items():
            texts = [l.text.strip() for l in y_lines]
            # Check if this y-band has both "Q" and "Answer" (table header)
            has_q = any(t == 'Q' for t in texts)
            has_answer = any(t.lower() == 'answer' for t in texts)
            if has_q and has_answer:
                for line in y_lines:
                    if line.text.strip() == 'Q':
                        header_positions.append(line.y0)
                        break
                # Use the midpoint between "Q" right edge and "Answer" left edge
                # as the Q column boundary. This is where the table's column divider sits.
                if q_column_right_x is None:
                    q_x1 = None
                    answer_x0 = None
                    for line in y_lines:
                        if line.text.strip() == 'Q':
                            q_x1 = line.x1
                        if line.text.strip().lower() == 'answer':
                            answer_x0 = line.x0
                    if q_x1 is not None and answer_x0 is not None:
                        q_column_right_x = (q_x1 + answer_x0) / 2
                    elif q_x1 is not None:
                        q_column_right_x = q_x1 * 3  # fallback: 3x the Q header width

        if not header_positions:
            continue  # No table headers on this page — skip it

        logger.info(
            "  Page %d: found %d table headers at y=%s (Q col boundary: x<%.0f)",
            page.page_number, len(header_positions),
            [f"{y:.0f}" for y in header_positions],
            q_column_right_x or 0,
        )

        # Each header marks the start of a question block.
        # Crop from each header to the next header (or page bottom).
        for i, header_y in enumerate(header_positions):
            # Block top = this header's y position (slightly above to get the border)
            block_y0 = max(0, header_y - 8)

            # Block bottom = next header's y position (or page bottom)
            if i + 1 < len(header_positions):
                block_y1 = header_positions[i + 1] - 4
            else:
                block_y1 = page.page_height_px

            # Collect all content lines within this block (below the header)
            block_lines = []
            for l in page_lines:
                if l.y0 >= header_y and l.y1 <= block_y1:
                    text = l.text.strip()
                    # Skip table header words (split by column gap)
                    if text in ('Q', 'Answer', 'Mark', 'Comments', 'Comment'):
                        continue
                    # Skip combined header (in case it appears as one line)
                    is_hdr = TABLE_HEADER_RE.search(text)
                    if not is_hdr:
                        for alt_re in TABLE_HEADER_ALT_PATTERNS:
                            if alt_re.search(text):
                                is_hdr = True
                                break
                    if is_hdr:
                        continue
                    if PAGE_BOILERPLATE_RE.search(text):
                        continue
                    if text:
                        block_lines.append(l)

            # Find the question number within this block
            # We use sequential ordering — don't try to detect from content
            # The mapper will assign the correct question number based on
            # the question paper's detected sequence.
            qnum = 0  # Will be assigned by mapper
            subpart = ""

            # Still attempt detection as a hint (not authoritative)
            detected_qnum, detected_subpart = _find_question_number(block_lines, q_column_right_x)
            if detected_qnum is not None:
                qnum = detected_qnum
                subpart = detected_subpart

            # Extract answer, marks, comments from the block
            answer, marks, comments = _extract_content(block_lines, qnum, subpart)

            # Calculate total marks
            total_marks = _calc_total_marks(marks)

            # Determine method type
            method = _determine_method(marks)

            entry = MarkSchemeEntry(
                question_number=qnum,
                sub_part=subpart,
                answer=answer,
                marks=marks,
                total_marks=total_marks,
                comments=comments,
                method=method,
                page_number=page.page_number,
                y0=block_y0,
                y1=block_y1,
                block_index=len(all_entries),
            )
            all_entries.append(entry)

            logger.info(
                "    Block #%d (hint: Q%s%s): answer='%s' marks=%s total=%d",
                entry.block_index,
                qnum if qnum else '?',
                f"({subpart})" if subpart else "",
                answer[:40], marks, total_marks
            )

    # Crop if output_dir is provided
    if output_dir:
        _crop_blocks(all_entries, pages, output_dir)

    logger.info("Total mark scheme entries extracted: %d", len(all_entries))
    return all_entries


def _find_question_number(lines: list, q_column_max_x: float = None):
    """Find the question number within a table block's content lines.
    
    Uses the Q column boundary (derived from the "Q" header word position)
    to constrain which words are considered. This adapts to any DPI/page width.
    
    Strategy:
    1. Only look at words whose x-position is within the Q column
    2. Prefer matches with sub-parts (like "1(b)") over bare numbers
    3. The Q column boundary is derived from the header, not hardcoded
    """
    if not lines:
        return None, ""

    # Fallback if no q_column boundary was determined
    if q_column_max_x is None:
        q_column_max_x = 100  # conservative fallback

    # First pass: look for question numbers WITH sub-parts (most reliable)
    for line in lines:
        if hasattr(line, 'words') and line.words:
            for word in line.words:
                if word.x0 > q_column_max_x:
                    continue
                text = word.text.strip()
                # Match patterns like "1(a)", "13(b)", "22(c)"
                m = re.match(r'^(\d{1,2})\(([a-z])\)$', text)
                if m:
                    return int(m.group(1)), m.group(2)
        # Also check if the line itself (when short and left-aligned) has sub-part format
        if line.x0 <= q_column_max_x:
            text = line.text.strip()
            m = re.match(r'^(\d{1,2})\s*\(([a-z])\)\s*$', text)
            if m and len(text) <= 6:
                return int(m.group(1)), m.group(2)

    # Second pass: look for bare question numbers strictly within Q column
    for line in lines:
        if hasattr(line, 'words') and line.words:
            for word in line.words:
                if word.x0 > q_column_max_x:
                    continue
                text = word.text.strip()
                m = re.match(r'^(\d{1,2})$', text)
                if m:
                    return int(m.group(1)), ""
        elif line.x0 <= q_column_max_x:
            text = line.text.strip()
            m = re.match(r'^(\d{1,2})$', text)
            if m and len(text) <= 2:
                return int(m.group(1)), ""

    return None, ""


def _extract_content(lines: list, qnum: int, subpart: str):
    """Extract answer text, mark codes, and comments from a block's lines."""
    answer_parts = []
    all_marks = []
    comment_parts = []

    qnum_pattern = re.compile(
        rf'^{qnum}\s*\(?{re.escape(subpart)}\)?$' if subpart
        else rf'^{qnum}$'
    )

    for line in lines:
        text = line.text.strip()

        # Skip the question number itself
        if qnum_pattern.match(text):
            continue

        # Skip "Additional Guidance" header
        if text.lower() == 'additional guidance':
            comment_parts.append('[Additional Guidance]')
            continue

        # Find mark codes in this line
        marks_found = MARK_CODE_RE.findall(text)
        if marks_found:
            all_marks.extend(marks_found)

        # Remove mark codes from text to get the answer/comment content
        text_without_marks = MARK_CODE_RE.sub('', text).strip()

        if text_without_marks:
            # Heuristic: if we haven't found marks yet, it's likely answer text
            # If we have found marks, subsequent text is comments
            if not all_marks:
                answer_parts.append(text_without_marks)
            elif marks_found:
                # This line had marks — text before marks is answer, after is comment
                answer_parts.append(text_without_marks)
            else:
                comment_parts.append(text_without_marks)

    answer = " ".join(answer_parts).strip()
    comments = " ".join(comment_parts).strip()

    return answer, all_marks, comments


def _calc_total_marks(marks: list) -> int:
    """Sum up marks from codes like B1, M2, A1, SC2."""
    total = 0
    for m in marks:
        digit = re.search(r'(\d)', m)
        if digit:
            total += int(digit.group(1))
    return total


def _determine_method(marks: list) -> str:
    """Determine the primary marking method from the first mark code."""
    if not marks:
        return ""
    first = marks[0]
    if first.startswith('B'):
        return "independent"
    elif first.startswith('M'):
        return "method"
    elif first.startswith('A'):
        return "accuracy"
    elif first.startswith('SC'):
        return "special_case"
    return ""


def _crop_blocks(entries: list, pages: list, output_dir: str):
    """Crop each question's complete table block from the page image."""
    ms_crops_dir = os.path.join(output_dir, "ms_crops")
    os.makedirs(ms_crops_dir, exist_ok=True)

    page_images = {p.page_number: p.image for p in pages}
    page_widths = {p.page_number: p.page_width_px for p in pages}
    page_heights = {p.page_number: p.page_height_px for p in pages}

    for entry in entries:
        pnum = entry.page_number
        if pnum not in page_images:
            continue

        img = page_images[pnum]
        pw = page_widths[pnum]
        ph = page_heights[pnum]

        y0 = max(0, int(entry.y0))
        y1 = min(ph, int(entry.y1))

        if y1 - y0 < 30:
            continue

        cropped = img.crop((0, y0, pw, y1))

        # Use block_index for filename to avoid collisions
        filename = f"ms_block{entry.block_index:02d}_p{pnum}.png"
        crop_path = os.path.join(ms_crops_dir, filename)
        cropped.save(crop_path, "PNG")
        entry.crop_filename = os.path.join("ms_crops", filename)

        logger.info(
            "    Cropped block #%d → %s (y: %d–%d, height: %dpx)",
            entry.block_index, filename, y0, y1, y1 - y0
        )
----------------------------------------------------------------
"""
Loads a PDF and produces, per page:
  - a rasterized image (PIL.Image) at render_dpi
  - a list of Word objects, each with pixel-space bounding boxes IN THE SAME
    COORDINATE SPACE as the rasterized image.

Design decision: everything downstream (segmentation, cropping) works in a
single pixel-space coordinate system tied to render_dpi. Whether the words
came from the PDF's real text layer or from OCR fallback is irrelevant past
this module -- that's deliberate, so segmentation logic doesn't need two
code paths.

Primary path: PyMuPDF's native text layer (page.get_text("words")).
This is authoritative when present -- these are the PDF's own text objects,
not something inferred visually, so bounding boxes are exact.

Fallback path: Tesseract OCR on the rasterized page image, for scanned /
image-only PDFs with no usable text layer. This is inherently less exact
than a real text layer (OCR bounding boxes carry some noise), which is why
the tool records `extraction_method` per page in the manifest so downstream
consumers (and confidence scoring) know which path produced a given region.
"""

import io
import logging
from dataclasses import dataclass

from PIL import Image

logger = logging.getLogger(__name__)

# A page is considered to have a "real" text layer if it yields at least
# this many non-whitespace characters from the native extractor. Below
# this, it's treated as a scanned/image page and routed to OCR fallback.
MIN_CHARS_FOR_TEXT_LAYER = 40


@dataclass
class Word:
    text: str
    x0: float
    y0: float
    x1: float
    y1: float
    block_no: int
    line_no: int
    word_no: int


@dataclass
class PageData:
    page_number: int          # 1-indexed
    image: Image.Image        # rasterized at render_dpi
    words: list                # list[Word], pixel-space coords matching `image`
    extraction_method: str     # "native_text_layer" | "ocr_fallback"
    page_width_px: int
    page_height_px: int


def load_pdf(pdf_path: str, render_dpi: int = 300) -> list:
    """Returns a list[PageData], one entry per page, 1-indexed page_number."""
    import fitz  # PyMuPDF -- imported lazily so this module stays importable
                 # (e.g. for unit tests on the dataclasses) without the
                 # native dependency installed.

    doc = fitz.open(pdf_path)
    pages = []

    scale = render_dpi / 72.0  # PyMuPDF text coords are in PDF points (72/in)

    for i, page in enumerate(doc):
        page_number = i + 1

        # Render the page once -- this raster is what both the native and
        # OCR-fallback paths crop against, and what gets saved for review.
        pix = page.get_pixmap(dpi=render_dpi)
        image = Image.open(io.BytesIO(pix.tobytes("png"))).convert("RGB")

        native_text = page.get_text("text")
        if len(native_text.strip()) >= MIN_CHARS_FOR_TEXT_LAYER:
            words = _extract_native_words(page, scale)
            method = "native_text_layer"
        else:
            logger.info(
                "Page %d: no usable text layer (%d chars) -- falling back to OCR",
                page_number, len(native_text.strip()),
            )
            words = _extract_ocr_words(image)
            method = "ocr_fallback"

        pages.append(
            PageData(
                page_number=page_number,
                image=image,
                words=words,
                extraction_method=method,
                page_width_px=image.width,
                page_height_px=image.height,
            )
        )

    doc.close()
    return pages


def _extract_native_words(page, scale: float) -> list:
    """PyMuPDF's own text objects -- exact bounding boxes, no inference."""
    raw_words = page.get_text("words")  # (x0, y0, x1, y1, word, block, line, word_no)
    words = []
    for x0, y0, x1, y1, text, block_no, line_no, word_no in raw_words:
        if not text.strip():
            continue
        words.append(
            Word(
                text=text,
                x0=x0 * scale,
                y0=y0 * scale,
                x1=x1 * scale,
                y1=y1 * scale,
                block_no=block_no,
                line_no=line_no,
                word_no=word_no,
            )
        )
    return words


def _extract_ocr_words(image: Image.Image) -> list:
    """Tesseract fallback. Confidence values are dropped per-word here but
    surfaced at a page level via extraction_method so review tooling knows
    to treat this page's regions with more scrutiny."""
    import pytesseract
    from pytesseract import Output

    data = pytesseract.image_to_data(image, output_type=Output.DICT)
    words = []
    n = len(data["text"])
    block_no = 0
    for idx in range(n):
        text = data["text"][idx].strip()
        if not text:
            continue
        x, y, w, h = (
            data["left"][idx],
            data["top"][idx],
            data["width"][idx],
            data["height"][idx],
        )
        words.append(
            Word(
                text=text,
                x0=float(x),
                y0=float(y),
                x1=float(x + w),
                y1=float(y + h),
                block_no=data.get("block_num", [0] * n)[idx],
                line_no=data.get("line_num", [0] * n)[idx],
                word_no=idx,
            )
        )
    return words
-----------------------------------------------------

"""
Question-boundary detection.

Layered heuristics, cheapest/most-reliable first:

  1. Numbering anchor: a line whose leftmost token is a bare number
     ("3") or number+subpart ("3 (a)") positioned within the left
     margin band -- this is how question starts are identified.
  2. Marks-bracket anchor: "[N mark(s)]" -- the single most reliable
     question/sub-part TERMINATOR across AQA/Edexcel/OCR papers.
  3. End-of-paper markers ("END OF QUESTIONS") close out the last region
     and stop segmentation.

A region can span a page break (e.g. "Turn over for the next question"
followed by continuation with no new numbering anchor at the top of the
next page) -- handled via `open_question` state carried across pages.

Every region gets a `confidence` and `detection_method` so ambiguous
cases are distinguishable from clean ones downstream (admin review UI
should surface low-confidence regions first).
"""

import re
from dataclasses import dataclass, field

from app.boilerplate import Line


@dataclass
class QuestionRegion:
    question_number: int
    sub_part: str  # "" if none
    page_number: int
    x0: float
    y0: float
    x1: float
    y1: float
    marks_available: int
    detection_method: str
    confidence: float
    notes: str = ""


def segment_pages(
    pages_lines: list,          # list[list[Line]] filtered of boilerplate, one per page, in y-order
    page_dims: list,            # list[(width_px, height_px)] per page
    config: dict,
) -> list:
    qnum_re = re.compile(config["question_number_pattern"])
    subpart_re = re.compile(r"^\(([a-z])\)$")
    marks_re = re.compile(config["marks_bracket_pattern"])
    end_markers = [re.compile(p) for p in config["end_of_paper_markers"]]
    margin_ratio = config["left_margin_band_ratio"]

    regions = []
    open_q = None  # dict tracking a question/sub-part carried across a page break

    for page_idx, lines in enumerate(pages_lines):
        page_number = page_idx + 1
        page_width, page_height = page_dims[page_idx]
        margin_x = page_width * margin_ratio

        # Find anchors (question/sub-part starts) on this page
        anchors = []
        for i, line in enumerate(lines):
            anchor = _match_anchor(line, margin_x, qnum_re, subpart_re)
            if anchor:
                anchors.append((i, anchor))

        stop_page = False
        for marker_re in end_markers:
            for line in lines:
                if marker_re.search(line.text):
                    stop_page = True

        if open_q is not None and anchors:
            # Close out the carried-over question at the top of this page,
            # up to the first anchor found here.
            first_anchor_line = lines[anchors[0][0]]
            regions.append(
                QuestionRegion(
                    question_number=open_q["question_number"],
                    sub_part=open_q["sub_part"],
                    page_number=page_number,
                    x0=0,
                    y0=0,
                    x1=page_width,
                    y1=first_anchor_line.y0,
                    marks_available=open_q["marks_available"],
                    detection_method="continued_from_previous_page",
                    confidence=0.85,
                    notes="Region continues from previous page (no closing marks-bracket found there).",
                )
            )
            open_q = None
        elif open_q is not None and not anchors:
            # Whole page is a continuation and doesn't start a new question.
            regions.append(
                QuestionRegion(
                    question_number=open_q["question_number"],
                    sub_part=open_q["sub_part"],
                    page_number=page_number,
                    x0=0,
                    y0=0,
                    x1=page_width,
                    y1=page_height,
                    marks_available=open_q["marks_available"],
                    detection_method="continued_from_previous_page",
                    confidence=0.8,
                    notes="Entire page treated as continuation; no anchor found.",
                )
            )
            if stop_page:
                open_q = None
                break
            continue

        # Walk anchors on this page, closing each at the next anchor's start
        # (or at an end-of-paper marker, or at page bottom).
        for idx, (line_idx, anchor) in enumerate(anchors):
            start_line = lines[line_idx]
            qnum, subpart = anchor

            # Determine the closing y: next anchor's top, else page bottom
            if idx + 1 < len(anchors):
                end_y = lines[anchors[idx + 1][0]].y0
            else:
                end_y = page_height

            # Look for a marks-bracket within [start_line, end_y) to
            # confirm the boundary and extract marks_available
            marks_available = None
            method = "numbering_anchor_only"
            confidence = 0.6  # no marks-bracket confirmation -- lower confidence
            search_lines = [l for l in lines[line_idx:] if l.y0 < end_y]
            for l in search_lines:
                m = marks_re.search(l.text)
                if m:
                    # The pattern may have multiple capture groups (e.g. for
                    # different marks notations). Take the first non-None group.
                    marks_available = next(
                        (int(g) for g in m.groups() if g is not None), None
                    )
                    if marks_available is not None:
                        method = "marks_bracket_anchor"
                        confidence = 0.95
                    break

            is_last_anchor_on_page = idx + 1 >= len(anchors)
            if is_last_anchor_on_page and marks_available is None and not stop_page:
                # No closing bracket found before page end -- likely
                # continues onto the next page.
                open_q = {
                    "question_number": qnum,
                    "sub_part": subpart or "",
                    "marks_available": 0,
                }
                notes = "No marks-bracket found before page end; carried to next page."
            else:
                notes = ""

            regions.append(
                QuestionRegion(
                    question_number=qnum,
                    sub_part=subpart or "",
                    page_number=page_number,
                    x0=0,
                    y0=start_line.y0,
                    x1=page_width,
                    y1=end_y,
                    marks_available=marks_available or 0,
                    detection_method=method,
                    confidence=confidence,
                    notes=notes,
                )
            )

        if stop_page:
            break

    return regions


def _match_anchor(line: Line, margin_x: float, qnum_re, subpart_re):
    """Returns (question_number:int, sub_part:str|None) if this line starts
    a new question/sub-part, else None."""
    if not line.words:
        return None
    first = line.words[0]
    if first.x0 > margin_x:
        return None

    m = qnum_re.match(first.text)
    if not m:
        return None

    qnum = int(m.group(1))
    subpart = m.group(2) if m.lastindex and m.lastindex >= 2 else None

    if subpart is None and len(line.words) > 1:
        m2 = subpart_re.match(line.words[1].text)
        if m2:
            subpart = m2.group(1)

    return (qnum, subpart)