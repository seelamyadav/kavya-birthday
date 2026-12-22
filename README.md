
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#fff1f5">
  <title>Happy Birthday, Kavya!</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #40233f;
      --pink: #ff5e91;
      --deep-pink: #df3976;
      --lavender: #8a69db;
      --cream: #fffaf2;
      --card: rgba(255, 255, 255, .88);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--ink);
      font-family: "Trebuchet MS", "Segoe UI", sans-serif;
      background:
        radial-gradient(circle at 5% 5%, #ffe0ec 0 9rem, transparent 9.1rem),
        radial-gradient(circle at 95% 20%, #e6dcff 0 8rem, transparent 8.1rem),
        linear-gradient(145deg, #fff8f1, #fff0f7 55%, #f0edff);
      min-height: 100vh;
    }
    button, input { font: inherit; }
    button {
      border: 0;
      cursor: pointer;
      color: white;
      background: linear-gradient(135deg, var(--pink), var(--deep-pink));
      border-radius: 999px;
      padding: .8rem 1.1rem;
      font-weight: 800;
      box-shadow: 0 7px 18px #df397733;
      transition: transform .15s ease, filter .15s ease;
    }
    button:hover { transform: translateY(-2px); filter: brightness(1.04); }
    button:focus-visible, input:focus-visible, a:focus-visible { outline: 3px solid #6b4ac5; outline-offset: 3px; }
    a { color: var(--deep-pink); font-weight: 800; }
    .wrap { width: min(960px, 100% - 28px); margin: auto; }
    .topbar { display: flex; justify-content: space-between; align-items: center; padding: 16px 0; }
    .brand { font-weight: 900; color: var(--deep-pink); }
    .music-btn { background: #fff; color: var(--deep-pink); box-shadow: 0 4px 14px #6b4ac522; }
    .hero {
      min-height: 72vh;
      display: grid;
      place-items: center;
      text-align: center;
      padding: 42px 18px 56px;
      position: relative;
      overflow: hidden;
    }
    .hero-inner { max-width: 720px; }
    .eyebrow {
      display: inline-block;
      color: #7941a5;
      background: #fff;
      border: 1px solid #f2d8ee;
      border-radius: 999px;
      padding: 8px 15px;
      font-weight: 800;
    }
    h1 { font-size: clamp(2.8rem, 9vw, 5.7rem); line-height: .98; margin: 18px 0; letter-spacing: -3px; }
    h1 span { color: var(--deep-pink); }
    .hero p { font-size: clamp(1.05rem, 3vw, 1.35rem); line-height: 1.6; }
    .hero .hero-emoji { font-size: 3.5rem; animation: bob 2s infinite ease-in-out; }
    .hero-actions { display: flex; justify-content: center; flex-wrap: wrap; gap: 12px; margin-top: 24px; }
    .secondary { background: white; color: var(--deep-pink); }
    @keyframes bob { 50% { transform: translateY(-9px) rotate(4deg); } }
    main { padding-bottom: 48px; }
    section { scroll-margin-top: 16px; margin: 18px auto 26px; }
    .card {
      background: var(--card);
      border: 1px solid #fff;
      border-radius: 26px;
      padding: clamp(20px, 5vw, 34px);
      box-shadow: 0 14px 40px #68416512;
      backdrop-filter: blur(8px);
    }
    h2 { font-size: clamp(1.65rem, 5vw, 2.35rem); margin: 0 0 8px; }
    .intro { margin: 0 0 20px; line-height: 1.55; color: #715d72; }
    .timeline { display: grid; grid-template-columns: repeat(auto-fit, minmax(145px, 1fr)); gap: 12px; }
    .moment { background: #fff7fb; border-radius: 18px; padding: 16px; border: 1px solid #f8ddea; }
    .moment b { display: block; margin: 8px 0 4px; }
    .moment p { margin: 0; font-size: .93rem; line-height: 1.45; }
    .icon { font-size: 1.8rem; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; }
    .playbox { background: #fff7fb; border-radius: 20px; padding: 18px; border: 1px solid #f8ddea; }
    .playbox h3 { margin: 0 0 7px; }
    .playbox p { line-height: 1.5; margin: 0 0 14px; }
    .game-area { min-height: 58px; margin: 14px 0; display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    .star-target { font-size: 1.8rem; background: #fff; border: 1px solid #f6c9dc; border-radius: 50%; width: 48px; height: 48px; padding: 0; box-shadow: none; }
    .small { font-size: .9rem; color: #715d72; }
    .quiz-question { font-weight: 800; }
    .quiz-options { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }
    .quiz-options button { padding: .6rem .8rem; font-size: .9rem; }
    .quiz-options button:disabled { opacity: .65; cursor: default; transform: none; }
    .result { min-height: 1.4em; font-weight: 800; color: #7a3ca2; }
    .candle-stage {
      display: grid; place-items: center; min-height: 130px; margin: 16px 0;
      background: linear-gradient(135deg, #fff1f7, #fff9e9); border-radius: 22px;
      font-size: 4rem; position: relative;
    }
    #flame { position: absolute; top: 18px; left: calc(50% + 4px); font-size: 1.6rem; transform-origin: bottom; animation: flicker .45s infinite alternate; }
    @keyframes flicker { to { transform: rotate(8deg) scale(.92); } }
    .upload-row { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; }
    .upload-label {
      display: inline-block; cursor: pointer; padding: .75rem 1rem; border-radius: 999px;
      background: #fff; color: var(--deep-pink); font-weight: 800; border: 1px solid #f4c9dc;
    }
    .upload-label input { position: absolute; width: 1px; height: 1px; opacity: 0; }
    .photos { display: grid; grid-template-columns: repeat(auto-fill, minmax(110px, 1fr)); gap: 10px; margin-top: 16px; }
    .photos img { width: 100%; height: 140px; object-fit: cover; border-radius: 16px; }
    .photo-placeholder { display: grid; place-items: center; text-align: center; background: #fff7fb; border: 1px dashed #e8a9c1; border-radius: 16px; min-height: 110px; color: #8e6680; padding: 12px; }
    .wish-note { background: #fff5d9; border-radius: 18px; padding: 18px; line-height: 1.65; }
    footer { text-align: center; padding: 10px 18px 34px; line-height: 1.6; color: #725d71; }
    .confetti { position: fixed; z-index: 4; top: -20px; font-size: 1.3rem; pointer-events: none; animation: fall 2.4s linear forwards; }
    @keyframes fall { to { transform: translateY(110vh) rotate(700deg); opacity: 0; } }
    @media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: .01ms !important; scroll-behavior: auto !important; } }
  </style>
</head>
<body>
  <header class="wrap topbar">
    <div class="brand">🎀 Massi's Birthday Magic</div>
    <button class="music-btn" id="musicToggle" type="button" aria-pressed="false">♫ Play music</button>
  </header>

  <div class="hero">
    <div class="hero-inner">
      <div class="hero-emoji" aria-hidden="true">🎂✨🎈</div>
      <span class="eyebrow">A little birthday magic, made just for you</span>
      <h1>Happy Birthday,<br><span>Kavya!</span></h1>
      <p>12 years of being wonderful! Aaj ka din sirf tumhara hai—games, cake, surprises aur dher saara pyaar. 💖</p>
      <p><strong>Massi ka laadla</strong> ho tum, aur hamesha rahoge! 😘</p>
      <div class="hero-actions">
        <a href="#birthday-day"><button type="button">Open your surprise ✨</button></a>
        <a href="#games"><button class="secondary" type="button">Let's play! 🎮</button></a>
      </div>
    </div>
  </div>

  <main class="wrap">
    <section id="birthday-day" class="card">
      <h2>Today's birthday magic 🪄</h2>
      <p class="intro">Birthday ka har little moment special hai. Massi ki taraf se ek full-day plan—apne hisaab se enjoy karna!</p>
      <div class="timeline">
        <div class="moment"><span class="icon">🌞</span><b>Good morning, birthday star!</b><p>Ek bada sa birthday hug aur sabse pehli wish.</p></div>
        <div class="moment"><span class="icon">🥞</span><b>Yummy breakfast</b><p>Aaj breakfast mein tumhari favourite treat banti hai!</p></div>
        <div class="moment"><span class="icon">👔</span><b>Birthday outfit check</b><p>Apna best birthday look dikhao—Massi ke paas perfect score ready hai.</p></div>
        <div class="moment"><span class="icon">🎮</span><b>Games & giggles</b><p>Thoda competition, bahut saari masti, aur ek funny quiz.</p></div>
        <div class="moment"><span class="icon">🎂</span><b>Cake, candles & wishes</b><p>Wish maango, candle bujhao, aur cake ka first bite enjoy karo!</p></div>
        <div class="moment"><span class="icon">🌙</span><b>One last birthday hug</b><p>Sone se pehle yaad rakhna: Massi loves you to the moon and back.</p></div>
      </div>
    </section>

    <section id="games" class="card">
      <h2>Birthday game zone 🎯</h2>
      <p class="intro">Ready, birthday star? Pehle stars pakdo, phir Massi ka funny quiz khelo!</p>
      <div class="grid">
        <div class="playbox">
          <h3>Catch the stars ⭐</h3>
          <p>15 seconds mein jitne stars tap kar sako, karo!</p>
          <button id="startGame" type="button">Start the game</button>
          <div class="small" id="gameScore" aria-live="polite">Score: 0</div>
          <div class="game-area" id="starArea" aria-label="Tap the stars"></div>
        </div>
        <div class="playbox">
          <h3>Massi ka birthday quiz 🤭</h3>
          <p class="quiz-question" id="question">Question 1: Birthday star ki age aaj kya hai?</p>
          <div class="quiz-options" id="quizOptions"></div>
          <div class="result" id="quizResult" aria-live="polite"></div>
        </div>
      </div>
    </section>

    <section class="card">
      <h2>Make a wish, Kavya! 🌠</h2>
      <p class="intro">Apni aankhein band karo, dil se ek wish maango, phir neeche button dabaa ke candle blow karo!</p>
      <div class="candle-stage" aria-label="Birthday cake with a candle">
        <span id="cake">🎂</span><span id="flame" aria-hidden="true">🔥</span>
      </div>
      <button id="blowCandle" type="button">I made a wish—blow the candle! 💨</button>
      <div class="result" id="wishResult" aria-live="polite"></div>
    </section>

    <section class="card">
      <h2>Birthday outfit: 10/10 👑</h2>
      <p class="intro">Apna birthday look dikhao! Massi's official fashion scanner has one very important verdict: <strong>10/10—full superstar!</strong></p>
      <div class="upload-row">
        <label class="upload-label">📸 Choose outfit photo
          <input type="file" id="outfitUpload" accept="image/*">
        </label>
        <span class="result" id="outfitResult">Waiting for the birthday look…</span>
      </div>
      <div class="photos" id="outfitPreview"><div class="photo-placeholder">Your runway moment goes here ✨</div></div>
    </section>

    <section class="card">
      <h2>Our little memory album 📷</h2>
      <p class="intro">Pick a few favourite photos from this device and relive your best moments together.</p>
      <label class="upload-label">💌 Add photos from this device
        <input type="file" id="memoryUpload" accept="image/*" multiple>
      </label>
      <div class="photos" id="memoryPhotos"><div class="photo-placeholder">Add your favourite photos to make this album yours 💕</div></div>
    </section>

    <section class="card">
      <h2>A birthday hug from Massi 💌</h2>
      <div class="wish-note">
        <strong>Mere pyaare Kavya,</strong><br>
        Happy 12th Birthday, mere Massi ke laadle! Tumhari smile meri favourite cheez hai. Hamesha khush raho, khoob saari masti karo, apne dreams follow karo, aur yaad rakhna—Massi tumse bahut, bahut pyaar karti hai. Aaj aur har din tum special ho. Keep shining, birthday superstar! ✨<br><br>
        <strong>Lots of love, hugs & kisses,<br>Tumhari Massi 😘</strong>
      </div>
    </section>
  </main>

  <footer>Made with all the love in the world by your Massi 💖<br>Birthday magic works offline—no internet needed!</footer>

  <script>
    const reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    let audioContext;
    let musicTimer;
    let noteIndex = 0;
    const tune = [523.25, 659.25, 783.99, 659.25, 698.46, 783.99, 880, 783.99];
    const musicButton = document.getElementById("musicToggle");

    function playNote() {
      if (!audioContext || audioContext.state !== "running") return;
      const oscillator = audioContext.createOscillator();
      const gain = audioContext.createGain();
      oscillator.type = "sine";
      oscillator.frequency.value = tune[noteIndex++ % tune.length];
      gain.gain.setValueAtTime(.0001, audioContext.currentTime);
      gain.gain.exponentialRampToValueAtTime(.08, audioContext.currentTime + .03);
      gain.gain.exponentialRampToValueAtTime(.0001, audioContext.currentTime + .28);
      oscillator.connect(gain);
      gain.connect(audioContext.destination);
      oscillator.start();
      oscillator.stop(audioContext.currentTime + .3);
    }

    musicButton.addEventListener("click", async () => {
      if (musicTimer) {
        clearInterval(musicTimer);
        musicTimer = undefined;
        await audioContext?.suspend();
        musicButton.textContent = "♫ Play music";
        musicButton.setAttribute("aria-pressed", "false");
        return;
      }
      audioContext ??= new (window.AudioContext || window.webkitAudioContext)();
      await audioContext.resume();
      playNote();
      musicTimer = setInterval(playNote, 360);
      musicButton.textContent = "♫ Music on";
      musicButton.setAttribute("aria-pressed", "true");
    });

    function celebrate(count = 45) {
      if (reducedMotion) return;
      const bits = ["🎉", "✨", "💖", "🎈", "⭐"];
      for (let i = 0; i < count; i++) {
        const piece = document.createElement("span");
        piece.className = "confetti";
        piece.textContent = bits[Math.floor(Math.random() * bits.length)];
        piece.style.left = `${Math.random() * 100}vw`;
        piece.style.animationDelay = `${Math.random() * .7}s`;
        document.body.append(piece);
        setTimeout(() => piece.remove(), 3200);
      }
    }

    let score = 0;
    let gameTimeout;
    const starArea = document.getElementById("starArea");
    const scoreLabel = document.getElementById("gameScore");
    document.getElementById("startGame").addEventListener("click", (event) => {
      clearTimeout(gameTimeout);
      score = 0;
      scoreLabel.textContent = "Score: 0 — go go go!";
      event.currentTarget.disabled = true;
      const endTime = Date.now() + 15000;
      function showStar() {
        clearTimeout(gameTimeout);
        starArea.replaceChildren();
        if (Date.now() >= endTime) {
          scoreLabel.textContent = `Time! Final score: ${score} ⭐`;
          event.currentTarget.disabled = false;
          return;
        }
        const star = document.createElement("button");
        star.className = "star-target";
        star.type = "button";
        star.textContent = Math.random() > .5 ? "⭐" : "🌟";
        star.setAttribute("aria-label", "Catch star");
        star.addEventListener("click", () => {
          score++;
          scoreLabel.textContent = `Score: ${score} ⭐`;
          showStar();
        });
        starArea.append(star);
        gameTimeout = setTimeout(showStar, 1300);
      }
      showStar();
    });

    const quiz = [
      { q: "Question 1: Birthday star ki age aaj kya hai?", options: ["12", "100", "Secret!"], answer: "12", fun: "Bilkul! 12 saal ke superstar! 🎂" },
      { q: "Question 2: Tum Massi ke kya ho?", options: ["Massi ka laadla", "Boss", "Dono!"], answer: "Dono!", fun: "Correct—Massi ka laadla AND boss! 😎" },
      { q: "Question 3: Birthday outfit ka score?", options: ["5/10", "9/10", "10/10, obviously!"], answer: "10/10, obviously!", fun: "Fashion icon spotted! Perfect 10/10! 👑" }
    ];
    let quizIndex = 0;
    let quizScore = 0;
    const question = document.getElementById("question");
    const optionsBox = document.getElementById("quizOptions");
    const quizResult = document.getElementById("quizResult");

    function renderQuestion() {
      const item = quiz[quizIndex];
      question.textContent = item ? item.q : "Quiz complete—birthday genius!";
      optionsBox.replaceChildren();
      if (!item) {
        quizResult.textContent = `You got ${quizScore}/${quiz.length}! Massi is so proud of you! 💖`;
        return;
      }
      item.options.forEach((option) => {
        const choice = document.createElement("button");
        choice.type = "button";
        choice.textContent = option;
        choice.addEventListener("click", () => {
          const correct = option === item.answer;
          if (correct) quizScore++;
          quizResult.textContent = correct ? item.fun : `Nice try! ${item.fun}`;
          [...optionsBox.querySelectorAll("button")].forEach((button) => { button.disabled = true; });
          quizIndex++;
          setTimeout(renderQuestion, 1300);
        });
        optionsBox.append(choice);
      });
    }
    renderQuestion();

    document.getElementById("blowCandle").addEventListener("click", (event) => {
      document.getElementById("flame").hidden = true;
      document.getElementById("wishResult").textContent = "Wish sent to the universe! Happy Birthday, Kavya! 🎉";
      event.currentTarget.textContent = "Wish made! Happy Birthday! 💖";
      event.currentTarget.disabled = true;
      celebrate(60);
    });

    function showImages(input, container, emptyMessage, onPick) {
      input.addEventListener("change", () => {
        const files = [...input.files].filter((file) => file.type.startsWith("image/"));
        container.replaceChildren();
        if (files.length === 0) {
          container.innerHTML = `<div class="photo-placeholder">${emptyMessage}</div>`;
          return;
        }
        files.forEach((file) => {
          const image = document.createElement("img");
          image.alt = file.name;
          image.src = URL.createObjectURL(file);
          image.addEventListener("load", () => URL.revokeObjectURL(image.src), { once: true });
          container.append(image);
        });
        onPick?.(files.length);
      });
    }

    showImages(
      document.getElementById("outfitUpload"),
      document.getElementById("outfitPreview"),
      "Your runway moment goes here ✨",
      () => {
        document.getElementById("outfitResult").textContent = "✨ SCAN COMPLETE: 10/10! Massi-approved superstar look! 👑";
        celebrate(25);
      }
    );
    showImages(
      document.getElementById("memoryUpload"),
      document.getElementById("memoryPhotos"),
      "Add your favourite photos to make this album yours 💕"
    );
  </script>
</body>
</html>
