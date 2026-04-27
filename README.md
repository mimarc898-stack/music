<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="theme-color" content="#0a0a0f">
    <title>MM MUSIC — Слушай в ритме</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <style>
        :root {
            --safe-top: env(safe-area-inset-top, 0px);
            --safe-bottom: env(safe-area-inset-bottom, 0px);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: #0a0a12;
            min-height: 100vh; min-height: 100dvh;
            display: flex; justify-content: center; align-items: center;
            padding: 20px;
            padding-top: calc(20px + var(--safe-top));
            padding-bottom: calc(20px + var(--safe-bottom));
            color: #e8e8f0;
            -webkit-font-smoothing: antialiased;
            -webkit-tap-highlight-color: transparent;
            -webkit-user-select: none; user-select: none;
            overflow-x: hidden; position: relative;
        }

        /* ── ДВИЖУЩИЙСЯ ФОН ── */
        .bg-orb {
            position: fixed; border-radius: 50%; filter: blur(140px); opacity: 0.3; pointer-events: none;
            animation: floatOrb 35s ease-in-out infinite alternate;
        }
        .bg-orb-1 {
            width: 55vw; height: 55vw; top: -25%; left: -15%;
            background: radial-gradient(circle, rgba(140,140,180,0.5) 0%, transparent 70%);
            animation-delay: 0s;
        }
        .bg-orb-2 {
            width: 45vw; height: 45vw; bottom: -20%; right: -10%;
            background: radial-gradient(circle, rgba(100,120,160,0.45) 0%, transparent 70%);
            animation-delay: -12s;
        }
        .bg-orb-3 {
            width: 38vw; height: 38vw; top: 45%; left: 55%;
            background: radial-gradient(circle, rgba(160,140,180,0.4) 0%, transparent 70%);
            animation-delay: -22s;
        }
        @keyframes floatOrb {
            0%   { transform: translate(0, 0) scale(1); }
            25%  { transform: translate(3vw, -2vh) scale(1.08); }
            50%  { transform: translate(-2vw, 4vh) scale(0.93); }
            75%  { transform: translate(1vw, -3vh) scale(1.05); }
            100% { transform: translate(-1vw, 1vh) scale(1.02); }
        }

        .bg-grid {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background-image: 
                linear-gradient(rgba(255,255,255,0.018) 1px, transparent 1px),
                linear-gradient(90deg, rgba(255,255,255,0.018) 1px, transparent 1px);
            background-size: 50px 50px; pointer-events: none;
            animation: gridDrift 55s linear infinite;
        }
        @keyframes gridDrift {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        .container {
            position: relative; z-index: 1; width: 100%; max-width: 440px;
            display: flex; flex-direction: column; gap: 14px;
        }

        /* ── HEADER ── */
        .header {
            display: flex; justify-content: space-between; align-items: center;
            padding: 12px 8px; animation: fadeSlide 0.8s ease;
        }
        @keyframes fadeSlide { from { opacity: 0; transform: translateY(-12px); } to { opacity: 1; transform: translateY(0); } }
        .logo { display: flex; align-items: center; gap: 14px; }
        .logo-mark {
            width: 50px; height: 50px; border-radius: 16px;
            background: rgba(255,255,255,0.06);
            backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255,255,255,0.12);
            display: flex; align-items: center; justify-content: center;
            font-size: 26px; font-weight: 800; letter-spacing: -2px;
            background: linear-gradient(135deg, rgba(255,255,255,0.1), rgba(255,255,255,0.02));
            box-shadow: 0 8px 32px rgba(0,0,0,0.3), inset 0 1px 0 rgba(255,255,255,0.1);
        }
        .logo-text {
            font-size: 1.6rem; font-weight: 800; letter-spacing: 5px; text-transform: uppercase;
            background: linear-gradient(135deg, #d0d0e0 0%, #f0f0ff 30%, #c0c0d8 50%, #e8e8ff 70%, #d0d0e0 100%);
            background-size: 300% 100%; -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            background-clip: text; animation: shimmer 4s ease-in-out infinite;
            filter: drop-shadow(0 0 12px rgba(200,200,255,0.3));
        }
        @keyframes shimmer {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        .nav-tabs { display: flex; gap: 6px; }
        .nav-tab {
            font-size: 0.7rem; font-weight: 600; letter-spacing: 1.5px; text-transform: uppercase;
            color: rgba(255,255,255,0.45); background: rgba(255,255,255,0.03);
            backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255,255,255,0.06); padding: 9px 16px; border-radius: 20px;
            cursor: pointer; transition: all 0.35s ease; -webkit-tap-highlight-color: transparent;
        }
        .nav-tab.active {
            color: #e8e8f0; border-color: rgba(255,255,255,0.2);
            background: rgba(255,255,255,0.08); box-shadow: 0 4px 20px rgba(0,0,0,0.2);
        }
        .nav-tab:active { transform: scale(0.95); background: rgba(255,255,255,0.1); }

        /* ── СТЕКЛЯННАЯ КАРТОЧКА ── */
        .glass-card {
            background: rgba(255,255,255,0.03);
            backdrop-filter: blur(30px); -webkit-backdrop-filter: blur(30px);
            border: 1px solid rgba(255,255,255,0.08);
            border-radius: 28px; padding: 24px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.06);
            animation: fadeUp 0.8s ease 0.1s both;
        }
        @keyframes fadeUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

        .cover-art {
            width: 100%; aspect-ratio: 1/1; border-radius: 20px; background: #0a0a14;
            margin-bottom: 24px; overflow: hidden; position: relative;
            box-shadow: 0 16px 48px rgba(0,0,0,0.6);
        }
        .cover-art img { width: 100%; height: 100%; object-fit: cover; transition: transform 0.9s cubic-bezier(0.4,0,0.2,1), opacity 0.5s ease; }
        .player-card.playing .cover-art img { transform: scale(1.05); }

        /* ЭКВАЛАЙЗЕР */
        .eq {
            position: absolute; bottom: 0; left: 0; width: 100%; height: 55%;
            display: flex; align-items: flex-end; justify-content: center; gap: 5px;
            padding: 0 28px 28px; opacity: 0; transition: opacity 0.7s ease;
            pointer-events: none; background: linear-gradient(to top, rgba(0,0,0,0.55) 0%, transparent 100%);
        }
        .player-card.playing .eq { opacity: 1; }
        .eq-bar {
            width: 5px; background: linear-gradient(to top, rgba(255,255,255,0.9), rgba(200,200,255,0.7));
            border-radius: 5px; height: 5px; box-shadow: 0 0 12px rgba(200,200,255,0.4);
            transition: height 0.15s ease;
        }
        .player-card.playing .eq-bar { animation: eqBounce 0.8s ease-in-out infinite alternate; }
        .eq-bar:nth-child(1) { animation-delay: 0s; } .eq-bar:nth-child(2) { animation-delay: 0.1s; }
        .eq-bar:nth-child(3) { animation-delay: 0.2s; } .eq-bar:nth-child(4) { animation-delay: 0.3s; }
        .eq-bar:nth-child(5) { animation-delay: 0.05s; } .eq-bar:nth-child(6) { animation-delay: 0.15s; }
        .eq-bar:nth-child(7) { animation-delay: 0.25s; } .eq-bar:nth-child(8) { animation-delay: 0.35s; }
        .eq-bar:nth-child(9) { animation-delay: 0.08s; } .eq-bar:nth-child(10) { animation-delay: 0.18s; }
        @keyframes eqBounce {
            0% { height: 6px; opacity: 0.5; }
            50% { height: 30px; opacity: 0.9; }
            100% { height: 18px; opacity: 0.7; }
        }

        .track-info { text-align: center; margin-bottom: 16px; }
        .track-title { font-size: 1.4rem; font-weight: 700; letter-spacing: -0.3px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; color: #f0f0f5; }
        .track-artist { font-size: 0.9rem; color: rgba(255,255,255,0.5); font-weight: 500; }

        /* ПРОГРЕСС */
        .progress-wrap { width: 100%; margin-bottom: 20px; }
        .progress-hit { position: relative; width: 100%; height: 26px; display: flex; align-items: center; cursor: pointer; }
        .progress-bg {
            width: 100%; height: 5px; background: rgba(255,255,255,0.08);
            border-radius: 5px; transition: height 0.2s;
        }
        .progress-hit:active .progress-bg { height: 7px; }
        .progress-fill {
            height: 100%; width: 0%;
            background: linear-gradient(90deg, rgba(200,200,255,0.7), rgba(255,255,255,0.9));
            border-radius: 5px; transition: width 0.1s linear; position: relative;
        }
        .progress-thumb {
            position: absolute; right: -9px; top: 50%; transform: translateY(-50%);
            width: 18px; height: 18px; background: #fff; border-radius: 50%;
            opacity: 0; transition: 0.2s; box-shadow: 0 0 20px rgba(200,200,255,0.6); pointer-events: none;
        }
        .progress-hit:active .progress-thumb { opacity: 1; transform: translateY(-50%) scale(1.2); }
        .time-row {
            display: flex; justify-content: space-between; margin-top: 8px;
            font-size: 0.7rem; color: rgba(255,255,255,0.35); font-weight: 500;
        }

        /* УПРАВЛЕНИЕ */
        .controls { display: flex; justify-content: center; align-items: center; gap: 32px; margin-bottom: 16px; }
        .ctrl-btn {
            width: 44px; height: 44px; border-radius: 50%;
            border: 1px solid rgba(255,255,255,0.08);
            background: rgba(255,255,255,0.03); backdrop-filter: blur(10px);
            color: rgba(255,255,255,0.6); cursor: pointer; font-size: 1.1rem;
            display: flex; align-items: center; justify-content: center;
            transition: all 0.3s ease; -webkit-tap-highlight-color: transparent;
        }
        .ctrl-btn:active { background: rgba(255,255,255,0.1); transform: scale(0.9); border-color: rgba(255,255,255,0.2); }
        .play-btn {
            width: 66px; height: 66px;
            background: linear-gradient(135deg, rgba(255,255,255,0.9), rgba(220,220,240,0.8));
            backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.3);
            color: #1a1a2e; font-size: 1.6rem;
            box-shadow: 0 12px 40px rgba(200,200,255,0.3), inset 0 1px 0 rgba(255,255,255,0.5);
        }
        .play-btn:active { transform: scale(0.88); box-shadow: 0 6px 20px rgba(200,200,255,0.4); }

        .extra-row { display: flex; justify-content: center; align-items: center; gap: 10px; flex-wrap: wrap; }
        .chip {
            height: 34px; padding: 0 14px; border-radius: 17px;
            border: 1px solid rgba(255,255,255,0.08);
            background: rgba(255,255,255,0.03); backdrop-filter: blur(10px);
            color: rgba(255,255,255,0.5); font-size: 0.75rem; font-weight: 500;
            display: flex; align-items: center; gap: 6px; cursor: pointer;
            transition: all 0.3s ease; white-space: nowrap;
        }
        .chip:active { background: rgba(255,255,255,0.1); transform: scale(0.95); }
        .speed-val { font-weight: 700; color: #e0e0f0; min-width: 30px; text-align: center; }
        .vol-wrap {
            display: flex; align-items: center; gap: 8px; padding: 0 14px;
            height: 34px; border-radius: 17px;
            border: 1px solid rgba(255,255,255,0.08);
            background: rgba(255,255,255,0.03); backdrop-filter: blur(10px);
        }
        .vol-icon { font-size: 0.9rem; cursor: pointer; }
        .vol-slider {
            -webkit-appearance: none; appearance: none; width: 70px; height: 3px;
            background: rgba(255,255,255,0.1); border-radius: 3px; outline: none;
        }
        .vol-slider::-webkit-slider-thumb {
            -webkit-appearance: none; width: 16px; height: 16px; border-radius: 50%;
            background: #e0e0f0; box-shadow: 0 0 14px rgba(200,200,255,0.5); cursor: pointer;
        }

        /* ПЛЕЙЛИСТ */
        .playlist-section {
            background: rgba(255,255,255,0.02); backdrop-filter: blur(25px);
            border: 1px solid rgba(255,255,255,0.06); border-radius: 24px;
            padding: 16px 14px; max-height: 260px; overflow-y: auto;
            -webkit-overflow-scrolling: touch; animation: fadeUp 0.8s ease 0.2s both;
            box-shadow: 0 12px 40px rgba(0,0,0,0.4);
        }
        .playlist-hdr {
            font-size: 0.65rem; text-transform: uppercase; letter-spacing: 3px;
            color: rgba(255,255,255,0.35); padding: 0 8px 12px; font-weight: 600;
            position: sticky; top: 0; background: transparent; z-index: 1;
            display: flex; justify-content: space-between;
        }
        .track-item {
            display: flex; align-items: center; gap: 12px; padding: 11px 10px;
            border-radius: 14px; cursor: pointer; transition: all 0.3s ease;
            margin-bottom: 2px; border: 1px solid transparent;
        }
        .track-item:active { background: rgba(255,255,255,0.04); transform: translateX(4px); }
        .track-item.active { background: rgba(255,255,255,0.04); border-color: rgba(255,255,255,0.08); }
        .track-thumb { width: 44px; height: 44px; border-radius: 10px; overflow: hidden; flex-shrink: 0; background: #0a0a14; }
        .track-thumb img { width: 100%; height: 100%; object-fit: cover; }
        .track-meta { flex: 1; min-width: 0; }
        .track-name { font-size: 0.88rem; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; color: #e0e0ee; }
        .track-art { font-size: 0.7rem; color: rgba(255,255,255,0.35); }
        .mini-bars { display: flex; align-items: flex-end; gap: 2px; height: 14px; }
        .mini-bar { width: 3px; background: #d0d0ee; border-radius: 3px; height: 4px; }
        .track-item.active .mini-bar { animation: miniBounce 0.5s ease infinite alternate; }
        .mini-bar:nth-child(1) { animation-delay: 0s; } .mini-bar:nth-child(2) { animation-delay: 0.15s; } .mini-bar:nth-child(3) { animation-delay: 0.3s; }
        @keyframes miniBounce { 0% { height: 4px; opacity: 0.5; } 100% { height: 16px; opacity: 1; } }

        /* ИНФО */
        .info-section { display: none; flex-direction: column; gap: 10px; animation: fadeUp 0.6s ease both; }
        .info-section.visible { display: flex; }
        .info-card {
            background: rgba(255,255,255,0.03); backdrop-filter: blur(25px);
            border: 1px solid rgba(255,255,255,0.06); border-radius: 20px;
            padding: 18px; box-shadow: 0 8px 32px rgba(0,0,0,0.4);
            transition: transform 0.3s ease;
        }
        .info-card:active { transform: scale(0.98); }
        .info-name { font-size: 1.1rem; font-weight: 700; margin-bottom: 4px; color: #e8e8f5; }
        .info-real { font-size: 0.75rem; color: rgba(255,255,255,0.4); margin-bottom: 10px; }
        .info-bio { font-size: 0.8rem; color: rgba(255,255,255,0.5); line-height: 1.7; }

        /* ФУТЕР */
        .footer {
            text-align: center; font-size: 0.6rem; color: rgba(255,255,255,0.25);
            letter-spacing: 1.5px; line-height: 2; padding-bottom: 8px; margin-top: 4px;
            animation: fadeUp 0.8s ease 0.3s both;
        }
        .footer a { color: rgba(255,255,255,0.4); text-decoration: none; font-weight: 500; transition: color 0.3s; }

        @media (max-width: 480px) {
            body { padding: 10px; }
            .container { gap: 10px; }
            .glass-card { padding: 18px; border-radius: 22px; }
            .cover-art { border-radius: 16px; margin-bottom: 18px; }
            .controls { gap: 24px; }
            .ctrl-btn { width: 38px; height: 38px; font-size: 0.9rem; }
            .play-btn { width: 54px; height: 54px; font-size: 1.2rem; }
            .playlist-section { max-height: 200px; padding: 12px 10px; }
            .logo-mark { width: 42px; height: 42px; font-size: 20px; }
            .logo-text { font-size: 1.3rem; }
            .vol-slider { width: 50px; }
        }
        @media (max-width: 360px) {
            body { padding: 6px; }
            .glass-card { padding: 14px; }
            .playlist-section { max-height: 160px; }
        }
    </style>
</head>
<body>
    <div class="bg-orb bg-orb-1"></div>
    <div class="bg-orb bg-orb-2"></div>
    <div class="bg-orb bg-orb-3"></div>
    <div class="bg-grid"></div>

    <div class="container">
        <header class="header">
            <div class="logo">
                <div class="logo-mark">MM</div>
                <span class="logo-text">MM MUSIC</span>
            </div>
            <div class="nav-tabs">
                <button class="nav-tab active" data-tab="player">🎧 Плеер</button>
                <button class="nav-tab" data-tab="info">👤 Исполнители</button>
            </div>
        </header>

        <div id="tab-player">
            <div class="glass-card player-card" id="playerCard">
                <div class="cover-art">
                    <img id="mainCover" src="" alt="Cover">
                    <div class="eq">
                        <div class="eq-bar"></div><div class="eq-bar"></div><div class="eq-bar"></div>
                        <div class="eq-bar"></div><div class="eq-bar"></div><div class="eq-bar"></div>
                        <div class="eq-bar"></div><div class="eq-bar"></div><div class="eq-bar"></div>
                        <div class="eq-bar"></div>
                    </div>
                </div>
                <div class="track-info">
                    <div class="track-title" id="trackTitle">Загрузка...</div>
                    <div class="track-artist" id="trackArtist">—</div>
                </div>
                <div class="progress-wrap">
                    <div class="progress-hit" id="progressHit">
                        <div class="progress-bg"><div class="progress-fill" id="progressFill"><div class="progress-thumb"></div></div></div>
                    </div>
                    <div class="time-row"><span id="curTime">0:00</span><span id="durTime">0:00</span></div>
                </div>
                <div class="controls">
                    <button class="ctrl-btn" id="prevBtn">⏮</button>
                    <button class="ctrl-btn play-btn" id="playBtn">▶</button>
                    <button class="ctrl-btn" id="nextBtn">⏭</button>
                </div>
                <div class="extra-row">
                    <button class="chip" id="speedDown">− <span class="speed-val" id="speedVal">1×</span></button>
                    <button class="chip" id="speedUp">+</button>
                    <div class="vol-wrap">
                        <span class="vol-icon" id="volIcon">🔊</span>
                        <input type="range" class="vol-slider" id="volSlider" min="0" max="1" step="0.05" value="1">
                    </div>
                </div>
            </div>
            <div class="playlist-section">
                <div class="playlist-hdr"><span>🎶 Плейлист</span><span id="trackCount">4 трека</span></div>
                <div id="playlistItems"></div>
            </div>
        </div>

        <div id="tab-info" class="info-section"></div>

        <footer class="footer">
            <span>© 2025 MM MUSIC</span><br>
            <span>Создатель: <b>Панченко Матвей</b></span><br>
            <span>Связь: <a href="mailto:mimarc898@gmail.com">mimarc898@gmail.com</a></span>
        </footer>
    </div>

    <audio id="audio" preload="metadata" playsinline></audio>

    <script>
        const audio = document.getElementById('audio');
        const playBtn = document.getElementById('playBtn');
        const prevBtn = document.getElementById('prevBtn');
        const nextBtn = document.getElementById('nextBtn');
        const speedUp = document.getElementById('speedUp');
        const speedDown = document.getElementById('speedDown');
        const speedVal = document.getElementById('speedVal');
        const volSlider = document.getElementById('volSlider');
        const volIcon = document.getElementById('volIcon');
        const progressHit = document.getElementById('progressHit');
        const progressFill = document.getElementById('progressFill');
        const curTimeEl = document.getElementById('curTime');
        const durTimeEl = document.getElementById('durTime');
        const trackTitleEl = document.getElementById('trackTitle');
        const trackArtistEl = document.getElementById('trackArtist');
        const mainCover = document.getElementById('mainCover');
        const playerCard = document.getElementById('playerCard');
        const playlistContainer = document.getElementById('playlistItems');
        const trackCount = document.getElementById('trackCount');
        const tabPlayer = document.getElementById('tab-player');
        const tabInfo = document.getElementById('tab-info');
        const navTabs = document.querySelectorAll('.nav-tab');

        const playlist = [
            { title: "Madam", artist: "Kai Angel", src: "kai-angel-madam (1).mp3", cover: "963f60f2abc47d27718cc60d595b8a75.1000x1000x1.png" },
            { title: "Narcotic", artist: "9mice", src: "9mice - NARCOTIC.mp3", cover: "https://images.genius.com/8a3941ac98ea7f2fa3f23a6edc63639f.1000x1000x1.png" },
            { title: "Million", artist: "ARLEKIN 40 000", src: "ARLEKIN_40_000_-_Million_(SkySound.cc).mp3", cover: "https://images.genius.com/ed421c38e05031b778e0a702a366267c.1000x1000x1.png" },
            { title: "GLAMOUR BANDIT", artist: "ARLEKIN 40 000, DATA404", src: "ARLEKIN 40 000, DATA404 - GLAMOUR BANDIT [muzce.com].mp3", cover: "https://i1.sndcdn.com/artworks-N6hzZm7rEDQiP2k1-KKlUnQ-t500x500.jpg" }
        ];

        const artistInfo = {
            "Kai Angel": {
                real: "Ицков Дмитрий Олегович",
                born: "4 февраля 1997 г., Брянск, Россия",
                bio: "Российский рэп-исполнитель, продюсер, звукорежиссёр и участник творческого дуэта VIPERR. Ранее выпускал музыку под псевдонимом zavet. Получил известность благодаря уникальному самобытному звучанию, экспериментам с ломаной ритмикой и нестандартному подходу к созданию инструменталов. Его стиль сочетает элементы андеграунд-рэпа, глитч-эффектов и авангардного продакшена."
            },
            "9mice": {
                real: "Дмитриев Сергей Игоревич",
                born: "27 августа 2000 г., Владивосток, Россия",
                bio: "Российский исполнитель, продюсер, креативный директор и участник дуэта VIPERR. Начал музыкальный путь во Владивостоке, позже переехал в Москву. Известен агрессивной подачей, мрачными текстами и экспериментальным продакшеном. Совместно с Kai Angel сформировал одно из самых заметных андеграунд-объединений VIPERR, выпустив множество резонансных треков."
            },
            "ARLEKIN 40 000": {
                real: "Смирнов Данил",
                born: "29 марта 2004 г., Краснокаменск, Забайкальский край, Россия",
                bio: "Российский трэп-исполнитель, участник объединения ARLEKIN MUSIC. Первую известность получил благодаря релизам на платформе SoundCloud, где его энергичный стиль и агрессивная подача привлекли внимание андеграунд-сообщества. Экспериментирует с жанрами трэп, гиперпоп и электронной музыкой."
            },
            "DATA404": {
                real: "Демидович Антон",
                born: "23 марта 1999 г., Мельбурн, Австралия (проживает в Варшаве, Польша)",
                bio: "Европейский хип-хоп исполнитель русского происхождения. Родился в Мельбурне, в настоящее время проживает и творит в Варшаве. Является участником объединения ARLEKIN MUSIC. Его музыка сочетает западное звучание с русскоязычным рэпом, создавая уникальный кросс-культурный стиль."
            }
        };

        let currentIndex = 0, speed = 1;

        function fmt(t) { if (isNaN(t)||t===Infinity) return "0:00"; const m=Math.floor(t/60), s=Math.floor(t%60); return m+":"+(s<10?"0"+s:s); }
        function updateSpeed() { audio.playbackRate = speed; speedVal.textContent = speed.toFixed(2).replace(/0+$/,'').replace(/\.$/,'')+'×'; }
        speedUp.addEventListener('click', ()=>{ if(speed<2){ speed=Math.min(2, Math.round((speed+0.25)*100)/100); updateSpeed(); } });
        speedDown.addEventListener('click', ()=>{ if(speed>0.5){ speed=Math.max(0.5, Math.round((speed-0.25)*100)/100); updateSpeed(); } });

        function volIconUpdate() { const v=audio.volume; volIcon.textContent = v===0?'🔇':v<0.3?'🔈':v<0.7?'🔉':'🔊'; }
        volSlider.addEventListener('input', ()=>{ audio.volume=volSlider.value; volIconUpdate(); });
        volIcon.addEventListener('click', ()=>{ const v=audio.volume>0?0:1; audio.volume=v; volSlider.value=v; volIconUpdate(); });

        function loadTrack(i) {
            currentIndex = i; const t = playlist[i];
            trackTitleEl.textContent = t.title; trackArtistEl.textContent = t.artist;
            mainCover.style.opacity='0'; setTimeout(()=>{ mainCover.src=t.cover; mainCover.style.opacity='1'; },200);
            curTimeEl.textContent='0:00'; durTimeEl.textContent='0:00'; progressFill.style.width='0%';
            audio.src=t.src; audio.playbackRate=speed; audio.load(); renderPlaylist();
        }

        function togglePlay() {
            if(!audio.src||audio.src===window.location.href) loadTrack(currentIndex);
            audio.paused ? audio.play() : audio.pause();
        }

        function next() { currentIndex=(currentIndex+1)%playlist.length; loadTrack(currentIndex); audio.play(); }
        function prev() { if(audio.currentTime>3){audio.currentTime=0;return;} currentIndex=(currentIndex-1+playlist.length)%playlist.length; loadTrack(currentIndex); audio.play(); }

        audio.addEventListener('play', ()=>{ playBtn.textContent='⏸'; playerCard.classList.add('playing'); });
        audio.addEventListener('pause', ()=>{ playBtn.textContent='▶'; playerCard.classList.remove('playing'); });
        audio.addEventListener('timeupdate', ()=>{ if(audio.duration){ progressFill.style.width=(audio.currentTime/audio.duration)*100+'%'; curTimeEl.textContent=fmt(audio.currentTime); } });
        audio.addEventListener('loadedmetadata', ()=>{ durTimeEl.textContent=fmt(audio.duration); });
        audio.addEventListener('ended', ()=>{ if(currentIndex<playlist.length-1) next(); else { audio.currentTime=0; progressFill.style.width='0%'; playBtn.textContent='▶'; playerCard.classList.remove('playing'); } });
        audio.addEventListener('error', ()=>{ trackTitleEl.textContent='⚠️ Ошибка'; playBtn.textContent='▶'; playerCard.classList.remove('playing'); });

        function seek(e) {
            if(!audio.duration) return;
            const r=progressHit.getBoundingClientRect(), x=Math.max(0,Math.min((e.touches?e.touches[0].clientX:e.clientX)-r.left,r.width));
            audio.currentTime=(x/r.width)*audio.duration;
        }
        progressHit.addEventListener('click',seek); progressHit.addEventListener('touchstart',seek); progressHit.addEventListener('touchmove',e=>{e.preventDefault();seek(e);});

        playBtn.addEventListener('click',togglePlay); nextBtn.addEventListener('click',next); prevBtn.addEventListener('click',prev);

        document.addEventListener('keydown',e=>{
            if(e.target.tagName==='INPUT'||e.target.tagName==='TEXTAREA') return;
            switch(e.code){
                case 'Space': e.preventDefault(); togglePlay(); break;
                case 'ArrowRight': e.preventDefault(); next(); break;
                case 'ArrowLeft': e.preventDefault(); prev(); break;
                case 'ArrowUp': e.preventDefault(); speedUp.click(); break;
                case 'ArrowDown': e.preventDefault(); speedDown.click(); break;
                case 'KeyM': e.preventDefault(); volIcon.click(); break;
            }
        });

        function renderPlaylist() {
            playlistContainer.innerHTML='';
            playlist.forEach((t,i)=>{
                const d=document.createElement('div'); d.className='track-item'+(i===currentIndex?' active':'');
                d.innerHTML=`<div class="track-thumb"><img src="${t.cover}" alt="${t.title}" loading="lazy"></div><div class="track-meta"><div class="track-name">${t.title}</div><div class="track-art">${t.artist}</div></div>${i===currentIndex?'<div class="mini-bars"><div class="mini-bar"></div><div class="mini-bar"></div><div class="mini-bar"></div></div>':''}`;
                d.addEventListener('click',()=>{ if(i!==currentIndex){loadTrack(i);audio.play();}else togglePlay(); });
                playlistContainer.appendChild(d);
            });
            trackCount.textContent = playlist.length+' трека';
        }

        function buildInfoTab() {
            const seen = new Set();
            const artists = [];
            playlist.forEach(t => {
                const name = t.artist.split(',')[0].trim();
                if (!seen.has(name)) { seen.add(name); artists.push(name); }
            });
            if (!seen.has('DATA404')) artists.push('DATA404');

            tabInfo.innerHTML = '';
            artists.forEach(name => {
                const data = artistInfo[name];
                if (!data) return;
                const card = document.createElement('div');
                card.className = 'info-card';
                card.innerHTML = `<div class="info-name">${name}</div><div class="info-real">${data.real} · ${data.born}</div><div class="info-bio">${data.bio}</div>`;
                tabInfo.appendChild(card);
            });
        }

        navTabs.forEach(tab => {
            tab.addEventListener('click', () => {
                navTabs.forEach(t => t.classList.remove('active'));
                tab.classList.add('active');
                const target = tab.dataset.tab;
                if (target === 'player') { tabPlayer.style.display = ''; tabInfo.classList.remove('visible'); }
                else { tabPlayer.style.display = 'none'; tabInfo.classList.add('visible'); }
            });
        });

        buildInfoTab();
        loadTrack(0);
        renderPlaylist();
        volIconUpdate();
        audio.volume=1; volSlider.value=1;
    </script>
</body>
</html>
