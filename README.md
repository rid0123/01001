[index.html](https://github.com/user-attachments/files/36303497/index.html)
# 01001<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>如履薄冰 · rid工作室</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+SC:wght@400;500;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #ffffff;
      --ink: #1b1b2f;
      --muted: #5f7d92;
      --cyan: #38bdf8;
      --violet: #818cf8;
      --glass: rgba(255,255,255,0.72);
      --glass-border: rgba(56,189,248,0.30);
    }

    * { box-sizing: border-box; }
    html, body { margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      min-height: 100vh;
      color: var(--ink);
      font-family: Inter, "Noto Sans SC", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      background: var(--bg);
      overflow-x: hidden;
    }

    /* ---------- pure white background ---------- */
    .cosmos { position: fixed; inset: 0; z-index: 0; overflow: hidden; pointer-events: none; background: #ffffff; }
    .cosmos > * { display: none; }
    .aurora { position: absolute; border-radius: 50%; filter: blur(80px); opacity: .58; mix-blend-mode: screen; animation: drift 22s ease-in-out infinite alternate; }
    .aurora.a1 { width: 62vw; height: 62vw; left: -18vw; top: -22vw; background: radial-gradient(circle, #4d5cff 0%, rgba(77,92,255,0) 68%); }
    .aurora.a2 { width: 55vw; height: 55vw; right: -16vw; top: 4vh; background: radial-gradient(circle, #a855f7 0%, rgba(168,85,247,0) 70%); animation-delay: -7s; }
    .aurora.a3 { width: 50vw; height: 50vw; left: 22vw; bottom: -24vw; background: radial-gradient(circle, #06b6d4 0%, rgba(6,182,212,0) 70%); animation-delay: -14s; }
    @keyframes drift { from { transform: translate3d(0,0,0) scale(1); } to { transform: translate3d(5vw,4vh,0) scale(1.16); } }

    .bubbles { position: absolute; inset: 0; }
    .bubble {
      position: absolute; border-radius: 50%;
      background: radial-gradient(circle at 30% 28%, rgba(255,255,255,.55), rgba(180,190,255,.16) 28%, rgba(92,120,255,.05) 62%, rgba(145,100,255,.17) 100%);
      border: 1px solid rgba(200,215,255,.26);
      box-shadow: inset 0 0 18px rgba(255,255,255,.26), inset -12px -18px 30px rgba(84,56,220,.24), 0 0 26px rgba(102,145,255,.22);
      backdrop-filter: blur(2px);
      animation: float var(--dur) ease-in-out infinite alternate;
    }
    @keyframes float { from { transform: translate3d(0,0,0); } to { transform: translate3d(var(--dx), var(--dy), 0); } }

    .grid { position: absolute; inset: -50%; background-image: linear-gradient(rgba(150,170,255,.07) 1px, transparent 1px), linear-gradient(90deg, rgba(150,170,255,.07) 1px, transparent 1px); background-size: 64px 64px; transform: perspective(600px) rotateX(62deg); transform-origin: center 70%; opacity: .35; mask-image: linear-gradient(to bottom, transparent, #000 35%, transparent 85%); }
    .noise { position: absolute; inset: 0; opacity: .035; background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E"); }
    .vignette { position: absolute; inset: 0; background: radial-gradient(ellipse at center, transparent 30%, rgba(2,2,12,.72) 100%); }

    /* ---------- layout ---------- */
    .shell { position: relative; z-index: 1; min-height: 100vh; display: flex; flex-direction: column; align-items: center; padding: 36px 20px 64px; }
    .topbar { width: min(1180px, 100%); display: flex; justify-content: space-between; align-items: center; gap: 20px; }
    .brand { display: flex; align-items: center; gap: 12px; font-weight: 600; letter-spacing: .14em; font-size: 13px; text-transform: uppercase; color: #1b4a6b; }
    .brand-dot { width: 9px; height: 9px; border-radius: 50%; background: var(--cyan); box-shadow: 0 0 14px var(--cyan); }
    .status { display: flex; align-items: center; gap: 8px; font-size: 12px; color: #5c7d95; letter-spacing: .08em; }
    .status i { width: 7px; height: 7px; border-radius: 50%; background: #4ade80; box-shadow: 0 0 10px #4ade80; }

    /* ---------- top tabs ---------- */
    .tabs { width: min(1180px, 100%); display: flex; gap: 10px; margin-top: 22px; padding: 6px; border-radius: 999px; background: rgba(56,189,248,.08); border: 1px solid var(--glass-border); backdrop-filter: blur(12px); }
    .tab { flex: 0 0 auto; padding: 10px 28px; border-radius: 999px; border: none; background: transparent; color: #5c7d95; font-family: inherit; font-size: 14px; font-weight: 600; letter-spacing: .1em; cursor: pointer; transition: color .25s ease, background .25s ease, box-shadow .25s ease; }
    .tab:hover { color: #0ea5e9; }
    .tab.active { color: #fff; background: linear-gradient(110deg, #455cff, #7c4dff 55%, #b73cff); box-shadow: 0 8px 22px rgba(124,77,255,.35); }

    .view { width: 100%; display: flex; flex-direction: column; align-items: center; text-align: center; }
    .view[hidden] { display: none; }

    /* ---------- about view: founder ---------- */
    .about { width: 100%; min-height: 52vh; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; }
    .about-kicker { font-size: 12px; letter-spacing: .42em; color: #5b9bc4; text-transform: uppercase; margin-bottom: 20px; }
    .founder-card { margin-top: 10px; padding: 44px 40px 48px; }
    .founder-avatar { width: 96px; height: 96px; margin: 0 auto 22px; border-radius: 50%; object-fit: cover; display: block; border: 3px solid #fff; box-shadow: 0 16px 40px rgba(14,165,233,.35), 0 0 0 2px rgba(56,189,248,.5); }
    .founder-name { margin: 0; font-size: clamp(52px, 9vw, 108px); line-height: 1.05; font-weight: 700; letter-spacing: .04em; background: linear-gradient(100deg, #38bdf8 0%, #4aa8ff 42%, #818cf8 100%); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .founder-title { margin: 14px 0 0; font-size: clamp(15px, 2vw, 19px); color: #1e6b93; font-weight: 600; letter-spacing: .16em; }
    .founder-roles { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; margin-top: 26px; }
    .role-tag { padding: 10px 20px; border-radius: 999px; font-size: 13px; letter-spacing: .08em; color: #1e6b93; background: rgba(56,189,248,.12); border: 1px solid rgba(56,189,248,.4); }
    .founder-desc { margin: 26px auto 0; max-width: 520px; color: var(--muted); line-height: 1.9; font-size: 14px; }

    /* ---------- donate view: playful 404 ---------- */
    .donate { width: 100%; min-height: 52vh; display: flex; flex-direction: column; align-items: center; justify-content: center; }
    .donate-card { margin-top: 10px; padding: 36px 40px 42px; }
    .donate-kicker { font-size: 12px; letter-spacing: .42em; color: #5b9bc4; text-transform: uppercase; margin: 0 0 14px; }
    .donate-404 { margin: 0; font-size: clamp(92px, 18vw, 200px); line-height: 1; font-weight: 700; letter-spacing: .04em; background: linear-gradient(100deg, #38bdf8 0%, #4aa8ff 42%, #818cf8 100%); -webkit-background-clip: text; background-clip: text; color: transparent; filter: drop-shadow(0 10px 24px rgba(56,189,248,.3)); }
    .donate-cat { display: block; width: min(340px, 78vw); height: auto; margin: 4px auto 6px; }
    .donate-note { margin: 0; font-size: 13px; letter-spacing: .18em; color: var(--muted); }
    .donate-note-small { margin: 12px 0 0; font-size: 12px; letter-spacing: .06em; color: #9b96b5; }

    main { width: min(1180px, 100%); display: flex; flex-direction: column; align-items: center; text-align: center; flex: 1; }

    .hero { margin-top: clamp(30px, 7vh, 90px); display: flex; flex-direction: column; align-items: center; }
    .hero-kicker { font-size: 12px; letter-spacing: .42em; color: #5b9bc4; text-transform: uppercase; margin-bottom: 26px; }
    .logo-halo { position: relative; width: clamp(300px, 48vw, 640px); aspect-ratio: 1; display: grid; place-items: center; }
    .logo-ring { position: absolute; inset: 6%; border-radius: 50%; border: 1px solid rgba(56,189,248,.42); box-shadow: 0 0 60px rgba(56,189,248,.16), inset 0 0 50px rgba(129,140,248,.08); animation: spin 44s linear infinite; }
    .logo-ring::before, .logo-ring::after { content: ""; position: absolute; width: 8px; height: 8px; border-radius: 50%; background: var(--cyan); box-shadow: 0 0 16px var(--cyan); }
    .logo-ring::before { top: 12%; left: 10%; }
    .logo-ring::after { bottom: 14%; right: 9%; background: var(--violet); box-shadow: 0 0 16px var(--violet); }
    .logo-ring.inner { inset: 17%; border-style: dashed; opacity: .45; animation-direction: reverse; animation-duration: 60s; }
    @keyframes spin { to { transform: rotate(360deg); } }
    .logo-orbit-dot { position: absolute; width: 9px; height: 9px; border-radius: 50%; background: #38bdf8; box-shadow: 0 0 14px #38bdf8; animation: orbit 12s linear infinite; transform-origin: 0 0; }
    @keyframes orbit { from { transform: rotate(0deg) translateX(clamp(150px,24vw,310px)) rotate(0deg); } to { transform: rotate(360deg) translateX(clamp(150px,24vw,310px)) rotate(-360deg); } }
    .logo-img {
      position: relative; width: 100%; height: 100%; object-fit: contain;
      /* Dark-on-transparent PNG: visible on the white background. */
      filter: drop-shadow(0 6px 18px rgba(30,140,220,.22));
    }
    .logo-glow { position: absolute; inset: 18%; border-radius: 50%; background: radial-gradient(circle, rgba(56,189,248,.2), transparent 68%); filter: blur(24px); }
    .hero h1 { margin: 8px 0 0; font-size: clamp(30px, 5vw, 64px); line-height: 1.12; font-weight: 700; letter-spacing: .06em; color: var(--ink); text-shadow: none; }
    .hero h1 span { background: linear-gradient(100deg, #38bdf8 0%, #4aa8ff 42%, #818cf8 100%); -webkit-background-clip: text; background-clip: text; color: transparent; }
    .hero .tagline { margin-top: 16px; color: var(--muted); letter-spacing: .28em; font-size: clamp(11px, 1.4vw, 14px); }

    .intro { margin-top: clamp(40px, 7vh, 86px); width: min(760px, 100%); padding: 28px 32px 32px; border-radius: 24px; background: linear-gradient(145deg, rgba(255,255,255,.76), rgba(238,249,255,.6)); border: 1px solid var(--glass-border); box-shadow: 0 20px 60px rgba(30,140,220,.14), inset 0 1px 0 rgba(255,255,255,.9); backdrop-filter: blur(18px); }
    .intro h2 { margin: 0 0 18px; font-size: 13px; letter-spacing: .32em; color: #2b86b8; font-weight: 600; }
    .intro p { margin: 0; color: #3b3857; line-height: 1.9; font-size: clamp(14px, 1.7vw, 16px); }
    .intro .platforms { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin: 22px 0 20px; }
    .chip { padding: 7px 15px; border-radius: 999px; font-size: 12px; letter-spacing: .06em; color: #1e6b93; background: rgba(56,189,248,.12); border: 1px solid rgba(56,189,248,.4); }
    .creed { font-size: clamp(21px, 3vw, 30px); font-weight: 700; letter-spacing: .34em; color: #1b3a52; text-shadow: 0 2px 18px rgba(56,189,248,.28); margin-top: 20px; }
    .creed-label { display: block; font-size: 11px; font-weight: 400; letter-spacing: .3em; color: #7a9cb0; margin-bottom: 10px; }

    .cta-wrap { margin-top: 32px; display: flex; flex-direction: column; align-items: center; gap: 14px; }
    .cta {
      position: relative; display: inline-flex; align-items: center; justify-content: center; gap: 12px;
      min-width: 230px; padding: 17px 38px; border-radius: 999px; border: 1px solid rgba(255,255,255,.34);
      color: #fff; font-size: 16px; font-weight: 600; letter-spacing: .24em; text-decoration: none; cursor: pointer;
      background: linear-gradient(110deg, #455cff 0%, #7c4dff 48%, #b73cff 100%);
      box-shadow: 0 16px 46px rgba(91,69,255,.5), inset 0 1px 0 rgba(255,255,255,.35);
      transition: transform .25s ease, box-shadow .25s ease, filter .25s ease;
    }
    .cta::before { content: ""; position: absolute; inset: -2px; border-radius: inherit; background: linear-gradient(110deg, #7ff3ff, #b388ff, #ff9de2); z-index: -1; opacity: .45; filter: blur(12px); transition: opacity .25s ease; }
    .cta:hover { transform: translateY(-3px); box-shadow: 0 22px 60px rgba(130,80,255,.66), inset 0 1px 0 rgba(255,255,255,.45); filter: brightness(1.1); }
    .cta:hover::before { opacity: .85; }
    .cta:active { transform: translateY(0); }
    .cta svg { width: 18px; height: 18px; }
    .cta-hint { font-size: 12px; color: #7d7896; letter-spacing: .08em; }

    footer { width: min(1180px,100%); margin-top: 64px; padding-top: 20px; border-top: 1px solid rgba(0,0,0,.10); display: flex; justify-content: space-between; gap: 16px; font-size: 11px; color: #6f6c86; letter-spacing: .1em; }

    /* ---------- join hint ---------- */
    .qq-number { display: inline-flex; align-items: center; gap: 10px; padding: 7px 14px; border-radius: 10px; background: rgba(56,189,248,.1); border: 1px solid rgba(56,189,248,.42); font-size: 14px; letter-spacing: .12em; color: #1e6b93; }
    .copy-btn { margin-top: 4px; background: none; border: none; color: #5c8aa5; font-size: 12px; cursor: pointer; letter-spacing: .08em; }
    .copy-btn:hover { color: #0ea5e9; }

    /* ---------- add-QQ dialog ---------- */
    .modal { position: fixed; inset: 0; z-index: 50; display: none; align-items: center; justify-content: center; padding: 24px; background: rgba(20,16,45,.45); backdrop-filter: blur(6px); }
    .modal.open { display: flex; }
    .modal-card { position: relative; width: min(420px, 100%); padding: 38px 30px 34px; border-radius: 24px; text-align: center; background: #fff; border: 1px solid var(--glass-border); box-shadow: 0 30px 90px rgba(30,140,220,.25); }
    .modal-close { position: absolute; top: 14px; right: 18px; background: none; border: none; font-size: 22px; line-height: 1; color: #7ba6c0; cursor: pointer; }
    .modal-close:hover { color: #0ea5e9; }
    .modal-card .founder-avatar { width: 84px; height: 84px; margin-bottom: 16px; }
    .modal-card h3 { margin: 0 0 6px; font-size: 22px; color: var(--ink); }
    .modal-card p { margin: 0 0 20px; font-size: 13px; color: var(--muted); line-height: 1.7; }
    .modal-number { display: block; margin: 0 0 20px; padding: 14px; border-radius: 12px; background: rgba(56,189,248,.1); border: 1px solid rgba(56,189,248,.42); font-size: 24px; font-weight: 700; letter-spacing: .1em; color: #1e6b93; }

    @media (max-width: 640px) {
      .shell { padding: 22px 16px 48px; }
      .intro { padding: 24px 20px 28px; }
      .creed { letter-spacing: .2em; }
      .join-card { padding: 30px 22px; }
      footer { flex-direction: column; text-align: center; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: .001ms !important; animation-iteration-count: 1 !important; }
    }
  </style>
</head>
<body>
  <div class="cosmos" aria-hidden="true">
    <div class="aurora a1"></div><div class="aurora a2"></div><div class="aurora a3"></div>
    <div class="grid"></div>
    <div class="bubbles" id="bubbles"></div>
    <div class="noise"></div><div class="vignette"></div>
  </div>

  <div class="shell">
    <header class="topbar">
      <div class="brand"><span class="brand-dot"></span> RID · GAME STUDIO</div>
      <div class="status"><i></i> RECRUITING</div>
    </header>

    <nav class="tabs" aria-label="页面导航">
      <button class="tab active" type="button" data-view="home">首页</button>
      <button class="tab" type="button" data-view="about">了解</button>
      <button class="tab" type="button" data-view="donate">捐赠</button>
    </nav>

    <main>
      <div class="view" id="view-home">
      <section class="hero" id="home">
        <div class="hero-kicker">WELCOME TO OUR STUDIO</div>
        <div class="logo-halo">
          <div class="logo-glow"></div>
          <div class="logo-ring"></div>
          <div class="logo-ring inner"></div>
          <div class="logo-orbit-dot"></div>
          <img src="assets/logo-comic-transparent.png" alt="工作室 Logo" class="logo-img" />
        </div>
        <h1>如履薄冰 <span>rid工作室</span></h1>
        <div class="tagline">BUILD · PLAY · EXPLORE</div>
      </section>

      <section class="intro">
        <h2>STUDIO OVERVIEW / 工作室简介</h2>
        <p>本工作室基于 Roblox、Microsoft、Minecraft、Java 等平台与技术，属于 rid 游戏工作室。</p>
        <div class="platforms">
          <span class="chip">Roblox</span><span class="chip">Microsoft</span><span class="chip">Minecraft</span><span class="chip">Java</span>
        </div>
        <div class="creed"><span class="creed-label">MAIN CREED / 主宣言</span>如履薄冰</div>
      </intro>

      <div class="cta-wrap">
        <a href="https://qm.qq.com/q/1d3szaksOg" class="cta" id="joinBtn">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M19 8v6M22 11h-6"/></svg>
          加入我们
        </a>
        <div class="cta-hint">点击打开 QQ 加群页面，群号</div>
        <span class="qq-number">980805806</span>
        <button class="copy-btn" id="copyBtn" type="button">复制群号</button>
      </div>
      </div><!-- /#view-home -->

      <div class="view about" id="view-about" hidden>
        <section class="hero">
          <div class="about-kicker">FOUNDER / 创始人</div>
        </section>
        <div class="intro founder-card">
          <img class="founder-avatar" src="https://q1.qlogo.cn/g?b=qq&amp;nk=3508703171&amp;s=640" alt="rid冰 的 QQ 头像" />
          <h1 class="founder-name">rid冰</h1>
          <p class="founder-title">rid 工作室创始人</p>
          <div class="founder-roles">
            <span class="role-tag">工作室创始人</span>
            <span class="role-tag">出版社创始者</span>
            <span class="role-tag">Logo 设计者</span>
          </div>
          <p class="founder-desc">rid冰 是 rid 工作室的创始人，也是工作室 Logo 的设计者。想了解更多，欢迎加我的 QQ。</p>
          <div class="cta-wrap">
            <button type="button" class="cta" id="founderAddBtn">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M19 8v6M22 11h-6"/></svg>
              加我的 QQ：3508703171
            </button>
            <div class="cta-hint">点击按钮查看添加方式</div>
          </div>
        </div>
      </div>

      <div class="view donate" id="view-donate" hidden>
        <div class="intro donate-card">
          <p class="donate-kicker">DONATE / 捐赠</p>
          <h1 class="donate-404">404</h1>
          <p class="donate-note-small">开发者并没有设计这一个，后面再说吧。</p>
          <img class="donate-cat" src="assets/donate-cat.png" alt="懒洋洋趴在计算机上的猫" />
          <p class="donate-note">这只是在玩而已</p>
        </div>
      </div>
    </main>

    <footer>
      <span>© 2026 如履薄冰 · RID GAME STUDIO</span>
      <span>QQ GROUP 980805806</span>
    </footer>
  </div>

  <div class="modal" id="addModal" role="dialog" aria-modal="true" aria-label="添加 QQ 好友">
    <div class="modal-card">
      <button class="modal-close" id="modalClose" type="button" aria-label="关闭">×</button>
      <img class="founder-avatar" src="https://q1.qlogo.cn/g?b=qq&amp;nk=3508703171&amp;s=640" alt="rid冰 的 QQ 头像" />
      <h3>rid冰 的 QQ</h3>
      <p>打开手机 QQ → 点击右上角「+」→「加好友」→ 搜索下方号码即可添加我</p>
      <span class="modal-number">3508703171</span>
      <button type="button" class="cta" id="modalCopyBtn">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg>
        复制 QQ 号
      </button>
    </div>
  </div>

  <script>
    // Generate floating tech bubbles with deterministic positions.
    const bubbleLayer = document.getElementById('bubbles');
    const bubbles = [
      [8, 70, 130, 11], [24, 18, 64, 16], [39, 78, 190, 10], [62, 24, 96, 15],
      [78, 66, 150, 12], [90, 20, 78, 18], [14, 42, 48, 20], [52, 46, 38, 22],
      [70, 88, 70, 17], [33, 35, 28, 24], [86, 50, 110, 13], [5, 14, 84, 19]
    ];
    bubbles.forEach(([x, y, size, dur], i) => {
      const el = document.createElement('div');
      el.className = 'bubble';
      el.style.cssText = `left:${x}%;top:${y}%;width:${size}px;height:${size}px;--dur:${dur}s;--dx:${(i%2?1:-1)*(18+i*4)}px;--dy:${(i%3?1:-1)*(20+i*3)}px;animation-delay:${-i*1.7}s`;
      bubbleLayer.appendChild(el);
    });

    // Top tabs: switch between home / about / donate views.
    const tabs = document.querySelectorAll('.tab');
    const views = document.querySelectorAll('.view');
    function showView(view) {
      tabs.forEach(t => t.classList.toggle('active', t.dataset.view === view));
      views.forEach(v => { v.hidden = v.id !== `view-${view}`; });
    }
    tabs.forEach(t => t.addEventListener('click', () => showView(t.dataset.view)));

    // "加入我们" is a plain link to the official QQ group join page (qm.qq.com).
    // In mobile QQ it opens the real "加入群聊" confirmation page directly.
    const copyBtn = document.getElementById('copyBtn');
    const QQ_GROUP = '980805806';
    copyBtn.addEventListener('click', async () => {
      try { await navigator.clipboard.writeText(QQ_GROUP); copyBtn.textContent = `已复制 ${QQ_GROUP} ✓`; }
      catch { copyBtn.textContent = `请手动复制：${QQ_GROUP}`; }
      setTimeout(() => copyBtn.textContent = '复制群号', 2200);
    });

    // "加我的 QQ" opens a dialog with the number instead of a mqqapi:// link,
    // which shows a blank page on desktop browsers that cannot handle the scheme.
    const FOUNDER_QQ = '3508703171';
    const addModal = document.getElementById('addModal');
    const modalClose = document.getElementById('modalClose');
    const modalCopyBtn = document.getElementById('modalCopyBtn');
    const founderAddBtn = document.getElementById('founderAddBtn');
    founderAddBtn.addEventListener('click', () => addModal.classList.add('open'));
    modalClose.addEventListener('click', () => addModal.classList.remove('open'));
    addModal.addEventListener('click', e => { if (e.target === addModal) addModal.classList.remove('open'); });
    document.addEventListener('keydown', e => { if (e.key === 'Escape') addModal.classList.remove('open'); });
    modalCopyBtn.addEventListener('click', async () => {
      try { await navigator.clipboard.writeText(FOUNDER_QQ); modalCopyBtn.lastChild.textContent = ' 已复制 ✓'; }
      catch { modalCopyBtn.textContent = `请手动复制：${FOUNDER_QQ}`; }
      setTimeout(() => { modalCopyBtn.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></svg> 复制 QQ 号'; }, 2200);
    });
  </script>
</body>
</html>
