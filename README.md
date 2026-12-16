<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>SCINHS admin dashboard</title>
<meta name="claude:search" content="Morning admin dashboard for a Philippine senior high school (Grades 11 and 12). Shows which sections have submitted attendance, where absences are higher than usual, a five-day attendance trend, a searchable section table, and school announcements and events with a form to post new notices. Navy and white with teal accents. Also called attendance monitor or school admin panel.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Public+Sans:wght@400;500;600;700&family=Source+Serif+4:opsz,wght@8..60,600;8..60,700&display=swap">
<style>
:root{
  /* Layout: navy masthead, filter toolbar, then a two-column grid.
     Left column is wide (section table, then trend); right rail holds what needs action (pending, higher absences, announcements). */
  --bg:#F2F5FA;
  --surface:#FFFFFF;
  --surface-2:#F6F8FC;
  --ink:#0E2142;
  --ink-2:#465874;
  --line:#D8E0EB;
  --line-strong:#B4C1D4;
  --navy:#10294F;
  --navy-ink:#FFFFFF;
  --navy-ink-2:#BFCCE2;
  --accent:#0A7C84;
  --accent-strong:#07666D;
  --accent-text:#07666D;
  --on-accent:#FFFFFF;
  --accent-soft:#DFF2F2;
  --ok:#16643F;
  --ok-bg:#E4F3EA;
  --warn:#7F4400;
  --warn-bg:#FFF0D1;
  --warn-line:#E0A23A;
  --crit:#9E241C;
  --crit-bg:#FBE8E5;
  --bar:#B9C6DA;
  --grid:#E3E9F2;
  --focus:#0A7C84;
  --shadow:0 1px 2px rgba(14,33,66,.06);
  --font-body:"Public Sans",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  --font-display:"Source Serif 4",Georgia,"Times New Roman",serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0A1730;--surface:#112240;--surface-2:#0E1D38;--ink:#E8EEF7;--ink-2:#A9B8CE;--line:#25395B;--line-strong:#3A5079;
    --navy:#0B1D3B;--navy-ink:#FFFFFF;--navy-ink-2:#B3C2DA;
    --accent:#3CC4CB;--accent-strong:#3CC4CB;--accent-text:#74DDE2;--on-accent:#05213A;--accent-soft:#12404B;
    --ok:#7ADBA8;--ok-bg:#133C2B;--warn:#F4BD6A;--warn-bg:#41300F;--warn-line:#D79A2E;--crit:#FF9E95;--crit-bg:#47201E;
    --bar:#3A5079;--grid:#1E3254;--focus:#74DDE2;--shadow:none;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0A1730;--surface:#112240;--surface-2:#0E1D38;--ink:#E8EEF7;--ink-2:#A9B8CE;--line:#25395B;--line-strong:#3A5079;
  --navy:#0B1D3B;--navy-ink:#FFFFFF;--navy-ink-2:#B3C2DA;
  --accent:#3CC4CB;--accent-strong:#3CC4CB;--accent-text:#74DDE2;--on-accent:#05213A;--accent-soft:#12404B;
  --ok:#7ADBA8;--ok-bg:#133C2B;--warn:#F4BD6A;--warn-bg:#41300F;--warn-line:#D79A2E;--crit:#FF9E95;--crit-bg:#47201E;
  --bar:#3A5079;--grid:#1E3254;--focus:#74DDE2;--shadow:none;
  color-scheme:dark;
}

