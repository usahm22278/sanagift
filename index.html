<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>أختي سناء.. هذي لك ❣️</title>
  <style>
    :root {
      --bg: #070709;
      --card: #121218;
      --pink: #ff4fa3;
      --pink-soft: #ff9ecb;
      --gold: #f6c96b;
      --text: #f7f4f8;
      --muted: #bfb2c8;
      --border: rgba(255, 79, 163, 0.32);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      max-width: 100vw;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at 50% 0%, #2a0a1e 0%, var(--bg) 68%);
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
    }

    /* خلفية القلوب واللمعات المتحركة */
    #heartsCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
    }

    .hidden { display: none !important; }

    /* شاشة الدخول */
    .entry-screen {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      gap: 16px;
      text-align: center;
      z-index: 30;
      background: radial-gradient(circle at top, rgba(42, 10, 30, 0.9) 0%, rgba(7, 7, 9, 0.96) 72%);
    }

    .badge {
      padding: 6px 14px;
      border-radius: 999px;
      border: 1px solid rgba(246, 201, 107, 0.45);
      background: rgba(246, 201, 107, 0.12);
      color: var(--gold);
      font-size: 0.88rem;
      font-weight: 700;
    }

    .glow-title {
      font-size: clamp(1.9rem, 7vw, 2.7rem);
      text-shadow: 0 0 28px rgba(255, 79, 163, 0.7);
      line-height: 1.35;
    }

    .muted {
      color: var(--muted);
      font-size: 0.96rem;
      line-height: 1.85;
    }

    .btn {
      background: linear-gradient(135deg, #ff2e93, #ff7ab8);
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 13px 26px;
      font-size: 0.96rem;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 8px 26px rgba(255, 79, 163, 0.38);
      transition: transform 0.16s ease, opacity 0.2s ease;
    }
    .btn:active { transform: scale(0.96); }

    .btn-ghost {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid var(--border);
      box-shadow: none;
    }

    /* مسرح الطبقات ثلاثية الأبعاد */
    .stage-wrap {
      position: fixed;
      inset: 0;
      z-index: 10;
      display: grid;
      grid-template-rows: auto auto 1fr auto;
      padding: 12px 14px 16px;
      max-width: 520px;
      width: 100%;
      margin: 0 auto;
      overflow: hidden;
      gap: 10px;
    }

    /* شريط سند الصغير أعلى الموقع */
    .buddy-top {
      display: flex;
      align-items: center;
      gap: 10px;
      background: rgba(24, 14, 25, 0.92);
      border: 1px solid rgba(246, 201, 107, 0.45);
      border-radius: 20px;
      padding: 8px 12px;
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.5);
      z-index: 25;
    }
    .buddy-avatar {
      width: 44px;
      height: 44px;
      flex-shrink: 0;
      border-radius: 999px;
      background: radial-gradient(circle at 30% 30%, #ff7ab8, #9e155b);
      border: 2px solid var(--gold);
      display: grid;
      place-items: center;
      box-shadow: 0 0 18px rgba(255, 79, 163, 0.5);
      animation: buddyFloat 2.8s ease-in-out infinite;
      cursor: pointer;
    }
    @keyframes buddyFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-4px); }
    }
    .buddy-text-wrap {
      flex: 1;
      text-align: right;
    }
    .buddy-name {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--gold);
      margin-bottom: 2px;
    }
    .buddy-msg {
      font-size: 0.88rem;
      line-height: 1.5;
      color: var(--text);
      transition: opacity 0.2s ease;
    }

    .top-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      z-index: 20;
    }

    .dots {
      display: flex;
      gap: 5px;
      align-items: center;
      flex-wrap: wrap;
      justify-content: center;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.22);
      border: none;
      cursor: pointer;
      transition: all 0.25s ease;
    }
    .dot.active {
      width: 20px;
      background: linear-gradient(90deg, var(--pink), var(--gold));
    }

    .stack-stage {
      position: relative;
      width: 100%;
      height: 100%;
      perspective: 1400px;
      display: grid;
      place-items: center;
      overflow: visible;
      touch-action: pan-y;
    }

    .page-card {
      position: absolute;
      width: 100%;
      max-width: 470px;
      min-height: 330px;
      max-height: 64vh;
      overflow-y: auto;
      background: linear-gradient(165deg, rgba(28, 16, 30, 0.96) 0%, rgba(16, 16, 24, 0.98) 100%);
      border: 1px solid var(--border);
      border-radius: 26px;
      padding: 24px 20px;
      box-shadow: 0 24px 54px rgba(0, 0, 0, 0.72);
      transform-origin: center center;
      transition: transform 0.52s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.4s ease;
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 14px;
      text-align: center;
    }

    .page-card h2 {
      color: var(--pink-soft);
      font-size: 1.24rem;
      line-height: 1.4;
    }

    .card-body-text {
      color: var(--text);
      font-size: 0.97rem;
      line-height: 1.9;
    }

    .countdown {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      direction: ltr;
    }
    .cd-cell {
      background: #0c0c11;
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 4px;
    }
    .cd-num {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--gold);
    }

    /* الاختيارات */
    .quiz-opts {
      display: grid;
      gap: 8px;
    }
    .quiz-opt {
      background: #1a101d;
      border: 1px solid rgba(246, 201, 107, 0.35);
      border-radius: 16px;
      padding: 12px 14px;
      color: var(--text);
      font-size: 0.92rem;
      line-height: 1.5;
      cursor: pointer;
      text-align: right;
      transition: transform 0.15s ease, border-color 0.2s ease, background 0.2s ease;
    }
    .quiz-opt:active { transform: scale(0.98); }
    .quiz-opt.picked {
      border-color: var(--pink);
      background: rgba(255, 79, 163, 0.2);
    }

    /* صندوق الرسائل الخمس */
    .deck-card {
      background: #1d0e1a;
      border: 1px solid var(--pink);
      border-radius: 18px;
      padding: 22px 16px;
      min-height: 118px;
      display: grid;
      place-items: center;
      cursor: pointer;
      font-size: 1.02rem;
      line-height: 1.85;
      color: var(--text);
    }

    /* أزرار ابتسمي / تذكري / اطمئني */
    .mood-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }
    .mood-btn {
      border-radius: 16px;
      padding: 13px 6px;
      cursor: pointer;
      font-size: 0.9rem;
      font-weight: 700;
      line-height: 1.45;
      transition: transform 0.15s ease, box-shadow 0.2s ease;
      background: #1a101d;
      color: var(--text);
      border: 1px solid var(--border);
    }
    .mood-btn:active { transform: scale(0.95); }
    .mood-btn.b1 { border-color: var(--gold); color: var(--gold); }
    .mood-btn.b2 { border-color: var(--pink-soft); color: var(--pink-soft); }
    .mood-btn.b3 { border-color: var(--pink); color: #fff; background: rgba(255, 79, 163, 0.18); }

    /* الظرف والرسالة الأخيرة */
    .envelope {
      width: 180px;
      height: 112px;
      margin: 0 auto;
      background: linear-gradient(145deg, #ff3a96, #961456);
      border: 1px solid rgba(246, 201, 107, 0.6);
      border-radius: 18px;
      display: grid;
      place-items: center;
      font-size: 2.3rem;
      cursor: pointer;
      transition: transform 0.45s ease;
    }
    .envelope.open { transform: scale(0.9) rotate(-3deg); }

    .final-letter {
      background: #1f0d1b;
      border: 1px solid var(--gold);
      border-radius: 18px;
      padding: 16px;
      line-height: 1.95;
      font-size: 0.92rem;
      text-align: right;
      white-space: pre-line;
      max-height: 44vh;
      overflow-y: auto;
    }

    .nav-bar {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      z-index: 20;
    }

    .spark {
      position: fixed;
      pointer-events: none;
      font-size: 20px;
      animation: popSpark 1.2s ease-out forwards;
      z-index: 999;
    }
    @keyframes popSpark {
      0% { transform: translate(-50%, -50%) scale(0.4); opacity: 1; }
      100% { transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.4); opacity: 0; }
    }
  </style>
</head>
<body>
  <!-- خلفية القلوب -->
  <canvas id="heartsCanvas" aria-hidden="true"></canvas>

  <!-- 1. شاشة الدخول -->
  <section id="entryScreen" class="entry-screen">
    <span class="badge">من سند إلى سناء ❣️</span>
    <h1 class="glow-title">أختي سناء.. هذي لك ❣️</h1>
    <p class="muted" style="max-width:360px;">
      مدري إذا بعرف أوصل لك كل اللي بخاطري بالكلام، بس قلت أسوي لك شيء مختلف هالمرة. كم صفحة بسيطة فيها كلام من قلبي وأشياء أتمنى تشوفينها وتبتسمين عليها. لا تستعجلين، خذي لفتك واقري كل شيء.
    </p>
    <button class="btn" id="enterBtn" type="button">يلا افتحي وشوفي وش مخبي لك سند</button>
  </section>

  <!-- مسرح البطاقات -->
  <div id="stageWrap" class="stage-wrap hidden">
    <!-- كلام سند الصغير أعلى الموقع -->
    <div class="buddy-top">
      <button class="buddy-avatar" id="buddyAvatar" type="button" aria-label="سند الصغير">
        <svg width="26" height="26" viewBox="0 0 32 32" fill="none">
          <path d="M16 27.5C16 27.5 4.5 20.3 4.5 11.7C4.5 7.9 7.5 5 11.2 5C13.5 5 15.2 6.1 16 7.6C16.8 6.1 18.5 5 20.8 5C24.5 5 27.5 7.9 27.5 11.7C27.5 20.3 16 27.5 16 27.5Z" fill="#fff"/>
          <circle cx="12.3" cy="13.2" r="1.5" fill="#9e155b"/>
          <circle cx="19.7" cy="13.2" r="1.5" fill="#9e155b"/>
          <path d="M13.2 17.5C14.3 19.2 17.7 19.2 18.8 17.5" stroke="#9e155b" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </button>
      <div class="buddy-text-wrap">
        <div class="buddy-name">سند الصغير</div>
        <div class="buddy-msg" id="buddyMsg">هلا والله بسناء وش هالزيارة الحلوة 😂</div>
      </div>
    </div>

    <div class="top-bar">
      <span class="muted" id="pageCounter" style="font-size:0.86rem;">1 / 10</span>
      <div class="dots" id="dots"></div>
    </div>

    <div class="stack-stage" id="stackStage">
      <!-- 2. البطاقة الأولى – فيه ناس غير -->
      <article class="page-card">
        <span class="badge" style="margin:0 auto;">فيه ناس غير</span>
        <h2>فيه ناس غير</h2>
        <p class="card-body-text">
          مو كل شخص يدخل حياتنا يكون مجرد شخص عادي، فيه ناس وجودهم لحاله يفرق، ووجودهم يصير جزء من الأيام والذكريات. وأنتِ من الناس اللي أحمد ربي إنهم بحياتي، ومهما انشغلنا أو أخذتنا الدنيا يبقى لك معزّة ما تتغير.
        </p>
      </article>

      <!-- 3. البطاقة الثانية – سنة جديدة ووجه جديد -->
      <article class="page-card">
        <h2>سنة جديدة ووجه جديد</h2>
        <p class="card-body-text">
          سنة راحت بكل اللي فيها، بحلوها وتعبها وضحكاتها وحتى الأيام اللي ما كانت مثل ما تمنينا. وسنة جديدة أتمنى تكون أخف عليك من كل سنة راحت، وتجيك فيها أشياء كنتِ تنتظرينها من زمان. أبي أشوفك مبسوطة ومرتاحة وفخورة بنفسك.
        </p>
        <div class="countdown">
          <div class="cd-cell"><div class="cd-num" id="cdD">00</div><div class="muted" style="font-size:0.75rem;">يوم</div></div>
          <div class="cd-cell"><div class="cd-num" id="cdH">00</div><div class="muted" style="font-size:0.75rem;">ساعة</div></div>
          <div class="cd-cell"><div class="cd-num" id="cdM">00</div><div class="muted" style="font-size:0.75rem;">دقيقة</div></div>
          <div class="cd-cell"><div class="cd-num" id="cdS">00</div><div class="muted" style="font-size:0.75rem;">ثانية</div></div>
        </div>
      </article>

      <!-- 4. البطاقة الثالثة – هدية من سند -->
      <article class="page-card">
        <span class="badge" style="margin:0 auto;">هدية من سند</span>
        <h2>لو أقدر أهديك شيء للسنة الجديدة</h2>
        <p class="card-body-text">
          كان أهديك راحة بال ما تنقطع، وفرحة تجيك من حيث ما تحتسبين، وأيام ما تضطرين فيها تتظاهرين إنك بخير وأنتِ مو بخير.
        </p>
      </article>

      <!-- 5. البطاقة الرابعة – سؤال لك -->
      <article class="page-card">
        <h2>وش تتوقعين أكثر شيء يتمناه لك سند؟</h2>
        <div class="quiz-opts" id="q1Opts">
          <button class="quiz-opt" type="button">أشوفك تحققين كل اللي ببالك.</button>
          <button class="quiz-opt" type="button">ما أشوف الحزن في عيونك.</button>
          <button class="quiz-opt" type="button">تكون أيامك كلها أشياء حلوة.</button>
        </div>
        <p class="muted hidden" id="q1Reply" style="color:var(--gold);font-weight:700;">
          كلها يا سناء، لا تحاولين تختارين وحدة وتتهربين 😂❣️
        </p>
      </article>

      <!-- 6. البطاقة الخامسة – صدقة عن سناء -->
      <article class="page-card">
        <h2>صدقة عن سناء</h2>
        <p class="card-body-text" style="font-size:0.93rem;">
          ومن بين هدايا السنة الجديدة فيه هدية ما تحتاج تشوفينها عشان تعرفين قيمتها..<br><br>
          تصدّقت عنك يا سناء، وأسأل الله يتقبلها ويجعل أجرها لك، ويكتب لك الخير وين ما كان، ويجعلها سبب بركة وتوفيق وسعادة في أيامك.<br><br>
          الله يرزقك من واسع فضله ويشرح صدرك ويحقق لك ما تتمنين، ويجعل كل دعوة حلوة لك نصيب منها.
        </p>
        <button class="btn" id="charityBtn" type="button">فيه دعوة ثانية لك</button>
        <p class="card-body-text hidden" id="charityHidden" style="color:var(--pink-soft);font-size:0.91rem;background:rgba(255,79,163,0.1);padding:12px;border-radius:14px;border:1px solid var(--border);">
          اللهم إني استودعتك سناء فاحفظها بعينك التي لا تنام، واكتب لها من الخير أجمله، ومن الفرح أكمله، ولا تجعل للحزن طريقاً إلى قلبها.
        </p>
        <p class="muted" style="font-size:0.84rem;">هدية ما تنشاف بالعين، لكن أتمنى يوصل أثرها لقلبك ❣️</p>
      </article>

      <!-- 7. البطاقة السادسة – خمس أشياء ودي تعرفينها -->
      <article class="page-card">
        <h2>خمس أشياء ودي تعرفينها</h2>
        <div class="deck-card" id="deckCard" role="button" tabindex="0">
          اضغطي هنا عشان تشوفين الرسالة الأولى ❣️
        </div>
        <p class="muted" id="deckCount" style="font-size:0.84rem;">اضغطي على البطاقة للتقليب (0 / 5)</p>
      </article>

      <!-- 8. البطاقة السابعة – شيء ما ينقال كثير -->
      <article class="page-card">
        <h2>شيء ما ينقال كثير</h2>
        <p class="card-body-text">
          مو لازم كل المحبة تكون بكلام طويل، أحياناً تكفي معرفة إن فيه شخص يتمنى لك الخير بصدق، ويفرح إذا شافك بخير، ويزعل إذا شافك متضايقة. وأنا أتمنى لك الخير من قلبي يا سناء.
        </p>
      </article>

      <!-- 9. البطاقة الثامنة – لو عندي أمنية لك -->
      <article class="page-card">
        <h2>لو عندي أمنية لك</h2>
        <div class="quiz-opts" id="q2Opts">
          <button class="quiz-opt" type="button">سنة مليانة إنجازات.</button>
          <button class="quiz-opt" type="button">سنة مليانة ضحك وراحة.</button>
          <button class="quiz-opt" type="button">سنة تتحقق فيها أمنياتك القديمة.</button>
        </div>
        <p class="muted hidden" id="q2Reply" style="color:var(--gold);font-weight:700;">
          تدرين وش الحلو؟ إني أتمنى لك الثلاثة وكل شيء أجمل منها.
        </p>
      </article>

      <!-- 10. البطاقة التاسعة – افتحي اللي يعجبك -->
      <article class="page-card">
        <h2>افتحي اللي يعجبك</h2>
        <div class="mood-grid">
          <button class="mood-btn b1" type="button" data-msg="لا تخلين الأيام تاخذ منك ضحكتك.">ابتسمي</button>
          <button class="mood-btn b2" type="button" data-msg="أنتِ قد أشياء كثيرة أكثر مما تتوقعين.">تذكري</button>
          <button class="mood-btn b3" type="button" data-msg="القادم بإذن الله أجمل، وربك كريم.">اطمئني</button>
        </div>
        <p class="card-body-text" id="moodOut" style="min-height:42px;color:var(--gold);font-weight:700;"></p>
      </article>

      <!-- 11. الرسالة الأخيرة – من سند إلى سناء -->
      <article class="page-card">
        <h2>الرسالة الأخيرة – من سند إلى سناء</h2>
        <div class="envelope" id="envelope" role="button" tabindex="0" aria-label="افتحي الرسالة الأخيرة">✉️</div>
        <p class="muted" id="envHint" style="font-size:0.86rem;">اضغطي على الظرف وافتحي الرسالة</p>
        <div class="final-letter hidden" id="finalLetter">سناء ..

قبل ما تخلص هالهدية أبي أقول لك شيء

يمكن أنا مو دايم أعرف أعبّر بالطريقة الصح ويمكن تمر أيام أكون فيها مشغول أو ساكت لكن هذا ما يعني إن الناس اللي أحبهم يقلّ قدرهم عندي

أبيك تدخلين هالسنة وأنتِ مؤمنة بنفسك وبقدراتك ولا توقفين عند أي شيء ما ضبط معك ولا تخلين موقف عابر يعكّر عليك أيام كثيرة

أنا ما أبي لك سنة عادية أبي سنة إذا رجعتي تتذكرينها تبتسمين وتقولين الحمدلله إنها كانت من أجمل سنواتي

وأبي أشوفك تحققين أشياء كنتِ تقولين عنها يوم من الأيام يا ليت تصير وأبي أشوف فرحتك بكل خطوة حلوة توصلين لها

وبعيداً عن كل الكلام المرتب هذا ترى أنتِ أختي وسناء اللي لها معزّة خاصة عند سند وما يحتاج كل مناسبة أذكرك بهالشي

الله يجعل أيامك الجاية أجمل من اللي راحت ويحفظ لك ضحكتك ويكتب لك من الأقدار أجملها

كل عام وأنتِ بخير يا سناء

من أخوك سند ❣️</div>
      </article>
    </div>

    <div class="nav-bar">
      <button class="btn btn-ghost" id="prevBtn" type="button">→ السابقة</button>
      <button class="btn" id="nextBtn" type="button">التالية ←</button>
    </div>
  </div>

  <script>
    // 1. خلفية القلوب
    const hCanvas = document.getElementById("heartsCanvas");
    const hCtx = hCanvas.getContext("2d");
    let hearts = [];

    function resizeHearts() {
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      hCanvas.width = window.innerWidth * dpr;
      hCanvas.height = window.innerHeight * dpr;
      hCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function initHearts() {
      hearts = Array.from({ length: 24 }, () => ({
        x: Math.random() * window.innerWidth,
        y: Math.random() * window.innerHeight,
        size: 8 + Math.random() * 11,
        speedY: 0.35 + Math.random() * 0.7,
        drift: (Math.random() - 0.5) * 0.45,
        phase: Math.random() * Math.PI * 2,
        color: Math.random() > 0.35 ? "rgba(255, 79, 163, 0.32)" : "rgba(246, 201, 107, 0.28)"
      }));
    }

    function drawHeart(x, y, s, color) {
      hCtx.save();
      hCtx.translate(x, y);
      hCtx.fillStyle = color;
      hCtx.beginPath();
      hCtx.moveTo(0, s * 0.35);
      hCtx.bezierCurveTo(-s * 0.6, -s * 0.2, -s * 1.1, s * 0.45, 0, s * 1.1);
      hCtx.bezierCurveTo(s * 1.1, s * 0.45, s * 0.6, -s * 0.2, 0, s * 0.35);
      hCtx.fill();
      hCtx.restore();
    }

    function animateHearts() {
      hCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);
      for (const h of hearts) {
        h.y -= h.speedY;
        h.x += Math.sin(h.phase) * 0.35 + h.drift;
        h.phase += 0.02;
        if (h.y < -30) {
          h.y = window.innerHeight + 20;
          h.x = Math.random() * window.innerWidth;
        }
        drawHeart(h.x, h.y, h.size, h.color);
      }
      requestAnimationFrame(animateHearts);
    }

    resizeHearts();
    initHearts();
    animateHearts();
    window.addEventListener("resize", resizeHearts);

    // 2. تأثير لمعات عند الضغط
    function spawnBurst(x, y) {
      const icons = ["❣️", "💗", "✨", "🤍"];
      for (let i = 0; i < 8; i++) {
        const el = document.createElement("span");
        el.className = "spark";
        el.textContent = icons[i % icons.length];
        el.style.left = x + "px";
        el.style.top = y + "px";
        const angle = (Math.PI * 2 * i) / 8;
        const dist = 42 + Math.random() * 48;
        el.style.setProperty("--dx", Math.cos(angle) * dist + "px");
        el.style.setProperty("--dy", Math.sin(angle) * dist + "px");
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 1200);
      }
    }

    // 3. كلام سند الصغير أعلى الموقع
    const buddyLines = [
      "هلا والله بسناء وش هالزيارة الحلوة 😂",
      "لا تسحبين على الصفحات باقي أشياء.",
      "ترى سند تعب وهو يسوي هالهدية لا تفضحينه 😂",
      "هذي الصفحة أحبها لا تفوتينها.",
      "باقي المفاجأة الأخيرة اصبري شوي.",
      "وصلنا للنهاية بس لا تستعجلين."
    ];
    const buddyMsg = document.getElementById("buddyMsg");
    const buddyAvatar = document.getElementById("buddyAvatar");

    function updateBuddyForPage(idx) {
      const lineIdx = Math.min(Math.floor((idx / 10) * buddyLines.length), buddyLines.length - 1);
      buddyMsg.style.opacity = "0";
      setTimeout(() => {
        buddyMsg.textContent = buddyLines[lineIdx];
        buddyMsg.style.opacity = "1";
      }, 150);
    }

    buddyAvatar.addEventListener("click", (e) => {
      const randomLine = buddyLines[Math.floor(Math.random() * buddyLines.length)];
      buddyMsg.textContent = randomLine;
      spawnBurst(e.clientX, e.clientY);
    });

    // 4. التنقل بين البطاقات
    const entryScreen = document.getElementById("entryScreen");
    const stageWrap = document.getElementById("stageWrap");
    const cards = Array.from(document.querySelectorAll(".page-card"));
    const dotsWrap = document.getElementById("dots");
    const counter = document.getElementById("pageCounter");
    const prevBtn = document.getElementById("prevBtn");
    const nextBtn = document.getElementById("nextBtn");

    let current = 0;

    cards.forEach((_, i) => {
      const d = document.createElement("button");
      d.type = "button";
      d.className = "dot" + (i === 0 ? " active" : "");
      d.setAttribute("aria-label", "صفحة " + (i + 1));
      d.addEventListener("click", () => goTo(i));
      dotsWrap.appendChild(d);
    });

    function renderStack() {
      cards.forEach((card, i) => {
        const diff = i - current;
        if (diff === 0) {
          card.style.opacity = "1";
          card.style.pointerEvents = "auto";
          card.style.transform = "translate3d(0, 0, 0) scale(1) rotateY(0deg)";
          card.style.zIndex = "10";
        } else if (diff < 0) {
          card.style.opacity = "0";
          card.style.pointerEvents = "none";
          card.style.transform = "translate3d(70px, 0, -120px) scale(0.92) rotateY(-12deg)";
          card.style.zIndex = "1";
        } else {
          card.style.opacity = diff === 1 ? "0.28" : "0";
          card.style.pointerEvents = "none";
          card.style.transform = `translate3d(${-20 * diff}px, ${10 * diff}px, ${-70 * diff}px) scale(${1 - 0.05 * diff})`;
          card.style.zIndex = String(10 - diff);
        }
      });

      Array.from(dotsWrap.children).forEach((d, i) => {
        d.classList.toggle("active", i === current);
      });
      counter.textContent = `${current + 1} / ${cards.length}`;
      prevBtn.disabled = current === 0;
      prevBtn.style.opacity = current === 0 ? "0.4" : "1";
      nextBtn.textContent = current === cards.length - 1 ? "العودة للبداية" : "التالية ←";
      updateBuddyForPage(current);
    }

    function goTo(i) {
      current = Math.max(0, Math.min(cards.length - 1, i));
      renderStack();
    }

    document.getElementById("enterBtn").addEventListener("click", (e) => {
      spawnBurst(e.clientX, e.clientY);
      entryScreen.classList.add("hidden");
      stageWrap.classList.remove("hidden");
      renderStack();
    });

    prevBtn.addEventListener("click", () => goTo(current - 1));
    nextBtn.addEventListener("click", () => {
      if (current === cards.length - 1) goTo(0);
      else goTo(current + 1);
    });

    // 5. العد التنازلي لعام 2027
    function updateCountdown() {
      const target = new Date("2027-01-01T00:00:00+03:00").getTime();
      const now = Date.now();
      const diff = Math.max(0, target - now);
      const d = Math.floor(diff / 86400000);
      const h = Math.floor((diff % 86400000) / 3600000);
      const m = Math.floor((diff % 3600000) / 60000);
      const s = Math.floor((diff % 60000) / 1000);
      document.getElementById("cdD").textContent = String(d).padStart(2, "0");
      document.getElementById("cdH").textContent = String(h).padStart(2, "0");
      document.getElementById("cdM").textContent = String(m).padStart(2, "0");
      document.getElementById("cdS").textContent = String(s).padStart(2, "0");
    }
    updateCountdown();
    setInterval(updateCountdown, 1000);

    // 6. تفاعل السؤال الأول (البطاقة الرابعة)
    document.querySelectorAll("#q1Opts .quiz-opt").forEach((btn) => {
      btn.addEventListener("click", (e) => {
        document.querySelectorAll("#q1Opts .quiz-opt").forEach((b) => b.classList.remove("picked"));
        btn.classList.add("picked");
        document.getElementById("q1Reply").classList.remove("hidden");
        spawnBurst(e.clientX, e.clientY);
      });
    });

    // 7. تفاعل الصدقة (البطاقة الخامسة)
    document.getElementById("charityBtn").addEventListener("click", (e) => {
      document.getElementById("charityHidden").classList.remove("hidden");
      spawnBurst(e.clientX, e.clientY);
    });

    // 8. تفاعل خمس أشياء ودي تعرفينها (البطاقة السادسة)
    const fiveMessages = [
      "ترى وجودك غالي حتى لو ما قلتها كل يوم.",
      "أفرح لفرحتك حتى لو كانت بأبسط الأشياء.",
      "أتمنى أشوفك دايم بالمكان اللي تستحقينه.",
      "لا تصغّرين من إنجازاتك مهما كانت بسيطة.",
      "مهما كبرت الأيام وتغيرت أشياء كثيرة، تبقين أختي ولك مكانك."
    ];
    let msgIdx = 0;
    const deckCard = document.getElementById("deckCard");
    const deckCount = document.getElementById("deckCount");

    function nextFiveMsg(e) {
      deckCard.textContent = fiveMessages[msgIdx];
      msgIdx = (msgIdx + 1) % fiveMessages.length;
      const shown = msgIdx === 0 ? 5 : msgIdx;
      deckCount.textContent = `اضغطي على البطاقة للتقليب (${shown} / 5)`;
      if (e && e.clientX) spawnBurst(e.clientX, e.clientY);
    }
    deckCard.addEventListener("click", nextFiveMsg);

    // 9. تفاعل لو عندي أمنية لك (البطاقة الثامنة)
    document.querySelectorAll("#q2Opts .quiz-opt").forEach((btn) => {
      btn.addEventListener("click", (e) => {
        document.querySelectorAll("#q2Opts .quiz-opt").forEach((b) => b.classList.remove("picked"));
        btn.classList.add("picked");
        document.getElementById("q2Reply").classList.remove("hidden");
        spawnBurst(e.clientX, e.clientY);
      });
    });

    // 10. تفاعل افتحي اللي يعجبك (البطاقة التاسعة)
    document.querySelectorAll(".mood-btn").forEach((btn) => {
      btn.addEventListener("click", (e) => {
        document.getElementById("moodOut").textContent = btn.dataset.msg;
        spawnBurst(e.clientX, e.clientY);
      });
    });

    // 11. تفاعل الظرف الأخير
    const envelope = document.getElementById("envelope");
    const finalLetter = document.getElementById("finalLetter");
    const envHint = document.getElementById("envHint");
    envelope.addEventListener("click", (e) => {
      envelope.classList.add("open");
      envHint.classList.add("hidden");
      finalLetter.classList.remove("hidden");
      spawnBurst(e.clientX, e.clientY);
    });
  </script>
</body>
</html>
