# Configuration for the question-paper parser.
# Configured for AQA exam papers.

render_dpi: 300
left_margin_band_ratio: 0.12
boilerplate_min_page_ratio: 0.75
crop_padding_px: 10

boilerplate_allowlist_patterns:
  - '\[\s*\d+\s*marks?\s*\]'
  - '^Answer'
  - '^\d+\s*\([a-z]\)'

known_boilerplate_patterns:
  - '^PMT$'
  - '^IB/M/[A-Za-z]{3}\d{2}/\d+/\d[FH]$'
  - '^\*\d+\*$'
  - '^Do not write$'
  - '^outside the$'
  - '^box$'
  - '^Turn over ►$'
  - '^Turn over for the next question$'
  - '^END OF QUESTIONS?$'

marks_bracket_pattern: '\[\s*(\d+)\s*marks?\s*\]'

question_number_pattern: '^(\d{1,2})\s*(?:\(([a-z])\))?$'

end_of_paper_markers:
  - 'END OF QUESTIONS'
----------------------------------------------------------

# Configuration for the question-paper parser.
# Configured for EDEXCEL (Pearson) exam papers.

render_dpi: 300
left_margin_band_ratio: 0.15
boilerplate_min_page_ratio: 0.70
crop_padding_px: 12

boilerplate_allowlist_patterns:
  - '\(\d+\)'
  - '\(Total.*marks?\)'
  - '^Answer'
  - '^\d+\s*[\.\)]\s*\(?[a-z]?\)?'
  - '^\d{1,2}$'
  - '\[\s*\d+\s*marks?\s*\]'

known_boilerplate_patterns:
  - '^\*P\d+[A-Za-z]*\*$'
  - '^P\d+[A-Za-z]*$'
  - '^Turn over$'
  - '^Turn over\s*►?$'
  - '^TURN OVER$'
  - '©.*Pearson'
  - '^Pearson Edexcel'
  - '^DO NOT WRITE IN THIS AREA'
  - '^DONOTWRITEINTHISAREA'
  - '^Leave\s+blank$'
  - '^Total for Question'
  - '^Question \d+ continued'
  - '^Write your answer'
  - '^TOTAL FOR PAPER'
  - '^END$'
  - '^BLANK PAGE$'
  - '^This page is intentionally'
  - '^GCSE'
  - '^A Level'
  - '^Paper Reference$'
  - '^Surname'
  - '^Other Names'
  - '^Centre Number'
  - '^Candidate Number'
  - '^Monday \d+'
  - '^Tuesday \d+'
  - '^Wednesday \d+'
  - '^Thursday \d+'
  - '^Friday \d+'
  - '^Morning$'
  - '^Afternoon$'
  - '^Materials required'
  - '^Instructions$'
  - '^Information$'
  - '^Advice$'

marks_bracket_pattern: '(?:\((\d+)\)$|\(Total.*?(\d+)\s*marks?\)|\[\s*(\d+)\s*marks?\s*\])'

question_number_pattern: '^(\d{1,2})\s*[\.\)]?\s*(?:\(?([a-z])\)?)?$'

end_of_paper_markers:
  - 'TOTAL FOR PAPER'
  - 'END OF QUESTIONS'
  - 'BLANK PAGE'
  - 'This page is intentionally left blank'


---------------------------------------------------------------------------------

:root {
    --primary: #1a1a2e;
    --primary-light: #eef0f5;
    --accent: #FFD400;
    --accent-hover: #e6bf00;
    --surface: #ffffff;
    --surface-alt: #fafafa;
    --border: #dfe1e6;
    --border-dark: #c1c7d0;
    --text: #172b4d;
    --text-muted: #6b778c;
    --text-light: #97a0af;
    --success: #00875a;
    --success-light: #e3fcef;
    --danger: #de350b;
    --danger-light: #ffebe6;
    --warning: #ff991f;
    --warning-light: #fffae6;
    --radius: 3px;
    --transition: 120ms ease;
}

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
    background: #f4f5f7;
    color: var(--text);
    line-height: 1.5;
    min-height: 100vh;
    font-size: 14px;
}

/* Layout */
.app-shell {
    display: grid;
    grid-template-columns: 220px 1fr;
    min-height: 100vh;
}

/* Sidebar */
.sidebar {
    background: var(--primary);
    color: white;
    padding: 0;
    display: flex;
    flex-direction: column;
    border-right: 1px solid #111;
}

.sidebar-brand {
    padding: 20px 20px 16px;
    border-bottom: 1px solid rgba(255,255,255,0.06);
}

.sidebar-brand h1 {
    font-size: 15px;
    font-weight: 700;
    color: var(--accent);
    letter-spacing: -0.01em;
    margin-bottom: 2px;
}

.sidebar-brand span {
    font-size: 11px;
    color: rgba(255,255,255,0.4);
    text-transform: uppercase;
    letter-spacing: 0.06em;
}

.sidebar-nav {
    flex: 1;
    padding: 12px 8px;
}

.nav-section {
    margin-bottom: 20px;
}

.nav-section-title {
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: rgba(255,255,255,0.3);
    padding: 4px 12px;
    margin-bottom: 4px;
    font-weight: 600;
}

.nav-item {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 7px 12px;
    border-radius: 2px;
    color: rgba(255,255,255,0.65);
    text-decoration: none;
    font-size: 13px;
    font-weight: 500;
    transition: all var(--transition);
    cursor: pointer;
}

.nav-item:hover {
    background: rgba(255,255,255,0.05);
    color: white;
}

.nav-item.active {
    background: rgba(255, 212, 0, 0.12);
    color: var(--accent);
}

.nav-item svg {
    width: 16px;
    height: 16px;
    opacity: 0.6;
    flex-shrink: 0;
}

.nav-item.active svg { opacity: 1; }

/* Main Content */
.main-content {
    padding: 24px 32px;
    overflow-y: auto;
    max-width: 1200px;
}

.page-header {
    margin-bottom: 20px;
}

.page-header h2 {
    font-size: 20px;
    font-weight: 600;
    color: var(--text);
    margin-bottom: 2px;
}

.page-header p {
    color: var(--text-muted);
    font-size: 13px;
}

/* Cards — sharp, flat */
.card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
}

.card-header {
    padding: 10px 16px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--surface-alt);
}

.card-header h3 {
    font-size: 13px;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.02em;
    color: var(--text);
}

.card-body {
    padding: 16px;
}

/* Upload Zone */
.upload-zone {
    border: 2px dashed var(--border-dark);
    border-radius: var(--radius);
    padding: 32px 16px;
    text-align: center;
    transition: all var(--transition);
    cursor: pointer;
    position: relative;
    background: var(--surface-alt);
}

.upload-zone:hover,
.upload-zone.dragover {
    border-color: var(--accent);
    background: #fffde6;
}

.upload-zone-icon {
    width: 40px;
    height: 40px;
    margin: 0 auto 8px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.upload-zone-icon svg {
    width: 22px;
    height: 22px;
    color: var(--text-muted);
}

.upload-zone h4 {
    font-size: 13px;
    font-weight: 600;
    margin-bottom: 2px;
    color: var(--text);
}

.upload-zone p {
    font-size: 11px;
    color: var(--text-muted);
}

.upload-zone input[type="file"] {
    position: absolute;
    inset: 0;
    opacity: 0;
    cursor: pointer;
}

.upload-zone-sm {
    padding: 20px 12px;
}

/* Form Controls */
.form-group {
    margin-bottom: 12px;
}

.form-label {
    display: block;
    font-size: 11px;
    font-weight: 600;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.04em;
    margin-bottom: 4px;
}

.form-select, .form-input {
    width: 100%;
    padding: 6px 10px;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    font-size: 13px;
    color: var(--text);
    background: var(--surface);
    outline: none;
}

.form-select:focus, .form-input:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 1px var(--accent);
}

/* Buttons */
.btn {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 7px 14px;
    border-radius: var(--radius);
    font-size: 13px;
    font-weight: 600;
    border: none;
    cursor: pointer;
    transition: all var(--transition);
    text-decoration: none;
}

.btn-primary {
    background: var(--accent);
    color: var(--primary);
}

.btn-primary:hover {
    background: var(--accent-hover);
}

.btn-primary:disabled {
    background: var(--border);
    color: var(--text-muted);
    cursor: not-allowed;
}

.btn-outline {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--text);
}

.btn-outline:hover {
    background: var(--surface-alt);
    border-color: var(--border-dark);
}

.btn-sm {
    padding: 4px 10px;
    font-size: 12px;
}

/* Progress */
.progress-bar {
    height: 3px;
    background: var(--border);
    overflow: hidden;
    margin: 10px 0;
}

.progress-bar-fill {
    height: 100%;
    background: var(--accent);
    transition: width 300ms ease;
    width: 0%;
}

/* Status */
.status-badge {
    display: inline-flex;
    align-items: center;
    padding: 2px 8px;
    border-radius: 2px;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.02em;
}

.status-badge.success { background: var(--success-light); color: var(--success); }
.status-badge.warning { background: var(--warning-light); color: #7a5500; }
.status-badge.danger { background: var(--danger-light); color: var(--danger); }

/* Results */
.results-section {
    margin-top: 20px;
}

.results-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 12px;
}

.results-header h3 {
    font-size: 15px;
    font-weight: 700;
}

