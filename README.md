<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IMCS — Inventory Management Control System</title>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;700&family=Outfit:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
:root {
  --bg:       #080c14;
  --bg2:      #0d1320;
  --bg3:      #111827;
  --surface:  #141e2e;
  --surface2: #1a2640;
  --border:   rgba(99,179,237,0.12);
  --border2:  rgba(99,179,237,0.22);
  --accent:   #3b82f6;
  --accent2:  #06b6d4;
  --green:    #10b981;
  --amber:    #f59e0b;
  --red:      #ef4444;
  --purple:   #8b5cf6;
  --pink:     #ec4899;
  --text:     #e2e8f0;
  --muted:    #64748b;
  --muted2:   #94a3b8;
  --mono:     'JetBrains Mono', monospace;
  --sans:     'Outfit', sans-serif;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:var(--sans);background:var(--bg);color:var(--text);min-height:100vh;overflow-x:hidden}

::-webkit-scrollbar{width:4px;height:4px}
::-webkit-scrollbar-track{background:var(--bg2)}
::-webkit-scrollbar-thumb{background:var(--surface2);border-radius:4px}

.app-shell{display:grid;grid-template-columns:240px 1fr;grid-template-rows:56px 1fr;min-height:100vh}

/* ── TOPBAR ── */
.topbar{
  grid-column:1/-1;
  background:var(--bg2);
  border-bottom:1px solid var(--border);
  display:flex;align-items:center;
  padding:0 1.5rem;gap:1.5rem;
  position:sticky;top:0;z-index:200;
}
.topbar-logo{
  display:flex;align-items:center;gap:10px;
  font-family:var(--mono);font-weight:700;font-size:15px;
  color:var(--accent2);letter-spacing:-0.5px;
  flex-shrink:0;
}
.logo-cube{
  width:30px;height:30px;background:var(--accent);
  border-radius:7px;display:flex;align-items:center;justify-content:center;
  font-size:14px;font-weight:900;color:#fff;font-family:var(--mono);
}
.topbar-search{
  flex:1;max-width:420px;
  display:flex;align-items:center;gap:8px;
  background:var(--surface);border:1px solid var(--border);
  border-radius:9px;padding:0 12px;
  position:relative;
}
.topbar-search input{
  flex:1;background:none;border:none;outline:none;
  font-family:var(--sans);font-size:13px;color:var(--text);
  padding:8px 0;
}
.topbar-search input::placeholder{color:var(--muted)}
.search-icon{color:var(--muted);font-size:14px}

