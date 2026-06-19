<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biodata - Raisa Nabilah Zulfa</title>
    <style>
        :root {
            --deep-space: #0a0a1a;
            --star-glow: #ffe9a6;
            --nebula-pink: #ff6b9d;
            --nebula-purple: #7b4fa0;
            --nebula-blue: #4a90d9;
            --card-bg: rgba(20, 20, 50, 0.85);
            --text-light: #e8e8f0;
            --gold-accent: #f0c060;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: var(--deep-space);
            font-family: 'Segoe UI', 'Poppins', Tahoma, Geneva, Verdana, sans-serif;
            overflow-x: hidden;
            position: relative;
            padding: 20px;
        }

        /* ============ STARFIELD BACKGROUND ============ */
        .starfield {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        .star {
            position: absolute;
            background: white;
            border-radius: 50%;
            animation: twinkle var(--duration) ease-in-out infinite;
            animation-delay: var(--delay);
        }

        @keyframes twinkle {
            0%,
            100% {
                opacity: 0.3;
                transform: scale(1);
            }
            50% {
                opacity: 1;
                transform: scale(1.8);
            }
        }

        /* ============ SHOOTING STAR ============ */
        .shooting-star {
            position: fixed;
            width: 2px;
            height: 80px;
            background: linear-gradient(to bottom, rgba(255, 255, 255, 0.9), rgba(255, 255, 255, 0));
            border-radius: 50%;
            animation: shoot 4s linear infinite;
            opacity: 0;
            z-index: 1;
            pointer-events: none;
        }
        .shooting-star:nth-child(1) {
            top: 10%;
            left: 70%;
            animation-delay: 0s;
        }
        .shooting-star:nth-child(2) {
            top: 25%;
            left: 80%;
            animation-delay: 2.5s;
            animation-duration: 3.5s;
        }

        @keyframes shoot {
            0% {
                opacity: 0;
                transform: translate(0, 0) rotate(-25deg);
            }
            5% {
                opacity: 1;
            }
            15% {
                opacity: 1;
                transform: translate(-300px, 250px) rotate(-25deg);
            }
            16% {
                opacity: 0;
                transform: translate(-320px, 260px) rotate(-25deg);
            }
            100% {
                opacity: 0;
                transform: translate(-320px, 260px) rotate(-25deg);
            }
        }

        /* ============ NEBULA GLOW BACKGROUND ============ */
        .nebula {
            position: fixed;
            border-radius: 50%;
            filter: blur(120px);
            opacity: 0.25;
            pointer-events: none;
            z-index: 0;
            animation: nebulaPulse 8s ease-in-out infinite;
        }
        .nebula-1 {
            width: 400px;
            height: 400px;
            background: var(--nebula-purple);
            top: -10%;
            left: -15%;
            animation-delay: 0s;
        }
        .nebula-2 {
            width: 350px;
            height: 350px;
            background: var(--nebula-blue);
            bottom: -15%;
            right: -10%;
            animation-delay: 3s;
        }
        .nebula-3 {
            width: 250px;
            height: 250px;
            background: var(--nebula-pink);
            top: 50%;
            left: 60%;
            animation-delay: 5s;
        }

        @keyframes nebulaPulse {
            0%,
            100% {
                opacity: 0.2;
                transform: scale(1);
            }
            50% {
                opacity: 0.35;
                transform: scale(1.15);
            }
        }

        /* ============ MAIN CARD ============ */
        .main-container {
            position: relative;
            z-index: 10;
            width: 100%;
            max-width: 520px;
        }

        .card {
            background: var(--card-bg);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1.5px solid rgba(255, 255, 255, 0.18);
            border-radius: 28px;
            padding: 40px 32px 32px;
            box-shadow:
                0 20px 60px rgba(0, 0, 0, 0.5),
                0 0 80px rgba(120, 80, 200, 0.2),
                inset 0 1px 0 rgba(255, 255, 255, 0.05);
            text-align: center;
            position: relative;
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card:hover {
            transform: translateY(-4px);
            box-shadow:
                0 28px 70px rgba(0, 0, 0, 0.55),
                0 0 100px rgba(120, 80, 200, 0.3),
                inset 0 1px 0 rgba(255, 255, 255, 0.08);
        }

        /* Top accent ring */
        .card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 60%;
            height: 3px;
            background: linear-gradient(90deg,
                    transparent,
                    var(--nebula-pink),
                    var(--gold-accent),
                    var(--nebula-blue),
                    transparent);
            border-radius: 0 0 4px 4px;
        }

        /* ============ ASTRONAUT AVATAR ============ */
        .avatar-container {
            position: relative;
            width: 130px;
            height: 130px;
            margin: 0 auto 20px;
        }

        .avatar-ring {
            position: absolute;
            inset: -8px;
            border-radius: 50%;
            background: conic-gradient(var(--nebula-pink),
                    var(--nebula-purple),
                    var(--nebula-blue),
                    var(--gold-accent),
                    var(--nebula-pink));
            animation: ringSpin 6s linear infinite;
            mask: radial-gradient(circle,
                    transparent 58%,
                    black 60%);
            -webkit-mask: radial-gradient(circle,
                    transparent 58%,
                    black 60%);
        }

        @keyframes ringSpin {
            from {
                transform: rotate(0deg);
            }
            to {
                transform: rotate(360deg);
            }
        }

        .avatar {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            background: linear-gradient(135deg, #1a1a3a, #0d0d25);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 60px;
            position: relative;
            z-index: 1;
            border: 3px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 8px 30px rgba(0, 0, 0, 0.4);
            overflow: hidden;
        }

        .avatar .astronaut-emoji {
            animation: float 3s ease-in-out infinite;
            filter: drop-shadow(0 4px 8px rgba(255, 200, 100, 0.4));
        }

        @keyframes float {
            0%,
            100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-8px);
            }
        }

        /* ============ NAME ============ */
        .name {
            font-size: 2rem;
            font-weight: 700;
            color: white;
            margin-bottom: 4px;
            letter-spacing: 1px;
            background: linear-gradient(135deg, #ffffff, #c9d6ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .label-badge {
            display: inline-block;
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            color: var(--gold-accent);
            background: rgba(240, 192, 96, 0.12);
            padding: 4px 14px;
            border-radius: 20px;
            margin-bottom: 16px;
            border: 1px solid rgba(240, 192, 96, 0.25);
        }

        /* ============ INFO ROWS ============ */
        .info-list {
            text-align: left;
            margin: 0 auto 8px;
            max-width: 380px;
        }

        .info-row {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 16px;
            margin-bottom: 6px;
            border-radius: 14px;
            background: rgba(255, 255, 255, 0.03);
            transition: background 0.25s ease;
            border: 1px solid transparent;
        }
        .info-row:hover {
            background: rgba(255, 255, 255, 0.07);
            border-color: rgba(255, 255, 255, 0.1);
        }

        .info-icon {
            flex-shrink: 0;
            width: 40px;
            height: 40px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
        }
        .icon-birth {
            background: rgba(255, 107, 157, 0.2);
        }
        .icon-hobby {
            background: rgba(74, 144, 217, 0.2);
        }
        .icon-dream {
            background: rgba(240, 192, 96, 0.2);
        }

        .info-label {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #8888aa;
        }
        .info-value {
            font-size: 0.95rem;
            color: var(--text-light);
            font-weight: 500;
            line-height: 1.4;
        }

        /* ============ MOTIVATION QUOTE ============ */
        .quote-box {
            margin: 18px auto;
            padding: 18px 20px;
            background: rgba(255, 255, 255, 0.04);
            border-left: 3px solid var(--nebula-pink);
            border-radius: 0 14px 14px 0;
            max-width: 380px;
            text-align: left;
            position: relative;
        }
        .quote-icon {
            position: absolute;
            top: -10px;
            left: 10px;
            font-size: 2rem;
            opacity: 0.3;
            color: var(--nebula-pink);
        }
        .quote-text {
            font-style: italic;
            color: #d0d0e0;
            font-size: 0.95rem;
            line-height: 1.5;
            padding-left: 6px;
        }
        .quote-label {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #9999bb;
            margin-bottom: 2px;
            padding-left: 6px;
        }

        /* ============ PROJECT BUTTON ============ */
        .btn-project {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            margin-top: 20px;
            padding: 14px 28px;
            font-size: 1rem;
            font-weight: 600;
            color: #fff;
            text-decoration: none;
            background: linear-gradient(135deg, var(--nebula-purple), var(--nebula-pink));
            border: none;
            border-radius: 50px;
            cursor: pointer;
            letter-spacing: 1px;
            position: relative;
            overflow: hidden;
            transition: all 0.35s ease;
            box-shadow: 0 8px 25px rgba(255, 107, 157, 0.35);
            font-family: inherit;
        }

        .btn-project:hover {
            transform: translateY(-2px);
            box-shadow: 0 14px 35px rgba(255, 107, 157, 0.5);
            background: linear-gradient(135deg, #8b5fc0, #ff7dab);
        }
        .btn-project:active {
            transform: scale(0.96);
            transition: transform 0.1s ease;
        }

        /* Button shimmer */
        .btn-project::after {
            content: '';
            position: absolute;
            top: -50%;
            left: -60%;
            width: 50%;
            height: 200%;
            background: rgba(255, 255, 255, 0.15);
            transform: rotate(25deg);
            transition: left 0.6s ease;
        }
        .btn-project:hover::after {
            left: 120%;
        }

        .btn-icon {
            font-size: 1.3rem;
            animation: bounceRocket 2s ease-in-out infinite;
        }
        @keyframes bounceRocket {
            0%,
            100% {
                transform: translateY(0) rotate(0deg);
            }
            30% {
                transform: translateY(-6px) rotate(-5deg);
            }
            60% {
                transform: translateY(0) rotate(0deg);
            }
        }

        /* ============ ORBITING DOTS (decorative) ============ */
        .orbit-dot {
            position: absolute;
            width: 6px;
            height: 6px;
            border-radius: 50%;
            background: var(--gold-accent);
            box-shadow: 0 0 8px var(--gold-accent);
            animation: orbitFloat 5s ease-in-out infinite;
            pointer-events: none;
        }
        .orbit-dot:nth-child(1) {
            top: 25px;
            right: 40px;
            animation-delay: 0s;
        }
        .orbit-dot:nth-child(2) {
            bottom: 60px;
            left: 35px;
            animation-delay: 2s;
            background: var(--nebula-blue);
            box-shadow: 0 0 8px var(--nebula-blue);
        }
        @keyframes orbitFloat {
            0%,
            100% {
                transform: translate(0, 0);
                opacity: 0.6;
            }
            50% {
                transform: translate(15px, -20px);
                opacity: 1;
            }
        }

        /* ============ AGE TAG ============ */
        .age-tag {
            display: inline-block;
            font-size: 0.75rem;
            background: rgba(255, 107, 157, 0.2);
            color: #ffb3cc;
            padding: 3px 10px;
            border-radius: 12px;
            margin-left: 6px;
            font-weight: 500;
        }

        /* ============ RESPONSIVE ============ */
        @media (max-width: 500px) {
            .card {
                padding: 28px 16px 24px;
                border-radius: 22px;
            }
            .name {
                font-size: 1.5rem;
            }
            .info-row {
                padding: 10px 12px;
                gap: 8px;
            }
            .info-icon {
                width: 34px;
                height: 34px;
                font-size: 17px;
                border-radius: 10px;
            }
            .info-value {
                font-size: 0.85rem;
            }
            .avatar-container {
                width: 100px;
                height: 100px;
            }
            .avatar {
                width: 100px;
                height: 100px;
                font-size: 46px;
            }
            .btn-project {
                padding: 12px 22px;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>

    <!-- ============ BACKGROUND: STARFIELD ============ -->
    <div class="starfield" id="starfield"></div>

    <!-- Shooting stars -->
    <div class="shooting-star"></div>
    <div class="shooting-star"></div>

    <!-- Nebula glows -->
    <div class="nebula nebula-1"></div>
    <div class="nebula nebula-2"></div>
    <div class="nebula nebula-3"></div>

    <!-- ============ MAIN BIODATA CARD ============ -->
    <div class="main-container">
        <div class="card">
            <!-- Decorative orbit dots -->
            <div class="orbit-dot"></div>
            <div class="orbit-dot"></div>

            <!-- Avatar -->
            <div class="avatar-container">
                <div class="avatar-ring"></div>
                <div class="avatar">
                    <span class="astronaut-emoji">👩‍🚀</span>
                </div>
            </div>

            <!-- Name -->
            <h1 class="name">Raisa Nabilah Zulfa</h1>
            <span class="label-badge">✦ Biodata ✦</span>

            <!-- Info Rows -->
            <div class="info-list">
                <!-- Tanggal Lahir -->
                <div class="info-row">
                    <div class="info-icon icon-birth">🎂</div>
                    <div>
                        <div class="info-label">Tanggal Lahir</div>
                        <div class="info-value">
                            20 Mei 2013
                            <span class="age-tag">
                                <span id="ageDisplay"></span> tahun
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Hobi -->
                <div class="info-row">
                    <div class="info-icon icon-hobby">🎨</div>
                    <div>
                        <div class="info-label">Hobi</div>
                        <div class="info-value">Membaca Manhwa & Menggambar</div>
                    </div>
                </div>

                <!-- Cita-cita -->
                <div class="info-row">
                    <div class="info-icon icon-dream">🚀</div>
                    <div>
                        <div class="info-label">Cita-cita</div>
                        <div class="info-value">Astronot 👩‍🚀✨</div>
                    </div>
                </div>
            </div>

            <!-- Motivasi Quote -->
            <div class="quote-box">
                <span class="quote-icon">💬</span>
                <div class="quote-label">Motivasi</div>
                <p class="quote-text">"Motivasi tanpa aksi hanyalah halusinasi."</p>
            </div>

            <!-- Project Button -->
            <a href="https://raisanaz.github.io/Prison-escape-obby/"
            class="btn-project"
            target="_blank"
            rel="noopener noreferrer"
            title="Mainkan Prison Escape Obby">
            <span class="btn-icon">🕹️</span>
            Projek: Prison Escape Obby
        </a>
    </div>
</div>

<!-- ============ SCRIPTS ============ -->
<script>
    // --- Generate random stars ---
    (function generateStars() {
        const starfield = document.getElementById('starfield');
        const starCount = 150;
        let html = '';
        for (let i = 0; i < starCount; i++) {
            const size = Math.random() * 2.5 + 0.8;
            const x = Math.random() * 100;
            const y = Math.random() * 100;
            const duration = Math.random() * 3 + 2;
            const delay = Math.random() * 5;
            html +=
                `<div class="star" style="width:${size}px; height:${size}px; left:${x}%; top:${y}%; --duration:${duration}s; --delay:${delay}s;"></div>`;
        }
        starfield.innerHTML = html;
    })();

    // --- Calculate age dynamically ---
    (function calculateAge() {
        const birthDate = new Date(2013, 4, 20); // May 20, 2013 (month is 0-indexed)
        const today = new Date();
        let age = today.getFullYear() - birthDate.getFullYear();
        const monthDiff = today.getMonth() - birthDate.getMonth();
        const dayDiff = today.getDate() - birthDate.getDate();

        // Adjust if birthday hasn't occurred yet this year
        if (monthDiff < 0 || (monthDiff === 0 && dayDiff < 0)) {
            age--;
        }
        document.getElementById('ageDisplay').textContent = age;
    })();

    // --- Console welcome message ---
    console.log('%c🚀 Hallo Raisa Nabilah Zulfa! %cSemangat menggapai bintang! ✨',
        'font-size:1.2em; font-weight:bold; color:#f0c060;',
        'font-size:1em; color:#ff6b9d;');
    console.log('%c"Motivasi tanpa aksi hanyalah halusinasi." 💪', 'font-style:italic; color:#c9d6ff;');
</script>
</body>
</html>