.results-stats {
    display: flex;
    gap: 12px;
    margin-bottom: 16px;
}

.stat-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 12px 16px;
    flex: 1;
}

.stat-card .stat-value {
    font-size: 24px;
    font-weight: 700;
    color: var(--text);
    line-height: 1.2;
}

.stat-card .stat-label {
    font-size: 10px;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.04em;
    font-weight: 600;
}

/* Crop Grid */
.crops-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 12px;
}

.crop-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
    transition: border-color var(--transition);
}

.crop-card:hover { border-color: var(--border-dark); }

.crop-card-image {
    width: 100%;
    height: 180px;
    object-fit: contain;
    background: #f9f9f9;
    padding: 4px;
    border-bottom: 1px solid var(--border);
}

.crop-card-body {
    padding: 8px 12px;
}

.crop-card-title {
    font-size: 13px;
    font-weight: 700;
}

.crop-card-meta {
    font-size: 11px;
    color: var(--text-muted);
    display: flex;
    align-items: center;
    gap: 8px;
    margin-top: 2px;
}

/* Overlays */
.overlays-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 12px;
}

.overlay-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
}

.overlay-card img { width: 100%; height: auto; display: block; }

.overlay-card-footer {
    padding: 6px 12px;
    border-top: 1px solid var(--border);
    font-size: 12px;
    font-weight: 500;
    color: var(--text-muted);
}

/* Tabs */
.tabs {
    display: flex;
    gap: 0;
    border-bottom: 2px solid var(--border);
    margin-bottom: 16px;
}

.tab-btn {
    padding: 8px 16px;
    background: none;
    border: none;
    font-size: 12px;
    font-weight: 600;
    color: var(--text-muted);
    cursor: pointer;
    border-bottom: 2px solid transparent;
    margin-bottom: -2px;
    text-transform: uppercase;
    letter-spacing: 0.03em;
    transition: all var(--transition);
}

.tab-btn:hover { color: var(--text); }

.tab-btn.active {
    color: var(--text);
    border-bottom-color: var(--accent);
}

.tab-content { display: none; }
.tab-content.active { display: block; }

/* Log area */
.log-area {
    background: #1e1e2e;
    color: #a6e3a1;
    font-family: 'SF Mono', 'Cascadia Code', 'Fira Code', monospace;
    font-size: 11px;
    padding: 12px;
    border-radius: var(--radius);
    max-height: 240px;
    overflow-y: auto;
    line-height: 1.6;
    white-space: pre-wrap;
    border: 1px solid #333;
}

/* File info */
.file-info {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 8px 12px;
    background: var(--surface-alt);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    margin-top: 8px;
}

.file-info-icon {
    width: 28px;
    height: 28px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
}

.file-info-details { flex: 1; }

.file-info-name {
    font-size: 13px;
    font-weight: 600;
}

.file-info-size {
    font-size: 11px;
    color: var(--text-muted);
}

.file-info-remove {
    background: none;
    border: none;
    color: var(--text-muted);
    cursor: pointer;
    padding: 4px;
}

.file-info-remove:hover { color: var(--danger); }

/* Manifest viewer */
.manifest-viewer {
    background: #1e1e2e;
    color: #cdd6f4;
    font-family: 'SF Mono', 'Cascadia Code', monospace;
    font-size: 11px;
    padding: 16px;
    border-radius: var(--radius);
    max-height: 500px;
    overflow: auto;
    line-height: 1.5;
    border: 1px solid #333;
}

/* ========== PAIRED VIEW ========== */
.paired-card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    margin-bottom: 16px;
    overflow: hidden;
}

.paired-card-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 8px 16px;
    background: #f8f9fa;
    border-bottom: 2px solid var(--border);
}

.paired-card-header h4 {
    font-size: 15px;
    font-weight: 700;
    color: var(--text);
}

.paired-card-header .marks-badge {
    background: var(--accent);
    color: var(--primary);
    font-weight: 700;
    font-size: 11px;
    padding: 3px 10px;
    border-radius: 2px;
}

.paired-card-body {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0;
}

.paired-panel {
    padding: 12px 16px;
}

.paired-panel-question {
    border-right: 2px solid var(--border);
    background: white;
}

.paired-panel-answer {
    background: #fafbfc;
}

.paired-panel-label {
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    font-weight: 700;
    margin-bottom: 8px;
    padding-bottom: 4px;
    border-bottom: 1px solid var(--border);
}

.paired-panel-question .paired-panel-label { color: var(--text); }
.paired-panel-answer .paired-panel-label { color: var(--success); }

.paired-panel img {
    width: 100%;
    max-height: 320px;
    object-fit: contain;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    background: white;
}

.answer-text {
    font-size: 13px;
    line-height: 1.6;
    color: var(--text);
}

.answer-text strong {
    color: var(--text);
    font-weight: 700;
}

.mark-codes {
    display: flex;
    flex-wrap: wrap;
    gap: 4px;
    margin-top: 8px;
}

.mark-code {
    background: var(--primary);
    color: var(--accent);
    font-size: 10px;
    font-weight: 700;
    padding: 2px 7px;
    border-radius: 2px;
    font-family: 'SF Mono', monospace;
    letter-spacing: 0.02em;
}

.answer-comments {
    margin-top: 8px;
    font-size: 12px;
    color: var(--text-muted);
    font-style: italic;
    border-top: 1px solid var(--border);
    padding-top: 6px;
}

.match-indicator {
    font-size: 10px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
}

.match-indicator.exact { color: var(--success); }
.match-indicator.number_only { color: var(--warning); }
.match-indicator.unmatched_question { color: var(--danger); }
.match-indicator.unmatched_answer { color: var(--text-muted); }

/* Hidden */
.hidden { display: none !important; }

/* Spinner */
.spinner {
    width: 16px;
    height: 16px;
    border: 2px solid var(--border);
    border-top-color: var(--accent);
    border-radius: 50%;
    animation: spin 0.5s linear infinite;
}

@keyframes spin { to { transform: rotate(360deg); } }

/* Responsive */
@media (max-width: 768px) {
    .app-shell { grid-template-columns: 1fr; }
    .sidebar { display: none; }
    .main-content { padding: 16px; }
    .crops-grid { grid-template-columns: 1fr; }
    .results-stats { flex-direction: column; }
    .paired-card-body { grid-template-columns: 1fr; }
    .paired-panel-question { border-right: none; border-bottom: 2px solid var(--border); }
}


/* Metadata block */
.meta-block {
    margin-top: 10px;
    border: 1px solid var(--border);
    border-radius: var(--radius);
    overflow: hidden;
}

.meta-row {
    display: flex;
    border-bottom: 1px solid var(--border);
    font-size: 11px;
    line-height: 1.4;
}

.meta-row:last-child { border-bottom: none; }

.meta-key {
    flex: 0 0 80px;
    padding: 4px 8px;
    background: var(--surface-alt);
    font-weight: 700;
    color: var(--text-muted);
    text-transform: uppercase;
    font-size: 10px;
    letter-spacing: 0.03em;
    border-right: 1px solid var(--border);
}

.meta-val {
    flex: 1;
    padding: 4px 8px;
    color: var(--text);
    word-break: break-word;
}


/* Metadata Panel (expandable per question) */
.meta-panel {
    border-top: 2px solid var(--border);
    padding: 12px 16px;
    background: #f8f9fa;
}

.meta-panel-tabs {
    display: flex;
    gap: 0;
    border-bottom: 1px solid var(--border);
    margin-bottom: 10px;
}

.meta-tab-btn {
    padding: 5px 12px;
    background: none;
    border: none;
    font-size: 11px;
    font-weight: 600;
    color: var(--text-muted);
    cursor: pointer;
    border-bottom: 2px solid transparent;
    margin-bottom: -1px;
    text-transform: uppercase;
    letter-spacing: 0.04em;
}

.meta-tab-btn:hover { color: var(--text); }
.meta-tab-btn.active { color: var(--text); border-bottom-color: var(--accent); }

.meta-view { display: none; }
.meta-view.active { display: block; }

.meta-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 12px;
}

.meta-table th {
    text-align: left;
    padding: 6px 10px;
    background: var(--primary);
    color: var(--accent);
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    font-weight: 700;
}

.meta-table td {
    padding: 5px 10px;
    border-bottom: 1px solid var(--border);
    vertical-align: top;
}

.meta-table td:first-child {
    font-weight: 600;
    color: var(--text-muted);
    width: 140px;
    white-space: nowrap;
}

.meta-table code {
    font-family: 'SF Mono', monospace;
    font-size: 11px;
    background: #eef0f5;
    padding: 1px 4px;
    border-radius: 2px;
    word-break: break-all;
}

.meta-json {
    background: #1e1e2e;
    color: #cdd6f4;
    font-family: 'SF Mono', monospace;
    font-size: 11px;
    padding: 12px;
    border-radius: var(--radius);
    max-height: 300px;
    overflow: auto;
    line-height: 1.4;
    white-space: pre-wrap;
    border: 1px solid #333;
    margin: 0;
}


/* ============================================
   LIGHTBOX / IMAGE POPUP
   ============================================ */
.lightbox-overlay {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background: rgba(0, 0, 0, 0.85);
    z-index: 9999;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    cursor: zoom-out;
}

.lightbox-overlay.active {
    display: flex;
}

