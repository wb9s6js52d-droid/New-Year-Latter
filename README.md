<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
	<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600&family=Caveat:wght@500;600&family=Noto+Serif:ital,wght@0,400;0,500;1,400;1,500&display=swap" rel="stylesheet">

  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#dce8e1" />
  <title>Một lời chúc đầu năm · 2027</title>
  <style>
    :root {
      --sky: #dce8e1;
      --sky-deep: #c9d9d2;
      --ink: #354b49;
      --ink-soft: #617572;
      --paper: #fff8e9;
      --paper-edge: #e8dac0;
      --rust: #b8755f;
      --gold: #c99b56;
      --sage: #a9b9a1;
      --sage-dark: #7e9688;
      --shadow: rgba(48, 69, 63, .16);
    }

    * { box-sizing: border-box; }
    html, body { margin: 0; min-height: 100%; }
    body {
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 26px;
      color: var(--ink);
      background:
        radial-gradient(ellipse at 18% 15%, rgba(227, 206, 164, .18), transparent 27%),
        radial-gradient(ellipse at 82% 83%, rgba(154, 180, 166, .17), transparent 30%),
        #243a3d;
      font-family: 'Noto Serif', Georgia, 'Times New Roman', serif;
    }

    button { font: inherit; }
    .phone {
      position: relative;
      isolation: isolate;
      width: min(410px, 100%);
      height: min(860px, calc(100dvh - 52px));
      min-height: 650px;
      overflow: hidden;
      border: 9px solid #172a2d;
      border-radius: 43px;
      background: var(--sky);
      box-shadow: 0 28px 80px rgba(0,0,0,.34), inset 0 0 0 1px rgba(255,255,255,.55);
    }

    .scene {
      position: absolute;
      inset: 0;
      overflow: hidden;
      background:
        radial-gradient(circle at 50% 30%, rgba(255,255,255,.52), transparent 35%),
        linear-gradient(180deg, #e5eee7 0%, #dce8e1 53%, #d1e0d6 100%);
    }

    .grain {
      position: absolute;
      inset: 0;
      z-index: 1;
      opacity: .15;
      pointer-events: none;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.17'/%3E%3C/svg%3E");
      mix-blend-mode: multiply;
    }

    .topbar {
      position: absolute;
      z-index: 4;
      top: 43px;
      left: 27px;
      right: 27px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      color: var(--ink-soft);
      font-family: 'Be Vietnam Pro', Arial, sans-serif;
      font-size: 10px;
      letter-spacing: .17em;
      text-transform: uppercase;
    }
    .topbar .year { font-size: 12px; letter-spacing: .22em; color: var(--rust); }

    .intro {
      position: absolute;
      z-index: 3;
      top: 108px;
      left: 25px;
      right: 25px;
      text-align: center;
      transition: opacity .5s ease, transform .6s ease;
    }
    .eyebrow {
      margin: 0 0 13px;
      color: var(--rust);
      font-family: 'Caveat', 'Be Vietnam Pro', cursive;
      font-size: 12px;
      letter-spacing: .12em;
    }
    h1 {
      margin: 0;
      font-size: clamp(36px, 10vw, 46px);
      line-height: .98;
      font-weight: 400;
      letter-spacing: -.055em;
    }
    h1 span { display: block; color: var(--rust); font-style: italic; }
    .intro-note {
      margin: 16px 0 0;
      color: #687b73;
      font-family: 'Caveat', 'Be Vietnam Pro', cursive;
      font-size: 12px;
      line-height: 1.7;
    }

    .moon {
      position: absolute;
      z-index: 2;
      width: 57px;
      height: 57px;
      top: 238px;
      right: 42px;
      color: #c69d62;
      transform: rotate(-18deg);
      animation: moon-drift 6s ease-in-out infinite;
    }
    .doodle-star { position: absolute; z-index: 2; color: var(--gold); animation: twinkle 3.2s ease-in-out infinite; }
    .doodle-star.s1 { width: 20px; top: 205px; left: 46px; animation-delay: .3s; }
    .doodle-star.s2 { width: 13px; top: 310px; left: 82px; animation-delay: 1.2s; }
    .doodle-star.s3 { width: 17px; top: 350px; right: 50px; animation-delay: .7s; }
    .doodle-star.s4 { width: 11px; top: 158px; right: 93px; animation-delay: 1.8s; }

    .envelope-wrap {
      position: absolute;
      touch-action: manipulation;
      z-index: 5;
      left: 50%;
      top: 54%;
      width: 274px;
      height: 190px;
      transform: translate(-50%, -50%);
      cursor: pointer;
      -webkit-tap-highlight-color: transparent;
      outline: none;
      transition: transform .65s cubic-bezier(.2,.8,.2,1), opacity .4s ease;
    }
    .envelope-wrap:focus-visible { filter: drop-shadow(0 0 0.28rem rgba(184,117,95,.75)); }
    .envelope-shadow {
      position: absolute;
      width: 84%;
      height: 24px;
      left: 8%;
      bottom: -7px;
      border-radius: 50%;
      background: rgba(67, 88, 77, .17);
      filter: blur(9px);
    }
    .envelope {
      position: absolute;
      inset: 10px 0 0;
      filter: drop-shadow(0 9px 8px rgba(65, 83, 70, .10));
    }
    .envelope svg { width: 100%; height: 100%; overflow: visible; }
    .env-back { fill: #e8d4b5; stroke: #8c8270; stroke-width: 2.2; stroke-linejoin: round; }
    .env-paper { fill: #fff9ec; stroke: #b7a68a; stroke-width: 1.8; }
    .env-front { fill: #ead9bd; stroke: #8c8270; stroke-width: 2.2; stroke-linejoin: round; }
    .env-flap {
      fill: #f0dfc2;
      stroke: #8c8270;
      stroke-width: 2.2;
      stroke-linejoin: round;
      transform-origin: 150px 54px;
      transition: transform .8s cubic-bezier(.2,.75,.2,1);
    }
    .wax { fill: var(--rust); stroke: #95634f; stroke-width: 1.6; }
    .wax-mark { fill: none; stroke: #f7e8d1; stroke-width: 1.5; stroke-linecap: round; }
    .env-dash { fill: none; stroke: rgba(117,103,82,.48); stroke-width: 1.5; stroke-linecap: round; stroke-dasharray: 2 6; }
    .envelope-wrap:hover { transform: translate(-50%, -52%) rotate(-1deg); }
    .envelope-wrap:active { transform: translate(-50%, -48%) scale(.985); }

    .tap-hint {
      position: absolute;
      z-index: 5;
      top: calc(54% + 115px);
      left: 0;
      right: 0;
      text-align: center;
      color: #6b7d73;
      font-family: 'Caveat', 'Be Vietnam Pro', cursive;
      font-size: 12px;
      letter-spacing: .04em;
      transition: opacity .35s ease, transform .35s ease;
    }
    .tap-hint::after { content: '↗'; display: inline-block; margin-left: 7px; color: var(--rust); transform: rotate(15deg); }

    .landscape {
      position: absolute;
      z-index: 1;
      left: 0;
      right: 0;
      bottom: 0;
      width: 100%;
      height: 245px;
      pointer-events: none;
    }
    .landscape path, .landscape line, .landscape circle, .landscape ellipse { stroke-linecap: round; stroke-linejoin: round; }
    .hill-back { fill: #b9cbb8; stroke: #829b8d; stroke-width: 2; }
    .hill-front { fill: #a5bba5; stroke: #779283; stroke-width: 2; }
    .ground-line { fill: none; stroke: #6f8b7c; stroke-width: 2; opacity: .85; }
    .grass { fill: none; stroke: #6f8b7c; stroke-width: 1.8; }
    .flower { fill: #f7edda; stroke: #a17e68; stroke-width: 1.3; }

    .footer-note {
      position: absolute;
      z-index: 3;
      bottom: 22px;
      left: 0;
      right: 0;
      text-align: center;
      color: #637a70;
      font-family: 'Caveat', 'Be Vietnam Pro', cursive;
      font-size: 10px;
      letter-spacing: .04em;
      transition: opacity .4s ease;
    }

    .letter {
      position: absolute;
      z-index: 6;
      width: min(340px, calc(100% - 34px));
      max-height: calc(100% - 34px - env(safe-area-inset-top) - env(safe-area-inset-bottom));
      overflow-y: auto;
      overscroll-behavior: contain;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: thin;
      scrollbar-color: rgba(126,150,136,.45) transparent;
      min-height: 0;
      left: 50%;
      top: 50%;
      padding: 25px 22px 20px;
      border: 1.5px solid #c7b89c;
      border-radius: 3px 5px 4px 3px;
      background:
        repeating-linear-gradient(0deg, transparent 0 27px, rgba(153,163,146,.12) 27px 28px),
        var(--paper);
      box-shadow: 0 18px 38px rgba(55, 73, 64, .2);
      opacity: 0;
      pointer-events: none;
      transform: translate(-50%, -35%) scale(.54) rotate(-4deg);
      transition: opacity .55s ease, transform .8s cubic-bezier(.16,.82,.2,1);
    }
    .letter::before, .letter::after {
      content: '';
      position: absolute;
      top: 9px;
      width: 14px;
      height: 14px;
      border-top: 1px solid #c3b397;
    }
    .letter::before { left: 9px; border-left: 1px solid #c3b397; }
    .letter::after { right: 9px; border-right: 1px solid #c3b397; }
    .letter-kicker {
      margin: 0 0 15px;
      color: var(--rust);
      text-align: center;
      font-family: 'Be Vietnam Pro', Arial, sans-serif;
      font-size: 10px;
      letter-spacing: .15em;
      text-transform: uppercase;
    }
    .letter h2 {
      margin: 0 0 16px;
      color: #465d54;
      text-align: center;
      font-family: 'Noto Serif', Georgia, 'Times New Roman', serif;
      font-size: 25px;
      font-weight: 400;
      font-style: italic;
      line-height: 1.1;
    }
    .letter-copy {
      margin: 0;
      color: #53665e;
      font-family: 'Noto Serif', Georgia, 'Times New Roman', serif;
      font-size: 13px;
      font-weight: 400;
      line-height: 1.85;
      letter-spacing: 0 !important;
      word-spacing: 0 !important;
      text-align: left !important;
      text-align-last: auto;
      text-justify: none;
      word-break: normal;
      overflow-wrap: break-word;
      font-kerning: normal;
      font-variant-ligatures: common-ligatures;
      font-feature-settings: "kern" 1, "liga" 1;
    }
    .letter-sign {
      margin-top: 18px;
      color: var(--rust);
      font-family: 'Caveat', 'Be Vietnam Pro', cursive;
      font-size: 21px;
      font-weight: 600;
      letter-spacing: 0 !important;
      word-spacing: 0 !important;
      text-align: right;
    }
    .close-letter {
      display: block;
      touch-action: manipulation;
      -webkit-appearance: none;
      margin: 16px auto 0;
      padding: 7px 13px;
      border: 1px solid #b8a78d;
      border-radius: 50px;
      background: rgba(255,255,255,.25);
      color: #65766d;
      font-family: 'Be Vietnam Pro', Arial, sans-serif;
      font-size: 10px;
      cursor: pointer;
      transition: background .2s ease, color .2s ease;
    }
    .close-letter:hover { background: #e9dbc1; color: #354b49; }

    .sparkle-layer { position: absolute; inset: 0; z-index: 8; overflow: hidden; pointer-events: none; }
    .burst-star {
      position: absolute;
      left: 50%; top: 54%;
      width: var(--size, 14px);
      height: var(--size, 14px);
      color: var(--gold);
      opacity: 0;
      transform: translate(-50%,-50%) scale(.2) rotate(0deg);
      animation: burst .95s cubic-bezier(.1,.7,.25,1) forwards;
      animation-delay: var(--delay, 0s);
    }

    .phone.is-open .intro { opacity: .15; transform: translateY(-10px); }
    .phone.is-open .envelope-wrap { transform: translate(-50%, -39%) scale(.88); opacity: .8; z-index: 3; }
    .phone.is-open .env-flap { transform: rotateX(180deg); }
    .phone.is-open .tap-hint { opacity: 0; transform: translateY(8px); pointer-events: none; }
    .phone.is-open .letter { opacity: 1; pointer-events: auto; transform: translate(-50%, -50%) scale(1) rotate(-1deg); }
    .phone.is-open .footer-note { opacity: .35; }

    @keyframes burst {
      0% { opacity: 0; transform: translate(-50%,-50%) scale(.2) rotate(0deg); }
      18% { opacity: 1; }
      100% { opacity: 0; transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1) rotate(70deg); }
    }
    @keyframes twinkle { 0%,100% { opacity: .55; transform: scale(.86) rotate(0deg); } 50% { opacity: 1; transform: scale(1.12) rotate(12deg); } }
    @keyframes moon-drift { 0%,100% { transform: translateY(0) rotate(-18deg); } 50% { transform: translateY(-7px) rotate(-13deg); } }

    @media (max-width: 520px) {
      body { display: block; padding: 0; background: var(--sky); }
      .phone { width: 100%; height: 100vh; height: 100dvh; min-height: 0; border: 0; border-radius: 0; box-shadow: none; }
      .topbar { top: max(42px, env(safe-area-inset-top)); }
      .footer-note { bottom: max(19px, env(safe-area-inset-bottom)); }
      .letter { width: min(390px, calc(100% - 28px)); max-height: calc(100% - 28px - env(safe-area-inset-top) - env(safe-area-inset-bottom)); padding: 22px 19px 18px; }
      .letter h2 { font-size: clamp(21px, 6vw, 25px); }
      .letter-copy { font-size: 13px; line-height: 1.75; }
      .letter-sign { margin-top: 14px; }
    }
    @media (max-height: 720px) and (min-width: 521px) {
      .intro { top: 82px; }
      .moon { top: 195px; }
      .envelope-wrap { top: 56%; transform: translate(-50%, -50%) scale(.88); }
      .tap-hint { top: calc(56% + 100px); }
      .letter { top: 50%; min-height: 320px; padding-top: 21px; }
      .letter-copy { font-size: 12px; line-height: 1.75; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; scroll-behavior: auto !important; }
    }
  </style>
</head>
<body>
  <main class="phone" id="phone" aria-label="Thiệp chúc mừng năm mới 2027">
    <div class="scene">
      <div class="grain"></div>
      <div class="topbar"><span>A LITTLE NEW YEAR NOTE</span><span class="year">20 · 27</span></div>

      <section class="intro">
        <p class="eyebrow">✳ một khởi đầu dịu dàng ✳</p>
        <h1>Chúc mừng <span>năm mới</span></h1>
        <p class="intro-note">Có một điều nhỏ xíu<br>em muốn gửi đến anh.</p>
      </section>

      <svg class="moon" viewBox="0 0 64 64" aria-hidden="true">
        <path d="M42 8c-12 3-20 16-16 29 4 12 16 18 28 14C45 61 25 61 13 48 1 35 5 14 21 5c7-4 15-3 21 3Z" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
        <path d="M43 17c2 2 3 4 3 6M52 31l2 2" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
      </svg>

      <svg class="doodle-star s1" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2c.5 6.2 3.8 9.5 10 10-6.2.5-9.5 3.8-10 10C11.5 15.8 8.2 12.5 2 12c6.2-.5 9.5-3.8 10-10Z" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/></svg>
      <svg class="doodle-star s2" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2c.5 6.2 3.8 9.5 10 10-6.2.5-9.5 3.8-10 10C11.5 15.8 8.2 12.5 2 12c6.2-.5 9.5-3.8 10-10Z" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/></svg>
      <svg class="doodle-star s3" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2c.5 6.2 3.8 9.5 10 10-6.2.5-9.5 3.8-10 10C11.5 15.8 8.2 12.5 2 12c6.2-.5 9.5-3.8 10-10Z" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/></svg>
      <svg class="doodle-star s4" viewBox="0 0 24 24" aria-hidden="true"><path d="M12 2c.5 6.2 3.8 9.5 10 10-6.2.5-9.5 3.8-10 10C11.5 15.8 8.2 12.5 2 12c6.2-.5 9.5-3.8 10-10Z" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/></svg>

      <svg class="landscape" viewBox="0 0 410 245" preserveAspectRatio="none" aria-hidden="true">
        <path class="hill-back" d="M-8 111C42 80 83 83 123 111c39 27 75 23 111-5 50-39 112-30 184 14v133H-8Z"/>
        <path class="hill-front" d="M-8 155c51-29 91-23 132-2 38 19 74 17 115-5 57-31 112-14 179 18v87H-8Z"/>
        <path class="ground-line" d="M-2 185c41-18 81-15 113 0 39 18 83 14 116-4 43-23 91-18 181 7"/>
        <g class="grass">
          <path d="M48 212l-5-17m5 17 6-13m-6 13-13-9M89 226l-2-18m2 18 8-12m-8 12-11-7M337 211l-4-18m4 18 7-12m-7 12-11-8M374 228l-1-16m1 16 8-10m-8 10-10-7"/>
          <path d="M146 231l-3-12m3 12 6-9m-6 9-8-5M275 229l-2-13m2 13 6-9m-6 9-8-5"/>
        </g>
        <g transform="translate(65 188)">
          <path d="M0 16c-5-8-2-14 3-15 5-1 8 5 6 10-1 3-4 5-9 5Z" fill="#d5aa8e" stroke="#8e7665" stroke-width="1.4"/>
          <path d="M3 5c1-3 4-3 5 0M4 11l2 1" fill="none" stroke="#8e7665" stroke-width="1.2" stroke-linecap="round"/>
        </g>
        <g transform="translate(308 191)">
          <path d="M0 15c-4-7-1-13 4-13s8 6 6 11c-1 3-5 4-10 2Z" fill="#d5aa8e" stroke="#8e7665" stroke-width="1.4"/>
          <path d="M4 5c2-3 4-2 5 0M5 11l2 1" fill="none" stroke="#8e7665" stroke-width="1.2" stroke-linecap="round"/>
        </g>
        <g transform="translate(190 206)">
          <path d="M0 10c0-5 4-9 9-9s9 4 9 9" fill="none" stroke="#7e9688" stroke-width="1.5"/>
          <path d="M9 1v-5m-3 2 3-2 3 2" fill="none" stroke="#7e9688" stroke-width="1.3"/>
        </g>
        <g transform="translate(24 220)"><path class="flower" d="M0-5c2-4 5-2 4 1 4-2 6 2 2 4 1 4-3 5-5 2-3 3-6 0-3-3-3-3 0-6 2-4Z"/><circle r="1.7" fill="#c99b56" stroke="none"/></g>
        <g transform="translate(390 199)"><path class="flower" d="M0-5c2-4 5-2 4 1 4-2 6 2 2 4 1 4-3 5-5 2-3 3-6 0-3-3-3-3 0-6 2-4Z"/><circle r="1.7" fill="#c99b56" stroke="none"/></g>
      </svg>

      <button class="envelope-wrap" id="openEnvelope" aria-label="Mở lá thư chúc mừng năm mới" aria-expanded="false">
        <span class="envelope-shadow"></span>
        <span class="envelope">
          <svg viewBox="0 0 300 210" role="img" aria-label="Phong bì giấy vẽ tay">
            <path class="env-back" d="M17 52Q17 43 27 43H273Q283 43 283 53V180Q283 190 273 190H27Q17 190 17 180Z"/>
            <path class="env-paper" d="M42 61Q42 54 50 54H250Q258 54 258 62V159H42Z"/>
            <path class="env-dash" d="M53 79h194M53 91h150M53 103h174"/>
            <path class="env-front" d="M18 69 150 157 282 69V180Q282 190 272 190H28Q18 190 18 180Z"/>
            <path d="M18 69 150 157 282 69" fill="none" stroke="#9b8a73" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"/>
            <path class="env-flap" d="M18 53Q18 43 28 43H272Q282 43 282 53L150 145Z"/>
            <path class="wax" d="M150 111c-15 0-24 8-24 20 0 13 11 21 24 21s24-8 24-21c0-12-9-20-24-20Z"/>
            <path class="wax-mark" d="M150 117c-4 6-11 11-11 16 0 8 8 12 11 4 3 8 11 4 11-4 0-5-7-10-11-16Z"/>
          </svg>
        </span>
      </button>
      <div class="tap-hint" id="tapHint">chạm nhẹ để mở thư</div>

      <article class="letter" id="letter" aria-hidden="true">
        <p class="letter-kicker">✦ một lời nhắn đầu năm ✦</p>
        <h2>Gửi người em thương,</h2>
        <p class="letter-copy">
          Chúc ông chã của em năm mới thật nhiều may mắn thật nhiều niềm vui nha, mong anh năm nay bớt muộn phiền, may mắn hơn, anh sẽ chạm tới được những điều mà mình ấp ủ, và em mong anh hạnh phúc hơn không chỉ năm nay mà còn nhiều năm tới nữa, mong anh thật nhiều sức khoẻ, cảm ơn anh đã trở thành một phần bên trong em, cho em biết cảm giác được yêu thương là như thế nào. Em có nhiều điều muốn nói hơn nữa có lẽ lá thư này là không đủ nên em sẽ thể hiện nó qua hành động của em, quan tâm và lo lắng cho anh...vì anh là người mà em thương nhất! Năm mới vui vẻ nha "yêu dấu" của em.
          <br><br>
          Cảm ơn vì đã có mặt trong hành trình của em. Năm mới, mình lại cùng nhau tạo thêm thật nhiều kỷ niệm đẹp anh nhé.
        </p>
        <p class="letter-sign">Thương anh thật nhiều ♡</p>
        <svg class="letter-stamp" viewBox="0 0 40 40" aria-hidden="true"><path d="M20 3c3 7 7 10 15 11-8 1-12 5-15 13C17 19 13 15 5 14 13 13 17 10 20 3Z" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M29 29c2 2 3 4 3 6" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linecap="round"/></svg>
        <button class="close-letter" id="closeLetter">gấp thư lại</button>
      </article>

      <div class="sparkle-layer" id="sparkles" aria-hidden="true"></div>
      <p class="footer-note">made with a little love & lots of wishes</p>
    </div>
  </main>

  <script>
    (() => {
      const phone = document.getElementById('phone');
      const envelope = document.getElementById('openEnvelope');
      const close = document.getElementById('closeLetter');
      const letter = document.getElementById('letter');
      const sparkles = document.getElementById('sparkles');
      let isOpen = false;

      function burstStars() {
        sparkles.replaceChildren();
        const directions = [
          [-116,-92],[-80,-145],[-15,-158],[70,-137],[119,-76],
          [130,8],[92,105],[28,145],[-61,131],[-129,65],[-154,-8],[5,-104]
        ];
        directions.forEach(([dx,dy], index) => {
          const star = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
          star.setAttribute('viewBox','0 0 24 24');
          star.classList.add('burst-star');
          star.style.setProperty('--dx', `${dx}px`);
          star.style.setProperty('--dy', `${dy}px`);
          star.style.setProperty('--delay', `${index * 0.035}s`);
          star.style.setProperty('--size', `${9 + (index % 3) * 4}px`);
          star.innerHTML = '<path d="M12 2c.5 6.2 3.8 9.5 10 10-6.2.5-9.5 3.8-10 10C11.5 15.8 8.2 12.5 2 12c6.2-.5 9.5-3.8 10-10Z" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"/>';
          sparkles.appendChild(star);
        });
        window.setTimeout(() => sparkles.replaceChildren(), 1500);
      }

      function setOpen(next) {
        isOpen = next;
        phone.classList.toggle('is-open', isOpen);
        envelope.setAttribute('aria-expanded', String(isOpen));
        letter.setAttribute('aria-hidden', String(!isOpen));
        if (isOpen) burstStars();
        else sparkles.replaceChildren();
      }

      envelope.addEventListener('click', () => setOpen(!isOpen));
      // iOS Safari: keep the open state responsive to touch and avoid accidental double activation.
      close.addEventListener('click', (event) => {
        event.stopPropagation();
        setOpen(false);
        letter.scrollTop = 0;
        envelope.focus({ preventScroll: true });
      });
      document.addEventListener('keydown', (event) => {
        if (event.key === 'Escape' && isOpen) setOpen(false);
      });
    })();
  </script>
</body>
</html>
