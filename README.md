<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DEV_PORTFOLIO // SYS_INIT</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,100..800;1,100..800&family=Bebas+Neue&family=Oxanium:wght@200..800&display=swap" rel="stylesheet">
<style>
  :root {
    --green: #00ff41;
    --green-dim: #00c832;
    --green-glow: rgba(0,255,65,0.15);
    --cyan: #00e5ff;
    --cyan-dim: #00b8cc;
    --cyan-glow: rgba(0,229,255,0.12);
    --amber: #ffb300;
    --amber-dim: #cc8f00;
    --amber-glow: rgba(255,179,0,0.12);
    --red: #ff2d55;
    --bg: #080b0d;
    --bg2: #0c1014;
    --bg3: #111820;
    --bg4: #141e26;
    --border: rgba(0,255,65,0.18);
    --border-cyan: rgba(0,229,255,0.18);
    --text: #c8d8c8;
    --text-dim: #5a7a5a;
    --font-mono: 'JetBrains Mono', monospace;
    --font-display: 'Bebas Neue', sans-serif;
    --font-ui: 'Oxanium', sans-serif;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-mono);
    overflow-x: hidden;
    cursor: none;
  }

  /* CUSTOM CURSOR */
  #cursor {
    position: fixed;
    width: 16px; height: 16px;
    border: 1.5px solid var(--green);
    border-radius: 0;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%,-50%);
    transition: transform 0.05s, border-color 0.2s;
    box-shadow: 0 0 8px var(--green);
  }
  #cursor::after {
    content: '';
    position: absolute;
    top: 50%; left: 50%;
    width: 4px; height: 4px;
    background: var(--green);
    transform: translate(-50%,-50%);
  }

  /* SCANLINES */
  body::before {
    content: '';
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: repeating-linear-gradient(
      0deg,
      transparent,
      transparent 2px,
      rgba(0,0,0,0.08) 2px,
      rgba(0,0,0,0.08) 4px
    );
    pointer-events: none;
    z-index: 9000;
  }

  /* CRT VIGNETTE */
  body::after {
    content: '';
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: radial-gradient(ellipse at center, transparent 60%, rgba(0,0,0,0.7) 100%);
    pointer-events: none;
    z-index: 9001;
  }

  /* BIOS SCREEN */
  #bios {
    position: fixed;
    inset: 0;
    background: #000;
    z-index: 8000;
    display: flex;
    flex-direction: column;
    padding: 32px 40px;
    font-family: var(--font-mono);
    overflow: hidden;
  }
  #bios.fade-out {
    animation: biosOut 0.6s ease-out forwards;
  }
  @keyframes biosOut {
    to { opacity: 0; pointer-events: none; }
  }
  .bios-line {
    font-size: 13px;
    line-height: 1.8;
    opacity: 0;
    animation: biosAppear 0.01s forwards;
  }
  .bios-line.green { color: var(--green); }
  .bios-line.cyan { color: var(--cyan); }
  .bios-line.amber { color: var(--amber); }
  .bios-line.white { color: #fff; }
  .bios-line.dim { color: #444; }
  @keyframes biosAppear { to { opacity: 1; } }

  .bios-bar {
    width: 0%;
    height: 18px;
    background: var(--green);
    box-shadow: 0 0 12px var(--green);
    transition: width 0.05s linear;
    margin: 4px 0;
  }
  #bios-logo {
    color: var(--green);
    font-size: 11px;
    line-height: 1.2;
    margin-bottom: 24px;
    text-shadow: 0 0 12px var(--green);
    white-space: pre;
  }

  /* NAVBAR */
  #navbar {
    position: fixed;
    top: 0; left: 0; right: 0;
    height: 44px;
    background: rgba(8,11,13,0.95);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 24px;
    z-index: 1000;
    backdrop-filter: blur(10px);
    font-family: var(--font-ui);
    font-size: 12px;
  }
  .nav-left { display: flex; align-items: center; gap: 16px; }
  .nav-logo {
    color: var(--green);
    font-family: var(--font-mono);
    font-size: 13px;
    font-weight: 700;
    text-shadow: 0 0 8px var(--green);
    letter-spacing: 0.05em;
  }
  .nav-logo span { color: var(--cyan); }
  .nav-links { display: flex; gap: 4px; }
  .nav-link {
    color: var(--text-dim);
    text-decoration: none;
    padding: 4px 10px;
    font-size: 11px;
    letter-spacing: 0.08em;
    transition: color 0.2s;
    position: relative;
    text-transform: uppercase;
  }
  .nav-link:hover { color: var(--green); }
  .nav-link::before {
    content: '//';
    color: var(--text-dim);
    margin-right: 4px;
    opacity: 0.4;
  }
  .nav-right { display: flex; align-items: center; gap: 16px; }
  .nav-status { display: flex; align-items: center; gap: 6px; font-size: 11px; color: var(--text-dim); }
  .status-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--green);
    box-shadow: 0 0 6px var(--green);
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }
  #nav-clock { color: var(--cyan); font-family: var(--font-mono); font-size: 12px; }

  /* SECTIONS */
  section { padding: 80px 0; }
  .container { max-width: 1100px; margin: 0 auto; padding: 0 40px; }

  .section-header {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-bottom: 48px;
  }
  .section-tag {
    color: var(--amber);
    font-size: 11px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    font-family: var(--font-ui);
  }
  .section-title {
    font-family: var(--font-display);
    font-size: 48px;
    letter-spacing: 0.04em;
    line-height: 1;
    color: #fff;
  }
  .section-title .accent { color: var(--green); }
  .section-line {
    flex: 1;
    height: 1px;
    background: linear-gradient(90deg, var(--border), transparent);
  }

  /* HERO */
  #hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding-top: 44px;
    position: relative;
    overflow: hidden;
  }
  .hero-grid {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(0,255,65,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0,255,65,0.04) 1px, transparent 1px);
    background-size: 40px 40px;
  }
  .hero-grid::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at 30% 50%, rgba(0,229,255,0.06) 0%, transparent 60%),
                radial-gradient(ellipse at 70% 80%, rgba(0,255,65,0.04) 0%, transparent 50%);
  }
  .hero-content { position: relative; z-index: 1; }

  .hero-eyebrow {
    font-family: var(--font-mono);
    font-size: 13px;
    color: var(--cyan);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .hero-eyebrow::before { content: '>'; color: var(--green); }

  .glitch-title {
    font-family: var(--font-display);
    font-size: clamp(64px, 10vw, 120px);
    line-height: 0.9;
    color: #fff;
    position: relative;
    letter-spacing: 0.02em;
    text-shadow: 2px 0 var(--cyan), -2px 0 var(--red);
    animation: glitch 6s infinite;
  }
  .glitch-title .line2 { color: var(--green); text-shadow: 2px 0 var(--amber), -2px 0 var(--cyan); }

  @keyframes glitch {
    0%, 92%, 100% { text-shadow: 2px 0 var(--cyan), -2px 0 var(--red); clip-path: none; transform: none; }
    93% { text-shadow: -3px 0 var(--cyan), 3px 0 var(--red); transform: skewX(-1deg); }
    94% { text-shadow: 3px 0 var(--cyan), -3px 0 var(--red); transform: skewX(1deg); clip-path: inset(10% 0 85% 0); }
    95% { clip-path: inset(50% 0 30% 0); transform: translate(-4px, 2px); }
    96% { clip-path: none; transform: none; }
  }

  .hero-subtitle {
    font-family: var(--font-ui);
    font-size: 18px;
    color: var(--text-dim);
    margin-top: 16px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
  }
  .hero-subtitle span { color: var(--amber); }

  .hero-terminal {
    margin-top: 40px;
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 4px;
    max-width: 580px;
    overflow: hidden;
    box-shadow: 0 0 30px rgba(0,255,65,0.06), inset 0 1px 0 rgba(255,255,255,0.05);
  }
  .terminal-titlebar {
    background: var(--bg3);
    padding: 8px 14px;
    display: flex;
    align-items: center;
    gap: 8px;
    border-bottom: 1px solid var(--border);
  }
  .term-dot {
    width: 10px; height: 10px; border-radius: 50%;
  }
  .term-dot.r { background: #ff5f56; }
  .term-dot.y { background: #ffbd2e; }
  .term-dot.g { background: #27c93f; }
  .terminal-titlebar span {
    font-size: 11px; color: var(--text-dim); margin-left: auto;
    font-family: var(--font-ui); letter-spacing: 0.08em;
  }
  .terminal-body { padding: 16px 20px; font-size: 13px; line-height: 1.9; min-height: 120px; }
  .term-prompt { color: var(--green); }
  .term-cmd { color: var(--cyan); }
  .term-output { color: var(--text); }
  .term-output.dim { color: var(--text-dim); }
  .term-output.amber { color: var(--amber); }
  .cursor-blink {
    display: inline-block;
    width: 8px; height: 14px;
    background: var(--green);
    vertical-align: middle;
    animation: blink 1s step-end infinite;
    margin-left: 1px;
    box-shadow: 0 0 6px var(--green);
  }
  @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }

  .hero-cta {
    display: flex;
    gap: 16px;
    margin-top: 36px;
    flex-wrap: wrap;
  }
  .btn {
    font-family: var(--font-ui);
    font-size: 12px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    padding: 12px 28px;
    border: none;
    cursor: none;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    transition: all 0.2s;
    position: relative;
    overflow: hidden;
  }
  .btn-primary {
    background: var(--green);
    color: #000;
    font-weight: 700;
    box-shadow: 0 0 20px rgba(0,255,65,0.3);
  }
  .btn-primary:hover {
    background: #fff;
    box-shadow: 0 0 30px rgba(0,255,65,0.5);
    transform: translateY(-1px);
  }
  .btn-outline {
    background: transparent;
    color: var(--cyan);
    border: 1px solid var(--cyan);
  }
  .btn-outline:hover {
    background: rgba(0,229,255,0.08);
    box-shadow: 0 0 20px rgba(0,229,255,0.2);
    transform: translateY(-1px);
  }

  /* FLOATING STATS */
  .hero-stats {
    position: absolute;
    right: 80px;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    flex-direction: column;
    gap: 16px;
  }
  .stat-item {
    background: var(--bg2);
    border: 1px solid var(--border);
    padding: 16px 20px;
    min-width: 140px;
    position: relative;
    overflow: hidden;
  }
  .stat-item::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 2px; height: 100%;
    background: var(--green);
    box-shadow: 0 0 8px var(--green);
  }
  .stat-num {
    font-family: var(--font-display);
    font-size: 36px;
    color: var(--green);
    line-height: 1;
    text-shadow: 0 0 12px var(--green);
  }
  .stat-label {
    font-size: 10px;
    color: var(--text-dim);
    letter-spacing: 0.12em;
    text-transform: uppercase;
    font-family: var(--font-ui);
    margin-top: 4px;
  }

  /* SKILLS */
  #skills { background: var(--bg2); }
  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 2px;
  }
  .skill-card {
    background: var(--bg);
    border: 1px solid rgba(0,255,65,0.08);
    padding: 20px;
    position: relative;
    overflow: hidden;
    cursor: none;
    transition: all 0.3s;
  }
  .skill-card:hover {
    border-color: var(--green);
    background: rgba(0,255,65,0.04);
    transform: translateY(-2px);
    z-index: 2;
    box-shadow: 0 8px 24px rgba(0,0,0,0.5), 0 0 20px rgba(0,255,65,0.08);
  }
  .skill-card:hover .skill-bar-fill { box-shadow: 0 0 8px var(--green); }
  .skill-cat {
    font-size: 10px;
    color: var(--amber);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    font-family: var(--font-ui);
    margin-bottom: 8px;
  }
  .skill-name {
    font-family: var(--font-ui);
    font-size: 14px;
    font-weight: 600;
    color: #fff;
    margin-bottom: 12px;
    letter-spacing: 0.04em;
  }
  .skill-bar {
    height: 3px;
    background: rgba(255,255,255,0.06);
    position: relative;
    overflow: hidden;
  }
  .skill-bar-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--green), var(--cyan));
    position: relative;
    transform-origin: left;
    transform: scaleX(0);
    transition: transform 1s cubic-bezier(0.4,0,0.2,1);
  }
  .skill-bar-fill.animated { transform: scaleX(1); }
  .skill-level {
    font-size: 10px;
    color: var(--text-dim);
    margin-top: 6px;
    font-family: var(--font-mono);
    display: flex;
    justify-content: space-between;
  }
  .skill-level span { color: var(--green); }
  .skill-tag {
    position: absolute;
    top: 12px; right: 12px;
    font-size: 9px;
    color: var(--text-dim);
    font-family: var(--font-mono);
    opacity: 0.5;
  }

  /* EXPERIENCE */
  #experience { background: var(--bg); }
  .timeline {
    position: relative;
    padding-left: 32px;
  }
  .timeline::before {
    content: '';
    position: absolute;
    left: 0;
    top: 0; bottom: 0;
    width: 1px;
    background: linear-gradient(180deg, var(--green), var(--cyan), transparent);
  }
  .timeline-item {
    position: relative;
    margin-bottom: 48px;
    padding: 24px 28px;
    background: var(--bg2);
    border: 1px solid rgba(0,255,65,0.1);
    transition: border-color 0.3s;
  }
  .timeline-item:hover { border-color: var(--green); }
  .timeline-item::before {
    content: '';
    position: absolute;
    left: -38px; top: 28px;
    width: 12px; height: 12px;
    border: 2px solid var(--green);
    background: var(--bg);
    box-shadow: 0 0 8px var(--green);
    transform: rotate(45deg);
  }
  .timeline-item::after {
    content: '';
    position: absolute;
    left: -32px; top: 34px;
    width: 1px; height: 100%;
    background: transparent;
  }
  .tl-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 8px; flex-wrap: wrap; gap: 8px; }
  .tl-role {
    font-family: var(--font-ui);
    font-size: 18px;
    font-weight: 700;
    color: #fff;
    letter-spacing: 0.04em;
  }
  .tl-date {
    font-family: var(--font-mono);
    font-size: 11px;
    color: var(--amber);
    background: rgba(255,179,0,0.08);
    border: 1px solid rgba(255,179,0,0.2);
    padding: 3px 10px;
    letter-spacing: 0.06em;
  }
  .tl-company {
    font-size: 13px;
    color: var(--cyan);
    margin-bottom: 14px;
    font-family: var(--font-mono);
  }
  .tl-company::before { content: '@ '; opacity: 0.5; }
  .tl-desc {
    font-size: 13px;
    color: var(--text-dim);
    line-height: 1.8;
  }
  .tl-desc li { margin-bottom: 4px; padding-left: 16px; position: relative; list-style: none; }
  .tl-desc li::before { content: '▸'; color: var(--green); position: absolute; left: 0; }
  .tl-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 14px; }
  .tl-tag {
    font-size: 10px;
    font-family: var(--font-ui);
    color: var(--text-dim);
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    padding: 2px 8px;
    letter-spacing: 0.06em;
  }

  /* PROJECTS */
  #projects { background: var(--bg2); }
  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 20px;
  }
  .project-card {
    background: var(--bg);
    border: 1px solid rgba(0,229,255,0.1);
    padding: 28px;
    position: relative;
    overflow: hidden;
    cursor: none;
    transition: all 0.3s;
    display: flex;
    flex-direction: column;
  }
  .project-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--cyan), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .project-card:hover { border-color: var(--cyan); transform: translateY(-4px); box-shadow: 0 12px 32px rgba(0,0,0,0.5), 0 0 24px rgba(0,229,255,0.06); }
  .project-card:hover::before { opacity: 1; }
  .project-id {
    font-family: var(--font-mono);
    font-size: 10px;
    color: var(--text-dim);
    margin-bottom: 12px;
    letter-spacing: 0.1em;
  }
  .project-name {
    font-family: var(--font-ui);
    font-size: 20px;
    font-weight: 700;
    color: #fff;
    margin-bottom: 10px;
    letter-spacing: 0.04em;
  }
  .project-desc {
    font-size: 12px;
    color: var(--text-dim);
    line-height: 1.8;
    flex: 1;
    margin-bottom: 20px;
  }
  .project-stack { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 20px; }
  .stack-tag {
    font-size: 10px;
    font-family: var(--font-mono);
    color: var(--cyan);
    background: rgba(0,229,255,0.06);
    border: 1px solid rgba(0,229,255,0.2);
    padding: 3px 8px;
  }
  .project-links { display: flex; gap: 12px; }
  .proj-link {
    font-size: 11px;
    font-family: var(--font-ui);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    text-decoration: none;
    color: var(--text-dim);
    display: flex;
    align-items: center;
    gap: 6px;
    transition: color 0.2s;
    cursor: none;
  }
  .proj-link:hover { color: var(--green); }
  .proj-link svg { width: 13px; height: 13px; }

  .featured-badge {
    position: absolute;
    top: 14px; right: 14px;
    font-size: 9px;
    font-family: var(--font-ui);
    color: var(--amber);
    border: 1px solid var(--amber);
    padding: 2px 7px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  /* CONTACT */
  #contact { background: var(--bg); }
  .contact-layout { display: grid; grid-template-columns: 1fr 1.2fr; gap: 48px; align-items: start; }
  .contact-info h3 {
    font-family: var(--font-display);
    font-size: 42px;
    color: #fff;
    line-height: 1;
    margin-bottom: 16px;
  }
  .contact-info p {
    font-size: 13px;
    color: var(--text-dim);
    line-height: 1.9;
    margin-bottom: 28px;
  }
  .contact-links { display: flex; flex-direction: column; gap: 8px; }
  .contact-link {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 13px;
    color: var(--text-dim);
    text-decoration: none;
    padding: 10px 14px;
    border: 1px solid transparent;
    transition: all 0.2s;
    cursor: none;
  }
  .contact-link:hover { color: var(--green); border-color: var(--border); background: rgba(0,255,65,0.04); }
  .contact-link-icon { color: var(--green); font-size: 14px; width: 20px; text-align: center; }

  /* INTERACTIVE TERMINAL */
  .contact-terminal {
    background: var(--bg2);
    border: 1px solid var(--border);
    border-radius: 4px;
    overflow: hidden;
    box-shadow: 0 0 40px rgba(0,255,65,0.06);
  }
  .ct-titlebar {
    background: var(--bg3);
    padding: 8px 14px;
    display: flex;
    align-items: center;
    gap: 8px;
    border-bottom: 1px solid var(--border);
  }
  .ct-title {
    font-size: 11px;
    color: var(--text-dim);
    font-family: var(--font-ui);
    letter-spacing: 0.08em;
    margin-left: auto;
  }
  .ct-body {
    padding: 16px;
    min-height: 320px;
    max-height: 400px;
    overflow-y: auto;
    font-size: 12px;
    line-height: 1.8;
  }
  .ct-body::-webkit-scrollbar { width: 4px; }
  .ct-body::-webkit-scrollbar-track { background: var(--bg2); }
  .ct-body::-webkit-scrollbar-thumb { background: var(--border); }
  .ct-output { color: var(--text); margin-bottom: 2px; }
  .ct-output.g { color: var(--green); }
  .ct-output.c { color: var(--cyan); }
  .ct-output.a { color: var(--amber); }
  .ct-output.r { color: var(--red); }
  .ct-output.dim { color: var(--text-dim); }
  .ct-input-line {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 16px;
    border-top: 1px solid var(--border);
    background: var(--bg3);
  }
  .ct-prompt { color: var(--green); font-size: 12px; white-space: nowrap; }
  #ct-input {
    flex: 1;
    background: none;
    border: none;
    outline: none;
    color: var(--cyan);
    font-family: var(--font-mono);
    font-size: 12px;
    caret-color: var(--green);
    cursor: none;
  }

  /* FOOTER */
  footer {
    background: var(--bg2);
    border-top: 1px solid var(--border);
    padding: 24px 0;
    text-align: center;
    font-size: 11px;
    color: var(--text-dim);
    font-family: var(--font-mono);
  }
  footer span { color: var(--green); }

  /* NOISE OVERLAY */
  .noise {
    position: fixed;
    inset: 0;
    opacity: 0.025;
    pointer-events: none;
    z-index: 8999;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
    background-size: 128px 128px;
  }

  /* ANIMATIONS */
  .fade-in {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }
  .fade-in.visible { opacity: 1; transform: none; }

  @media (max-width: 900px) {
    .hero-stats { display: none; }
    .contact-layout { grid-template-columns: 1fr; }
    .section-title { font-size: 36px; }
    .glitch-title { font-size: clamp(48px, 12vw, 80px); }
    .container { padding: 0 20px; }
  }