.lightbox-close {
    position: absolute;
    top: 20px;
    right: 30px;
    font-size: 36px;
    color: #fff;
    background: none;
    border: none;
    cursor: pointer;
    z-index: 10001;
    line-height: 1;
    opacity: 0.8;
    transition: opacity 0.2s;
}

.lightbox-close:hover {
    opacity: 1;
}

.lightbox-content {
    max-width: 90vw;
    max-height: 85vh;
    display: flex;
    align-items: center;
    justify-content: center;
}

.lightbox-content img {
    max-width: 100%;
    max-height: 85vh;
    object-fit: contain;
    border-radius: 4px;
    box-shadow: 0 4px 40px rgba(0, 0, 0, 0.5);
}

.lightbox-caption {
    color: #ccc;
    font-size: 13px;
    margin-top: 12px;
    text-align: center;
    max-width: 80vw;
    word-break: break-all;
}

/* Make crop/overlay images clickable */
.crop-card-image,
.overlay-card img,
.paired-panel img {
    cursor: zoom-in;
    transition: opacity 0.15s;
}

.crop-card-image:hover,
.overlay-card img:hover,
.paired-panel img:hover {
    opacity: 0.85;
}

-------------------------------------------------------

/**
 * MistakeMap Question Paper Parser — Web UI
 */
