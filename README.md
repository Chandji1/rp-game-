<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>RP1 — Ready Player One Token (Demo Site)</title>
  <meta name="description" content="RP1 token — a community token & metaverse movement." />

  <style>
    :root {
      --bg: #0b1020;
      --card: #0f1724;
      --muted: #9aa4b2;
      --accent: #7be3b4;
      --glass: rgba(255,255,255,0.04);
      --maxwidth: 1100px;
      --radius: 14px;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: linear-gradient(180deg,#071025 0%, #071221 60%);
      color: #e6eef6;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    .container { max-width: var(--maxwidth); margin: 0 auto; padding: 28px; }

    /* HEADER */
    .site-header {
      position: sticky;
      top: 0;
      backdrop-filter: blur(8px);
      background: rgba(2,6,23,0.5);
      border-bottom: 1px solid rgba(255,255,255,0.05);
      z-index: 50;
      transition: background 0.3s ease;
    }
    .site-header.scrolled {
      background: rgba(2,6,23,0.95);
      border-color: rgba(255,255,255,0.1);
    }
    .header-inner { display: flex; align-items: center; justify-content: space-between; }
    .brand { font-weight: 700; letter-spacing: 1px; color: var(--accent); text-decoration: none; font-size: 20px; }
    .main-nav { display: flex; gap: 16px; align-items: center; }
    .main-nav a { color: var(--muted); text-decoration: none; padding: 6px 8px; border-radius: 8px; }
    .main-nav a.cta { background: var(--accent); color: #022; padding: 8px 12px; font-weight: 600; }
    .nav-toggle { display: none; background: transparent; border: 0; color: var(--muted); font-size: 22px; padding: 8px; cursor: pointer; }

    /* HERO */
    .hero {
      padding: 80px 0;
      background: linear-gradient(rgba(5,10,25,0.7), rgba(5,10,25,0.9)),
                  url('https://images.unsplash.com/photo-1614727187341-7175b59c7a5b?auto=format&fit=crop&w=1600&q=80') center/cover no-repeat;
    }
    .hero-grid {
      display: grid;
      grid-template-columns: 1fr 360px;
      gap: 28px;
      align-items: start;
    }
    .logo-large {
      width: 96px;
      height: 96px;
      object-fit: contain;
      background: var(--glass);
      border-radius: 12px;
      padding: 14px;
    }
    .hero-left h1 { margin: 8px 0 6px; font-size: 36px; }
    .lead { color: var(--muted); max-width: 44ch; }
    .stats { display: flex; gap: 12px; margin-top: 16px; flex-wrap: wrap; }
    .stat { background: var(--card); padding: 12px; border-radius: 10px; min-width: 90px; text-align: center; }
    .stat-value { font-weight: 700; font-size: 18px; }
    .stat-label { color: var(--muted); font-size: 13px; }
    .contract { margin-top: 16px; }
    .contract label { display: block; color: var(--muted); font-size: 13px; margin-bottom: 6px; }
    .contract-row { display: flex; gap: 8px; }
    .contract-row input {
      flex: 1;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.04);
      background: transparent;
      color: inherit;
    }
    .contract-row button {
      padding: 10px 12px;
      border-radius: 8px;
      border: 0;
      background: var(--accent);
      color: #022;
      font-weight: 600;
      cursor: pointer;
    }
    .buttons { margin-top: 18px; display: flex; gap: 12px; flex-wrap: wrap; }
    .btn {
      background: linear-gradient(90deg,#7be3b4,#5cc3ff);
      color: #022;
      padding: 10px 14px;
      border-radius: 10px;
      text-decoration: none;
      font-weight: 700;
      transition: 0.3s;
    }
    .btn:hover { filter: brightness(1.15); }
    .btn.ghost {
      background: transparent;
      border: 1px solid rgba(255,255,255,0.06);
      color: var(--muted);
    }

    /* RIGHT COLUMN */
    .price-card {
      background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      padding: 16px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.03);
    }
    .price-top { display: flex; justify-content: space-between; align-items: center; }
    .price-value { font-weight: 700; font-size: 20px; }
    .price-change { margin-top: 6px; color: #7cff9e; }
    .price-controls { display: flex; gap: 8px; margin-top: 10px; }
    .price-controls button {
      padding: 6px 8px;
      border-radius: 8px;
      border: 0;
      background: transparent;
      color: var(--muted);
      cursor: pointer;
    }
    .price-graph-placeholder {
      height: 110px;
      border-radius: 8px;
      background: linear-gradient(90deg, rgba(255,255,255,0.01), rgba(255,255,255,0.02));
      display: flex;
      align-items: center;
      justify-content: center;
      margin-top: 12px;
      color: var(--muted);
    }
    .links { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; }
    .links a { font-size: 13px; color: var(--muted); text-decoration: none; }

    /* SECTIONS */
    .section { padding: 60px 0; }
    .section.alt { background: linear-gradient(180deg, rgba(255,255,255,0.02), transparent); }
    .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 18px; margin-top: 18px; }
    .card {
      background: var(--card);
      padding: 16px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.03);
      transition: 0.3s;
    }
    .card:hover { transform: translateY(-4px); box-shadow: 0 8px 20px rgba(0,0,0,0.3); }
    .card img { width: 100%; border-radius: 8px; }
    .token-grid { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 18px; }
    .card.small { flex: 1; text-align: center; }
    .timeline { display: flex; flex-direction: column; gap: 12px; }
    .timeline-item {
      background: rgba(255,255,255,0.02);
      padding: 12px;
      border-radius: 10px;
    }

    /* FOOTER */
    .site-footer {
      border-top: 1px solid rgba(255,255,255,0.03);
      padding: 30px 0;
      background: #0b0f1c;
    }
    .footer-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }
    .footer-links a { color: var(--muted); margin-left: 12px; text-decoration: none; }
    .footer-logo { width: 64px; height: 64px; border-radius: 12px; }

    /* RESPONSIVE */
    @media (max-width: 900px) {
      .hero-grid { grid-template-columns: 1fr; text-align: center; }
      .hero-left img { margin: 0 auto 20px; }
      .main-nav {
        position: fixed;
        right: 12px;
        top: 64px;
        background: rgba(2,6,23,0.95);
        padding: 12px;
        border-radius: 12px;
        flex-direction: column;
        display: none;
      }
      .main-nav.show { display: flex; }
      .nav-toggle { display: block; }
      .footer-inner { flex-direction: column; gap: 12px; }
    }
  </style>