</style>
</head>
<body>

<div id="cursor"></div>
<div class="noise"></div>

<!-- BIOS SCREEN -->
<div id="bios">
  <div id="bios-logo">
██████╗ ███████╗██╗   ██╗ ██████╗ ███████╗
██╔══██╗██╔════╝██║   ██║██╔═══██╗██╔════╝
██║  ██║█████╗  ██║   ██║██║   ██║███████╗
██║  ██║██╔══╝  ╚██╗ ██╔╝██║   ██║╚════██║
██████╔╝███████╗ ╚████╔╝ ╚██████╔╝███████║
╚═════╝ ╚══════╝  ╚═══╝   ╚═════╝ ╚══════╝</div>
  <div id="bios-lines"></div>
</div>

<!-- NAVBAR -->
<nav id="navbar" style="opacity:0;transition:opacity 0.5s">
  <div class="nav-left">
    <div class="nav-logo">DEV<span>_</span>OS <span style="opacity:0.3">v2.4.1</span></div>
    <div class="nav-links">
      <a class="nav-link" href="#skills">SKILLS</a>
      <a class="nav-link" href="#experience">EXP</a>
      <a class="nav-link" href="#projects">PROJECTS</a>
      <a class="nav-link" href="#contact">CONTACT</a>
    </div>
  </div>
  <div class="nav-right">
    <div class="nav-status">
      <div class="status-dot"></div>
      <span>SYSTEM ONLINE</span>
    </div>
    <div id="nav-clock">00:00:00</div>
  </div>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-grid"></div>
  <div class="container">
    <div class="hero-content">
      <div class="hero-eyebrow">INITIALIZING USER PROFILE...</div>
      <h1 class="glitch-title">
        ALEX<br>
        <span class="line2">MORGAN</span>
      </h1>
      <div class="hero-subtitle">Full-Stack <span>//</span> Systems <span>//</span> Security</div>

      <div class="hero-terminal" style="opacity:0;transform:translateY(16px);transition:all 0.6s 0.8s">
        <div class="terminal-titlebar">
          <div class="term-dot r"></div>
          <div class="term-dot y"></div>
          <div class="term-dot g"></div>
          <span>bash — 80×24</span>
        </div>
        <div class="terminal-body" id="hero-terminal-body">
          <div><span class="term-prompt">alex@devbox:~$</span> <span class="term-cmd" id="hero-cmd"></span><span class="cursor-blink" id="hero-cursor"></span></div>
          <div id="hero-output"></div>
        </div>
      </div>

      <div class="hero-cta" style="opacity:0;transition:opacity 0.6s 2.2s">
        <a href="#projects" class="btn btn-primary">▸ VIEW PROJECTS</a>
        <a href="#contact" class="btn btn-outline">// GET IN TOUCH</a>
      </div>
    </div>
  </div>

  <div class="hero-stats">
    <div class="stat-item fade-in">
      <div class="stat-num">8+</div>
      <div class="stat-label">Years Exp.</div>
    </div>
    <div class="stat-item fade-in">
      <div class="stat-num">64</div>
      <div class="stat-label">Projects</div>
    </div>
    <div class="stat-item fade-in">
      <div class="stat-num">12K</div>
      <div class="stat-label">Commits</div>
    </div>
    <div class="stat-item fade-in">
      <div class="stat-num">99%</div>
      <div class="stat-label">Uptime</div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="container">
    <div class="section-header fade-in">
      <div>
        <div class="section-tag">// 02. CAPABILITIES</div>
        <div class="section-title">SKILL <span class="accent">MATRIX</span></div>
      </div>
      <div class="section-line"></div>
    </div>
    <div class="skills-grid" id="skills-grid">
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="container">
    <div class="section-header fade-in">
      <div>
        <div class="section-tag">// 03. HISTORY</div>
        <div class="section-title">EXP <span class="accent">LOG</span></div>
      </div>
      <div class="section-line"></div>
    </div>
    <div class="timeline">
      <div class="timeline-item fade-in">
        <div class="tl-header">
          <div class="tl-role">Senior Systems Engineer</div>
          <div class="tl-date">2022 → PRESENT</div>
        </div>
        <div class="tl-company">Nexus Dynamics Inc.</div>
        <ul class="tl-desc">
          <li>Architected microservices platform handling 50M+ daily requests across distributed edge nodes</li>
          <li>Led security hardening initiative reducing attack surface by 73% across production systems</li>
          <li>Designed real-time data pipeline processing 2TB/day with sub-50ms P99 latency</li>
        </ul>
        <div class="tl-tags">
          <span class="tl-tag">Rust</span><span class="tl-tag">Kubernetes</span><span class="tl-tag">gRPC</span>
          <span class="tl-tag">ClickHouse</span><span class="tl-tag">Terraform</span>
        </div>
      </div>
      <div class="timeline-item fade-in">
        <div class="tl-header">
          <div class="tl-role">Full-Stack Developer</div>
          <div class="tl-date">2020 → 2022</div>
        </div>
        <div class="tl-company">Orbital Labs</div>
        <ul class="tl-desc">
          <li>Built end-to-end SaaS analytics platform serving 200+ enterprise clients globally</li>
          <li>Reduced dashboard load time by 91% via intelligent caching and query optimization</li>
          <li>Integrated ML inference pipeline with 99.98% availability SLA</li>
        </ul>
        <div class="tl-tags">
          <span class="tl-tag">TypeScript</span><span class="tl-tag">React</span><span class="tl-tag">PostgreSQL</span>
          <span class="tl-tag">Redis</span><span class="tl-tag">AWS</span>
        </div>
      </div>
      <div class="timeline-item fade-in">
        <div class="tl-header">
          <div class="tl-role">Security Researcher</div>
          <div class="tl-date">2018 → 2020</div>
        </div>
        <div class="tl-company">CipherCore Security</div>
        <ul class="tl-desc">
          <li>Discovered and responsibly disclosed 14 CVEs across major cloud providers</li>
          <li>Developed automated vulnerability scanner adopted by 3 Fortune 500 companies</li>
          <li>Spoke at DEF CON 28 on zero-day exploitation techniques in containerized environments</li>
        </ul>
        <div class="tl-tags">
          <span class="tl-tag">Python</span><span class="tl-tag">C/C++</span><span class="tl-tag">Reverse Eng.</span>
          <span class="tl-tag">Burp Suite</span><span class="tl-tag">Ghidra</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="container">
    <div class="section-header fade-in">
      <div>
        <div class="section-tag">// 04. BUILDS</div>
        <div class="section-title">PROJECT <span class="accent">ARCHIVE</span></div>
      </div>
      <div class="section-line"></div>
    </div>
    <div class="projects-grid" id="projects-grid"></div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="container">
    <div class="section-header fade-in">
      <div>
        <div class="section-tag">// 05. CONNECT</div>
        <div class="section-title">GET IN <span class="accent">TOUCH</span></div>
      </div>
      <div class="section-line"></div>
    </div>
    <div class="contact-layout">
      <div class="contact-info fade-in">
        <h3>Let's Build<br>Something.</h3>
        <p>Available for freelance work, consulting, and full-time positions. If you have an interesting problem that needs solving, reach out via the terminal or the links below.</p>
        <div class="contact-links">
          <a href="mailto:alex@devbox.io" class="contact-link">
            <span class="contact-link-icon">✉</span>
            alex@devbox.io
          </a>
          <a href="#" class="contact-link">
            <span class="contact-link-icon">⌥</span>
            github.com/alexmorgan
          </a>
          <a href="#" class="contact-link">
            <span class="contact-link-icon">◈</span>
            linkedin.com/in/alexmorgan
          </a>
          <a href="#" class="contact-link">
            <span class="contact-link-icon">◎</span>
            twitter.com/alexmorgan_dev
          </a>
        </div>
      </div>

      <div class="fade-in">
        <div class="contact-terminal">
          <div class="ct-titlebar">
            <div class="term-dot r"></div>
            <div class="term-dot y"></div>
            <div class="term-dot g"></div>
            <div class="ct-title">contact_terminal v1.0.0</div>
          </div>
          <div class="ct-body" id="ct-body">
            <div class="ct-output g">System ready. Type <span style="color:var(--cyan)">help</span> for available commands.</div>
            <div class="ct-output dim">─────────────────────────────────────</div>
          </div>
          <div class="ct-input-line">
            <span class="ct-prompt">visitor@devbox:~$</span>
            <input type="text" id="ct-input" placeholder="enter command..." autocomplete="off" spellcheck="false">
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="container">
    <span>ALEX_MORGAN</span> // All systems operational // Built with <span>♥</span> + caffeine // <span id="footer-year"></span>
  </div>
