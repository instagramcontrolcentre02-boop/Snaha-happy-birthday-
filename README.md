<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday, Sneha 🎂✨</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Montserrat:wght@300;400;500&display=swap');

  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    background: #0d090a;
    color: #fdf6f0;
    font-family: 'Montserrat', sans-serif;
    height: 100vh;
    width: 100vw;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  /* Ambient glowing gradient */
  .bg-glow {
    position: fixed;
    inset: 0;
    background:
      radial-gradient(circle at 20% 25%, rgba(212, 163, 115, 0.14), transparent 45%),
      radial-gradient(circle at 80% 75%, rgba(244, 172, 183, 0.16), transparent 50%),
      radial-gradient(circle at 50% 50%, rgba(26, 17, 20, 1), #0a0607 100%);
    z-index: 0;
  }

  canvas#particles {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
    pointer-events: none;
  }

  /* Floating subtle emojis */
  .emoji-layer {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 2;
    overflow: hidden;
  }

  .floating-emoji {
    position: absolute;
    bottom: -40px;
    font-size: 1.4rem;
    opacity: 0.45;
    animation: riseUp linear infinite;
  }

  @keyframes riseUp {
    0% {
      transform: translateY(0) rotate(0deg);
      opacity: 0;
    }
    15% { opacity: 0.45; }
    85% { opacity: 0.35; }
    100% {
      transform: translateY(-110vh) rotate(25deg);
      opacity: 0;
    }
  }

  /* Progress bar at top */
  .progress-wrap {
    position: fixed;
    top: 16px;
    left: 50%;
    transform: translateX(-50%);
    width: min(90vw, 560px);
    display: flex;
    gap: 6px;
    z-index: 10;
  }

  .progress-seg {
    flex: 1;
    height: 3px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 99px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #f4acb7, #f5d09c);
    transition: width 0.1s linear;
  }

  /* Start Screen Overlay */
  .start-overlay {
    position: fixed;
    inset: 0;
    background: rgba(10, 6, 7, 0.92);
    backdrop-filter: blur(8px);
    z-index: 20;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 24px;
    transition: opacity 0.8s ease, visibility 0.8s ease;
  }

  .start-overlay.hidden {
    opacity: 0;
    visibility: hidden;
  }

  .start-badge {
    font-size: 0.75rem;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: #f5d09c;
    margin-bottom: 14px;
  }

  .start-title {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(2.8rem, 9vw, 4.5rem);
    color: #fdf6f0;
    margin-bottom: 10px;
    text-shadow: 0 0 30px rgba(244, 172, 183, 0.4);
  }

  .start-sub {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.2rem;
    font-style: italic;
    color: rgba(253, 246, 240, 0.75);
    margin-bottom: 32px;
  }

  .play-btn {
    background: linear-gradient(135deg, #f4acb7, #d4a373);
    color: #140d0f;
    border: none;
    padding: 14px 36px;
    border-radius: 999px;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.95rem;
    font-weight: 500;
    letter-spacing: 1px;
    cursor: pointer;
    box-shadow: 0 8px 30px rgba(244, 172, 183, 0.35);
    transition: transform 0.25s ease, box-shadow 0.25s ease;
  }

  .play-btn:hover {
    transform: translateY(-2px) scale(1.03);
    box-shadow: 0 12px 36px rgba(244, 172, 183, 0.5);
  }

  /* Film Stage */
  .stage {
    position: relative;
    z-index: 5;
    width: min(92vw, 720px);
    height: 78vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 12px;
  }

  .scene {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
    opacity: 0;
    transform: translateY(20px) scale(0.98);
    transition: opacity 1.1s ease, transform 1.2s ease;
    pointer-events: none;
  }

  .scene.active {
    opacity: 1;
    transform: translateY(0) scale(1);
    pointer-events: auto;
  }

  .scene-label {
    font-size: 0.72rem;
    letter-spacing: 3.5px;
    text-transform: uppercase;
    color: #f5d09c;
    margin-bottom: 16px;
    opacity: 0.85;
  }

  .serif-line {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.55rem, 4.6vw, 2.35rem);
    line-height: 1.45;
    font-weight: 400;
    color: #fdf6f0;
    max-width: 600px;
  }

  .script-name {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(3.8rem, 14vw, 6.8rem);
    background: linear-gradient(120deg, #fce1e4, #f5d09c, #f4acb7);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    line-height: 1.15;
    margin: 10px 0;
    filter: drop-shadow(0 0 24px rgba(245, 208, 156, 0.3));
  }

  .emoji-badge {
    font-size: clamp(2.4rem, 7vw, 3.4rem);
    margin: 10px 0 4px;
    animation: float 3s ease-in-out infinite;
  }

  /* Page 7: large animated unforgettable-memory quote */
  .memory-page-quote {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.5rem, 9vw, 5.2rem);
    font-weight: 600;
    line-height: 1.12;
    max-width: 760px;
    padding: 12px;
    color: #fff0ed;
    text-align: center;
    text-shadow: 0 0 14px rgba(244, 172, 183, 0.75),
                 0 0 38px rgba(245, 208, 156, 0.4);
    opacity: 0;
    transform: translateY(35px) scale(0.88);
  }

  .scene.active .memory-page-quote {
    animation: memoryPageReveal 1.5s cubic-bezier(.2,.8,.2,1) 0.25s forwards,
               memoryPageGlow 3s ease-in-out 1.8s infinite;
  }

  .memory-page-quote .heart {
    display: inline-block;
    color: #f4acb7;
    animation: heartBeat 1.3s ease-in-out infinite;
  }

  @keyframes memoryPageReveal {
    to { opacity: 1; transform: translateY(0) scale(1); }
  }

  @keyframes memoryPageGlow {
    0%, 100% {
      text-shadow: 0 0 14px rgba(244, 172, 183, 0.6),
                   0 0 32px rgba(245, 208, 156, 0.3);
    }
    50% {
      text-shadow: 0 0 26px rgba(244, 172, 183, 1),
                   0 0 58px rgba(245, 208, 156, 0.7);
    }
  }

  @keyframes heartBeat {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.28); }
  }

  .appreciation-list {
    display: flex;
    flex-direction: column;
    gap: 16px;
    margin-top: 12px;
  }

  .app-item {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.3rem, 3.8vw, 1.85rem);
    color: #fdeef0;
    opacity: 0;
    transform: translateY(14px);
    transition: opacity 0.9s ease, transform 0.9s ease;
  }

  .scene.active .app-item.show {
    opacity: 1;
    transform: translateY(0);
  }

  .wish-card {
    background: rgba(255, 255, 255, 0.045);
    border: 1px solid rgba(245, 208, 156, 0.24);
    border-radius: 20px;
    padding: clamp(20px, 4.5vw, 34px);
    backdrop-filter: blur(8px);
    max-width: 620px;
    width: 100%;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.38);
  }

  /* Scrollable letter card for Scene 6 */
  .letter-card {
    text-align: left;
    max-height: 62vh;
    overflow-y: auto;
    padding-right: 14px;
    scrollbar-width: thin;
    scrollbar-color: rgba(245, 208, 156, 0.4) transparent;
  }

  .letter-card::-webkit-scrollbar {
    width: 5px;
  }

  .letter-card::-webkit-scrollbar-thumb {
    background: rgba(245, 208, 156, 0.4);
    border-radius: 99px;
  }

  .letter-title {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(2rem, 6vw, 2.8rem);
    color: #f5d09c;
    margin-bottom: 14px;
    text-align: center;
  }

  .letter-body {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.08rem, 3vw, 1.25rem);
    line-height: 1.65;
    color: #fdf6f0;
  }

  .letter-body p {
    margin-bottom: 14px;
  }

  .letter-body p:last-child {
    margin-bottom: 0;
  }

  .wish-text {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.15rem, 3.3vw, 1.45rem);
    line-height: 1.65;
    color: #fdf6f0;
  }

  .cake-emoji {
    font-size: 2.5rem;
    margin-bottom: 12px;
    animation: float 3s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-8px); }
  }

  .ending-sub {
    font-family: 'Montserrat', sans-serif;
    font-size: clamp(0.9rem, 2.5vw, 1.05rem);
    font-weight: 300;
    letter-spacing: 1px;
    color: rgba(253, 246, 240, 0.85);
    margin-top: 10px;
    line-height: 1.6;
  }

  .scroll-hint {
    font-size: 0.72rem;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: rgba(245, 208, 156, 0.7);
    margin-top: 12px;
  }

  /* Bottom controls */
  .controls {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 10px;
    z-index: 10;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.5s ease;
  }

  .controls.visible {
    opacity: 1;
    pointer-events: auto;
  }

  .ctrl-btn {
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.16);
    color: #fdf6f0;
    padding: 8px 16px;
    border-radius: 999px;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.76rem;
    letter-spacing: 0.8px;
    cursor: pointer;
    backdrop-filter: blur(6px);
    transition: background 0.2s ease;
  }

  .ctrl-btn:hover {
    background: rgba(244, 172, 183, 0.22);
  }