</head>
<body>

  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="#">RP1</a>
      <nav class="main-nav" id="mainNav">
        <a href="#home">Home</a>
        <a href="#about">About Us</a>
        <a href="#roadmap">Roadmap</a>
        <a href="#tokenomics">Tokenomics</a>
        <a href="#blog">Blog</a>
        <a href="#whitepaper">Whitepaper</a>
        <a href="#audit">Audit</a>
        <a class="cta" href="https://pancakeswap.finance" target="_blank">BUY RP1</a>
      </nav>
      <button class="nav-toggle" id="navToggle" aria-label="Toggle navigation">☰</button>
    </div>
  </header>

  <main>
    <!-- HERO -->
    <section id="home" class="hero">
      <div class="container hero-grid">
        <div class="hero-left">
          <img src="https://images.unsplash.com/photo-1633113214663-5f31a74c2ad3?auto=format&fit=crop&w=400&q=80" alt="RP1 Logo" class="logo-large" />
          <h1>Ready Player One</h1>
          <p class="lead">A community token inspired by play, fairness, and an open metaverse experience.</p>

          <div class="stats">
            <div class="stat"><div class="stat-value">25K+</div><div class="stat-label">Holders</div></div>
            <div class="stat"><div class="stat-value">$50M</div><div class="stat-label">Market Cap</div></div>
            <div class="stat"><div class="stat-value">BSC</div><div class="stat-label">Network</div></div>
          </div>

          <div class="contract">
            <label>Contract Address</label>
            <div class="contract-row">
              <input readonly value="0x1A694dB0D264EbD10D2620270e2618784039f92F" id="contractAddress"/>
              <button onclick="copyAddress()">Copy</button>
            </div>
          </div>

          <div class="buttons">
            <a class="btn" href="#tokenomics">View Token Details</a>
            <a class="btn ghost" href="https://pancakeswap.finance" target="_blank">Buy on PancakeSwap</a>
          </div>
        </div>

        <div class="hero-right">
          <div class="price-card">
            <div class="price-top">
              <div class="price-title">RP1 Price</div>
              <div class="price-value" id="priceValue">$1.40728</div>
            </div>
            <div class="price-change" id="priceChange">+1.099%</div>
            <div class="price-controls">
              <button onclick="changeRange('daily')">Daily</button>
              <button onclick="changeRange('weekly')">Weekly</button>
              <button onclick="changeRange('annually')">Annually</button>
            </div>
            <div class="price-graph-placeholder">[Price chart placeholder]</div>
            <div class="links">
              <a href="#">DexTools</a>
              <a href="#">TradingView</a>
              <a href="#">CoinMarketCap</a>
              <a href="#">CoinGecko</a>
              <a href="#">BscScan</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about" class="section">
      <div class="container">
        <h2>About RP1</h2>
        <p class="muted">RP1 is a community token combining play, community governance, and global impact in a metaverse experience.</p>
        <div class="about-grid">
          <div class="card">
            <img src="https://images.unsplash.com/photo-1621609776062-7b6d5a3bb2a1?auto=format&fit=crop&w=800&q=80" alt="About RP1" />
            <p>RP1 thrives in the RZ OASIS: a shared digital world where tokens have real utility across creative experiences.</p>
          </div>
          <div class="card">
            <h4>Mission</h4>
            <ol>
              <li>Transparency as foundation</li>
              <li>Inclusion as design</li>
              <li>Gamification as engagement</li>
              <li>Technology as service</li>
              <li>Community as power</li>
            </ol>
          </div>
        </div>
      </div>
    </section>

    <!-- ROADMAP -->
    <section id="roadmap" class="section alt">
      <div class="container">
        <h2>Roadmap</h2>
        <div class="timeline">
          <div class="timeline-item">Q1 2025 – Token Launch</div>
          <div class="timeline-item">Q2 2025 – Community Events</div>
          <div class="timeline-item">Q3 2025 – Partnerships & Integrations</div>
          <div class="timeline-item">Q4 2025 – Marketplace Expansion</div>
        </div>
      </div>
    </section>

    <!-- TOKENOMICS -->
    <section id="tokenomics" class="section">
      <div class="container">
        <h2>Tokenomics</h2>
        <div class="token-grid">
          <div class="card small"><h4>Liquidity</h4><p>40%</p></div>
          <div class="card small"><h4>Community</h4><p>30%</p></div>
          <div class="card small"><h4>Team</h4><p>15%</p></div>
          <div class="card small"><h4>Marketing</h4><p>15%</p></div>
        </div>
      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer class="site-footer">
    <div class="container footer-inner">
      <div>
        <img src="https://images.unsplash.com/photo-1633113214663-5f31a74c2ad3?auto=format&fit=crop&w=100&q=80" alt="Logo" class="footer-logo">
        <p>© 2025 RP1 Token — All Rights Reserved</p>
      </div>
      <div class="footer-links">
        <a href="#">Privacy</a>
        <a href="#">Terms</a>
        <a href="#">Contact</a>
      </div>
    </div>
  </footer>

  <!-- SCRIPT -->
  <script>
    // Navbar toggle
    const navToggle = document.getElementById('navToggle');
    const mainNav = document.getElementById('mainNav');
    navToggle.addEventListener('click', () => mainNav.classList.toggle('show'));

    // Scroll header color
    window.addEventListener('scroll', () => {
      document.querySelector('.site-header').classList.toggle('scrolled', window.scrollY > 50);
    });

    // Copy contract address
    function copyAddress(){
      const input = document.getElementById('contractAddress');
      navigator.clipboard.writeText(input.value)
        .then(() => alert('Contract address copied!'))
        .catch(() => alert('Copy failed. Copy manually.'));
    }

    // Mock price change
    const priceValue = document.getElementById('priceValue');
    const priceChange = document.getElementById('priceChange');
    function changeRange(range){
      const values = {
        daily: { price: "$1.40728", change: "+1.099%" },
        weekly: { price: "$1.32", change: "-4.5%" },
        annually: { price: "$0.98", change: "+43.2%" }
      };
      const v = values[range] || values.daily;
      priceValue.textContent = v.price;
      priceChange.textContent = v.change;
      priceChange.style.color = v.change.includes('-') ? '#ff8080' : '#7cff9e';
    }
  </script>
</body>
</html>