(function () {
    'use strict';

    // --- State ---
    let selectedFile = null;
    let currentManifest = null;
    let currentIngestionId = null;
    let pairQpFile = null;
    let pairMsFile = null;
    let currentPairedManifest = null;

    // --- DOM refs (single parse) ---
    const uploadZone = document.getElementById('upload-zone');
    const fileInput = document.getElementById('file-input');
    const fileInfo = document.getElementById('file-info');
    const fileName = document.getElementById('file-name');
    const fileSize = document.getElementById('file-size');
    const fileRemove = document.getElementById('file-remove');
    const configSelect = document.getElementById('config-select');
    const dpiSelect = document.getElementById('dpi-select');
    const overlaysSelect = document.getElementById('overlays-select');
    const parseBtn = document.getElementById('parse-btn');

    // --- DOM refs (paired) ---
    const pairQpZone = document.getElementById('pair-qp-zone');
    const pairQpInput = document.getElementById('pair-qp-input');
    const pairQpInfo = document.getElementById('pair-qp-info');
    const pairQpName = document.getElementById('pair-qp-name');
    const pairQpSize = document.getElementById('pair-qp-size');
    const pairQpRemove = document.getElementById('pair-qp-remove');
    const pairMsZone = document.getElementById('pair-ms-zone');
    const pairMsInput = document.getElementById('pair-ms-input');
    const pairMsInfo = document.getElementById('pair-ms-info');
    const pairMsName = document.getElementById('pair-ms-name');
    const pairMsSize = document.getElementById('pair-ms-size');
    const pairMsRemove = document.getElementById('pair-ms-remove');
    const pairConfigSelect = document.getElementById('pair-config-select');
    const pairDpiSelect = document.getElementById('pair-dpi-select');
    const pairBtn = document.getElementById('pair-btn');

    // --- DOM refs (shared) ---
    const processingCard = document.getElementById('processing-card');
    const processingStatus = document.getElementById('processing-status');
    const progressFill = document.getElementById('progress-fill');
    const logArea = document.getElementById('log-area');
    const resultsSection = document.getElementById('results-section');
    const pairedResultsSection = document.getElementById('paired-results-section');

    // --- Navigation ---
    document.querySelectorAll('.nav-item[data-page]').forEach(item => {
        item.addEventListener('click', () => {
            document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active'));
            item.classList.add('active');
            const page = item.dataset.page;
            document.getElementById('section-parser').classList.toggle('hidden', page !== 'parser');
            document.getElementById('section-pair').classList.toggle('hidden', page !== 'pair');
            if (page === 'parser') {
                document.getElementById('page-title').textContent = 'Parse Question Paper';
                document.getElementById('page-subtitle').textContent = 'Upload an exam paper PDF, select the exam board, and extract individual question crops.';
            } else if (page === 'pair') {
                document.getElementById('page-title').textContent = 'Pair Question & Answer';
                document.getElementById('page-subtitle').textContent = 'Upload both the question paper and mark scheme to see them mapped side-by-side.';
            }
        });
    });

    // --- Single parse: File upload ---
    uploadZone.addEventListener('dragover', (e) => { e.preventDefault(); uploadZone.classList.add('dragover'); });
    uploadZone.addEventListener('dragleave', () => { uploadZone.classList.remove('dragover'); });
    uploadZone.addEventListener('drop', (e) => {
        e.preventDefault(); uploadZone.classList.remove('dragover');
        if (e.dataTransfer.files.length && e.dataTransfer.files[0].type === 'application/pdf') setFile(e.dataTransfer.files[0]);
    });
    fileInput.addEventListener('change', () => { if (fileInput.files.length) setFile(fileInput.files[0]); });
    fileRemove.addEventListener('click', clearFile);

    function setFile(file) {
        selectedFile = file;
        fileName.textContent = file.name;
        fileSize.textContent = fmt(file.size);
        fileInfo.classList.remove('hidden');
        uploadZone.style.display = 'none';
        parseBtn.disabled = false;
    }
    function clearFile() {
        selectedFile = null; fileInput.value = '';
        fileInfo.classList.add('hidden'); uploadZone.style.display = '';
        parseBtn.disabled = true;
    }

    // --- Paired: File uploads ---
    pairQpInput.addEventListener('change', () => { if (pairQpInput.files.length) setPairFile('qp', pairQpInput.files[0]); });
    pairMsInput.addEventListener('change', () => { if (pairMsInput.files.length) setPairFile('ms', pairMsInput.files[0]); });
    pairQpRemove.addEventListener('click', () => clearPairFile('qp'));
    pairMsRemove.addEventListener('click', () => clearPairFile('ms'));

    function setPairFile(type, file) {
        if (type === 'qp') {
            pairQpFile = file;
            pairQpName.textContent = file.name;
            pairQpSize.textContent = fmt(file.size);
            pairQpInfo.classList.remove('hidden');
            pairQpZone.style.display = 'none';
        } else {
            pairMsFile = file;
            pairMsName.textContent = file.name;
            pairMsSize.textContent = fmt(file.size);
            pairMsInfo.classList.remove('hidden');
            pairMsZone.style.display = 'none';
        }
        pairBtn.disabled = !(pairQpFile && pairMsFile);
    }
    function clearPairFile(type) {
        if (type === 'qp') {
            pairQpFile = null; pairQpInput.value = '';
            pairQpInfo.classList.add('hidden'); pairQpZone.style.display = '';
        } else {
            pairMsFile = null; pairMsInput.value = '';
            pairMsInfo.classList.add('hidden'); pairMsZone.style.display = '';
        }
        pairBtn.disabled = !(pairQpFile && pairMsFile);
    }

    // --- Single parse button ---
    parseBtn.addEventListener('click', async () => {
        if (!selectedFile) return;
        const formData = new FormData();
        formData.append('pdf', selectedFile);
        formData.append('config', configSelect.value);
        formData.append('dpi', dpiSelect.value);
        formData.append('overlays', overlaysSelect.value);
        showProcessing();
        try {
            const resp = await fetch('/api/parse', { method: 'POST', body: formData });
            const data = await resp.json();
            finishProcessing(data.success);
            logArea.textContent = data.log || data.error || '';
            if (data.success) {
                currentIngestionId = data.ingestion_id;
                currentManifest = data.manifest;
                showSingleResults(data);
            }
        } catch (err) {
            finishProcessing(false);
            logArea.textContent = 'Network error: ' + err.message;
        }
    });

    // --- Pair button ---
    pairBtn.addEventListener('click', async () => {
        if (!pairQpFile || !pairMsFile) return;
        const formData = new FormData();
        formData.append('question_paper', pairQpFile);
        formData.append('mark_scheme', pairMsFile);
        formData.append('config', pairConfigSelect.value);
        formData.append('dpi', pairDpiSelect.value);
        formData.append('overlays', 'yes');
        showProcessing();
        try {
            const resp = await fetch('/api/parse-pair', { method: 'POST', body: formData });
            const data = await resp.json();
            finishProcessing(data.success);
            logArea.textContent = data.log || data.error || '';
            if (data.success) {
                currentIngestionId = data.ingestion_id;
                currentPairedManifest = data.paired_manifest;
                showPairedResults(data);
            }
        } catch (err) {
            finishProcessing(false);
            logArea.textContent = 'Network error: ' + err.message;
        }
    });

    // --- Processing UI ---
    function showProcessing() {
        processingCard.classList.remove('hidden');
        resultsSection.classList.add('hidden');
        pairedResultsSection.classList.add('hidden');
        processingStatus.textContent = 'Running';
        processingStatus.className = 'status-badge warning';
        logArea.textContent = 'Starting...\n';
        progressFill.style.width = '30%';
    }
    function finishProcessing(success) {
        progressFill.style.width = '100%';
        processingStatus.textContent = success ? 'Complete' : 'Error';
        processingStatus.className = 'status-badge ' + (success ? 'success' : 'danger');
    }

    // --- Show single parse results ---
    function showSingleResults(data) {
        resultsSection.classList.remove('hidden');
        const manifest = data.manifest;
        const totalRegions = manifest.pages.reduce((s, p) => s + p.regions.length, 0);
        document.getElementById('results-stats').innerHTML = `
            <div class="stat-card"><div class="stat-value">${manifest.pages.length}</div><div class="stat-label">Pages</div></div>
            <div class="stat-card"><div class="stat-value">${totalRegions}</div><div class="stat-label">Questions</div></div>
        `;
        const cropsGrid = document.getElementById('crops-grid');
        cropsGrid.innerHTML = '';
        (data.crops || []).forEach(crop => {
            const card = document.createElement('div');
            card.className = 'crop-card';
            card.innerHTML = `
                <img class="crop-card-image" src="/api/output/${data.ingestion_id}/crops/${crop.filename}" alt="${crop.filename}">
                <div class="crop-card-body"><div class="crop-card-title">Q${crop.question_number}</div><div class="crop-card-meta"><span class="status-badge ${crop.confidence>=0.9?'success':crop.confidence>=0.7?'warning':'danger'}">${(crop.confidence*100).toFixed(0)}%</span><span>p${crop.page}</span></div></div>
            `;
            cropsGrid.appendChild(card);
        });
        const overlaysGrid = document.getElementById('overlays-grid');
        overlaysGrid.innerHTML = '';
        (data.overlays || []).forEach(o => {
            overlaysGrid.innerHTML += `<div class="overlay-card"><img src="/api/output/${data.ingestion_id}/debug_overlays/${o}" loading="lazy"><div class="overlay-card-footer">${o}</div></div>`;
        });
        document.getElementById('manifest-viewer').textContent = JSON.stringify(manifest, null, 2);
    }

    // --- Show paired results ---
    function showPairedResults(data) {
        pairedResultsSection.classList.remove('hidden');
        const pm = data.paired_manifest;
        const stats = pm.match_stats || {};
        document.getElementById('paired-stats').innerHTML = `
            <div class="stat-card"><div class="stat-value">${pm.total_questions || 0}</div><div class="stat-label">Total Questions</div></div>
            <div class="stat-card"><div class="stat-value">${stats.exact || 0}</div><div class="stat-label">Exact Matches</div></div>
            <div class="stat-card"><div class="stat-value">${stats.unmatched_question || 0}</div><div class="stat-label">No Answer Found</div></div>
            <div class="stat-card"><div class="stat-value" style="font-size:11px;word-break:break-all;">${pm.source_paper_id || '—'}</div><div class="stat-label">Source Paper ID</div></div>
        `;

        const grid = document.getElementById('paired-grid');
        grid.innerHTML = '';
        (pm.questions || []).forEach((q, idx) => {
            const qm = q.question_metadata || {};
            const am = q.answer_metadata || {};

            const cropImg = (qm.crop_paths && qm.crop_paths.length)
                ? `<img src="/api/output/${data.ingestion_id}/${qm.crop_paths[0]}" alt="${q.label}">`
                : '<p style="color:var(--text-muted);font-size:12px;">No crop available</p>';

            const msCropImg = am.crop_path
                ? `<img src="/api/output/${data.ingestion_id}/${am.crop_path}" alt="MS ${q.label}">`
                : '<p style="color:var(--text-muted);font-size:12px;">No MS crop</p>';

            const markCodesHtml = (am.mark_codes || []).map(m => `<span class="mark-code">${m}</span>`).join('');

            // Build metadata JSON for the modal
            const metaJson = JSON.stringify({question_metadata: qm, answer_metadata: am}, null, 2);
            const metaId = 'meta-panel-' + idx;

            const card = document.createElement('div');
            card.className = 'paired-card';
            card.innerHTML = `
                <div class="paired-card-header">
                    <h4>${q.label}</h4>
                    <div style="display:flex;align-items:center;gap:10px;">
                        <button class="btn btn-outline btn-sm meta-toggle-btn" data-target="${metaId}">Metadata</button>
                        <span class="match-indicator ${q.match_quality}">${q.match_quality.replace(/_/g,' ')}</span>
                        <span class="marks-badge">${am.total_marks || qm.marks_available || '?'} mark${(am.total_marks||0)!==1?'s':''}</span>
                    </div>
                </div>
                <div class="paired-card-body">
                    <div class="paired-panel paired-panel-question">
                        <div class="paired-panel-label">Question (p${(qm.pages||[]).join(',')||'?'})</div>
                        ${cropImg}
                    </div>
                    <div class="paired-panel paired-panel-answer">
                        <div class="paired-panel-label">Mark Scheme</div>
                        ${msCropImg}
                        <div class="mark-codes" style="margin-top:8px;">${markCodesHtml}</div>
                    </div>
                </div>
                <div class="meta-panel hidden" id="${metaId}">
                    <div class="meta-panel-tabs">
                        <button class="meta-tab-btn active" data-view="table">Table</button>
                        <button class="meta-tab-btn" data-view="json">JSON</button>
                    </div>
                    <div class="meta-view meta-view-table active">
                        <table class="meta-table">
                            <thead><tr><th colspan="2">Question Metadata</th></tr></thead>
                            <tbody>
                                <tr><td>Question ID</td><td><code>${q.question_id}</code></td></tr>
                                <tr><td>Label</td><td>${q.label}</td></tr>
                                <tr><td>Pages</td><td>${(qm.pages||[]).join(', ')}</td></tr>
                                <tr><td>Marks (from paper)</td><td>${qm.marks_available || '—'}</td></tr>
                                <tr><td>Confidence</td><td>${((qm.confidence||0)*100).toFixed(0)}%</td></tr>
                                <tr><td>Crop Path</td><td><code>${(qm.crop_paths||[])[0] || '—'}</code></td></tr>
                                <tr><td>Text</td><td>${escHtml(qm.text) || '—'}</td></tr>
                            </tbody>
                            <thead><tr><th colspan="2">Answer Metadata</th></tr></thead>
                            <tbody>
                                <tr><td>Answer Text</td><td>${escHtml(am.text) || '—'}</td></tr>
                                <tr><td>Mark Codes</td><td>${(am.mark_codes||[]).join(', ') || '—'}</td></tr>
                                <tr><td>Total Marks</td><td>${am.total_marks || 0}</td></tr>
                                <tr><td>Method</td><td>${am.marking_method || '—'}</td></tr>
                                <tr><td>Comments</td><td>${escHtml(am.comments) || '—'}</td></tr>
                                <tr><td>MS Crop Path</td><td><code>${am.crop_path || '—'}</code></td></tr>
                            </tbody>
                        </table>
                    </div>
                    <div class="meta-view meta-view-json">
                        <pre class="meta-json">${escHtml(metaJson)}</pre>
                    </div>
                </div>
            `;
            grid.appendChild(card);
        });

        // Wire up metadata toggle buttons
        grid.querySelectorAll('.meta-toggle-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const panel = document.getElementById(btn.dataset.target);
                panel.classList.toggle('hidden');
                btn.textContent = panel.classList.contains('hidden') ? 'Metadata' : 'Hide';
            });
        });

        // Wire up meta panel table/json tabs
        grid.querySelectorAll('.meta-tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const panel = btn.closest('.meta-panel');
                panel.querySelectorAll('.meta-tab-btn').forEach(b => b.classList.remove('active'));
                panel.querySelectorAll('.meta-view').forEach(v => v.classList.remove('active'));
                btn.classList.add('active');
                panel.querySelector('.meta-view-' + btn.dataset.view).classList.add('active');
            });
        });

        // Overlays
        const oGrid = document.getElementById('paired-overlays-grid');
        oGrid.innerHTML = '';
        (data.overlays || []).forEach(o => {
            oGrid.innerHTML += `<div class="overlay-card"><img src="/api/output/${data.ingestion_id}/debug_overlays/${o}" loading="lazy"><div class="overlay-card-footer">${o}</div></div>`;
        });

        // JSON
        document.getElementById('paired-json-viewer').textContent = JSON.stringify(pm, null, 2);
    }

    // --- Tabs ---
    document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
            const parent = btn.closest('.results-section');
            parent.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            parent.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
            btn.classList.add('active');
            parent.querySelector('#tab-' + btn.dataset.tab).classList.add('active');
        });
    });

    // --- Downloads ---
    document.getElementById('download-manifest-btn').addEventListener('click', () => {
        if (!currentManifest) return;
        download(JSON.stringify(currentManifest, null, 2), `manifest_${currentIngestionId}.json`);
    });
    document.getElementById('download-paired-btn').addEventListener('click', () => {
        if (!currentPairedManifest) return;
        download(JSON.stringify(currentPairedManifest, null, 2), `paired_manifest_${currentIngestionId}.json`);
    });
    document.getElementById('generate-pdf-btn').addEventListener('click', () => {
        if (!currentIngestionId) return;
        window.open(`/api/generate-pdf/${currentIngestionId}`, '_blank');
    });

    // --- Helpers ---
    function fmt(bytes) {
        if (bytes < 1024) return bytes + ' B';
        if (bytes < 1048576) return (bytes / 1024).toFixed(1) + ' KB';
        return (bytes / 1048576).toFixed(1) + ' MB';
    }
    function escHtml(str) {
        if (!str) return '';
        return str.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
    }
    function download(content, filename) {
        const blob = new Blob([content], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a'); a.href = url; a.download = filename; a.click();
        URL.revokeObjectURL(url);
    }

    // --- Lightbox / Image Popup ---
    const lightboxOverlay = document.getElementById('lightbox-overlay');
    const lightboxImg = document.getElementById('lightbox-img');
    const lightboxCaption = document.getElementById('lightbox-caption');
    const lightboxClose = document.getElementById('lightbox-close');

    function openLightbox(src, caption) {
        lightboxImg.src = src;
        lightboxCaption.textContent = caption || '';
        lightboxOverlay.classList.add('active');
        document.body.style.overflow = 'hidden';
    }

    function closeLightbox() {
        lightboxOverlay.classList.remove('active');
        lightboxImg.src = '';
        document.body.style.overflow = '';
    }

    lightboxClose.addEventListener('click', closeLightbox);
    lightboxOverlay.addEventListener('click', (e) => {
        if (e.target === lightboxOverlay) closeLightbox();
    });
    document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape' && lightboxOverlay.classList.contains('active')) closeLightbox();
    });

    // Delegate click events on any image within results sections
    document.addEventListener('click', (e) => {
        const img = e.target.closest('.crop-card-image, .overlay-card img, .paired-panel img');
        if (img) {
            e.preventDefault();
            const caption = img.alt || img.closest('.crop-card-body, .overlay-card-footer, .paired-panel-label')?.textContent || '';
            openLightbox(img.src, caption);
        }
    });
})();
--------------------------

