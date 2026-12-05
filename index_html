<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>بازی مرحله‌به‌مرحله شنبه‌های نمازی | دبستان پسرانه مشعر۱</title>
  <style>
    :root {
      --bg1: #fff3b0;
      --bg2: #caf0f8;
      --bg3: #d8f3dc;
      --primary: #0077b6;
      --accent: #fb8500;
      --success: #2b9348;
      --danger: #d62828;
      --card: #ffffff;
    }

    * {
      box-sizing: border-box;
      font-family: Tahoma, "Vazirmatn", sans-serif;
      user-select: none;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: linear-gradient(135deg, var(--bg1), var(--bg2), var(--bg3));
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 14px;
    }

    .game-shell {
      width: 100%;
      max-width: 600px;
      background: var(--card);
      border: 4px solid #ffb703;
      border-radius: 28px;
      padding: 20px 18px 24px;
      box-shadow: 0 14px 32px rgba(0, 53, 102, 0.14);
      position: relative;
      overflow: hidden;
    }

    .header-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }

    .school-pill {
      background: #e0f7fa;
      color: #005f73;
      border: 2px solid #48cae4;
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 12.5px;
      font-weight: bold;
    }

    .sound-btn {
      background: #fff3cd;
      border: 2px solid #ffc107;
      color: #664d03;
      border-radius: 999px;
      padding: 6px 12px;
      font-size: 12.5px;
      font-weight: bold;
      cursor: pointer;
    }

    h1.game-title {
      margin: 6px 0;
      text-align: center;
      font-size: 25px;
      color: #023047;
    }

    .designer-box {
      text-align: center;
      background: #fff8e7;
      border: 2px dashed #ffb703;
      border-radius: 16px;
      padding: 8px 12px;
      font-size: 13px;
      color: #334155;
      line-height: 1.7;
      margin-bottom: 14px;
    }

    .stats-bar {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 10px;
      align-items: center;
      background: #f1f5f9;
      padding: 10px 14px;
      border-radius: 16px;
      margin-bottom: 10px;
      font-weight: bold;
    }

    .level-label {
      color: #0077b6;
      font-size: 14.5px;
    }

    .score-pill {
      background: #dcfce7;
      color: #166534;
      border: 2px solid #4ade80;
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 14px;
    }

    .progress-track {
      width: 100%;
      height: 14px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
      margin-bottom: 16px;
      border: 1px solid #cbd5e1;
    }

    .progress-fill {
      height: 100%;
      width: 10%;
      background: linear-gradient(90deg, #fb8500, #ffb703, #2b9348);
      border-radius: 999px;
      transition: width 0.45s ease;
    }

    .stage-card {
      background: #f0f9ff;
      border: 2px solid #90e0ef;
      border-radius: 22px;
      padding: 18px 16px;
      margin-bottom: 16px;
      text-align: center;
      animation: popIn 0.3s ease;
    }

    @keyframes popIn {
      from { transform: scale(0.96); opacity: 0.5; }
      to { transform: scale(1); opacity: 1; }
    }

    .stage-icon {
      font-size: 36px;
      display: block;
      margin-bottom: 8px;
    }

    .question-text {
      margin: 0;
      font-size: 18px;
      font-weight: bold;
      color: #0f172a;
      line-height: 1.65;
    }

    .options-list {
      display: grid;
      gap: 11px;
      margin-bottom: 14px;
    }

    .option-btn {
      width: 100%;
      padding: 14px 16px;
      border-radius: 18px;
      border: 2.5px solid #cbd5e1;
      background: #ffffff;
      color: #1e293b;
      font-size: 16px;
      font-weight: bold;
      text-align: right;
      cursor: pointer;
      transition: transform 0.15s ease, background 0.2s ease, border-color 0.2s ease;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .option-btn:hover:not(:disabled) {
      background: #fff3cd;
      border-color: #fb8500;
      transform: translateY(-2px);
    }

    .option-btn.correct {
      background: #dcfce7;
      border-color: #22c55e;
      color: #14532d;
      animation: bounceWin 0.35s ease;
    }

    .option-btn.wrong {
      background: #fee2e2;
      border-color: #ef4444;
      color: #7f1d1d;
      animation: shakeSoft 0.3s ease;
    }

    @keyframes bounceWin {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.02); }
    }

    @keyframes shakeSoft {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-5px); }
      75% { transform: translateX(5px); }
    }

    .cheer-box {
      min-height: 36px;
      text-align: center;
      font-size: 15px;
      font-weight: bold;
      line-height: 1.6;
      margin-bottom: 14px;
      padding: 6px 10px;
      border-radius: 12px;
    }

    .action-row {
      display: flex;
      justify-content: center;
    }

    .main-btn {
      background: linear-gradient(135deg, #2b9348, #55a630);
      color: #ffffff;
      border: none;
      border-radius: 18px;
      padding: 14px 28px;
      font-size: 16.5px;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 7px 16px rgba(43, 147, 72, 0.28);
      transition: transform 0.15s ease;
    }

    .main-btn:hover:not(:disabled) {
      transform: translateY(-2px);
    }

    .main-btn:disabled {
      background: #cbd5e1;
      box-shadow: none;
      cursor: not-allowed;
      color: #64748b;
    }

    .trophy-card {
      background: linear-gradient(180deg, #fff9db 0%, #fff3bf 100%);
      border: 3px solid #f59f00;
      border-radius: 24px;
      padding: 24px 18px;
      text-align: center;
      animation: popIn 0.35s ease;
    }

    .stars-row {
      font-size: 32px;
      margin: 8px 0;
    }

    .final-score-big {
      font-size: 28px;
      font-weight: bold;
      color: #2b9348;
      margin: 8px 0 12px;
    }

    .final-msg {
      font-size: 16px;
      color: #1e293b;
      line-height: 1.7;
      margin-bottom: 14px;
    }

    .school-credit {
      font-size: 13px;
      color: #475569;
      margin-bottom: 18px;
      line-height: 1.7;
    }
  </style>
</head>
<body>
  <div class="game-shell">
    <div class="header-top">
      <span class="school-pill">🌟 ویژه اول، دوم و سوم ابتدایی</span>
      <button class="sound-btn" id="sound-toggle" onclick="toggleSound()">🔊 صدا روشن</button>
    </div>

    <h1 class="game-title">بازی مرحله‌به‌مرحله شنبه‌های نمازی</h1>
    <div class="designer-box">
      دبستان پسرانه مشعر۱ – ناحیه دو اهواز<br />
      طراح مسابقه: <strong>معاونت پرورشی (خانم ممبینی شاد)</strong>
    </div>

    <div id="play-screen">
      <div class="stats-bar">
        <span class="level-label" id="level-text">مرحله ۱ از ۱۰</span>
        <span class="score-pill" id="score-text">⭐ امتیاز: ۰</span>
      </div>

      <div class="progress-track">
        <div class="progress-fill" id="progress-fill"></div>
      </div>

      <div class="stage-card">
        <span class="stage-icon" id="stage-icon">💧</span>
        <p class="question-text" id="question-text"></p>
      </div>

      <div class="options-list" id="options-list"></div>
      <div class="cheer-box" id="cheer-box"></div>

      <div class="action-row">
        <button class="main-btn" id="next-btn" onclick="goNextLevel()" disabled>
          رفتن به مرحله بعد 🚀
        </button>
      </div>
    </div>

    <div id="end-screen" style="display: none;"></div>
  </div>

  <script>
    const levels = [
      {
        icon: "💧",
        q: "مرحله ۱: قبل از اینکه با خدای مهربون حرف بزنیم و نماز بخوانیم، چه کاری انجام می‌دهیم؟",
        options: ["وضو می‌گیریم", "بازی می‌کنیم", "می‌خوابیم"],
        correct: 0,
        points: 10,
        cheer: "عالی شروع کردی! با وضو گرفتن تمیز و آماده می‌شویم 💧✨"
      },
      {
        icon: "🕋",
        q: "مرحله ۲: وقتی برای نماز می‌ایستیم، رو به کدام طرف نماز می‌خوانیم؟",
        options: ["پشت به پنجره", "قبله", "طرف در اتاق"],
        correct: 1,
        points: 10,
        cheer: "آفرین قهرمان! رو به قبله ایستادن نشانه هماهنگی دل‌های ماست 🕋"
      },
      {
        icon: "📢",
        q: "مرحله ۳: چه صدای قشنگی وقت نماز را به ما خبر می‌دهد؟",
        options: ["بوق ماشین", "زنگ مدرسه", "اذان"],
        correct: 2,
        points: 10,
        cheer: "درسته! صدای دلنشین اذان ما را به مهمانی خدا صدا می‌زند 📢"
      },
      {
        icon: "☀️",
        q: "مرحله ۴: نماز صبح چند رکعت است؟",
        options: ["دو رکعت", "چهار رکعت", "سه رکعت"],
        correct: 0,
        points: 10,
        cheer: "باریکلا! نماز صبح دو رکعت نور و برکت اول روز است ☀️"
      },
      {
        icon: "🟫",
        q: "مرحله ۵: در نماز، پیشانی خود را هنگام سجده روی چه چیزی می‌گذاریم؟",
        options: ["روی کتاب", "روی مهر", "روی میز"],
        correct: 1,
        points: 10,
        cheer: "چه جواب قشنگی! سجده روی مهر نشان بندگی و تواضع ماست 🟫"
      },
      {
        icon: "🙌",
        q: "مرحله ۶: نماز را با گفتن چه جمله‌ای شروع می‌کنیم؟",
        options: ["الله اکبر", "سلام علیکم", "خداحافظ"],
        correct: 0,
        points: 10,
        cheer: "آفرین بر تو! با «الله اکبر» یادمان می‌آید خدا از هر چیزی بزرگ‌تر است 🙌"
      },
      {
        icon: "🌟",
        q: "مرحله ۷: در شبانه‌روز، چند نوبت نماز واجب می‌خوانیم؟",
        options: ["دو نوبت", "پنج نوبت", "یک نوبت"],
        correct: 1,
        points: 10,
        cheer: "عالی بود! پنج نوبت نماز در طول روز مثل پنج ستاره درخشان است 🌟"
      },
      {
        icon: "🌙",
        q: "مرحله ۸: نماز مغرب چند رکعت است؟",
        options: ["دو رکعت", "چهار رکعت", "سه رکعت"],
        correct: 2,
        points: 10,
        cheer: "درسته قهرمان کوچک! نماز مغرب سه رکعت است 🌙"
      },
      {
        icon: "🦵",
        q: "مرحله ۹: در حالت رکوع، دست‌هایمان را کجا می‌گذاریم؟",
        options: ["روی زانوها", "روی سر", "پشت سر"],
        correct: 0,
        points: 10,
        cheer: "آفرین! در رکوع دست‌ها را روی زانوها قرار می‌دهیم 🦵"
      },
      {
        icon: "👋",
        q: "مرحله ۱۰: نماز را با چه چیزی تمام می‌کنیم؟",
        options: ["دست زدن", "سلام", "دویدن"],
        correct: 1,
        points: 10,
        cheer: "مرحله آخر هم عالی بود! نماز را با سلام دادن تمام می‌کنیم 👋"
      }
    ];

    let currentLevel = 0;
    let totalScore = 0;
    let passedCurrent = false;
    let soundEnabled = true;

    function playTone(type) {
      if (!soundEnabled) return;
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain);
        gain.connect(ctx.destination);

        if (type === "win") {
          osc.type = "triangle";
          osc.frequency.setValueAtTime(523.25, ctx.currentTime);
          osc.frequency.setValueAtTime(659.25, ctx.currentTime + 0.1);
          osc.frequency.setValueAtTime(783.99, ctx.currentTime + 0.2);
          gain.gain.setValueAtTime(0.14, ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.35);
          osc.start();
          osc.stop(ctx.currentTime + 0.35);
        } else {
          osc.type = "sine";
          osc.frequency.setValueAtTime(260, ctx.currentTime);
          osc.frequency.setValueAtTime(210, ctx.currentTime + 0.12);
          gain.gain.setValueAtTime(0.1, ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.22);
          osc.start();
          osc.stop(ctx.currentTime + 0.22);
        }
      } catch (e) {}
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById("sound-toggle").textContent =
        soundEnabled ? "🔊 صدا روشن" : "🔇 صدا خاموش";
    }

    function toPersianDigits(num) {
      return String(num).replace(/\d/g, d => "۰۱۲۳۴۵۶۷۸۹"[d]);
    }

    function renderLevel() {
      const item = levels[currentLevel];
      passedCurrent = false;

      document.getElementById("level-text").textContent =
        `مرحله ${toPersianDigits(currentLevel + 1)} از ${toPersianDigits(levels.length)}`;
      document.getElementById("score-text").textContent =
        `⭐ امتیاز: ${toPersianDigits(totalScore)}`;
      document.getElementById("progress-fill").style.width =
        `${((currentLevel + 1) / levels.length) * 100}%`;

      document.getElementById("stage-icon").textContent = item.icon;
      document.getElementById("question-text").textContent = item.q;

      const cheerBox = document.getElementById("cheer-box");
      cheerBox.textContent = "یک گزینه را انتخاب کن تا وارد مرحله بعد شوی!";
      cheerBox.style.color = "#475569";
      cheerBox.style.background = "transparent";

      const nextBtn = document.getElementById("next-btn");
      nextBtn.disabled = true;
      nextBtn.textContent =
        currentLevel === levels.length - 1 ? "دیدن جام قهرمانی 🏆" : "رفتن به مرحله بعد 🚀";

      const optionsList = document.getElementById("options-list");
      optionsList.innerHTML = "";

      item.options.forEach((opt, idx) => {
        const btn = document.createElement("button");
        btn.className = "option-btn";
        btn.innerHTML = `<span>${opt}</span><span>🔹</span>`;
        btn.onclick = () => selectOption(idx, btn);
        optionsList.appendChild(btn);
      });
    }

    function selectOption(idx, btn) {
      if (passedCurrent) return;
      const item = levels[currentLevel];
      const cheerBox = document.getElementById("cheer-box");

      if (idx === item.correct) {
        passedCurrent = true;
        totalScore += item.points;
        btn.classList.remove("wrong");
        btn.classList.add("correct");
        btn.lastChild.textContent = "✅";

        document.getElementById("score-text").textContent =
          `⭐ امتیاز: ${toPersianDigits(totalScore)}`;
        cheerBox.textContent = `${item.cheer} (+${toPersianDigits(item.points)} امتیاز)`;
        cheerBox.style.color = "#14532d";
        cheerBox.style.background = "#dcfce7";

        document.getElementById("next-btn").disabled = false;
        playTone("win");
      } else {
        btn.classList.add("wrong");
        btn.lastChild.textContent = "😊";
        cheerBox.textContent = "این گزینه نبود، یک بار دیگر با دقت نگاه کن و دوباره بزن!";
        cheerBox.style.color = "#991b1b";
        cheerBox.style.background = "#fee2e2";
        playTone("try");
      }
    }

    function goNextLevel() {
      if (!passedCurrent) return;
      currentLevel++;
      if (currentLevel < levels.length) {
        renderLevel();
      } else {
        showEndScreen();
      }
    }

    function showEndScreen() {
      document.getElementById("play-screen").style.display = "none";
      const endScreen = document.getElementById("end-screen");
      endScreen.style.display = "block";

      let stars = "⭐⭐⭐";
      let message = "نمازت قبول باشه قهرمان کوچک! چه تلاش قشنگی داشتی.";
      if (totalScore === 100) {
        stars = "🌟🌟🌟🌟🌟";
        message = "فوق‌العاده بودی! هر ۱۰ مرحله را عالی گذراندی و ۱۰۰ امتیاز کامل گرفتی!";
      } else if (totalScore >= 70) {
        stars = "⭐⭐⭐⭐";
        message = "آفرین بر تو! خیلی خوب جواب دادی و با نماز دوست هستی.";
      }

      endScreen.innerHTML = `
        <div class="trophy-card">
          <div style="font-size: 46px;">🏆</div>
          <h2 style="margin: 6px 0; color: #023047;">تبریک! بازی را تمام کردی</h2>
          <div class="stars-row">${stars}</div>
          <div class="final-score-big">امتیاز شما: ${toPersianDigits(totalScore)} از ۱۰۰</div>
          <p class="final-msg">${message}</p>
          <div class="school-credit">
            دبستان پسرانه مشعر۱ – ناحیه دو اهواز<br />
            طراح: معاونت پرورشی (خانم ممبینی شاد)
          </div>
          <button class="main-btn" onclick="restartGame()">بازی دوباره از اول 🔄</button>
        </div>
      `;
      playTone("win");
    }

    function restartGame() {
      currentLevel = 0;
      totalScore = 0;
      passedCurrent = false;
      document.getElementById("end-screen").style.display = "none";
      document.getElementById("play-screen").style.display = "block";
      renderLevel();
    }

    renderLevel();
  </script>
</body>
</html>