</footer>

<script>
// ─── CURSOR ───────────────────────────────────────────────────
const cursor = document.getElementById('cursor');
document.addEventListener('mousemove', e => {
  cursor.style.left = e.clientX + 'px';
  cursor.style.top = e.clientY + 'px';
});
document.addEventListener('mousedown', () => cursor.style.transform = 'translate(-50%,-50%) scale(0.7)');
document.addEventListener('mouseup', () => cursor.style.transform = 'translate(-50%,-50%) scale(1)');

// ─── CLOCK ────────────────────────────────────────────────────
function updateClock() {
  const n = new Date();
  document.getElementById('nav-clock').textContent =
    [n.getHours(), n.getMinutes(), n.getSeconds()]
    .map(v => String(v).padStart(2,'0')).join(':');
}
setInterval(updateClock, 1000);
updateClock();
document.getElementById('footer-year').textContent = new Date().getFullYear();

// ─── BIOS BOOT ────────────────────────────────────────────────
const biosLines = [
  { text: 'DEV_BIOS Version 2.4.1  Copyright (C) 2024', cls: 'white', delay: 0 },
  { text: 'CPU: INTEL CORE i9-13900K @ 5.80GHz  [VERIFIED]', cls: 'green', delay: 120 },
  { text: 'RAM: 128GB DDR5-6400  [OK]', cls: 'green', delay: 240 },
  { text: 'Storage: 8TB NVMe RAID-0  [OK]', cls: 'green', delay: 360 },
  { text: 'GPU: NVIDIA RTX 4090 24GB  [OK]', cls: 'green', delay: 480 },
  { text: '', cls: 'white', delay: 560 },
  { text: 'Initializing kernel modules...', cls: 'dim', delay: 640 },
  { text: '[    0.000000] Booting Linux kernel 6.6.0-dev', cls: 'dim', delay: 760 },
  { text: '[    0.124391] NET: Registered PF_INET6 protocol family', cls: 'dim', delay: 820 },
  { text: '[    0.281047] Firewall: ACTIVE — 0 threats detected', cls: 'green', delay: 900 },
  { text: '[    0.412882] Encryption: AES-256-GCM enabled', cls: 'cyan', delay: 980 },
  { text: '', cls: 'white', delay: 1050 },
  { text: 'Loading user profile: alex_morgan', cls: 'amber', delay: 1130 },
  { text: 'Mounting filesystem... [████████████] 100%', cls: 'green', delay: 1300 },
  { text: '', cls: 'white', delay: 1380 },
  { text: 'SYSTEM BOOT SUCCESSFUL — WELCOME BACK, ALEX', cls: 'green', delay: 1500 },
];

