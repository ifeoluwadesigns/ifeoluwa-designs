<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ifeoluwa Designs</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --ink: #0e0d0b;
    --cream: #f5f0e8;
    --gold: #c9a84c;
    --rust: #c2481a;
    --sage: #4a6741;
    --warm-grey: #bbb5aa;
  }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'Cormorant Garamond', Georgia, serif;
    background: var(--cream);
    color: var(--ink);
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    position: fixed;
    width: 12px; height: 12px;
    background: var(--gold);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transition: transform 0.15s ease, background 0.2s;
    transform: translate(-50%, -50%);
  }
  .cursor-ring {
    position: fixed;
    width: 36px; height: 36px;
    border: 1px solid var(--gold);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9998;
    transition: transform 0.35s ease, width 0.3s, height 0.3s, opacity 0.3s;
    transform: translate(-50%, -50%);
    opacity: 0.6;
  }
  body:hover .cursor { opacity: 1; }

  /* Noise overlay */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 10000;
    opacity: 0.35;
  }

  /* ── NAV ── */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.6rem 4rem;
    mix-blend-mode: multiply;
  }
  .nav-logo {
    font-family: 'Space Mono', monospace;
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--ink);
  }
  .nav-links {
    display: flex;
    gap: 2.5rem;
    list-style: none;
  }
  .nav-links a {
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--ink);
    text-decoration: none;
    position: relative;
  }
  .nav-links a::after {
    content: '';
    position: absolute;
    left: 0; bottom: -3px;
    width: 0; height: 1px;
    background: var(--gold);
    transition: width 0.3s ease;
  }
  .nav-links a:hover::after { width: 100%; }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    position: relative;
    overflow: hidden;
  }

  .hero-left {
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    padding: 12rem 4rem 6rem;
    position: relative;
    z-index: 2;
  }

  .hero-eyebrow {
    font-family: 'Space Mono', monospace;
    font-size: 0.62rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--rust);
    margin-bottom: 1.5rem;
    opacity: 0;
    animation: fadeUp 0.8s 0.3s forwards;
  }

  .hero-title {
    font-size: clamp(4rem, 8vw, 8.5rem);
    font-weight: 300;
    line-height: 0.92;
    letter-spacing: -0.02em;
    color: var(--ink);
    margin-bottom: 2.5rem;
    opacity: 0;
    animation: fadeUp 0.9s 0.5s forwards;
  }
  .hero-title em {
    font-style: italic;
    color: var(--gold);
  }

  .hero-desc {
    font-size: 1.15rem;
    font-weight: 300;
    line-height: 1.75;
    color: #5a5550;
    max-width: 400px;
    margin-bottom: 3rem;
    opacity: 0;
    animation: fadeUp 0.9s 0.7s forwards;
  }

  .hero-cta {
    display: inline-flex;
    align-items: center;
    gap: 1rem;
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--cream);
    background: var(--ink);
    text-decoration: none;
    padding: 1.1rem 2.2rem;
    transition: background 0.3s, color 0.3s;
    opacity: 0;
    animation: fadeUp 0.9s 0.9s forwards;
  }
  .hero-cta:hover { background: var(--gold); color: var(--ink); }
  .hero-cta-arrow { transition: transform 0.3s; }
  .hero-cta:hover .hero-cta-arrow { transform: translateX(5px); }

  .hero-right {
    position: relative;
    overflow: hidden;
  }

  .hero-shape {
    position: absolute;
    inset: 0;
    background: var(--ink);
    clip-path: polygon(15% 0%, 100% 0%, 100% 100%, 0% 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }

  .hero-shape::before {
    content: '';
    position: absolute;
    width: 450px; height: 450px;
    border-radius: 50%;
    background: radial-gradient(circle, var(--gold) 0%, transparent 70%);
    opacity: 0.12;
    animation: pulse 6s ease-in-out infinite;
  }

  .hero-pattern {
    position: absolute;
    inset: 0;
    background-image:
      repeating-linear-gradient(
        45deg,
        transparent,
        transparent 60px,
        rgba(201,168,76,0.04) 60px,
        rgba(201,168,76,0.04) 61px
      );
  }

  .hero-monogram {
    font-family: 'Cormorant Garamond', serif;
    font-size: 22vw;
    font-weight: 300;
    font-style: italic;
    color: rgba(201,168,76,0.08);
    position: absolute;
    line-height: 1;
    letter-spacing: -0.05em;
    user-select: none;
    animation: slowFloat 8s ease-in-out infinite;
  }

  .hero-badge {
    position: absolute;
    bottom: 3rem;
    right: 3rem;
    width: 110px; height: 110px;
    border: 1px solid rgba(201,168,76,0.4);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: var(--gold);
    font-family: 'Space Mono', monospace;
    font-size: 0.5rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    line-height: 1.6;
    animation: spin 20s linear infinite;
  }

  .hero-scroll {
    position: absolute;
    bottom: 3rem;
    left: 4rem;
    display: flex;
    align-items: center;
    gap: 1rem;
    font-family: 'Space Mono', monospace;
    font-size: 0.55rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--warm-grey);
    opacity: 0;
    animation: fadeUp 1s 1.2s forwards;
  }
  .scroll-line {
    width: 50px; height: 1px;
    background: var(--warm-grey);
    position: relative;
    overflow: hidden;
  }
  .scroll-line::after {
    content: '';
    position: absolute;
    left: -100%; top: 0;
    width: 100%; height: 100%;
    background: var(--gold);
    animation: scanline 2s ease-in-out infinite;
  }

  /* ── MARQUEE ── */
  .marquee-strip {
    background: var(--gold);
    overflow: hidden;
    padding: 0.85rem 0;
    position: relative;
    z-index: 2;
  }
  .marquee-inner {
    display: flex;
    width: max-content;
    animation: marquee 18s linear infinite;
    gap: 0;
  }
  .marquee-item {
    font-family: 'Space Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--ink);
    padding: 0 2.5rem;
    white-space: nowrap;
  }
  .marquee-dot {
    color: var(--ink);
    opacity: 0.4;
  }

  /* ── SERVICES ── */
  .section { padding: 8rem 4rem; }
  .section-label {
    font-family: 'Space Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--rust);
    margin-bottom: 1rem;
  }
  .section-title {
    font-size: clamp(2.8rem, 5vw, 5rem);
    font-weight: 300;
    line-height: 1.05;
    letter-spacing: -0.02em;
    margin-bottom: 4rem;
    max-width: 600px;
  }
  .section-title em { font-style: italic; color: var(--gold); }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0;
    border-top: 1px solid rgba(14,13,11,0.12);
  }
  .service-card {
    padding: 3rem 2.5rem;
    border-right: 1px solid rgba(14,13,11,0.12);
    position: relative;
    overflow: hidden;
    transition: background 0.4s;
  }
  .service-card:last-child { border-right: none; }
  .service-card::before {
    content: '';
    position: absolute;
    bottom: 0; left: 0;
    width: 100%; height: 0;
    background: var(--ink);
    transition: height 0.5s cubic-bezier(0.77,0,0.175,1);
    z-index: 0;
  }
  .service-card:hover::before { height: 100%; }
  .service-card > * { position: relative; z-index: 1; }
  .service-card:hover .service-number,
  .service-card:hover .service-name,
  .service-card:hover .service-desc { color: var(--cream); }
  .service-card:hover .service-icon { border-color: var(--gold); color: var(--gold); }

  .service-number {
    font-family: 'Space Mono', monospace;
    font-size: 0.58rem;
    letter-spacing: 0.2em;
    color: var(--warm-grey);
    margin-bottom: 2rem;
    transition: color 0.4s;
  }
  .service-icon {
    width: 52px; height: 52px;
    border: 1px solid rgba(14,13,11,0.2);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 2rem;
    font-size: 1.4rem;
    transition: border-color 0.4s, color 0.4s;
  }
  .service-name {
    font-size: 1.6rem;
    font-weight: 400;
    margin-bottom: 1rem;
    line-height: 1.2;
    transition: color 0.4s;
  }
  .service-desc {
    font-size: 0.95rem;
    font-weight: 300;
    line-height: 1.75;
    color: #5a5550;
    transition: color 0.4s;
  }

  /* ── ABOUT / SPLIT ── */
  .about-section {
    display: grid;
    grid-template-columns: 1fr 1fr;
    min-height: 80vh;
  }
  .about-visual {
    background: var(--sage);
    position: relative;
    overflow: hidden;
    min-height: 500px;
  }
  .about-visual::before {
    content: '';
    position: absolute;
    top: -100px; right: -100px;
    width: 500px; height: 500px;
    border-radius: 50%;
    background: rgba(201,168,76,0.15);
    filter: blur(60px);
  }
  .about-geo {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
  }
  .about-geo svg { overflow: visible; }
  .about-text {
    padding: 7rem 5rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
    background: var(--cream);
  }
  .about-pull {
    font-size: 1.55rem;
    font-style: italic;
    font-weight: 300;
    line-height: 1.55;
    color: var(--ink);
    border-left: 3px solid var(--gold);
    padding-left: 2rem;
    margin-bottom: 2.5rem;
  }
  .about-body {
    font-size: 1.05rem;
    font-weight: 300;
    line-height: 1.85;
    color: #5a5550;
    margin-bottom: 3rem;
  }
  .stats-row {
    display: flex;
    gap: 3rem;
    border-top: 1px solid rgba(14,13,11,0.12);
    padding-top: 2.5rem;
  }
  .stat-num {
    font-size: 2.8rem;
    font-weight: 300;
    color: var(--gold);
    line-height: 1;
    display: block;
  }
  .stat-label {
    font-family: 'Space Mono', monospace;
    font-size: 0.55rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--warm-grey);
    margin-top: 0.4rem;
    display: block;
  }

  /* ── PORTFOLIO ── */
  .portfolio-section { background: var(--ink); color: var(--cream); padding: 8rem 4rem; }
  .portfolio-section .section-label { color: var(--gold); }
  .portfolio-section .section-title { color: var(--cream); }
  .portfolio-section .section-title em { color: var(--gold); }

  .portfolio-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr;
    grid-template-rows: auto auto;
    gap: 1.5rem;
  }
  .port-card {
    position: relative;
    overflow: hidden;
    cursor: pointer;
    background: #1a1916;
  }
  .port-card:first-child {
    grid-row: 1 / 3;
  }
  .port-card-inner {
    padding-top: 75%;
    position: relative;
  }
  .port-card:first-child .port-card-inner { padding-top: 130%; }
  .port-visual {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: transform 0.7s cubic-bezier(0.77,0,0.175,1);
  }
  .port-card:hover .port-visual { transform: scale(1.06); }
  .port-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(14,13,11,0.92) 0%, transparent 50%);
    opacity: 0;
    transition: opacity 0.4s;
    display: flex;
    align-items: flex-end;
    padding: 2rem;
  }
  .port-card:hover .port-overlay { opacity: 1; }
  .port-info { }
  .port-cat {
    font-family: 'Space Mono', monospace;
    font-size: 0.55rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 0.5rem;
  }
  .port-title {
    font-size: 1.25rem;
    font-weight: 300;
    color: var(--cream);
  }

  /* Portfolio card backgrounds */
  .pc1 { background: linear-gradient(135deg, #1a3a2a, #2d5a3d); }
  .pc2 { background: linear-gradient(135deg, #3a1a0a, #7a3520); }
  .pc3 { background: linear-gradient(135deg, #1a1a3a, #2d2d6a); }
  .pc4 { background: linear-gradient(135deg, #3a301a, #6a5520); }
  .pc5 { background: linear-gradient(135deg, #2a1a3a, #5a2d6a); }

  .pc-shape {
    opacity: 0.4;
  }

  /* ── PROCESS ── */
  .process-section { padding: 8rem 4rem; }
  .process-steps {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0;
    margin-top: 5rem;
    border-top: 1px solid rgba(14,13,11,0.12);
  }
  .process-step {
    padding: 3rem 2rem 3rem 0;
    border-right: 1px solid rgba(14,13,11,0.12);
    padding-right: 2rem;
    position: relative;
  }
  .process-step:last-child { border-right: none; padding-right: 0; }
  .process-step-num {
    font-size: 5rem;
    font-weight: 300;
    color: rgba(14,13,11,0.06);
    line-height: 1;
    font-style: italic;
    margin-bottom: 1.5rem;
  }
  .process-step-title {
    font-size: 1.4rem;
    font-weight: 400;
    margin-bottom: 1rem;
  }
  .process-step-desc {
    font-size: 0.95rem;
    font-weight: 300;
    line-height: 1.8;
    color: #5a5550;
  }

  /* ── CONTACT / CTA ── */
  .cta-section {
    background: var(--gold);
    padding: 8rem 4rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }
  .cta-title {
    font-size: clamp(3rem, 5vw, 5.5rem);
    font-weight: 300;
    line-height: 1.05;
    letter-spacing: -0.02em;
    color: var(--ink);
  }
  .cta-title em { font-style: italic; }
  .cta-right { display: flex; flex-direction: column; gap: 1.5rem; }
  .cta-detail {
    font-family: 'Space Mono', monospace;
    font-size: 0.62rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: rgba(14,13,11,0.55);
  }
  .cta-value {
    font-size: 1.2rem;
    font-weight: 300;
    color: var(--ink);
    text-decoration: none;
    border-bottom: 1px solid rgba(14,13,11,0.25);
    padding-bottom: 0.5rem;
    transition: border-color 0.3s;
    display: inline-block;
  }
  .cta-value:hover { border-color: var(--ink); }
  .cta-btn {
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--cream);
    background: var(--ink);
    text-decoration: none;
    padding: 1.1rem 2.2rem;
    display: inline-block;
    margin-top: 1rem;
    transition: background 0.3s;
    align-self: flex-start;
  }
  .cta-btn:hover { background: var(--rust); }

  /* ── FOOTER ── */
  footer {
    background: var(--ink);
    padding: 3rem 4rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1.5rem;
  }
  .footer-logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-style: italic;
    font-weight: 300;
    color: var(--cream);
  }
  .footer-logo span { color: var(--gold); }
  .footer-links {
    display: flex;
    gap: 2rem;
    list-style: none;
  }
  .footer-links a {
    font-family: 'Space Mono', monospace;
    font-size: 0.55rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--warm-grey);
    text-decoration: none;
    transition: color 0.3s;
  }
  .footer-links a:hover { color: var(--gold); }
  .footer-copy {
    font-family: 'Space Mono', monospace;
    font-size: 0.52rem;
    letter-spacing: 0.12em;
    color: rgba(187,181,170,0.45);
    text-transform: uppercase;
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(28px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  @keyframes slowFloat {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-18px); }
  }
  @keyframes spin {
    from { transform: rotate(0deg); }
    to   { transform: rotate(360deg); }
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); opacity: 0.12; }
    50% { transform: scale(1.15); opacity: 0.2; }
  }
  @keyframes marquee {
    from { transform: translateX(0); }
    to   { transform: translateX(-50%); }
  }
  @keyframes scanline {
    0% { left: -100%; }
    100% { left: 100%; }
  }

  /* ── REVEAL ── */
  .reveal {
    opacity: 0;
    transform: translateY(32px);
    transition: opacity 0.85s cubic-bezier(0.22,1,0.36,1), transform 0.85s cubic-bezier(0.22,1,0.36,1);
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }

  @media (max-width: 900px) {
    nav { padding: 1.4rem 2rem; }
    .hero { grid-template-columns: 1fr; }
    .hero-right { display: none; }
    .hero-left { padding: 10rem 2rem 5rem; }
    .section { padding: 5rem 2rem; }
    .services-grid { grid-template-columns: 1fr; }
    .service-card { border-right: none; border-bottom: 1px solid rgba(14,13,11,0.12); }
    .about-section { grid-template-columns: 1fr; }
    .about-visual { min-height: 300px; }
    .about-text { padding: 4rem 2rem; }
    .portfolio-grid { grid-template-columns: 1fr 1fr; }
    .port-card:first-child { grid-column: 1 / 3; grid-row: auto; }
    .process-steps { grid-template-columns: 1fr 1fr; }
    .cta-section { grid-template-columns: 1fr; padding: 5rem 2rem; }
    footer { padding: 2rem; flex-direction: column; text-align: center; }
  }
</style>
</head>
<body>

<!-- Custom Cursor -->
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursor-ring"></div>

<!-- Nav -->
<nav>
  <div class="nav-logo">Ifeoluwa Designs</div>
  <ul class="nav-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#about">Studio</a></li>
    <li><a href="#portfolio">Work</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- Hero -->
<section class="hero">
  <div class="hero-left">
    <p class="hero-eyebrow">✦ Ondo City-based graphic design studio</p>
    <h1 class="hero-title">
      Design that<br><em>speaks</em><br>without words
    </h1>
    <p class="hero-desc">Crafting visual identities, print and digital experiences that resonate — with purpose, with beauty, with intention.</p>
    <a href="#contact" class="hero-cta">
      Start a project <span class="hero-cta-arrow">→</span>
    </a>
    <div class="hero-scroll">
      <span class="scroll-line"></span>
      <span>Scroll to explore</span>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-shape">
      <div class="hero-pattern"></div>
      <div class="hero-monogram">ID</div>
      <div class="hero-badge">
        Creative<br>Studio<br>✦<br>Est. 2019
      </div>
    </div>
  </div>
</section>

<!-- Marquee -->
<div class="marquee-strip">
  <div class="marquee-inner">
    <span class="marquee-item">Brand Identity</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Visual Design</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Print & Packaging</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Motion Graphics</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Social Media Design</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Logo Design</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">UI/UX Design</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Brand Identity</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Visual Design</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Print & Packaging</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Motion Graphics</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Social Media Design</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">Logo Design</span><span class="marquee-dot">◆</span>
    <span class="marquee-item">UI/UX Design</span><span class="marquee-dot">◆</span>
  </div>
</div>

<!-- Services -->
<section class="section" id="services">
  <p class="section-label reveal">What we offer</p>
  <h2 class="section-title reveal reveal-delay-1">Services <em>built</em><br>for your vision</h2>
  <div class="services-grid">
    <div class="service-card reveal">
      <p class="service-number">01</p>
      <div class="service-icon">◈</div>
      <h3 class="service-name">Brand Identity</h3>
      <p class="service-desc">Complete visual systems — logos, palettes, typography, guidelines — that give your brand a soul and a voice.</p>
    </div>
    <div class="service-card reveal reveal-delay-1">
      <p class="service-number">02</p>
      <div class="service-icon">⬡</div>
      <h3 class="service-name">Print & Packaging</h3>
      <p class="service-desc">Flyers, banners, packaging, menus, and marketing collateral designed to stop eyes and hold attention.</p>
    </div>
    <div class="service-card reveal reveal-delay-2">
      <p class="service-number">03</p>
      <div class="service-icon">◎</div>
      <h3 class="service-name">Digital & Social</h3>
      <p class="service-desc">Scroll-stopping social graphics, digital ads, and presentation decks that perform as well as they look.</p>
    </div>
  </div>
</section>

<!-- About -->
<section class="about-section" id="about">
  <div class="about-visual">
    <div class="about-geo">
      <svg width="320" height="320" viewBox="0 0 320 320">
        <circle cx="160" cy="160" r="130" fill="none" stroke="rgba(201,168,76,0.25)" stroke-width="1"/>
        <circle cx="160" cy="160" r="90" fill="none" stroke="rgba(201,168,76,0.18)" stroke-width="1"/>
        <circle cx="160" cy="160" r="50" fill="none" stroke="rgba(201,168,76,0.35)" stroke-width="1"/>
        <polygon points="160,30 290,235 30,235" fill="none" stroke="rgba(201,168,76,0.2)" stroke-width="1"/>
        <polygon points="160,290 30,85 290,85" fill="none" stroke="rgba(201,168,76,0.15)" stroke-width="1"/>
        <circle cx="160" cy="160" r="6" fill="rgba(201,168,76,0.7)"/>
        <line x1="160" y1="30" x2="160" y2="290" stroke="rgba(201,168,76,0.1)" stroke-width="1"/>
        <line x1="30" y1="160" x2="290" y2="160" stroke="rgba(201,168,76,0.1)" stroke-width="1"/>
        <text x="160" y="170" text-anchor="middle" font-family="Cormorant Garamond, serif" font-size="72" font-style="italic" font-weight="300" fill="rgba(201,168,76,0.18)">ID</text>
      </svg>
    </div>
  </div>
  <div class="about-text">
    <p class="section-label reveal">The studio</p>
    <div class="about-pull reveal reveal-delay-1">
      "Good design doesn't whisper — it resonates long after the first glance."
    </div>
    <p class="about-body reveal reveal-delay-2">
      Ifeoluwa Designs is a creative studio rooted in Lagos, Nigeria. We partner with brands, entrepreneurs, and organisations to build distinctive visual languages that capture who they are and who they aspire to be.<br><br>
      Every project starts with deep listening. We don't impose aesthetics — we excavate the story already inside your brand and give it form.
    </p>
    <div class="stats-row reveal reveal-delay-3">
      <div>
        <span class="stat-num">120+</span>
        <span class="stat-label">Projects delivered</span>
      </div>
      <div>
        <span class="stat-num">6+</span>
        <span class="stat-label">Years of craft</span>
      </div>
      <div>
        <span class="stat-num">40+</span>
        <span class="stat-label">Happy clients</span>
      </div>
    </div>
  </div>
</section>

<!-- Portfolio -->
<section class="portfolio-section" id="portfolio">
  <p class="section-label reveal">Selected work</p>
  <h2 class="section-title reveal reveal-delay-1">Projects we're <em>proud</em> of</h2>
  <div class="portfolio-grid">
    <div class="port-card reveal">
      <div class="port-card-inner">
        <div class="port-visual pc1">
          <svg width="260" height="260" viewBox="0 0 260 260" class="pc-shape">
            <rect x="30" y="30" width="200" height="200" fill="none" stroke="rgba(201,168,76,0.4)" stroke-width="1"/>
            <rect x="60" y="60" width="140" height="140" fill="rgba(201,168,76,0.08)"/>
            <text x="130" y="145" text-anchor="middle" font-family="Cormorant Garamond,serif" font-size="90" font-style="italic" font-weight="300" fill="rgba(255,255,255,0.15)">A</text>
            <circle cx="130" cy="130" r="45" fill="none" stroke="rgba(201,168,76,0.3)" stroke-width="1" stroke-dasharray="4 4"/>
          </svg>
        </div>
        <div class="port-overlay">
          <div class="port-info">
            <p class="port-cat">Brand Identity</p>
            <p class="port-title">Adire Heritage Co.</p>
          </div>
        </div>
      </div>
    </div>
    <div class="port-card reveal reveal-delay-1">
      <div class="port-card-inner">
        <div class="port-visual pc2">
          <svg width="140" height="140" viewBox="0 0 140 140" class="pc-shape">
            <polygon points="70,10 130,130 10,130" fill="none" stroke="rgba(255,200,100,0.35)" stroke-width="1.5"/>
            <circle cx="70" cy="85" r="28" fill="rgba(255,200,100,0.1)" stroke="rgba(255,200,100,0.3)" stroke-width="1"/>
          </svg>
        </div>
        <div class="port-overlay">
          <div class="port-info">
            <p class="port-cat">Packaging</p>
            <p class="port-title">Eko Spice Co.</p>
          </div>
        </div>
      </div>
    </div>
    <div class="port-card reveal reveal-delay-2">
      <div class="port-card-inner">
        <div class="port-visual pc3">
          <svg width="140" height="140" viewBox="0 0 140 140" class="pc-shape">
            <rect x="20" y="20" width="100" height="100" rx="50" fill="none" stroke="rgba(150,150,255,0.35)" stroke-width="1.5"/>
            <rect x="40" y="40" width="60" height="60" rx="5" fill="rgba(150,150,255,0.1)"/>
            <line x1="70" y1="20" x2="70" y2="120" stroke="rgba(150,150,255,0.2)" stroke-width="1"/>
            <line x1="20" y1="70" x2="120" y2="70" stroke="rgba(150,150,255,0.2)" stroke-width="1"/>
          </svg>
        </div>
        <div class="port-overlay">
          <div class="port-info">
            <p class="port-cat">UI/UX Design</p>
            <p class="port-title">Bloom Finance App</p>
          </div>
        </div>
      </div>
    </div>
    <div class="port-card reveal reveal-delay-1">
      <div class="port-card-inner">
        <div class="port-visual pc4">
          <svg width="140" height="140" viewBox="0 0 140 140" class="pc-shape">
            <circle cx="70" cy="70" r="55" fill="none" stroke="rgba(220,185,80,0.3)" stroke-width="1"/>
            <circle cx="70" cy="70" r="35" fill="none" stroke="rgba(220,185,80,0.45)" stroke-width="1" stroke-dasharray="3 3"/>
            <circle cx="70" cy="70" r="10" fill="rgba(220,185,80,0.3)"/>
          </svg>
        </div>
        <div class="port-overlay">
          <div class="port-info">
            <p class="port-cat">Logo Design</p>
            <p class="port-title">Solara Wellness</p>
          </div>
        </div>
      </div>
    </div>
    <div class="port-card reveal reveal-delay-2">
      <div class="port-card-inner">
        <div class="port-visual pc5">
          <svg width="140" height="140" viewBox="0 0 140 140" class="pc-shape">
            <rect x="15" y="15" width="110" height="110" fill="none" stroke="rgba(200,150,255,0.3)" stroke-width="1"/>
            <rect x="35" y="35" width="70" height="70" fill="none" stroke="rgba(200,150,255,0.25)" stroke-width="1" transform="rotate(45 70 70)"/>
            <circle cx="70" cy="70" r="15" fill="rgba(200,150,255,0.2)"/>
          </svg>
        </div>
        <div class="port-overlay">
          <div class="port-info">
            <p class="port-cat">Social Media</p>
            <p class="port-title">Lumina Events</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Process -->
<section class="process-section section">
  <p class="section-label reveal">How we work</p>
  <h2 class="section-title reveal reveal-delay-1">Our <em>creative</em><br>process</h2>
  <div class="process-steps">
    <div class="process-step reveal">
      <div class="process-step-num">01</div>
      <h3 class="process-step-title">Discover</h3>
      <p class="process-step-desc">We begin by listening deeply — your goals, your audience, your story. Strategy precedes every pixel.</p>
    </div>
    <div class="process-step reveal reveal-delay-1">
      <div class="process-step-num">02</div>
      <h3 class="process-step-title">Concept</h3>
      <p class="process-step-desc">Sketches, moodboards, and directions are explored until the right creative path emerges with clarity.</p>
    </div>
    <div class="process-step reveal reveal-delay-2">
      <div class="process-step-num">03</div>
      <h3 class="process-step-title">Refine</h3>
      <p class="process-step-desc">We craft and iterate together, shaping the work until every detail is exactly right — no cutting corners.</p>
    </div>
    <div class="process-step reveal reveal-delay-3">
      <div class="process-step-num">04</div>
      <h3 class="process-step-title">Deliver</h3>
      <p class="process-step-desc">Final files, brand guidelines, and ongoing support — everything you need to launch with confidence.</p>
    </div>
  </div>
</section>

<!-- CTA / Contact -->
<section class="cta-section" id="contact">
  <div>
    <p class="section-label" style="color:rgba(14,13,11,0.5)">Let's create together</p>
    <h2 class="cta-title">Ready to build something <em>remarkable?</em></h2>
  </div>
  <div class="cta-right">
    <div>
      <p class="cta-detail">Email</p>
      <a href="mailto:ifeoluwaaayomide5@gmail.com" class="cta-value">ifeoluwaaayomide5@gmail.com</a>
    </div>
    <div>
      <p class="cta-detail">WhatsApp / Phone</p>
      <a href="tel:+2348077746284" class="cta-value">+234 807 774 6284</a>
    </div>
    <div>
      <p class="cta-detail">Based in</p>
      <span class="cta-value" style="cursor:default">Ondo City, Nigeria ✦ Available worldwide</span>
    </div>
    <a href="mailto:ifeoluwaaayomide5@gmail.com" class="cta-btn">Send a message →</a>
  </div>
</section>

<!-- Footer -->
<footer>
  <div class="footer-logo">Ifeoluwa <span>Designs</span></div>
  <ul class="footer-links">
    <li><a href="#services">Services</a></li>
    <li><a href="#about">Studio</a></li>
    <li><a href="#portfolio">Work</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <p class="footer-copy">© 2025 Ifeoluwa Designs. All rights reserved.</p>
</footer>

<script>
  // Custom cursor
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursor-ring');
  let mx = -100, my = -100, rx = -100, ry = -100;
  document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
  (function animate() {
    rx += (mx - rx) * 0.12;
    ry += (my - ry) * 0.12;
    cursor.style.left = mx + 'px';
    cursor.style.top = my + 'px';
    ring.style.left = rx + 'px';
    ring.style.top = ry + 'px';
    requestAnimationFrame(animate);
  })();
  document.querySelectorAll('a, button, .service-card, .port-card').forEach(el => {
    el.addEventListener('mouseenter', () => {
      cursor.style.transform = 'translate(-50%,-50%) scale(1.8)';
      ring.style.width = '60px';
      ring.style.height = '60px';
    });
    el.addEventListener('mouseleave', () => {
      cursor.style.transform = 'translate(-50%,-50%) scale(1)';
      ring.style.width = '36px';
      ring.style.height = '36px';
    });
  });

  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); observer.unobserve(e.target); } });
  }, { threshold: 0.12 });
  reveals.forEach(el => observer.observe(el));

  // Smooth nav links
  document.querySelectorAll('a[href^="#"]').forEach(a => {
    a.addEventListener('click', e => {
      e.preventDefault();
      const target = document.querySelector(a.getAttribute('href'));
      if (target) target.scrollIntoView({ behavior: 'smooth' });
    });
  });
</script>
</body>
</html>