<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<style>
@page {
    size: A4;
    margin: 1.5cm 1.2cm 2.5cm 1.5cm;

    @top-center {
        content: counter(page);
        font-size: 10pt;
        font-family: Arial, sans-serif;
    }

    @top-right {
        content: "Do not write\Aoutside the\Abox";
        font-size: 7pt;
        font-family: Arial, sans-serif;
        font-style: italic;
        color: #666;
        white-space: pre-wrap;
        text-align: right;
    }

    @bottom-right {
        content: "Turn over \25B6";
        font-size: 9pt;
        font-family: Arial, sans-serif;
        font-weight: bold;
    }
}

@page :first {
    @top-center { content: none; }
    @top-right { content: none; }
    @bottom-right { content: none; }
}

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
    font-family: Arial, Helvetica, sans-serif;
    font-size: 11pt;
    line-height: 1.4;
    color: #000;
}

/* ============================================
   COVER PAGE
   ============================================ */
.cover-page {
    page-break-after: always;
    position: relative;
    padding: 0;
}

.cover-candidate-box {
    border: 2px solid #000;
    padding: 15px 20px;
    margin-bottom: 20px;
    width: 65%;
}

.cover-candidate-box p {
    font-size: 9pt;
    margin-bottom: 8px;
}

.cover-candidate-box .field-row {
    display: flex;
    align-items: center;
    margin-bottom: 10px;
}

.cover-candidate-box .field-label {
    font-size: 10pt;
    min-width: 140px;
}

.cover-candidate-box .field-boxes {
    display: flex;
    gap: 2px;
}

.cover-candidate-box .field-box {
    width: 24px;
    height: 24px;
    border: 1px solid #000;
    display: inline-block;
}

.cover-candidate-box .field-line {
    flex: 1;
    border-bottom: 1px solid #000;
    margin-left: 10px;
    min-width: 200px;
}

.cover-candidate-box .signature-section {
    margin-top: 10px;
    font-size: 9pt;
}

.cover-title-section {
    margin: 25px 0 15px 0;
}

.cover-title-section .gcse {
    font-size: 32pt;
    font-weight: bold;
    line-height: 1.1;
}

.cover-title-section .mathematics {
    font-size: 32pt;
    font-weight: bold;
    line-height: 1.1;
}

.cover-tier-line {
    font-size: 14pt;
    margin-top: 10px;
    margin-bottom: 15px;
}

.cover-time-line {
    font-size: 11pt;
    font-weight: bold;
    margin-bottom: 20px;
    text-align: center;
}

/* Examiner's Use table on cover page */
.examiner-table {
    position: absolute;
    top: 240px;
    right: 0;
    border-collapse: collapse;
    font-size: 8pt;
    width: 130px;
}

.examiner-table caption {
    font-weight: bold;
    font-size: 8pt;
    margin-bottom: 3px;
    text-align: center;
}

.examiner-table th,
.examiner-table td {
    border: 1px solid #000;
    padding: 3px 8px;
    text-align: center;
}

/* Cover sections */
.cover-section {
    margin-bottom: 12px;
}

.cover-section h3 {
    font-size: 11pt;
    font-weight: bold;
    margin-bottom: 4px;
}

.cover-section ul {
    list-style-type: disc;
    margin-left: 20px;
    font-size: 10pt;
}

.cover-section ul li {
    margin-bottom: 3px;
    line-height: 1.3;
}

.cover-section p {
    font-size: 10pt;
    margin-bottom: 3px;
}

.cover-separator {
    border: none;
    border-top: 1px solid #000;
    margin: 15px 0;
}

/* ============================================
   QUESTION PAGES
   ============================================ */

/* Instruction bar at top of first question page */
.answer-all-instruction {
    text-align: center;
    font-size: 10pt;
    font-weight: bold;
    margin-bottom: 12px;
    padding-bottom: 8px;
    border-bottom: 2px solid #000;
}

/* Question blocks */
.question-block {
    margin-bottom: 12px;
    page-break-inside: avoid;
}

.question-header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    margin-bottom: 4px;
}

.question-label {
    font-size: 12pt;
    font-weight: bold;
}

.question-marks {
    font-size: 10pt;
    font-weight: bold;
}

.question-image {
    width: 100%;
    max-width: 100%;
    height: auto;
    display: block;
    margin: 4px 0 8px 0;
}

/* End of questions */
.end-of-questions {
    text-align: center;
    font-size: 11pt;
    font-weight: bold;
    margin-top: 30px;
    page-break-before: avoid;
}
</style>
</head>
<body>

<!-- ============================================
     COVER PAGE
     ============================================ -->
<div class="cover-page">

    <!-- Candidate Information Box -->
    <div class="cover-candidate-box">
        <p>Please write clearly in block capitals.</p>

        <div class="field-row">
            <span class="field-label">Centre number</span>
            <div class="field-boxes">
                <span class="field-box"></span>
                <span class="field-box"></span>
                <span class="field-box"></span>
                <span class="field-box"></span>
                <span class="field-box"></span>
            </div>
            <span class="field-label" style="margin-left: 30px;">Candidate number</span>
            <div class="field-boxes">
                <span class="field-box"></span>
                <span class="field-box"></span>
                <span class="field-box"></span>
                <span class="field-box"></span>
            </div>
        </div>

        <div class="field-row">
            <span class="field-label">Surname</span>
            <span class="field-line"></span>
        </div>

        <div class="field-row">
            <span class="field-label">Forename(s)</span>
            <span class="field-line"></span>
        </div>

        <div class="field-row signature-section">
            <span class="field-label">Candidate signature</span>
            <span class="field-line"></span>
        </div>
        <p style="font-size: 8pt; margin-left: 140px;">I declare this is my own work.</p>
    </div>

    <!-- Title Section -->
    <div class="cover-title-section">
        <div class="gcse">GCSE</div>
        <div class="mathematics">MATHEMATICS</div>
    </div>

    <div class="cover-tier-line">{{ paper_title }}</div>

    <div class="cover-time-line">Time allowed:</div>

    <!-- Examiner's Use Table -->
    <table class="examiner-table">
        <caption>For Examiner's Use</caption>
        <tr><th>Pages</th><th>Mark</th></tr>
        <tr><th>TOTAL</th><td></td></tr>
    </table>

    <!-- Materials Section -->
    <div class="cover-section">
        <h3>Materials</h3>
        <p>For this paper you must have:</p>
    </div>

    <!-- Instructions Section -->
    <div class="cover-section">
        <h3>Instructions</h3>
        <ul>
            <li>Use black ink or black ball-point pen. Draw diagrams in pencil.</li>
            <li>Fill in the boxes at the top of this page.</li>
            <li>Answer <strong>all</strong> questions.</li>
            <li>You must answer the questions in the spaces provided. Do not write outside the box around each page or on blank pages.</li>
            <li>If you need extra space for your answer(s), use the lined pages at the end of this book. Write the question number against your answer(s).</li>
            <li>Do all rough work in this book. Cross through any work you do not want to be marked.</li>
        </ul>
    </div>

    <!-- Information Section -->
    <div class="cover-section">
        <h3>Information</h3>
        <ul>
            <li>The marks for questions are shown in brackets.</li>
            <li>The maximum mark for this paper is {{ total_marks }}.</li>
            <li>You may ask for more answer paper, graph paper and tracing paper. These must be tagged securely to this answer book.</li>
        </ul>
    </div>

    <!-- Advice Section -->
    <div class="cover-section">
        <h3>Advice</h3>
        <p>In all calculations, show clearly how you work out your answer.</p>
    </div>

    <hr class="cover-separator">
</div>

<!-- ============================================
     QUESTION PAGES
     ============================================ -->

<div class="answer-all-instruction">
    Answer <strong>all</strong> questions in the spaces provided.
</div>