const biosContainer = document.getElementById('bios-lines');
let biosComplete = false;

biosLines.forEach(({text, cls, delay}) => {
  setTimeout(() => {
    const div = document.createElement('div');
    div.className = `bios-line ${cls}`;
    div.textContent = text;
    biosContainer.appendChild(div);
    biosContainer.scrollTop = biosContainer.scrollHeight;
  }, delay);
});

setTimeout(() => {
  const bios = document.getElementById('bios');
  bios.classList.add('fade-out');
  document.getElementById('navbar').style.opacity = '1';
  setTimeout(() => { bios.style.display = 'none'; }, 600);

  // Show hero terminal
  const term = document.querySelector('.hero-terminal');
  term.style.opacity = '1';
  term.style.transform = 'none';

  // Start typing
  startHeroTyping();

  // Show CTA
  document.querySelector('.hero-cta').style.opacity = '1';
}, 2200);

// ─── HERO TYPING ─────────────────────────────────────────────
const sequences = [
  { cmd: 'whoami', output: ['alex_morgan // systems_engineer', '> clearance: LEVEL_5', '> status: AVAILABLE_FOR_HIRE'], delay: 60 },
];

function typeText(el, text, speed, cb) {
  let i = 0;
  function next() {
    if (i < text.length) {
      el.textContent += text[i++];
      setTimeout(next, speed + Math.random() * 30);
    } else if (cb) cb();
  }
  next();
}

