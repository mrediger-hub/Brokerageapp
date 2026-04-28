<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Vest — Investing Made Simple</title>
<meta name="description" content="A clean, fast investing app. Track your portfolio, trade stocks, manage your watchlist, and automate savings with Round-Ups.">
<meta name="theme-color" content="#050505">
 
<!-- Open Graph / Social sharing -->
<meta property="og:type" content="website">
<meta property="og:title" content="Vest — Investing Made Simple">
<meta property="og:description" content="Track your portfolio, trade stocks, and grow your money with Round-Ups. Free to use, no sign-up required.">
<meta property="og:image" content="https://via.placeholder.com/1200x630/050505/00FF41?text=VEST">
 
<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Vest — Investing Made Simple">
<meta name="twitter:description" content="Track your portfolio, trade stocks, and grow your money with Round-Ups.">
 
<style>
:root {
  --green:     #00FF41;
  --green-bg:  rgba(0,255,65,.13);
  --green-bg2: rgba(0,255,65,.07);
  --bg0:    #050505;
  --bg1:    #0d0d0d;
  --bg2:    #141414;
  --bg3:    #1e1e1e;
  --border:  rgba(0,255,65,.13);
  --border2: rgba(0,255,65,.28);
  --text:   #ffffff;
  --muted:  #4d4d4d;
  --muted2: #888888;
  --red:    #FF3B3B;
  --red-bg: rgba(255,59,59,.13);
  --sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', system-ui, sans-serif;
  --mono: 'SF Mono','Fira Code','Cascadia Code','Consolas',monospace;
  --sidebar-w: 220px;
  --topbar-h: 56px;
}
*{box-sizing:border-box;margin:0;padding:0}
html{height:100%;scroll-behavior:smooth}
body{font-family:var(--sans);background:var(--bg0);color:var(--text);font-size:14px;min-height:100%;overflow-x:hidden}
 
/* ══ LANDING PAGE ══ */
#landing {
  min-height: 100vh;
  display: flex; flex-direction: column;
}
.lp-nav {
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 40px; height: var(--topbar-h);
  background: rgba(5,5,5,.95); border-bottom: 1px solid var(--border);
  position: sticky; top: 0; z-index: 50; backdrop-filter: blur(12px);
}
.lp-logo { font-size: 20px; font-weight: 800; letter-spacing: -.5px; color: var(--text); }
.lp-logo span { color: var(--green); }
.lp-nav-links { display: flex; align-items: center; gap: 24px; }
.lp-nav-links a { color: var(--muted2); font-size: 13px; font-weight: 500; text-decoration: none; transition: color .12s; }
.lp-nav-links a:hover { color: var(--text); }
.lp-launch-btn {
  background: var(--green); color: #000; border: none;
  padding: 9px 20px; border-radius: 8px; font-size: 13px; font-weight: 700;
  cursor: pointer; font-family: var(--sans); transition: opacity .12s;
}
.lp-launch-btn:hover { opacity: .85; }
 