</style>
</head>
<body>

<div class="bg-glow"></div>
<canvas id="particles"></canvas>
<div class="emoji-layer" id="emojiLayer"></div>

<!-- Progress Bar (6 scenes) -->
<div class="progress-wrap" id="progressWrap">
  <div class="progress-seg"><div class="progress-fill"></div></div>
  <div class="progress-seg"><div class="progress-fill"></div></div>
  <div class="progress-seg"><div class="progress-fill"></div></div>
  <div class="progress-seg"><div class="progress-fill"></div></div>
  <div class="progress-seg"><div class="progress-fill"></div></div>
  <div class="progress-seg"><div class="progress-fill"></div></div>
  <div class="progress-seg"><div class="progress-fill"></div></div>
</div>

<!-- Start Screen -->
<div class="start-overlay" id="startOverlay">
  <div class="start-badge">✨ A Small Film For A Special Day ✨</div>
  <div class="start-title">For Sneha 💖</div>
  <div class="start-sub">Tap below to begin the birthday surprise 🎂🎉</div>
  <button class="play-btn" id="startBtn">▶ Play Film</button>
</div>

<!-- Scenes -->
<div class="stage">
  <!-- Scene 1: Opening -->
  <section class="scene" data-duration="7000">
    <div class="scene-label">Scene I ✨</div>
    <p class="serif-line">
      “In the middle of ordinary days, some people make life a little brighter...” 🌸
    </p>
  </section>

  <!-- Scene 2: Introducing Her -->
  <section class="scene" data-duration="7500">
    <div class="scene-label">Scene II 💫</div>
    <p class="serif-line" style="font-size: clamp(1.2rem, 3.4vw, 1.6rem); opacity: 0.9;">
      And today, the spotlight belongs to one such person... ✨
    </p>
    <div class="emoji-badge">🌸👑✨</div>
    <div class="script-name">Sneha ❤️</div>
  </section>

  <!-- Scene 3: Appreciation -->
  <section class="scene" data-duration="9500">
    <div class="scene-label">Scene III 🌸</div>
    <div class="appreciation-list">
      <div class="app-item" data-delay="400">✨ A smile worth celebrating. 😊</div>
      <div class="app-item" data-delay="2200">💫 A personality of her own. 🌷</div>
      <div class="app-item" data-delay="4000">🎉 A new year, new memories, and new achievements. 🌟</div>
    </div>
  </section>

  <!-- Scene 4: Short Birthday Wish -->
  <section class="scene" data-duration="11000">
    <div class="scene-label">Scene IV 🎂</div>
    <div class="wish-card">
      <div class="cake-emoji">🎂🎉🎈</div>
      <p class="wish-text">
        Some people don't need to do anything extraordinary to make themselves memorable.
        Sometimes, it's just their smile, their nature, and the little things that make them special. ✨<br><br>
        May your journey ahead be filled with happiness, success, good health,
        unforgettable memories, and dreams that turn into reality. 💖
      </p>
    </div>
  </section>

  <!-- Scene 5: Ending Title -->
  <section class="scene" data-duration="7500">
    <div class="scene-label">With Best Wishes 🎉</div>
    <div class="script-name">Happy Birthday!</div>
    <p class="serif-line" style="color: #f5d09c; font-size: clamp(1.5rem, 4.5vw, 2.2rem);">
      Sneha ❤️🎂
    </p>
    <p class="ending-sub">
      Keep smiling. Keep shining. ✨<br>
      Your best chapters are yet to come. 🌸💖
    </p>
  </section>

  <!-- Scene 6: Final Keepable Message -->
  <section class="scene" data-duration="0" data-manual="true">
    <div class="scene-label">Final Note 💌</div>
    <div class="wish-card letter-card">
      <div class="letter-title">A message that you can keep... ✨</div>
      <div class="letter-body">
        <p>Hey Sneha! 👋</p>
        <p>So, sabse pehle, a very, very Happy Birthday to you! 🎂❤️</p>
        <p>I hope aaj ka din tumhare liye utna hi special ho jitni special tum khud ho. I wish ki tumhare face par hamesha ye smile bani rahe, aur tumhari life mein kabhi khushiyon ki kami na ho. 😊✨</p>
        <p>You know, life mein bahut saare log milte hain. Kuch log bas milkar chale jaate hain, kuch logon ke saath achhi memories ban jaati hain, aur kuch log aise hote hain jo bina kuch special kiye bhi yaad reh jaate hain.</p>
        <p>Aur honestly, tum unhi logon mein se ek ho. 💫</p>
        <p>Ho sakta hai humne bahut saari baatein na ki hon, ho sakta hai humare paas ek-doosre ke saath bahut zyada memories bhi na hon, but jitni bhi hain, they're definitely worth remembering. 🌸</p>
        <p>Main bas itna kehna chahta hoon ki hamesha apne jaisi rehna. Haste rehna, apne dreams ke peeche bhaagna, life mein bahut aage jaana aur kabhi apni khud ki happiness ko compromise mat karna. 🌟</p>
        <p>I genuinely hope ki tumhe life mein woh sab mile jo tum deserve karti ho. Tumhari har chhoti-badi wish poori ho, tumhe achhe log milen, aur tumhare aane wale saal mein bahut saari beautiful memories judti rahein. 🌷</p>
        <p>Aur haan, birthday hai toh aaj ke din thoda extra special feel karna banta hai. So enjoy your day, eat lots of cake, take lots of pictures and make the most of it! 🎂📸🎉</p>
        <p>Lastly, thank you for being one of those people whose presence makes certain memories a little more beautiful. 💐</p>
        <p>Once again, Happy Birthday, Sneha! 🎉<br>
        Stay happy, stay blessed, and keep smiling. ❤️✨</p>
      </div>
    </div>
    <div class="scroll-hint">Scroll inside the card to read full message ↓</div>
  </section>

  <!-- Scene 7: Unforgettable Memory -->
  <section class="scene" data-duration="0" data-manual="true">
    <div class="scene-label">One Last Thing 💌</div>
    <p class="memory-page-quote">
      You are the part of the memory<br>
      which can't be forgotten.<br>
      <span class="heart">❤️</span>
    </p>
    <div class="ending-sub">Some memories stay forever. ✨</div>
  </section>