function startHeroTyping() {
  const cmdEl = document.getElementById('hero-cmd');
  const outputEl = document.getElementById('hero-output');
  const cursorEl = document.getElementById('hero-cursor');
  const seq = sequences[0];

  setTimeout(() => {
    typeText(cmdEl, seq.cmd, 60, () => {
      cursorEl.style.display = 'none';
      setTimeout(() => {
        seq.output.forEach((line, i) => {
          setTimeout(() => {
            const d = document.createElement('div');
            d.style.color = i === 0 ? 'var(--cyan)' : i === 2 ? 'var(--amber)' : 'var(--text-dim)';
            d.style.fontSize = '12px';
            d.textContent = line;
            outputEl.appendChild(d);
          }, i * 200);
        });
      }, 300);
    });
  }, 500);
}

// ─── SKILLS DATA ─────────────────────────────────────────────
const skills = [
  { cat: 'LANG', name: 'Rust', level: 95, code: 'rs' },
  { cat: 'LANG', name: 'TypeScript', level: 92, code: 'ts' },
  { cat: 'LANG', name: 'Python', level: 90, code: 'py' },
  { cat: 'LANG', name: 'C/C++', level: 82, code: 'cpp' },
  { cat: 'LANG', name: 'Go', level: 78, code: 'go' },
  { cat: 'FRONT', name: 'React / Next.js', level: 93, code: 'jsx' },
  { cat: 'BACK', name: 'Node.js', level: 89, code: 'js' },
  { cat: 'BACK', name: 'PostgreSQL', level: 85, code: 'sql' },
  { cat: 'INFRA', name: 'Kubernetes', level: 88, code: 'k8s' },
  { cat: 'INFRA', name: 'Terraform', level: 84, code: 'tf' },
  { cat: 'SEC', name: 'Penetration Testing', level: 91, code: 'sec' },
  { cat: 'SEC', name: 'Cryptography', level: 80, code: 'sec' },
];

