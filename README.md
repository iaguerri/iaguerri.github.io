/* ============ Tokens ============ */
:root{
  --bg: #f6f8fb;
  --bg-alt: #eef2f8;
  --surface: #ffffff;
  --ink: #131a26;
  --ink-soft: #4c5868;
  --ink-faint: #8893a3;
  --line: #dfe5ee;
  --accent: #2f5fb0;
  --accent-ink: #ffffff;
  --chip-bg: #eaf0fa;
  --chip-ink: #2c425f;
  --font-body: 'Inter', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', 'Courier New', monospace;
  --radius: 8px;
  --container: 880px;
}

[data-theme="dark"]{
  --bg: #0c1422;
  --bg-alt: #101a2c;
  --surface: #15233a;
  --ink: #e6ebf3;
  --ink-soft: #a4b1c6;
  --ink-faint: #6c7990;
  --line: #223251;
  --accent: #6fa1e8;
  --accent-ink: #0c1422;
  --chip-bg: #1a2740;
  --chip-ink: #c2d2ec;
}

*{box-sizing:border-box;}
html{scroll-behavior:smooth;}
@media (prefers-reduced-motion: reduce){
  html{scroll-behavior:auto;}
  *{animation-duration:0.01ms !important; transition-duration:0.01ms !important;}
}

body{
  margin:0;
  background:var(--bg);
  color:var(--ink);
  font-family:var(--font-body);
  line-height:1.6;
  -webkit-font-smoothing:antialiased;
  transition:background .2s ease, color .2s ease;
}

a{color:inherit;}
img{max-width:100%; display:block;}

.skip-link{
  position:absolute; left:-999px; top:0;
  background:var(--accent); color:var(--accent-ink);
  padding:10px 16px; border-radius:0 0 6px 0; z-index:100;
}
.skip-link:focus{left:0;}

a:focus-visible, button:focus-visible{outline:2px solid var(--accent); outline-offset:3px;}

.container{
  max-width:var(--container);
  margin:0 auto;
  padding:0 24px;
}

/* ============ Header ============ */
.site-header{
  position:sticky; top:0; z-index:50;
  background:color-mix(in srgb, var(--bg) 88%, transparent);
  backdrop-filter:blur(8px);
  border-bottom:1px solid var(--line);
}
.header-inner{
  display:flex; align-items:center; justify-content:space-between;
  padding:14px 24px;
}
.brand{display:flex; align-items:center; gap:10px; text-decoration:none; font-weight:600;}
.brand-mark{
  width:32px; height:32px; border-radius:7px;
  background:var(--accent); color:var(--accent-ink);
  display:flex; align-items:center; justify-content:center;
  font-family:var(--font-mono); font-size:12.5px; font-weight:600;
}
.brand-text{font-size:0.95rem;}

.nav{display:flex; gap:22px;}
.nav a{
  font-size:0.9rem; color:var(--ink-soft); text-decoration:none;
  transition:color .15s ease;
}
.nav a:hover{color:var(--accent);}

.theme-toggle{
  width:36px; height:36px; border-radius:50%;
  border:1px solid var(--line); background:var(--surface);
  cursor:pointer; display:flex; align-items:center; justify-content:center;
  transition:border-color .15s ease;
}
.theme-toggle:hover{border-color:var(--accent);}
.theme-icon{width:16px; height:16px; position:relative;}
.theme-icon::before{
  content:""; position:absolute; inset:0; border-radius:50%;
  background:var(--ink);
  box-shadow:0 -8px 0 -6px var(--ink), 0 8px 0 -6px var(--ink),
             -8px 0 0 -6px var(--ink), 8px 0 0 -6px var(--ink);
}
[data-theme="dark"] .theme-icon::before{
  background:transparent;
  box-shadow:inset -4px -2px 0 0 var(--ink);
  border-radius:50%;
  border:1.5px solid var(--ink);
}

@media (max-width:680px){
  .nav{display:none;}
}

/* ============ Hero ============ */
.hero{padding:64px 0 56px;}
.hero-inner{
  display:grid;
  grid-template-columns:1.6fr 1fr;
  gap:48px;
  align-items:start;
}
.eyebrow{
  font-family:var(--font-mono); font-size:13px; letter-spacing:.06em;
  color:var(--accent); margin:0 0 10px;
}
h1{
  font-size:clamp(2.1rem, 5vw, 3rem);
  line-height:1.08; letter-spacing:-0.02em; margin:0 0 18px;
}
.lede{font-size:1.05rem; color:var(--ink-soft); max-width:58ch; margin:0 0 18px;}
.hero-meta{
  list-style:none; padding:0; margin:0 0 26px;
  display:flex; flex-wrap:wrap; gap:8px 18px;
  font-size:0.88rem; color:var(--ink-faint);
}
.hero-meta li::before{content:"— "; color:var(--ink-faint);}

.btn{
  display:inline-block; font-size:0.9rem; font-weight:600;
  padding:11px 20px; border-radius:var(--radius);
  text-decoration:none; transition:opacity .15s ease, transform .15s ease;
}
.btn-primary{background:var(--accent); color:var(--accent-ink);}
.btn-primary:hover{opacity:.88;}

.hero-side{border-left:1px solid var(--line); padding-left:32px;}
.links{list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:16px;}
.links a{
  display:flex; flex-direction:column; gap:2px; text-decoration:none;
}
.link-label{
  font-family:var(--font-mono); font-size:11px; letter-spacing:.05em;
  text-transform:uppercase; color:var(--ink-faint);
}
.link-handle{font-size:0.92rem; color:var(--ink); transition:color .15s ease;}
.links a:hover .link-handle{color:var(--accent);}