</div>

<!-- Playback Controls -->
<div class="controls" id="controls">
  <button class="ctrl-btn" id="prevBtn">‹ Prev</button>
  <button class="ctrl-btn" id="pauseBtn">Pause</button>
  <button class="ctrl-btn" id="nextBtn">Next ›</button>
  <button class="ctrl-btn" id="replayBtn">↻ Replay</button>
</div>

<script>
  // Golden floating particles
  const canvas = document.getElementById('particles');
  const ctx = canvas.getContext('2d');
  let particles = [];

  function resizeCanvas() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resizeCanvas);
  resizeCanvas();

  for (let i = 0; i < 65; i++) {
    particles.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height,
      r: Math.random() * 2.2 + 0.6,
      vx: (Math.random() - 0.5) * 0.25,
      vy: -Math.random() * 0.35 - 0.1,
      alpha: Math.random() * 0.6 + 0.2
    });
  }

  function animateParticles() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    particles.forEach(p => {
      p.x += p.vx;
      p.y += p.vy;
      if (p.y < -10) {
        p.y = canvas.height + 10;
        p.x = Math.random() * canvas.width;
      }
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(245, 208, 156, ${p.alpha})`;
      ctx.fill();
    });
    requestAnimationFrame(animateParticles);
  }
  animateParticles();

  // Floating subtle emojis
  const emojiLayer = document.getElementById('emojiLayer');
  const emojis = ['✨', '🎂', '🌸', '💖', '🎉', '🎈'];
  for (let i = 0; i < 14; i++) {
    const span = document.createElement('span');
    span.className = 'floating-emoji';
    span.textContent = emojis[i % emojis.length];
    span.style.left = Math.random() * 94 + '%';
    span.style.animationDuration = (10 + Math.random() * 10) + 's';
    span.style.animationDelay = (Math.random() * 10) + 's';
    span.style.fontSize = (1 + Math.random() * 0.8) + 'rem';
    emojiLayer.appendChild(span);
  }

  // Film timeline controller
  const scenes = Array.from(document.querySelectorAll('.scene'));
  const fills = Array.from(document.querySelectorAll('.progress-fill'));
  const startOverlay = document.getElementById('startOverlay');
  const controls = document.getElementById('controls');
  const pauseBtn = document.getElementById('pauseBtn');

  let current = 0;
  let elapsed = 0;
  let paused = false;
  let started = false;
  let lastTime = null;
  let rafId = null;

  function showScene(index) {
    current = Math.max(0, Math.min(index, scenes.length - 1));
    elapsed = 0;

    scenes.forEach((s, i) => {
      s.classList.toggle('active', i === current);
      if (i !== current) {
        s.querySelectorAll('.app-item').forEach(item => item.classList.remove('show'));
      }
    });

    fills.forEach((f, i) => {
      f.style.width = i < current ? '100%' : '0%';
    });

    if (scenes[current].dataset.manual === 'true') {
      fills[current].style.width = '100%';
      paused = true;
      pauseBtn.textContent = 'Play';
      const card = scenes[current].querySelector('.letter-card');
      if (card) card.scrollTop = 0;
    }

    const items = scenes[current].querySelectorAll('.app-item');
    items.forEach(item => {
      const delay = parseInt(item.dataset.delay || '0', 10);
      setTimeout(() => {
        if (scenes[current].classList.contains('active')) {
          item.classList.add('show');
        }
      }, delay);
    });
  }

  function tick(timestamp) {
    if (!started || paused) {
      lastTime = timestamp;
      rafId = requestAnimationFrame(tick);
      return;
    }

    if (lastTime === null) lastTime = timestamp;
    const dt = timestamp - lastTime;
    lastTime = timestamp;

    const duration = parseInt(scenes[current].dataset.duration, 10);
    if (duration <= 0) {
      rafId = requestAnimationFrame(tick);
      return;
    }

    elapsed += dt;
    const pct = Math.min((elapsed / duration) * 100, 100);
    fills[current].style.width = pct + '%';

    if (elapsed >= duration) {
      if (current < scenes.length - 1) {
        showScene(current + 1);
      } else {
        paused = true;
        pauseBtn.textContent = 'Play';
      }
    }

    rafId = requestAnimationFrame(tick);
  }

  document.getElementById('startBtn').addEventListener('click', () => {
    started = true;
    paused = false;
    startOverlay.classList.add('hidden');
    controls.classList.add('visible');
    showScene(0);
    lastTime = null;
    if (!rafId) rafId = requestAnimationFrame(tick);
  });

  pauseBtn.addEventListener('click', () => {
    if (scenes