const grid = document.getElementById('skills-grid');
skills.forEach(s => {
  const card = document.createElement('div');
  card.className = 'skill-card fade-in';
  card.innerHTML = `
    <div class="skill-tag">.${s.code}</div>
    <div class="skill-cat">${s.cat}</div>
    <div class="skill-name">${s.name}</div>
    <div class="skill-bar"><div class="skill-bar-fill" style="width:${s.level}%"></div></div>
    <div class="skill-level"><span>${s.level}%</span><span style="color:var(--text-dim)">${'▓'.repeat(Math.floor(s.level/10))}${'░'.repeat(10-Math.floor(s.level/10))}</span></div>
  `;
  grid.appendChild(card);
});

// ─── PROJECTS DATA ────────────────────────────────────────────
const projects = [
  {
    id: 'PRJ_001',
    name: 'NullTrace VPN',
    desc: 'Zero-knowledge VPN infrastructure built on WireGuard. Custom routing protocol with obfuscation layer. No-log architecture with 99.99% uptime across 40 global nodes.',
    stack: ['Rust', 'WireGuard', 'eBPF', 'Go', 'Terraform'],
    featured: true,
    gh: '#', demo: '#'
  },
  {
    id: 'PRJ_002',
    name: 'Axiom DB',
    desc: 'Distributed time-series database with columnar storage engine. SIMD-accelerated query processing with 10x performance over InfluxDB on identical hardware.',
    stack: ['C++', 'LLVM', 'RocksDB', 'gRPC', 'CMake'],
    featured: false,
    gh: '#', demo: null
  },
  {
    id: 'PRJ_003',
    name: 'Ghost Shell',
    desc: 'Polymorphic terminal emulator with AI-assisted command prediction. Sandboxed execution environment with real-time threat analysis and session recording.',
    stack: ['Rust', 'WebAssembly', 'React', 'OpenAI API'],
    featured: true,
    gh: '#', demo: '#'
  },
  {
    id: 'PRJ_004',
    name: 'SignalFlow',
    desc: 'Real-time streaming analytics platform processing 500K events/sec. Visual pipeline builder with sub-100ms end-to-end latency guarantee.',
    stack: ['TypeScript', 'Kafka', 'Flink', 'ClickHouse'],
    featured: false,
    gh: '#', demo: '#'
  },
  {
    id: 'PRJ_005',
    name: 'Recon-X',
    desc: 'Automated OSINT framework for security researchers. Modular plugin architecture covering 200+ data sources with ML-based entity resolution.',
    stack: ['Python', 'Scrapy', 'Neo4j', 'FastAPI', 'Docker'],
    featured: false,
    gh: '#', demo: null
  },
  {
    id: 'PRJ_006',
    name: 'MemEx',
    desc: 'Distributed in-memory cache with automatic sharding and consistent hashing. Drop-in Redis replacement with 3x throughput and zero-downtime failover.',
    stack: ['Rust', 'Tokio', 'RESP3', 'Raft'],
    featured: false,
    gh: '#', demo: '#'
  },
];