{% for question in questions %}
<div class="question-block">
    <div class="question-header">
        <span class="question-label">{{ question.label }}</span>
        {% if question.marks > 0 %}
        <span class="question-marks">[{{ question.marks }} mark{{ 's' if question.marks != 1 else '' }}]</span>
        {% endif %}
    </div>
    <img class="question-image" src="file://{{ question.crop_abs_path }}" />
</div>
{% endfor %}

<div class="end-of-questions">
    END OF QUESTIONS
</div>

</body>
</html>
-----------------------------

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MistakeMap — Question Paper Parser</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="/static/css/style.css">
</head>
<body>
<div class="app-shell">
    <!-- Sidebar -->
    <aside class="sidebar">
        <div class="sidebar-brand">
            <h1>MistakeMap</h1>
            <span>Paper Parser</span>
        </div>
        <nav class="sidebar-nav">
            <div class="nav-section">
                <div class="nav-section-title">Tools</div>
                <a class="nav-item active" data-page="parser">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                    Parse Paper
                </a>
                <a class="nav-item" data-page="pair">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4"/></svg>
                    Pair Q &amp; A
                </a>
                <a class="nav-item" data-page="history">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                    History
                </a>
            </div>
        </nav>
    </aside>

    <!-- Main Content -->
    <main class="main-content">
        <!-- Page Header -->
        <div class="page-header">
            <h2 id="page-title">Parse Question Paper</h2>
            <p id="page-subtitle">Upload an exam paper PDF, select the exam board, and extract individual question crops.</p>
        </div>

        <!-- ========== PARSE PAPER (single) ========== -->
        <section id="section-parser">
            <div class="card" id="upload-card">
                <div class="card-header">
                    <h3>Upload &amp; Configure</h3>
                </div>
                <div class="card-body">
                    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem;">
                        <div>
                            <div class="upload-zone" id="upload-zone">
                                <div class="upload-zone-icon">
                                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"/></svg>
                                </div>
                                <h4>Drop Question Paper PDF here</h4>
                                <p>Supports AQA, Edexcel, and OCR exam papers</p>
                                <input type="file" id="file-input" accept=".pdf">
                            </div>
                            <div class="file-info hidden" id="file-info">
                                <div class="file-info-icon">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" fill="none" viewBox="0 0 24 24" stroke="#ef4444" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M7 21h10a2 2 0 002-2V9.414a1 1 0 00-.293-.707l-5.414-5.414A1 1 0 0012.586 3H7a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg>
                                </div>
                                <div class="file-info-details">
                                    <div class="file-info-name" id="file-name"></div>
                                    <div class="file-info-size" id="file-size"></div>
                                </div>
                                <button class="file-info-remove" id="file-remove" title="Remove file">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                                </button>
                            </div>
                        </div>
                        <div>
                            <div class="form-group">
                                <label class="form-label">Exam Board</label>
                                <select class="form-select" id="config-select">
                                    <option value="aqa">AQA</option>
                                    <option value="edexcel">Edexcel (Pearson)</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label class="form-label">Render DPI</label>
                                <select class="form-select" id="dpi-select">
                                    <option value="300" selected>300 (recommended)</option>
                                    <option value="200">200 (faster)</option>
                                    <option value="150">150 (draft)</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label class="form-label">Debug Overlays</label>
                                <select class="form-select" id="overlays-select">
                                    <option value="yes" selected>Generate (recommended for QA)</option>
                                    <option value="no">Skip</option>
                                </select>
                            </div>
                            <button class="btn btn-primary" id="parse-btn" disabled>
                                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                                Parse Paper
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========== PAIR Q & A ========== -->
        <section id="section-pair" class="hidden">
            <div class="card">
                <div class="card-header">
                    <h3>Upload Question Paper + Mark Scheme</h3>
                </div>
                <div class="card-body">
                    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem;">
                        <!-- Left: Two upload zones -->
                        <div>
                            <div class="form-group">
                                <label class="form-label">Question Paper PDF</label>
                                <div class="upload-zone upload-zone-sm" id="pair-qp-zone">
                                    <div class="upload-zone-icon" style="width:36px;height:36px;"><svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" width="20" height="20"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg></div>
                                    <h4 style="font-size:0.85rem;">Drop question paper here</h4>
                                    <input type="file" id="pair-qp-input" accept=".pdf">
                                </div>
                                <div class="file-info hidden" id="pair-qp-info">
                                    <div class="file-info-icon"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke="#2563eb" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M7 21h10a2 2 0 002-2V9.414a1 1 0 00-.293-.707l-5.414-5.414A1 1 0 0012.586 3H7a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg></div>
                                    <div class="file-info-details">
                                        <div class="file-info-name" id="pair-qp-name"></div>
                                        <div class="file-info-size" id="pair-qp-size"></div>
                                    </div>
                                    <button class="file-info-remove" id="pair-qp-remove"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg></button>
                                </div>
                            </div>
                            <div class="form-group">
                                <label class="form-label">Mark Scheme PDF</label>
                                <div class="upload-zone upload-zone-sm" id="pair-ms-zone">
                                    <div class="upload-zone-icon" style="width:36px;height:36px;"><svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2" width="20" height="20"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/></svg></div>
                                    <h4 style="font-size:0.85rem;">Drop mark scheme here</h4>
                                    <input type="file" id="pair-ms-input" accept=".pdf">
                                </div>
                                <div class="file-info hidden" id="pair-ms-info">
                                    <div class="file-info-icon"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke="#10b981" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/></svg></div>
                                    <div class="file-info-details">
                                        <div class="file-info-name" id="pair-ms-name"></div>
                                        <div class="file-info-size" id="pair-ms-size"></div>
                                    </div>
                                    <button class="file-info-remove" id="pair-ms-remove"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg></button>
                                </div>
                            </div>
                        </div>
                        <!-- Right: Config + Button -->
                        <div>
                            <div class="form-group">
                                <label class="form-label">Exam Board</label>
                                <select class="form-select" id="pair-config-select">
                                    <option value="aqa">AQA</option>
                                    <option value="edexcel">Edexcel (Pearson)</option>
                                </select>
                            </div>
                            <div class="form-group">
                                <label class="form-label">Render DPI</label>
                                <select class="form-select" id="pair-dpi-select">
                                    <option value="300" selected>300 (recommended)</option>
                                    <option value="200">200 (faster)</option>
                                    <option value="150">150 (draft)</option>
                                </select>
                            </div>
                            <button class="btn btn-primary" id="pair-btn" disabled>
                                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M8 7h12m0 0l-4-4m4 4l-4 4m0 6H4m0 0l4 4m-4-4l4-4"/></svg>
                                Parse &amp; Pair
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========== PROCESSING (shared) ========== -->
        <div class="card hidden" id="processing-card" style="margin-top: 1.5rem;">
            <div class="card-header">
                <h3>Processing</h3>
                <span class="status-badge warning" id="processing-status">Running</span>
            </div>
            <div class="card-body">
                <div class="progress-bar">
                    <div class="progress-bar-fill" id="progress-fill"></div>
                </div>
                <div class="log-area" id="log-area">Waiting for output...</div>
            </div>
        </div>

        <!-- ========== RESULTS (single parse) ========== -->
        <div class="results-section hidden" id="results-section">
            <div class="results-header">
                <h3>Results</h3>
                <button class="btn btn-outline btn-sm" id="download-manifest-btn">
                    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
                    Download Manifest
                </button>
            </div>
            <div class="results-stats" id="results-stats"></div>
            <div class="tabs">
                <button class="tab-btn active" data-tab="crops">Cropped Questions</button>
                <button class="tab-btn" data-tab="overlays">Debug Overlays</button>
                <button class="tab-btn" data-tab="manifest">Manifest JSON</button>
            </div>
            <div class="tab-content active" id="tab-crops">
                <div class="crops-grid" id="crops-grid"></div>
            </div>
            <div class="tab-content" id="tab-overlays">
                <div class="overlays-grid" id="overlays-grid"></div>
            </div>
            <div class="tab-content" id="tab-manifest">
                <div class="manifest-viewer" id="manifest-viewer"></div>
            </div>
        </div>

        <!-- ========== PAIRED RESULTS ========== -->
        <div class="results-section hidden" id="paired-results-section">
            <div class="results-header">
                <h3>Paired Results — Question &amp; Answer Mapping</h3>
                <div style="display:flex;gap:8px;">
                    <button class="btn btn-primary btn-sm" id="generate-pdf-btn">
                        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M7 21h10a2 2 0 002-2V9.414a1 1 0 00-.293-.707l-5.414-5.414A1 1 0 0012.586 3H7a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg>
                        Generate Question PDF
                    </button>
                    <button class="btn btn-outline btn-sm" id="download-paired-btn">
                        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
                        Download Manifest
                    </button>
                </div>
            </div>
            <div class="results-stats" id="paired-stats"></div>
            <div class="tabs">
                <button class="tab-btn active" data-tab="paired">Paired View</button>
                <button class="tab-btn" data-tab="paired-overlays">Debug Overlays</button>
                <button class="tab-btn" data-tab="paired-json">JSON</button>
            </div>
            <div class="tab-content active" id="tab-paired">
                <div id="paired-grid"></div>
            </div>
            <div class="tab-content" id="tab-paired-overlays">
                <div class="overlays-grid" id="paired-overlays-grid"></div>
            </div>
            <div class="tab-content" id="tab-paired-json">
                <div class="manifest-viewer" id="paired-json-viewer"></div>
            </div>
        </div>
    </main>