/* ── SEARCH DROPDOWN ── */
.search-dropdown{
  position:absolute;top:calc(100% + 6px);left:0;right:0;
  background:var(--surface);border:1px solid var(--border2);
  border-radius:10px;max-height:420px;overflow-y:auto;
  box-shadow:0 12px 40px rgba(0,0,0,0.6);
  z-index:300;display:none;
}
.search-dropdown.open{display:block}
.search-group{padding:6px 0;border-bottom:1px solid var(--border)}
.search-group:last-child{border-bottom:none}
.search-group-label{
  font-size:10px;font-weight:700;letter-spacing:0.08em;
  color:var(--muted);padding:8px 14px 4px;
  text-transform:uppercase;
}
.search-result{
  padding:8px 14px;cursor:pointer;transition:background 0.1s;
  display:flex;align-items:center;gap:10px;
}
.search-result:hover{background:var(--surface2)}
.search-result-icon{
  width:28px;height:28px;border-radius:7px;
  background:var(--bg3);display:flex;align-items:center;justify-content:center;
  font-size:13px;flex-shrink:0;
}
.search-result-body{flex:1;min-width:0}
.search-result-title{font-size:13px;font-weight:600;color:var(--text);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.search-result-sub{font-size:11px;color:var(--muted2);margin-top:1px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.search-result-meta{font-family:var(--mono);font-size:11px;color:var(--muted);flex-shrink:0}
.search-empty{padding:20px;text-align:center;color:var(--muted);font-size:13px}
.search-highlight{background:rgba(59,130,246,0.3);color:#fff;border-radius:2px;padding:0 2px}

.topbar-right{margin-left:auto;display:flex;align-items:center;gap:12px}
.live-badge{
  display:flex;align-items:center;gap:6px;
  font-family:var(--mono);font-size:11px;font-weight:500;
  color:var(--green);background:rgba(16,185,129,0.1);
  border:1px solid rgba(16,185,129,0.25);
  border-radius:100px;padding:4px 12px;
}
.live-dot{width:6px;height:6px;border-radius:50%;background:var(--green);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:0.5;transform:scale(0.8)}}
.topbar-time{font-family:var(--mono);font-size:12px;color:var(--muted2)}
.notif-btn{
  width:34px;height:34px;border-radius:8px;
  background:var(--surface);border:1px solid var(--border);
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;color:var(--muted2);font-size:15px;
  position:relative;transition:border-color 0.2s;
}
.notif-btn:hover{border-color:var(--border2)}
.notif-dot{
  position:absolute;top:6px;right:6px;
  width:7px;height:7px;border-radius:50%;
  background:var(--red);border:1.5px solid var(--bg2);
}
.avatar{
  width:34px;height:34px;border-radius:8px;
  background:linear-gradient(135deg,var(--accent),var(--purple));
  display:flex;align-items:center;justify-content:center;
  font-size:13px;font-weight:700;color:#fff;cursor:pointer;
  position:relative;
}
.admin-badge{
  position:absolute;bottom:-3px;right:-3px;
  background:var(--green);color:#fff;
  font-size:8px;font-weight:700;
  padding:1px 4px;border-radius:3px;
  border:1.5px solid var(--bg2);
}

/* ── SIDEBAR ── */
.sidebar{
  background:var(--bg2);border-right:1px solid var(--border);
  padding:1rem 0;overflow-y:auto;
}
.sidebar-section{margin-bottom:0.5rem}
.sidebar-section-label{
  font-size:10px;font-weight:700;letter-spacing:0.1em;
  color:var(--muted);padding:0.6rem 1.25rem 0.3rem;
  text-transform:uppercase;
}
.nav-item{
  display:flex;align-items:center;gap:10px;
  padding:8px 1.25rem;margin:1px 0.5rem;border-radius:8px;
  cursor:pointer;transition:background 0.15s,color 0.15s;
  font-size:13px;font-weight:500;color:var(--muted2);
  text-decoration:none;
}
.nav-item:hover{background:var(--surface);color:var(--text)}
.nav-item.active{
  background:rgba(59,130,246,0.15);color:var(--accent);
  border:1px solid rgba(59,130,246,0.2);
}
.nav-icon{font-size:15px;width:18px;text-align:center}
.nav-badge{
  margin-left:auto;font-size:10px;font-weight:700;
  padding:2px 7px;border-radius:100px;font-family:var(--mono);
}
.nb-red{background:rgba(239,68,68,0.15);color:var(--red)}
.nb-green{background:rgba(16,185,129,0.15);color:var(--green)}
.nb-amber{background:rgba(245,158,11,0.15);color:var(--amber)}
.nb-purple{background:rgba(139,92,246,0.15);color:var(--purple)}
.sidebar-divider{height:1px;background:var(--border);margin:0.75rem 1rem}
.admin-only-marker{
  font-size:9px;font-weight:700;color:var(--purple);
  background:rgba(139,92,246,0.12);
  padding:1px 5px;border-radius:3px;
  margin-left:auto;letter-spacing:0.05em;
}

/* ── MAIN CONTENT ── */
.main-content{overflow-y:auto;background:var(--bg)}
.page{display:none;padding:1.5rem;animation:fadeIn 0.3s ease}
.page.active{display:block}
@keyframes fadeIn{from{opacity:0;transform:translateY(6px)}to{opacity:1;transform:translateY(0)}}

.page-header{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:1.5rem;flex-wrap:wrap;gap:12px}
.page-title{font-size:22px;font-weight:800;letter-spacing:-0.5px}
.page-subtitle{font-size:13px;color:var(--muted2);margin-top:2px}
.btn-row{display:flex;gap:8px;flex-wrap:wrap}
.btn{
  font-family:var(--sans);font-size:13px;font-weight:600;
  padding:8px 18px;border-radius:9px;cursor:pointer;
  border:1px solid transparent;transition:all 0.15s;
  display:inline-flex;align-items:center;gap:6px;
}
.btn:active{transform:scale(0.97)}
.btn-primary{background:var(--accent);color:#fff;border-color:var(--accent)}
.btn-primary:hover{background:#2563eb}
.btn-ghost{background:var(--surface);color:var(--text);border-color:var(--border)}
.btn-ghost:hover{border-color:var(--border2)}
.btn-success{background:var(--green);color:#fff;border-color:var(--green)}
.btn-success:hover{background:#059669}
.btn-purple{background:var(--purple);color:#fff;border-color:var(--purple)}
.btn-purple:hover{background:#7c3aed}
.btn-danger{background:var(--red);color:#fff;border-color:var(--red)}
.btn-sm{padding:5px 12px;font-size:12px}

/* ── KPI CARDS ── */
.kpi-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;margin-bottom:1.5rem}
.kpi{
  background:var(--surface);border:1px solid var(--border);
  border-radius:14px;padding:1.1rem 1.25rem;
  position:relative;overflow:hidden;
  transition:border-color 0.2s,transform 0.2s;
}
.kpi:hover{border-color:var(--border2);transform:translateY(-2px)}
.kpi::before{content:'';position:absolute;top:0;left:0;right:0;height:2px}
.kpi.blue::before{background:var(--accent)}
.kpi.green::before{background:var(--green)}
.kpi.amber::before{background:var(--amber)}
.kpi.red::before{background:var(--red)}
.kpi.purple::before{background:var(--purple)}
.kpi.cyan::before{background:var(--accent2)}
.kpi-label{font-size:11px;font-weight:600;color:var(--muted);text-transform:uppercase;letter-spacing:0.06em;margin-bottom:8px}
.kpi-value{font-size:26px;font-weight:800;font-family:var(--mono);letter-spacing:-1px;line-height:1}
.kpi-value.blue{color:var(--accent)}
.kpi-value.green{color:var(--green)}
.kpi-value.amber{color:var(--amber)}
.kpi-value.red{color:var(--red)}
.kpi-value.purple{color:var(--purple)}
.kpi-value.cyan{color:var(--accent2)}
.kpi-delta{font-size:11px;color:var(--muted2);margin-top:6px;display:flex;align-items:center;gap:4px}
.delta-up{color:var(--green)}
.delta-down{color:var(--red)}

/* ── CARDS ── */
.card{
  background:var(--surface);border:1px solid var(--border);
  border-radius:14px;overflow:hidden;
}
.card-header{
  padding:1rem 1.25rem;border-bottom:1px solid var(--border);
  display:flex;align-items:center;justify-content:space-between;
  flex-wrap:wrap;gap:8px;
}
.card-title{font-size:14px;font-weight:700}
.card-sub{font-size:12px;color:var(--muted2);margin-top:1px}
.card-body{padding:1.25rem}

.grid-2{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:16px}
.grid-3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px;margin-bottom:16px}
.grid-60-40{display:grid;grid-template-columns:1.6fr 1fr;gap:16px;margin-bottom:16px}

/* ── TABLES ── */
.tbl-wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:13px}
thead th{
  font-size:10px;font-weight:700;color:var(--muted);
  text-transform:uppercase;letter-spacing:0.06em;
  padding:10px 14px;background:var(--bg3);
  border-bottom:1px solid var(--border);text-align:left;white-space:nowrap;
}
tbody td{
  padding:10px 14px;border-bottom:1px solid var(--border);
  color:var(--text);white-space:nowrap;vertical-align:middle;
}
tbody tr:last-child td{border-bottom:none}
tbody tr:hover td{background:var(--surface2)}
.mono{font-family:var(--mono);font-size:12px}

.empty-state{
  padding:3rem 2rem;text-align:center;color:var(--muted2);
}
.empty-icon{font-size:40px;margin-bottom:12px;opacity:0.5}
.empty-title{font-size:15px;font-weight:700;color:var(--text);margin-bottom:4px}
.empty-sub{font-size:12px;color:var(--muted);margin-bottom:16px}

/* ── PILLS ── */
.pill{
  font-size:10px;font-weight:700;padding:3px 9px;
  border-radius:100px;display:inline-flex;align-items:center;gap:4px;
  letter-spacing:0.03em;white-space:nowrap;
}
.pill-green{background:rgba(16,185,129,0.15);color:#34d399}
.pill-red{background:rgba(239,68,68,0.15);color:#f87171}
.pill-amber{background:rgba(245,158,11,0.15);color:#fbbf24}
.pill-blue{background:rgba(59,130,246,0.15);color:#60a5fa}
.pill-purple{background:rgba(139,92,246,0.15);color:#a78bfa}
.pill-cyan{background:rgba(6,182,212,0.15);color:#22d3ee}
.pill-gray{background:rgba(100,116,139,0.15);color:#94a3b8}

.chart-wrap{position:relative;width:100%}

/* ── WAREHOUSE ── */
.warehouse-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.wh-card{
  background:var(--bg3);border:1px solid var(--border);
  border-radius:12px;padding:1.1rem;transition:border-color 0.2s;
}
.wh-card:hover{border-color:var(--border2)}
.wh-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px}
.wh-name{font-size:13px;font-weight:700}
.wh-stats{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-bottom:10px}
.wh-stat{background:var(--surface2);border-radius:8px;padding:7px 10px;text-align:center}
.wh-stat-val{font-family:var(--mono);font-size:14px;font-weight:700}
.wh-stat-lbl{font-size:10px;color:var(--muted);margin-top:2px}
.capacity-bar{height:5px;background:var(--surface2);border-radius:100px;overflow:hidden}
.capacity-fill{height:100%;border-radius:100px;transition:width 0.5s}

/* ── ALERT TICKER ── */
.alert-ticker{
  background:var(--surface);border:1px solid var(--border);
  border-radius:12px;padding:0.75rem 1rem;margin-bottom:1rem;
  display:flex;align-items:center;gap:10px;overflow:hidden;
}
.ticker-label{
  font-size:10px;font-weight:700;letter-spacing:0.08em;
  color:var(--red);background:rgba(239,68,68,0.1);
  border:1px solid rgba(239,68,68,0.2);
  border-radius:4px;padding:2px 8px;flex-shrink:0;
  font-family:var(--mono);
}
.ticker-scroll{flex:1;overflow:hidden;position:relative;height:20px}
.ticker-inner{
  display:flex;gap:3rem;white-space:nowrap;
  animation:tickerScroll 40s linear infinite;
  font-size:12px;color:var(--muted2);
}
@keyframes tickerScroll{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* ── FORM ── */
.form-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;margin-bottom:1rem}
.form-group label{font-size:11px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:0.05em;display:block;margin-bottom:5px}
.form-group label .required{color:var(--red);margin-left:2px}
.form-group input,.form-group select,.form-group textarea{
  width:100%;background:var(--bg3);border:1px solid var(--border);
  border-radius:9px;padding:9px 12px;font-size:13px;font-family:var(--sans);
  color:var(--text);outline:none;transition:border-color 0.2s;
}
.form-group input:focus,.form-group select:focus,.form-group textarea:focus{border-color:var(--accent);background:var(--bg2)}
.form-group select option{background:var(--bg2)}
.form-group textarea{resize:vertical;min-height:60px}

/* ── MODAL ── */
.modal-overlay{
  position:fixed;inset:0;background:rgba(0,0,0,0.7);
  z-index:500;display:none;align-items:center;justify-content:center;
  padding:1rem;backdrop-filter:blur(4px);
}
.modal-overlay.open{display:flex}
.modal{
  background:var(--surface);border:1px solid var(--border2);
  border-radius:16px;width:100%;max-width:640px;
  max-height:90vh;overflow-y:auto;
  animation:modalIn 0.25s cubic-bezier(0.34,1.56,0.64,1);
}
.modal.modal-lg{max-width:780px}
@keyframes modalIn{from{opacity:0;transform:scale(0.92)}to{opacity:1;transform:scale(1)}}
.modal-header{
  padding:1.25rem 1.5rem;border-bottom:1px solid var(--border);
  display:flex;align-items:center;justify-content:space-between;
}
.modal-title{font-size:16px;font-weight:800;display:flex;align-items:center;gap:10px}
.admin-lock{
  font-size:9px;font-weight:700;color:var(--purple);
  background:rgba(139,92,246,0.15);
  padding:2px 7px;border-radius:4px;letter-spacing:0.05em;
}
.modal-close{
  width:28px;height:28px;border-radius:6px;background:var(--surface2);
  border:none;color:var(--muted2);cursor:pointer;font-size:14px;
  display:flex;align-items:center;justify-content:center;
}
.modal-body{padding:1.5rem}
.modal-footer{padding:1rem 1.5rem;border-top:1px solid var(--border);display:flex;gap:8px;justify-content:flex-end;flex-wrap:wrap}
.modal-section-title{
  font-size:11px;font-weight:700;color:var(--accent2);
  text-transform:uppercase;letter-spacing:0.08em;
  margin:1rem 0 0.6rem;padding-top:0.75rem;
  border-top:1px solid var(--border);
}
.modal-section-title:first-child{margin-top:0;padding-top:0;border-top:none}

/* ── TOAST ── */
.toast-container{position:fixed;bottom:1.5rem;right:1.5rem;z-index:999;display:flex;flex-direction:column;gap:8px}
.toast{
  background:var(--surface2);border:1px solid var(--border2);
  border-radius:10px;padding:12px 16px;font-size:13px;
  display:flex;align-items:center;gap:10px;min-width:280px;
  animation:toastIn 0.3s cubic-bezier(0.34,1.56,0.64,1);
  box-shadow:0 8px 32px rgba(0,0,0,0.5);
}
@keyframes toastIn{from{opacity:0;transform:translateX(20px)}to{opacity:1;transform:translateX(0)}}
.toast-icon{font-size:16px;flex-shrink:0}

.progress-bar{height:6px;background:var(--surface2);border-radius:100px;overflow:hidden;margin-top:6px}
.progress-fill{height:100%;border-radius:100px;transition:width 0.4s}

.diff-cell{font-family:var(--mono);font-size:12px;font-weight:700}
.diff-pos{color:var(--green)}
.diff-neg{color:var(--red)}
.diff-zero{color:var(--muted2)}

.status-row{display:flex;align-items:center;gap:6px;font-size:12px}
.status-dot{width:7px;height:7px;border-radius:50%;flex-shrink:0}
.sd-green{background:var(--green);box-shadow:0 0 6px var(--green)}
.sd-red{background:var(--red);box-shadow:0 0 6px var(--red)}
.sd-amber{background:var(--amber);box-shadow:0 0 6px var(--amber)}
.sd-blue{background:var(--accent);box-shadow:0 0 6px var(--accent)}

.price-update-flash{animation:flashBg 1s ease}
@keyframes flashBg{0%{background:rgba(59,130,246,0.2)}100%{background:transparent}}

.auto-price-row{
  display:flex;align-items:center;gap:10px;padding:10px 14px;
  border-bottom:1px solid var(--border);transition:background 0.15s;
}
.auto-price-row:hover{background:var(--surface2)}
.auto-price-row:last-child{border-bottom:none}
.apr-name{flex:1;font-size:13px;font-weight:600}
.apr-prices{display:flex;gap:1.5rem;font-family:var(--mono);font-size:12px}
.apr-our{color:var(--accent2)}
.apr-best{color:var(--amber)}

.rule-card{
  background:var(--bg3);border:1px solid var(--border);
  border-radius:12px;padding:1rem 1.25rem;margin-bottom:10px;
  display:flex;align-items:center;gap:1rem;flex-wrap:wrap;
}
.rule-toggle{
  width:36px;height:20px;border-radius:100px;background:var(--surface2);
  position:relative;cursor:pointer;transition:background 0.2s;flex-shrink:0;
}
.rule-toggle.on{background:var(--green)}
.rule-toggle::after{
  content:'';position:absolute;top:2px;left:2px;
  width:16px;height:16px;border-radius:50%;background:#fff;
  transition:transform 0.2s;
}
.rule-toggle.on::after{transform:translateX(16px)}
.rule-info{flex:1;min-width:160px}
.rule-name{font-size:13px;font-weight:700}
.rule-desc{font-size:11px;color:var(--muted2);margin-top:2px}
.rule-stat{text-align:right;font-family:var(--mono);font-size:12px}
.rule-impact{font-size:11px;color:var(--muted2)}

/* ── RESPONSIVE ── */
@media(max-width:1024px){
  .app-shell{grid-template-columns:1fr}
  .sidebar{display:none}
  .grid-2,.grid-60-40{grid-template-columns:1fr}
  .grid-3{grid-template-columns:1fr 1fr}
}
@media(max-width:640px){
  .grid-3{grid-template-columns:1fr}
  .kpi-grid{grid-template-columns:1fr 1fr}
  .page{padding:1rem}
}
</style>
</head>
<body>

<!-- Toast container -->
<div class="toast-container" id="toastContainer"></div>

<!-- ═════ MODAL: Add Product ═════ -->
<div class="modal-overlay" id="addProductModal">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">Add new product <span class="admin-lock">🔒 ADMIN</span></div>
      <button class="modal-close" onclick="closeModal('addProductModal')">&#10005;</button>
    </div>
    <div class="modal-body">
      <div class="form-grid">
        <div class="form-group"><label>Product name <span class="required">*</span></label><input type="text" id="np-name" placeholder="e.g. Lenskart Air LA E15182"></div>
        <div class="form-group"><label>SKU / Barcode <span class="required">*</span></label><input type="text" id="np-sku" placeholder="e.g. LK-AIR-15182"></div>
        <div class="form-group"><label>Category</label>
          <select id="np-cat">
            <option>Eyeglasses</option><option>Sunglasses</option><option>Contact Lenses</option><option>Accessories</option>
          </select>
        </div>
        <div class="form-group"><label>Warehouse</label>
          <select id="np-wh">
            <option>Mumbai Central</option><option>Delhi North</option><option>Bangalore Hub</option><option>Hyderabad Depot</option>
          </select>
        </div>
        <div class="form-group"><label>Cost price (₹)</label><input type="number" id="np-cost" placeholder="0"></div>
        <div class="form-group"><label>MRP (₹)</label><input type="number" id="np-mrp" placeholder="0"></div>
        <div class="form-group"><label>Our price (₹)</label><input type="number" id="np-price" placeholder="0"></div>
        <div class="form-group"><label>Initial stock</label><input type="number" id="np-stock" placeholder="0"></div>
        <div class="form-group"><label>Reorder point</label><input type="number" id="np-reorder" placeholder="10"></div>
        <div class="form-group"><label>Lead time (days)</label><input type="number" id="np-lead" placeholder="7"></div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost btn-sm" onclick="closeModal('addProductModal')">Cancel</button>
      <button class="btn btn-primary btn-sm" onclick="addProduct()">Add product</button>
    </div>
  </div>
</div>

<!-- ═════ MODAL: Transfer Stock ═════ -->
<div class="modal-overlay" id="transferModal">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">Transfer stock <span class="admin-lock">🔒 ADMIN</span></div>
      <button class="modal-close" onclick="closeModal('transferModal')">&#10005;</button>
    </div>
    <div class="modal-body">
      <div class="form-grid">
        <div class="form-group"><label>Product</label>
          <select id="tr-product"></select>
        </div>
        <div class="form-group"><label>Quantity <span class="required">*</span></label><input type="number" id="tr-qty" placeholder="0" min="1"></div>
        <div class="form-group"><label>From warehouse</label>
          <select id="tr-from">
            <option>Mumbai Central</option><option>Delhi North</option><option>Bangalore Hub</option><option>Hyderabad Depot</option>
          </select>
        </div>
        <div class="form-group"><label>To warehouse</label>
          <select id="tr-to">
            <option>Delhi North</option><option>Mumbai Central</option><option>Bangalore Hub</option><option>Hyderabad Depot</option>
          </select>
        </div>
        <div class="form-group" style="grid-column:1/-1"><label>Reason</label>
          <input type="text" id="tr-reason" placeholder="e.g. Restock request, demand surge">
        </div>
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost btn-sm" onclick="closeModal('transferModal')">Cancel</button>
      <button class="btn btn-success btn-sm" onclick="confirmTransfer()">Confirm transfer</button>
    </div>
  </div>
</div>

<!-- ═════ MODAL: Add Supplier (ADMIN ONLY) ═════ -->
<div class="modal-overlay" id="addSupplierModal">
  <div class="modal modal-lg">
    <div class="modal-header">
      <div class="modal-title">Add new supplier <span class="admin-lock">🔒 ADMIN ONLY</span></div>
      <button class="modal-close" onclick="closeModal('addSupplierModal')">&#10005;</button>
    </div>
    <div class="modal-body">
      <div class="modal-section-title">Company details</div>
      <div class="form-grid">
        <div class="form-group"><label>Supplier name <span class="required">*</span></label><input type="text" id="sup-name" placeholder="e.g. Safilo Group India"></div>
        <div class="form-group"><label>Company type</label>
          <select id="sup-type">
            <option>Manufacturer</option><option>Wholesaler</option><option>Distributor</option><option>Importer</option>
          </select>
        </div>
        <div class="form-group"><label>GST number</label><input type="text" id="sup-gst" placeholder="e.g. 27AABCU9603R1ZM"></div>
        <div class="form-group"><label>PAN number</label><input type="text" id="sup-pan" placeholder="e.g. AABCU9603R"></div>
      </div>
      <div class="modal-section-title">Contact information</div>
      <div class="form-grid">
        <div class="form-group"><label>Contact person <span class="required">*</span></label><input type="text" id="sup-contact" placeholder="Full name"></div>
        <div class="form-group"><label>Designation</label><input type="text" id="sup-desig" placeholder="e.g. Sales Manager"></div>
        <div class="form-group"><label>Phone <span class="required">*</span></label><input type="tel" id="sup-phone" placeholder="+91 9876543210"></div>
        <div class="form-group"><label>Email <span class="required">*</span></label><input type="email" id="sup-email" placeholder="contact@supplier.com"></div>
        <div class="form-group" style="grid-column:1/-1"><label>Address</label><textarea id="sup-address" placeholder="Full business address"></textarea></div>
      </div>
      <div class="modal-section-title">Business terms</div>
      <div class="form-grid">
        <div class="form-group"><label>Lead time (days)</label><input type="number" id="sup-lead" placeholder="7" min="1"></div>
        <div class="form-group"><label>Payment terms</label>
          <select id="sup-payment">
            <option>Net 30</option><option>Net 15</option><option>Net 45</option><option>Net 60</option><option>Advance</option><option>COD</option>
          </select>
        </div>
        <div class="form-group"><label>Credit limit (₹)</label><input type="number" id="sup-credit" placeholder="0"></div>
        <div class="form-group"><label>MOQ (units)</label><input type="number" id="sup-moq" placeholder="0"></div>
      </div>
      <div class="form-group" style="margin-bottom:0"><label>Notes</label><textarea id="sup-notes" placeholder="Any additional notes about this supplier"></textarea></div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost btn-sm" onclick="closeModal('addSupplierModal')">Cancel</button>
      <button class="btn btn-purple btn-sm" onclick="addSupplier()">💾 Save supplier</button>
    </div>
  </div>
</div>

<!-- ═════ MODAL: Add Purchase Order (ADMIN ONLY) ═════ -->
<div class="modal-overlay" id="addPurchaseModal">
  <div class="modal modal-lg">
    <div class="modal-header">
      <div class="modal-title">Record purchase <span class="admin-lock">🔒 ADMIN ONLY</span></div>
      <button class="modal-close" onclick="closeModal('addPurchaseModal')">&#10005;</button>
    </div>
    <div class="modal-body">
      <div class="modal-section-title">Purchase details</div>
      <div class="form-grid">
        <div class="form-group"><label>PO number</label><input type="text" id="pur-po" placeholder="Auto-generated" readonly></div>
        <div class="form-group"><label>Invoice number <span class="required">*</span></label><input type="text" id="pur-invoice" placeholder="e.g. INV-2025-001"></div>
        <div class="form-group"><label>Supplier <span class="required">*</span></label>
          <select id="pur-supplier"><option value="">— Select supplier —</option></select>
        </div>
        <div class="form-group"><label>Warehouse</label>
          <select id="pur-warehouse">
            <option>Mumbai Central</option><option>Delhi North</option><option>Bangalore Hub</option><option>Hyderabad Depot</option>
          </select>
        </div>
      </div>
      <div class="modal-section-title">Product & quantity</div>
      <div class="form-grid">
        <div class="form-group"><label>Product <span class="required">*</span></label>
          <select id="pur-product"><option value="">— Select product —</option></select>
        </div>
        <div class="form-group"><label>Quantity <span class="required">*</span></label><input type="number" id="pur-qty" placeholder="0" min="1"></div>
        <div class="form-group"><label>Unit cost (₹) <span class="required">*</span></label><input type="number" id="pur-unitcost" placeholder="0" oninput="updatePurchaseTotal()"></div>
        <div class="form-group"><label>GST %</label><input type="number" id="pur-gst" value="18" min="0" max="28" oninput="updatePurchaseTotal()"></div>
        <div class="form-group"><label>Total amount (₹)</label><input type="text" id="pur-total" readonly style="background:var(--surface2);color:var(--accent2);font-weight:700;font-family:var(--mono)"></div>
      </div>
      <div class="modal-section-title">Dates & status</div>
      <div class="form-grid">
        <div class="form-group"><label>Purchase date <span class="required">*</span></label><input type="date" id="pur-date"></div>
        <div class="form-group"><label>Expected delivery</label><input type="date" id="pur-expected"></div>
        <div class="form-group"><label>Payment status</label>
          <select id="pur-paystatus"><option>Pending</option><option>Partial</option><option>Paid</option></select>
        </div>
        <div class="form-group"><label>Order status</label>
          <select id="pur-status"><option>Pending</option><option>Confirmed</option><option>Shipped</option><option>Received</option></select>
        </div>
      </div>
      <div class="form-group" style="margin-bottom:0"><label>Notes</label><textarea id="pur-notes" placeholder="Any notes about this purchase"></textarea></div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost btn-sm" onclick="closeModal('addPurchaseModal')">Cancel</button>
      <button class="btn btn-purple btn-sm" onclick="addPurchase()">💾 Record purchase</button>
    </div>
  </div>
</div>

<!-- ═════ MODAL: Add Sale (ADMIN ONLY) ═════ -->
<div class="modal-overlay" id="addSaleModal">
  <div class="modal modal-lg">
    <div class="modal-header">
      <div class="modal-title">Record sale <span class="admin-lock">🔒 ADMIN ONLY</span></div>
      <button class="modal-close" onclick="closeModal('addSaleModal')">&#10005;</button>
    </div>
    <div class="modal-body">
      <div class="modal-section-title">Sale details</div>
      <div class="form-grid">
        <div class="form-group"><label>Invoice number <span class="required">*</span></label><input type="text" id="sale-invoice" placeholder="e.g. SALE-2025-001"></div>
        <div class="form-group"><label>Sale date <span class="required">*</span></label><input type="date" id="sale-date"></div>
        <div class="form-group"><label>Sales channel</label>
          <select id="sale-channel">
            <option>Retail Store</option><option>Website</option><option>Amazon</option><option>Flipkart</option><option>Meesho</option><option>Myntra</option><option>Nykaa</option><option>Other</option>
          </select>
        </div>
        <div class="form-group"><label>Warehouse fulfilled</label>
          <select id="sale-warehouse">
            <option>Mumbai Central</option><option>Delhi North</option><option>Bangalore Hub</option><option>Hyderabad Depot</option>
          </select>
        </div>
      </div>
      <div class="modal-section-title">Customer information</div>
      <div class="form-grid">
        <div class="form-group"><label>Customer name</label><input type="text" id="sale-customer" placeholder="Full name"></div>
        <div class="form-group"><label>Phone</label><input type="tel" id="sale-phone" placeholder="+91 9876543210"></div>
        <div class="form-group"><label>Email</label><input type="email" id="sale-email" placeholder="customer@example.com"></div>
        <div class="form-group"><label>Payment method</label>
          <select id="sale-payment"><option>UPI</option><option>Credit Card</option><option>Debit Card</option><option>Cash</option><option>Net Banking</option><option>COD</option></select>
        </div>
      </div>
      <div class="modal-section-title">Product & pricing</div>
      <div class="form-grid">
        <div class="form-group"><label>Product <span class="required">*</span></label>
          <select id="sale-product" onchange="autofillSalePrice()"><option value="">— Select product —</option></select>
        </div>
        <div class="form-group"><label>Quantity <span class="required">*</span></label><input type="number" id="sale-qty" value="1" min="1" oninput="updateSaleTotal()"></div>
        <div class="form-group"><label>Selling price (₹) <span class="required">*</span></label><input type="number" id="sale-price" placeholder="0" oninput="updateSaleTotal()"></div>
        <div class="form-group"><label>Discount (₹)</label><input type="number" id="sale-discount" value="0" min="0" oninput="updateSaleTotal()"></div>
        <div class="form-group"><label>Tax %</label><input type="number" id="sale-tax" value="18" min="0" max="28" oninput="updateSaleTotal()"></div>
        <div class="form-group"><label>Total amount (₹)</label><input type="text" id="sale-total" readonly style="background:var(--surface2);color:var(--green);font-weight:700;font-family:var(--mono)"></div>
      </div>
      <div class="form-group" style="margin-bottom:0"><label>Notes</label><textarea id="sale-notes" placeholder="Any notes about this sale"></textarea></div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-ghost btn-sm" onclick="closeModal('addSaleModal')">Cancel</button>
      <button class="btn btn-success btn-sm" onclick="addSale()">💾 Record sale</button>
    </div>
  </div>
</div>

<!-- APP SHELL -->
<div class="app-shell">

  <!-- TOPBAR -->
  <header class="topbar">
    <div class="topbar-logo">
      <div class="logo-cube">I</div>
      IMCS
    </div>
    <div class="topbar-search">
      <span class="search-icon">&#128269;</span>
      <input type="text" placeholder="Search products, SKUs, suppliers, warehouses, transfers…" id="globalSearch" autocomplete="off">
      <div class="search-dropdown" id="searchDropdown"></div>
    </div>
    <div class="topbar-right">
      <div class="live-badge"><div class="live-dot"></div>LIVE</div>
      <div class="topbar-time" id="clockDisplay">--:--:--</div>
      <div class="notif-btn" onclick="showNotifications()">&#128276;<div class="notif-dot"></div></div>
      <div class="avatar" title="Admin">AD<div class="admin-badge">ADMIN</div></div>
    </div>
  </header>

  <!-- SIDEBAR -->
  <nav class="sidebar">
    <div class="sidebar-section">
      <div class="sidebar-section-label">Overview</div>
      <div class="nav-item active" data-page="dashboard"><span class="nav-icon">&#9962;</span>Dashboard</div>
      <div class="nav-item" data-page="analytics"><span class="nav-icon">&#128200;</span>Analytics</div>
    </div>
    <div class="sidebar-divider"></div>
    <div class="sidebar-section">
      <div class="sidebar-section-label">Inventory</div>
      <div class="nav-item" data-page="products"><span class="nav-icon">&#128420;</span>Products<span class="nav-badge nb-blue" id="nav-products-count">0</span></div>
      <div class="nav-item" data-page="warehouses"><span class="nav-icon">&#127981;</span>Warehouses</div>
      <div class="nav-item" data-page="transfers"><span class="nav-icon">&#8644;</span>Transfers</div>
      <div class="nav-item" data-page="reorder"><span class="nav-icon">&#9888;</span>Reorder Alerts<span class="nav-badge nb-red" id="nav-reorder-count">0</span></div>
    </div>
    <div class="sidebar-divider"></div>
    <div class="sidebar-section">
      <div class="sidebar-section-label">Admin</div>
      <div class="nav-item" data-page="suppliers"><span class="nav-icon">&#128101;</span>Suppliers<span class="admin-only-marker">ADMIN</span></div>
      <div class="nav-item" data-page="purchases"><span class="nav-icon">&#128230;</span>Purchases<span class="admin-only-marker">ADMIN</span></div>
      <div class="nav-item" data-page="sales"><span class="nav-icon">&#128181;</span>Sales<span class="admin-only-marker">ADMIN</span></div>
    </div>
    <div class="sidebar-divider"></div>
    <div class="sidebar-section">
      <div class="sidebar-section-label">Price Engine</div>
      <div class="nav-item" data-page="priceMonitor"><span class="nav-icon">&#128250;</span>Live Monitor</div>
      <div class="nav-item" data-page="priceRules"><span class="nav-icon">&#9881;</span>Pricing Rules</div>
      <div class="nav-item" data-page="priceHistory"><span class="nav-icon">&#128337;</span>Price History</div>
    </div>
    <div class="sidebar-divider"></div>
    <div class="sidebar-section">
      <div class="sidebar-section-label">Reports</div>
      <div class="nav-item" data-page="reports"><span class="nav-icon">&#128196;</span>Reports</div>
    </div>
  </nav>

  <!-- MAIN -->
  <main class="main-content">

    <!-- DASHBOARD -->
    <div class="page active" id="page-dashboard">
      <div class="alert-ticker">
        <div class="ticker-label">&#9888; ALERTS</div>
        <div class="ticker-scroll"><div class="ticker-inner" id="tickerInner"></div></div>
      </div>

      <div class="page-header">
        <div><div class="page-title">Control dashboard</div><div class="page-subtitle">Real-time inventory & pricing overview — <span id="dashDate"></span></div></div>
        <div class="btn-row">
          <button class="btn btn-ghost btn-sm" onclick="exportReport()">&#128196; Export</button>
          <button class="btn btn-primary btn-sm" onclick="openModal('addProductModal')">+ Add product</button>
        </div>
      </div>

      <div class="kpi-grid">
        <div class="kpi blue"><div class="kpi-label">Total SKUs</div><div class="kpi-value blue" id="kpi-skus">0</div><div class="kpi-delta">Across all warehouses</div></div>
        <div class="kpi green"><div class="kpi-label">Total stock</div><div class="kpi-value green" id="kpi-stock">0</div><div class="kpi-delta">Units available</div></div>
        <div class="kpi amber"><div class="kpi-label">Inventory value</div><div class="kpi-value amber" id="kpi-value">₹0</div><div class="kpi-delta">At cost price</div></div>
        <div class="kpi red"><div class="kpi-label">Low stock alerts</div><div class="kpi-value red" id="kpi-alerts">0</div><div class="kpi-delta">Require reorder</div></div>
        <div class="kpi purple"><div class="kpi-label">Total sales</div><div class="kpi-value purple" id="kpi-sales">₹0</div><div class="kpi-delta" id="kpi-sales-count">0 transactions</div></div>
        <div class="kpi cyan"><div class="kpi-label">Total purchases</div><div class="kpi-value cyan" id="kpi-purchases">₹0</div><div class="kpi-delta" id="kpi-purchases-count">0 POs</div></div>
      </div>

      <div class="grid-60-40">
        <div class="card">
          <div class="card-header">
            <div><div class="card-title">Stock movement — 30 days</div><div class="card-sub">Based on recorded sales & purchases</div></div>
          </div>
          <div class="card-body">
            <div class="chart-wrap" style="height:220px"><canvas id="stockMovementChart"></canvas></div>
          </div>
        </div>
        <div class="card">
          <div class="card-header"><div class="card-title">Category breakdown</div><div class="card-sub">By inventory value</div></div>
          <div class="card-body">
            <div class="chart-wrap" style="height:220px"><canvas id="categoryChart"></canvas></div>
          </div>
        </div>
      </div>

      <div class="grid-2">
        <div class="card">
          <div class="card-header">
            <div><div class="card-title">&#128250; Competitor price delta</div><div class="card-sub">Our price vs cheapest platform</div></div>
            <span class="pill pill-cyan">Live</span>
          </div>
          <div class="card-body" style="padding:0"><div id="dashPriceDelta"></div></div>
        </div>
        <div class="card">
          <div class="card-header"><div class="card-title">&#9888; Reorder alerts</div><div class="card-sub">Items below threshold</div></div>
          <div class="card-body" style="padding:0"><div id="dashReorderList"></div></div>
        </div>
      </div>

      <div class="card" style="margin-bottom:16px">
        <div class="card-header">
          <div><div class="card-title">Warehouse capacity utilisation</div><div class="card-sub">Real-time fill levels</div></div>
          <button class="btn btn-ghost btn-sm" onclick="openModal('transferModal')">&#8644; Transfer stock</button>
        </div>
        <div class="card-body">
          <div class="warehouse-grid" id="dashWarehouseGrid"></div>
        </div>
      </div>
    </div>

    <!-- PRODUCTS -->
    <div class="page" id="page-products">
      <div class="page-header">
        <div><div class="page-title">Products</div><div class="page-subtitle">All SKUs across all warehouses</div></div>
        <div class="btn-row">
          <button class="btn btn-primary btn-sm" onclick="openModal('addProductModal')">+ Add product</button>
        </div>
      </div>
      <div class="card" style="margin-bottom:1rem">
        <div class="card-body" style="padding:0.75rem 1rem">
          <div style="display:flex;gap:10px;flex-wrap:wrap;align-items:center">
            <input type="text" placeholder="Filter products…" style="background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:7px 12px;font-size:13px;color:var(--text);outline:none;flex:1;min-width:180px;font-family:var(--sans)" oninput="filterProducts(this.value)">
            <select style="background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:7px 12px;font-size:13px;color:var(--text);outline:none;font-family:var(--sans)" onchange="filterByCategory(this.value)">
              <option value="">All categories</option>
              <option>Eyeglasses</option><option>Sunglasses</option><option>Contact Lenses</option><option>Accessories</option>
            </select>
            <select style="background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:7px 12px;font-size:13px;color:var(--text);outline:none;font-family:var(--sans)" onchange="filterByWarehouse(this.value)">
              <option value="">All warehouses</option>
              <option>Mumbai Central</option><option>Delhi North</option><option>Bangalore Hub</option><option>Hyderabad Depot</option>
            </select>
          </div>
        </div>
      </div>
      <div class="card">
        <div class="tbl-wrap">
          <table>
            <thead><tr>
              <th>Product</th><th>SKU</th><th>Category</th><th>Warehouse</th>
              <th>Stock</th><th>Cost</th><th>MRP</th><th>Our price</th><th>Margin</th><th>Status</th><th>Actions</th>
            </tr></thead>
            <tbody id="productsTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- WAREHOUSES -->
    <div class="page" id="page-warehouses">
      <div class="page-header">
        <div><div class="page-title">Warehouses</div><div class="page-subtitle">Multi-location inventory control</div></div>
        <button class="btn btn-ghost btn-sm" onclick="openModal('transferModal')">&#8644; Transfer stock</button>
      </div>
      <div class="kpi-grid" id="whKpiGrid"></div>
      <div class="card">
        <div class="card-header"><div class="card-title">Detailed warehouse inventory</div></div>
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>Warehouse</th><th>Location</th><th>SKUs</th><th>Total units</th><th>Capacity</th><th>Fill %</th><th>Value</th><th>Status</th></tr></thead>
            <tbody id="whTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- TRANSFERS -->
    <div class="page" id="page-transfers">
      <div class="page-header">
        <div><div class="page-title">Stock transfers</div><div class="page-subtitle">Inter-warehouse movement log</div></div>
        <button class="btn btn-primary btn-sm" onclick="openModal('transferModal')">+ New transfer</button>
      </div>
      <div class="card">
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>Transfer ID</th><th>Product</th><th>Qty</th><th>From</th><th>To</th><th>Reason</th><th>Date</th><th>Status</th></tr></thead>
            <tbody id="transfersTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- REORDER -->
    <div class="page" id="page-reorder">
      <div class="page-header">
        <div><div class="page-title">Reorder alerts</div><div class="page-subtitle">Items requiring immediate replenishment</div></div>
      </div>
      <div class="kpi-grid" style="margin-bottom:1rem">
        <div class="kpi red"><div class="kpi-label">Critical (0 stock)</div><div class="kpi-value red" id="ra-critical">0</div></div>
        <div class="kpi amber"><div class="kpi-label">Low stock</div><div class="kpi-value amber" id="ra-low">0</div></div>
        <div class="kpi blue"><div class="kpi-label">POs pending</div><div class="kpi-value blue" id="ra-po">0</div></div>
        <div class="kpi green"><div class="kpi-label">Total reorder value</div><div class="kpi-value green" id="ra-value">₹0</div></div>
      </div>
      <div class="card">
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>Product</th><th>SKU</th><th>Warehouse</th><th>Current stock</th><th>Reorder point</th><th>Suggested qty</th><th>Supplier</th><th>Lead time</th><th>Action</th></tr></thead>
            <tbody id="reorderTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- ════════════════ SUPPLIERS (ADMIN) ════════════════ -->
    <div class="page" id="page-suppliers">
      <div class="page-header">
        <div>
          <div class="page-title">Suppliers <span class="admin-lock" style="font-size:11px;vertical-align:middle">🔒 ADMIN</span></div>
          <div class="page-subtitle">Manually manage vendor database · Admin-only access</div>
        </div>
        <button class="btn btn-purple btn-sm" onclick="openModal('addSupplierModal')">+ Add supplier</button>
      </div>
      <div class="kpi-grid">
        <div class="kpi purple"><div class="kpi-label">Total suppliers</div><div class="kpi-value purple" id="sup-total">0</div></div>
        <div class="kpi green"><div class="kpi-label">Active</div><div class="kpi-value green" id="sup-active">0</div></div>
        <div class="kpi blue"><div class="kpi-label">Avg lead time</div><div class="kpi-value blue" id="sup-lead-avg">0d</div></div>
        <div class="kpi amber"><div class="kpi-label">Total credit</div><div class="kpi-value amber" id="sup-credit-total">₹0</div></div>
      </div>
      <div class="card">
        <div class="card-header">
          <div><div class="card-title">Supplier directory</div><div class="card-sub">All vendors added by admin</div></div>
        </div>
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>Supplier</th><th>Contact person</th><th>Phone</th><th>Email</th><th>Type</th><th>Lead time</th><th>Payment</th><th>Credit limit</th><th>Status</th><th>Actions</th></tr></thead>
            <tbody id="suppliersTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- ════════════════ PURCHASES (ADMIN) ════════════════ -->
    <div class="page" id="page-purchases">
      <div class="page-header">
        <div>
          <div class="page-title">Purchase records <span class="admin-lock" style="font-size:11px;vertical-align:middle">🔒 ADMIN</span></div>
          <div class="page-subtitle">Manually record purchases from suppliers · Admin-only access</div>
        </div>
        <button class="btn btn-purple btn-sm" onclick="openPurchaseModal()">+ Record purchase</button>
      </div>
      <div class="kpi-grid">
        <div class="kpi purple"><div class="kpi-label">Total purchases</div><div class="kpi-value purple" id="pur-count">0</div></div>
        <div class="kpi green"><div class="kpi-label">Total value</div><div class="kpi-value green" id="pur-value">₹0</div></div>
        <div class="kpi amber"><div class="kpi-label">Pending</div><div class="kpi-value amber" id="pur-pending">0</div></div>
        <div class="kpi blue"><div class="kpi-label">Received</div><div class="kpi-value blue" id="pur-received">0</div></div>
      </div>
      <div class="card">
        <div class="card-header">
          <div><div class="card-title">Purchase order log</div><div class="card-sub">All purchases entered manually</div></div>
        </div>
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>PO #</th><th>Invoice</th><th>Date</th><th>Supplier</th><th>Product</th><th>Qty</th><th>Unit cost</th><th>Total</th><th>Payment</th><th>Status</th><th>Actions</th></tr></thead>
            <tbody id="purchasesTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- ════════════════ SALES (ADMIN) ════════════════ -->
    <div class="page" id="page-sales">
      <div class="page-header">
        <div>
          <div class="page-title">Sales records <span class="admin-lock" style="font-size:11px;vertical-align:middle">🔒 ADMIN</span></div>
          <div class="page-subtitle">Manually record sales transactions · Admin-only access</div>
        </div>
        <button class="btn btn-success btn-sm" onclick="openSaleModal()">+ Record sale</button>
      </div>
      <div class="kpi-grid">
        <div class="kpi green"><div class="kpi-label">Total sales</div><div class="kpi-value green" id="sale-count">0</div></div>
        <div class="kpi blue"><div class="kpi-label">Revenue</div><div class="kpi-value blue" id="sale-revenue">₹0</div></div>
        <div class="kpi purple"><div class="kpi-label">Units sold</div><div class="kpi-value purple" id="sale-units">0</div></div>
        <div class="kpi amber"><div class="kpi-label">Avg ticket</div><div class="kpi-value amber" id="sale-avg">₹0</div></div>
      </div>
      <div class="card">
        <div class="card-header">
          <div><div class="card-title">Sales transaction log</div><div class="card-sub">All sales entered manually</div></div>
        </div>
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>Invoice</th><th>Date</th><th>Customer</th><th>Product</th><th>Channel</th><th>Qty</th><th>Price</th><th>Discount</th><th>Total</th><th>Payment</th><th>Actions</th></tr></thead>
            <tbody id="salesTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- PRICE MONITOR -->
    <div class="page" id="page-priceMonitor">
      <div class="page-header">
        <div><div class="page-title">&#128250; Live price monitor</div><div class="page-subtitle">Competitor prices · Auto-update enabled</div></div>
        <div class="btn-row">
          <button class="btn btn-ghost btn-sm" id="refreshAllBtn" onclick="refreshAllPrices()">&#8635; Refresh all</button>
          <button class="btn btn-primary btn-sm" onclick="applyAllRules()">&#9889; Apply rules now</button>
        </div>
      </div>
      <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:1rem" id="platformSummaryRow"></div>
      <div class="card" style="margin-bottom:16px">
        <div class="card-header">
          <div><div class="card-title">Product price comparison</div><div class="card-sub">Our price vs all platforms · Last updated: <span id="lastUpdated">--</span></div></div>
        </div>
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>Product</th><th>Our price</th><th>Amazon</th><th>Flipkart</th><th>Meesho</th><th>Myntra</th><th>Nykaa</th><th>Best</th><th>Gap</th><th>Action</th></tr></thead>
            <tbody id="priceTableBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- PRICE RULES -->
    <div class="page" id="page-priceRules">
      <div class="page-header">
        <div><div class="page-title">Pricing rules engine</div><div class="page-subtitle">Dynamic pricing logic</div></div>
        <button class="btn btn-primary btn-sm" onclick="saveRules()">&#10003; Save rules</button>
      </div>
      <div class="card"><div class="card-header"><div class="card-title">Active rules</div></div><div class="card-body" id="rulesContainer"></div></div>
    </div>

    <!-- PRICE HISTORY -->
    <div class="page" id="page-priceHistory">
      <div class="page-header">
        <div><div class="page-title">Price history</div><div class="page-subtitle">Track all price changes over time</div></div>
      </div>
      <div class="card">
        <div class="card-header"><div class="card-title">Change log</div></div>
        <div class="tbl-wrap">
          <table>
            <thead><tr><th>Timestamp</th><th>Product</th><th>Old price</th><th>New price</th><th>Change</th><th>Trigger</th></tr></thead>
            <tbody id="priceHistoryBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- ANALYTICS -->
    <div class="page" id="page-analytics">
      <div class="page-header"><div><div class="page-title">Analytics</div><div class="page-subtitle">Performance insights from recorded data</div></div></div>
      <div class="grid-2">
        <div class="card"><div class="card-header"><div class="card-title">Sales trend</div></div><div class="card-body"><div class="chart-wrap" style="height:220px"><canvas id="salesTrendChart"></canvas></div></div></div>
        <div class="card"><div class="card-header"><div class="card-title">Purchase vs sales</div></div><div class="card-body"><div class="chart-wrap" style="height:220px"><canvas id="purSalesChart"></canvas></div></div></div>
      </div>
    </div>

    <!-- REPORTS -->
    <div class="page" id="page-reports">
      <div class="page-header"><div><div class="page-title">Reports</div><div class="page-subtitle">Generate and export operational reports</div></div></div>
      <div class="grid-3">
        <div class="card" style="cursor:pointer" onclick="generateReport('inventory')"><div class="card-body" style="text-align:center;padding:2rem"><div style="font-size:36px;margin-bottom:1rem">&#128230;</div><div style="font-weight:700;margin-bottom:4px">Inventory snapshot</div><div style="font-size:12px;color:var(--muted2)">Stock across all warehouses</div></div></div>
        <div class="card" style="cursor:pointer" onclick="generateReport('sales')"><div class="card-body" style="text-align:center;padding:2rem"><div style="font-size:36px;margin-bottom:1rem">&#128181;</div><div style="font-weight:700;margin-bottom:4px">Sales report</div><div style="font-size:12px;color:var(--muted2)">All sales transactions</div></div></div>
        <div class="card" style="cursor:pointer" onclick="generateReport('purchase')"><div class="card-body" style="text-align:center;padding:2rem"><div style="font-size:36px;margin-bottom:1rem">&#128230;</div><div style="font-weight:700;margin-bottom:4px">Purchase report</div><div style="font-size:12px;color:var(--muted2)">All purchases & POs</div></div></div>
        <div class="card" style="cursor:pointer" onclick="generateReport('supplier')"><div class="card-body" style="text-align:center;padding:2rem"><div style="font-size:36px;margin-bottom:1rem">&#128101;</div><div style="font-weight:700;margin-bottom:4px">Supplier directory</div><div style="font-size:12px;color:var(--muted2)">Full vendor list</div></div></div>
        <div class="card" style="cursor:pointer" onclick="generateReport('reorder')"><div class="card-body" style="text-align:center;padding:2rem"><div style="font-size:36px;margin-bottom:1rem">&#9888;</div><div style="font-weight:700;margin-bottom:4px">Reorder report</div><div style="font-size:12px;color:var(--muted2)">Items needing replenishment</div></div></div>
        <div class="card" style="cursor:pointer" onclick="generateReport('pricing')"><div class="card-body" style="text-align:center;padding:2rem"><div style="font-size:36px;margin-bottom:1rem">&#128200;</div><div style="font-weight:700;margin-bottom:4px">Pricing analysis</div><div style="font-size:12px;color:var(--muted2)">Competitor comparison</div></div></div>
      </div>
    </div>

  </main>
</div>

<script>
// ═══════════════════════════════════════════════════════════════════════
// DATA STORE — RESET: no suppliers, no sales, no purchases
// ═══════════════════════════════════════════════════════════════════════
const WAREHOUSES = [
  { id:'wh1', name:'Mumbai Central',   location:'Mumbai, MH',   capacity:15000 },
  { id:'wh2', name:'Delhi North',      location:'Delhi, NCT',   capacity:20000 },
  { id:'wh3', name:'Bangalore Hub',    location:'Bengaluru, KA',capacity:18000 },
  { id:'wh4', name:'Hyderabad Depot',  location:'Hyderabad, TS',capacity:12000 },
];

// Empty by default — admin adds them
let SUPPLIERS = [];
let PURCHASES = [];
let SALES = [];

const PRODUCTS = [
  { id:'p01', name:'Lenskart Air LA E15182',    sku:'LK-AIR-15182',    cat:'Eyeglasses',    wh:'wh1', cost:3499, mrp:4999, price:4299, stock:9,   reorder:15, leadDays:7  },
  { id:'p02', name:'John Jacobs JJ E13455',     sku:'JJ-E13455',       cat:'Eyeglasses',    wh:'wh2', cost:2499, mrp:3499, price:2999, stock:18,  reorder:20, leadDays:7  },
  { id:'p03', name:'Vincent Chase VC E13601',   sku:'VC-E13601',       cat:'Eyeglasses',    wh:'wh1', cost:1999, mrp:2799, price:2399, stock:24,  reorder:25, leadDays:5  },
  { id:'p04', name:'JJ E14801 Retro Square',    sku:'JJ-E14801',       cat:'Eyeglasses',    wh:'wh3', cost:2799, mrp:3799, price:3299, stock:15,  reorder:18, leadDays:7  },
  { id:'p05', name:'Vincent Chase VC E14677',   sku:'VC-E14677',       cat:'Eyeglasses',    wh:'wh4', cost:1799, mrp:2499, price:2199, stock:6,   reorder:20, leadDays:5  },
  { id:'p06', name:'Lenskart Hustlr LH E12011', sku:'LK-HUSTLR-12011', cat:'Sunglasses',    wh:'wh2', cost:1299, mrp:1999, price:1699, stock:30,  reorder:30, leadDays:3  },
  { id:'p07', name:'JJ E11890 Titanium',        sku:'JJ-E11890',       cat:'Eyeglasses',    wh:'wh3', cost:3999, mrp:5999, price:5299, stock:3,   reorder:10, leadDays:10 },
  { id:'p08', name:'Titan Eyeplus TE E13291',   sku:'TE-E13291',       cat:'Eyeglasses',    wh:'wh1', cost:2199, mrp:2999, price:2599, stock:12,  reorder:15, leadDays:5  },
  { id:'p09', name:'Ray-Ban RB3025 Aviator',    sku:'RB-3025-AVTR',    cat:'Sunglasses',    wh:'wh2', cost:5499, mrp:7500, price:6799, stock:8,   reorder:12, leadDays:14 },
  { id:'p10', name:'Acuvue Oasys 30-pack',      sku:'ACVU-OASYS-30',   cat:'Contact Lenses',wh:'wh3', cost:899,  mrp:1299, price:1149, stock:0,   reorder:50, leadDays:7  },
  { id:'p11', name:'Lenskart Blue Shield Pro',  sku:'LK-BLUE-PRO',     cat:'Eyeglasses',    wh:'wh4', cost:1499, mrp:2299, price:1999, stock:22,  reorder:20, leadDays:5  },
  { id:'p12', name:'Fastrack NM0071BK1',        sku:'FT-NM0071BK1',    cat:'Sunglasses',    wh:'wh1', cost:699,  mrp:995,  price:849,  stock:45,  reorder:40, leadDays:5  },
  { id:'p13', name:'Oakley Holbrook OO9102',    sku:'OAK-HOL-9102',    cat:'Sunglasses',    wh:'wh2', cost:7499, mrp:10500,price:9499, stock:5,   reorder:8,  leadDays:21 },
  { id:'p14', name:'Peyush Bansal Signature',   sku:'LK-PBS-SIGN',     cat:'Eyeglasses',    wh:'wh3', cost:3299, mrp:4799, price:4199, stock:11,  reorder:12, leadDays:7  },
  { id:'p15', name:'CooperVision Biofinity',    sku:'CV-BIOF-6PK',     cat:'Contact Lenses',wh:'wh4', cost:1099, mrp:1599, price:1399, stock:38,  reorder:30, leadDays:7  },
];

const PLATFORMS = ['Amazon','Flipkart','Meesho','Myntra','Nykaa'];
function genCompPrices(ourPrice){const p={};PLATFORMS.forEach(pl=>{p[pl]=Math.round(ourPrice*(0.85+Math.random()*0.30)/10)*10});return p}
let PRICE_DATA = {};
PRODUCTS.forEach(p=>{PRICE_DATA[p.id]={ourPrice:p.price,competitors:genCompPrices(p.price),lastChecked:new Date(),ruleApplied:'None'}});

const PRICING_RULES = [
  { id:'r1', name:'Beat lowest competitor', desc:'Price ours 2% below cheapest platform price', enabled:true,  impact:'Active',    triggered:0 },
  { id:'r2', name:'Match Amazon Prime',     desc:'If Amazon is cheaper, match within 1%',        enabled:true,  impact:'Active',    triggered:0 },
  { id:'r3', name:'Margin floor guard',     desc:'Never price below cost + 8% margin',            enabled:true,  impact:'Protective',triggered:0 },
  { id:'r4', name:'High-demand surge',      desc:'If stock < reorder point, increase 5%',         enabled:false, impact:'Paused',    triggered:0 },
  { id:'r5', name:'Clearance mode',         desc:'Dead stock (30d): discount 15% off MRP',        enabled:false, impact:'Paused',    triggered:0 },
];

let TRANSFERS = [];
let PRICE_HISTORY = [];

// Warehouse stats computed from products
function computeWarehouseStats(){
  WAREHOUSES.forEach(w=>{
    const pr=PRODUCTS.filter(p=>p.wh===w.id);
    w.skus=pr.length;
    w.units=pr.reduce((s,p)=>s+p.stock,0);
    w.value=pr.reduce((s,p)=>s+(p.cost*p.stock),0);
  });
}
computeWarehouseStats();

// ═══════════════════════════════════════════════════════════════════════
// NAVIGATION
// ═══════════════════════════════════════════════════════════════════════
document.querySelectorAll('.nav-item').forEach(el=>{
  el.addEventListener('click',function(){
    document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
    this.classList.add('active');
    const page=this.dataset.page;
    document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
    const pg=document.getElementById('page-'+page);
    if(pg)pg.classList.add('active');
    renderPage(page);
  });
});

function renderPage(page){
  if(page==='dashboard')    renderDashboard();
  if(page==='products')     renderProducts();
  if(page==='warehouses')   renderWarehouses();
  if(page==='transfers')    renderTransfers();
  if(page==='reorder')      renderReorder();
  if(page==='suppliers')    renderSuppliers();
  if(page==='purchases')    renderPurchases();
  if(page==='sales')        renderSales();
  if(page==='priceMonitor') renderPriceMonitor();
  if(page==='priceRules')   renderPriceRules();
  if(page==='priceHistory') renderPriceHistory();
  if(page==='analytics')    renderAnalytics();
}

// ═══════════════════════════════════════════════════════════════════════
// CLOCK
// ═══════════════════════════════════════════════════════════════════════
function updateClock(){document.getElementById('clockDisplay').textContent=new Date().toLocaleTimeString('en-IN',{hour:'2-digit',minute:'2-digit',second:'2-digit'})}
setInterval(updateClock,1000);updateClock();
document.getElementById('dashDate').textContent=new Date().toLocaleDateString('en-IN',{weekday:'long',day:'numeric',month:'long',year:'numeric'});

// ═══════════════════════════════════════════════════════════════════════
// TOAST
// ═══════════════════════════════════════════════════════════════════════
function toast(msg,type='info',dur=3500){
  const icons={info:'&#8505;',success:'&#10003;',warning:'&#9888;',error:'&#10005;'};
  const colors={info:'var(--accent)',success:'var(--green)',warning:'var(--amber)',error:'var(--red)'};
  const t=document.createElement('div');t.className='toast';
  t.innerHTML=`<span class="toast-icon" style="color:${colors[type]}">${icons[type]}</span><span>${msg}</span>`;
  document.getElementById('toastContainer').appendChild(t);
  setTimeout(()=>t.remove(),dur);
}

// ═══════════════════════════════════════════════════════════════════════
// MODALS
// ═══════════════════════════════════════════════════════════════════════
function openModal(id){document.getElementById(id).classList.add('open')}
function closeModal(id){document.getElementById(id).classList.remove('open')}
document.querySelectorAll('.modal-overlay').forEach(m=>m.addEventListener('click',e=>{if(e.target===m)m.classList.remove('open')}));

// ═══════════════════════════════════════════════════════════════════════
// ★★★ FUNCTIONAL GLOBAL SEARCH ★★★
// ═══════════════════════════════════════════════════════════════════════
const searchInput = document.getElementById('globalSearch');
const searchDropdown = document.getElementById('searchDropdown');

function highlight(text, query){
  if(!query) return text;
  const re = new RegExp('('+query.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')+')','gi');
  return text.replace(re,'<span class="search-highlight">$1</span>');
}

function performSearch(query){
  query = (query||'').trim().toLowerCase();
  if(query.length < 1){
    searchDropdown.classList.remove('open');
    return;
  }

  const results = {products:[], suppliers:[], warehouses:[], transfers:[], purchases:[], sales:[]};

  // Products
  PRODUCTS.forEach(p=>{
    if(p.name.toLowerCase().includes(query) || p.sku.toLowerCase().includes(query) || p.cat.toLowerCase().includes(query)){
      results.products.push(p);
    }
  });
  // Suppliers
  SUPPLIERS.forEach(s=>{
    if((s.name||'').toLowerCase().includes(query) || (s.contact||'').toLowerCase().includes(query) || (s.email||'').toLowerCase().includes(query) || (s.phone||'').includes(query)){
      results.suppliers.push(s);
    }
  });
  // Warehouses
  WAREHOUSES.forEach(w=>{
    if(w.name.toLowerCase().includes(query) || w.location.toLowerCase().includes(query)){
      results.warehouses.push(w);
    }
  });
  // Transfers
  TRANSFERS.forEach(t=>{
    if(t.id.toLowerCase().includes(query) || t.product.toLowerCase().includes(query) || t.from.toLowerCase().includes(query) || t.to.toLowerCase().includes(query)){
      results.transfers.push(t);
    }
  });
  // Purchases
  PURCHASES.forEach(p=>{
    if(p.po.toLowerCase().includes(query) || (p.invoice||'').toLowerCase().includes(query) || p.supplier.toLowerCase().includes(query) || p.product.toLowerCase().includes(query)){
      results.purchases.push(p);
    }
  });
  // Sales
  SALES.forEach(s=>{
    if(s.invoice.toLowerCase().includes(query) || (s.customer||'').toLowerCase().includes(query) || s.product.toLowerCase().includes(query) || (s.channel||'').toLowerCase().includes(query)){
      results.sales.push(s);
    }
  });

  const totalCount = Object.values(results).reduce((a,b)=>a+b.length,0);

  if(totalCount===0){
    searchDropdown.innerHTML = `<div class="search-empty">No results found for "<strong>${query}</strong>"</div>`;
    searchDropdown.classList.add('open');
    return;
  }

  let html = '';
  if(results.products.length){
    html += `<div class="search-group"><div class="search-group-label">&#128420; Products (${results.products.length})</div>`;
    results.products.slice(0,5).forEach(p=>{
      const wh = WAREHOUSES.find(w=>w.id===p.wh)?.name||'—';
      html += `<div class="search-result" onclick="goToSearchResult('products','${p.id}')">
        <div class="search-result-icon">🕶</div>
        <div class="search-result-body">
          <div class="search-result-title">${highlight(p.name,query)}</div>
          <div class="search-result-sub">${highlight(p.sku,query)} · ${p.cat} · ${wh}</div>
        </div>
        <div class="search-result-meta">₹${p.price.toLocaleString('en-IN')} · ${p.stock}u</div>
      </div>`;
    });
    html += `</div>`;
  }
  if(results.suppliers.length){
    html += `<div class="search-group"><div class="search-group-label">&#128101; Suppliers (${results.suppliers.length})</div>`;
    results.suppliers.slice(0,5).forEach(s=>{
      html += `<div class="search-result" onclick="goToSearchResult('suppliers','${s.id}')">
        <div class="search-result-icon">🏢</div>
        <div class="search-result-body">
          <div class="search-result-title">${highlight(s.name,query)}</div>
          <div class="search-result-sub">${highlight(s.contact||'',query)} · ${s.phone||''}</div>
        </div>
        <div class="search-result-meta">${s.leadDays||0}d lead</div>
      </div>`;
    });
    html += `</div>`;
  }
  if(results.warehouses.length){
    html += `<div class="search-group"><div class="search-group-label">&#127981; Warehouses (${results.warehouses.length})</div>`;
    results.warehouses.forEach(w=>{
      const fill = w.capacity?Math.round((w.units/w.capacity)*100):0;
      html += `<div class="search-result" onclick="goToSearchResult('warehouses','${w.id}')">
        <div class="search-result-icon">📦</div>
        <div class="search-result-body">
          <div class="search-result-title">${highlight(w.name,query)}</div>
          <div class="search-result-sub">${highlight(w.location,query)}</div>
        </div>
        <div class="search-result-meta">${fill}% full</div>
      </div>`;
    });
    html += `</div>`;
  }
  if(results.purchases.length){
    html += `<div class="search-group"><div class="search-group-label">&#128230; Purchases (${results.purchases.length})</div>`;
    results.purchases.slice(0,5).forEach(p=>{
      html += `<div class="search-result" onclick="goToSearchResult('purchases','${p.po}')">
        <div class="search-result-icon">🧾</div>
        <div class="search-result-body">
          <div class="search-result-title">${highlight(p.po,query)} — ${highlight(p.product,query)}</div>
          <div class="search-result-sub">${highlight(p.supplier,query)} · ${p.date}</div>
        </div>
        <div class="search-result-meta">₹${p.total.toLocaleString('en-IN')}</div>
      </div>`;
    });
    html += `</div>`;
  }
  if(results.sales.length){
    html += `<div class="search-group"><div class="search-group-label">&#128181; Sales (${results.sales.length})</div>`;
    results.sales.slice(0,5).forEach(s=>{
      html += `<div class="search-result" onclick="goToSearchResult('sales','${s.invoice}')">
        <div class="search-result-icon">💳</div>
        <div class="search-result-body">
          <div class="search-result-title">${highlight(s.invoice,query)} — ${highlight(s.product,query)}</div>
          <div class="search-result-sub">${highlight(s.customer||'Walk-in',query)} · ${s.date}</div>
        </div>
        <div class="search-result-meta">₹${s.total.toLocaleString('en-IN')}</div>
      </div>`;
    });
    html += `</div>`;
  }
  if(results.transfers.length){
    html += `<div class="search-group"><div class="search-group-label">&#8644; Transfers (${results.transfers.length})</div>`;
    results.transfers.slice(0,5).forEach(t=>{
      html += `<div class="search-result" onclick="goToSearchResult('transfers','${t.id}')">
        <div class="search-result-icon">🚚</div>
        <div class="search-result-body">
          <div class="search-result-title">${highlight(t.id,query)} — ${highlight(t.product,query)}</div>
          <div class="search-result-sub">${highlight(t.from,query)} → ${highlight(t.to,query)}</div>
        </div>
        <div class="search-result-meta">${t.qty} units</div>
      </div>`;
    });
    html += `</div>`;
  }

  searchDropdown.innerHTML = html;
  searchDropdown.classList.add('open');
}

function goToSearchResult(section,id){
  searchDropdown.classList.remove('open');
  searchInput.value = '';
  // Navigate
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  const nav = document.querySelector(`.nav-item[data-page="${section}"]`);
  if(nav) nav.classList.add('active');
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  const pg = document.getElementById('page-'+section);
  if(pg) pg.classList.add('active');
  renderPage(section);
  toast(`Navigated to ${section}`,'info',2000);
}

searchInput.addEventListener('input', e => performSearch(e.target.value));
searchInput.addEventListener('focus', () => { if(searchInput.value) performSearch(searchInput.value); });
document.addEventListener('click', e => {
  if(!e.target.closest('.topbar-search')) searchDropdown.classList.remove('open');
});
searchInput.addEventListener('keydown', e => {
  if(e.key==='Escape'){searchDropdown.classList.remove('open');searchInput.blur();}
});

// ═══════════════════════════════════════════════════════════════════════
// TICKER
// ═══════════════════════════════════════════════════════════════════════
function buildTicker(){
  const alerts = [
    '⚠ Acuvue Oasys 30-pack: OUT OF STOCK at Bangalore Hub',
    '⚠ JJ E11890 Titanium: 3 units left — below reorder point',
    '🔒 Admin required to add suppliers, purchases & sales',
    '⚠ Vincent Chase VC E14677: 6 units left at Hyderabad',
    '📈 Price engine monitoring 5 platforms every 15 minutes',
    '📊 Add supplier, purchase & sales records from Admin panel',
  ];
  const text = [...alerts,...alerts].join('   ·   ');
  document.getElementById('tickerInner').innerHTML = `<span>${text}</span><span>${text}</span>`;
}
buildTicker();

// ═══════════════════════════════════════════════════════════════════════
// DASHBOARD
// ═══════════════════════════════════════════════════════════════════════
let _dashCharts = {};
function renderDashboard(){
  computeWarehouseStats();
  const totalSkus = PRODUCTS.length;
  const totalStock = PRODUCTS.reduce((s,p)=>s+p.stock,0);
  const totalValue = PRODUCTS.reduce((s,p)=>s+(p.cost*p.stock),0);
  const lowStock = PRODUCTS.filter(p=>p.stock<=p.reorder).length;
  const salesTotal = SALES.reduce((s,x)=>s+x.total,0);
  const purTotal = PURCHASES.reduce((s,x)=>s+x.total,0);

  document.getElementById('kpi-skus').textContent = totalSkus;
  document.getElementById('kpi-stock').textContent = totalStock.toLocaleString('en-IN');
  document.getElementById('kpi-value').textContent = '₹'+(totalValue/100000).toFixed(2)+'L';
  document.getElementById('kpi-alerts').textContent = lowStock;
  document.getElementById('kpi-sales').textContent = '₹'+salesTotal.toLocaleString('en-IN');
  document.getElementById('kpi-sales-count').textContent = SALES.length+' transactions';
  document.getElementById('kpi-purchases').textContent = '₹'+purTotal.toLocaleString('en-IN');
  document.getElementById('kpi-purchases-count').textContent = PURCHASES.length+' POs';

  document.getElementById('nav-products-count').textContent = totalSkus;
  document.getElementById('nav-reorder-count').textContent = lowStock;

  buildDashPriceDelta();
  buildDashReorder();
  buildDashWarehouses();
  buildDashboardCharts();
}

function buildDashboardCharts(){
  if(_dashCharts.stock){_dashCharts.stock.destroy()}
  if(_dashCharts.cat){_dashCharts.cat.destroy()}
  // Stock movement from actual data
  const days = 30;
  const labels = Array.from({length:days},(_,i)=>{
    const d=new Date();d.setDate(d.getDate()-(days-1-i));
    return d.toLocaleDateString('en-IN',{day:'numeric',month:'short'});
  });
  // Purchase per day, Sales per day
  const purPerDay = new Array(days).fill(0);
  const salPerDay = new Array(days).fill(0);
  const today = new Date();today.setHours(0,0,0,0);
  PURCHASES.forEach(p=>{
    const pd = new Date(p.date);pd.setHours(0,0,0,0);
    const diff = Math.floor((today-pd)/86400000);
    if(diff>=0 && diff<days) purPerDay[days-1-diff]+=p.qty;
  });
  SALES.forEach(s=>{
    const pd = new Date(s.date);pd.setHours(0,0,0,0);
    const diff = Math.floor((today-pd)/86400000);
    if(diff>=0 && diff<days) salPerDay[days-1-diff]+=s.qty;
  });

  _dashCharts.stock = new Chart(document.getElementById('stockMovementChart'),{
    type:'bar',
    data:{labels,datasets:[
      {label:'Inbound (purchases)',data:purPerDay,backgroundColor:'rgba(16,185,129,0.6)',borderRadius:3},
      {label:'Outbound (sales)',data:salPerDay,backgroundColor:'rgba(239,68,68,0.5)',borderRadius:3},
    ]},
    options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{color:'#94a3b8',font:{size:10}}}},scales:{x:{ticks:{color:'#64748b',font:{size:9},maxTicksLimit:8},grid:{color:'rgba(255,255,255,0.04)'}},y:{ticks:{color:'#64748b',font:{size:10}},grid:{color:'rgba(255,255,255,0.04)'}}}}
  });

  // Category donut
  const cats = {};
  PRODUCTS.forEach(p=>{cats[p.cat]=(cats[p.cat]||0)+p.cost*p.stock});
  _dashCharts.cat = new Chart(document.getElementById('categoryChart'),{
    type:'doughnut',
    data:{labels:Object.keys(cats),datasets:[{data:Object.values(cats),backgroundColor:['#3b82f6','#f59e0b','#10b981','#8b5cf6'],borderWidth:2,borderColor:'#141e2e'}]},
    options:{responsive:true,maintainAspectRatio:false,cutout:'65%',plugins:{legend:{position:'right',labels:{color:'#94a3b8',font:{size:11},padding:12}}}}
  });
}

function buildDashPriceDelta(){
  const el=document.getElementById('dashPriceDelta');
  const sample=PRODUCTS.slice(0,6);
  el.innerHTML=sample.map(p=>{
    const comp=PRICE_DATA[p.id].competitors;
    const best=Math.min(...Object.values(comp));
    const diff=p.price-best;
    const sign=diff>0?'+':diff<0?'−':'';
    const cls=diff>0?'diff-neg':diff<0?'diff-pos':'diff-zero';
    return `<div class="auto-price-row">
      <div class="apr-name">${p.name}</div>
      <div class="apr-prices">
        <span class="apr-our">Ours: ₹${p.price.toLocaleString('en-IN')}</span>
        <span class="apr-best">Best: ₹${best.toLocaleString('en-IN')}</span>
      </div>
      <div class="${cls}" style="font-size:12px;font-weight:700;font-family:var(--mono)">${sign}₹${Math.abs(diff)}</div>
    </div>`;
  }).join('');
}

function buildDashReorder(){
  const el=document.getElementById('dashReorderList');
  const low=PRODUCTS.filter(p=>p.stock<=p.reorder).slice(0,6);
  if(!low.length){el.innerHTML='<div class="empty-state" style="padding:1.5rem"><div class="empty-sub">All products are above reorder threshold ✓</div></div>';return}
  el.innerHTML=low.map(p=>{
    const wh=WAREHOUSES.find(w=>w.id===p.wh);
    const sev=p.stock===0?'pill-red':p.stock<p.reorder/2?'pill-amber':'pill-blue';
    const lbl=p.stock===0?'OUT':'LOW';
    return `<div class="auto-price-row">
      <div><div class="apr-name">${p.name}</div><div style="font-size:11px;color:var(--muted)">${wh?.name||'—'}</div></div>
      <div style="text-align:right"><span class="pill ${sev}">${lbl}: ${p.stock}</span><div style="font-size:11px;color:var(--muted);margin-top:2px">Min: ${p.reorder}</div></div>
    </div>`;
  }).join('');
}

function buildDashWarehouses(){
  const el=document.getElementById('dashWarehouseGrid');
  const colors=['#3b82f6','#10b981','#f59e0b','#8b5cf6'];
  el.innerHTML=WAREHOUSES.map((w,i)=>{
    const fill=w.capacity?Math.round((w.units/w.capacity)*100):0;
    const fillCls=fill>85?'var(--red)':fill>65?'var(--amber)':'var(--green)';
    const status=fill>85?'sd-red':fill>65?'sd-amber':'sd-green';
    return `<div class="wh-card">
      <div class="wh-header"><div class="wh-name">${w.name}</div><div class="status-row"><div class="status-dot ${status}"></div></div></div>
      <div class="wh-stats">
        <div class="wh-stat"><div class="wh-stat-val" style="color:${colors[i]}">${w.skus}</div><div class="wh-stat-lbl">SKUs</div></div>
        <div class="wh-stat"><div class="wh-stat-val">${(w.units/1000).toFixed(1)}k</div><div class="wh-stat-lbl">Units</div></div>
        <div class="wh-stat"><div class="wh-stat-val">₹${(w.value/100000).toFixed(1)}L</div><div class="wh-stat-lbl">Value</div></div>
        <div class="wh-stat"><div class="wh-stat-val" style="color:${fillCls}">${fill}%</div><div class="wh-stat-lbl">Fill</div></div>
      </div>
      <div style="font-size:11px;color:var(--muted);margin-bottom:4px">Capacity: ${w.units.toLocaleString()}/${w.capacity.toLocaleString()}</div>
      <div class="capacity-bar"><div class="capacity-fill" style="width:${fill}%;background:${fillCls}"></div></div>
    </div>`;
  }).join('');
}

// ═══════════════════════════════════════════════════════════════════════
// PRODUCTS
// ═══════════════════════════════════════════════════════════════════════
let productFilter='',catFilter='',whFilter='';
function renderProducts(){
  const filtered=PRODUCTS.filter(p=>
    (!productFilter||p.name.toLowerCase().includes(productFilter)||p.sku.toLowerCase().includes(productFilter))&&
    (!catFilter||p.cat===catFilter)&&
    (!whFilter||WAREHOUSES.find(w=>w.id===p.wh)?.name===whFilter)
  );
  const tbody=document.getElementById('productsTableBody');
  if(!filtered.length){tbody.innerHTML='<tr><td colspan="11"><div class="empty-state"><div class="empty-icon">🔍</div><div class="empty-title">No products found</div><div class="empty-sub">Try adjusting your filters</div></div></td></tr>';return}
  tbody.innerHTML=filtered.map(p=>{
    const margin=Math.round(((p.price-p.cost)/p.price)*100);
    const wh=WAREHOUSES.find(w=>w.id===p.wh)?.name||'—';
    const stockCls=p.stock===0?'pill-red':p.stock<=p.reorder?'pill-amber':'pill-green';
    const stockLbl=p.stock===0?'Out of stock':p.stock<=p.reorder?'Low':'In stock';
    return `<tr>
      <td><div style="font-weight:600;font-size:13px">${p.name}</div></td>
      <td class="mono">${p.sku}</td>
      <td><span class="pill pill-blue">${p.cat}</span></td>
      <td style="font-size:12px">${wh}</td>
      <td class="mono">${p.stock}</td>
      <td class="mono">₹${p.cost.toLocaleString('en-IN')}</td>
      <td class="mono">₹${p.mrp.toLocaleString('en-IN')}</td>
      <td class="mono" style="font-weight:700;color:var(--accent2)">₹${p.price.toLocaleString('en-IN')}</td>
      <td class="${margin>=25?'diff-pos':margin>=15?'diff-zero':'diff-neg'} mono">${margin}%</td>
      <td><span class="pill ${stockCls}">${stockLbl}</span></td>
      <td><button class="btn btn-ghost btn-sm" onclick="editProduct('${p.id}')">Edit</button></td>
    </tr>`;
  }).join('');
}
function filterProducts(v){productFilter=v.toLowerCase();renderProducts()}
function filterByCategory(v){catFilter=v;renderProducts()}
function filterByWarehouse(v){whFilter=v;renderProducts()}
function editProduct(id){toast('Editor for '+PRODUCTS.find(p=>p.id===id)?.name,'info')}

function addProduct(){
  const name=document.getElementById('np-name').value.trim();
  const sku=document.getElementById('np-sku').value.trim();
  if(!name||!sku){toast('Name and SKU required','error');return}
  const p={
    id:'p'+(PRODUCTS.length+1).toString().padStart(3,'0'),
    name,sku,
    cat:document.getElementById('np-cat').value,
    wh:['wh1','wh2','wh3','wh4'][['Mumbai Central','Delhi North','Bangalore Hub','Hyderabad Depot'].indexOf(document.getElementById('np-wh').value)],
    cost:+document.getElementById('np-cost').value||0,
    mrp:+document.getElementById('np-mrp').value||0,
    price:+document.getElementById('np-price').value||0,
    stock:+document.getElementById('np-stock').value||0,
    reorder:+document.getElementById('np-reorder').value||10,
    leadDays:+document.getElementById('np-lead').value||7,
  };
  PRODUCTS.push(p);
  PRICE_DATA[p.id]={ourPrice:p.price,competitors:genCompPrices(p.price),lastChecked:new Date(),ruleApplied:'None'};
  computeWarehouseStats();
  closeModal('addProductModal');
  ['np-name','np-sku','np-cost','np-mrp','np-price','np-stock','np-reorder','np-lead'].forEach(i=>document.getElementById(i).value='');
  if(document.getElementById('page-products').classList.contains('active'))renderProducts();
  if(document.getElementById('page-dashboard').classList.contains('active'))renderDashboard();
  toast('Product "'+p.name+'" added','success');
}

// ═══════════════════════════════════════════════════════════════════════
// WAREHOUSES
// ═══════════════════════════════════════════════════════════════════════
function renderWarehouses(){
  computeWarehouseStats();
  const kpiGrid=document.getElementById('whKpiGrid');
  const colors=['blue','green','amber','purple'];
  kpiGrid.innerHTML=WAREHOUSES.map((w,i)=>{
    const fill=w.capacity?Math.round((w.units/w.capacity)*100):0;
    return `<div class="kpi ${colors[i]}">
      <div class="kpi-label">${w.name}</div>
      <div class="kpi-value ${colors[i]}">${(w.units/1000).toFixed(1)}k</div>
      <div class="kpi-delta">${fill}% capacity · ${w.skus} SKUs</div>
    </div>`;
  }).join('');
  document.getElementById('whTableBody').innerHTML=WAREHOUSES.map(w=>{
    const fill=w.capacity?Math.round((w.units/w.capacity)*100):0;
    const cls=fill>85?'pill-red':fill>65?'pill-amber':'pill-green';
    const lbl=fill>85?'Critical':fill>65?'High':'Normal';
    return `<tr>
      <td style="font-weight:700">${w.name}</td>
      <td style="font-size:12px;color:var(--muted2)">${w.location}</td>
      <td class="mono">${w.skus}</td>
      <td class="mono">${w.units.toLocaleString('en-IN')}</td>
      <td class="mono">${w.capacity.toLocaleString('en-IN')}</td>
      <td><div style="display:flex;align-items:center;gap:8px"><div class="progress-bar" style="width:80px"><div class="progress-fill" style="width:${fill}%;background:${fill>85?'var(--red)':fill>65?'var(--amber)':'var(--green)'}"></div></div><span class="mono" style="font-size:12px">${fill}%</span></div></td>
      <td class="mono">₹${(w.value/100000).toFixed(1)}L</td>
      <td><span class="pill ${cls}">${lbl}</span></td>
    </tr>`;
  }).join('');
}

// ═══════════════════════════════════════════════════════════════════════
// TRANSFERS
// ═══════════════════════════════════════════════════════════════════════
function renderTransfers(){
  // populate product dropdown
  const sel=document.getElementById('tr-product');
  sel.innerHTML=PRODUCTS.map(p=>`<option value="${p.id}">${p.name}</option>`).join('');
  const tbody=document.getElementById('transfersTableBody');
  if(!TRANSFERS.length){tbody.innerHTML='<tr><td colspan="8"><div class="empty-state"><div class="empty-icon">🚚</div><div class="empty-title">No transfers yet</div><div class="empty-sub">Create your first stock transfer</div></div></td></tr>';return}
  tbody.innerHTML=TRANSFERS.map(t=>{
    const cls=t.status==='completed'?'pill-green':t.status==='in-transit'?'pill-cyan':'pill-amber';
    return `<tr>
      <td class="mono" style="color:var(--accent)">${t.id}</td>
      <td>${t.product}</td><td class="mono">${t.qty}</td>
      <td>${t.from}</td><td>${t.to}</td>
      <td style="font-size:12px;color:var(--muted2)">${t.reason}</td>
      <td class="mono" style="font-size:12px">${t.date}</td>
      <td><span class="pill ${cls}">${t.status}</span></td>
    </tr>`;
  }).join('');
}

function confirmTransfer(){
  const qty=+document.getElementById('tr-qty').value;
  const pid=document.getElementById('tr-product').value;
  const prod=PRODUCTS.find(p=>p.id===pid)?.name||'';
  const from=document.getElementById('tr-from').value;
  const to=document.getElementById('tr-to').value;
  const reason=document.getElementById('tr-reason').value||'Manual transfer';
  if(!qty||qty<1){toast('Enter valid quantity','error');return}
  if(from===to){toast('From and To must differ','error');return}
  const id='TR-'+(TRANSFERS.length+1).toString().padStart(4,'0');
  TRANSFERS.unshift({id,product:prod,qty,from,to,reason,date:new Date().toISOString().slice(0,10),status:'pending'});
  closeModal('transferModal');
  document.getElementById('tr-qty').value='';document.getElementById('tr-reason').value='';
  renderTransfers();
  toast('Transfer '+id+' created','success');
}

// ═══════════════════════════════════════════════════════════════════════
// REORDER
// ═══════════════════════════════════════════════════════════════════════
function renderReorder(){
  const low=PRODUCTS.filter(p=>p.stock<=p.reorder);
  const critical=low.filter(p=>p.stock===0);
  const lowOnly=low.filter(p=>p.stock>0);
  const reorderValue=low.reduce((s,p)=>s+(p.cost*Math.max(p.reorder*2-p.stock,p.reorder)),0);
  document.getElementById('ra-critical').textContent=critical.length;
  document.getElementById('ra-low').textContent=lowOnly.length;
  document.getElementById('ra-po').textContent=PURCHASES.filter(p=>p.status==='Pending'||p.status==='Confirmed').length;
  document.getElementById('ra-value').textContent='₹'+(reorderValue/1000).toFixed(1)+'K';

  const tbody=document.getElementById('reorderTableBody');
  if(!low.length){tbody.innerHTML='<tr><td colspan="9"><div class="empty-state"><div class="empty-icon">✅</div><div class="empty-title">All stock levels healthy</div><div class="empty-sub">No reorder needed</div></div></td></tr>';return}
  tbody.innerHTML=low.map(p=>{
    const wh=WAREHOUSES.find(w=>w.id===p.wh)?.name||'—';
    const suggested=Math.max(p.reorder*2-p.stock,p.reorder);
    const sev=p.stock===0?'pill-red':'pill-amber';
    const supOptions=SUPPLIERS.length?SUPPLIERS[0].name:'— No suppliers —';
    return `<tr>
      <td style="font-weight:600">${p.name}</td>
      <td class="mono">${p.sku}</td>
      <td style="font-size:12px">${wh}</td>
      <td class="mono"><span class="pill ${sev}">${p.stock}</span></td>
      <td class="mono">${p.reorder}</td>
      <td class="mono" style="color:var(--accent)">${suggested}</td>
      <td style="font-size:12px">${supOptions}</td>
      <td class="mono">${p.leadDays}d</td>
      <td><button class="btn btn-primary btn-sm" onclick="quickPO('${p.id}')">+ PO</button></td>
    </tr>`;
  }).join('');
}

function quickPO(id){
  if(!SUPPLIERS.length){toast('Add a supplier first from Suppliers page','warning');return}
  const p=PRODUCTS.find(x=>x.id===id);
  openPurchaseModal();
  setTimeout(()=>{
    document.getElementById('pur-product').value=id;
    document.getElementById('pur-qty').value=Math.max(p.reorder*2-p.stock,p.reorder);
    document.getElementById('pur-unitcost').value=p.cost;
    updatePurchaseTotal();
  },100);
}

// ═══════════════════════════════════════════════════════════════════════
// ★★★ SUPPLIERS (ADMIN) ★★★
// ═══════════════════════════════════════════════════════════════════════
function renderSuppliers(){
  document.getElementById('sup-total').textContent=SUPPLIERS.length;
  document.getElementById('sup-active').textContent=SUPPLIERS.filter(s=>s.status==='active').length;
  const avgLead=SUPPLIERS.length?Math.round(SUPPLIERS.reduce((a,b)=>a+(b.leadDays||0),0)/SUPPLIERS.length):0;
  document.getElementById('sup-lead-avg').textContent=avgLead+'d';
  const totalCredit=SUPPLIERS.reduce((a,b)=>a+(b.creditLimit||0),0);
  document.getElementById('sup-credit-total').textContent='₹'+(totalCredit/100000).toFixed(1)+'L';

  const tbody=document.getElementById('suppliersTableBody');
  if(!SUPPLIERS.length){
    tbody.innerHTML=`<tr><td colspan="10"><div class="empty-state">
      <div class="empty-icon">&#128101;</div>
      <div class="empty-title">No suppliers yet</div>
      <div class="empty-sub">As admin, you need to manually add suppliers to start recording purchases</div>
      <button class="btn btn-purple btn-sm" onclick="openModal('addSupplierModal')">+ Add your first supplier</button>
    </div></td></tr>`;
    return;
  }
  tbody.innerHTML=SUPPLIERS.map(s=>{
    const cls=s.status==='active'?'pill-green':'pill-amber';
    return `<tr>
      <td><div style="font-weight:700">${s.name}</div><div style="font-size:11px;color:var(--muted)">${s.type||'—'} · ${s.gst||'No GST'}</div></td>
      <td><div style="font-size:12px">${s.contact}</div><div style="font-size:11px;color:var(--muted)">${s.designation||''}</div></td>
      <td class="mono" style="font-size:12px">${s.phone}</td>
      <td style="font-size:12px;color:var(--muted2)">${s.email}</td>
      <td><span class="pill pill-blue">${s.type||'—'}</span></td>
      <td class="mono">${s.leadDays||0}d</td>
      <td style="font-size:12px">${s.payment||'Net 30'}</td>
      <td class="mono">₹${(s.creditLimit||0).toLocaleString('en-IN')}</td>
      <td><span class="pill ${cls}">${s.status}</span></td>
      <td>
        <button class="btn btn-ghost btn-sm" onclick="editSupplier('${s.id}')">Edit</button>
        <button class="btn btn-danger btn-sm" onclick="deleteSupplier('${s.id}')">×</button>
      </td>
    </tr>`;
  }).join('');
}

function addSupplier(){
  const name=document.getElementById('sup-name').value.trim();
  const contact=document.getElementById('sup-contact').value.trim();
  const phone=document.getElementById('sup-phone').value.trim();
  const email=document.getElementById('sup-email').value.trim();
  if(!name||!contact||!phone||!email){toast('Name, contact, phone & email are required','error');return}
  const s={
    id:'s'+(SUPPLIERS.length+1).toString().padStart(3,'0'),
    name,contact,phone,email,
    type:document.getElementById('sup-type').value,
    gst:document.getElementById('sup-gst').value.trim(),
    pan:document.getElementById('sup-pan').value.trim(),
    designation:document.getElementById('sup-desig').value.trim(),
    address:document.getElementById('sup-address').value.trim(),
    leadDays:+document.getElementById('sup-lead').value||7,
    payment:document.getElementById('sup-payment').value,
    creditLimit:+document.getElementById('sup-credit').value||0,
    moq:+document.getElementById('sup-moq').value||0,
    notes:document.getElementById('sup-notes').value.trim(),
    status:'active',
    createdAt:new Date().toISOString(),
  };
  SUPPLIERS.push(s);
  closeModal('addSupplierModal');
  // Clear form
  ['sup-name','sup-contact','sup-phone','sup-email','sup-gst','sup-pan','sup-desig','sup-address','sup-lead','sup-credit','sup-moq','sup-notes'].forEach(i=>document.getElementById(i).value='');
  renderSuppliers();
  toast('Supplier "'+s.name+'" added successfully','success');
}

function editSupplier(id){toast('Edit functionality for '+SUPPLIERS.find(s=>s.id===id)?.name,'info')}
function deleteSupplier(id){
  const s=SUPPLIERS.find(x=>x.id===id);
  if(!confirm('Delete supplier "'+s.name+'"?'))return;
  SUPPLIERS=SUPPLIERS.filter(x=>x.id!==id);
  renderSuppliers();
  toast('Supplier deleted','success');
}

// ═══════════════════════════════════════════════════════════════════════
// ★★★ PURCHASES (ADMIN) ★★★
// ═══════════════════════════════════════════════════════════════════════
function openPurchaseModal(){
  if(!SUPPLIERS.length){toast('Add at least one supplier before recording purchases','warning');return}
  // Fill dropdowns
  const supSel=document.getElementById('pur-supplier');
  supSel.innerHTML='<option value="">— Select supplier —</option>'+SUPPLIERS.map(s=>`<option value="${s.id}">${s.name}</option>`).join('');
  const prodSel=document.getElementById('pur-product');
  prodSel.innerHTML='<option value="">— Select product —</option>'+PRODUCTS.map(p=>`<option value="${p.id}">${p.name} (${p.sku})</option>`).join('');
  // Auto PO number
  const poNum='PO-'+new Date().getFullYear()+'-'+(PURCHASES.length+1).toString().padStart(4,'0');
  document.getElementById('pur-po').value=poNum;
  document.getElementById('pur-date').value=new Date().toISOString().slice(0,10);
  document.getElementById('pur-total').value='';
  openModal('addPurchaseModal');
}

function updatePurchaseTotal(){
  const qty=+document.getElementById('pur-qty').value||0;
  const unit=+document.getElementById('pur-unitcost').value||0;
  const gst=+document.getElementById('pur-gst').value||0;
  const subtotal=qty*unit;
  const total=subtotal+(subtotal*gst/100);
  document.getElementById('pur-total').value='₹'+total.toLocaleString('en-IN',{maximumFractionDigits:2});
}

function addPurchase(){
  const invoice=document.getElementById('pur-invoice').value.trim();
  const supId=document.getElementById('pur-supplier').value;
  const prodId=document.getElementById('pur-product').value;
  const qty=+document.getElementById('pur-qty').value;
  const unitCost=+document.getElementById('pur-unitcost').value;
  if(!invoice||!supId||!prodId||!qty||!unitCost){toast('Fill all required fields','error');return}
  const sup=SUPPLIERS.find(s=>s.id===supId);
  const prod=PRODUCTS.find(p=>p.id===prodId);
  const gst=+document.getElementById('pur-gst').value||0;
  const subtotal=qty*unitCost;
  const total=subtotal+(subtotal*gst/100);
  const po={
    po:document.getElementById('pur-po').value,
    invoice,
    supplierId:supId,
    supplier:sup.name,
    productId:prodId,
    product:prod.name,
    warehouse:document.getElementById('pur-warehouse').value,
    qty,unitCost,gst,subtotal,total,
    date:document.getElementById('pur-date').value,
    expected:document.getElementById('pur-expected').value,
    paymentStatus:document.getElementById('pur-paystatus').value,
    status:document.getElementById('pur-status').value,
    notes:document.getElementById('pur-notes').value.trim(),
    createdAt:new Date().toISOString(),
  };
  PURCHASES.unshift(po);

  // If Received — add to stock
  if(po.status==='Received'){
    prod.stock+=qty;
    computeWarehouseStats();
  }
  closeModal('addPurchaseModal');
  ['pur-invoice','pur-qty','pur-unitcost','pur-expected','pur-notes'].forEach(i=>document.getElementById(i).value='');
  renderPurchases();
  toast('Purchase "'+po.po+'" recorded'+(po.status==='Received'?' · Stock updated':''),'success');
}

function renderPurchases(){
  document.getElementById('pur-count').textContent=PURCHASES.length;
  const totalValue=PURCHASES.reduce((s,p)=>s+p.total,0);
  document.getElementById('pur-value').textContent='₹'+(totalValue/1000).toFixed(1)+'K';
  document.getElementById('pur-pending').textContent=PURCHASES.filter(p=>p.status==='Pending'||p.status==='Confirmed').length;
  document.getElementById('pur-received').textContent=PURCHASES.filter(p=>p.status==='Received').length;

  const tbody=document.getElementById('purchasesTableBody');
  if(!PURCHASES.length){
    tbody.innerHTML=`<tr><td colspan="11"><div class="empty-state">
      <div class="empty-icon">&#128230;</div>
      <div class="empty-title">No purchases recorded</div>
      <div class="empty-sub">As admin, record your first purchase from a supplier</div>
      <button class="btn btn-purple btn-sm" onclick="openPurchaseModal()">+ Record first purchase</button>
    </div></td></tr>`;
    return;
  }
  tbody.innerHTML=PURCHASES.map(p=>{
    const cls=p.status==='Received'?'pill-green':p.status==='Shipped'?'pill-cyan':p.status==='Confirmed'?'pill-blue':'pill-amber';
    const payCls=p.paymentStatus==='Paid'?'pill-green':p.paymentStatus==='Partial'?'pill-amber':'pill-red';
    return `<tr>
      <td class="mono" style="color:var(--purple)">${p.po}</td>
      <td class="mono" style="font-size:11px">${p.invoice}</td>
      <td class="mono" style="font-size:12px">${p.date}</td>
      <td style="font-size:12px">${p.supplier}</td>
      <td><div style="font-weight:600;font-size:12px">${p.product}</div></td>
      <td class="mono">${p.qty}</td>
      <td class="mono">₹${p.unitCost.toLocaleString('en-IN')}</td>
      <td class="mono" style="font-weight:700;color:var(--green)">₹${p.total.toLocaleString('en-IN',{maximumFractionDigits:0})}</td>
      <td><span class="pill ${payCls}">${p.paymentStatus}</span></td>
      <td><span class="pill ${cls}">${p.status}</span></td>
      <td><button class="btn btn-danger btn-sm" onclick="deletePurchase('${p.po}')">×</button></td>
    </tr>`;
  }).join('');
}

function deletePurchase(po){
  if(!confirm('Delete purchase '+po+'?'))return;
  PURCHASES=PURCHASES.filter(p=>p.po!==po);
  renderPurchases();
  toast('Purchase deleted','success');
}

// ═══════════════════════════════════════════════════════════════════════
// ★★★ SALES (ADMIN) ★★★
// ═══════════════════════════════════════════════════════════════════════
function openSaleModal(){
  const prodSel=document.getElementById('sale-product');
  prodSel.innerHTML='<option value="">— Select product —</option>'+PRODUCTS.map(p=>`<option value="${p.id}">${p.name} (${p.sku}) · Stock: ${p.stock}</option>`).join('');
  const invNum='SALE-'+new Date().getFullYear()+'-'+(SALES.length+1).toString().padStart(4,'0');
  document.getElementById('sale-invoice').value=invNum;
  document.getElementById('sale-date').value=new Date().toISOString().slice(0,10);
  document.getElementById('sale-qty').value=1;
  document.getElementById('sale-discount').value=0;
  document.getElementById('sale-total').value='';
  openModal('addSaleModal');
}

function autofillSalePrice(){
  const pid=document.getElementById('sale-product').value;
  const p=PRODUCTS.find(x=>x.id===pid);
  if(p){document.getElementById('sale-price').value=p.price;updateSaleTotal()}
}

function updateSaleTotal(){
  const qty=+document.getElementById('sale-qty').value||0;
  const price=+document.getElementById('sale-price').value||0;
  const discount=+document.getElementById('sale-discount').value||0;
  const tax=+document.getElementById('sale-tax').value||0;
  const subtotal=(qty*price)-discount;
  const total=subtotal+(subtotal*tax/100);
  document.getElementById('sale-total').value='₹'+total.toLocaleString('en-IN',{maximumFractionDigits:2});
}

function addSale(){
  const invoice=document.getElementById('sale-invoice').value.trim();
  const prodId=document.getElementById('sale-product').value;
  const qty=+document.getElementById('sale-qty').value;
  const price=+document.getElementById('sale-price').value;
  const date=document.getElementById('sale-date').value;
  if(!invoice||!prodId||!qty||!price||!date){toast('Fill all required fields','error');return}
  const prod=PRODUCTS.find(p=>p.id===prodId);
  if(qty>prod.stock){
    if(!confirm(`Only ${prod.stock} units in stock. Record sale anyway?`))return;
  }
  const discount=+document.getElementById('sale-discount').value||0;
  const tax=+document.getElementById('sale-tax').value||0;
  const subtotal=(qty*price)-discount;
  const total=subtotal+(subtotal*tax/100);
  const sale={
    invoice,date,
    productId:prodId,product:prod.name,
    qty,price,discount,tax,subtotal,total,
    customer:document.getElementById('sale-customer').value.trim()||'Walk-in customer',
    phone:document.getElementById('sale-phone').value.trim(),
    email:document.getElementById('sale-email').value.trim(),
    paymentMethod:document.getElementById('sale-payment').value,
    channel:document.getElementById('sale-channel').value,
    warehouse:document.getElementById('sale-warehouse').value,
    notes:document.getElementById('sale-notes').value.trim(),
    createdAt:new Date().toISOString(),
  };
  SALES.unshift(sale);
  // Deduct stock
  prod.stock=Math.max(0,prod.stock-qty);
  computeWarehouseStats();
  closeModal('addSaleModal');
  ['sale-customer','sale-phone','sale-email','sale-notes'].forEach(i=>document.getElementById(i).value='');
  renderSales();
  toast('Sale "'+sale.invoice+'" recorded · Stock -'+qty,'success');
}

function renderSales(){
  document.getElementById('sale-count').textContent=SALES.length;
  const revenue=SALES.reduce((s,x)=>s+x.total,0);
  document.getElementById('sale-revenue').textContent='₹'+revenue.toLocaleString('en-IN',{maximumFractionDigits:0});
  document.getElementById('sale-units').textContent=SALES.reduce((s,x)=>s+x.qty,0);
  document.getElementById('sale-avg').textContent=SALES.length?'₹'+Math.round(revenue/SALES.length).toLocaleString('en-IN'):'₹0';

  const tbody=document.getElementById('salesTableBody');
  if(!SALES.length){
    tbody.innerHTML=`<tr><td colspan="11"><div class="empty-state">
      <div class="empty-icon">&#128181;</div>
      <div class="empty-title">No sales recorded</div>
      <div class="empty-sub">As admin, record your first sale transaction</div>
      <button class="btn btn-success btn-sm" onclick="openSaleModal()">+ Record first sale</button>
    </div></td></tr>`;
    return;
  }
  tbody.innerHTML=SALES.map(s=>{
    return `<tr>
      <td class="mono" style="color:var(--green)">${s.invoice}</td>
      <td class="mono" style="font-size:12px">${s.date}</td>
      <td><div style="font-size:12px;font-weight:600">${s.customer}</div><div style="font-size:11px;color:var(--muted)">${s.phone||''}</div></td>
      <td><div style="font-weight:600;font-size:12px">${s.product}</div></td>
      <td><span class="pill pill-blue">${s.channel}</span></td>
      <td class="mono">${s.qty}</td>
      <td class="mono">₹${s.price.toLocaleString('en-IN')}</td>
      <td class="mono" style="color:${s.discount>0?'var(--amber)':'var(--muted)'}">₹${s.discount}</td>
      <td class="mono" style="font-weight:700;color:var(--green)">₹${s.total.toLocaleString('en-IN',{maximumFractionDigits:0})}</td>
      <td style="font-size:11px">${s.paymentMethod}</td>
      <td><button class="btn btn-danger btn-sm" onclick="deleteSale('${s.invoice}')">×</button></td>
    </tr>`;
  }).join('');
}

function deleteSale(invoice){
  if(!confirm('Delete sale '+invoice+'?'))return;
  const s=SALES.find(x=>x.invoice===invoice);
  if(s){
    // Restore stock
    const p=PRODUCTS.find(pr=>pr.id===s.productId);
    if(p)p.stock+=s.qty;
    computeWarehouseStats();
  }
  SALES=SALES.filter(x=>x.invoice!==invoice);
  renderSales();
  toast('Sale deleted · Stock restored','success');
}

// ═══════════════════════════════════════════════════════════════════════
// PRICE MONITOR
// ═══════════════════════════════════════════════════════════════════════
function renderPriceMonitor(){
  buildPlatformSummary();
  renderPriceTable();
  document.getElementById('lastUpdated').textContent=new Date().toLocaleTimeString('en-IN',{hour:'2-digit',minute:'2-digit'});
}

function buildPlatformSummary(){
  const el=document.getElementById('platformSummaryRow');
  el.innerHTML=PLATFORMS.map(plat=>{
    let cheaper=0,higher=0;
    PRODUCTS.forEach(p=>{
      const cp=PRICE_DATA[p.id]?.competitors[plat]||p.price;
      if(cp<p.price)cheaper++;else if(cp>p.price)higher++;
    });
    const cls=cheaper>5?'pill-red':cheaper>2?'pill-amber':'pill-green';
    return `<span class="pill ${cls}">${plat}: ${cheaper} cheaper · ${higher} higher</span>`;
  }).join('');
}

function renderPriceTable(){
  const tbody=document.getElementById('priceTableBody');
  tbody.innerHTML=PRODUCTS.map(p=>{
    const pd=PRICE_DATA[p.id];
    const comps=pd.competitors;
    const bestVal=Math.min(...Object.values(comps));
    const bestPlat=Object.keys(comps).find(k=>comps[k]===bestVal);
    const gap=p.price-bestVal;
    const gapCls=gap>0?'diff-neg':gap<0?'diff-pos':'diff-zero';
    const gapStr=(gap>0?'+':gap<0?'−':'±')+'₹'+Math.abs(gap);
    const compCells=PLATFORMS.map(plat=>{
      const cp=comps[plat];
      const diff=cp-p.price;
      const col=diff<-100?'#f87171':diff>100?'#34d399':'#94a3b8';
      return `<td class="mono" style="font-size:12px;color:${col}">₹${cp.toLocaleString('en-IN')}</td>`;
    }).join('');
    return `<tr id="price-row-${p.id}">
      <td><div style="font-weight:600;font-size:12px;max-width:160px;overflow:hidden;text-overflow:ellipsis">${p.name}</div><div style="font-size:10px;color:var(--muted)">${p.sku}</div></td>
      <td class="mono" style="font-weight:700;color:var(--accent2)">₹${p.price.toLocaleString('en-IN')}</td>
      ${compCells}
      <td><span class="pill pill-blue">${bestPlat}</span></td>
      <td class="${gapCls} mono">${gapStr}</td>
      <td><button class="btn btn-ghost btn-sm" onclick="updatePriceNow('${p.id}')">Update</button></td>
    </tr>`;
  }).join('');
}

function updatePriceNow(id){
  const p=PRODUCTS.find(x=>x.id===id);if(!p)return;
  const pd=PRICE_DATA[id];
  const best=Math.min(...Object.values(pd.competitors));
  const oldP=p.price;
  const proposed=Math.round(best*0.98/10)*10;
  const minP=Math.round(p.cost*1.05);
  p.price=Math.max(proposed,minP);
  pd.ourPrice=p.price;pd.lastChecked=new Date();pd.ruleApplied='Beat lowest';
  PRICE_HISTORY.unshift({ts:new Date(),product:p.name,oldPrice:oldP,newPrice:p.price,change:p.price-oldP,trigger:'Manual update'});
  const row=document.getElementById('price-row-'+id);
  if(row){row.classList.add('price-update-flash');setTimeout(()=>row.classList.remove('price-update-flash'),1000)}
  renderPriceTable();
  toast('Price updated → ₹'+p.price.toLocaleString('en-IN'),'success');
}

function refreshAllPrices(){
  const btn=document.getElementById('refreshAllBtn');
  btn.textContent='⟳ Refreshing…';btn.disabled=true;
  let i=0;
  const interval=setInterval(()=>{
    if(i<PRODUCTS.length){
      PRICE_DATA[PRODUCTS[i].id].competitors=genCompPrices(PRODUCTS[i].price);
      PRICE_DATA[PRODUCTS[i].id].lastChecked=new Date();i++;
    } else {
      clearInterval(interval);renderPriceTable();buildPlatformSummary();
      document.getElementById('lastUpdated').textContent=new Date().toLocaleTimeString('en-IN',{hour:'2-digit',minute:'2-digit'});
      btn.textContent='⟳ Refresh all';btn.disabled=false;
      toast('All prices refreshed','success');
    }
  },60);
}

function applyAllRules(){
  let updated=0;
  PRODUCTS.forEach(p=>{
    const pd=PRICE_DATA[p.id];
    const best=Math.min(...Object.values(pd.competitors));
    const old=p.price;
    const proposed=Math.round(best*0.98/10)*10;
    const min=Math.round(p.cost*1.05);
    p.price=Math.max(proposed,min);
    if(p.price!==old){updated++;PRICE_HISTORY.unshift({ts:new Date(),product:p.name,oldPrice:old,newPrice:p.price,change:p.price-old,trigger:'Rule engine'})}
  });
  renderPriceTable();
  toast('Rules applied · '+updated+' prices updated','success');
}

// ═══════════════════════════════════════════════════════════════════════
// PRICE RULES
// ═══════════════════════════════════════════════════════════════════════
function renderPriceRules(){
  document.getElementById('rulesContainer').innerHTML=PRICING_RULES.map((r,i)=>`
    <div class="rule-card">
      <div class="rule-toggle ${r.enabled?'on':''}" onclick="toggleRule('${r.id}')"></div>
      <div style="font-size:12px;font-weight:700;color:var(--muted);min-width:20px">#${i+1}</div>
      <div class="rule-info"><div class="rule-name">${r.name}</div><div class="rule-desc">${r.desc}</div></div>
      <div class="rule-stat"><div style="font-weight:700;color:${r.enabled?'var(--green)':'var(--muted)'}">${r.triggered}x triggered</div><div class="rule-impact">${r.impact}</div></div>
    </div>`).join('');
}
function toggleRule(id){const r=PRICING_RULES.find(x=>x.id===id);if(r){r.enabled=!r.enabled;renderPriceRules();toast('Rule '+(r.enabled?'enabled':'disabled'),'info')}}
function saveRules(){toast('Pricing rules saved','success')}

// ═══════════════════════════════════════════════════════════════════════
// PRICE HISTORY
// ═══════════════════════════════════════════════════════════════════════
function renderPriceHistory(){
  const tbody=document.getElementById('priceHistoryBody');
  if(!PRICE_HISTORY.length){
    tbody.innerHTML='<tr><td colspan="6"><div class="empty-state"><div class="empty-icon">📊</div><div class="empty-title">No price changes yet</div><div class="empty-sub">Update prices from Price Monitor to see history</div></div></td></tr>';
    return;
  }
  tbody.innerHTML=PRICE_HISTORY.slice(0,30).map(e=>{
    const diff=e.newPrice-e.oldPrice;
    const cls=diff<0?'diff-pos':'diff-neg';
    const sign=diff<0?'−':'+';
    return `<tr>
      <td class="mono" style="font-size:11px">${e.ts.toLocaleString('en-IN',{day:'numeric',month:'short',hour:'2-digit',minute:'2-digit'})}</td>
      <td style="font-size:12px">${e.product}</td>
      <td class="mono" style="text-decoration:line-through;color:var(--muted)">₹${e.oldPrice.toLocaleString('en-IN')}</td>
      <td class="mono" style="font-weight:700;color:var(--accent2)">₹${e.newPrice.toLocaleString('en-IN')}</td>
      <td class="${cls} mono">${sign}₹${Math.abs(diff)}</td>
      <td><span class="pill pill-blue">${e.trigger}</span></td>
    </tr>`;
  }).join('');
}

// ═══════════════════════════════════════════════════════════════════════
// ANALYTICS
// ═══════════════════════════════════════════════════════════════════════
let _analyticsCharts={};
function renderAnalytics(){
  if(_analyticsCharts.sales){_analyticsCharts.sales.destroy()}
  if(_analyticsCharts.purSales){_analyticsCharts.purSales.destroy()}
  const days=14;
  const labels=Array.from({length:days},(_,i)=>{const d=new Date();d.setDate(d.getDate()-(days-1-i));return d.toLocaleDateString('en-IN',{day:'numeric',month:'short'})});
  const salesPerDay=new Array(days).fill(0);
  const purPerDay=new Array(days).fill(0);
  const today=new Date();today.setHours(0,0,0,0);
  SALES.forEach(s=>{const pd=new Date(s.date);pd.setHours(0,0,0,0);const diff=Math.floor((today-pd)/86400000);if(diff>=0&&diff<days)salesPerDay[days-1-diff]+=s.total});
  PURCHASES.forEach(p=>{const pd=new Date(p.date);pd.setHours(0,0,0,0);const diff=Math.floor((today-pd)/86400000);if(diff>=0&&diff<days)purPerDay[days-1-diff]+=p.total});

  _analyticsCharts.sales=new Chart(document.getElementById('salesTrendChart'),{
    type:'line',
    data:{labels,datasets:[{label:'Sales ₹',data:salesPerDay,borderColor:'#10b981',backgroundColor:'rgba(16,185,129,0.1)',fill:true,tension:0.4,pointRadius:3,borderWidth:2}]},
    options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#64748b',font:{size:9}},grid:{color:'rgba(255,255,255,0.04)'}},y:{ticks:{color:'#64748b',font:{size:10},callback:v=>'₹'+v},grid:{color:'rgba(255,255,255,0.04)'}}}}
  });
  _analyticsCharts.purSales=new Chart(document.getElementById('purSalesChart'),{
    type:'bar',
    data:{labels,datasets:[
      {label:'Purchases',data:purPerDay,backgroundColor:'rgba(139,92,246,0.6)',borderRadius:3},
      {label:'Sales',data:salesPerDay,backgroundColor:'rgba(16,185,129,0.6)',borderRadius:3},
    ]},
    options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{color:'#94a3b8',font:{size:10}}}},scales:{x:{ticks:{color:'#64748b',font:{size:9}},grid:{color:'rgba(255,255,255,0.04)'}},y:{ticks:{color:'#64748b',font:{size:10},callback:v=>'₹'+v},grid:{color:'rgba(255,255,255,0.04)'}}}}
  });
}

// ═══════════════════════════════════════════════════════════════════════
// MISC
// ═══════════════════════════════════════════════════════════════════════
function exportReport(){toast('Report exported to Downloads','success')}
function generateReport(type){toast('Generating '+type+' report…','success')}
function showNotifications(){
  const alerts=PRODUCTS.filter(p=>p.stock<=p.reorder).length;
  toast(alerts+' low stock alerts · '+SUPPLIERS.length+' suppliers · '+SALES.length+' sales · '+PURCHASES.length+' purchases','info');
}

// ═══════════════════════════════════════════════════════════════════════
// INIT
// ═══════════════════════════════════════════════════════════════════════
renderDashboard();
toast('IMCS loaded · Admin mode active','success');
</script>
</body>
</html>