@media (max-width:760px){
  .hero-inner{grid-template-columns:1fr;}
  .hero-side{border-left:none; border-top:1px solid var(--line); padding-left:0; padding-top:24px;}
}

/* ============ Sections ============ */
.section{padding:64px 0;}
.section-alt{background:var(--bg-alt);}
.section-header{margin-bottom:32px;}
.section-header h2{
  font-size:1.5rem; letter-spacing:-0.01em; margin:0 0 6px;
}
.section-header p{color:var(--ink-soft); margin:0; max-width:60ch;}

/* ---- About ---- */
.about-inner{
  display:grid;
  grid-template-columns:240px 1fr;
  gap:40px;
  align-items:start;
}
.about-inner .section-header{grid-column:1/-1;}
.about-photo img{
  border-radius:var(--radius);
  border:1px solid var(--line);
  aspect-ratio:1/1; object-fit:cover; background:var(--surface);
}
.about-photo figcaption{
  font-size:0.8rem; color:var(--ink-faint); margin-top:8px;
}
.about-prose p{margin:0 0 16px; color:var(--ink-soft);}
.about-prose strong{color:var(--ink);}

@media (max-width:680px){
  .about-inner{grid-template-columns:1fr;}
  .about-photo{max-width:200px;}
}

/* ---- Experience timeline ---- */
.timeline{list-style:none; margin:0; padding:0;}
.role{
  display:grid;
  grid-template-columns:200px 1fr;
  gap:24px;
  padding:24px 0;
  border-bottom:1px solid var(--line);
}
.role:last-child{border-bottom:none;}
.role-meta{display:flex; flex-direction:column; gap:6px;}
.role-logo{width:34px; height:34px; border-radius:6px; object-fit:contain; background:var(--surface); border:1px solid var(--line);}
.role-logo--placeholder{
  display:flex; align-items:center; justify-content:center;
  font-family:var(--font-mono); font-size:11px; color:var(--ink-faint);
}
.role-logo--repeat{opacity:.5;}
.role-dates{font-family:var(--font-mono); font-size:12px; color:var(--accent);}
.role-place{font-size:0.82rem; color:var(--ink-faint);}
.role-body h3{font-size:1.05rem; margin:0 0 8px;}
.role-org{font-weight:400; color:var(--ink-soft);}
.role-body p{color:var(--ink-soft); margin:0 0 10px;}
.bullets{list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:7px;}
.bullets li{
  position:relative; padding-left:16px; font-size:0.92rem; color:var(--ink-soft);
}
.bullets li::before{
  content:""; position:absolute; left:0; top:0.6em;
  width:5px; height:5px; border-radius:50%; background:var(--accent);
}

.timeline-compact .role{grid-template-columns:130px 1fr; padding:16px 0;}
.timeline-compact .role-body h3{font-size:0.98rem; margin-bottom:4px;}
.timeline-compact .role-body p{font-size:0.88rem; margin:0;}

@media (max-width:680px){
  .role, .timeline-compact .role{grid-template-columns:1fr; gap:8px;}
}

/* ---- Skills ---- */
.skills-intro{color:var(--ink-soft); max-width:60ch; margin:0 0 32px;}
.skills-stack{
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(220px,1fr));
  gap:24px;
}
.skill-lead{font-size:0.85rem; color:var(--ink-faint); margin:0 0 10px;}
.chips{list-style:none; margin:0; padding:0; display:flex; flex-wrap:wrap; gap:8px;}
.chips-soft li{
  font-family:var(--font-mono); font-size:12px;
  background:var(--chip-bg); color:var(--chip-ink);
  padding:6px 11px; border-radius:6px;
}

/* ---- Education / community two-col ---- */
.two-col{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:48px;
}
.languages-heading{font-size:1rem; margin:28px 0 12px;}
.languages{list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:8px;}
.languages li{
  display:flex; justify-content:space-between;
  font-size:0.9rem; padding-bottom:8px; border-bottom:1px solid var(--line);
}
.languages .lvl{color:var(--ink-faint); font-family:var(--font-mono); font-size:12px;}

@media (max-width:760px){
  .two-col{grid-template-columns:1fr;}
}

/* ---- Contact ---- */
.contact-inner .section-header{margin-bottom:28px;}
.contact-list{list-style:none; margin:0; padding:0; display:flex; flex-direction:column;}
.contact-list a{
  display:flex; justify-content:space-between; align-items:baseline;
  text-decoration:none; padding:18px 0; border-bottom:1px solid var(--line);
  transition:color .15s ease;
}
.contact-list a:hover{color:var(--accent);}
.contact-label{font-family:var(--font-mono); font-size:12px; color:var(--ink-faint);}
.contact-value{font-size:0.98rem;}

/* ============ Footer ============ */
.site-footer{
  border-top:1px solid var(--line);
  padding:28px 0;
}
.footer-inner p{
  margin:0; font-size:0.82rem; color:var(--ink-faint);
}

/* ============ Print ============ */
@media print{
  .site-header, .theme-toggle, .hero-cta{display:none;}
  body{background:#fff; color:#111;}
  .section-alt{background:#fafafa;}
  a{color:#111; text-decoration:none;}
  .container{max-width:100%; padding:0 8px;}
}