const projGrid = document.getElementById('projects-grid');
projects.forEach(p => {
  const card = document.createElement('div');
  card.className = 'project-card fade-in';
  card.innerHTML = `
    ${p.featured ? '<div class="featured-badge">★ Featured</div>' : ''}
    <div class="project-id">${p.id}</div>
    <div class="project-name">${p.name}</div>
    <div class="project-desc">${p.desc}</div>
    <div class="project-stack">${p.stack.map(t=>`<span class="stack-tag">${t}</span>`).join('')}</div>
    <div class="project-links">
      <a href="${p.gh}" class="proj-link">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.3 3.44 9.8 8.2 11.37.6.1.82-.26.82-.57v-2.02c-3.34.72-4.04-1.61-4.04-1.61-.55-1.39-1.34-1.76-1.34-1.76-1.09-.74.08-.73.08-.73 1.2.09 1.84 1.24 1.84 1.24 1.07 1.83 2.81 1.3 3.5 1 .1-.78.42-1.3.76-1.6-2.67-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.14-.3-.54-1.52.1-3.18 0 0 1.01-.32 3.3 1.23a11.5 11.5 0 0 1 3-.4c1.02 0 2.04.13 3 .4 2.28-1.55 3.29-1.23 3.29-1.23.65 1.66.24 2.88.12 3.18.77.84 1.23 1.91 1.23 3.22 0 4.61-2.81 5.63-5.48 5.92.43.37.81 1.1.81 2.22v3.29c0 .32.21.69.82.57C20.56 21.8 24 17.3 24 12 24 5.37 18.63 0 12 0z"/></svg>
        Source
      </a>
      ${p.demo ? `<a href="${p.demo}" class="proj-link"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>Live</a>` : ''}
    </div>
  `;
  projGrid.appendChild(card);
});

