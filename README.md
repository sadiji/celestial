<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Celestial — Pastelería Artesanal</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet" />

  <!-- n8n Chatbot -->
  <link href="https://cdn.jsdelivr.net/npm/@n8n/chat/dist/style.css" rel="stylesheet" />

  <style>
    /* ─── RESET & VARS ─── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --cream: #FAF6F0;
      --blush: #F2E0D5;
      --rose: #C9856A;
      --deep-rose: #9B5A44;
      --mauve: #8A6672;
      --deep-mauve: #5C3E48;
      --gold: #C4A55A;
      --dark: #2A1F1A;
      --text: #3D2B22;
      --text-muted: #7A5E54;
      --white: #FFFDF9;
      --star: #E8D5B7;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'Jost', sans-serif;
      background: var(--cream);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
    }

    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background:
        radial-gradient(ellipse at 20% 50%, rgba(138, 102, 114, 0.07) 0%, transparent 60%),
        radial-gradient(ellipse at 80% 20%, rgba(196, 165, 90, 0.06) 0%, transparent 50%);
      pointer-events: none;
      z-index: 0;
    }

    /* ─── NAV ─── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 1.2rem 3rem;
      background: rgba(250, 246, 240, 0.88);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(196, 165, 90, 0.2);
    }

    .nav-logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.7rem;
      font-weight: 300;
      letter-spacing: 0.12em;
      color: var(--deep-mauve);
      text-decoration: none;
    }

    .nav-logo span { color: var(--gold); font-style: italic; }

    .nav-links { display: flex; gap: 2.5rem; list-style: none; }

    .nav-links a {
      text-decoration: none;
      font-size: 0.78rem;
      font-weight: 500;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--text-muted);
      transition: color 0.2s;
    }

    .nav-links a:hover { color: var(--rose); }

    .nav-cart {
      position: relative;
      background: none;
      border: 1px solid var(--gold);
      border-radius: 50px;
      padding: 0.5rem 1.2rem;
      cursor: pointer;
      font-family: 'Jost', sans-serif;
      font-size: 0.78rem;
      font-weight: 500;
      letter-spacing: 0.12em;
      color: var(--deep-mauve);
      transition: all 0.25s;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .nav-cart:hover { background: var(--gold); color: var(--white); }

    .cart-badge {
      background: var(--rose);
      color: white;
      border-radius: 50%;
      width: 18px;
      height: 18px;
      font-size: 0.65rem;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 500;
    }

    /* ─── HERO ─── */
    .hero {
      position: relative;
      z-index: 1;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 8rem 2rem 4rem;
      overflow: hidden;
    }

    .hero-bg-text {
      position: absolute;
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(8rem, 18vw, 22rem);
      font-weight: 300;
      letter-spacing: -0.02em;
      color: rgba(138, 102, 114, 0.07);
      line-height: 1;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
      white-space: nowrap;
      user-select: none;
      animation: heroTextDrift 12s ease-in-out infinite alternate;
    }

    @keyframes heroTextDrift {
      from { letter-spacing: -0.02em; opacity: 0.05; }
      to { letter-spacing: 0.04em; opacity: 0.09; }
    }

    .hero-content { position: relative; z-index: 2; }

    .hero-eyebrow {
      font-size: 0.72rem;
      font-weight: 500;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 1.5rem;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 1rem;
      animation: fadeUp 0.8s ease both;
    }

    .hero-eyebrow::before,
    .hero-eyebrow::after {
      content: '';
      display: block;
      width: 40px;
      height: 1px;
      background: var(--gold);
      opacity: 0.5;
    }

    .hero h1 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(3.5rem, 8vw, 7rem);
      font-weight: 300;
      line-height: 1.0;
      color: var(--deep-mauve);
      letter-spacing: -0.01em;
      margin-bottom: 1.5rem;
      animation: fadeUp 0.8s 0.15s ease both;
    }

    .hero h1 em { font-style: italic; color: var(--rose); }

    .hero-sub {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.2rem;
      font-weight: 300;
      font-style: italic;
      color: var(--text-muted);
      max-width: 500px;
      margin: 0 auto 3rem;
      line-height: 1.8;
      animation: fadeUp 0.8s 0.3s ease both;
    }

    .hero-cta {
      display: inline-flex;
      align-items: center;
      gap: 0.8rem;
      background: var(--deep-mauve);
      color: var(--star);
      text-decoration: none;
      padding: 1rem 2.5rem;
      border-radius: 60px;
      font-size: 0.8rem;
      font-weight: 500;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      transition: all 0.3s;
      animation: fadeUp 0.8s 0.45s ease both;
    }

    .hero-cta:hover { background: var(--rose); color: var(--white); transform: translateY(-2px); }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* ─── STARS ─── */
    .stars { position: absolute; inset: 0; pointer-events: none; z-index: 1; }

    .star-dot {
      position: absolute;
      border-radius: 50%;
      background: var(--gold);
      opacity: 0.3;
      animation: twinkle 3s ease-in-out infinite;
    }

    @keyframes twinkle {
      0%, 100% { opacity: 0.15; transform: scale(1); }
      50% { opacity: 0.5; transform: scale(1.3); }
    }

    /* ─── SECTION TITLES ─── */
    .section-header { text-align: center; margin-bottom: 4rem; }

    .section-label {
      font-size: 0.7rem;
      font-weight: 500;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--gold);
      display: block;
      margin-bottom: 1rem;
    }

    .section-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2.2rem, 5vw, 4rem);
      font-weight: 300;
      color: var(--deep-mauve);
      line-height: 1.1;
    }

    .section-title em { font-style: italic; color: var(--rose); }

    /* ─── STATS SECTION ─── */
    .stats-section {
      position: relative;
      z-index: 1;
      padding: 5rem 3rem;
      background: linear-gradient(135deg, var(--blush) 0%, #EDD5C8 100%);
      overflow: hidden;
    }

    .stats-section::before {
      content: '✦';
      position: absolute;
      font-size: 20rem;
      color: rgba(196, 165, 90, 0.06);
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      pointer-events: none;
      animation: rotateStar 30s linear infinite;
    }

    @keyframes rotateStar {
      from { transform: translate(-50%, -50%) rotate(0deg); }
      to { transform: translate(-50%, -50%) rotate(360deg); }
    }

    .stats-inner {
      max-width: 1100px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 2rem;
    }

    .stat-card {
      text-align: center;
      padding: 2rem 1rem;
      background: rgba(255, 253, 249, 0.7);
      backdrop-filter: blur(8px);
      border-radius: 20px;
      border: 1px solid rgba(196, 165, 90, 0.2);
      transition: transform 0.3s;
    }

    .stat-card:hover { transform: translateY(-4px); }

    .stat-icon {
      font-size: 2rem;
      margin-bottom: 0.8rem;
      display: block;
    }

    .stat-number {
      font-family: 'Cormorant Garamond', serif;
      font-size: 3rem;
      font-weight: 300;
      color: var(--deep-mauve);
      line-height: 1;
      display: block;
      margin-bottom: 0.4rem;
    }

    .stat-number .stat-suffix {
      font-size: 1.8rem;
      color: var(--gold);
    }

    .stat-label {
      font-size: 0.75rem;
      font-weight: 500;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .stat-desc {
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-top: 0.4rem;
      font-style: italic;
      font-family: 'Cormorant Garamond', serif;
    }

    /* ─── MENU ─── */
    #menu {
      position: relative;
      z-index: 1;
      padding: 6rem 3rem;
      max-width: 1300px;
      margin: 0 auto;
    }

    .filters {
      display: flex;
      justify-content: center;
      gap: 0.8rem;
      margin-bottom: 3.5rem;
      flex-wrap: wrap;
    }

    .filter-btn {
      background: none;
      border: 1px solid rgba(138, 102, 114, 0.25);
      border-radius: 50px;
      padding: 0.5rem 1.4rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.78rem;
      font-weight: 400;
      letter-spacing: 0.1em;
      color: var(--text-muted);
      cursor: pointer;
      transition: all 0.25s;
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: var(--deep-mauve);
      border-color: var(--deep-mauve);
      color: var(--star);
    }

    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 2rem;
    }

    /* ─── PRODUCT CARD ─── */
    .product-card {
      background: var(--white);
      border-radius: 20px;
      overflow: hidden;
      border: 1px solid rgba(196, 165, 90, 0.12);
      transition: transform 0.3s, box-shadow 0.3s;
      cursor: pointer;
    }

    .product-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 50px rgba(90, 50, 40, 0.12);
    }

    .product-illustration {
      width: 100%;
      height: 220px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 5rem;
      background: linear-gradient(135deg, var(--blush) 0%, #EDD5C8 100%);
      position: relative;
    }

    .product-illustration::after {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(ellipse at 70% 30%, rgba(255,255,255,0.3) 0%, transparent 60%);
    }

    .product-tag {
      position: absolute;
      top: 1rem;
      right: 1rem;
      background: var(--gold);
      color: var(--white);
      font-size: 0.65rem;
      font-weight: 500;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      padding: 0.3rem 0.8rem;
      border-radius: 20px;
    }

    .product-body { padding: 1.4rem 1.6rem 1.6rem; }

    .product-category {
      font-size: 0.68rem;
      font-weight: 500;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 0.5rem;
    }

    .product-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.4rem;
      font-weight: 400;
      color: var(--deep-mauve);
      line-height: 1.2;
      margin-bottom: 0.5rem;
    }

    .product-desc {
      font-size: 0.82rem;
      color: var(--text-muted);
      line-height: 1.7;
      margin-bottom: 1.2rem;
    }

    .product-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .product-price {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.5rem;
      font-weight: 300;
      color: var(--deep-mauve);
    }

    .product-price span {
      font-size: 0.9rem;
      color: var(--text-muted);
      font-family: 'Jost', sans-serif;
    }

    .add-btn {
      background: var(--deep-mauve);
      color: var(--star);
      border: none;
      border-radius: 50%;
      width: 42px;
      height: 42px;
      font-size: 1.4rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.25s;
      line-height: 1;
    }

    .add-btn:hover { background: var(--rose); transform: scale(1.1); }

    .add-btn.added { background: var(--gold); animation: pop 0.3s ease; }

    @keyframes pop {
      0% { transform: scale(1); }
      50% { transform: scale(1.25); }
      100% { transform: scale(1); }
    }

    /* ─── DIVIDER ─── */
    .divider {
      text-align: center;
      padding: 3rem 0;
      color: var(--gold);
      font-size: 1.2rem;
      letter-spacing: 1rem;
      opacity: 0.4;
    }

    /* ─── ABOUT BANNER ─── */
    .about-banner {
      position: relative;
      z-index: 1;
      background: var(--deep-mauve);
      padding: 6rem 3rem;
      text-align: center;
      overflow: hidden;
    }

    .about-banner::before {
      content: '✦ ✦ ✦';
      position: absolute;
      font-size: 8rem;
      color: rgba(232, 213, 183, 0.05);
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      letter-spacing: 2rem;
    }

    .about-banner h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(1.8rem, 4vw, 3rem);
      font-weight: 300;
      color: var(--star);
      margin-bottom: 1.5rem;
      line-height: 1.3;
      position: relative;
    }

    .about-banner p {
      font-size: 0.9rem;
      color: rgba(232, 213, 183, 0.65);
      max-width: 580px;
      margin: 0 auto;
      line-height: 2;
      position: relative;
    }

    /* ─── FOOTER ─── */
    footer {
      position: relative;
      z-index: 1;
      padding: 3rem;
      text-align: center;
      border-top: 1px solid rgba(196, 165, 90, 0.15);
    }

    .footer-logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.5rem;
      font-weight: 300;
      letter-spacing: 0.12em;
      color: var(--deep-mauve);
      margin-bottom: 0.5rem;
    }

    .footer-tagline { font-size: 0.75rem; color: var(--text-muted); letter-spacing: 0.2em; }

    .footer-social {
      display: flex;
      justify-content: center;
      gap: 1.5rem;
      margin-top: 1.5rem;
    }

    .footer-social a {
      font-size: 0.72rem;
      color: var(--text-muted);
      text-decoration: none;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      transition: color 0.2s;
    }

    .footer-social a:hover { color: var(--rose); }

    /* ─── CART OVERLAY ─── */
    .cart-overlay {
      position: fixed;
      inset: 0;
      background: rgba(42, 31, 26, 0.5);
      z-index: 200;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s;
    }

    .cart-overlay.open { opacity: 1; pointer-events: all; }

    /* ─── CART PANEL ─── */
    .cart-panel {
      position: fixed;
      top: 0; right: 0; bottom: 0;
      width: min(420px, 100vw);
      background: var(--white);
      z-index: 201;
      transform: translateX(100%);
      transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
      display: flex;
      flex-direction: column;
      border-left: 1px solid rgba(196, 165, 90, 0.15);
    }

    .cart-panel.open { transform: translateX(0); }

    .cart-header {
      padding: 2rem 2rem 1.5rem;
      border-bottom: 1px solid rgba(196, 165, 90, 0.15);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .cart-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.6rem;
      font-weight: 300;
      color: var(--deep-mauve);
    }

    .cart-close {
      background: none;
      border: none;
      font-size: 1.3rem;
      cursor: pointer;
      color: var(--text-muted);
      transition: color 0.2s;
      width: 36px;
      height: 36px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
    }

    .cart-close:hover { color: var(--rose); background: var(--blush); }

    .cart-items { flex: 1; overflow-y: auto; padding: 1.5rem 2rem; }

    .cart-empty { text-align: center; padding: 3rem 1rem; color: var(--text-muted); }

    .cart-empty-icon { font-size: 3rem; margin-bottom: 1rem; opacity: 0.4; }

    .cart-empty p {
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-size: 1.1rem;
    }

    .cart-item {
      display: flex;
      gap: 1rem;
      align-items: center;
      padding: 1rem 0;
      border-bottom: 1px solid rgba(196, 165, 90, 0.1);
      animation: slideIn 0.3s ease;
    }

    @keyframes slideIn {
      from { opacity: 0; transform: translateX(16px); }
      to { opacity: 1; transform: translateX(0); }
    }

    .cart-item-emoji {
      width: 52px;
      height: 52px;
      background: var(--blush);
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.5rem;
      flex-shrink: 0;
    }

    .cart-item-info { flex: 1; }

    .cart-item-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1rem;
      font-weight: 400;
      color: var(--deep-mauve);
      margin-bottom: 0.2rem;
    }

    .cart-item-price { font-size: 0.82rem; color: var(--text-muted); }

    .cart-item-qty { display: flex; align-items: center; gap: 0.6rem; }

    .qty-btn {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      border: 1px solid rgba(138, 102, 114, 0.3);
      background: none;
      cursor: pointer;
      font-size: 1rem;
      line-height: 1;
      color: var(--mauve);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.2s;
    }

    .qty-btn:hover { background: var(--mauve); color: white; border-color: var(--mauve); }

    .qty-num {
      font-size: 0.9rem;
      font-weight: 500;
      color: var(--deep-mauve);
      min-width: 1.2rem;
      text-align: center;
    }

    .cart-footer {
      padding: 1.5rem 2rem 2rem;
      border-top: 1px solid rgba(196, 165, 90, 0.15);
    }

    .cart-subtotal {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 0.5rem;
    }

    .cart-subtotal-label { font-size: 0.82rem; color: var(--text-muted); letter-spacing: 0.08em; }

    .cart-subtotal-amount {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.4rem;
      color: var(--deep-mauve);
      font-weight: 300;
    }

    .cart-note {
      font-size: 0.73rem;
      color: var(--text-muted);
      margin-bottom: 1.2rem;
      padding-bottom: 1.2rem;
      border-bottom: 1px dashed rgba(196, 165, 90, 0.2);
    }

    .checkout-btn {
      width: 100%;
      background: var(--deep-mauve);
      color: var(--star);
      border: none;
      border-radius: 60px;
      padding: 1rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.82rem;
      font-weight: 500;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      cursor: pointer;
      transition: all 0.25s;
      margin-bottom: 0.8rem;
    }

    .checkout-btn:hover { background: var(--rose); transform: translateY(-1px); }

    /* ─── WHATSAPP CART BUTTON ─── */
    .whatsapp-cart-btn {
      width: 100%;
      background: #25D366;
      color: white;
      border: none;
      border-radius: 60px;
      padding: 0.85rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.78rem;
      font-weight: 500;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      cursor: pointer;
      transition: all 0.25s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
    }

    .whatsapp-cart-btn:hover { background: #1EB857; transform: translateY(-1px); }

    /* ─── WHATSAPP FLOAT ─── */
    .whatsapp-float {
      position: fixed;
      bottom: 2rem;
      left: 2rem;
      z-index: 150;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      gap: 0.6rem;
    }

    .whatsapp-tooltip {
      background: var(--deep-mauve);
      color: var(--star);
      padding: 0.5rem 1rem;
      border-radius: 20px;
      font-size: 0.75rem;
      font-weight: 500;
      letter-spacing: 0.08em;
      white-space: nowrap;
      opacity: 0;
      transform: translateX(-10px);
      transition: all 0.3s;
      pointer-events: none;
    }

    .whatsapp-float:hover .whatsapp-tooltip {
      opacity: 1;
      transform: translateX(0);
    }

    .whatsapp-btn {
      width: 56px;
      height: 56px;
      background: #25D366;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      box-shadow: 0 4px 20px rgba(37, 211, 102, 0.4);
      transition: all 0.3s;
      animation: waPulse 2.5s ease-in-out infinite;
    }

    .whatsapp-btn:hover {
      transform: scale(1.1);
      box-shadow: 0 6px 28px rgba(37, 211, 102, 0.6);
    }

    @keyframes waPulse {
      0%, 100% { box-shadow: 0 4px 20px rgba(37, 211, 102, 0.4); }
      50% { box-shadow: 0 4px 32px rgba(37, 211, 102, 0.65), 0 0 0 8px rgba(37, 211, 102, 0.08); }
    }

    .whatsapp-btn svg {
      width: 28px;
      height: 28px;
      fill: white;
    }

    /* ─── TOAST ─── */
    .toast {
      position: fixed;
      bottom: 2rem;
      left: 50%;
      transform: translateX(-50%) translateY(80px);
      background: var(--deep-mauve);
      color: var(--star);
      padding: 0.7rem 1.5rem;
      border-radius: 50px;
      font-size: 0.82rem;
      font-weight: 500;
      z-index: 300;
      transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
      white-space: nowrap;
    }

    .toast.show { transform: translateX(-50%) translateY(0); }

    /* ─── CHECKOUT MODAL ─── */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(42, 31, 26, 0.6);
      z-index: 300;
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s;
      padding: 1rem;
    }

    .modal-overlay.open { opacity: 1; pointer-events: all; }

    .modal {
      background: var(--white);
      border-radius: 24px;
      padding: 2.5rem;
      width: 100%;
      max-width: 480px;
      max-height: 90vh;
      overflow-y: auto;
      transform: scale(0.95);
      transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .modal-overlay.open .modal { transform: scale(1); }

    .modal h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2rem;
      font-weight: 300;
      color: var(--deep-mauve);
      margin-bottom: 0.5rem;
    }

    .modal-sub { font-size: 0.82rem; color: var(--text-muted); margin-bottom: 2rem; }

    .form-group { margin-bottom: 1.2rem; }

    .form-label {
      display: block;
      font-size: 0.72rem;
      font-weight: 500;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 0.5rem;
    }

    .form-input {
      width: 100%;
      background: var(--cream);
      border: 1px solid rgba(138, 102, 114, 0.2);
      border-radius: 10px;
      padding: 0.8rem 1rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.9rem;
      color: var(--text);
      transition: border-color 0.2s;
      outline: none;
      appearance: none;
    }

    .form-input:focus { border-color: var(--mauve); }

    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }

    .modal-total {
      background: var(--blush);
      border-radius: 12px;
      padding: 1rem 1.2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 1.5rem 0;
    }

    .modal-total-label { font-size: 0.82rem; color: var(--text-muted); }

    .modal-total-amount {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.6rem;
      font-weight: 300;
      color: var(--deep-mauve);
    }

    .modal-actions { display: flex; gap: 1rem; margin-bottom: 0.8rem; }

    .btn-secondary {
      flex: 1;
      background: none;
      border: 1px solid rgba(138, 102, 114, 0.3);
      border-radius: 60px;
      padding: 0.9rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.8rem;
      font-weight: 500;
      letter-spacing: 0.1em;
      color: var(--text-muted);
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-secondary:hover { background: var(--blush); }

    .btn-primary {
      flex: 2;
      background: var(--rose);
      border: none;
      border-radius: 60px;
      padding: 0.9rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.8rem;
      font-weight: 500;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--white);
      cursor: pointer;
      transition: all 0.25s;
    }

    .btn-primary:hover { background: var(--deep-rose); }

    /* WhatsApp order button in modal */
    .btn-whatsapp {
      width: 100%;
      background: #25D366;
      border: none;
      border-radius: 60px;
      padding: 0.9rem;
      font-family: 'Jost', sans-serif;
      font-size: 0.8rem;
      font-weight: 500;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: white;
      cursor: pointer;
      transition: all 0.25s;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0.6rem;
    }

    .btn-whatsapp:hover { background: #1EB857; }

    /* ─── SUCCESS ─── */
    .success-state { text-align: center; padding: 2rem 0; }
    .success-icon { font-size: 3.5rem; margin-bottom: 1rem; }

    .success-state h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2rem;
      font-weight: 300;
      color: var(--deep-mauve);
      margin-bottom: 0.5rem;
    }

    .success-state p {
      font-size: 0.85rem;
      color: var(--text-muted);
      line-height: 1.8;
      margin-bottom: 1.5rem;
    }

    /* ─── N8N CHAT CUSTOM STYLES ─── */
    :root {
      --chat--color-primary: var(--deep-mauve, #5C3E48);
      --chat--color-primary-shade-50: var(--mauve, #8A6672);
      --chat--color-primary-shade-100: var(--rose, #C9856A);
      --chat--color-secondary: var(--gold, #C4A55A);
      --chat--color-secondary-shade-50: #b8954e;
      --chat--color-white: var(--white, #FFFDF9);
      --chat--color-light: var(--cream, #FAF6F0);
      --chat--color-light-shade-50: var(--blush, #F2E0D5);
      --chat--color-light-shade-100: #e8d0c5;
      --chat--color-medium: #9B7B84;
      --chat--color-dark: var(--dark, #2A1F1A);
      --chat--color-disabled: #b0a098;
      --chat--color-typing: var(--text-muted, #7A5E54);
      --chat--border-radius: 16px;
      --chat--message--bot--background: var(--blush, #F2E0D5);
      --chat--message--bot--color: var(--text, #3D2B22);
      --chat--message--user--background: var(--deep-mauve, #5C3E48);
      --chat--message--user--color: var(--star, #E8D5B7);
      --chat--toggle--size: 56px;
      --chat--header--background: var(--deep-mauve, #5C3E48);
      --chat--header--color: var(--star, #E8D5B7);
      --chat--window--width: 380px;
      --chat--window--height: 520px;
    }

    /* Override n8n toggle button position to avoid collision with WhatsApp */
    .n8n-chat .chat-window-toggle {
      bottom: 6rem !important;
      right: 2rem !important;
    }

    /* ─── RESPONSIVE ─── */
    @media (max-width: 768px) {
      nav { padding: 1rem 1.5rem; }
      .nav-links { display: none; }
      #menu { padding: 4rem 1.5rem; }
      .products-grid { grid-template-columns: 1fr; }
      .about-banner { padding: 4rem 1.5rem; }
      footer { padding: 2rem 1.5rem; }
      .stats-inner { grid-template-columns: repeat(2, 1fr); }
      .stats-section { padding: 3rem 1.5rem; }
      .whatsapp-float { bottom: 1.5rem; left: 1.5rem; }
    }

    @media (max-width: 480px) {
      .stats-inner { grid-template-columns: 1fr 1fr; gap: 1rem; }
      .stat-number { font-size: 2.2rem; }
    }
  </style>
</head>
<body>

  <!-- ★ NAV -->
  <nav>
    <a class="nav-logo" href="#">✦ <span>Celestial</span></a>
    <ul class="nav-links">
      <li><a href="#menu">Carta</a></li>
      <li><a href="#about">Nosotros</a></li>
      <li><a href="#stats">Estadísticas</a></li>
    </ul>
    <button class="nav-cart" id="cartBtn">
      ✦ Cesta
      <span class="cart-badge" id="cartCount">0</span>
    </button>
  </nav>

  <!-- ★ HERO -->
  <section class="hero">
    <div class="stars" id="starsContainer"></div>
    <div class="hero-bg-text">Celestial</div>
    <div class="hero-content">
      <p class="hero-eyebrow">Pastelería artesanal</p>
      <h1>Delicias <em>que<br>rozan las estrellas</em></h1>
      <p class="hero-sub">Creaciones únicas elaboradas con ingredientes de origen selecto, para momentos que merecen ser eternos.</p>
      <a href="#menu" class="hero-cta">✦ &nbsp;Explorar la carta</a>
    </div>
  </section>

  <!-- ★ STATS -->
  <section class="stats-section" id="stats">
    <div class="stats-inner">
      <div class="stat-card">
        <span class="stat-icon">🎂</span>
        <span class="stat-number" data-target="1200" data-suffix="+">0</span>
        <span class="stat-label">Tortas entregadas</span>
        <p class="stat-desc">Cada una, única e irrepetible</p>
      </div>
      <div class="stat-card">
        <span class="stat-icon">⭐</span>
        <span class="stat-number" data-target="4.9" data-suffix="★" data-decimal="1">0</span>
        <span class="stat-label">Calificación</span>
        <p class="stat-desc">En Google y redes sociales</p>
      </div>
      <div class="stat-card">
        <span class="stat-icon">🌿</span>
        <span class="stat-number" data-target="100" data-suffix="%">0</span>
        <span class="stat-label">Ingredientes naturales</span>
        <p class="stat-desc">Sin conservantes ni artificiales</p>
      </div>
      <div class="stat-card">
        <span class="stat-icon">💝</span>
        <span class="stat-number" data-target="3" data-suffix="años">0</span>
        <span class="stat-label">Años de experiencia</span>
        <p class="stat-desc">Endulzando Bogotá desde 2022</p>
      </div>
    </div>
  </section>

  <!-- ★ PRODUCTS -->
  <section id="menu">
    <div class="section-header">
      <span class="section-label">✦ Nuestra carta</span>
      <h2 class="section-title">Creaciones <em>celestiales</em></h2>
    </div>
    <div class="filters">
      <button class="filter-btn active" data-filter="all">Todo</button>
      <button class="filter-btn" data-filter="tortas">Tortas</button>
      <button class="filter-btn" data-filter="cupcakes">Cupcakes</button>
      <button class="filter-btn" data-filter="macarons">Macarons</button>
      <button class="filter-btn" data-filter="especiales">Especiales</button>
    </div>
    <div class="products-grid" id="productsGrid"></div>
  </section>

  <div class="divider">✦ &nbsp; ✦ &nbsp; ✦</div>

  <!-- ★ ABOUT -->
  <section class="about-banner" id="about">
    <h2>Horneado con amor,<br>entregado con <em style="font-style:italic;color:var(--gold)">magia</em></h2>
    <p>Cada pieza que sale de nuestra cocina lleva consigo la dedicación de nuestras pasteleras artesanas. Usamos únicamente ingredientes naturales, sin conservantes, para que cada bocado sea una experiencia verdaderamente celestial.</p>
  </section>

  <!-- ★ FOOTER -->
  <footer>
    <div class="footer-logo">✦ Celestial</div>
    <p class="footer-tagline">Pastelería artesanal · Bogotá, Colombia</p>
    <div class="footer-social">
      <a href="https://wa.me/573001234567" target="_blank">WhatsApp</a>
      <a href="#" target="_blank">Instagram</a>
      <a href="#" target="_blank">Facebook</a>
    </div>
  </footer>

  <!-- ★ WHATSAPP FLOAT -->
  <div class="whatsapp-float">
    <span class="whatsapp-tooltip">¡Escríbenos por WhatsApp!</span>
    <a class="whatsapp-btn" id="waFloat" href="https://wa.me/573001234567?text=¡Hola! Quiero conocer más sobre Celestial 🎂✨" target="_blank" rel="noopener">
      <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
        <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
      </svg>
    </a>
  </div>

  <!-- ★ CART OVERLAY -->
  <div class="cart-overlay" id="cartOverlay"></div>

  <!-- ★ CART PANEL -->
  <div class="cart-panel" id="cartPanel">
    <div class="cart-header">
      <h2 class="cart-title">Tu cesta ✦</h2>
      <button class="cart-close" id="cartClose">✕</button>
    </div>
    <div class="cart-items" id="cartItems">
      <div class="cart-empty">
        <div class="cart-empty-icon">🌙</div>
        <p>Tu cesta está vacía.<br>Agrega algo delicioso.</p>
      </div>
    </div>
    <div class="cart-footer" id="cartFooter" style="display:none">
      <div class="cart-subtotal">
        <span class="cart-subtotal-label">Subtotal</span>
        <span class="cart-subtotal-amount" id="cartTotal">$0</span>
      </div>
      <p class="cart-note">Envío calculado al finalizar · Entrega en Bogotá</p>
      <button class="checkout-btn" id="checkoutBtn">Finalizar pedido →</button>
      <button class="whatsapp-cart-btn" id="waCartBtn">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
        Pedir por WhatsApp
      </button>
    </div>
  </div>

  <!-- ★ CHECKOUT MODAL -->
  <div class="modal-overlay" id="modalOverlay">
    <div class="modal">
      <div id="checkoutForm">
        <h2>Tu pedido</h2>
        <p class="modal-sub">Completa tus datos para coordinar la entrega.</p>
        <div class="form-group">
          <label class="form-label">Nombre completo</label>
          <input class="form-input" type="text" placeholder="Ej. María García" id="f-name" />
        </div>
        <div class="form-row">
          <div class="form-group">
            <label class="form-label">Teléfono</label>
            <input class="form-input" type="tel" placeholder="+57 300..." id="f-phone" />
          </div>
          <div class="form-group">
            <label class="form-label">Método de pago</label>
            <select class="form-input" id="f-pay">
              <option>Nequi / Daviplata</option>
              <option>Transferencia</option>
              <option>Efectivo</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label class="form-label">Dirección de entrega</label>
          <input class="form-input" type="text" placeholder="Calle, barrio, ciudad..." id="f-addr" />
        </div>
        <div class="form-group">
          <label class="form-label">Nota especial (opcional)</label>
          <input class="form-input" type="text" id="f-note" placeholder="Dedicatoria, alergia, etc." />
        </div>
        <div class="modal-total">
          <span class="modal-total-label">Total del pedido</span>
          <span class="modal-total-amount" id="modalTotal">$0</span>
        </div>
        <div class="modal-actions">
          <button class="btn-secondary" id="modalCancel">Volver</button>
          <button class="btn-primary" id="placeOrder">Confirmar pedido</button>
        </div>
        <div style="margin-top:0.8rem">
          <button class="btn-whatsapp" id="orderByWhatsapp">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="white"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
            Finalizar por WhatsApp
          </button>
        </div>
      </div>
      <div id="successState" class="success-state" style="display:none">
        <div class="success-icon">✨</div>
        <h3>¡Pedido confirmado!</h3>
        <p>Gracias por elegir Celestial.<br>Nos comunicaremos contigo pronto para coordinar la entrega de tu pedido.</p>
        <button class="btn-primary" style="width:100%;margin-top:0.5rem" id="closeSuccess">Volver a la tienda</button>
      </div>
    </div>
  </div>

  <!-- ★ TOAST -->
  <div class="toast" id="toast"></div>

  <!-- ★ SCRIPTS -->
  <script type="module">
    import { createChat } from 'https://cdn.jsdelivr.net/npm/@n8n/chat/dist/chat.bundle.es.js';

    createChat({
      webhookUrl: 'https://santiaguitofs.app.n8n.cloud/webhook/e5616171-e3b5-4c39-81d4-67409f9fa60a/chat',
      mode: 'window',
      chatInputKey: 'chatInput',
      chatSessionKey: 'sessionId',
      metadata: {},
      showWelcomeScreen: false,
      defaultLanguage: 'es',
      initialMessages: [
        '¡Hola! ✨ Soy la asesora virtual de Celestial.',
        '¿En qué puedo ayudarte hoy? Puedo contarte sobre nuestros productos, ayudarte a elegir el pastel perfecto o coordinar tu pedido 🎂'
      ],
      i18n: {
        es: {
          title: '✦ Celestial — Asesora',
          subtitle: 'Tu asesora de pastelería artesanal',
          footer: '',
          getStarted: 'Iniciar conversación',
          inputPlaceholder: 'Escribe tu pregunta...',
          closeButtonTooltip: 'Cerrar chat',
        }
      }
    });
  </script>

  <script>
    /* ─── WHATSAPP NUMBER — CAMBIA ESTE NÚMERO ─── */
    const WA_NUMBER = '573001234567'; // Formato: 57 (Colombia) + número sin 0

    /* ─── DATA ─── */
    const products = [
      { id:1, name:'Luna de Chocolate', category:'tortas', emoji:'🎂', price:105000, desc:'Torta húmeda de chocolate 70% cacao con ganache de frambuesa y decoración lunar en oro.', tag:'Popular' },
      { id:2, name:'Rosa Celestial', category:'tortas', emoji:'🍰', price:128000, desc:'Bizcocho de vainilla con crema de rosas, pétalos cristalizados y acabado en ombre rosado.', tag:null },
      { id:3, name:'Nebulosa de Frutas', category:'tortas', emoji:'🌈', price:118000, desc:'Capas de bizcocho con mousse de frutos del bosque y gelatina de maracuyá.', tag:'Nueva' },
      { id:4, name:'Stardust Velvet', category:'tortas', emoji:'🔴', price:115000, desc:'Red velvet clásico con frosting de queso crema y polvo de mariposa azul.', tag:null },
      { id:5, name:'Cupcake Aurora', category:'cupcakes', emoji:'🧁', price:4000, desc:'Cupcake de limón con frosting de lavanda y chispas doradas.', tag:null },
      { id:6, name:'Cupcake Cosmos', category:'cupcakes', emoji:'🌙', price:5000, desc:'Chocolate intenso con relleno de caramelo salado y estrella de fondant.', tag:'Popular' },
      { id:7, name:'Cupcake Solsticio', category:'cupcakes', emoji:'☀️', price:4500, desc:'Naranja y canela con merengue italiano tostado.', tag:null },
      { id:8, name:'Macaron Estelar', category:'macarons', emoji:'🍪', price:8500, desc:'Caja de 6 macarons en sabores de temporada: rosa, pistacho, vainilla, caramelo, frambuesa y café.', tag:null },
      { id:9, name:'Macaron Galaxia', category:'macarons', emoji:'🌸', price:16500, desc:'Caja de 12 macarons pintados a mano con motivos estelares y rellenos exóticos.', tag:'Especial' },
      { id:10, name:'Bomba de Baño Comestible', category:'especiales', emoji:'💫', price:22000, desc:'Galleta esfera que explota en leche tibia liberando chocolate y estrellitas doradas.', tag:'Único' },
      { id:11, name:'Tarta Constelación', category:'especiales', emoji:'⭐', price:72000, desc:'Tarta individual con diseño personalizado de constelaciones en isomalt y caramelo.', tag:null },
      { id:12, name:'Caja Celestial Gift', category:'especiales', emoji:'🎁', price:85000, desc:'Selección curada: 4 macarons + 2 cupcakes + 1 mini-torta + chocolates artesanales.', tag:'Regalo' },
    ];

    /* ─── STATE ─── */
    let cart = [];
    let activeFilter = 'all';

    /* ─── STARS ─── */
    const starsContainer = document.getElementById('starsContainer');
    for (let i = 0; i < 30; i++) {
      const s = document.createElement('div');
      s.className = 'star-dot';
      const size = Math.random() * 3 + 1;
      s.style.cssText = `width:${size}px;height:${size}px;left:${Math.random()*100}%;top:${Math.random()*100}%;animation-delay:${Math.random()*4}s;animation-duration:${2+Math.random()*3}s;`;
      starsContainer.appendChild(s);
    }

    /* ─── STATS COUNTER ─── */
    function animateCounter(el) {
      const target = parseFloat(el.dataset.target);
      const suffix = el.dataset.suffix || '';
      const decimal = parseInt(el.dataset.decimal || '0');
      const duration = 1800;
      const start = performance.now();

      function update(now) {
        const elapsed = now - start;
        const progress = Math.min(elapsed / duration, 1);
        const eased = 1 - Math.pow(1 - progress, 3);
        const current = target * eased;
        el.textContent = current.toFixed(decimal) + suffix;
        if (progress < 1) requestAnimationFrame(update);
        else el.textContent = target.toFixed(decimal) + suffix;
      }

      requestAnimationFrame(update);
    }

    const statsObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.querySelectorAll('.stat-number').forEach(animateCounter);
          statsObserver.unobserve(entry.target);
        }
      });
    }, { threshold: 0.3 });

    const statsSection = document.querySelector('.stats-section');
    if (statsSection) statsObserver.observe(statsSection);

    /* ─── RENDER PRODUCTS ─── */
    function renderProducts() {
      const grid = document.getElementById('productsGrid');
      const filtered = activeFilter === 'all' ? products : products.filter(p => p.category === activeFilter);

      grid.innerHTML = filtered.map(p => {
        const inCart = cart.find(c => c.id === p.id);
        return `
          <div class="product-card" data-id="${p.id}">
            <div class="product-illustration" style="position:relative">
              <span style="font-size:4.5rem;position:relative;z-index:1">${p.emoji}</span>
              ${p.tag ? `<span class="product-tag">${p.tag}</span>` : ''}
            </div>
            <div class="product-body">
              <p class="product-category">${p.category}</p>
              <h3 class="product-name">${p.name}</h3>
              <p class="product-desc">${p.desc}</p>
              <div class="product-footer">
                <div class="product-price">$${p.price.toLocaleString('es-CO')}<span> COP</span></div>
                <button class="add-btn ${inCart ? 'added' : ''}" data-id="${p.id}" aria-label="Agregar al carrito">${inCart ? '✓' : '+'}</button>
              </div>
            </div>
          </div>`;
      }).join('');

      grid.querySelectorAll('.add-btn').forEach(btn => {
        btn.addEventListener('click', e => { e.stopPropagation(); addToCart(+btn.dataset.id); });
      });
    }

    /* ─── CART LOGIC ─── */
    function addToCart(id) {
      const product = products.find(p => p.id === id);
      const existing = cart.find(c => c.id === id);
      if (existing) { existing.qty++; } else { cart.push({ ...product, qty: 1 }); }
      updateCart();
      renderProducts();
      showToast(`${product.emoji} ${product.name} agregado`);
    }

    function changeQty(id, delta) {
      const item = cart.find(c => c.id === id);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) cart = cart.filter(c => c.id !== id);
      updateCart();
      renderProducts();
    }

    function updateCart() {
      const count = cart.reduce((a, c) => a + c.qty, 0);
      const total = cart.reduce((a, c) => a + c.price * c.qty, 0);
      document.getElementById('cartCount').textContent = count;
      document.getElementById('cartTotal').textContent = '$' + total.toLocaleString('es-CO');
      document.getElementById('modalTotal').textContent = '$' + total.toLocaleString('es-CO');

      const itemsEl = document.getElementById('cartItems');
      const footerEl = document.getElementById('cartFooter');

      if (cart.length === 0) {
        itemsEl.innerHTML = `<div class="cart-empty"><div class="cart-empty-icon">🌙</div><p>Tu cesta está vacía.<br>Agrega algo delicioso.</p></div>`;
        footerEl.style.display = 'none';
      } else {
        itemsEl.innerHTML = cart.map(item => `
          <div class="cart-item">
            <div class="cart-item-emoji">${item.emoji}</div>
            <div class="cart-item-info">
              <div class="cart-item-name">${item.name}</div>
              <div class="cart-item-price">$${item.price.toLocaleString('es-CO')} c/u</div>
            </div>
            <div class="cart-item-qty">
              <button class="qty-btn" data-id="${item.id}" data-delta="-1">−</button>
              <span class="qty-num">${item.qty}</span>
              <button class="qty-btn" data-id="${item.id}" data-delta="1">+</button>
            </div>
          </div>`).join('');

        itemsEl.querySelectorAll('.qty-btn').forEach(btn => {
          btn.addEventListener('click', () => changeQty(+btn.dataset.id, +btn.dataset.delta));
        });
        footerEl.style.display = 'block';
      }
    }

    /* ─── WHATSAPP HELPERS ─── */
    function buildWhatsAppMessage(name, phone, addr, pay, note) {
      const total = cart.reduce((a, c) => a + c.price * c.qty, 0);
      const lines = cart.map(item => `  • ${item.emoji} ${item.name} x${item.qty} — $${(item.price * item.qty).toLocaleString('es-CO')} COP`).join('\n');
      let msg = `✦ *Nuevo pedido — Celestial* ✦\n\n`;
      msg += `👤 *Nombre:* ${name}\n`;
      msg += `📞 *Teléfono:* ${phone}\n`;
      msg += `📍 *Dirección:* ${addr}\n`;
      msg += `💳 *Pago:* ${pay}\n`;
      if (note) msg += `📝 *Nota:* ${note}\n`;
      msg += `\n🛒 *Productos:*\n${lines}\n`;
      msg += `\n💰 *Total: $${total.toLocaleString('es-CO')} COP*\n`;
      msg += `\n_Gracias por elegir Celestial_ 🌙✨`;
      return encodeURIComponent(msg);
    }

    function buildCartOnlyMessage() {
      const total = cart.reduce((a, c) => a + c.price * c.qty, 0);
      const lines = cart.map(item => `  • ${item.emoji} ${item.name} x${item.qty} — $${(item.price * item.qty).toLocaleString('es-CO')} COP`).join('\n');
      let msg = `✦ *Quiero hacer un pedido en Celestial* ✦\n\n🛒 *Productos:\n*${lines}\n\n💰 *Total: $${total.toLocaleString('es-CO')} COP*\n\n_¿Me pueden ayudar a finalizar?_ 🙏`;
      return encodeURIComponent(msg);
    }

    /* ─── TOAST ─── */
    let toastTimer;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.remove('show'), 2500);
    }

    /* ─── CART PANEL ─── */
    const cartPanel = document.getElementById('cartPanel');
    const cartOverlay = document.getElementById('cartOverlay');

    function openCart() { cartPanel.classList.add('open'); cartOverlay.classList.add('open'); }
    function closeCart() { cartPanel.classList.remove('open'); cartOverlay.classList.remove('open'); }

    document.getElementById('cartBtn').addEventListener('click', openCart);
    document.getElementById('cartClose').addEventListener('click', closeCart);
    cartOverlay.addEventListener('click', closeCart);

    // WhatsApp desde carrito (sin rellenar datos)
    document.getElementById('waCartBtn').addEventListener('click', () => {
      if (cart.length === 0) { showToast('Tu cesta está vacía ✦'); return; }
      const msg = buildCartOnlyMessage();
      window.open(`https://wa.me/${WA_NUMBER}?text=${msg}`, '_blank');
    });

    /* ─── FILTERS ─── */
    document.querySelectorAll('.filter-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        activeFilter = btn.dataset.filter;
        renderProducts();
      });
    });

    /* ─── CHECKOUT MODAL ─── */
    const modalOverlay = document.getElementById('modalOverlay');

    document.getElementById('checkoutBtn').addEventListener('click', () => {
      closeCart();
      setTimeout(() => {
        modalOverlay.classList.add('open');
        document.getElementById('checkoutForm').style.display = 'block';
        document.getElementById('successState').style.display = 'none';
      }, 300);
    });

    document.getElementById('modalCancel').addEventListener('click', () => { modalOverlay.classList.remove('open'); });

    modalOverlay.addEventListener('click', e => { if (e.target === modalOverlay) modalOverlay.classList.remove('open'); });

    // Confirmar pedido (flujo original)
    document.getElementById('placeOrder').addEventListener('click', () => {
      const name = document.getElementById('f-name').value.trim();
      const phone = document.getElementById('f-phone').value.trim();
      const addr = document.getElementById('f-addr').value.trim();
      if (!name || !phone || !addr) { showToast('Por favor completa todos los campos ✦'); return; }
      document.getElementById('checkoutForm').style.display = 'none';
      document.getElementById('successState').style.display = 'block';
      cart = [];
      updateCart();
      renderProducts();
    });

    // Finalizar por WhatsApp desde modal
    document.getElementById('orderByWhatsapp').addEventListener('click', () => {
      const name = document.getElementById('f-name').value.trim() || 'Cliente';
      const phone = document.getElementById('f-phone').value.trim() || 'No indicado';
      const addr = document.getElementById('f-addr').value.trim() || 'No indicado';
      const pay = document.getElementById('f-pay').value;
      const note = document.getElementById('f-note').value.trim();
      if (cart.length === 0) { showToast('Tu cesta está vacía ✦'); return; }
      const msg = buildWhatsAppMessage(name, phone, addr, pay, note);
      window.open(`https://wa.me/${WA_NUMBER}?text=${msg}`, '_blank');
    });

    document.getElementById('closeSuccess').addEventListener('click', () => { modalOverlay.classList.remove('open'); });

    /* ─── INIT ─── */
    renderProducts();
    updateCart();
  </script>

</body>
</html>