</div>

<!-- Image Lightbox Modal -->
<div class="lightbox-overlay" id="lightbox-overlay">
    <button class="lightbox-close" id="lightbox-close" title="Close">&times;</button>
    <div class="lightbox-content">
        <img id="lightbox-img" src="" alt="Enlarged view">
    </div>
    <div class="lightbox-caption" id="lightbox-caption"></div>
</div>

<script src="/static/js/app.js"></script>
</body>
</html>
-----------------------------------------------

version: "3.8"

services:
  mistakemap-parser:
    build:
      context: .
      dockerfile: Dockerfile.web
    container_name: mistakemap-parser-ui
    ports:
      - "5000:5000"
    volumes:
      - ./output:/app/output
      - ./uploads:/app/uploads
    environment:
      - PORT=5000
    restart: unless-stopped
------------------------
FROM python:3.11-slim

# --- System dependencies -----------------------------------------------
# tesseract-ocr: fallback OCR engine for scanned/image-only PDFs
#   (used only when no real text layer is found in the PDF)
# libgl1 / libglib2.0-0: required by opencv-python-headless at runtime
RUN apt-get update && apt-get install -y --no-install-recommends \
    tesseract-ocr \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app
COPY sample_config.yaml ./sample_config.yaml

# /input  -> mount the source PDF(s) here
# /output -> manifest.json + cropped question images are written here
RUN mkdir -p /input /output

ENTRYPOINT ["python", "-m", "app.main"]
CMD ["--help"]

---------------
FROM python:3.11-slim

# --- Proxy configuration (pass via --build-arg) -------------------------
ARG HTTP_PROXY
ARG HTTPS_PROXY
ARG NO_PROXY
ENV http_proxy=${HTTP_PROXY} \
    https_proxy=${HTTPS_PROXY} \
    no_proxy=${NO_PROXY}

# --- System dependencies -----------------------------------------------
RUN apt-get update && apt-get install -y --no-install-recommends \
    tesseract-ocr \
    libgl1 \
    libglib2.0-0 \
    fonts-dejavu-core \
    libpango-1.0-0 \
    libpangocairo-1.0-0 \
    libgdk-pixbuf-2.0-0 \
    libffi-dev \
    libcairo2 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python deps
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# --- Clear proxy from runtime image ------------------------------------
ENV http_proxy="" https_proxy="" no_proxy=""

# Copy application code
COPY app/ ./app/
COPY configs/ ./configs/
COPY web/ ./web/

# Create runtime directories
RUN mkdir -p /app/output /app/uploads

# Expose the web server port
EXPOSE 5000

# Run the Flask web server
CMD ["python", "web/server.py"]
-------------

# --- Core PDF engine -----------------------------------------------------
# PyMuPDF (fitz): fastest and most accurate open-source PDF engine for
# extracting word-level bounding boxes AND rendering pages to raster images
# from the exact same coordinate space. Using one library for both text
# extraction and rasterization (rather than e.g. pdfplumber + pdf2image)
# avoids coordinate-system mismatches between the two steps.
PyMuPDF==1.24.9

# --- Cross-check / table structure (optional secondary signal) ----------
# pdfplumber (built on pdfminer.six): used only as a secondary check for
# line/table structure on pages where PyMuPDF's word clustering is
# ambiguous (e.g. tables like Q7(a) topping combinations). Not the primary
# extraction path.
pdfplumber==0.11.4

# --- OCR fallback for scanned / image-only PDFs --------------------------
pytesseract==0.3.13

# --- Image processing: deskew, contour fallback, debug overlays ---------
opencv-python-headless==4.10.0.84
numpy==1.26.4
Pillow==10.4.0

# --- CLI ------------------------------------------------------------------
click==8.1.7

# --- Config ----------------------------------------------------------------
PyYAML==6.0.2

# --- Web server ------------------------------------------------------------
Flask==3.0.3

# --- PDF generation from HTML template -------------------------------------
weasyprint==62.3
pydyf==0.11.0

------------------------
"""
Flask web server for the MistakeMap Question Paper Parser.
Serves the UI and exposes API endpoints for uploading PDFs and running the parser.
"""

import io
import json
import logging
import os
import subprocess
import uuid

from flask import Flask, jsonify, request, send_from_directory, send_file

# Paths
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
STATIC_DIR = os.path.join(BASE_DIR, "static")
CONFIGS_DIR = os.path.join(os.path.dirname(BASE_DIR), "configs")
OUTPUT_BASE = os.path.join(os.path.dirname(BASE_DIR), "output")
UPLOAD_DIR = os.path.join(os.path.dirname(BASE_DIR), "uploads")

os.makedirs(OUTPUT_BASE, exist_ok=True)
os.makedirs(UPLOAD_DIR, exist_ok=True)

app = Flask(__name__, static_folder=STATIC_DIR, static_url_path="/static")
app.config["MAX_CONTENT_LENGTH"] = 50 * 1024 * 1024  # 50 MB limit

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
logger = logging.getLogger("web-server")

# Config file mapping
CONFIG_MAP = {
    "aqa": os.path.join(CONFIGS_DIR, "aqa_config.yaml"),
    "edexcel": os.path.join(CONFIGS_DIR, "edexcel_config.yaml"),
}


@app.route("/")
def index():
    return send_from_directory(BASE_DIR, "index.html")


@app.route("/api/parse", methods=["POST"])
def parse_pdf():
    """Accepts a PDF upload, runs the parser, and returns results."""
    if "pdf" not in request.files:
        return jsonify({"success": False, "error": "No PDF file provided."}), 400

    pdf_file = request.files["pdf"]
    if not pdf_file.filename.lower().endswith(".pdf"):
        return jsonify({"success": False, "error": "File must be a PDF."}), 400

    # Options
    config_key = request.form.get("config", "aqa")
    dpi = request.form.get("dpi", "300")
    generate_overlays = request.form.get("overlays", "yes") == "yes"

    config_path = CONFIG_MAP.get(config_key)
    if not config_path or not os.path.exists(config_path):
        return jsonify({"success": False, "error": f"Unknown config: {config_key}"}), 400

    # Generate unique ingestion ID
    ingestion_id = f"ING-{uuid.uuid4().hex[:8].upper()}"

    # Save uploaded PDF
    upload_path = os.path.join(UPLOAD_DIR, f"{ingestion_id}.pdf")
    pdf_file.save(upload_path)

    # Output directory for this run
    output_dir = os.path.join(OUTPUT_BASE, ingestion_id)
    os.makedirs(output_dir, exist_ok=True)

    # Build the parse command
    app_dir = os.path.join(os.path.dirname(BASE_DIR), "app")
    cmd = [
        "python", "-m", "app.main", "parse",
        "--input", upload_path,
        "--output", output_dir,
        "--config", config_path,
        "--ingestion-id", ingestion_id,
    ]

    if not generate_overlays:
        cmd.append("--no-debug-overlays")

    # Override DPI in config by passing a temp config if needed
    # For simplicity, we modify the config inline via a temp copy
    if dpi != "300":
        import yaml
        with open(config_path, "r") as f:
            config_data = yaml.safe_load(f)
        config_data["render_dpi"] = int(dpi)
        temp_config = os.path.join(output_dir, "config_override.yaml")
        with open(temp_config, "w") as f:
            yaml.dump(config_data, f)
        cmd[cmd.index("--config") + 1] = temp_config

    # Run the parser
    working_dir = os.path.dirname(BASE_DIR)  # pdf-processor root
    logger.info("Running: %s", " ".join(cmd))

    try:
        result = subprocess.run(
            cmd,
            capture_output=True,
            text=True,
            cwd=working_dir,
            timeout=300,  # 5 min timeout
        )
        log_output = result.stdout + result.stderr
    except subprocess.TimeoutExpired:
        return jsonify({
            "success": False,
            "error": "Parser timed out (>5 minutes).",
            "log": "Process exceeded timeout limit.",
        }), 500
    except Exception as e:
        return jsonify({
            "success": False,
            "error": str(e),
            "log": str(e),
        }), 500

    if result.returncode != 0:
        return jsonify({
            "success": False,
            "error": "Parser exited with errors.",
            "log": log_output,
        }), 500

    # Read the manifest
    manifest_path = os.path.join(output_dir, "manifest.json")
    if not os.path.exists(manifest_path):
        return jsonify({
            "success": False,
            "error": "Parser completed but no manifest was generated.",
            "log": log_output,
        }), 500

    with open(manifest_path, "r", encoding="utf-8") as f:
        manifest = json.load(f)

    # Collect crop info
    crops = []
    for page in manifest.get("pages", []):
        for region in page.get("regions", []):
            crop_path = region.get("crop_relative_path", "")
            if crop_path:
                crops.append({
                    "filename": os.path.basename(crop_path),
                    "question_number": region.get("question_number_guess", ""),
                    "sub_part": "",
                    "page": page.get("page_number", 0),
                    "confidence": region.get("ingestion_confidence", 0),
                    "marks": region.get("marks_available_guess", 0),
                    "method": region.get("boundary_detection_method", ""),
                })

    # Collect overlay filenames
    overlays = []
    overlays_dir = os.path.join(output_dir, "debug_overlays")
    if os.path.exists(overlays_dir):
        overlays = sorted(os.listdir(overlays_dir))

    return jsonify({
        "success": True,
        "ingestion_id": ingestion_id,
        "manifest": manifest,
        "crops": crops,
        "overlays": overlays,
        "log": log_output,
    })