// ─── CONTACT TERMINAL ─────────────────────────────────────────
const ctInput = document.getElementById('ct-input');
const ctBody = document.getElementById('ct-body');

const commands = {
  help: () => [
    { text: 'Available commands:', cls: 'g' },
    { text: '  hello       — introduce yourself', cls: 'dim' },
    { text: '  email       — get contact email', cls: 'dim' },
    { text: '  hire        — check hire status', cls: 'dim' },
    { text: '  skills      — list top skills', cls: 'dim' },
    { text: '  projects    — recent projects', cls: 'dim' },
    { text: '  social      — social links', cls: 'dim' },
    { text: '  clear       — clear terminal', cls: 'dim' },
    { text: '  exit        — close terminal', cls: 'dim' },
  ],
  hello: () => [
    { text: 'Hello! Thanks for stopping by.', cls: 'c' },
    { text: "I'm Alex — a systems engineer & security researcher.", cls: '' },
    { text: "Always happy to talk about interesting problems.", cls: '' },
  ],
  email: () => [
    { text: 'PRIMARY: alex@devbox.io', cls: 'g' },
    { text: 'WORK:    alex.morgan@nexusdynamics.com', cls: 'g' },
    { text: 'PGP KEY: 0xDEAD BEEF CAFE 1337', cls: 'dim' },
  ],
  hire: () => [
    { text: 'HIRE STATUS: OPEN', cls: 'g' },
    { text: '  Freelance:    ✓ AVAILABLE', cls: 'g' },
    { text: '  Consulting:   ✓ AVAILABLE', cls: 'g' },
    { text: '  Full-time:    ✓ OPEN TO OFFERS', cls: 'a' },
    { text: '  Remote only:  ✓ PREFERRED', cls: '' },
  ],
  skills: () => [
    { text: 'TOP SKILLS [by proficiency]:', cls: 'c' },
    ...['Rust 95%', 'TypeScript 92%', 'Python 90%', 'PenTest 91%', 'Kubernetes 88%'].map(
      (s,i) => ({ text: `  [${String(i+1).padStart(2,'0')}] ${s}`, cls: i < 3 ? 'g' : '' })
    ),
  ],
  projects: () => [
    { text: 'RECENT PROJECTS:', cls: 'c' },
    { text: '  [★] NullTrace VPN  — zero-knowledge vpn infra', cls: '' },
    { text: '  [★] Ghost Shell    — AI terminal emulator', cls: '' },
    { text: '      Axiom DB       — distributed time-series db', cls: 'dim' },
    { text: '      SignalFlow     — realtime streaming platform', cls: 'dim' },
  ],
  social: () => [
    { text: 'SOCIAL LINKS:', cls: 'c' },
    { text: '  GitHub:   github.com/alexmorgan', cls: 'g' },
    { text: '  LinkedIn: linkedin.com/in/alexmorgan', cls: 'c' },
    { text: '  Twitter:  @alexmorgan_dev', cls: 'c' },
    { text: '  DEF CON:  speaker_id=AM_2828', cls: 'a' },
  ],
  clear: () => {
    ctBody.innerHTML = '<div class="ct-output g">Terminal cleared. Type <span style="color:var(--cyan)">help</span> for commands.</div>';
    return null;
  },
  exit: () => {
    setTimeout(() => {
      ctBody.innerHTML = '<div class="ct-output a">Session terminated. Thanks for visiting!</div>';
    }, 300);
    return [{ text: 'Closing session...', cls: 'r' }];
  },
};

function ctPrint(lines) {
  if (!lines) return;
  lines.forEach(({text, cls}, i) => {
    setTimeout(() => {
      const d = document.createElement('div');
      d.className = `ct-output ${cls}`;
      d.innerHTML = text;
      ctBody.appendChild(d);
      ctBody.scrollTop = ctBody.scrollHeight;
    }, i * 40);
  });
}

ctInput.addEventListener('keydown', e => {
  if (e.key !== 'Enter') return;
  const val = ctInput.value.trim().toLowerCase();
  if (!val) return;

  const d = document.createElement('div');
  d.className = 'ct-output';
  d.innerHTML = `<span style="color:var(--green)">visitor@devbox:~$</span> <span style="color:var(--cyan)">${val}</span>`;
  ctBody.appendChild(d);

  if (commands[val]) {
    const result = commands[val]();
    ctPrint(result);
  } else {
    ctPrint([{ text: `command not found: ${val}. Type 'help' for commands.`, cls: 'r' }]);
  }

  ctInput.value = '';
  ctBody.scrollTop = ctBody.scrollHeight;
});

// ─── INTERSECTION OBSERVER ────────────────────────────────────
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      // Animate skill bars
      const bars = entry.target.querySelectorAll('.skill-bar-fill');
      bars.forEach(bar => setTimeout(() => bar.classList.add('animated'), 100));
    }
  });
}, { threshold: 0.12 });

document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

// ─── NOISE ANIMATION ─────────────────────────────────────────
// subtle flicker on random skill cards
setInterval(() => {
  const cards = document.querySelectorAll('.skill-card');
  if (!cards.length) return;
  const card = cards[Math.floor(Math.random() * cards.length)];
  card.style.borderColor = 'var(--cyan)';
  setTimeout(() => card.style.borderColor = '', 100);
}, 3000);
</script>
</body>
</html>
