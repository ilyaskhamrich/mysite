<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Birthday Universe 🎁</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800;900&family=Tajawal:wght@300;400;500;700;800;900&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        :root {
            --primary: #ff6b9d; --secondary: #c44569; --accent: #f8b500;
            --dark: #1a1a2e; --darker: #0f0f23; --light: #f0f0f0; --star-gold: #ffd700;
        }
        body {
            font-family: 'Cairo', 'Tajawal', sans-serif;
            background: var(--darker); color: var(--light);
            overflow-x: hidden; min-height: 100vh;
        }
        .stars-bg { position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 0; pointer-events: none; }
        .star {
            position: absolute; background: white; border-radius: 50%;
            animation: twinkle var(--duration) ease-in-out infinite;
            opacity: var(--opacity);
        }
        @keyframes twinkle {
            0%, 100% { opacity: var(--opacity); transform: scale(1); }
            50% { opacity: 0.2; transform: scale(0.5); }
        }
        .shooting-star {
            position: absolute; width: 100px; height: 2px;
            background: linear-gradient(90deg, transparent, white, transparent);
            animation: shoot 3s linear infinite; opacity: 0;
        }
        @keyframes shoot {
            0% { transform: translateX(-200px) translateY(0); opacity: 1; }
            100% { transform: translateX(120vw) translateY(100px); opacity: 0; }
        }
        .page {
            position: relative; z-index: 1; min-height: 100vh;
            display: none; flex-direction: column; align-items: center; justify-content: center; padding: 20px;
        }
        .page.active { display: flex; }
        .countdown-container { text-align: center; }
        .countdown-number {
            font-size: clamp(80px, 20vw, 200px); font-weight: 900; color: var(--star-gold);
            text-shadow: 0 0 30px rgba(255, 215, 0, 0.5), 0 0 60px rgba(255, 215, 0, 0.3);
            animation: pulse-glow 1s ease-in-out infinite; line-height: 1;
        }
        @keyframes pulse-glow { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.1); } }
        .birthday-reveal { display: none; text-align: center; animation: fadeInUp 1s ease-out; }
        .birthday-reveal.active { display: block; }
        .birthday-title {
            font-size: clamp(28px, 6vw, 60px); font-weight: 800;
            background: linear-gradient(135deg, var(--primary), var(--accent), var(--star-gold));
            -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
            margin-bottom: 15px;
        }
        .birthday-date { font-size: clamp(18px, 3vw, 32px); color: var(--accent); font-weight: 600; margin-bottom: 30px; }
        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--secondary)); color: white; border: none;
            padding: 15px 40px; font-size: clamp(16px, 2.5vw, 22px); font-weight: 700; border-radius: 50px;
            cursor: pointer; font-family: inherit;
            box-shadow: 0 10px 30px rgba(255, 107, 157, 0.4); transition: all 0.3s ease;
            position: relative; overflow: hidden;
        }
        .btn-primary:hover { transform: translateY(-3px) scale(1.05); box-shadow: 0 15px 40px rgba(255, 107, 157, 0.6); }
        .btn-primary::after {
            content: ''; position: absolute; top: -50%; left: -50%; width: 200%; height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.2), transparent);
            transform: rotate(45deg); animation: shimmer 2s infinite;
        }
        @keyframes shimmer { 0% { transform: translateX(-100%) rotate(45deg); } 100% { transform: translateX(100%) rotate(45deg); } }
        @keyframes fadeInUp { from { opacity: 0; transform: translateY(30px); } to { opacity: 1; transform: translateY(0); } }
        .journey-title {
            font-size: clamp(24px, 5vw, 48px); font-weight: 800; text-align: center; margin-bottom: 40px;
            background: linear-gradient(135deg, #fff, var(--accent)); -webkit-background-clip: text; -webkit-text-fill-color: transparent;
        }
        .planets-grid {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
            gap: 20px; max-width: 800px; width: 100%; padding: 0 10px;
        }
        .planet-card {
            background: rgba(255,255,255,0.05); border: 2px solid rgba(255,255,255,0.1);
            border-radius: 20px; padding: 20px 10px; text-align: center; cursor: pointer;
            transition: all 0.4s ease; position: relative; overflow: hidden;
        }
        .planet-card::before {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.1), transparent); opacity: 0; transition: opacity 0.3s;
        }
        .planet-card:hover::before { opacity: 1; }
        .planet-card:hover { transform: translateY(-10px) scale(1.05); border-color: var(--accent); box-shadow: 0 20px 40px rgba(0,0,0,0.3), 0 0 30px rgba(255, 165, 2, 0.2); }
        .planet-card.visited { border-color: #2ed573; background: rgba(46, 213, 115, 0.1); }
        .planet-icon { font-size: 40px; margin-bottom: 10px; display: block; }
        .planet-name { font-size: 14px; font-weight: 700; color: var(--light); }
        .planet-number { position: absolute; top: 8px; right: 8px; width: 24px; height: 24px; background: var(--accent); border-radius: 50%; font-size: 12px; font-weight: 800; display: flex; align-items: center; justify-content: center; color: var(--dark); }
        .planet-page { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 100; background: var(--darker); flex-direction: column; align-items: center; padding: 20px; overflow-y: auto; }
        .planet-page.active { display: flex; }
        .planet-header { display: flex; align-items: center; justify-content: space-between; width: 100%; max-width: 800px; margin-bottom: 30px; padding-top: 10px; }
        .back-btn { background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); color: white; padding: 10px 20px; border-radius: 30px; cursor: pointer; font-family: inherit; font-size: 14px; font-weight: 600; transition: all 0.3s; }
        .back-btn:hover { background: rgba(255,255,255,0.2); transform: translateX(-5px); }
        .planet-page-title { font-size: clamp(20px, 4vw, 36px); font-weight: 800; text-align: center; flex: 1; }
        .planet-content { max-width: 700px; width: 100%; }
        .book-container { perspective: 1000px; width: 100%; max-width: 500px; margin: 0 auto; }
        .book { position: relative; width: 100%; height: 350px; transform-style: preserve-3d; transition: transform 0.6s; }
        .book-page { position: absolute; width: 100%; height: 100%; background: linear-gradient(135deg, #2d1b4e, #1a1a2e); border: 2px solid rgba(255,255,255,0.1); border-radius: 15px; padding: 30px; backface-visibility: hidden; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; box-shadow: 0 10px 40px rgba(0,0,0,0.5); }
        .book-page-icon { font-size: 50px; margin-bottom: 20px; }
        .book-page-title { font-size: 22px; font-weight: 700; margin-bottom: 15px; color: var(--accent); }
        .book-page-text { font-size: 16px; line-height: 1.8; color: rgba(255,255,255,0.8); }
        .book-nav { display: flex; gap: 15px; margin-top: 25px; justify-content: center; }
        .book-nav button { background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); color: white; padding: 10px 25px; border-radius: 25px; cursor: pointer; font-family: inherit; font-size: 14px; transition: all 0.3s; }
        .book-nav button:hover { background: var(--primary); border-color: var(--primary); }
        .page-indicator { text-align: center; margin-top: 15px; color: rgba(255,255,255,0.5); font-size: 14px; }
        .garden-container { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 20px; max-width: 600px; width: 100%; }
        .flower { background: rgba(255,255,255,0.05); border: 2px solid rgba(255,255,255,0.1); border-radius: 20px; padding: 25px 15px; text-align: center; cursor: pointer; transition: all 0.5s ease; position: relative; overflow: hidden; }
        .flower:hover { transform: scale(1.1) rotate(3deg); border-color: var(--primary); box-shadow: 0 0 30px rgba(255, 107, 157, 0.3); }
        .flower.bloomed { background: linear-gradient(135deg, rgba(255,107,157,0.2), rgba(255,165,2,0.2)); border-color: var(--accent); animation: bloom 0.6s ease-out; }
        @keyframes bloom { 0% { transform: scale(0.8); } 50% { transform: scale(1.15); } 100% { transform: scale(1); } }
        .flower-emoji { font-size: 45px; display: block; margin-bottom: 10px; transition: transform 0.5s; }
        .flower.bloomed .flower-emoji { transform: scale(1.3) rotate(-10deg); }
        .flower-text { font-size: 15px; font-weight: 700; color: var(--light); }
        .flower-wish { font-size: 13px; color: var(--accent); margin-top: 8px; opacity: 0; transform: translateY(10px); transition: all 0.5s; }
        .flower.bloomed .flower-wish { opacity: 1; transform: translateY(0); }
        .wheel-container { position: relative; width: 300px; height: 300px; margin: 0 auto; }
        .wheel { width: 100%; height: 100%; border-radius: 50%; position: relative; overflow: hidden; border: 4px solid var(--accent); box-shadow: 0 0 40px rgba(255, 165, 2, 0.3); transition: transform 4s cubic-bezier(0.17, 0.67, 0.12, 0.99); }
        .wheel-segment { position: absolute; width: 50%; height: 50%; transform-origin: 100% 100%; display: flex; align-items: center; justify-content: center; font-size: 13px; font-weight: 700; padding: 10px; text-align: center; }
        .wheel-segment:nth-child(1) { background: linear-gradient(135deg, #ff6b9d, #c44569); transform: rotate(0deg); }
        .wheel-segment:nth-child(2) { background: linear-gradient(135deg, #a55eea, #8854d0); transform: rotate(60deg); }
        .wheel-segment:nth-child(3) { background: linear-gradient(135deg, #26de81, #20bf6b); transform: rotate(120deg); }
        .wheel-segment:nth-child(4) { background: linear-gradient(135deg, #fd79a8, #e84393); transform: rotate(180deg); }
        .wheel-segment:nth-child(5) { background: linear-gradient(135deg, #feca57, #ff9f43); transform: rotate(240deg); }
        .wheel-segment:nth-child(6) { background: linear-gradient(135deg, #54a0ff, #2e86de); transform: rotate(300deg); }
        .wheel-pointer { position: absolute; top: -15px; left: 50%; transform: translateX(-50%); width: 0; height: 0; border-left: 15px solid transparent; border-right: 15px solid transparent; border-top: 25px solid var(--accent); z-index: 10; filter: drop-shadow(0 0 10px rgba(255,165,2,0.5)); }
        .wheel-center { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 60px; height: 60px; background: var(--darker); border: 3px solid var(--accent); border-radius: 50%; z-index: 5; display: flex; align-items: center; justify-content: center; font-size: 20px; }
        .spin-btn { margin-top: 30px; background: linear-gradient(135deg, var(--accent), #ff6b35); color: var(--dark); border: none; padding: 15px 50px; font-size: 18px; font-weight: 800; border-radius: 50px; cursor: pointer; font-family: inherit; box-shadow: 0 10px 30px rgba(255, 165, 2, 0.4); transition: all 0.3s; }
        .spin-btn:hover { transform: scale(1.05); box-shadow: 0 15px 40px rgba(255, 165, 2, 0.6); }
        .spin-btn:disabled { opacity: 0.5; cursor: not-allowed; }
        .wheel-result { margin-top: 20px; font-size: 24px; font-weight: 800; color: var(--accent); min-height: 40px; text-align: center; }
        .quiz-container { max-width: 500px; width: 100%; }
        .quiz-question { background: rgba(255,255,255,0.05); border: 2px solid rgba(255,255,255,0.1); border-radius: 20px; padding: 30px; margin-bottom: 20px; text-align: center; }
        .quiz-question-text { font-size: 20px; font-weight: 700; margin-bottom: 20px; }
        .quiz-options { display: flex; flex-direction: column; gap: 12px; }
        .quiz-option { background: rgba(255,255,255,0.08); border: 2px solid rgba(255,255,255,0.15); border-radius: 15px; padding: 15px 20px; cursor: pointer; font-size: 16px; font-weight: 600; transition: all 0.3s; text-align: center; font-family: inherit; color: white; }
        .quiz-option:hover { background: rgba(255,255,255,0.15); border-color: var(--primary); transform: translateX(-5px); }
        .quiz-option.correct { background: rgba(46, 213, 115, 0.2); border-color: #2ed573; animation: correct-pulse 0.5s ease; }
        .quiz-option.wrong { background: rgba(255, 71, 87, 0.2); border-color: #ff4757; animation: shake 0.5s ease; }
        @keyframes correct-pulse { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.05); } }
        @keyframes shake { 0%, 100% { transform: translateX(0); } 25% { transform: translateX(-10px); } 75% { transform: translateX(10px); } }
        .quiz-feedback { text-align: center; font-size: 22px; font-weight: 700; margin-top: 20px; min-height: 40px; }
        .quiz-feedback.show { animation: fadeInUp 0.5s ease; }
        .secret-container { max-width: 450px; width: 100%; text-align: center; }
        .secret-lock { font-size: 80px; margin-bottom: 20px; display: block; animation: float 3s ease-in-out infinite; }
        @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }
        .secret-input { width: 100%; padding: 15px 20px; font-size: 18px; border: 2px solid rgba(255,255,255,0.2); border-radius: 15px; background: rgba(255,255,255,0.05); color: white; text-align: center; font-family: inherit; margin-bottom: 20px; outline: none; transition: all 0.3s; }
        .secret-input:focus { border-color: var(--primary); box-shadow: 0 0 20px rgba(255, 107, 157, 0.3); }
        .secret-input::placeholder { color: rgba(255,255,255,0.4); }
        .secret-envelope { display: none; margin-top: 30px; animation: fadeInUp 1s ease; }
        .secret-envelope.active { display: block; }
        .envelope-icon { font-size: 60px; margin-bottom: 20px; display: block; animation: openEnvelope 1s ease; }
        @keyframes openEnvelope { 0% { transform: scale(0) rotate(-20deg); } 60% { transform: scale(1.2) rotate(5deg); } 100% { transform: scale(1) rotate(0); } }
        .secret-letter { background: linear-gradient(135deg, #2d1b4e, #1a1a2e); border: 2px solid rgba(255,255,255,0.15); border-radius: 15px; padding: 30px; text-align: right; line-height: 2; font-size: 16px; color: rgba(255,255,255,0.9); box-shadow: 0 10px 40px rgba(0,0,0,0.5); }
        .secret-letter p { margin-bottom: 15px; }
        .star-sky-container { max-width: 600px; width: 100%; display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 15px; }
        .sky-star { background: rgba(255,255,255,0.05); border: 2px solid rgba(255,255,255,0.1); border-radius: 15px; padding: 20px 15px; text-align: center; cursor: pointer; transition: all 0.4s ease; position: relative; }
        .sky-star:hover { transform: translateY(-5px); border-color: var(--star-gold); box-shadow: 0 0 25px rgba(255, 215, 0, 0.2); }
        .sky-star.revealed { background: linear-gradient(135deg, rgba(255,215,0,0.1), rgba(255,165,2,0.1)); border-color: var(--star-gold); }
        .sky-star-emoji { font-size: 35px; display: block; margin-bottom: 10px; transition: all 0.5s; }
        .sky-star.revealed .sky-star-emoji { animation: starBurst 0.6s ease; }
        @keyframes starBurst { 0% { transform: scale(1); } 50% { transform: scale(1.5) rotate(180deg); } 100% { transform: scale(1) rotate(360deg); } }
        .sky-star-text { font-size: 14px; font-weight: 600; color: rgba(255,255,255,0.7); opacity: 0; transform: translateY(10px); transition: all 0.5s; }
        .sky-star.revealed .sky-star-text { opacity: 1; transform: translateY(0); }
        .gallery-container { max-width: 700px; width: 100%; display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 15px; }
        .gallery-item { aspect-ratio: 1; background: linear-gradient(135deg, rgba(255,107,157,0.2), rgba(255,165,2,0.2)); border: 2px solid rgba(255,255,255,0.1); border-radius: 15px; display: flex; flex-direction: column; align-items: center; justify-content: center; cursor: pointer; transition: all 0.5s ease; overflow: hidden; position: relative; }
        .gallery-item:hover { transform: scale(1.05) rotate(2deg); border-color: var(--primary); box-shadow: 0 15px 35px rgba(0,0,0,0.4); }
        .gallery-item img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.5s; }
        .gallery-item:hover img { transform: scale(1.1); }
        .gallery-placeholder { font-size: 50px; margin-bottom: 10px; }
        .gallery-label { font-size: 14px; font-weight: 600; color: rgba(255,255,255,0.8); }
        .finale-container { text-align: center; max-width: 600px; }
        .cake-container { position: relative; margin-bottom: 30px; }
        .cake { font-size: 120px; display: block; animation: cakeBounce 2s ease-in-out infinite; cursor: pointer; transition: transform 0.3s; }
        .cake:hover { transform: scale(1.1); }
        @keyframes cakeBounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-20px); } }
        .finale-message { display: none; animation: fadeInUp 1s ease; }
        .finale-message.active { display: block; }
        .finale-title { font-size: clamp(28px, 6vw, 50px); font-weight: 900; background: linear-gradient(135deg, var(--primary), var(--accent), var(--star-gold)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; margin-bottom: 20px; }
        .finale-text { font-size: clamp(16px, 3vw, 22px); line-height: 2; color: rgba(255,255,255,0.9); margin-bottom: 30px; }
        .made-with { margin-top: 40px; font-size: 14px; color: rgba(255,255,255,0.5); }
        .made-with span { color: var(--primary); }
        #fireworks-canvas { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 200; }
        .heart-float { position: fixed; font-size: 20px; pointer-events: none; z-index: 150; animation: heartFloat 4s ease-in forwards; }
        @keyframes heartFloat { 0% { opacity: 1; transform: translateY(0) scale(1); } 100% { opacity: 0; transform: translateY(-100vh) scale(1.5); } }
        .balloon { position: fixed; bottom: -100px; font-size: 40px; pointer-events: none; z-index: 150; animation: balloonRise 6s ease-in forwards; }
        @keyframes balloonRise { 0% { transform: translateY(0) rotate(0deg); opacity: 1; } 100% { transform: translateY(-120vh) rotate(20deg); opacity: 0; } }
        @media (max-width: 480px) {
            .planets-grid { grid-template-columns: repeat(2, 1fr); }
            .wheel-container { width: 250px; height: 250px; }
            .gallery-container { grid-template-columns: repeat(2, 1fr); }
        }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--darker); }
        ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.2); border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: rgba(255,255,255,0.3); }
    </style>
<base target="_blank">
</head>
<body>
    <div class="stars-bg" id="starsBg"></div>
    <canvas id="fireworks-canvas"></canvas>

    <!-- PAGE 1: COUNTDOWN -->
    <div class="page active" id="page1">
        <div class="countdown-container" id="countdownContainer">
            <div class="countdown-number" id="countdownNumber">3</div>
        </div>
        <div class="birthday-reveal" id="birthdayReveal">
            <div class="birthday-title">Happy Birthday tima❤️</div>
            <div class="birthday-date">13/06/2006</div>
            <button class="btn-primary" onclick="goToPage2()">ابدئي الرحلة ✨</button>
        </div>
    </div>

    <!-- PAGE 2: SPACE JOURNEY -->
    <div class="page" id="page2">
        <div class="journey-title">🚀 رحلة الفضاء</div>
        <div class="planets-grid" id="planetsGrid"></div>
    </div>

    <!-- PLANET 1: MEMORY BOOK -->
    <div class="planet-page" id="planet1">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">📖 كتاب الذكريات</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="book-container">
                <div class="book" id="book">
                    <div class="book-page" id="bookPage">
                        <span class="book-page-icon" id="pageIcon">📖</span>
                        <div class="book-page-title" id="pageTitle">أول لقاء</div>
                        <div class="book-page-text" id="pageText">صحيح أننا ما تلاقيناش حتى لدابا، ولكن إن شاء الله الأيام تجمعنا ونتلاقاو فشي نهار، وتولي هاد الذكريات بداية لقصة أجمل. ❤️</div>
                    </div>
                </div>
            </div>
            <div class="book-nav">
                <button onclick="prevPage()">← السابق</button>
                <button onclick="nextPage()">التالي →</button>
            </div>
            <div class="page-indicator" id="pageIndicator">1 / 4</div>
        </div>
    </div>

    <!-- PLANET 2: WISH GARDEN -->
    <div class="planet-page" id="planet2">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">🌸 حديقة الأمنيات</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="garden-container" id="gardenContainer"></div>
        </div>
    </div>

    <!-- PLANET 3: COMPLIMENT WHEEL -->
    <div class="planet-page" id="planet3">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">🎡 عجلة المجاملات</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="wheel-container">
                <div class="wheel-pointer"></div>
                <div class="wheel" id="wheel">
                    <div class="wheel-segment">جميلة</div>
                    <div class="wheel-segment">ذكية</div>
                    <div class="wheel-segment">مبدعة</div>
                    <div class="wheel-segment">طيبة</div>
                    <div class="wheel-segment">مميزة</div>
                    <div class="wheel-segment">لا تعوض</div>
                </div>
                <div class="wheel-center">✨</div>
            </div>
            <button class="spin-btn" id="spinBtn" onclick="spinWheel()">دوري العجلة!</button>
            <div class="wheel-result" id="wheelResult"></div>
        </div>
    </div>

    <!-- PLANET 4: QUIZ -->
    <div class="planet-page" id="planet4">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">🎮 Quiz صغير</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="quiz-container" id="quizContainer"></div>
            <div class="quiz-feedback" id="quizFeedback"></div>
        </div>
    </div>

    <!-- PLANET 5: SECRET MESSAGE -->
    <div class="planet-page" id="planet5">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">🔐 الرسالة السرية</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="secret-container">
                <span class="secret-lock" id="secretLock">🔒</span>
                <p style="margin-bottom: 20px; color: rgba(255,255,255,0.7);">أدخلي كلمة السر لفتح الرسالة</p>
                <input type="text" class="secret-input" id="secretInput" placeholder="اكتبي اسمك هنا..." onkeypress="if(event.key==='Enter') checkSecret()">
                <button class="btn-primary" onclick="checkSecret()">افتحي 🔓</button>
                <div class="secret-envelope" id="secretEnvelope">
                    <span class="envelope-icon">💌</span>
                    <div class="secret-letter">
                        <p>عزيزتي،</p>
                        <p>في هذا اليوم المميز، أريد أن أخبرك بمدى أهميتك في حياتي. أنتِ الشخص الذي يجعل كل يوم أفضل من اليوم الذي قبله.</p>
                        <p>شكراً لأنكِ موجودة، شكراً لابتسامتكِ الجميلة، شكراً لكل لحظة جميلة عشناها معاً.</p>
                        <p>أتمنى أن تكون هذه السنة مليئة بالسعادة والنجاح واللحظات الجميلة.</p>
                        <p>أحبكِ ❤️</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- PLANET 6: STAR SKY -->
    <div class="planet-page" id="planet6">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">✨ سماء النجوم</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="star-sky-container" id="starSkyContainer"></div>
        </div>
    </div>

    <!-- PLANET 7: PHOTO GALLERY -->
    <div class="planet-page" id="planet7">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">📸 معرض الصور</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="gallery-container" id="galleryContainer"></div>
        </div>
    </div>

    <!-- PLANET 8: GRAND FINALE -->
    <div class="planet-page" id="planet8">
        <div class="planet-header">
            <button class="back-btn" onclick="closePlanet()">← رجوع</button>
            <div class="planet-page-title">🎂 المفاجأة الكبرى</div>
            <div></div>
        </div>
        <div class="planet-content">
            <div class="finale-container">
                <div class="cake-container">
                    <span class="cake" id="finaleCake" onclick="triggerFinale()">🎂</span>
                </div>
                <button class="btn-primary" id="finaleBtn" onclick="triggerFinale()">اضغطي هنا 🎁</button>
                <div class="finale-message" id="finaleMessage">
                    <div class="finale-title">عيد ميلاد سعيد 🎂❤️</div>
                    <div class="finale-text">
                       🎂 Happy Birthday 🎂

في هاد اليوم المميز، بغيت نتمنى ليك عيد ميلاد سعيد مليء بالفرح والسعادة والنجاح. أتمنى من كل قلبي أن تكون هاد السنة الجديدة من حياتك بداية لأيام أجمل، تتحقق فيها أحلامك وأهدافك، وتعيشي فيها لحظات زوينة تبقى راسخة فذاكرتك.

بغيتك تعرفي بلي وجودك فحياتي كان من أجمل الصدف، وأن كل لحظة وكل حديث وكل ضحكة شاركناها مع بعض عندها قيمة كبيرة عندي. بصراحة، كاين بزاف ديال الذكريات اللي كلما تفكرتها كنلقى راسي كنضحك بوحدي hhh، وكنحس بالفرحة حيث كنتِ جزء منها.

رغم أننا ما تلاقيناش فالحقيقة حتى الآن، فهذا ما منعش أنني نعرف فيك إنسانة طيبة، محترمة، وقريبة للقلب. وكنتمنا من أعماق قلبي أن يجي نهار ونتلاقاو، ونزيدو نصنعو ذكريات أجمل وأحلى من كل الذكريات اللي عندنا دابا.

فهاد المناسبة، بغيت نتمنى ليك الصحة، راحة البال، النجاح فالقراية ولا الخدمة، وتحقيق كل أمنية مخبياها فقلبك. نتمنى ليك أيام مليئة بالابتسامة، وأشخاص كيحبوك ويقدروك كما تستحقي.

شكراً لأنك كنتِ دائماً سبباً فبعض اللحظات الجميلة والضحكات الصادقة. أتمنى أن يبقى الضحك والفرح مرافقين ليك فكل خطوة، وأن تبقي دائماً كما أنتِ: إنسانة مميزة تستحق كل خير.

عيد ميلاد سعيد مرة أخرى 🎉🎂❤️

ومهما كانت المسافات بيننا، غادي تبقى هاد المناسبة فرصة باش نقول ليك: نتمنى ليك كل السعادة اللي فهاد العالم، واليوم ديالك يكون أجمل من كل التوقعات ديالك. 🌹✨

                    </div>
                    <div class="made-with">Made with ilyas<span>❤️</span> especially for you</div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // STARS BACKGROUND
        function createStars() {
            const container = document.getElementById('starsBg');
            for (let i = 0; i < 150; i++) {
                const star = document.createElement('div');
                star.className = 'star';
                const size = Math.random() * 3 + 1;
                star.style.width = size + 'px'; star.style.height = size + 'px';
                star.style.left = Math.random() * 100 + '%'; star.style.top = Math.random() * 100 + '%';
                star.style.setProperty('--duration', (Math.random() * 3 + 2) + 's');
                star.style.setProperty('--opacity', Math.random() * 0.7 + 0.3);
                star.style.animationDelay = Math.random() * 5 + 's';
                container.appendChild(star);
            }
            setInterval(() => {
                const shooting = document.createElement('div');
                shooting.className = 'shooting-star';
                shooting.style.top = Math.random() * 50 + '%'; shooting.style.left = Math.random() * 50 + '%';
                shooting.style.animationDuration = (Math.random() * 2 + 2) + 's';
                container.appendChild(shooting);
                setTimeout(() => shooting.remove(), 4000);
            }, 5000);
        }
        createStars();

        // COUNTDOWN
        let count = 3;
        const countdownEl = document.getElementById('countdownNumber');
        const countdownContainer = document.getElementById('countdownContainer');
        const birthdayReveal = document.getElementById('birthdayReveal');

        function startCountdown() {
            const interval = setInterval(() => {
                count--;
                if (count > 0) {
                    countdownEl.style.animation = 'none'; countdownEl.offsetHeight;
                    countdownEl.textContent = count;
                    countdownEl.style.animation = 'pulse-glow 1s ease-in-out infinite';
                } else {
                    clearInterval(interval);
                    countdownContainer.style.display = 'none';
                    birthdayReveal.classList.add('active');
                    launchConfetti(); launchFireworks(); launchBalloons();
                }
            }, 1000);
        }
        startCountdown();

        // CONFETTI
        function launchConfetti() {
            const duration = 3000; const end = Date.now() + duration;
            (function frame() {
                confetti({ particleCount: 5, angle: 60, spread: 55, origin: { x: 0 }, colors: ['#ff6b9d', '#f8b500', '#ffd700', '#ff4757', '#2ed573'] });
                confetti({ particleCount: 5, angle: 120, spread: 55, origin: { x: 1 }, colors: ['#ff6b9d', '#f8b500', '#ffd700', '#ff4757', '#2ed573'] });
                if (Date.now() < end) requestAnimationFrame(frame);
            }());
        }

        // FIREWORKS
        function launchFireworks() {
            const canvas = document.getElementById('fireworks-canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = window.innerWidth; canvas.height = window.innerHeight;
            let particles = []; let frameCount = 0;
            function createFirework() {
                const x = Math.random() * canvas.width; const y = Math.random() * canvas.height * 0.5;
                const colors = ['#ff6b9d', '#f8b500', '#ffd700', '#ff4757', '#2ed573', '#a55eea', '#54a0ff'];
                const color = colors[Math.floor(Math.random() * colors.length)];
                for (let i = 0; i < 30; i++) {
                    const angle = (Math.PI * 2 / 30) * i; const velocity = Math.random() * 3 + 2;
                    particles.push({ x, y, vx: Math.cos(angle) * velocity, vy: Math.sin(angle) * velocity, color, alpha: 1, size: Math.random() * 3 + 1 });
                }
            }
            function animate() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                if (frameCount % 20 === 0 && frameCount < 200) createFirework();
                particles = particles.filter(p => p.alpha > 0);
                particles.forEach(p => { p.x += p.vx; p.y += p.vy; p.vy += 0.05; p.alpha -= 0.015; ctx.globalAlpha = p.alpha; ctx.fillStyle = p.color; ctx.beginPath(); ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2); ctx.fill(); });
                ctx.globalAlpha = 1; frameCount++;
                if (frameCount < 400 || particles.length > 0) requestAnimationFrame(animate);
                else ctx.clearRect(0, 0, canvas.width, canvas.height);
            }
            animate();
        }

        // BALLOONS
        function launchBalloons() {
            const emojis = ['🎈', '🎊', '🎉', '🎆', '❤️', '✨'];
            for (let i = 0; i < 20; i++) {
                setTimeout(() => {
                    const balloon = document.createElement('div'); balloon.className = 'balloon';
                    balloon.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                    balloon.style.left = Math.random() * 90 + 5 + '%'; balloon.style.animationDuration = (Math.random() * 3 + 4) + 's';
                    balloon.style.fontSize = (Math.random() * 20 + 25) + 'px';
                    document.body.appendChild(balloon); setTimeout(() => balloon.remove(), 7000);
                }, i * 200);
            }
        }

        // FLOATING HEARTS
        function launchHearts() {
            for (let i = 0; i < 30; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div'); heart.className = 'heart-float';
                    heart.textContent = '❤️'; heart.style.left = Math.random() * 100 + '%'; heart.style.bottom = '0';
                    heart.style.fontSize = (Math.random() * 15 + 15) + 'px'; heart.style.animationDuration = (Math.random() * 2 + 3) + 's';
                    document.body.appendChild(heart); setTimeout(() => heart.remove(), 5000);
                }, i * 100);
            }
        }

        // PAGE NAVIGATION
        function goToPage2() { document.getElementById('page1').classList.remove('active'); document.getElementById('page2').classList.add('active'); renderPlanets(); }

        // PLANETS GRID
        const planets = [
            { id: 1, name: 'كتاب الذكريات', icon: '📖' }, { id: 2, name: 'حديقة الأمنيات', icon: '🌸' },
            { id: 3, name: 'عجلة المجاملات', icon: '🎡' }, { id: 4, name: 'Quiz صغير', icon: '🎮' },
            { id: 5, name: 'الرسالة السرية', icon: '🔐' }, { id: 6, name: 'سماء النجوم', icon: '✨' },
            { id: 7, name: 'معرض الصور', icon: '📸' }, { id: 8, name: 'المفاجأة الكبرى', icon: '🎂' },
        ];
        let visitedPlanets = new Set();

        function renderPlanets() {
            const grid = document.getElementById('planetsGrid');
            grid.innerHTML = planets.map(p => `
                <div class="planet-card ${visitedPlanets.has(p.id) ? 'visited' : ''}" onclick="openPlanet(${p.id})" style="border-color: ${visitedPlanets.has(p.id) ? '#2ed573' : ''}">
                    <span class="planet-number">${p.id}</span>
                    <span class="planet-icon">${p.icon}</span>
                    <div class="planet-name">${p.name}</div>
                </div>
            `).join('');
        }

        function openPlanet(id) {
            visitedPlanets.add(id); renderPlanets();
            document.querySelectorAll('.planet-page').forEach(p => p.classList.remove('active'));
            document.getElementById('planet' + id).classList.add('active');
            if (id === 1) initBook(); if (id === 2) initGarden(); if (id === 4) initQuiz();
            if (id === 6) initStarSky(); if (id === 7) initGallery();
        }

        function closePlanet() { document.querySelectorAll('.planet-page').forEach(p => p.classList.remove('active')); document.getElementById('page2').classList.add('active'); renderPlanets(); }

        // PLANET 1: MEMORY BOOK
        const bookPages = [
            { icon: '📖', title: 'أول لقاء', text: 'صحيح أننا ما تلاقيناش حتى لدابا، ولكن إن شاء الله الأيام تجمعنا ونتلاقاو فشي نهار، وتولي هاد الذكريات بداية لقصة أجمل. ❤️' },
            { icon: '💫', title: 'أجمل ذكرى', text: 'كل لحظة معكِ هي ذكرى جميلة. من الضحك معاً إلى اللحظات الهادئة، كل شيء يصبح أجمل بوجودكِ.' },
            { icon: '😂', title: 'أكثر موقف مضحك', text: 'بصراحة، كل الذكريات اللي دازت بيناتنا كنضحك عليها كل مرة كنفتكرها hhh 😄' },
            { icon: '💌', title: 'رسالة خاصة', text: 'أنتِ الشخص الذي يجعل يومي أفضل. شكراً لأنكِ موجودة في حياتي. أحبكِ إلى القمر وعودة! ❤️' }
        ];
        let currentPage = 0;
        function initBook() { currentPage = 0; updateBookPage(); }
        function updateBookPage() {
            const page = bookPages[currentPage];
            document.getElementById('pageIcon').textContent = page.icon;
            document.getElementById('pageTitle').textContent = page.title;
            document.getElementById('pageText').textContent = page.text;
            document.getElementById('pageIndicator').textContent = `${currentPage + 1} / ${bookPages.length}`;
        }
        function nextPage() { if (currentPage < bookPages.length - 1) { currentPage++; updateBookPage(); } }
        function prevPage() { if (currentPage > 0) { currentPage--; updateBookPage(); } }

        // PLANET 2: WISH GARDEN
        const flowers = [
            { emoji: '🌹', name: 'السعادة', wish: 'أتمنى لكِ السعادة الدائمة في كل يوم' },
            { emoji: '🌻', name: 'النجاح', wish: 'أتمنى لكِ النجاح في كل خطوة تخطينها' },
            { emoji: '🌷', name: 'الصحة', wish: 'أتمنى لكِ الصحة والعافية دائماً' },
            { emoji: '🌺', name: 'تحقيق الأحلام', wish: 'أتمنى أن تتحقق كل أحلامكِ الجميلة' },
            { emoji: '🌼', name: 'الحب', wish: 'أتمنى لكِ الحب والدفء في كل مكان' },
        ];
        function initGarden() {
            const container = document.getElementById('gardenContainer');
            container.innerHTML = flowers.map((f, i) => `
                <div class="flower" onclick="bloomFlower(this, ${i})">
                    <span class="flower-emoji">${f.emoji}</span>
                    <div class="flower-text">${f.name}</div>
                    <div class="flower-wish">${f.wish}</div>
                </div>
            `).join('');
        }
        function bloomFlower(el, index) {
            if (!el.classList.contains('bloomed')) {
                el.classList.add('bloomed');
                confetti({ particleCount: 30, spread: 60, origin: { x: el.getBoundingClientRect().left / window.innerWidth + 0.1, y: el.getBoundingClientRect().top / window.innerHeight }, colors: ['#ff6b9d', '#f8b500', '#ffd700'] });
            }
        }

        // PLANET 3: COMPLIMENT WHEEL
        const compliments = ['جميلة', 'ذكية', 'مبدعة', 'طيبة', 'مميزة', 'لا تعوض'];
        let isSpinning = false;
        function spinWheel() {
            if (isSpinning) return; isSpinning = true;
            document.getElementById('spinBtn').disabled = true; document.getElementById('wheelResult').textContent = '';
            const wheel = document.getElementById('wheel');
            const randomRotations = Math.random() * 5 + 5; const randomAngle = Math.random() * 360;
            const totalRotation = randomRotations * 360 + randomAngle;
            wheel.style.transform = `rotate(${totalRotation}deg)`;
            setTimeout(() => {
                const finalAngle = totalRotation % 360; const segmentAngle = 360 / 6;
                const winningIndex = Math.floor((360 - finalAngle + segmentAngle / 2) % 360 / segmentAngle) % 6;
                const winner = compliments[winningIndex];
                document.getElementById('wheelResult').textContent = `✨ ${winner} ✨`;
                document.getElementById('wheelResult').style.animation = 'fadeInUp 0.5s ease';
                confetti({ particleCount: 50, spread: 70, origin: { y: 0.6 }, colors: ['#ff6b9d', '#f8b500', '#ffd700', '#a55eea'] });
                isSpinning = false; document.getElementById('spinBtn').disabled = false;
            }, 4000);
        }

        // PLANET 4: QUIZ
        const quizQuestions = [
            { question: 'ما هو تاريخ ميلادك؟', options: ['13/06/2006', '12/06/2006', '14/06/2006', '13/05/2006'], correct: 0, feedback: '🎉 صحيح! 13/06/2006' },
            { question: 'من أفضل فتاة في العالم؟', options: ['أنتِ ❤️', 'أحد آخر', 'لا أحد يعلم', 'الجميع'], correct: 0, feedback: '❤️ بالطبع أنتِ!' }
        ];
        let currentQuiz = 0;
        function initQuiz() { currentQuiz = 0; renderQuiz(); }
        function renderQuiz() {
            const container = document.getElementById('quizContainer');
            const q = quizQuestions[currentQuiz];
            container.innerHTML = `
                <div class="quiz-question">
                    <div class="quiz-question-text">${q.question}</div>
                    <div class="quiz-options">
                        ${q.options.map((opt, i) => `<button class="quiz-option" onclick="answerQuiz(${i})">${opt}</button>`).join('')}
                    </div>
                </div>
            `;
            document.getElementById('quizFeedback').textContent = '';
            document.getElementById('quizFeedback').classList.remove('show');
        }
        function answerQuiz(index) {
            const q = quizQuestions[currentQuiz]; const options = document.querySelectorAll('.quiz-option');
            options.forEach((opt, i) => { opt.disabled = true; if (i === q.correct) opt.classList.add('correct'); else if (i === index && i !== q.correct) opt.classList.add('wrong'); });
            const feedback = document.getElementById('quizFeedback'); feedback.textContent = q.feedback; feedback.classList.add('show');
            if (index === q.correct) confetti({ particleCount: 40, spread: 60, origin: { y: 0.6 }, colors: ['#2ed573', '#ffd700', '#f8b500'] });
            setTimeout(() => {
                currentQuiz++;
                if (currentQuiz < quizQuestions.length) renderQuiz();
                else {
                    document.getElementById('quizContainer').innerHTML = `
                        <div class="quiz-question" style="animation: fadeInUp 0.5s ease">
                            <div class="quiz-question-text" style="font-size: 28px;">🎉 أحسنتِ! 🎉</div>
                            <div style="font-size: 18px; margin-top: 15px; color: var(--accent);">أنتِ الأفضل دائماً ❤️</div>
                        </div>
                    `;
                    document.getElementById('quizFeedback').textContent = '';
                }
            }, 2000);
        }

        // PLANET 5: SECRET MESSAGE
        function checkSecret() {
            const input = document.getElementById('secretInput').value.trim().toLowerCase();
            const lock = document.getElementById('secretLock');
            const envelope = document.getElementById('secretEnvelope');
            if (input.length > 0) {
                lock.textContent = '🔓'; lock.style.animation = 'none';
                envelope.classList.add('active');
                confetti({ particleCount: 50, spread: 70, origin: { y: 0.5 }, colors: ['#ff6b9d', '#ffd700', '#f8b500', '#a55eea'] });
            } else { lock.style.animation = 'shake 0.5s ease'; setTimeout(() => lock.style.animation = 'float 3s ease-in-out infinite', 500); }
        }

        // PLANET 6: STAR SKY
        const starMessages = [
            { emoji: '⭐', text: 'شكراً على وجودك 🌟' }, { emoji: '✨', text: 'أتمنى لكِ السعادة 🌟' },
            { emoji: '🌟', text: 'أنتِ شخص مميز 🌟' }, { emoji: '💫', text: 'أحلامكِ تستحق أن تتحقق 🌟' },
            { emoji: '🌠', text: 'ابتسامتكِ تضيء يومي 🌟' }, { emoji: '☄️', text: 'أنتِ الأجمل دائماً 🌟' },
        ];
        function initStarSky() {
            const container = document.getElementById('starSkyContainer');
            container.innerHTML = starMessages.map((s, i) => `
                <div class="sky-star" onclick="revealStar(this, ${i})">
                    <span class="sky-star-emoji">${s.emoji}</span>
                    <div class="sky-star-text">${s.text}</div>
                </div>
            `).join('');
        }
        function revealStar(el, index) {
            if (!el.classList.contains('revealed')) {
                el.classList.add('revealed');
                confetti({ particleCount: 20, spread: 40, origin: { x: el.getBoundingClientRect().left / window.innerWidth + 0.05, y: el.getBoundingClientRect().top / window.innerHeight }, colors: ['#ffd700', '#f8b500', '#ff6b9d'] });
            }
        }

        // PLANET 7: PHOTO GALLERY
        const galleryItems = [
            { emoji: '📷', label: 'ذكرى جميلة' }, { emoji: '🎞️', label: 'لحظة سعيدة' },
            { emoji: '🖼️', label: 'يوم رائع' }, { emoji: '📸', label: 'ابتسامة جميلة' },
            { emoji: '🎬', label: 'لحظة لا تُنسى' }, { emoji: '🌅', label: 'غروب جميل' },
        ];
        function initGallery() {
            const container = document.getElementById('galleryContainer');
            container.innerHTML = galleryItems.map(g => `
                <div class="gallery-item">
                    <span class="gallery-placeholder">${g.emoji}</span>
                    <div class="gallery-label">${g.label}</div>
                </div>
            `).join('');
        }

        // PLANET 8: GRAND FINALE
        function triggerFinale() {
            document.getElementById('finaleBtn').style.display = 'none';
            document.getElementById('finaleCake').style.display = 'none';
            document.getElementById('finaleMessage').classList.add('active');
            launchConfetti(); launchFireworks(); launchBalloons(); launchHearts();
        }
    </script>
</body>
</html>