@app.route("/api/parse-pair", methods=["POST"])
def parse_pair():
    """Accepts both a question paper PDF and a mark scheme PDF,
    runs the paired parser, and returns the paired manifest with crops."""
    if "question_paper" not in request.files:
        return jsonify({"success": False, "error": "No question paper PDF provided."}), 400
    if "mark_scheme" not in request.files:
        return jsonify({"success": False, "error": "No mark scheme PDF provided."}), 400

    qp_file = request.files["question_paper"]
    ms_file = request.files["mark_scheme"]

    if not qp_file.filename.lower().endswith(".pdf"):
        return jsonify({"success": False, "error": "Question paper must be a PDF."}), 400
    if not ms_file.filename.lower().endswith(".pdf"):
        return jsonify({"success": False, "error": "Mark scheme must be a PDF."}), 400

    # Options
    config_key = request.form.get("config", "aqa")
    dpi = request.form.get("dpi", "300")
    generate_overlays = request.form.get("overlays", "yes") == "yes"

    config_path = CONFIG_MAP.get(config_key)
    if not config_path or not os.path.exists(config_path):
        return jsonify({"success": False, "error": f"Unknown config: {config_key}"}), 400

    # Generate unique ingestion ID
    ingestion_id = f"ING-{uuid.uuid4().hex[:8].upper()}"

    # Save uploaded PDFs
    qp_upload_path = os.path.join(UPLOAD_DIR, f"{ingestion_id}_qp.pdf")
    ms_upload_path = os.path.join(UPLOAD_DIR, f"{ingestion_id}_ms.pdf")
    qp_file.save(qp_upload_path)
    ms_file.save(ms_upload_path)

    # Output directory for this run
    output_dir = os.path.join(OUTPUT_BASE, ingestion_id)
    os.makedirs(output_dir, exist_ok=True)

    # Handle DPI override
    actual_config_path = config_path
    if dpi != "300":
        import yaml
        with open(config_path, "r") as f:
            config_data = yaml.safe_load(f)
        config_data["render_dpi"] = int(dpi)
        temp_config = os.path.join(output_dir, "config_override.yaml")
        with open(temp_config, "w") as f:
            yaml.dump(config_data, f)
        actual_config_path = temp_config

    # Build the parse-pair command
    cmd = [
        "python", "-m", "app.main", "parse-pair",
        "--question-paper", qp_upload_path,
        "--mark-scheme", ms_upload_path,
        "--output", output_dir,
        "--config", actual_config_path,
        "--ingestion-id", ingestion_id,
    ]

    if not generate_overlays:
        cmd.append("--no-debug-overlays")

    # Run the paired parser
    working_dir = os.path.dirname(BASE_DIR)
    logger.info("Running parse-pair: %s", " ".join(cmd))

    try:
        result = subprocess.run(
            cmd,
            capture_output=True,
            text=True,
            cwd=working_dir,
            timeout=600,  # 10 min timeout (two PDFs)
        )
        log_output = result.stdout + result.stderr
        # Print subprocess output to Docker console for debugging
        if log_output:
            for line in log_output.strip().split('\n'):
                logger.info("[parse-pair] %s", line)
    except subprocess.TimeoutExpired:
        return jsonify({
            "success": False,
            "error": "Parser timed out (>10 minutes).",
            "log": "Process exceeded timeout limit.",
        }), 500
    except Exception as e:
        return jsonify({
            "success": False,
            "error": str(e),
            "log": str(e),
        }), 500

    if result.returncode != 0:
        return jsonify({
            "success": False,
            "error": "Parser exited with errors.",
            "log": log_output,
        }), 500

    # Read the paired manifest
    paired_manifest_path = os.path.join(output_dir, "paired_manifest.json")
    manifest_path = os.path.join(output_dir, "manifest.json")

    if not os.path.exists(paired_manifest_path):
        return jsonify({
            "success": False,
            "error": "Parser completed but no paired manifest was generated.",
            "log": log_output,
        }), 500

    with open(paired_manifest_path, "r", encoding="utf-8") as f:
        paired_manifest = json.load(f)

    # Also load the question manifest for crop info
    manifest = {}
    if os.path.exists(manifest_path):
        with open(manifest_path, "r", encoding="utf-8") as f:
            manifest = json.load(f)

    # Collect overlay filenames
    overlays = []
    overlays_dir = os.path.join(output_dir, "debug_overlays")
    if os.path.exists(overlays_dir):
        overlays = sorted(os.listdir(overlays_dir))

    return jsonify({
        "success": True,
        "ingestion_id": ingestion_id,
        "paired_manifest": paired_manifest,
        "manifest": manifest,
        "overlays": overlays,
        "log": log_output,
    })


@app.route("/api/output/<ingestion_id>/<path:filepath>")
def serve_output_file(ingestion_id, filepath):
    """Serves crop images and overlay images from the output directory."""
    output_dir = os.path.join(OUTPUT_BASE, ingestion_id)

    # Security: prevent path traversal
    safe_path = os.path.normpath(os.path.join(output_dir, filepath))
    if not safe_path.startswith(os.path.normpath(output_dir)):
        return jsonify({"error": "Access denied."}), 403

    if not os.path.exists(safe_path):
        return jsonify({"error": "File not found."}), 404

    directory = os.path.dirname(safe_path)
    filename = os.path.basename(safe_path)
    return send_from_directory(directory, filename)


@app.route("/api/generate-pdf/<ingestion_id>", methods=["GET"])
def generate_pdf(ingestion_id):
    """Generate a professional AQA-style PDF from cropped question images.
    
    Uses an HTML template rendered with weasyprint for proper A4 layout,
    headers, page numbers, and exam-paper styling.
    """
    from jinja2 import Template
    import weasyprint

    output_dir = os.path.join(OUTPUT_BASE, ingestion_id)
    crops_dir = os.path.join(output_dir, "crops")
    manifest_path = os.path.join(output_dir, "paired_manifest.json")

    if not os.path.exists(crops_dir):
        return jsonify({"error": "No crops found for this ingestion ID."}), 404

    # Load paired manifest for correct ordering and metadata
    questions = []
    source_paper_id = ingestion_id
    original_filename = ""
    total_marks = 0

    if os.path.exists(manifest_path):
        with open(manifest_path, "r") as f:
            paired = json.load(f)
        source_paper_id = paired.get("source_paper_id", ingestion_id)
        original_filename = paired.get("question_paper_path", "").split("/")[-1] if paired.get("question_paper_path") else ""

        for q in paired.get("questions", []):
            qm = q.get("question_metadata", {})
            am = q.get("answer_metadata", {})
            crop_paths = qm.get("crop_paths", [])
            if crop_paths:
                crop_abs = os.path.abspath(os.path.join(output_dir, crop_paths[0]))
                marks = am.get("total_marks", 0)
                total_marks += marks
                questions.append({
                    "label": q.get("label", ""),
                    "marks": marks,
                    "crop_abs_path": crop_abs,
                })
    else:
        # Fallback
        crop_files = sorted([f for f in os.listdir(crops_dir) if f.endswith('.png')])
        for f in crop_files:
            questions.append({
                "label": f.replace('.png', '').replace('_', ' '),
                "marks": 0,
                "crop_abs_path": os.path.abspath(os.path.join(crops_dir, f)),
            })

    if not questions:
        return jsonify({"error": "No questions found."}), 404

    # Load and render the HTML template
    template_path = os.path.join(BASE_DIR, "templates", "question_paper.html")
    with open(template_path, "r", encoding="utf-8") as f:
        template_str = f.read()

    template = Template(template_str)
    html_content = template.render(
        paper_title="Paper 1 Non-Calculator",
        source_paper_id=source_paper_id,
        original_filename=original_filename or "Unknown",
        total_questions=len(questions),
        total_marks=total_marks,
        questions=questions,
    )

    # Generate PDF with weasyprint
    pdf_path = os.path.join(output_dir, "questions_compiled.pdf")
    weasyprint.HTML(string=html_content).write_pdf(pdf_path)

    return send_file(pdf_path, as_attachment=True, download_name=f"questions_{ingestion_id}.pdf")


@app.route("/api/history", methods=["GET"])
def get_history():
    """Returns a list of previous parse runs."""
    runs = []
    if os.path.exists(OUTPUT_BASE):
        for entry in sorted(os.listdir(OUTPUT_BASE), reverse=True):
            entry_path = os.path.join(OUTPUT_BASE, entry)
            if os.path.isdir(entry_path):
                manifest_path = os.path.join(entry_path, "manifest.json")
                if os.path.exists(manifest_path):
                    with open(manifest_path, "r") as f:
                        manifest = json.load(f)
                    runs.append({
                        "ingestion_id": entry,
                        "filename": manifest.get("original_filename", ""),
                        "generated_at": manifest.get("generated_at", ""),
                        "pages": len(manifest.get("pages", [])),
                        "regions": sum(
                            len(p.get("regions", []))
                            for p in manifest.get("pages", [])
                        ),
                    })
    return jsonify({"runs": runs})


if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))
    app.run(host="0.0.0.0", port=port, debug=False)