*,*::before,*::after{box-sizing:border-box}
html{-webkit-text-size-adjust:100%}
body{margin:0;background:var(--bg);color:var(--ink);font-family:var(--font-body);font-size:15px;line-height:1.5}
button,input,select,textarea{font:inherit;color:inherit}
h1,h2,h3,h4,p,ul,ol,dl,dd,figure{margin:0}
ul,ol{padding:0;list-style:none}
:focus-visible{outline:3px solid var(--focus);outline-offset:2px;border-radius:4px}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
.wrap{max-width:1360px;margin-inline:auto;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
.boot{padding:48px 16px;color:var(--ink-2)}
.num,.tnum{font-variant-numeric:tabular-nums}

/* masthead */
.masthead{background:var(--navy);color:var(--navy-ink);margin-top:calc(-1 * env(safe-area-inset-top,0px));padding-top:calc(env(safe-area-inset-top,0px) + 18px);padding-bottom:18px}
.masthead .wrap{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:14px 24px}
.brand{display:flex;align-items:center;gap:14px;min-width:0}
.seal{width:54px;height:54px;border-radius:50%;background:#fff;flex:none;padding:2px}
.brand h1{font-family:var(--font-display);font-weight:700;font-size:clamp(1.15rem,2.6vw,1.6rem);line-height:1.2;text-wrap:balance}
.brand p{color:var(--navy-ink-2);font-size:.875rem;margin-top:2px}
.datebox{text-align:left}
.datebox .k{font-size:.75rem;letter-spacing:.08em;text-transform:uppercase;color:var(--navy-ink-2)}
.datebox .v{font-family:var(--font-display);font-weight:600;font-size:1.25rem;line-height:1.3}
.daytag{display:inline-block;margin-left:8px;font-family:var(--font-body);font-size:.75rem;font-weight:600;padding:2px 8px;border-radius:999px;background:rgba(255,255,255,.16);vertical-align:2px}

/* toolbar */
.toolbar{background:var(--surface);border-bottom:1px solid var(--line)}
.toolbar .wrap{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;padding-block:14px}
.field{display:flex;flex-direction:column;gap:4px;min-width:0}
.field label{font-size:.8125rem;font-weight:600;color:var(--ink-2)}
.field.date{grid-column:1/-1}
select,input[type=search],input[type=text],textarea{width:100%;min-height:44px;padding:9px 12px;border:1px solid var(--line-strong);border-radius:8px;background:var(--surface);color:var(--ink)}
textarea{min-height:96px;resize:vertical}
select{appearance:none;-webkit-appearance:none;padding-right:36px;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1.5l5 5 5-5' fill='none' stroke='%23778aa6' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 12px center}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:44px;padding:9px 16px;border-radius:8px;border:1px solid var(--line-strong);background:var(--surface);font-weight:600;cursor:pointer}
.btn:hover{background:var(--surface-2)}
.btn.primary{background:var(--accent-strong);border-color:var(--accent-strong);color:var(--on-accent)}
.btn.primary:hover{filter:brightness(1.08)}
.btn.small{min-height:36px;padding:5px 12px;font-size:.875rem}
.btn.link{border:0;background:none;color:var(--accent-text);padding:4px 6px;min-height:36px;text-decoration:underline;text-underline-offset:3px}
.toolbar .reset{align-self:end}

/* layout */
.main{display:grid;gap:20px;padding-block:20px 56px;grid-template-columns:minmax(0,1fr);
  grid-template-areas:"pending" "cards" "table" "watch" "ann" "trend"}
.a-pending{grid-area:pending}.a-cards{grid-area:cards}.a-table{grid-area:table}.a-watch{grid-area:watch}.a-trend{grid-area:trend}.a-ann{grid-area:ann}
.main>*{min-width:0}
.rail{display:contents}

.panel{background:var(--surface);border:1px solid var(--line);border-radius:14px;box-shadow:var(--shadow)}
.panel-head{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:8px 12px;padding:16px 20px 0}
.panel-head h2{font-family:var(--font-display);font-size:1.25rem;font-weight:700;line-height:1.25}
.panel-sub{padding:4px 20px 0;color:var(--ink-2);font-size:.875rem}
.panel-body{padding:16px 20px 20px}
.count-pill{font-size:.8125rem;font-weight:700;padding:2px 10px;border-radius:999px;background:var(--warn-bg);color:var(--warn)}
.count-pill.ok{background:var(--ok-bg);color:var(--ok)}
.count-pill.crit{background:var(--crit-bg);color:var(--crit)}

/* summary cards */
.cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:16px;box-shadow:var(--shadow);min-width:0}
.card .lab{font-size:.8125rem;font-weight:600;color:var(--ink-2)}
.card .big{font-family:var(--font-display);font-weight:700;font-size:2.1rem;line-height:1.15;margin-top:4px;font-variant-numeric:tabular-nums}
.card .sub{font-size:.8125rem;color:var(--ink-2);margin-top:2px}
.card.pending{border-color:var(--warn-line);background:var(--warn-bg)}
.card.pending .lab,.card.pending .sub{color:var(--warn)}
.card.pending .big{color:var(--warn)}
.card.allin{border-color:var(--ok);}
.cards-note{font-size:.8125rem;color:var(--ink-2);margin-top:10px}

/* status pills */
.pill{display:inline-flex;align-items:center;gap:5px;font-size:.8125rem;font-weight:700;line-height:1.2;padding:3px 9px 3px 7px;border-radius:999px;white-space:nowrap}
.pill svg{flex:none}
.pill.ok{background:var(--ok-bg);color:var(--ok)}
.pill.pending{background:var(--warn-bg);color:var(--warn);box-shadow:inset 0 0 0 1.5px var(--warn-line)}
.pill.high{background:var(--crit-bg);color:var(--crit)}
.flag-m{display:none}

/* lists in rail */
.stack{display:flex;flex-direction:column}
.stack li{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:12px 0;border-top:1px solid var(--line)}
.stack li:first-child{border-top:0;padding-top:4px}
.stack .t{font-weight:600}
.stack .s{font-size:.8125rem;color:var(--ink-2)}
.good{display:flex;align-items:center;gap:10px;padding:4px 0;color:var(--ok);font-weight:600}
.rule{font-size:.8125rem;color:var(--ink-2);margin-top:12px;padding-top:12px;border-top:1px solid var(--line)}

/* section overview */
.tools{display:flex;flex-wrap:wrap;gap:12px;padding:16px 20px}
.search{position:relative;flex:1 1 260px;min-width:0}
.search input{padding-left:38px}
.search svg{position:absolute;left:12px;top:14px;color:var(--ink-2);pointer-events:none}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{min-height:44px;padding:6px 14px;border:1px solid var(--line-strong);border-radius:999px;background:var(--surface);font-weight:600;font-size:.875rem;cursor:pointer}
.chip[aria-pressed="true"]{background:var(--accent-strong);border-color:var(--accent-strong);color:var(--on-accent)}
.chip .n{font-variant-numeric:tabular-nums;opacity:.85;margin-left:4px}
.result-count{padding:0 20px 8px;font-size:.8125rem;color:var(--ink-2)}
.tbl-wrap{overflow-x:auto}
.tbl{width:100%;border-collapse:collapse}
.tbl th{font-size:.75rem;letter-spacing:.06em;text-transform:uppercase;color:var(--ink-2);font-weight:700;text-align:left;padding:10px 12px;border-top:1px solid var(--line);border-bottom:1px solid var(--line);background:var(--surface-2);white-space:nowrap}
.tbl th:first-child,.tbl td:first-child{padding-left:20px}
.tbl th:last-child,.tbl td:last-child{padding-right:20px}
.tbl th.r,.tbl td.num{text-align:right}
.tbl td{padding:12px;border-bottom:1px solid var(--line);vertical-align:middle}
.tbl tr.row{cursor:pointer}
.tbl tr.row:hover{background:var(--surface-2)}
.tbl tr.row.is-pending{background:var(--warn-bg);box-shadow:inset 5px 0 0 var(--warn-line)}
.tbl tr.row.is-selected{background:var(--accent-soft)}
.tbl tr.row.is-pending.is-selected{box-shadow:inset 5px 0 0 var(--warn-line)}
.row-btn{display:inline-flex;align-items:center;gap:8px;border:0;background:none;padding:6px 0;font-weight:700;text-align:left;cursor:pointer;min-height:36px;color:var(--ink)}
.row-btn .chev{flex:none;color:var(--ink-2);transition:transform .15s}
.row-btn[aria-expanded="true"] .chev{transform:rotate(90deg)}
.absent-cell{display:flex;flex-direction:column;gap:4px;align-items:flex-end}
.pct{color:var(--ink-2);font-size:.8125rem}
.dash{color:var(--ink-2)}
.empty{padding:36px 20px;text-align:center}
.empty p{color:var(--ink-2);margin:6px 0 14px}
.empty strong{font-family:var(--font-display);font-size:1.15rem}

/* detail */
.detail-row td{padding:0!important;background:var(--surface-2)}
.detail{padding:18px 20px 22px 20px;display:grid;gap:18px}
.detail-head{display:flex;flex-wrap:wrap;gap:8px 16px;justify-content:space-between;align-items:flex-start}
.detail-head h3{font-family:var(--font-display);font-size:1.15rem}
.detail-head p{color:var(--ink-2);font-size:.875rem}
.detail-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px 20px}
.stat dt{font-size:.75rem;letter-spacing:.05em;text-transform:uppercase;color:var(--ink-2);font-weight:700}
.stat dd{font-family:var(--font-display);font-weight:700;font-size:1.5rem;font-variant-numeric:tabular-nums;line-height:1.2}
.stat dd small{font-family:var(--font-body);font-size:.8125rem;font-weight:500;color:var(--ink-2);margin-left:4px}
.callout{padding:10px 12px;border-radius:8px;font-size:.875rem}
.callout.warn{background:var(--warn-bg);color:var(--warn);box-shadow:inset 0 0 0 1.5px var(--warn-line)}
.callout.crit{background:var(--crit-bg);color:var(--crit)}
.mini{display:flex;align-items:flex-end;gap:10px;height:112px;padding-top:4px}
.mini .col{flex:1 1 0;min-width:0;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;gap:4px;height:100%}
.mini .bar{width:min(100%,38px);border-radius:4px 4px 0 0;background:var(--bar)}
.mini .col.cur .bar{background:var(--accent)}
.mini .val{font-size:.8125rem;font-weight:700;font-variant-numeric:tabular-nums}
.mini .pend{width:min(100%,38px);height:28px;border:2px dashed var(--warn-line);border-radius:4px;background:var(--warn-bg)}
.mini-x{display:flex;gap:10px;border-top:1px solid var(--line-strong);padding-top:4px}
.mini-x span{flex:1 1 0;min-width:0;text-align:center;font-size:.75rem;color:var(--ink-2)}
.mini-x span.cur{font-weight:700;color:var(--ink)}
.cap{font-size:.8125rem;color:var(--ink-2);margin-bottom:6px;font-weight:600}

/* trend */
.chart-wrap{position:relative;width:100%}
.chart-wrap svg{display:block;width:100%;height:auto;overflow:visible}
.g-line{fill:none;stroke:var(--accent);stroke-width:2.5;stroke-linejoin:round;stroke-linecap:round}
.g-grid{stroke:var(--grid);stroke-width:1}
.g-tick{fill:var(--ink-2);font-size:12px;font-family:var(--font-body)}
.g-pt{fill:var(--accent);stroke:var(--surface);stroke-width:2}
.g-pt.partial{fill:var(--surface);stroke:var(--accent);stroke-width:2.5}
.g-ring{fill:none;stroke:var(--accent);stroke-width:2;opacity:.45}
.g-val{fill:var(--ink);font-size:13px;font-weight:600;font-variant-numeric:tabular-nums;font-family:var(--font-body)}
.g-val.sel{font-weight:700}
.g-x{fill:var(--ink);font-size:12px;font-weight:600;font-family:var(--font-body)}
.g-x2{fill:var(--ink-2);font-size:11.5px;font-family:var(--font-body)}
.g-x2.warn{fill:var(--warn);font-weight:600}
.g-selband{fill:var(--accent-soft)}
.hit{cursor:pointer;outline:none}
.hit rect{fill:transparent}
.hit:focus-visible rect{stroke:var(--focus);stroke-width:3}
.tip{position:absolute;transform:translateX(-50%);z-index:5;pointer-events:none;background:var(--ink);color:var(--surface);padding:8px 10px;border-radius:8px;font-size:.8125rem;line-height:1.4;width:max-content;max-width:210px;box-shadow:0 4px 14px rgba(0,0,0,.25)}
.tip b{display:block;font-size:.875rem}
.method{margin-top:14px;padding:12px 14px;background:var(--surface-2);border-radius:10px;font-size:.875rem;color:var(--ink-2)}
.method strong{color:var(--ink)}
.trend-actions{display:flex;flex-wrap:wrap;gap:8px 16px;align-items:center;justify-content:space-between;margin-top:12px}
.axis-note{font-size:.8125rem;color:var(--ink-2)}
.dtable{width:100%;border-collapse:collapse;margin-top:12px;font-size:.875rem}
.dtable th,.dtable td{padding:8px 10px;border-bottom:1px solid var(--line);text-align:right}
.dtable th:first-child,.dtable td:first-child{text-align:left}
.dtable th{font-size:.75rem;text-transform:uppercase;letter-spacing:.05em;color:var(--ink-2)}
.dwrap{overflow-x:auto}

/* announcements */
.ann-list{display:flex;flex-direction:column}
.ann-item{display:grid;grid-template-columns:78px minmax(0,1fr);gap:14px;padding:16px 0;border-top:1px solid var(--line)}
.ann-item:first-child{border-top:0}
.ann-item.today .ann-date{color:var(--accent-text)}
.ann-date{font-variant-numeric:tabular-nums;font-weight:700;font-size:.9rem;line-height:1.3}
.ann-date time{display:block}
.ann-date .wd{display:block;font-size:.75rem;font-weight:600;color:var(--ink-2);text-transform:uppercase;letter-spacing:.06em}
.ann-date .dm{display:block;white-space:nowrap}
.ann-date small{display:block;font-weight:600;font-size:.75rem;color:var(--ink-2)}
.ann-date .todaytag{display:inline-block;margin-top:4px;padding:1px 8px;border-radius:999px;background:var(--accent-strong);color:var(--on-accent);font-size:.6875rem;font-weight:700;letter-spacing:.04em;text-transform:uppercase}
.ann-meta{display:flex;flex-wrap:wrap;gap:6px 8px;align-items:center;margin-bottom:4px}
.tag{font-size:.6875rem;font-weight:700;letter-spacing:.06em;text-transform:uppercase;padding:2px 8px;border-radius:4px}
.tag.notice{background:var(--surface-2);color:var(--ink);box-shadow:inset 0 0 0 1px var(--line-strong)}
.tag.event{background:var(--accent-soft);color:var(--accent-text)}
.aud{font-size:.8125rem;color:var(--ink-2)}
.mine{font-size:.8125rem;color:var(--accent-text);font-weight:600}
.ann-item h3{font-size:1rem;font-weight:700;line-height:1.35}
.ann-item p{color:var(--ink-2);font-size:.9rem;margin-top:2px;overflow-wrap:anywhere}
.ann-item .when{color:var(--ink);font-weight:600;font-size:.875rem}
.ann-actions{margin-top:6px;display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.form{display:grid;gap:14px;margin:14px 20px 4px;padding:16px;border:1px solid var(--accent);border-radius:12px;background:var(--surface-2)}
.form .hint{font-size:.8125rem;color:var(--ink-2)}
.form .err{color:var(--crit);font-size:.875rem;font-weight:600}
.form [aria-invalid="true"]{border-color:var(--crit);box-shadow:0 0 0 1px var(--crit)}
.form-actions{display:flex;gap:10px;flex-wrap:wrap}
.flash{margin:12px 20px 0;padding:10px 12px;border-radius:8px;background:var(--ok-bg);color:var(--ok);font-weight:600;font-size:.875rem}
.flash.warn{background:var(--warn-bg);color:var(--warn)}
.counter{text-align:right}

@media (min-width:760px){
  .toolbar .wrap{grid-template-columns:minmax(200px,1.1fr) repeat(2,minmax(0,1fr)) auto}
  .field.date{grid-column:auto}
  .cards{grid-template-columns:repeat(4,minmax(0,1fr))}
  .datebox{text-align:right}
  .detail-grid{grid-template-columns:repeat(4,minmax(0,1fr))}
}
@media (min-width:1040px){
  .main{grid-template-columns:minmax(0,1fr) 370px;align-items:start;
    grid-template-areas:"cards cards" "table rail" "trend ann"}
  .rail{display:flex;flex-direction:column;gap:20px;grid-area:rail;min-width:0}
  .row-btn{white-space:nowrap}
}
@media (min-width:720px){.row-btn{white-space:nowrap}}
@media (max-width:719px){
  .panel-head{padding:16px 16px 0}.panel-sub{padding-inline:16px}.panel-body{padding:14px 16px 18px}
  .tools{padding:14px 16px}.result-count{padding-inline:16px}
  .tbl,.tbl tbody,.tbl tr,.tbl td{display:block}
  .tbl thead{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
  .tbl tr.row{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:2px 12px;padding:14px 16px;border-top:1px solid var(--line)}
  .tbl td,.tbl td:first-child,.tbl td:last-child{padding:0;border:0}
  .tbl td.num{text-align:left}
  .c-section{grid-column:1/-1;order:1}
  .c-status{grid-column:1/-1;order:2;margin:4px 0 6px}
  .c-adviser{grid-column:1/-1;order:3;margin-bottom:8px;color:var(--ink-2);font-size:.875rem}
  .c-enr{order:4}.c-pre{order:5}.c-abs{order:6}
  .tbl td[data-label]::before{content:attr(data-label);display:block;font-size:.75rem;color:var(--ink-2);font-weight:600}
  .c-section::before,.c-status::before{display:none!important}
  .c-adviser::before{display:inline!important;margin-right:4px}
  .c-adviser::before{content:"Adviser:"!important}
  .absent-cell{align-items:flex-start}
  .flag-d{display:none}
  .flag-m{display:inline-flex}
  .c-status{display:flex!important;flex-wrap:wrap;gap:6px}
  .c-abs{grid-column:span 1}
  .tbl tr.detail-row{border-top:0}
  .detail{padding:16px}
  .ann-item{grid-template-columns:64px minmax(0,1fr);gap:12px}
  .form{margin-inline:16px}.flash{margin-inline:16px}
}
@media (prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}
</style>

<div id="root"><p class="boot">Loading the attendance dashboard…</p></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.3.1/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.3.1/umd/react-dom.production.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/htm@3.1.1/dist/htm.umd.js"></script>
<script>
(function(){
const {useState,useMemo,useRef,useEffect,useLayoutEffect}=React;
const html=htm.bind(React.createElement);

/* ---------- constants & data ---------- */
const SCHOOL='Santa Cruz Integrated National High School';
const SCHOOL_YEAR='2026–2027';
const TODAY='2026-12-16';
const TOMORROW='2026-12-17';
const DATES=['2026-12-10','2026-12-11','2026-12-14','2026-12-15','2026-12-16'];
const LOGO='data:image/png;base64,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';
const STORE_KEY='scinhs-dashboard-announcements-v1';
const WD=['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
const WDL=['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const MO=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
const MOL=['January','February','March','April','May','June','July','August','September','October','November','December'];
const AUDIENCES=['Everyone','Grade 11','Grade 12','Advisers','Teachers','Parents'];

/* att[i] = students absent on DATES[i]; null = section has not submitted attendance */
const SECTIONS=[
 {id:'g11-stem-curie',grade:11,track:'STEM',name:'Curie',adviser:'Ms. Maricel Dela Cruz',enrolled:42,att:[2,3,3,2,3]},
 {id:'g11-stem-newton',grade:11,track:'STEM',name:'Newton',adviser:'Mr. Jerome Villanueva',enrolled:40,att:[2,4,3,2,2]},
 {id:'g11-abm-luna',grade:11,track:'ABM',name:'Luna',adviser:'Ms. Cristina Bautista',enrolled:38,att:[3,4,4,3,8]},
 {id:'g11-humss-bonifacio',grade:11,track:'HUMSS',name:'Bonifacio',adviser:'Mr. Ramon Aquino',enrolled:44,att:[3,5,4,3,null]},
 {id:'g11-tvlict-mabini',grade:11,track:'TVL-ICT',name:'Mabini',adviser:'Ms. Janelle Soriano',enrolled:36,att:[2,3,2,2,3]},
 {id:'g12-stem-einstein',grade:12,track:'STEM',name:'Einstein',adviser:'Mr. Paolo Mendoza',enrolled:41,att:[2,2,3,2,9]},
 {id:'g12-abm-aguinaldo',grade:12,track:'ABM',name:'Aguinaldo',adviser:'Ms. Teresita Ramos',enrolled:39,att:[3,3,4,3,null]},
 {id:'g12-humss-delpilar',grade:12,track:'HUMSS',name:'Del Pilar',adviser:'Ms. Lourdes Navarro',enrolled:43,att:[4,5,5,4,4]},
 {id:'g12-tvlhe-gabriela',grade:12,track:'TVL-HE',name:'Gabriela',adviser:'Ms. Rosalie Fernandez',enrolled:35,att:[1,2,2,1,null]},
 {id:'g12-tvlict-silang',grade:12,track:'TVL-ICT',name:'Silang',adviser:'Mr. Marlon Castillo',enrolled:37,att:[3,3,4,2,3]}
];
const SEED_ITEMS=[
 {id:'s1',kind:'notice',date:'2026-12-16',title:'Attendance submission reminder',audience:'Advisers',message:'Please submit first-period attendance by 9:30 AM. Sections still pending are listed in the Awaiting attendance panel.'},
 {id:'s2',kind:'notice',date:'2026-12-16',title:'Grade 12 clearance forms due Friday',audience:'Grade 12',message:'Signed clearance forms must be returned to class advisers by Friday, December 18.'},
 {id:'s3',kind:'event',date:'2026-12-17',title:'Work immersion orientation',audience:'Grade 11',message:'Partner-company briefing and placement forms.',detail:'1:00 PM · Multipurpose Hall'},
 {id:'s4',kind:'event',date:'2026-12-18',title:'Christmas program and class parties',audience:'Everyone',message:'Classes dismiss at 12:00 NN after the program. Parents are welcome to attend.',detail:'8:00 AM · Covered court'},
 {id:'s5',kind:'event',date:'2026-12-18',title:'Faculty year-end meeting',audience:'Teachers',message:'First-semester grade summaries and the January schedule.',detail:'4:00 PM · Faculty room'},
 {id:'s6',kind:'event',date:'2026-12-19',title:'Last day of classes before the break',audience:'Everyone',message:'Christmas break runs from December 20 to January 3.',detail:'Regular dismissal'},
 {id:'s7',kind:'event',date:'2027-01-04',title:'Classes resume',audience:'Everyone',message:'Second-semester orientation for all sections.',detail:'7:30 AM · Flag ceremony'}
];

/* ---------- helpers ---------- */
function parts(iso){const a=iso.split('-').map(Number);return {y:a[0],m:a[1],d:a[2],dow:new Date(Date.UTC(a[0],a[1]-1,a[2])).getUTCDay()}}
const fmtShort=iso=>{const p=parts(iso);return WD[p.dow]+' '+p.d+' '+MO[p.m-1]};
const fmtLong=iso=>{const p=parts(iso);return WDL[p.dow]+', '+p.d+' '+MOL[p.m-1]+' '+p.y};
const fmtDM=iso=>{const p=parts(iso);return p.d+' '+MO[p.m-1]};
const pct=n=>n==null?'—':n.toFixed(1)+'%';
const label=s=>s.grade+' '+s.track+' – '+s.name;
const norm=t=>t.toLowerCase().replace(/[–—-]/g,' ').replace(/\s+/g,' ').trim();
const hay=s=>norm(label(s)+' '+s.adviser+' grade '+s.grade);
const idx=date=>DATES.indexOf(date);

function aggregate(list,date){
  const i=idx(date);
  let enrolled=0,submittedEnrolled=0,present=0,absent=0,submitted=0,pending=0,pendingStudents=0;
  list.forEach(s=>{
    enrolled+=s.enrolled;
    const v=s.att[i];
    if(v==null){pending++;pendingStudents+=s.enrolled}
    else{submitted++;submittedEnrolled+=s.enrolled;absent+=v;present+=s.enrolled-v}
  });
  return {enrolled,sections:list.length,submitted,pending,pendingStudents,submittedEnrolled,present,absent,
          rate:submittedEnrolled?present/submittedEnrolled*100:null};
}
/* usual = the section's own average absence rate over earlier school days in the window (needs at least 2) */
function usualRate(s,date){
  const prev=s.att.slice(0,idx(date)).filter(v=>v!=null);
  if(prev.length<2)return null;
  return prev.reduce((a,v)=>a+v/s.enrolled*100,0)/prev.length;
}
function sectionDay(s,date){
  const v=s.att[idx(date)];
  const base=usualRate(s,date);
  if(v==null)return {submitted:false,base,high:false};
  const rate=v/s.enrolled*100;
  const gap=base==null?null:rate-base;
  return {submitted:true,absent:v,present:s.enrolled-v,rate,base,gap,high:gap!=null&&gap>=5&&v>=4};
}
function loadSaved(){
  try{
    const raw=localStorage.getItem(STORE_KEY);
    if(!raw)return [];
    const arr=JSON.parse(raw);
    return Array.isArray(arr)?arr.filter(x=>x&&typeof x.title==='string'&&typeof x.message==='string'&&typeof x.date==='string'):[];
  }catch(e){return []}
}
function persist(list){
  try{localStorage.setItem(STORE_KEY,JSON.stringify(list));return true}catch(e){return false}
}
function useWidth(ref){
  const [w,setW]=useState(640);
  useLayoutEffect(()=>{
    const el=ref.current;if(!el)return;
    const set=()=>setW(Math.round(el.getBoundingClientRect().width)||640);
    set();
    if(window.ResizeObserver){const ro=new ResizeObserver(set);ro.observe(el);return ()=>ro.disconnect()}
    window.addEventListener('resize',set);return ()=>window.removeEventListener('resize',set);
  },[]);
  return w;
}

/* ---------- small pieces ---------- */
const IconCheck=()=>html`<svg width="14" height="14" viewBox="0 0 14 14" aria-hidden="true"><circle cx="7" cy="7" r="6.25" fill="none" stroke="currentColor" stroke-width="1.5"/><path d="M4 7.2l2 2 4-4.2" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>`;
const IconClock=()=>html`<svg width="14" height="14" viewBox="0 0 14 14" aria-hidden="true"><circle cx="7" cy="7" r="6.25" fill="none" stroke="currentColor" stroke-width="1.5"/><path d="M7 3.8V7l2.2 1.4" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>`;
const IconUp=()=>html`<svg width="14" height="14" viewBox="0 0 14 14" aria-hidden="true"><path d="M7 11.5V3M3.2 6.6L7 2.8l3.8 3.8" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>`;
const IconChevron=()=>html`<svg className="chev" width="12" height="12" viewBox="0 0 12 12" aria-hidden="true"><path d="M4 2l4.5 4L4 10" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>`;
const IconSearch=()=>html`<svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><circle cx="7" cy="7" r="5" fill="none" stroke="currentColor" stroke-width="1.8"/><path d="M11 11l3.5 3.5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>`;

function StatusPill({submitted}){
  return submitted
    ?html`<span className="pill ok"><${IconCheck}/>Submitted</span>`
    :html`<span className="pill pending"><${IconClock}/>Pending</span>`;
}
function HighPill(){return html`<span className="pill high"><${IconUp}/>Higher than usual</span>`}

/* ---------- summary cards ---------- */
function Cards({agg,date}){
  const allIn=agg.pending===0;
  return html`
  <section className="a-cards" aria-label=${'Attendance summary for '+fmtShort(date)}>
    <div className="cards">
      <div className="card">
        <p className="lab">Enrolled students</p>
        <p className="big">${agg.enrolled}</p>
        <p className="sub">${agg.sections} ${agg.sections===1?'section':'sections'}</p>
      </div>
      <div className="card">
        <p className="lab">Present</p>
        <p className="big">${agg.present}</p>
        <p className="sub">${agg.rate==null?'No submissions yet':pct(agg.rate)+' of '+agg.submittedEnrolled+' students counted'}</p>
      </div>
      <div className="card">
        <p className="lab">Absent</p>
        <p className="big">${agg.absent}</p>
        <p className="sub">${agg.rate==null?'No submissions yet':pct(100-agg.rate)+' of '+agg.submittedEnrolled+' students counted'}</p>
      </div>
      <div className=${'card '+(allIn?'allin':'pending')}>
        <p className="lab">Awaiting submission</p>
        <p className="big">${agg.pending}</p>
        <p className="sub">${allIn?'Every section has submitted':(agg.pending===1?'section · ':'sections · ')+agg.pendingStudents+' students not counted yet'}</p>
      </div>
    </div>
    <p className="cards-note">Present and absent count submitted sections only. Students in pending sections are never counted as absent.</p>
  </section>`;
}

/* ---------- right rail panels ---------- */
function PendingPanel({rows,date,onReview}){
  const n=rows.length;
  return html`
  <section className="panel a-pending" aria-labelledby="pend-h">
    <div className="panel-head">
      <h2 id="pend-h">Awaiting attendance</h2>
      <span className=${'count-pill '+(n?'':'ok')}>${n?n+' pending':'All submitted'}</span>
    </div>
    <div className="panel-body">
      ${n===0
        ?html`<p className="good"><${IconCheck}/>Every section in view has submitted for ${fmtShort(date)}.</p>`
        :html`<ul className="stack">
          ${rows.map(r=>html`
            <li key=${r.s.id}>
              <div><p className="t">${label(r.s)}</p><p className="s">${r.s.adviser} · ${r.s.enrolled} students</p></div>
              <button type="button" className="btn small" onClick=${()=>onReview(r.s.id)} aria-label=${'Review '+label(r.s)+' in the section table'}>Review</button>
            </li>`)}
        </ul>`}
    </div>
  </section>`;
}
function WatchPanel({rows,date,onReview}){
  const n=rows.length;
  return html`
  <section className="panel a-watch" aria-labelledby="watch-h">
    <div className="panel-head">
      <h2 id="watch-h">Absences above usual</h2>
      <span className=${'count-pill '+(n?'crit':'ok')}>${n?n+' to check':'None flagged'}</span>
    </div>
    <div className="panel-body">
      ${n===0
        ?html`<p className="good"><${IconCheck}/>No section is above its usual absence rate.</p>`
        :html`<ul className="stack">
          ${rows.map(r=>html`
            <li key=${r.s.id}>
              <div>
                <p className="t">${label(r.s)}</p>
                <p className="s tnum">${r.day.absent} absent · ${pct(r.day.rate)} today vs ${pct(r.day.base)} usual</p>
              </div>
              <button type="button" className="btn small" onClick=${()=>onReview(r.s.id)} aria-label=${'Inspect '+label(r.s)}>Inspect</button>
            </li>`)}
        </ul>`}
      <p className="rule">A section is flagged when its absence rate is at least 5 points above its own average for the earlier school days shown (at least 2 needed) and at least 4 students are absent. Pending sections are never flagged.</p>
    </div>
  </section>`;
}

/* ---------- section detail ---------- */
function Detail({s,date}){
  const d=sectionDay(s,date);
  const i=idx(date);
  const vals=s.att.filter(v=>v!=null);
  const max=Math.max(1,...vals);
  return html`
  <div className="detail" role="region" id=${'detail-'+s.id} aria-label=${'Attendance detail for '+label(s)}>
    <div className="detail-head">
      <div><h3>${label(s)}</h3><p>Adviser: ${s.adviser} · ${s.enrolled} enrolled</p></div>
      <${StatusPill} submitted=${d.submitted}/>
    </div>
    ${d.submitted
      ?html`
      <dl className="detail-grid">
        <div className="stat"><dt>Present</dt><dd>${d.present}</dd></div>
        <div className="stat"><dt>Absent</dt><dd>${d.absent}<small>${pct(d.rate)}</small></dd></div>
        <div className="stat"><dt>Attendance rate</dt><dd>${pct(100-d.rate)}</dd></div>
        <div className="stat"><dt>Usual absence</dt><dd>${d.base==null?'—':pct(d.base)}</dd></div>
      </dl>
      ${d.high?html`<p className="callout crit"><strong>Higher than usual.</strong> ${pct(d.rate)} of this section is absent, ${d.gap.toFixed(1)} points above its usual ${pct(d.base)}. Consider checking in with ${s.adviser}.</p>`:null}
      ${d.base==null?html`<p className="callout warn">Not enough earlier school days in view to work out a usual rate for this date.</p>`:null}`
      :html`<p className="callout warn"><strong>Attendance not submitted for ${fmtShort(date)}.</strong> These ${s.enrolled} students are not counted as present or absent until ${s.adviser} submits.</p>`}
    <figure>
      <figcaption className="cap">Students absent each school day</figcaption>
      <div className="mini" role="img" aria-label=${'Absent students per day: '+DATES.map((dt,k)=>fmtShort(dt)+' '+(s.att[k]==null?'pending':s.att[k])).join(', ')}>
        ${DATES.map((dt,k)=>{
          const v=s.att[k];
          return html`<div key=${dt} className=${'col'+(dt===date?' cur':'')}>
            ${v==null?html`<span className="val" style=${{color:'var(--warn)'}}>Pending</span><div className="pend"></div>`
              :html`<span className="val">${v}</span><div className="bar" style=${{height:Math.max(4,v/max*64)+'px'}}></div>`}
          </div>`})}
      </div>
      <div className="mini-x" aria-hidden="true">${DATES.map(dt=>html`<span key=${dt} className=${dt===date?'cur':''}>${fmtDM(dt)}</span>`)}</div>
    </figure>
  </div>`;
}

/* ---------- section overview table ---------- */
function SectionTable({rows,allCount,counts,query,setQuery,status,setStatus,selectedId,onToggle,date}){
  return html`
  <section className="panel a-table" aria-labelledby="sec-h">
    <div className="panel-head">
      <h2 id="sec-h">Section overview</h2>
      <p className="tnum" style=${{color:'var(--ink-2)',fontSize:'.875rem'}}>${fmtShort(date)}</p>
    </div>
    <p className="panel-sub">Select a section to see its attendance for the last five school days.</p>
    <div className="tools">
      <div className="search">
        <label className="sr" htmlFor="sec-search">Search sections or advisers</label>
        <${IconSearch}/>
        <input id="sec-search" type="search" value=${query} placeholder="Search section or adviser" autoComplete="off"
          onChange=${e=>setQuery(e.target.value)}/>
      </div>
      <div className="chips" role="group" aria-label="Filter by submission status">
        ${[['all','All',counts.all],['pending','Pending',counts.pending],['submitted','Submitted',counts.submitted]].map(c=>html`
          <button key=${c[0]} type="button" className="chip" aria-pressed=${status===c[0]} onClick=${()=>setStatus(c[0])}>${c[1]}<span className="n">${c[2]}</span></button>`)}
      </div>
    </div>
    <p className="result-count" role="status" aria-live="polite">Showing ${rows.length} of ${allCount} ${allCount===1?'section':'sections'}${query?' matching “'+query+'”':''}</p>
    ${rows.length===0
      ?html`<div className="empty">
          <strong>No sections match${query?' “'+query+'”':''}</strong>
          <p>${status!=='all'?'Try a different status, or ':'Check the spelling, or '}search by section name, strand, or adviser.</p>
          <button type="button" className="btn" onClick=${()=>{setQuery('');setStatus('all')}}>Clear search and status filter</button>
        </div>`
      :html`<div className="tbl-wrap">
      <table className="tbl">
        <caption className="sr">Attendance by section for ${fmtLong(date)}. Pending sections are marked and are not counted as absent.</caption>
        <thead><tr>
          <th scope="col">Section</th><th scope="col">Adviser</th>
          <th scope="col" className="r">Enrolled</th><th scope="col" className="r">Present</th><th scope="col" className="r">Absent</th>
          <th scope="col">Status</th>
        </tr></thead>
        <tbody>
        ${rows.map(r=>{
          const s=r.s,d=r.day,sel=s.id===selectedId;
          return html`
          <${React.Fragment} key=${s.id}>
            <tr className=${'row'+(d.submitted?'':' is-pending')+(sel?' is-selected':'')} onClick=${()=>onToggle(s.id)}>
              <td className="c-section" data-label="Section">
                <button type="button" id=${'row-btn-'+s.id} className="row-btn" aria-expanded=${sel} aria-controls=${'detail-'+s.id}><${IconChevron}/>${label(s)}</button>
              </td>
              <td className="c-adviser" data-label="Adviser">${s.adviser}</td>
              <td className="num c-enr" data-label="Enrolled">${s.enrolled}</td>
              <td className="num c-pre" data-label="Present">${d.submitted?d.present:html`<span className="dash" aria-hidden="true">—</span><span className="sr">Not submitted</span>`}</td>
              <td className="num c-abs" data-label="Absent">${d.submitted
                ?html`<span className="absent-cell"><span><strong>${d.absent}</strong> <span className="pct">${pct(d.rate)}</span></span>${d.high?html`<span className="flag-d"><${HighPill}/></span>`:null}</span>`
                :html`<span className="dash" aria-hidden="true">—</span><span className="sr">Not submitted</span>`}</td>
              <td className="c-status" data-label="Status"><${StatusPill} submitted=${d.submitted}/>${d.high?html`<span className="flag-m"><${HighPill}/></span>`:null}</td>
            </tr>
            ${sel?html`<tr className="detail-row"><td colSpan="6"><${Detail} s=${s} date=${date}/></td></tr>`:null}
          <//>`;
        })}
        </tbody>
      </table></div>`}
  </section>`;
}

/* ---------- trend chart ---------- */
function TrendChart({days,selectedDate,onSelect}){
  const wrapRef=useRef(null);
  const width=useWidth(wrapRef);
  const [hover,setHover]=useState(null);
  const compact=width<520;
  const H=compact?276:304;
  const m={t:38,r:compact?16:26,b:compact?74:62,l:compact?42:50};
  const plotW=Math.max(120,width-m.l-m.r),plotH=H-m.t-m.b;
  const rates=days.filter(d=>d.rate!=null).map(d=>d.rate);
  const min=rates.length?Math.min(...rates):90;
  const lo=Math.max(0,Math.floor((min-4)/5)*5);
  const ticks=[];for(let t=lo;t<=100;t+=5)ticks.push(t);
  const y=v=>m.t+plotH*(1-(v-lo)/(100-lo));
  const band=plotW/days.length,x=i=>m.l+band*(i+.5);
  let path='',pen=false;
  days.forEach((d,i)=>{if(d.rate==null){pen=false;return}path+=(pen?'L':'M')+x(i).toFixed(1)+' '+y(d.rate).toFixed(1)+' ';pen=true});
  const tip=hover==null?null:days[hover];
  return html`
  <div className="chart-wrap" ref=${wrapRef}>
    <svg viewBox=${'0 0 '+width+' '+H} width=${width} height=${H} role="group" aria-label="Attendance rate for the last five school days">
      ${days.map((d,i)=>d.date===selectedDate?html`<rect key=${'b'+i} className="g-selband" x=${x(i)-band/2+2} y=${m.t-26} width=${band-4} height=${plotH+26+(compact?64:50)} rx="8"/>`:null)}
      ${ticks.map(t=>html`<g key=${t}>
        <line className="g-grid" x1=${m.l} x2=${width-m.r} y1=${y(t)} y2=${y(t)}/>
        <text className="g-tick" x=${m.l-8} y=${y(t)+4} textAnchor="end">${t}%</text></g>`)}
      <path className="g-line" d=${path}/>
      ${days.map((d,i)=>{
        const sel=d.date===selectedDate,partial=d.pending>0;
        const wk=WD[parts(d.date).dow];
        return html`<g key=${d.date}>
          ${d.rate!=null?html`
            ${sel?html`<circle className="g-ring" cx=${x(i)} cy=${y(d.rate)} r="11"/>`:null}
            <circle className=${'g-pt'+(partial?' partial':'')} cx=${x(i)} cy=${y(d.rate)} r=${sel?7:6}/>
            <text className=${'g-val'+(sel?' sel':'')} x=${x(i)} y=${y(d.rate)-(sel?19:15)} textAnchor="middle">${pct(d.rate)}</text>`
            :html`<text className="g-x2 warn" x=${x(i)} y=${m.t+plotH/2} textAnchor="middle">No submissions</text>`}
          ${compact
            ?html`<text className="g-x" x=${x(i)} y=${H-m.b+22} textAnchor="middle">${wk}</text>
                  <text className="g-x" x=${x(i)} y=${H-m.b+38} textAnchor="middle">${fmtDM(d.date)}</text>
                  ${partial?html`<text className="g-x2 warn" x=${x(i)} y=${H-m.b+54} textAnchor="middle">${d.submitted}/${d.sections} in</text>`:null}`
            :html`<text className="g-x" x=${x(i)} y=${H-m.b+22} textAnchor="middle">${fmtShort(d.date)}</text>
                  ${partial?html`<text className="g-x2 warn" x=${x(i)} y=${H-m.b+39} textAnchor="middle">${d.submitted} of ${d.sections} sections</text>`:null}`}
          <g className="hit" tabIndex="0" role="button"
             aria-label=${fmtShort(d.date)+': '+(d.rate==null?'no sections have submitted':pct(d.rate)+' attendance, '+d.present+' present and '+d.absent+' absent'+(partial?', partial, '+d.submitted+' of '+d.sections+' sections submitted':''))+'. Select this date.'}
             onClick=${()=>onSelect(d.date)}
             onKeyDown=${e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();onSelect(d.date)}}}
             onMouseEnter=${()=>setHover(i)} onMouseLeave=${()=>setHover(null)}
             onFocus=${()=>setHover(i)} onBlur=${()=>setHover(null)}>
            <rect x=${x(i)-band/2} y="0" width=${band} height=${H} rx="8"/>
          </g>
        </g>`;
      })}
    </svg>
    ${tip?html`<div className="tip" style=${{left:Math.min(Math.max(x(hover),100),width-100)+'px',top:(tip.rate!=null?y(tip.rate)+18:m.t+10)+'px'}} aria-hidden="true">
      <b>${fmtShort(tip.date)}${tip.date===TODAY?' (today)':''}</b>
      ${tip.rate==null?'No sections have submitted yet.'
        :html`${pct(tip.rate)} attendance<br/>${tip.present} present · ${tip.absent} absent<br/>${tip.submitted} of ${tip.sections} sections submitted`}
    </div>`:null}
  </div>`;
}
function TrendPanel({days,selectedDate,onSelect,scopeLabel}){
  const [showTable,setShowTable]=useState(false);
  const rates=days.filter(d=>d.rate!=null).map(d=>d.rate);
  const lo=rates.length?Math.max(0,Math.floor((Math.min(...rates)-4)/5)*5):0;
  const anyPartial=days.some(d=>d.pending>0);
  return html`
  <section className="panel a-trend" aria-labelledby="trend-h">
    <div className="panel-head"><h2 id="trend-h">Attendance, last five school days</h2></div>
    <p className="panel-sub">${scopeLabel}. Select a day to view it across the dashboard.</p>
    <div className="panel-body">
      <${TrendChart} days=${days} selectedDate=${selectedDate} onSelect=${onSelect}/>
      <div className="method">
        <strong>How the rate is calculated.</strong> Attendance rate = students present ÷ students enrolled in the sections that submitted that day. Sections that have not submitted are left out of both numbers, so they never lower the rate.${anyPartial?' A hollow point means some sections were still pending, so that day is partial.':''}
      </div>
      <div className="trend-actions">
        <span className="axis-note">Vertical axis starts at ${lo}%.</span>
        <button type="button" className="btn small" aria-expanded=${showTable} aria-controls="trend-table" onClick=${()=>setShowTable(v=>!v)}>${showTable?'Hide data table':'Show data table'}</button>
      </div>
      ${showTable?html`<div className="dwrap" id="trend-table"><table className="dtable">
        <caption className="sr">Attendance by school day</caption>
        <thead><tr><th scope="col">Date</th><th scope="col">Rate</th><th scope="col">Present</th><th scope="col">Absent</th><th scope="col">Sections in</th></tr></thead>
        <tbody>${days.map(d=>html`<tr key=${d.date}><td>${fmtShort(d.date)}</td><td className="tnum">${pct(d.rate)}</td><td className="tnum">${d.rate==null?'—':d.present}</td><td className="tnum">${d.rate==null?'—':d.absent}</td><td className="tnum">${d.submitted} of ${d.sections}</td></tr>`)}</tbody>
      </table></div>`:null}
    </div>
  </section>`;
}

/* ---------- announcements ---------- */
function AnnouncementForm({onSubmit,onCancel}){
  const [title,setTitle]=useState('');
  const [aud,setAud]=useState('Everyone');
  const [msg,setMsg]=useState('');
  const [err,setErr]=useState({});
  const titleRef=useRef(null),msgRef=useRef(null);
  useEffect(()=>{if(titleRef.current)titleRef.current.focus()},[]);
  function submit(e){
    e.preventDefault();
    const t=title.trim(),mm=msg.trim(),er={};
    if(!t)er.title='Enter a title for the announcement.';
    if(!mm)er.msg='Write the message the audience should read.';
    setErr(er);
    if(er.title){titleRef.current.focus();return}
    if(er.msg){msgRef.current.focus();return}
    onSubmit({title:t,audience:aud,message:mm});
  }
  return html`
  <form className="form" onSubmit=${submit} noValidate aria-label="New announcement">
    <div className="field">
      <label htmlFor="ann-title">Title</label>
      <input id="ann-title" ref=${titleRef} type="text" maxLength="80" value=${title} onChange=${e=>setTitle(e.target.value)}
        aria-invalid=${!!err.title} aria-describedby=${err.title?'ann-title-err':undefined} placeholder="e.g. Early dismissal on Friday"/>
      ${err.title?html`<p className="err" id="ann-title-err">${err.title}</p>`:null}
    </div>
    <div className="field">
      <label htmlFor="ann-aud">Audience</label>
      <select id="ann-aud" value=${aud} onChange=${e=>setAud(e.target.value)}>${AUDIENCES.map(a=>html`<option key=${a} value=${a}>${a}</option>`)}</select>
    </div>
    <div className="field">
      <label htmlFor="ann-msg">Message</label>
      <textarea id="ann-msg" ref=${msgRef} maxLength="400" value=${msg} onChange=${e=>setMsg(e.target.value)}
        aria-invalid=${!!err.msg} aria-describedby=${'ann-msg-hint'+(err.msg?' ann-msg-err':'')}></textarea>
      <p className="hint counter tnum" id="ann-msg-hint">${msg.length} of 400 characters</p>
      ${err.msg?html`<p className="err" id="ann-msg-err">${err.msg}</p>`:null}
    </div>
    <div className="form-actions">
      <button type="submit" className="btn primary">Post announcement</button>
      <button type="button" className="btn" onClick=${onCancel}>Cancel</button>
    </div>
  </form>`;
}
function Announcements({items,onAdd,onRemove,flash}){
  const [open,setOpen]=useState(false);
  const [confirmId,setConfirmId]=useState(null);
  const btnRef=useRef(null);
  const visible=items.filter(i=>i.date>=TODAY).sort((a,b)=>{
    if(a.date!==b.date)return a.date<b.date?-1:1;
    if(a.kind!==b.kind)return a.kind==='notice'?-1:1;
    return (b.createdAt||0)-(a.createdAt||0);
  });
  function close(){setOpen(false);setTimeout(()=>btnRef.current&&btnRef.current.focus(),0)}
  return html`
  <section className="panel a-ann" aria-labelledby="ann-h">
    <div className="panel-head">
      <h2 id="ann-h">Announcements and events</h2>
      <button type="button" ref=${btnRef} className="btn primary small" aria-expanded=${open} aria-controls="ann-form-wrap" onClick=${()=>setOpen(v=>!v)}>New announcement</button>
    </div>
    <p className="panel-sub">Today and upcoming, in date order.</p>
    <div id="ann-form-wrap">
      ${open?html`<${AnnouncementForm} onCancel=${close} onSubmit=${v=>{onAdd(v);close()}}/>`:null}
    </div>
    <div role="status" aria-live="polite">${flash?html`<p className=${'flash'+(flash.ok?'':' warn')}>${flash.text}</p>`:null}</div>
    <div className="panel-body">
      <ol className="ann-list">
        ${visible.map(it=>{
          const today=it.date===TODAY;
          return html`
          <li key=${it.id} className=${'ann-item'+(today?' today':'')}>
            <div className="ann-date"><time dateTime=${it.date}><span className="wd">${WD[parts(it.date).dow]}</span><span className="dm">${fmtDM(it.date)}</span></time>${today?html`<span className="todaytag">Today</span>`:(it.date===TOMORROW?html`<small>Tomorrow</small>`:null)}</div>
            <div>
              <div className="ann-meta">
                <span className=${'tag '+it.kind}>${it.kind==='event'?'Event':'Notice'}</span>
                <span className="aud">For ${it.audience}</span>
                ${it.mine?html`<span className="mine">Posted by you</span>`:null}
              </div>
              <h3>${it.title}</h3>
              ${it.detail?html`<p className="when">${it.detail}</p>`:null}
              <p>${it.message}</p>
              ${it.mine?html`<div className="ann-actions">
                ${confirmId===it.id
                  ?html`<span className="aud">Remove this announcement?</span>
                        <button type="button" className="btn small" onClick=${()=>{onRemove(it.id);setConfirmId(null)}}>Yes, remove</button>
                        <button type="button" className="btn small" onClick=${()=>setConfirmId(null)}>Keep</button>`
                  :html`<button type="button" className="btn link" onClick=${()=>setConfirmId(it.id)} aria-label=${'Remove announcement: '+it.title}>Remove</button>`}
              </div>`:null}
            </div>
          </li>`;
        })}
      </ol>
    </div>
  </section>`;
}

/* ---------- app ---------- */
function App(){
  const [date,setDate]=useState(TODAY);
  const [grade,setGrade]=useState('all');
  const [sectionId,setSectionId]=useState('all');
  const [query,setQuery]=useState('');
  const [status,setStatus]=useState('all');
  const [selectedId,setSelectedId]=useState('g12-stem-einstein');
  const [saved,setSaved]=useState(loadSaved);
  const [flash,setFlash]=useState(null);
  const [jump,setJump]=useState(null);

  const scoped=useMemo(()=>SECTIONS.filter(s=>(grade==='all'||String(s.grade)===grade)&&(sectionId==='all'||s.id===sectionId)),[grade,sectionId]);
  const agg=useMemo(()=>aggregate(scoped,date),[scoped,date]);
  const trend=useMemo(()=>DATES.map(d=>Object.assign({date:d},aggregate(scoped,d))),[scoped]);
  const dayRows=useMemo(()=>scoped.map(s=>({s,day:sectionDay(s,date)})),[scoped,date]);
  const pendingRows=dayRows.filter(r=>!r.day.submitted);
  const flagged=dayRows.filter(r=>r.day.high).sort((a,b)=>b.day.gap-a.day.gap);
  const counts={all:dayRows.length,pending:pendingRows.length,submitted:dayRows.length-pendingRows.length};
  const tokens=norm(query).split(' ').filter(Boolean);
  const tableRows=dayRows.filter(r=>{
    if(status==='pending'&&r.day.submitted)return false;
    if(status==='submitted'&&!r.day.submitted)return false;
    if(!tokens.length)return true;
    const h=hay(r.s);return tokens.every(t=>h.includes(t));
  });
  const selected=scoped.find(s=>s.id===selectedId)?selectedId:null;
  const sectionOptions=SECTIONS.filter(s=>grade==='all'||String(s.grade)===grade);
  const scopeLabel=(grade==='all'?'All Grades 11 and 12':'Grade '+grade)+(sectionId==='all'?' · all sections':' · '+label(SECTIONS.find(s=>s.id===sectionId)));
  const isDefault=date===TODAY&&grade==='all'&&sectionId==='all';

  function onGrade(v){
    setGrade(v);
    if(v!=='all'&&sectionId!=='all'){const s=SECTIONS.find(x=>x.id===sectionId);if(s&&String(s.grade)!==v)setSectionId('all')}
  }
  function reviewSection(id){
    setQuery('');setStatus('all');setSelectedId(id);setJump({id:id,n:Date.now()});
  }
  useEffect(()=>{
    if(!jump)return;
    const el=document.getElementById('row-btn-'+jump.id);
    if(el){
      const reduce=window.matchMedia&&window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      el.scrollIntoView({block:'center',behavior:reduce?'auto':'smooth'});
      el.focus({preventScroll:true});
    }
  },[jump]);
  function addAnnouncement(v){
    const item={id:'u-'+Date.now()+'-'+Math.random().toString(36).slice(2,7),kind:'notice',date:TODAY,title:v.title,audience:v.audience,message:v.message,createdAt:Date.now(),mine:true};
    const next=[item].concat(saved);
    setSaved(next);
    const ok=persist(next);
    setFlash(ok?{ok:true,text:'Announcement posted for '+v.audience+'. It is saved in this browser and will still be here after a refresh.'}
               :{ok:false,text:'Announcement posted for '+v.audience+', but this browser blocked saving, so it will be gone after a refresh.'});
  }
  function removeAnnouncement(id){
    const next=saved.filter(x=>x.id!==id);
    setSaved(next);persist(next);
    setFlash({ok:true,text:'Announcement removed.'});
  }
  const allItems=SEED_ITEMS.concat(saved);
  const isToday=date===TODAY;

  return html`<${React.Fragment}>
    <header className="masthead">
      <div className="wrap">
        <div className="brand">
          <img className="seal" src=${LOGO} width="54" height="54" alt="Seal of ${SCHOOL}"/>
          <div>
            <h1>${SCHOOL}</h1>
            <p>Grades 11 and 12 · School Year ${SCHOOL_YEAR} · Admin dashboard</p>
          </div>
        </div>
        <div className="datebox">
          <p className="k">Selected date</p>
          <p className="v"><time dateTime=${date}>${fmtLong(date)}</time><span className="daytag">${isToday?'Today':'Past school day'}</span></p>
        </div>
      </div>
    </header>
    <div className="toolbar">
      <div className="wrap" role="group" aria-label="Dashboard filters">
        <div className="field date">
          <label htmlFor="f-date">School day</label>
          <select id="f-date" value=${date} onChange=${e=>setDate(e.target.value)}>
            ${DATES.slice().reverse().map(d=>html`<option key=${d} value=${d}>${fmtShort(d)}${d===TODAY?' (today)':''}</option>`)}
          </select>
        </div>
        <div className="field">
          <label htmlFor="f-grade">Grade level</label>
          <select id="f-grade" value=${grade} onChange=${e=>onGrade(e.target.value)}>
            <option value="all">All grades</option><option value="11">Grade 11</option><option value="12">Grade 12</option>
          </select>
        </div>
        <div className="field">
          <label htmlFor="f-section">Section</label>
          <select id="f-section" value=${sectionId} onChange=${e=>setSectionId(e.target.value)}>
            <option value="all">All sections (${sectionOptions.length})</option>
            ${sectionOptions.map(s=>html`<option key=${s.id} value=${s.id}>${label(s)}</option>`)}
          </select>
        </div>
        ${!isDefault?html`<button type="button" className="btn reset" onClick=${()=>{setDate(TODAY);setGrade('all');setSectionId('all')}}>Reset filters</button>`:null}
      </div>
    </div>
    <main className="wrap main" id="main">
      <div className="rail">
        <${PendingPanel} rows=${pendingRows} date=${date} onReview=${reviewSection}/>
        <${WatchPanel} rows=${flagged} date=${date} onReview=${reviewSection}/>
      </div>
      <${Cards} agg=${agg} date=${date}/>
      <${SectionTable} rows=${tableRows} allCount=${dayRows.length} counts=${counts} query=${query} setQuery=${setQuery}
        status=${status} setStatus=${setStatus} selectedId=${selected} onToggle=${id=>setSelectedId(selected===id?null:id)} date=${date}/>
      <${Announcements} items=${allItems} onAdd=${addAnnouncement} onRemove=${removeAnnouncement} flash=${flash}/>
      <${TrendPanel} days=${trend} selectedDate=${date} onSelect=${setDate} scopeLabel=${scopeLabel}/>
    <//>
  <//>`;
}

ReactDOM.createRoot(document.getElementById('root')).render(html`<${App}/>`);
})();
</script>

</body></html>
