# Merterdembebis
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mert Erdem Grany Terbiyecisi</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: #0b0204;
            color: #ffffff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            position: relative;
        }

        .music-btn {
            position: absolute;
            top: 20px;
            left: 20px;
            z-index: 9999;
            background: linear-gradient(45deg, #ff416c, #8a2387);
            border: none;
            color: white;
            padding: 12px 24px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(255, 65, 108, 0.4);
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
            pointer-events: auto;
        }

        .music-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 20px rgba(255, 65, 108, 0.6);
        }

        #video {
            display: none;
        }

        .container {
            text-align: center;
            z-index: 10;
            background: rgba(15, 5, 10, 0.4);
            padding: 40px 60px;
            border-radius: 20px;
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 65, 108, 0.3);
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.7);
            animation: pulse 2.5s infinite alternate;
            max-width: 90%;
        }

        h1 {
            font-size: 3.5rem;
            background: linear-gradient(45deg, #ff416c, #ff4b2b);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 0 25px rgba(255, 65, 108, 0.6);
            margin-bottom: 5px;
        }

        .subtitle {
            font-size: 1.4rem;
            color: #ddd;
            letter-spacing: 1px;
            margin-bottom: 20px;
            text-transform: uppercase;
            font-weight: 600;
        }

        .granny-quote {
            font-style: italic;
            color: #ff416c;
            font-size: 1.1rem;
            letter-spacing: 0.5px;
            text-shadow: 0 0 10px rgba(255, 65, 108, 0.4);
            border-top: 1px dashed rgba(255, 65, 108, 0.3);
            padding-top: 15px;
        }

        @keyframes pulse {
            0% { transform: scale(1); box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.7); }
            100% { transform: scale(1.02); box-shadow: 0 8px 40px 0 rgba(255, 65, 108, 0.2); }
        }

        .heart {
            position: absolute;
            font-size: 2rem;
            color: #ff416c;
            user-select: none;
            pointer-events: none;
            z-index: 1;
            animation: floatUp 4s linear forwards;
            opacity: 0;
        }

        @keyframes floatUp {
            0% { transform: translateY(100vh) translateX(0) scale(0); opacity: 0; }
            10% { opacity: 1; transform: translateY(90vh) translateX(var(--random-x)) scale(1); }
            90% { opacity: 0.8; }
            100% { transform: translateY(-10vh) translateX(calc(var(--random-x) * 2)) scale(0.5); opacity: 0; }
        }
    </style>
</head>
<body>

    <button class="music-btn" id="musicBtn" onclick="toggleMusic()">
        🎵 Medyayı Başlat
    </button>

    <!-- BURAYA KENDİ MÜZİK LİNKİNİZİ VEYA DOSYA ADINI YAZIN -->
    <audio id="bgMusic" loop preload="auto">
        <source src="sarki.mp3" type="audio/mpeg">
    </audio>

    <!-- BURAYA KENDİ VİDEO LİNKİNİZİ VEYA DOSYA ADINI YAZIN -->
    <video id="video" preload="auto" muted playsinline src="video.mp4"></video>

    <div class="container">
        <h1>Mert Erdem</h1>
        <div class="subtitle">Grany Terbiyecisi</div>
        <div class="granny-quote">"I see you... Do you want to play hide and seek?" 👵🔪</div>
    </div>

    <script>
        const music = document.getElementById('bgMusic');
        const video = document.getElementById('video');
        const btn = document.getElementById('musicBtn');

        function activeAudioContext() {
            try {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                if (AudioContext) {
                    const context = new AudioContext();
                    if (context.state === 'suspended') { context.resume().catch(() => {}); }
                }
            } catch(e) { }
        }

        function safePlay(element) {
            return new Promise((resolve) => {
                try {
                    const playPromise = element.play();
                    if (playPromise !== undefined) {
                        playPromise.then(() => resolve(true)).catch(() => resolve(false));
                    } else { resolve(true); }
                } catch (e) { resolve(false); }
            });
        }

        async function toggleMusic() {
            activeAudioContext();

            if (music.paused) {
                const musicResult = await safePlay(music);
                if (musicResult) {
                    btn.innerHTML = "⏸️ Medyayı Durdur";
                } else {
                    music.muted = true;
                    await safePlay(music);
                    btn.innerHTML = "⏸️ Medyayı Durdur (Sessiz)";
                }

                const videoResult = await safePlay(video);
                if (videoResult) {
                    setTimeout(() => {
                        try { if (!video.paused) { video.pause(); } } catch(e) {}
                    }, 200); // Tarayıcının tamamen ikna olması için bekleme süresi artırıldı
                }
            } else {
                try { music.pause(); } catch(e){}
                try { video.pause(); } catch(e){}
                btn.innerHTML = "🎵 Medyayı Başlat";
            }
        }

        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            const heartTypes = ['❤️', '💖', '💗', '💘', '💝', '🖤'];
            heart.innerText = heartTypes[Math.floor(Math.random() * heartTypes.length)];
            heart.style.left = Math.random() * 100 + "vw";
            const randomX = (Math.random() * 250 - 125) + "px";
            heart.style.setProperty('--random-x', randomX);
            const duration = Math.random() * 2 + 3; 
            const size = Math.random() * 1.5 + 1; 
            heart.style.animationDuration = duration + "s";
            heart.style.fontSize = size + "rem";
            document.body.appendChild(heart);
            setTimeout(() => { heart.remove(); }, duration * 1000);
        }

        setInterval(createHeart, 120);
    </script>
</body>
</html>
