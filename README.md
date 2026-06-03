<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>✨ Biodata Dinda Afita Sari | Semangat & Kreativitas ✨</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            background: linear-gradient(135deg, #fbc2c2 0%, #f7b5d5 40%, #ffe5b4 100%);
            font-family: 'Poppins', 'Segoe UI', system-ui, -apple-system, 'Quicksand', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 24px;
            position: relative;
        }

        /* bingkai dekoratif */
        .decor-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            background-image: radial-gradient(circle at 10% 20%, rgba(255,215,180,0.2) 2%, transparent 2.5%);
            background-size: 35px 35px;
        }

        /* kartu biodata utama */
        .biodata-card {
            position: relative;
            z-index: 10;
            max-width: 700px;
            width: 100%;
            background: rgba(255, 250, 240, 0.96);
            backdrop-filter: blur(3px);
            border-radius: 64px 48px 64px 48px;
            box-shadow: 0 30px 45px rgba(0, 0, 0, 0.25), 0 0 0 12px #fff9e8, 0 0 0 14px #f5a97f;
            overflow: hidden;
            transition: all 0.2s ease;
        }

        /* header foto & nama */
        .hero-section {
            background: linear-gradient(145deg, #ffd9b5, #ffc29e);
            padding: 32px 28px 28px 28px;
            text-align: center;
            border-bottom: 5px solid #ffaa77;
        }

        .avatar {
            background: #fceaea;
            width: 130px;
            height: 130px;
            margin: 0 auto 18px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 20px rgba(0,0,0,0.2), inset 0 0 0 4px white;
            background: linear-gradient(145deg, #ffe0b5, #ffcd94);
        }

        .avatar span {
            font-size: 75px;
            filter: drop-shadow(2px 4px 6px rgba(0,0,0,0.2));
        }

        h1 {
            font-size: 2.4rem;
            font-weight: 800;
            color: #744a2c;
            letter-spacing: 1px;
            word-break: break-word;
            text-shadow: 2px 2px 0 #ffe3b0;
        }

        .badge-age {
            display: inline-block;
            background: #fa8e5c;
            color: white;
            font-weight: bold;
            padding: 6px 18px;
            border-radius: 50px;
            margin-top: 12px;
            font-size: 1rem;
            box-shadow: inset 0 -1px 0 #b4532a, 0 4px 8px rgba(0,0,0,0.1);
        }

        /* konten detail */
        .detail-info {
            padding: 28px 32px 22px;
            background: #fffef7;
        }

        .info-row {
            display: flex;
            align-items: baseline;
            gap: 16px;
            flex-wrap: wrap;
            margin-bottom: 22px;
            border-bottom: 2px dashed #ffd8b0;
            padding-bottom: 12px;
        }

        .info-icon {
            font-size: 1.9rem;
            min-width: 48px;
            text-align: center;
        }

        .info-label {
            font-weight: 700;
            font-size: 1.05rem;
            width: 110px;
            color: #aa6f42;
            letter-spacing: 1px;
        }

        .info-value {
            font-weight: 600;
            font-size: 1.2rem;
            color: #2f2a24;
            background: #fff3e6;
            padding: 6px 15px;
            border-radius: 40px;
            flex: 1;
            word-break: break-word;
            box-shadow: inset 0 1px 3px #0001, 0 1px 0 white;
        }

        /* kotak motivasi spesial */
        .motivation-box {
            background: #ffefdb;
            border-radius: 36px;
            padding: 22px 24px;
            margin: 8px 0 20px 0;
            text-align: center;
            border-left: 12px solid #f99c5a;
            box-shadow: 0 8px 12px rgba(0,0,0,0.05);
        }

        .motivation-title {
            font-size: 1.3rem;
            font-weight: 800;
            color: #a1532a;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 14px;
        }

        .quote-text {
            font-size: 1.4rem;
            font-weight: 600;
            font-style: italic;
            color: #2c4b2f;
            background: #ffffffb3;
            padding: 15px 18px;
            border-radius: 48px;
            display: inline-block;
            width: 100%;
            box-shadow: inset 0 0 0 2px #ffeecc, 0 5px 12px rgba(0,0,0,0.1);
        }

        /* tombol link proyek */
        .project-link-area {
            text-align: center;
            margin: 16px 0 20px;
        }

        .btn-project {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 14px;
            background: linear-gradient(95deg, #ff8a5c, #ff6f3c);
            border: none;
            padding: 14px 32px;
            font-size: 1.25rem;
            font-weight: bold;
            font-family: inherit;
            color: white;
            border-radius: 60px;
            cursor: pointer;
            transition: 0.2s;
            text-decoration: none;
            box-shadow: 0 12px 20px rgba(221, 93, 32, 0.4);
            letter-spacing: 1px;
            backdrop-filter: blur(2px);
        }

        .btn-project:hover {
            transform: translateY(-4px);
            background: linear-gradient(95deg, #ff7a48, #ff5a28);
            box-shadow: 0 20px 25px rgba(200, 70, 20, 0.5);
        }

        .btn-project:active {
            transform: translateY(2px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.2);
        }

        .btn-project span {
            font-size: 1.8rem;
        }

        /* footer kecil */
        .footer-note {
            text-align: center;
            font-size: 0.7rem;
            color: #b6896b;
            border-top: 1px solid #ffe0c0;
            padding: 16px 20px;
            background: #fff3e8;
            border-radius: 0 0 48px 48px;
        }

        /* animasi sentuhan */
        @keyframes gentle-bounce {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-5px); }
            100% { transform: translateY(0px); }
        }

        .btn-project:hover span:first-child {
            animation: gentle-bounce 0.4s ease;
        }

        /* responsive */
        @media (max-width: 550px) {
            .biodata-card {
                border-radius: 40px 32px 40px 32px;
            }
            h1 { font-size: 1.8rem; }
            .info-label { width: 80px; font-size: 0.9rem; }
            .info-value { font-size: 0.95rem; }
            .quote-text { font-size: 1.1rem; }
            .btn-project { padding: 10px 24px; font-size: 1rem; }
            .avatar { width: 100px; height: 100px; }
            .avatar span { font-size: 55px; }
        }
    </style>
</head>
<body>
<div class="decor-bg"></div>

<div class="biodata-card">
    <div class="hero-section">
        <div class="avatar">
            <span>💇‍♀️✨</span>
        </div>
        <h1>Dinda Afita Sari</h1>
        <div class="badge-age">
            🎂 16 tahun | Pelajar Berkreasi
        </div>
    </div>

    <div class="detail-info">
        <div class="info-row">
            <div class="info-icon">🏫</div>
            <div class="info-label">Asal Sekolah</div>
            <div class="info-value">SMAN 15 Jakarta</div>
        </div>
        <div class="info-row">
            <div class="info-icon">🌟</div>
            <div class="info-label">Motivasi Hidup</div>
            <div class="info-value">"Gagal bukan berarti selesai, dalam prosesnya!"</div>
        </div>
        
        <!-- kotak motivasi ekstra penuh semangat -->
        <div class="motivation-box">
            <div class="motivation-title">
                <span>💪🔥</span>   PESAN SPESIAL   <span>🎯✨</span>
            </div>
            <div class="quote-text">
                ❝ Gagal bukan berarti selesai dalam prosesnya ❞ <br>
                <span style="font-size:0.9rem; display:block; margin-top:8px;">— Dinda terus berkarya & belajar —</span>
            </div>
        </div>

        <!-- TOMBOL LINK PROYEK SALON-SALONAN (mengarah ke web yang diminta) -->
        <div class="project-link-area">
            <a href="https://ningsihning444-jpg.github.io/salon-salonan/" target="_blank" rel="noopener noreferrer" class="btn-project">
                <span>🎮✨</span> 
                Mainkan Game Salon-Salonan
                <span>💇‍♀️💄</span>
            </a>
            <p style="font-size: 0.75rem; margin-top: 12px; color: #bc7a4a;">✨ Klik tombol di atas untuk masuk ke web game salon interaktif ✨</p>
        </div>
    </div>

    <div class="footer-note">
        🌸 Teruslah berkarya, Dinda! Setiap proses adalah pelajaran berharga. 🌸
    </div>
</div>

<!-- efek tambahan sederhana (hover interaktif, tanpa mengganggu fungsi utama) -->
<script>
    // membuat tombol terasa lebih hidup dengan event kecil (opsional, tidak mengganggu)
    const btn = document.querySelector('.btn-project');
    if(btn) {
        btn.addEventListener('click', (e) => {
            // hanya efek visual, link tetap bekerja karena sudah pakai href target
            console.log('✨ Membuka proyek salon-salonan milik Dinda ✨');
        });
    }
    // menampilkan sentuhan semangat di console (purely fun)
    console.log("💖 Biodata Dinda Afita Sari | Motivasi: Gagal bukan berarti selesai dalam prosesnya 💖");
    console.log("🚀 Tombol menuju game salon sudah siap → https://ningsihning444-jpg.github.io/salon-salonan/");
</script>
</body>
</html>
