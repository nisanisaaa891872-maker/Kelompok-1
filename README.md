# Kelompok-1<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Personality Color</title>
    <style>
        /* Pengaturan Dasar */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #f0f2f5;
            transition: background 1s ease, color 0.5s ease;
            overflow: hidden;
            position: relative;
        }

        /* Container Utama */
        .card {
            background: rgba(255, 255, 255, 0.85);
            padding: 2.5rem;
            border-radius: 16px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(8px);
            text-align: center;
            max-width: 400px;
            width: 90%;
            z-index: 10;
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        h1 {
            font-size: 1.8rem;
            margin-bottom: 0.5rem;
            color: #333;
        }

        p {
            color: #666;
            font-size: 0.95rem;
            margin-bottom: 1.5rem;
        }

        /* Input Box */
        input[type="text"] {
            width: 100%;
            padding: 12px 20px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            outline: none;
            transition: border-color 0.3s ease;
            text-align: center;
        }

        input[type="text"]:focus {
            border-color: #007bff;
        }

        /* Hint/Petunjuk di bawah input */
        .hint {
            margin-top: 10px;
            font-size: 0.8rem;
            color: #888;
            font-style: italic;
        }

        /* Animasi Ombak (Disembunyikan secara default) */
        .ocean {
            height: 5%;
            width: 100%;
            position: absolute;
            bottom: 0;
            left: 0;
            background: none;
            transition: opacity 1s ease;
            opacity: 0;
            pointer-events: none;
        }

        .wave {
            background: url('https://s3-us-west-2.amazonaws.com/s.cdpn.io/85486/wave.svg') repeat-x;
            position: absolute;
            top: -198px;
            width: 6400px;
            height: 198px;
            animation: wave 7s cubic-bezier(0.36, 0.45, 0.63, 0.53) infinite;
            transform: translate3d(0, 0, 0);
        }

        .wave:nth-of-type(2) {
            top: -175px;
            animation: wave 7s cubic-bezier(0.36, 0.45, 0.63, 0.53) -.125s infinite, swell 7s ease -0.125s infinite;
            opacity: 1;
        }

        @keyframes wave {
            0% { margin-left: 0; }
            100% { margin-left: -1600px; }
        }

        @keyframes swell {
            0%, 100% { transform: translate3d(0, -25px, 0); }
            50% { transform: translate3d(0, 5px, 0); }
        }

        /* State Spesifik via JavaScript */
        /* 1. Marah */
        body.marah-mode {
            background: #linear-gradient(135deg, #8b0000, #ff4500); /* Merah membara murni jika didukung, atau fallback di bawah */
            background-color: #b31010;
            animation: pulse-fire 3s infinite alternate;
        }
        body.marah-mode h1, body.marah-mode p { color: #fff; }
        body.marah-mode .card { background: rgba(0, 0, 0, 0.6); color: white; }
        body.marah-mode .hint { color: #ccc; }

        @keyframes pulse-fire {
            0% { background-color: #990000; }
            100% { background-color: #ff3300; }
        }

        /* 2. Tenang */
        body.tenang-mode {
            background-color: #006994; /* Biru laut */
        }
        body.tenang-mode h1, body.tenang-mode p { color: #fff; }
        body.tenang-mode .card { background: rgba(255, 255, 255, 0.2); color: white; border: 1px solid rgba(255,255,255,0.3); }
        body.tenang-mode .card h1, body.tenang-mode .card p { color: white; }
        body.tenang-mode .hint { color: #e0e0e0; }
        body.tenang-mode .ocean { opacity: 0.8; }
    </style>
</head>
<body>

    <!-- Konten Utama -->
    <div class="card">
        <h1>The Personality Color</h1>
        <p>Bagaimana perasaanmu hari ini?</p>
        <input type="text" id="feelingInput" placeholder="Ketik perasaanmu di sini..." autocomplete="off">
        <p class="hint">Cobalah ketik "marah" atau "tenang"</p>
    </div>

    <!-- Struktur Ombak untuk Efek Tenang -->
    <div class="ocean" id="oceanWaves">
        <div class="wave"></div>
        <div class="wave"></div>
    </div>

    <!-- Logika JavaScript -->
    <script>
        const feelingInput = document.getElementById('feelingInput');
        const bodyElement = document.body;

        feelingInput.addEventListener('input', function() {
            // Mengubah input menjadi huruf kecil semua agar tidak sensitif huruf kapital
            const text = feelingInput.value.toLowerCase().trim();

            // Reset semua class mode terlebih dahulu
            bodyElement.className = '';

            if (text === 'marah') {
                bodyElement.classList.add('marah-mode');
            } else if (text === 'tenang') {
                bodyElement.classList.add('tenang-mode');
            } else {
                // Kembali ke tema default jika teks dihapus atau mengetik kata lain
                bodyElement.className = '';
            }
        });
    </script>
</body>
</html>