.lp-hero {
  flex: 1; display: flex; align-items: center; justify-content: center;
  padding: 80px 40px 60px; text-align: center; position: relative; overflow: hidden;
}
.lp-hero::before {
  content: ''; position: absolute; inset: 0;
  background: radial-gradient(ellipse 70% 50% at 50% 60%, rgba(0,255,65,.05) 0%, transparent 70%);
  pointer-events: none;
}
.lp-hero::after {
  content: ''; position: absolute; inset: 0; pointer-events: none;
  background:
    repeating-linear-gradient(0deg, transparent, transparent 39px, rgba(255,255,255,.015) 39px, rgba(255,255,255,.015) 40px),
    repeating-linear-gradient(90deg, transparent, transparent 39px, rgba(255,255,255,.015) 39px, rgba(255,255,255,.015) 40px);
}
.lp-hero-inner { position: relative; z-index: 1; max-width: 640px; margin: 0 auto; }
.lp-eyebrow {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: 11px; font-weight: 700; letter-spacing: .12em; text-transform: uppercase;
  color: var(--green); background: var(--green-bg); border: 1px solid var(--border2);
  padding: 4px 12px; border-radius: 20px; margin-bottom: 24px;
}
.lp-eyebrow::before { content: '●'; font-size: 6px; animation: blink-d 1.4s ease-in-out infinite; }
@keyframes blink-d { 0%,100%{opacity:1} 50%{opacity:.2} }
.lp-h1 {
  font-size: clamp(42px, 8vw, 80px); font-weight: 800;
  letter-spacing: -.04em; line-height: .95;
  margin-bottom: 20px; color: var(--text);
}
.lp-h1 span { color: var(--green); display: block; }
.lp-desc {
  font-size: 16px; color: var(--muted2); line-height: 1.7;
  max-width: 480px; margin: 0 auto 36px;
}
.lp-ctas { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
.btn-cta-primary {
  background: var(--green); color: #000; border: none;
  padding: 14px 32px; border-radius: 10px; font-size: 15px; font-weight: 800;
  cursor: pointer; font-family: var(--sans); transition: all .12s; letter-spacing: -.2px;
}
.btn-cta-primary:hover { opacity: .88; transform: translateY(-1px); }
.btn-cta-ghost {
  background: transparent; color: var(--text);
  border: 1px solid var(--border2);
  padding: 14px 28px; border-radius: 10px; font-size: 15px; font-weight: 600;
  cursor: pointer; font-family: var(--sans); transition: all .12s;
}
.btn-cta-ghost:hover { border-color: var(--green); color: var(--green); }
 
.lp-stats {
  display: grid; grid-template-columns: repeat(4, 1fr);
  border-top: 1px solid var(--border); background: var(--bg1);
}
.lp-stat { padding: 24px 28px; border-right: 1px solid var(--border); }
.lp-stat:last-child { border-right: none; }
.lp-stat-num { font-family: var(--mono); font-size: 28px; font-weight: 400; color: var(--text); letter-spacing: -1px; margin-bottom: 4px; }
.lp-stat-num span { color: var(--green); font-size: 16px; }
.lp-stat-lbl { font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: .1em; font-weight: 600; }
 
.lp-features {
  padding: 80px 40px;
  display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px;
  background: var(--border); border-top: 1px solid var(--border); border-bottom: 1px solid var(--border);
}
.lp-feat {
  background: var(--bg0); padding: 36px 32px;
  transition: background .15s;
}
.lp-feat:hover { background: var(--bg1); }
.lp-feat-icon {
  width: 44px; height: 44px; border-radius: 10px;
  background: var(--green-bg); border: 1px solid var(--border2);
  display: flex; align-items: center; justify-content: center;
  font-size: 20px; margin-bottom: 16px;
}
.lp-feat-title { font-size: 16px; font-weight: 700; margin-bottom: 8px; color: var(--text); }
.lp-feat-desc { font-size: 13px; color: var(--muted2); line-height: 1.65; }
 
.lp-footer {
  padding: 24px 40px;
  display: flex; align-items: center; justify-content: space-between;
  border-top: 1px solid var(--border); font-size: 12px; color: var(--muted);
}
.lp-footer strong { color: var(--green); }
.lp-disc { font-size: 11px; color: var(--muted); max-width: 500px; line-height: 1.5; }
 
/* ══ APP SHELL ══ */
#app { display: none; height: 100vh; flex-direction: column; }
#app.active { display: flex; }
 
/* Top bar (mobile + branding) */
.topbar {
  height: var(--topbar-h); flex-shrink: 0;
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 16px 0 20px;
  background: var(--bg1); border-bottom: 1px solid var(--border);
  position: relative; z-index: 40;
}
.topbar-logo { font-size: 18px; font-weight: 800; letter-spacing: -.5px; color: var(--text); }
.topbar-logo span { color: var(--green); }
.topbar-right { display: flex; align-items: center; gap: 10px; }
.topbar-cash { font-family: var(--mono); font-size: 13px; color: var(--green); display: none; }
.hamburger {
  width: 36px; height: 36px; display: none; align-items: center; justify-content: center;
  border: 1px solid var(--border2); border-radius: 8px; background: none; cursor: pointer;
  flex-direction: column; gap: 4px;
}
.hamburger span { display: block; width: 18px; height: 1.5px; background: var(--text); border-radius: 1px; transition: all .2s; }
.hamburger.open span:nth-child(1) { transform: translateY(5.5px) rotate(45deg); }
.hamburger.open span:nth-child(2) { opacity: 0; }
.hamburger.open span:nth-child(3) { transform: translateY(-5.5px) rotate(-45deg); }
.back-btn {
  display: none; align-items: center; gap: 6px;
  background: none; border: none; color: var(--muted2); cursor: pointer;
  font-size: 13px; font-family: var(--sans); padding: 4px;
}
.back-btn:hover { color: var(--green); }
 
.app-body { display: flex; flex: 1; overflow: hidden; }
 
/* Sidebar */
.sidebar {
  width: var(--sidebar-w); flex-shrink: 0;
  background: var(--bg1); border-right: 1px solid var(--border);
  display: flex; flex-direction: column;
  padding: 20px 12px; overflow-y: auto;
  transition: transform .25s ease;
}
.nav-section-label { font-size: 9px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: .14em; padding: 4px 10px 8px; }
.nav-item {
  display: flex; align-items: center; gap: 10px;
  padding: 9px 10px; border-radius: 8px; cursor: pointer;
  color: var(--muted2); font-size: 13px; font-weight: 500;
  transition: all .12s; margin-bottom: 1px;
  border: none; background: none; width: 100%; text-align: left; font-family: var(--sans);
}
.nav-item:hover { background: var(--bg3); color: var(--text); }
.nav-item.active { background: var(--green-bg); color: var(--green); border: 1px solid var(--border2); }
.nav-item svg { flex-shrink: 0; opacity: .8; }
.nav-item.active svg { opacity: 1; }
.sidebar-footer { margin-top: auto; padding: 10px; border-top: 1px solid var(--border); padding-top: 14px; }
.cash-label { font-size: 10px; color: var(--muted); margin-bottom: 3px; text-transform: uppercase; letter-spacing: .08em; }
.cash-value { font-family: var(--mono); font-size: 16px; font-weight: 500; color: var(--green); }
 
/* Market status */
.market-status { display: flex; align-items: center; gap: 7px; padding: 8px 10px; border-radius: 8px; background: var(--bg2); margin-bottom: 12px; border: 1px solid var(--border); }
.status-dot { width: 7px; height: 7px; border-radius: 50%; flex-shrink: 0; }
.status-dot.open { background: var(--green); animation: pulse-dot 2s infinite; }
.status-dot.closed { background: var(--red); }
@keyframes pulse-dot { 0%,100%{box-shadow:0 0 0 3px rgba(0,255,65,.2)} 50%{box-shadow:0 0 0 6px rgba(0,255,65,.04)} }
.status-text { font-size: 11px; font-weight: 600; }
.status-text.open { color: var(--green); }
.status-text.closed { color: var(--red); }
.status-hours { font-size: 10px; color: var(--muted); }
 
/* Main content area */
.main { flex: 1; overflow-y: auto; background: var(--bg0); }
.page { display: none; padding: 28px 32px; }
.page.active { display: block; }
h1 { font-size: 21px; font-weight: 700; letter-spacing: -.4px; margin-bottom: 4px; }
.subtitle { font-size: 13px; color: var(--muted2); margin-bottom: 24px; }
 
/* Cards */
.card { background: var(--bg1); border-radius: 12px; border: 1px solid var(--border); }
.card-body { padding: 20px; }
.row-3 { display: grid; grid-template-columns: repeat(3,1fr); gap: 12px; margin-bottom: 12px; }
 
/* Stats */
.stat-label { font-size: 10px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: .08em; margin-bottom: 6px; }
.stat-value { font-size: 26px; font-weight: 300; font-family: var(--mono); letter-spacing: -1px; color: var(--text); }
.stat-change { font-size: 11px; margin-top: 4px; display: inline-flex; align-items: center; gap: 4px; padding: 2px 8px; border-radius: 20px; font-weight: 600; }
.up { color: var(--green); }
.dn { color: var(--red); }
.up-bg { background: var(--green-bg); color: var(--green); }
.dn-bg { background: var(--red-bg); color: var(--red); }
 
/* Chart canvas */
.chart-wrap { position: relative; height: 150px; margin-top: 12px; }
canvas.minichart { display: block; width: 100%; height: 100%; }
 
/* Table */
.tbl { width: 100%; border-collapse: collapse; }
.tbl th { font-size: 10px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: .07em; padding: 0 12px 10px; text-align: left; }
.tbl th:not(:first-child) { text-align: right; }
.tbl td { padding: 11px 12px; border-top: 1px solid var(--border); font-size: 13px; color: var(--text); }
.tbl td:not(:first-child) { text-align: right; font-family: var(--mono); }
.tbl tr:hover td { background: var(--bg2); }
.sym { font-weight: 700; font-size: 14px; }
.name { font-size: 11px; color: var(--muted2); }
 
/* Trade */
.trade-wrap { display: grid; grid-template-columns: 1fr 290px; gap: 14px; align-items: start; }
.form-row { margin-bottom: 14px; }
label { display: block; font-size: 10px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: .08em; margin-bottom: 6px; }
input, select { width: 100%; padding: 10px 12px; border-radius: 8px; border: 1.5px solid var(--border2); background: var(--bg2); font-size: 14px; font-family: var(--sans); color: var(--text); outline: none; transition: border-color .12s; }
input::placeholder { color: var(--muted); }
input:focus, select:focus { border-color: var(--green); box-shadow: 0 0 0 3px var(--green-bg); }
select option { background: var(--bg2); }
.side-btns { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 14px; }
.side-btn { padding: 9px; border-radius: 8px; border: 1.5px solid var(--border2); background: var(--bg2); font-size: 13px; font-weight: 700; cursor: pointer; transition: all .12s; font-family: var(--sans); color: var(--muted2); }
.side-btn.buy-active { background: var(--green); color: #000; border-color: var(--green); }
.side-btn.sell-active { background: var(--red); color: #fff; border-color: var(--red); }
.submit-btn { width: 100%; padding: 12px; border-radius: 10px; border: none; font-size: 15px; font-weight: 800; cursor: pointer; font-family: var(--sans); transition: opacity .12s; }
.submit-btn:hover { opacity: .88; }
.submit-buy { background: var(--green); color: #000; }
.submit-sell { background: var(--red); color: #fff; }
.summary-box { background: var(--bg2); border-radius: 8px; padding: 14px; margin-bottom: 14px; border: 1px solid var(--border); }
.sum-row { display: flex; justify-content: space-between; padding: 3px 0; font-size: 13px; }
.sum-row .k { color: var(--muted2); }
.sum-row .v { font-family: var(--mono); font-weight: 500; }
.sum-divider { border: none; border-top: 1px solid var(--border); margin: 8px 0; }
.quote-price { font-size: 26px; font-family: var(--mono); font-weight: 300; letter-spacing: -1px; }
.quote-meta { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 12px; }
.qm-item .k { font-size: 11px; color: var(--muted); }
.qm-item .v { font-size: 13px; font-family: var(--mono); font-weight: 500; }
 
/* Watchlist */
.wl-row { display: flex; align-items: center; padding: 11px 18px; border-bottom: 1px solid var(--border); cursor: pointer; }
.wl-row:hover { background: var(--bg2); }
.wl-row:last-child { border-bottom: none; }
.wl-sym { font-weight: 700; width: 58px; }
.wl-name { flex: 1; font-size: 12px; color: var(--muted2); }
.wl-price { font-family: var(--mono); font-size: 13px; margin-right: 10px; }
.wl-pct { font-family: var(--mono); font-size: 12px; min-width: 54px; text-align: right; }
.icon-btn { width: 28px; height: 28px; border-radius: 6px; border: 1px solid var(--border2); background: none; cursor: pointer; font-size: 14px; color: var(--muted); margin-left: 8px; display: flex; align-items: center; justify-content: center; transition: all .1s; }
.icon-btn:hover { border-color: var(--green); color: var(--green); }
.add-row { display: flex; gap: 8px; margin-bottom: 14px; }
.add-row input { max-width: 180px; }
.add-btn { padding: 9px 16px; border-radius: 8px; border: none; background: var(--green); color: #000; font-size: 13px; font-weight: 700; cursor: pointer; font-family: var(--sans); white-space: nowrap; }
 
/* History */
.hist-row { display: flex; align-items: center; padding: 12px 18px; border-bottom: 1px solid var(--border); }
.hist-row:last-child { border-bottom: none; }
.hist-badge { font-size: 9px; font-weight: 700; padding: 3px 7px; border-radius: 5px; text-transform: uppercase; margin-right: 12px; flex-shrink: 0; }
.badge-buy { background: var(--green-bg); color: var(--green); }
.badge-sell { background: var(--red-bg); color: var(--red); }
.hist-sym { font-weight: 700; width: 52px; }
.hist-detail { flex: 1; font-size: 12px; color: var(--muted2); margin-left: 8px; }
.hist-total { font-family: var(--mono); font-size: 13px; font-weight: 500; }
.hist-date { font-size: 11px; color: var(--muted); margin-left: 12px; }
 
/* Orders */
.order-item { display: flex; align-items: center; padding: 13px 18px; border-bottom: 1px solid var(--border); }
.order-item:last-child { border-bottom: none; }
.order-side-badge { font-size: 9px; font-weight: 700; padding: 3px 7px; border-radius: 5px; text-transform: uppercase; margin-right: 12px; flex-shrink: 0; }
.order-sym { font-weight: 700; font-size: 14px; width: 52px; }
.order-detail { flex: 1; font-size: 12px; color: var(--muted2); margin-left: 8px; }
.order-status-badge { font-size: 10px; font-weight: 700; padding: 2px 8px; border-radius: 20px; flex-shrink: 0; margin-left: 10px; }
.status-filled { background: var(--green-bg); color: var(--green); }
.status-pending { background: rgba(255,187,0,.12); color: #ffbb00; }
.status-cancelled { background: var(--bg3); color: var(--muted2); }
.order-total { font-family: var(--mono); font-size: 13px; margin-left: 12px; }
.order-date { font-size: 11px; color: var(--muted); margin-left: 12px; min-width: 60px; text-align: right; }
.empty-state { padding: 40px; text-align: center; color: var(--muted); font-size: 13px; }
 
/* Movers */
.movers-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 12px; }
.mover-card { overflow: hidden; }
.mover-card-header { padding: 12px 16px 8px; border-bottom: 1px solid var(--border); }
.mover-card-title { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: .07em; color: var(--muted2); }
.mover-row { display: flex; align-items: center; padding: 10px 16px; border-bottom: 1px solid var(--border); cursor: pointer; transition: background .1s; }
.mover-row:last-child { border-bottom: none; }
.mover-row:hover { background: var(--bg2); }
.mover-sym { font-weight: 700; font-size: 13px; width: 58px; }
.mover-name { flex: 1; font-size: 11px; color: var(--muted2); }
.mover-price { font-family: var(--mono); font-size: 12px; margin-right: 10px; }
.pct-pill { display: inline-block; padding: 2px 7px; border-radius: 20px; font-size: 11px; font-weight: 700; font-family: var(--mono); }
.pct-up { background: var(--green-bg); color: var(--green); }
.pct-dn { background: var(--red-bg); color: var(--red); }
.index-row { display: grid; grid-template-columns: repeat(3,1fr); gap: 10px; margin-bottom: 12px; }
.index-tile { background: var(--bg1); border: 1px solid var(--border); border-radius: 10px; padding: 13px 14px; }
.index-tile-name { font-size: 10px; color: var(--muted); margin-bottom: 4px; font-weight: 700; text-transform: uppercase; letter-spacing: .06em; }
.index-tile-val { font-size: 18px; font-family: var(--mono); letter-spacing: -.5px; margin-bottom: 2px; }
.index-tile-ch { font-size: 11px; font-family: var(--mono); font-weight: 700; }
 
/* News */
.news-item { display: flex; gap: 14px; padding: 16px 18px; border-bottom: 1px solid var(--border); cursor: pointer; transition: background .1s; }
.news-item:last-child { border-bottom: none; }
.news-item:hover { background: var(--bg2); }
.news-thumb { width: 52px; height: 52px; border-radius: 8px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; font-size: 20px; background: var(--bg2); }
.news-body { flex: 1; min-width: 0; }
.news-meta { display: flex; align-items: center; gap: 8px; margin-bottom: 4px; flex-wrap: wrap; }
.news-source { font-size: 10px; font-weight: 700; color: var(--green); text-transform: uppercase; letter-spacing: .06em; }
.news-time { font-size: 10px; color: var(--muted); }
.news-tag { font-size: 9px; font-weight: 700; padding: 1px 6px; border-radius: 10px; background: var(--bg3); color: var(--muted2); }
.news-headline { font-size: 13px; font-weight: 700; line-height: 1.4; margin-bottom: 4px; }
.news-summary { font-size: 12px; color: var(--muted2); line-height: 1.5; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.news-filter-row { display: flex; gap: 6px; margin-bottom: 14px; flex-wrap: wrap; }
.filter-btn { padding: 5px 12px; border-radius: 20px; border: 1px solid var(--border2); background: var(--bg1); font-size: 12px; font-weight: 600; cursor: pointer; color: var(--muted2); transition: all .12s; font-family: var(--sans); }
.filter-btn:hover { border-color: var(--green); color: var(--green); }
.filter-btn.active { background: var(--green); color: #000; border-color: var(--green); font-weight: 700; }
 
/* Round-Ups */
.ru-hero { background: var(--green); border-radius: 14px; padding: 24px 22px; margin-bottom: 14px; color: #000; }
.ru-hero-label { font-size: 11px; font-weight: 700; text-transform: uppercase; letter-spacing: .1em; opacity: .6; margin-bottom: 6px; }
.ru-hero-amount { font-size: 38px; font-family: var(--mono); font-weight: 400; letter-spacing: -2px; line-height: 1; margin-bottom: 3px; }
.ru-hero-sub { font-size: 13px; opacity: .65; }
.ru-toggle-row { display: flex; align-items: center; justify-content: space-between; padding: 16px 18px; border-bottom: 1px solid var(--border); }
.ru-toggle-row:last-child { border-bottom: none; }
.ru-toggle-info { flex: 1; padding-right: 12px; }
.ru-toggle-title { font-size: 14px; font-weight: 600; color: var(--text); margin-bottom: 1px; }
.ru-toggle-sub { font-size: 11px; color: var(--muted2); }
.toggle-switch { position: relative; width: 46px; height: 26px; flex-shrink: 0; }
.toggle-switch input { opacity: 0; width: 0; height: 0; }
.toggle-track { position: absolute; inset: 0; border-radius: 26px; background: var(--bg3); border: 1px solid var(--border2); cursor: pointer; transition: background .2s; }
.toggle-track::after { content: ''; position: absolute; top: 3px; left: 3px; width: 18px; height: 18px; border-radius: 50%; background: var(--muted2); transition: transform .2s, background .2s; }
.toggle-switch input:checked + .toggle-track { background: var(--green); border-color: var(--green); }
.toggle-switch input:checked + .toggle-track::after { transform: translateX(20px); background: #000; }
.ru-stat-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 10px; margin-bottom: 14px; }
.ru-stat { background: var(--bg1); border: 1px solid var(--border); border-radius: 10px; padding: 14px; }
.ru-stat-label { font-size: 10px; color: var(--muted2); text-transform: uppercase; letter-spacing: .07em; margin-bottom: 5px; font-weight: 700; }
.ru-stat-val { font-size: 20px; font-family: var(--mono); color: var(--green); }
.ru-history-item { display: flex; align-items: center; padding: 11px 18px; border-bottom: 1px solid var(--border); }
.ru-history-item:last-child { border-bottom: none; }
.ru-hist-icon { width: 32px; height: 32px; border-radius: 50%; background: var(--green-bg); border: 1px solid var(--border2); display: flex; align-items: center; justify-content: center; font-size: 14px; margin-right: 12px; flex-shrink: 0; }
.ru-hist-info { flex: 1; }
.ru-hist-title { font-size: 13px; font-weight: 600; }
.ru-hist-sub { font-size: 11px; color: var(--muted2); margin-top: 1px; }
.ru-hist-amt { font-family: var(--mono); font-size: 13px; font-weight: 500; color: var(--green); }
.ru-hist-date { font-size: 11px; color: var(--muted); margin-left: 10px; }
.ru-stock-select { display: grid; grid-template-columns: repeat(4,1fr); gap: 8px; margin-top: 12px; }
.ru-stock-btn { padding: 9px 6px; border-radius: 8px; border: 1.5px solid var(--border2); background: var(--bg2); font-size: 12px; font-weight: 700; cursor: pointer; font-family: var(--sans); color: var(--muted2); text-align: center; transition: all .12s; }
.ru-stock-btn:hover { border-color: var(--green); color: var(--green); }
.ru-stock-btn.selected { background: var(--green-bg); border-color: var(--green); color: var(--green); }
 
/* Toast */
.toast { position: fixed; bottom: 20px; right: 20px; background: var(--bg2); border: 1px solid var(--green); color: var(--text); border-radius: 10px; padding: 12px 16px; font-size: 13px; z-index: 9999; transform: translateY(70px); opacity: 0; transition: all .25s; pointer-events: none; max-width: 280px; }
.toast.show { transform: translateY(0); opacity: 1; }
.toast-title { font-weight: 700; margin-bottom: 1px; color: var(--green); }
.toast-sub { font-size: 11px; color: var(--muted2); }
 
/* Modal */
.overlay { position: fixed; inset: 0; background: rgba(0,0,0,.75); z-index: 1000; display: none; align-items: center; justify-content: center; padding: 20px; }
.overlay.open { display: flex; }
.modal { background: var(--bg1); border: 1px solid var(--border2); border-radius: 16px; width: 100%; max-width: 360px; padding: 24px; }
.modal-title { font-size: 17px; font-weight: 700; margin-bottom: 16px; display: flex; justify-content: space-between; align-items: center; }
.close-btn { font-size: 20px; color: var(--muted); cursor: pointer; line-height: 1; border: none; background: none; padding: 2px; }
.modal-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 18px; }
.cancel-btn { padding: 11px; border-radius: 8px; border: 1.5px solid var(--border2); background: var(--bg2); font-size: 14px; font-weight: 500; cursor: pointer; font-family: var(--sans); color: var(--muted2); }
 
/* Mobile overlay for sidebar */
.sidebar-overlay { display: none; position: fixed; inset: 0; background: rgba(0,0,0,.6); z-index: 30; }
 
/* Scrollbar */
::-webkit-scrollbar { width: 4px; height: 4px; }
::-webkit-scrollbar-thumb { background: var(--bg3); border-radius: 2px; }
 
/* ══ RESPONSIVE ══ */
@media (max-width: 900px) {
  .lp-features { grid-template-columns: 1fr; padding: 40px 24px; }
  .lp-stats { grid-template-columns: 1fr 1fr; }
  .lp-stat { border-bottom: 1px solid var(--border); }
  .lp-nav { padding: 0 20px; }
  .lp-nav-links { display: none; }
  .lp-hero { padding: 60px 24px 40px; }
  .lp-footer { flex-direction: column; gap: 8px; text-align: center; padding: 20px; }
}
@media (max-width: 900px) {
  .sidebar {
    position: fixed; top: var(--topbar-h); left: 0; bottom: 0;
    z-index: 35; transform: translateX(-100%); width: 260px;
  }
  .sidebar.open { transform: translateX(0); }
  .sidebar-overlay.open { display: block; }
  .hamburger { display: flex; }
  .topbar-cash { display: block; }
  .page { padding: 20px 16px; }
  .trade-wrap { grid-template-columns: 1fr; }
  .row-3 { grid-template-columns: 1fr 1fr; }
  .movers-grid { grid-template-columns: 1fr; }
  .index-row { grid-template-columns: 1fr 1fr; }
  .ru-stock-select { grid-template-columns: repeat(4,1fr); }
}
@media (max-width: 480px) {
  .lp-h1 { font-size: 36px; }
  .lp-stats { grid-template-columns: 1fr 1fr; }
  .row-3 { grid-template-columns: 1fr; }
  .tbl th:nth-child(3), .tbl td:nth-child(3),
  .tbl th:nth-child(4), .tbl td:nth-child(4) { display: none; }
  .order-date { display: none; }
  .hist-detail { display: none; }
}
</style>
</head>
<body>
 
<!-- ══════════════════════════════════ LANDING PAGE ══ -->
<div id="landing">
  <nav class="lp-nav">
    <div class="lp-logo">Ve<span>st</span></div>
    <div class="lp-nav-links">
      <a href="#features">Features</a>
      <a href="#about">About</a>
    </div>
    <button class="lp-launch-btn" onclick="launchApp()">Open App →</button>
  </nav>
 
  <section class="lp-hero">
    <div class="lp-hero-inner">
      <div class="lp-eyebrow">Simulated Paper Trading</div>
      <h1 class="lp-h1">Invest smarter.<span>Start free.</span></h1>
      <p class="lp-desc">A clean, fast investing simulator. Trade stocks, track your portfolio, follow the news, and automate savings — all in one place. No sign-up, no fees, no risk.</p>
      <div class="lp-ctas">
        <button class="btn-cta-primary" onclick="launchApp()">Launch App — It's Free</button>
        <a href="#features"><button class="btn-cta-ghost">See Features</button></a>
      </div>
    </div>
  </section>
 
  <div class="lp-stats">
    <div class="lp-stat">
      <div class="lp-stat-num">15<span> stocks</span></div>
      <div class="lp-stat-lbl">Live simulated prices</div>
    </div>
    <div class="lp-stat">
      <div class="lp-stat-num">$25k<span> start</span></div>
      <div class="lp-stat-lbl">Paper trading balance</div>
    </div>
    <div class="lp-stat">
      <div class="lp-stat-num">8<span> tabs</span></div>
      <div class="lp-stat-lbl">Portfolio, trade, news + more</div>
    </div>
    <div class="lp-stat">
      <div class="lp-stat-num">100%<span> free</span></div>
      <div class="lp-stat-lbl">No account required</div>
    </div>
  </div>
 
  <section class="lp-features" id="features">
    <div class="lp-feat">
      <div class="lp-feat-icon">📊</div>
      <div class="lp-feat-title">Portfolio Dashboard</div>
      <div class="lp-feat-desc">Track total value, P&L, and day change in real time. Live mini-charts show 30-day performance across all your holdings.</div>
    </div>
    <div class="lp-feat">
      <div class="lp-feat-icon">⇄</div>
      <div class="lp-feat-title">Buy & Sell Trades</div>
      <div class="lp-feat-desc">Place market orders on 15 major stocks with a live quote panel. Order confirmation modal, full trade history, and order status tracking.</div>
    </div>
    <div class="lp-feat">
      <div class="lp-feat-icon">⭐</div>
      <div class="lp-feat-title">Watchlist</div>
      <div class="lp-feat-desc">Add any supported symbol to your watchlist. Prices update every 5 seconds so you never miss a move.</div>
    </div>
    <div class="lp-feat">
      <div class="lp-feat-icon">📈</div>
      <div class="lp-feat-title">Top Movers</div>
      <div class="lp-feat-desc">See today's biggest gainers and losers at a glance. Live S&P 500, NASDAQ, and DOW index tiles keep you anchored to the market.</div>
    </div>
    <div class="lp-feat">
      <div class="lp-feat-icon">📰</div>
      <div class="lp-feat-title">Market News</div>
      <div class="lp-feat-desc">Curated financial headlines across markets, tech, economy, and crypto. Filter by category to stay focused on what matters to you.</div>
    </div>
    <div class="lp-feat">
      <div class="lp-feat-icon">🔄</div>
      <div class="lp-feat-title">Round-Ups</div>
      <div class="lp-feat-desc">Toggle automatic spare-change investing. Pick your stock, set your threshold, and watch small amounts add up into a real position.</div>
    </div>
  </section>
 
  <footer class="lp-footer" id="about">
    <div>
      <strong>Vest</strong> · Built with zero dependencies · Open in any browser
    </div>
    <div class="lp-disc">
      ⚠ This is a simulated paper trading app for educational purposes only. All prices, trades, and data are fictional. Not financial advice.
    </div>
  </footer>
</div>
 
<!-- ══════════════════════════════════ APP ══ -->
<div id="app">
  <!-- Top bar -->
  <div class="topbar">
    <div style="display:flex;align-items:center;gap:10px">
      <button class="back-btn" id="backBtn" onclick="showLanding()">← Back</button>
      <div class="topbar-logo">Ve<span>st</span></div>
    </div>
    <div class="topbar-right">
      <div class="topbar-cash" id="topbarCash">$25,000.00</div>
      <button class="hamburger" id="hamburger" onclick="toggleSidebar()" aria-label="Menu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
 
  <div class="app-body">
    <!-- Sidebar overlay (mobile) -->
    <div class="sidebar-overlay" id="sidebarOverlay" onclick="closeSidebar()"></div>
 
    <!-- Sidebar -->
    <aside class="sidebar" id="sidebar">
      <div class="nav-section-label">Investing</div>
      <button class="nav-item active" onclick="go('portfolio',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><rect x="1" y="8" width="3" height="7" rx="1" fill="currentColor"/><rect x="6" y="5" width="3" height="10" rx="1" fill="currentColor"/><rect x="11" y="1" width="3" height="14" rx="1" fill="currentColor"/></svg>Portfolio
      </button>
      <button class="nav-item" onclick="go('trade',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><path d="M3 8h10M10 5l3 3-3 3M6 11L3 8l3-3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>Trade
      </button>
      <button class="nav-item" onclick="go('watchlist',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><path d="M8 2l1.8 3.6L14 6.4l-3 2.9.7 4.1L8 11.4l-3.7 2 .7-4.1-3-2.9 4.2-.8L8 2z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/></svg>Watchlist
      </button>
      <div class="nav-section-label" style="margin-top:8px">Market</div>
      <button class="nav-item" onclick="go('movers',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><path d="M2 12l4-4 3 3 5-6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M11 5h3v3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>Top Movers
      </button>
      <button class="nav-item" onclick="go('news',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><rect x="2" y="3" width="12" height="10" rx="2" stroke="currentColor" stroke-width="1.5"/><path d="M5 7h6M5 10h4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>News
      </button>
      <div class="nav-section-label" style="margin-top:8px">Account</div>
      <button class="nav-item" onclick="go('history',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><circle cx="8" cy="8" r="6" stroke="currentColor" stroke-width="1.5"/><path d="M8 5v3.5l2.5 1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>History
      </button>
      <button class="nav-item" onclick="go('orders',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><rect x="2" y="2" width="12" height="12" rx="2" stroke="currentColor" stroke-width="1.5"/><path d="M5 8h6M5 5.5h6M5 10.5h4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>Orders
      </button>
      <button class="nav-item" onclick="go('roundups',this)">
        <svg width="15" height="15" viewBox="0 0 16 16" fill="none"><circle cx="8" cy="8" r="6" stroke="currentColor" stroke-width="1.5"/><path d="M5.5 8.5A2.5 2.5 0 0 0 8 11a2.5 2.5 0 0 0 0-5 2.5 2.5 0 0 1 0-5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M8 4v1M8 11v1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>Round-Ups
      </button>
 
      <div class="sidebar-footer">
        <div class="market-status">
          <div class="status-dot" id="statusDot"></div>
          <div>
            <div class="status-text" id="statusText"></div>
            <div class="status-hours" id="statusHours"></div>
          </div>
        </div>
        <div class="cash-label">Cash balance</div>
        <div class="cash-value" id="cashVal">$25,000.00</div>
      </div>
    </aside>
 
    <!-- Main -->
    <main class="main">
 
      <!-- PORTFOLIO -->
      <div class="page active" id="pg-portfolio">
        <h1>Portfolio</h1><p class="subtitle">Your holdings and performance</p>
        <div class="row-3">
          <div class="card card-body"><div class="stat-label">Total Value</div><div class="stat-value" id="totalVal">—</div><div id="dayChange" class="stat-change up-bg">—</div></div>
          <div class="card card-body"><div class="stat-label">Invested</div><div class="stat-value" id="investedVal">—</div></div>
          <div class="card card-body"><div class="stat-label">Total P&L</div><div class="stat-value" id="totalPL">—</div></div>
        </div>
        <div class="card card-body" style="margin-bottom:12px">
          <div class="stat-label">Performance (30d)</div>
          <div class="chart-wrap"><canvas id="portChart" class="minichart" role="img" aria-label="Portfolio performance chart"></canvas></div>
        </div>
        <div class="card">
          <div style="padding:14px 18px 0"><div class="stat-label">Holdings</div></div>
          <table class="tbl"><thead><tr><th style="padding-left:18px">Stock</th><th>Shares</th><th>Price</th><th>Value</th><th>P&L</th><th></th></tr></thead>
          <tbody id="holdingsTbody"></tbody></table>
        </div>
      </div>
 
      <!-- TRADE -->
      <div class="page" id="pg-trade">
        <h1>Trade</h1><p class="subtitle">Buy and sell stocks</p>
        <div class="trade-wrap">
          <div class="card card-body">
            <div class="side-btns">
              <button class="side-btn buy-active" id="buyBtn" onclick="setSide('buy')">Buy</button>
              <button class="side-btn" id="sellBtn" onclick="setSide('sell')">Sell</button>
            </div>
            <div class="form-row"><label>Symbol</label><input id="tSym" placeholder="e.g. AAPL" oninput="this.value=this.value.toUpperCase();refreshQuote()"/></div>
            <div class="form-row"><label>Shares</label><input id="tQty" type="number" min="1" placeholder="0" oninput="refreshSummary()"/></div>
            <div class="summary-box">
              <div class="sum-row"><span class="k">Symbol</span><span class="v" id="s-sym">—</span></div>
              <div class="sum-row"><span class="k">Price</span><span class="v" id="s-price">—</span></div>
              <div class="sum-row"><span class="k">Shares</span><span class="v" id="s-qty">—</span></div>
              <hr class="sum-divider">
              <div class="sum-row"><span class="k" style="font-weight:700;color:var(--text)">Total</span><span class="v" id="s-total" style="font-size:15px">—</span></div>
            </div>
            <button class="submit-btn submit-buy" id="submitBtn" onclick="openConfirm()">Place Buy Order</button>
          </div>
          <div style="display:flex;flex-direction:column;gap:12px">
            <div class="card card-body">
              <div class="stat-label" id="q-sym-label">Select a stock</div>
              <div class="quote-price" id="q-price">—</div>
              <div id="q-change" class="stat-change" style="margin-top:4px">—</div>
              <div class="chart-wrap" style="height:110px;margin-top:10px"><canvas id="qChart" class="minichart" role="img" aria-label="Stock price chart"></canvas></div>
              <div class="quote-meta" id="quoteMeta"></div>
            </div>
            <div class="card card-body">
              <div class="stat-label">Your Position</div>
              <div id="posDetail" style="font-size:13px;color:var(--muted2)">No position held.</div>
            </div>
          </div>
        </div>
      </div>
 
      <!-- WATCHLIST -->
      <div class="page" id="pg-watchlist">
        <h1>Watchlist</h1><p class="subtitle">Stocks you're following</p>
        <div class="add-row">
          <input id="wlInput" placeholder="Add symbol..." oninput="this.value=this.value.toUpperCase()" onkeydown="if(event.key==='Enter')addWL()"/>
          <button class="add-btn" onclick="addWL()">+ Add</button>
        </div>
        <div class="card" id="wlList"></div>
      </div>
 
      <!-- MOVERS -->
      <div class="page" id="pg-movers">
        <h1>Top Movers</h1><p class="subtitle">Today's biggest gainers and losers</p>
        <div class="index-row" id="indexTiles"></div>
        <div class="movers-grid">
          <div class="card mover-card"><div class="mover-card-header"><span class="mover-card-title">🟢 Top Gainers</span></div><div id="gainersBody"></div></div>
          <div class="card mover-card"><div class="mover-card-header"><span class="mover-card-title">🔴 Top Losers</span></div><div id="losersBody"></div></div>
        </div>
        <div class="card mover-card"><div class="mover-card-header"><span class="mover-card-title">All Stocks</span></div><div id="allMoversBody"></div></div>
      </div>
 
      <!-- NEWS -->
      <div class="page" id="pg-news">
        <h1>Market News</h1><p class="subtitle">Latest financial headlines</p>
        <div class="news-filter-row">
          <button class="filter-btn active" onclick="filterNews('all',this)">All</button>
          <button class="filter-btn" onclick="filterNews('markets',this)">Markets</button>
          <button class="filter-btn" onclick="filterNews('tech',this)">Tech</button>
          <button class="filter-btn" onclick="filterNews('economy',this)">Economy</button>
          <button class="filter-btn" onclick="filterNews('crypto',this)">Crypto</button>
        </div>
        <div class="card" id="newsList"></div>
      </div>
 
      <!-- HISTORY -->
      <div class="page" id="pg-history">
        <h1>History</h1><p class="subtitle">Your past transactions</p>
        <div class="card" id="histList"></div>
      </div>
 
      <!-- ORDERS -->
      <div class="page" id="pg-orders">
        <h1>Orders</h1><p class="subtitle">Status of your placed orders</p>
        <div class="card" id="ordersList"></div>
      </div>
 
      <!-- ROUND-UPS -->
      <div class="page" id="pg-roundups">
        <h1>Round-Ups</h1><p class="subtitle">Automatically invest your spare change</p>
        <div class="ru-hero"><div class="ru-hero-label">Total invested via Round-Ups</div><div class="ru-hero-amount" id="ruTotalDisplay">$0.00</div><div class="ru-hero-sub" id="ruHeroSub">Round-Ups are off</div></div>
        <div class="ru-stat-grid">
          <div class="ru-stat"><div class="ru-stat-label">This Month</div><div class="ru-stat-val" id="ruMonthAmt">$0.00</div></div>
          <div class="ru-stat"><div class="ru-stat-label">Transactions</div><div class="ru-stat-val" id="ruTxCount">0</div></div>
          <div class="ru-stat"><div class="ru-stat-label">Avg per tx</div><div class="ru-stat-val" id="ruAvgAmt">$0.00</div></div>
        </div>
        <div class="card" style="margin-bottom:12px">
          <div class="ru-toggle-row"><div class="ru-toggle-info"><div class="ru-toggle-title">Round-Ups</div><div class="ru-toggle-sub">Round every purchase up to the nearest dollar and invest the change</div></div><label class="toggle-switch"><input type="checkbox" id="ruMasterToggle" onchange="toggleRoundUp()"/><span class="toggle-track"></span></label></div>
          <div class="ru-toggle-row"><div class="ru-toggle-info"><div class="ru-toggle-title">Boost 2×</div><div class="ru-toggle-sub">Double your spare change automatically</div></div><label class="toggle-switch"><input type="checkbox" id="ruBoostToggle" onchange="updateRuDisplay()"/><span class="toggle-track"></span></label></div>
          <div class="ru-toggle-row"><div class="ru-toggle-info"><div class="ru-toggle-title">Instant invest</div><div class="ru-toggle-sub">Same-day investing instead of weekly</div></div><label class="toggle-switch"><input type="checkbox" id="ruInstantToggle" checked/><span class="toggle-track"></span></label></div>
          <div class="ru-toggle-row"><div class="ru-toggle-info"><div class="ru-toggle-title">Notifications</div><div class="ru-toggle-sub">Alert when Round-Ups invest</div></div><label class="toggle-switch"><input type="checkbox" id="ruNotifToggle" checked/><span class="toggle-track"></span></label></div>
        </div>
        <div class="card" style="margin-bottom:12px">
          <div style="padding:14px 18px 8px"><div class="stat-label">Invest into</div><div class="ru-stock-select" id="ruStockSelect"></div></div>
          <div style="padding:0 18px 14px;margin-top:8px">
            <div class="stat-label" style="margin-bottom:8px">Minimum threshold</div>
            <div style="display:flex;gap:8px;flex-wrap:wrap" id="ruThresholdBtns">
              <button class="ru-stock-btn selected" style="padding:7px 14px" onclick="setThreshold(1,this)">$1</button>
              <button class="ru-stock-btn" style="padding:7px 14px" onclick="setThreshold(5,this)">$5</button>
              <button class="ru-stock-btn" style="padding:7px 14px" onclick="setThreshold(10,this)">$10</button>
              <button class="ru-stock-btn" style="padding:7px 14px" onclick="setThreshold(25,this)">$25</button>
            </div>
          </div>
        </div>
        <div class="card"><div style="padding:12px 18px 0"><div class="stat-label">Recent Round-Ups</div></div><div id="ruHistory"></div></div>
      </div>
 
    </main>
  </div>
</div>
 
<!-- TOAST -->
<div class="toast" id="toast"><div class="toast-title" id="tTitle"></div><div class="toast-sub" id="tSub"></div></div>
 
<!-- MODAL -->
<div class="overlay" id="overlay">
  <div class="modal">
    <div class="modal-title">Confirm Order<button class="close-btn" onclick="closeModal()">×</button></div>
    <div id="modalBody"></div>
    <div class="modal-actions">
      <button class="cancel-btn" onclick="closeModal()">Cancel</button>
      <button class="submit-btn" id="modalOkBtn" onclick="execOrder()" style="margin:0">Confirm</button>
    </div>
  </div>
</div>
 
<script>
// ══ LANDING / APP TOGGLE ══
function launchApp() {
  document.getElementById('landing').style.display = 'none';
  document.getElementById('app').classList.add('active');
  document.getElementById('backBtn').style.display = 'flex';
  renderPortfolio();
  updateMarketStatus();
}
function showLanding() {
  document.getElementById('app').classList.remove('active');
  document.getElementById('landing').style.display = 'flex';
  closeSidebar();
}
 
// ══ SIDEBAR (MOBILE) ══
function toggleSidebar() {
  const sb = document.getElementById('sidebar');
  const ov = document.getElementById('sidebarOverlay');
  const hb = document.getElementById('hamburger');
  sb.classList.toggle('open');
  ov.classList.toggle('open');
  hb.classList.toggle('open');
}
function closeSidebar() {
  document.getElementById('sidebar').classList.remove('open');
  document.getElementById('sidebarOverlay').classList.remove('open');
  document.getElementById('hamburger').classList.remove('open');
}
 
// ══ MINI CHART ENGINE ══
function drawChart(canvasId, data, color, filled) {
  const canvas = document.getElementById(canvasId);
  if (!canvas) return;
  const dpr = window.devicePixelRatio || 1;
  const W = canvas.offsetWidth || canvas.parentElement.offsetWidth;
  const H = canvas.offsetHeight || canvas.parentElement.offsetHeight;
  if (!W || !H) return;
  canvas.width = W * dpr; canvas.height = H * dpr;
  const ctx = canvas.getContext('2d'); ctx.scale(dpr, dpr);
  if (!data || data.length < 2) return;
  const mn = Math.min(...data) * .998, mx = Math.max(...data) * 1.002, rng = mx - mn || 1;
  const pad = 2;
  const xs = data.map((_,i) => pad + (i/(data.length-1))*(W-pad*2));
  const ys = data.map(v => H - pad - ((v-mn)/rng)*(H-pad*2));
  if (filled) {
    const grad = ctx.createLinearGradient(0,0,0,H);
    grad.addColorStop(0, color+'33'); grad.addColorStop(1, color+'00');
    ctx.beginPath(); ctx.moveTo(xs[0],H);
    xs.forEach((x,i) => ctx.lineTo(x,ys[i]));
    ctx.lineTo(xs[xs.length-1],H); ctx.closePath();
    ctx.fillStyle = grad; ctx.fill();
  }
  ctx.beginPath(); ctx.moveTo(xs[0],ys[0]);
  for (let i=1;i<xs.length;i++) {
    const cpx = (xs[i-1]+xs[i])/2;
    ctx.bezierCurveTo(cpx,ys[i-1],cpx,ys[i],xs[i],ys[i]);
  }
  ctx.strokeStyle = color; ctx.lineWidth = 2; ctx.stroke();
}
 
// ══ STOCK DATA ══
const S = {
  AAPL:{n:'Apple',p:189.30,pc:186.80}, MSFT:{n:'Microsoft',p:415.20,pc:410.50},
  GOOGL:{n:'Alphabet',p:175.80,pc:173.40}, NVDA:{n:'NVIDIA',p:875.40,pc:862.10},
  AMZN:{n:'Amazon',p:196.60,pc:193.80}, META:{n:'Meta',p:508.90,pc:503.10},
  TSLA:{n:'Tesla',p:178.20,pc:172.50}, JPM:{n:'JPMorgan',p:214.50,pc:211.90},
  V:{n:'Visa',p:276.40,pc:273.80}, JNJ:{n:'J&J',p:152.30,pc:150.80},
  NFLX:{n:'Netflix',p:628.50,pc:621.40}, AMD:{n:'AMD',p:162.80,pc:159.20},
  DIS:{n:'Disney',p:101.20,pc:99.80}, UBER:{n:'Uber',p:79.30,pc:77.80},
  COIN:{n:'Coinbase',p:218.40,pc:211.50},
};
const delta = {};
Object.keys(S).forEach(s => delta[s] = (Math.random()-.48)*.6);
const px = s => +(S[s].p+delta[s]).toFixed(2);
const pct = s => +((px(s)-S[s].pc)/S[s].pc*100).toFixed(2);
const hist = {};
Object.keys(S).forEach(s => {
  let v=S[s].p*(.9+Math.random()*.08); const arr=[];
  for(let i=0;i<30;i++){v+=(Math.random()-.48)*v*.012;arr.push(+v.toFixed(2));}
  arr[29]=px(s); hist[s]=arr;
});
 
// ══ STATE ══
let cash=25000;
let holdings={AAPL:{shares:10,avg:175.40},MSFT:{shares:5,avg:390.20},NVDA:{shares:3,avg:820.00}};
let watchlist=['GOOGL','TSLA','META','AMZN','NFLX'];
let txHistory=[
  {side:'buy',sym:'AAPL',shares:10,price:175.40,total:1754.00,date:'Apr 15'},
  {side:'buy',sym:'MSFT',shares:5,price:390.20,total:1951.00,date:'Apr 10'},
  {side:'buy',sym:'NVDA',shares:3,price:820.00,total:2460.00,date:'Apr 5'},
];
let orders=[
  {id:'ORD-001',side:'buy',sym:'AAPL',shares:10,price:175.40,total:1754.00,status:'filled',date:'Apr 15, 9:32am'},
  {id:'ORD-002',side:'buy',sym:'MSFT',shares:5,price:390.20,total:1951.00,status:'filled',date:'Apr 10, 10:05am'},
  {id:'ORD-003',side:'buy',sym:'NVDA',shares:3,price:820.00,total:2460.00,status:'filled',date:'Apr 5, 2:18pm'},
];
let side='buy', pending=null;
const $f = n => '$'+Math.abs(n).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
 
// ══ NAV ══
function go(page, el) {
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('pg-'+page).classList.add('active');
  el.classList.add('active');
  closeSidebar();
  if(page==='portfolio') renderPortfolio();
  if(page==='watchlist') renderWatchlist();
  if(page==='history') renderHistory();
  if(page==='orders') renderOrders();
  if(page==='movers') renderMovers();
  if(page==='news') renderNews();
  if(page==='roundups') renderRoundUps();
}
 
// ══ PORTFOLIO ══
function renderPortfolio() {
  let invested=0,mktVal=0,dayChg=0;
  Object.entries(holdings).forEach(([s,h])=>{
    invested+=h.avg*h.shares; mktVal+=px(s)*h.shares; dayChg+=(px(s)-S[s].pc)*h.shares;
  });
  const total=cash+mktVal, pl=mktVal-invested, sign=v=>v>=0?'+':'';
  document.getElementById('totalVal').textContent=$f(total);
  document.getElementById('investedVal').textContent=$f(invested);
  document.getElementById('totalPL').textContent=(pl>=0?'+':'')+$f(pl);
  document.getElementById('totalPL').className='stat-value '+(pl>=0?'up':'dn');
  const dEl=document.getElementById('dayChange');
  dEl.textContent=sign(dayChg)+$f(dayChg)+' today';
  dEl.className='stat-change '+(dayChg>=0?'up-bg':'dn-bg');
  updateCash();
 
  const tb=document.getElementById('holdingsTbody');
  tb.innerHTML=Object.entries(holdings).map(([s,h])=>{
    const p=px(s),val=p*h.shares,gain=(p-h.avg)*h.shares,gpct=((p-h.avg)/h.avg*100).toFixed(1);
    return `<tr><td style="padding-left:18px"><div class="sym">${s}</div><div class="name">${S[s].n}</div></td><td>${h.shares}</td><td>${$f(p)}</td><td>${$f(val)}</td><td class="${gain>=0?'up':'dn'}">${sign(gain)}${$f(gain)}<br><span style="font-size:10px">${sign(+gpct)}${gpct}%</span></td><td><button style="padding:5px 9px;border-radius:6px;border:1px solid rgba(0,255,65,.3);background:rgba(0,255,65,.1);color:#00FF41;font-size:11px;font-weight:700;cursor:pointer;font-family:inherit" onclick="tradeSym('${s}')">Trade</button></td></tr>`;
  }).join('');
 
  const ph=[]; let v=total*.88;
  for(let i=0;i<30;i++){v+=(Math.random()-.45)*v*.013;ph.push(+v.toFixed(2));}
  ph[29]=total;
  setTimeout(()=>drawChart('portChart',ph,ph[29]>=ph[0]?'#00FF41':'#FF3B3B',true),10);
}
 
// ══ TRADE ══
function setSide(s) {
  side=s;
  document.getElementById('buyBtn').className='side-btn'+(s==='buy'?' buy-active':'');
  document.getElementById('sellBtn').className='side-btn'+(s==='sell'?' sell-active':'');
  document.getElementById('submitBtn').className='submit-btn '+(s==='buy'?'submit-buy':'submit-sell');
  document.getElementById('submitBtn').textContent=s==='buy'?'Place Buy Order':'Place Sell Order';
  refreshSummary();
}
function refreshQuote() {
  const sym=document.getElementById('tSym').value;
  if(!S[sym]){
    document.getElementById('q-sym-label').textContent=sym||'Select a stock';
    ['q-price','q-change'].forEach(id=>document.getElementById(id).textContent='—');
    document.getElementById('quoteMeta').innerHTML='';
    document.getElementById('posDetail').textContent='No position held.';
    refreshSummary(); return;
  }
  const p=px(sym),ch=pct(sym),isUp=ch>=0;
  document.getElementById('q-sym-label').textContent=sym+' · '+S[sym].n;
  document.getElementById('q-price').textContent=$f(p);
  const cEl=document.getElementById('q-change');
  cEl.textContent=(isUp?'+':'')+ch+'%'; cEl.className='stat-change '+(isUp?'up-bg':'dn-bg');
  document.getElementById('quoteMeta').innerHTML=`<div class="qm-item"><div class="k">Prev Close</div><div class="v">${$f(S[sym].pc)}</div></div><div class="qm-item"><div class="k">Change</div><div class="v ${isUp?'up':'dn'}">${isUp?'+':''}${$f(p-S[sym].pc)}</div></div>`;
  const h=hist[sym]; setTimeout(()=>drawChart('qChart',h,h[29]>=h[0]?'#00FF41':'#FF3B3B',true),10);
  const pos=holdings[sym];
  document.getElementById('posDetail').innerHTML=pos
    ? `<div style="display:grid;grid-template-columns:1fr 1fr;gap:8px"><div><div style="font-size:10px;color:var(--muted2)">Shares</div><div style="font-family:var(--mono)">${pos.shares}</div></div><div><div style="font-size:10px;color:var(--muted2)">Avg Cost</div><div style="font-family:var(--mono)">${$f(pos.avg)}</div></div><div><div style="font-size:10px;color:var(--muted2)">Value</div><div style="font-family:var(--mono)">${$f(p*pos.shares)}</div></div><div><div style="font-size:10px;color:var(--muted2)">P&L</div><div style="font-family:var(--mono)" class="${(p-pos.avg)*pos.shares>=0?'up':'dn'}">${(p-pos.avg)*pos.shares>=0?'+':''}${$f((p-pos.avg)*pos.shares)}</div></div></div>`
    : 'No position held.';
  refreshSummary();
}
function refreshSummary() {
  const sym=document.getElementById('tSym').value, qty=parseInt(document.getElementById('tQty').value)||0, p=S[sym]?px(sym):0;
  document.getElementById('s-sym').textContent=sym||'—';
  document.getElementById('s-price').textContent=p?$f(p):'—';
  document.getElementById('s-qty').textContent=qty?qty+' shares':'—';
  document.getElementById('s-total').textContent=(p&&qty)?$f(p*qty):'—';
}
function openConfirm() {
  const sym=document.getElementById('tSym').value, qty=parseInt(document.getElementById('tQty').value);
  if(!S[sym]){toast('Unknown symbol',sym+' not found.');return;}
  if(!qty||qty<1){toast('Enter shares','Add at least 1 share.');return;}
  const p=px(sym),total=p*qty;
  if(side==='buy'&&total>cash){toast('Not enough cash',`Need ${$f(total)}, have ${$f(cash)}.`);return;}
  if(side==='sell'){const pos=holdings[sym];if(!pos||pos.shares<qty){toast('Not enough shares',`You have ${pos?.shares||0} shares.`);return;}}
  pending={sym,qty,price:p,total,side};
  document.getElementById('modalBody').innerHTML=`<div class="summary-box"><div class="sum-row"><span class="k">Action</span><span class="v" style="color:${side==='buy'?'var(--green)':'var(--red)'};font-weight:700">${side.toUpperCase()} ${sym}</span></div><div class="sum-row"><span class="k">Shares</span><span class="v">${qty}</span></div><div class="sum-row"><span class="k">Price</span><span class="v">${$f(p)}</span></div><hr class="sum-divider"><div class="sum-row"><span class="k" style="font-weight:700;color:var(--text)">Total</span><span class="v" style="font-size:15px">${$f(total)}</span></div></div>`;
  const ok=document.getElementById('modalOkBtn');
  ok.className='submit-btn '+(side==='buy'?'submit-buy':'submit-sell');
  ok.textContent=side==='buy'?'Confirm Buy':'Confirm Sell';
  document.getElementById('overlay').classList.add('open');
}
function execOrder() {
  if(!pending)return;
  const{sym,qty,price,total,side:s}=pending;
  const now=new Date();
  const dateStr=now.toLocaleDateString('en-US',{month:'short',day:'numeric'})+', '+now.toLocaleTimeString('en-US',{hour:'numeric',minute:'2-digit'});
  const orderId='ORD-'+String(orders.length+1).padStart(3,'0');
  if(s==='buy'){
    cash-=total;
    if(holdings[sym]){const h=holdings[sym];holdings[sym]={shares:h.shares+qty,avg:+((h.avg*h.shares+price*qty)/(h.shares+qty)).toFixed(4)};}
    else holdings[sym]={shares:qty,avg:price};
    toast('Order placed',`Bought ${qty} × ${sym} @ ${$f(price)}`);
  } else {
    const pl=(price-holdings[sym].avg)*qty; cash+=total;
    if(holdings[sym].shares===qty)delete holdings[sym]; else holdings[sym].shares-=qty;
    toast('Order placed',`Sold ${qty} × ${sym} @ ${$f(price)}`);
    txHistory.unshift({side:'sell',sym,shares:qty,price,total,date:'Today',pl});
  }
  orders.unshift({id:orderId,side:s,sym,shares:qty,price,total,status:'filled',date:dateStr});
  txHistory.unshift({side:s,sym,shares:qty,price,total,date:'Today'});
  closeModal(); updateCash(); refreshQuote(); pending=null;
}
function closeModal(){document.getElementById('overlay').classList.remove('open');}
function tradeSym(sym){
  go('trade',document.querySelectorAll('.nav-item')[1]);
  document.getElementById('tSym').value=sym; refreshQuote();
}
 
// ══ WATCHLIST ══
function renderWatchlist() {
  const el=document.getElementById('wlList');
  if(!watchlist.length){el.innerHTML='<div class="empty-state">Add symbols to track them here.</div>';return;}
  el.innerHTML=watchlist.map(sym=>{
    if(!S[sym])return'';
    const p=px(sym),ch=pct(sym),up=ch>=0;
    return `<div class="wl-row" onclick="tradeSym('${sym}')"><div class="wl-sym">${sym}</div><div class="wl-name">${S[sym].n}</div><div class="wl-price">${$f(p)}</div><div class="wl-pct ${up?'up':'dn'}">${up?'+':''}${ch}%</div><button class="icon-btn" onclick="event.stopPropagation();removeWL('${sym}')">×</button></div>`;
  }).join('');
}
function addWL(){
  const sym=document.getElementById('wlInput').value.toUpperCase().trim();
  if(!sym)return;
  if(!S[sym]){toast('Unknown symbol',sym+' not found.');return;}
  if(watchlist.includes(sym)){toast('Already watching',sym+' is already added.');return;}
  watchlist.push(sym); document.getElementById('wlInput').value='';
  renderWatchlist(); toast('Added',sym+' added to watchlist.');
}
function removeWL(sym){watchlist=watchlist.filter(s=>s!==sym);renderWatchlist();}
 
// ══ HISTORY ══
function renderHistory(){
  document.getElementById('histList').innerHTML=txHistory.map(t=>`<div class="hist-row"><div class="hist-badge ${t.side==='buy'?'badge-buy':'badge-sell'}">${t.side}</div><div class="hist-sym">${t.sym}</div><div class="hist-detail">${t.shares} shares @ ${$f(t.price)}</div><div class="hist-total">${$f(t.total)}</div>${t.pl!=null?`<div class="hist-date ${t.pl>=0?'up':'dn'}">${t.pl>=0?'+':''}${$f(t.pl)}</div>`:''}<div class="hist-date">${t.date}</div></div>`).join('');
}
 
// ══ ORDERS ══
function renderOrders(){
  const el=document.getElementById('ordersList');
  if(!orders.length){el.innerHTML='<div class="empty-state">No orders yet.</div>';return;}
  el.innerHTML=orders.map(o=>`<div class="order-item"><div class="order-side-badge ${o.side==='buy'?'badge-buy':'badge-sell'}">${o.side}</div><div class="order-sym">${o.sym}</div><div class="order-detail">${o.shares} shares · ${o.id}</div><div class="order-total">${$f(o.total)}</div><div class="order-status-badge status-${o.status}">${o.status.charAt(0).toUpperCase()+o.status.slice(1)}</div><div class="order-date">${o.date}</div></div>`).join('');
}
 
// ══ MOVERS ══
const INDICES=[{name:'S&P 500',val:'5,218.19',ch:'+0.82%',up:true},{name:'NASDAQ',val:'16,442.20',ch:'+1.14%',up:true},{name:'DOW',val:'38,905.66',ch:'+0.31%',up:true}];
function renderMovers(){
  document.getElementById('indexTiles').innerHTML=INDICES.map(i=>`<div class="index-tile"><div class="index-tile-name">${i.name}</div><div class="index-tile-val">${i.val}</div><div class="index-tile-ch ${i.up?'up':'dn'}">${i.ch}</div></div>`).join('');
  const ranked=Object.keys(S).map(s=>({s,p:px(s),ch:pct(s)})).sort((a,b)=>b.ch-a.ch);
  const row=m=>`<div class="mover-row" onclick="tradeSym('${m.s}')"><div class="mover-sym">${m.s}</div><div class="mover-name">${S[m.s].n}</div><div class="mover-price">${$f(m.p)}</div><span class="pct-pill ${m.ch>=0?'pct-up':'pct-dn'}">${m.ch>=0?'+':''}${m.ch}%</span></div>`;
  document.getElementById('gainersBody').innerHTML=ranked.slice(0,6).map(row).join('');
  document.getElementById('losersBody').innerHTML=ranked.slice(-6).reverse().map(row).join('');
  document.getElementById('allMoversBody').innerHTML=ranked.map(row).join('');
}
 
// ══ NEWS ══
const NEWS=[
  {cat:'markets',emoji:'📈',source:'Reuters',time:'2m ago',tag:'Markets',headline:'S&P 500 hits fresh highs as tech earnings beat expectations',summary:'The benchmark index climbed 0.8% in early trading after stronger-than-expected quarterly results from major technology companies lifted sentiment across Wall Street.'},
  {cat:'tech',emoji:'💻',source:'Bloomberg',time:'14m ago',tag:'Tech',headline:'NVIDIA posts record revenue on surging AI chip demand',summary:'NVIDIA reported quarterly revenue of $26B, up 122% year-over-year, driven by insatiable demand for its H100 and Blackwell GPU accelerators from cloud providers and AI startups.'},
  {cat:'economy',emoji:'🏦',source:'WSJ',time:'28m ago',tag:'Economy',headline:'Fed signals rate cut timeline may shift to late 2025',summary:'Federal Reserve officials indicated in meeting minutes that persistent inflation may push the first rate cut to Q4 2025, disappointing investors who had priced in an earlier pivot.'},
  {cat:'markets',emoji:'🛢️',source:'FT',time:'45m ago',tag:'Commodities',headline:'Oil slides 2% as OPEC+ signals potential output increase',summary:'Crude oil futures fell to $78 per barrel after OPEC+ sources said the group is considering raising production quotas at its next meeting in June.'},
  {cat:'tech',emoji:'🍎',source:'CNBC',time:'1h ago',tag:'Tech',headline:'Apple Vision Pro sales disappoint; company eyes new markets',summary:'Apple sold fewer than 500,000 Vision Pro headsets since launch, according to analyst estimates, prompting the company to explore lower-cost AR options and enterprise partnerships.'},
  {cat:'crypto',emoji:'₿',source:'CoinDesk',time:'1h ago',tag:'Crypto',headline:'Bitcoin consolidates around $65,000 ahead of ETF inflows data',summary:'Bitcoin traded in a tight range near $65,000 as markets awaited fresh data on spot ETF net inflows, with analysts watching for signs of continued institutional accumulation.'},
  {cat:'economy',emoji:'📊',source:'Reuters',time:'2h ago',tag:'Economy',headline:'U.S. jobless claims fall to 3-week low, labor market stays firm',summary:'Initial unemployment claims dropped to 212,000 last week, below the 220,000 forecast, underscoring the resilience of the labor market despite elevated interest rates.'},
  {cat:'markets',emoji:'🏠',source:'Bloomberg',time:'2h ago',tag:'Real Estate',headline:'Housing starts rebound 5.7% in March as mortgage rates stabilize',summary:'New residential construction rose more than expected last month, signaling homebuilders are cautiously optimistic that demand will recover.'},
  {cat:'tech',emoji:'🤖',source:'The Verge',time:'3h ago',tag:'AI',headline:'Meta unveils Llama 4 with multimodal capabilities and lower cost',summary:'Meta released its latest open-source AI model family with support for images, audio, and video inputs, positioning it as a direct competitor to GPT-4o and Google Gemini Ultra.'},
  {cat:'crypto',emoji:'🔷',source:'Bloomberg',time:'3h ago',tag:'Crypto',headline:'Ethereum ETF approval odds rise as SEC review deadline approaches',summary:'Prediction markets now price an 80% probability of spot Ethereum ETF approval by May, following filings that mirror successful Bitcoin ETF applications.'},
  {cat:'economy',emoji:'🏭',source:'WSJ',time:'5h ago',tag:'Manufacturing',headline:'U.S. manufacturing PMI edges up to 50.3, back in expansion territory',summary:'The ISM manufacturing index crossed back above 50 for the first time in 17 months, driven by a pickup in new orders and a stabilization in the inventory destocking cycle.'},
];
let newsFilter='all';
function filterNews(cat,btn){newsFilter=cat;document.querySelectorAll('.filter-btn').forEach(b=>b.classList.remove('active'));btn.classList.add('active');renderNews();}
function renderNews(){
  const items=newsFilter==='all'?NEWS:NEWS.filter(n=>n.cat===newsFilter);
  const el=document.getElementById('newsList');
  if(!items.length){el.innerHTML='<div class="empty-state">No news in this category.</div>';return;}
  el.innerHTML=items.map(n=>`<div class="news-item"><div class="news-thumb">${n.emoji}</div><div class="news-body"><div class="news-meta"><span class="news-source">${n.source}</span><span class="news-time">${n.time}</span><span class="news-tag">${n.tag}</span></div><div class="news-headline">${n.headline}</div><div class="news-summary">${n.summary}</div></div></div>`).join('');
}
 
// ══ ROUND-UPS ══
const RU_STOCKS=['AAPL','MSFT','GOOGL','NVDA','AMZN','META','TSLA','NFLX'];
let ruEnabled=false,ruSelectedStock='AAPL',ruThreshold=1,ruTotal=0,ruMonthTotal=0;
const RU_HISTORY=[
  {merchant:'Starbucks',amount:0.63,date:'Today, 9:14am'},{merchant:'Uber Eats',amount:0.28,date:'Today, 8:02am'},
  {merchant:'Amazon',amount:0.91,date:'Yesterday'},{merchant:'Netflix',amount:0.45,date:'Yesterday'},
  {merchant:'Spotify',amount:0.72,date:'Apr 26'},{merchant:'Chipotle',amount:0.38,date:'Apr 26'},
  {merchant:'Target',amount:0.57,date:'Apr 25'},{merchant:'Lyft',amount:0.19,date:'Apr 25'},
];
const ICONS={Starbucks:'☕','Uber Eats':'🍔',Amazon:'📦',Netflix:'🎬',Spotify:'🎵',Chipotle:'🌯',Target:'🎯',Lyft:'🚗'};
function renderRoundUps(){
  document.getElementById('ruStockSelect').innerHTML=RU_STOCKS.map(s=>`<div class="ru-stock-btn ${s===ruSelectedStock?'selected':''}" onclick="selectRuStock('${s}',this)">${s}</div>`).join('');
  updateRuDisplay(); renderRuHistory();
}
function selectRuStock(sym,el){ruSelectedStock=sym;document.querySelectorAll('#ruStockSelect .ru-stock-btn').forEach(b=>b.classList.remove('selected'));el.classList.add('selected');if(ruEnabled)toast('Stock updated',`Round-Ups now invest in ${sym}`);}
function setThreshold(val,el){ruThreshold=val;document.querySelectorAll('#ruThresholdBtns .ru-stock-btn').forEach(b=>b.classList.remove('selected'));el.classList.add('selected');}
function toggleRoundUp(){ruEnabled=document.getElementById('ruMasterToggle').checked;updateRuDisplay();if(ruEnabled){toast('Round-Ups on',`Investing spare change into ${ruSelectedStock}`);if(ruTotal===0){ruTotal=4.13;ruMonthTotal=4.13;}renderRuHistory();}else{toast('Round-Ups off','Spare change will no longer be invested');}}
function updateRuDisplay(){const boost=document.getElementById('ruBoostToggle')?.checked,dTotal=ruEnabled?(boost?ruTotal*2:ruTotal):0,dMonth=ruEnabled?(boost?ruMonthTotal*2:ruMonthTotal):0,tx=ruEnabled?RU_HISTORY.length:0;document.getElementById('ruTotalDisplay').textContent='$'+dTotal.toFixed(2);document.getElementById('ruMonthAmt').textContent='$'+dMonth.toFixed(2);document.getElementById('ruTxCount').textContent=tx;document.getElementById('ruAvgAmt').textContent=tx>0?'$'+(dTotal/tx).toFixed(2):'$0.00';document.getElementById('ruHeroSub').textContent=ruEnabled?`Investing into ${ruSelectedStock}${boost?' · 2× Boost on':''}`:'Round-Ups are off';}
function renderRuHistory(){const el=document.getElementById('ruHistory');if(!ruEnabled){el.innerHTML='<div class="empty-state">Turn on Round-Ups to start investing your spare change.</div>';return;}el.innerHTML=RU_HISTORY.map(r=>`<div class="ru-history-item"><div class="ru-hist-icon">${ICONS[r.merchant]||'🛍️'}</div><div class="ru-hist-info"><div class="ru-hist-title">${r.merchant}</div><div class="ru-hist-sub">Rounded up → ${ruSelectedStock}</div></div><div class="ru-hist-amt">+$${r.amount.toFixed(2)}</div><div class="ru-hist-date">${r.date}</div></div>`).join('');}
 
// ══ UTILS ══
function updateCash(){const v=$f(cash);document.getElementById('cashVal').textContent=v;document.getElementById('topbarCash').textContent=v;}
let toastTimer;
function toast(title,sub){document.getElementById('tTitle').textContent=title;document.getElementById('tSub').textContent=sub;const el=document.getElementById('toast');el.classList.add('show');clearTimeout(toastTimer);toastTimer=setTimeout(()=>el.classList.remove('show'),3000);}
function updateMarketStatus(){const now=new Date(),et=new Date(now.toLocaleString('en-US',{timeZone:'America/New_York'}));const day=et.getDay(),h=et.getHours(),m=et.getMinutes(),mins=h*60+m;const isWeekday=day>=1&&day<=5,isHours=mins>=9*60+30&&mins<16*60,isOpen=isWeekday&&isHours;const dot=document.getElementById('statusDot'),text=document.getElementById('statusText'),hours=document.getElementById('statusHours');dot.className='status-dot '+(isOpen?'open':'closed');text.className='status-text '+(isOpen?'open':'closed');text.textContent=isOpen?'Market Open':'Market Closed';if(isOpen){const ci=16*60-mins;hours.textContent=`Closes ${Math.floor(ci/60)}h ${ci%60}m`;}else if(isWeekday&&mins<9*60+30){const oi=9*60+30-mins;hours.textContent=`Opens ${Math.floor(oi/60)}h ${oi%60}m`;}else{hours.textContent='Opens Mon 9:30am ET';}}
 
// ══ LIVE PRICES ══
setInterval(()=>{
  Object.keys(S).forEach(s=>{delta[s]+=(Math.random()-.5)*.25;delta[s]=Math.max(-S[s].p*.05,Math.min(S[s].p*.05,delta[s]));if(hist[s]){hist[s].push(px(s));if(hist[s].length>60)hist[s].shift();}});
  updateCash();
  const cur=document.querySelector('#app .page.active')?.id;
  if(cur==='pg-portfolio')renderPortfolio();
  if(cur==='pg-watchlist')renderWatchlist();
  if(cur==='pg-movers')renderMovers();
},5000);
 
window.addEventListener('resize',()=>{
  const cur=document.querySelector('#app .page.active')?.id;
  if(cur==='pg-portfolio')renderPortfolio();
  if(cur==='pg-trade')refreshQuote();
});
 
// ══ INIT ══
updateMarketStatus();
setInterval(updateMarketStatus,60000);
</script>
</body>
</html>
