<!DOCTYPE html>
<html lang="vi" data-theme="navy">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rạn Sứa Biển Sâu</title>
    <!-- Google Fonts & Font Awesome 6 -->
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Firebase Realtime Cloud SDK (Tự động cập nhật thời gian thực cho người xem) -->
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>

    <style>
        /* ================== HỆ THỐNG MÀU & HÌNH NỀN BIỂN 4 MÙA ================== */
        :root[data-theme="black"] {
            --bg-deep: #060609;
            --bg-card: rgba(18, 18, 24, 0.88);
            --accent: #e2e8f0;
            --accent-glow: rgba(255, 255, 255, 0.35);
            --text-main: #f8fafc;
            --text-sub: #94a3b8;
            --border-glow: #334155;
            --player-bg: rgba(15, 15, 20, 0.92);
            --video-overlay: rgba(6, 6, 9, 0.8);
            --layer1-bg: url('https://images.unsplash.com/photo-1509114397022-ed747cca3f65?auto=format&fit=crop&w=1920&q=80');
            --layer1-overlay: rgba(5, 5, 8, 0.75);
        }

        :root[data-theme="navy"] {
            --bg-deep: #051026;
            --bg-card: rgba(10, 25, 54, 0.82);
            --accent: #00d2ff;
            --accent-glow: rgba(0, 210, 255, 0.45);
            --text-main: #e2f1ff;
            --text-sub: #8ca3c7;
            --border-glow: #133a75;
            --player-bg: rgba(7, 20, 44, 0.9);
            --video-overlay: rgba(5, 16, 38, 0.72);
            --layer1-bg: url('https://images.unsplash.com/photo-1682687220063-4742bd7fd538?auto=format&fit=crop&w=1920&q=80');
            --layer1-overlay: rgba(5, 16, 38, 0.68);
        }

        :root[data-theme="skyblue"] {
            --bg-deep: #07253d;
            --bg-card: rgba(14, 46, 73, 0.85);
            --accent: #38bdf8;
            --accent-glow: rgba(56, 189, 248, 0.5);
            --text-main: #ffffff;
            --text-sub: #9ed8f1;
            --border-glow: #1e5a87;
            --player-bg: rgba(10, 36, 58, 0.92);
            --video-overlay: rgba(7, 37, 61, 0.7);
            --layer1-bg: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1920&q=80');
            --layer1-overlay: rgba(7, 37, 61, 0.58);
        }

        :root[data-theme="sunset"] {
            --bg-deep: #1e0d22;
            --bg-card: rgba(45, 18, 52, 0.85);
            --accent: #ff8566;
            --accent-glow: rgba(255, 133, 102, 0.5);
            --text-main: #fff2ea;
            --text-sub: #d8a8b8;
            --border-glow: #6e2752;
            --player-bg: rgba(35, 14, 40, 0.92);
            --video-overlay: rgba(30, 13, 34, 0.78);
            --layer1-bg: url('https://images.unsplash.com/photo-1495616811223-4d98c6e9c869?auto=format&fit=crop&w=1920&q=80');
            --layer1-overlay: rgba(30, 13, 34, 0.6);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Quicksand', sans-serif;
        }

        body {
            background-color: var(--bg-deep);
            color: var(--text-main);
            overflow-x: hidden;
            transition: background-color 0.5s ease, color 0.5s ease;
            min-height: 100vh;
        }

        .bubble {
            position: fixed;
            bottom: -50px;
            background: radial-gradient(circle, var(--accent-glow), transparent);
            border-radius: 50%;
            pointer-events: none;
            animation: rise 10s infinite linear;
            z-index: 1;
        }
        @keyframes rise {
            0% { transform: translateY(0) scale(0.8); opacity: 0; }
            50% { opacity: 0.5; }
            100% { transform: translateY(-120vh) scale(1.2); opacity: 0; }
        }

        /* Video đàn sứa bơi ở Lớp 2 */
        .ocean-video-container {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100vh;
            overflow: hidden;
            z-index: 0;
            pointer-events: none;
        }

        .ocean-bg-video {
            width: 100%;
            height: 100%;
            object-fit: cover;
            filter: brightness(0.65) saturate(1.25);
        }

        .ocean-bg-overlay {
            position: absolute;
            inset: 0;
            background: radial-gradient(circle at center, transparent 30%, var(--bg-deep) 95%), var(--video-overlay);
            transition: background 0.6s ease;
        }

        /* ================== LỚP 1: CỔNG MỞ ĐẦU ================== */
        #layer-1 {
            position: fixed;
            inset: 0;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            background-image: var(--layer1-bg);
            transition: transform 0.8s cubic-bezier(0.77, 0, 0.175, 1), opacity 0.8s, background-image 0.7s ease;
        }

        #layer-1::before {
            content: '';
            position: absolute;
            inset: 0;
            background: var(--layer1-overlay);
            z-index: -1;
            transition: background 0.7s ease;
        }

        #layer-1.hidden {
            transform: translateY(-100%);
            opacity: 0;
            pointer-events: none;
        }

        .portal-text {
            font-size: 1.2rem;
            font-weight: 700;
            letter-spacing: 2px;
            text-transform: uppercase;
            color: var(--accent);
            text-shadow: 0 0 15px var(--accent-glow);
            margin-bottom: 25px;
            animation: pulseText 2s infinite ease-in-out;
        }

        @keyframes pulseText {
            0%, 100% { opacity: 0.75; transform: translateY(0); }
            50% { opacity: 1; transform: translateY(-4px); }
        }

        .jellyfish-portal {
            width: 125px;
            height: 125px;
            border-radius: 50%;
            background: radial-gradient(circle, var(--accent-glow), transparent 70%);
            border: 2px solid var(--accent);
            box-shadow: 0 0 30px var(--accent-glow), inset 0 0 20px var(--accent-glow);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: transform 0.4s ease, box-shadow 0.4s ease;
            backdrop-filter: blur(8px);
        }

        .jellyfish-portal:hover {
            transform: scale(1.12);
            box-shadow: 0 0 45px var(--accent), inset 0 0 25px var(--accent);
        }

        .jellyfish-svg {
            width: 65px;
            height: 65px;
            fill: var(--accent);
            filter: drop-shadow(0 0 10px var(--accent));
            animation: floatJelly 3s infinite ease-in-out;
        }

        @keyframes floatJelly {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-7px) scaleY(1.05); }
        }

        .theme-selector-box {
            display: flex;
            align-items: center;
            gap: 14px;
            background: rgba(0, 0, 0, 0.55);
            padding: 10px 20px;
            border-radius: 30px;
            border: 1px solid var(--border-glow);
            backdrop-filter: blur(12px);
            margin-top: 30px;
        }
        .theme-btn {
            width: 28px;
            height: 28px;
            border-radius: 50%;
            border: 2px solid white;
            cursor: pointer;
            transition: transform 0.25s;
        }
        .theme-btn:hover { transform: scale(1.3); }

        .btn-black { background: #060609; box-shadow: 0 0 8px rgba(0,0,0,0.8); }
        .btn-navy { background: #051026; box-shadow: 0 0 8px #00d2ff; }
        .btn-skyblue { background: #38bdf8; box-shadow: 0 0 8px #38bdf8; }
        .btn-sunset { background: linear-gradient(135deg, #ff7e5f, #feb47b, #9b51e0); box-shadow: 0 0 8px #ff7e5f; }

        /* ================== BÁNH RĂNG KÉO THẢ ================== */
        .floating-gear-btn {
            position: fixed;
            right: 25px;
            top: 50%;
            width: 52px;
            height: 52px;
            border-radius: 50%;
            background: var(--bg-card);
            border: 2px solid var(--accent);
            color: var(--accent);
            font-size: 1.4rem;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: grab;
            z-index: 9999;
            box-shadow: 0 0 20px var(--accent-glow);
            backdrop-filter: blur(10px);
            user-select: none;
            touch-action: none;
            transition: box-shadow 0.3s, background-color 0.3s, border-color 0.3s;
        }

        .floating-gear-btn:active { cursor: grabbing; }

        .floating-gear-btn.active {
            background: #ffd166;
            border-color: #ffd166;
            color: #051026;
            box-shadow: 0 0 25px rgba(255, 209, 102, 0.8);
        }

        /* ================== LỚP 2: GIAO DIỆN CHÍNH ================== */
        #layer-2 {
            position: relative;
            z-index: 2;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            padding-bottom: 160px;
        }

        header {
            position: sticky;
            top: 0;
            z-index: 100;
            background: rgba(5, 16, 38, 0.88);
            backdrop-filter: blur(14px);
            border-bottom: 1px solid var(--border-glow);
            padding: 12px 4%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.35rem;
            font-weight: 700;
            color: var(--accent);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .cloud-badge {
            font-size: 0.75rem;
            padding: 3px 10px;
            border-radius: 12px;
            background: rgba(0, 210, 255, 0.15);
            border: 1px solid var(--accent);
            color: var(--accent);
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .nav-menu { display: flex; gap: 10px; }

        .menu-btn {
            background: transparent;
            border: 1px solid transparent;
            color: var(--text-sub);
            padding: 8px 18px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.95rem;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .menu-btn:hover { color: var(--accent); }

        .menu-btn.active {
            background: var(--accent-glow);
            color: var(--accent);
            border-color: var(--accent);
            box-shadow: 0 0 15px var(--accent-glow);
        }

        .back-door-btn {
            background: transparent;
            border: 1px solid var(--border-glow);
            color: var(--text-sub);
            padding: 6px 14px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: 0.3s;
        }
        .back-door-btn:hover { color: var(--accent); border-color: var(--accent); }

        .content-container {
            max-width: 1200px;
            width: 90%;
            margin: 35px auto;
        }

        .sub-layer {
            display: none;
            opacity: 0;
            transform: translateY(15px);
            transition: opacity 0.4s ease, transform 0.4s ease;
        }
        .sub-layer.active { display: block; opacity: 1; transform: translateY(0); }

        .layer-top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
            flex-wrap: wrap;
            gap: 10px;
        }

        .layer-heading {
            font-size: 1.7rem;
            color: var(--accent);
            border-left: 4px solid var(--accent);
            padding-left: 12px;
        }

        /* Nút quản trị (Chỉ hiện khi mở khóa bánh răng 2512) */
        .admin-controls-group {
            display: none;
            gap: 10px;
            flex-wrap: wrap;
        }
        body.is-editing .admin-controls-group { display: flex; }

        .btn-admin {
            background: var(--accent);
            color: var(--bg-deep);
            border: none;
            padding: 8px 16px;
            border-radius: 8px;
            font-weight: 700;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            transition: all 0.3s;
            font-size: 0.85rem;
        }
        .btn-admin:hover { transform: scale(1.05); box-shadow: 0 0 15px var(--accent); }

        /* Thông báo ở mục Character */
        .char-notice-banner {
            background: rgba(10, 25, 54, 0.85);
            border: 1px solid var(--border-glow);
            border-radius: 20px;
            padding: 16px 24px;
            margin-bottom: 30px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            backdrop-filter: blur(14px);
            position: relative;
            transition: border-color 0.3s;
        }
        .char-notice-banner:hover { border-color: var(--accent); }

        .notice-content {
            font-size: 1.05rem;
            font-weight: 600;
            color: #ffffff;
            line-height: 1.6;
            margin-bottom: 8px;
            white-space: pre-line;
        }

        .notice-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.85rem;
            color: var(--text-sub);
        }

        .notice-tag {
            display: flex;
            align-items: center;
            gap: 6px;
            color: var(--accent);
        }

        .btn-edit-notice {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid var(--border-glow);
            color: var(--accent);
            padding: 4px 12px;
            border-radius: 12px;
            font-size: 0.8rem;
            cursor: pointer;
            display: none;
        }
        body.is-editing .btn-edit-notice { display: inline-flex; }

        /* Card Grid */
        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
            gap: 25px;
        }

        .card-item {
            background: var(--bg-card);
            border: 1px solid var(--border-glow);
            border-radius: 16px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            position: relative;
            transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
            backdrop-filter: blur(10px);
        }

        .card-item:hover {
            transform: translateY(-6px);
            border-color: var(--accent);
            box-shadow: 0 10px 25px var(--accent-glow);
        }

        .card-edit-overlay {
            position: absolute;
            top: 10px;
            right: 10px;
            display: none;
            gap: 6px;
            z-index: 10;
        }
        body.is-editing .card-edit-overlay { display: flex; }

        .action-icon-btn {
            background: rgba(0, 0, 0, 0.75);
            border: 1px solid rgba(255, 255, 255, 0.3);
            color: white;
            width: 34px;
            height: 34px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: 0.2s;
        }
        .action-icon-btn.edit:hover { background: #ffd166; color: #000; }
        .action-icon-btn.delete:hover { background: #ef476f; color: #fff; }

        .card-img { width: 100%; height: 180px; object-fit: cover; }
        .card-body { padding: 18px; display: flex; flex-direction: column; flex-grow: 1; }
        .card-title { font-size: 1.2rem; font-weight: 700; margin-bottom: 8px; color: var(--accent); }
        .card-desc { font-size: 0.9rem; color: var(--text-sub); line-height: 1.5; margin-bottom: 18px; flex-grow: 1; }

        .card-link {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 9px;
            border-radius: 8px;
            border: 1px solid var(--accent);
            color: var(--accent);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all 0.3s;
        }
        .card-link:hover {
            background: var(--accent);
            color: var(--bg-deep);
            box-shadow: 0 0 12px var(--accent);
        }

        /* ================== HỒ SƠ CHI TIẾT NHÂN VẬT ================== */
        #layer-char-detail {
            display: none;
            animation: fadeIn 0.4s ease;
        }
        #layer-char-detail.active { display: block; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .char-detail-card {
            background: var(--bg-card);
            border: 1px solid var(--border-glow);
            border-radius: 24px;
            padding: 35px;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(14px);
            display: flex;
            gap: 40px;
            position: relative;
        }

        .char-portrait-side { flex: 0 0 320px; display: flex; flex-direction: column; align-items: center; }
        .char-portrait-img {
            width: 100%; height: 380px; border-radius: 18px;
            object-fit: cover; border: 2px solid var(--accent);
            box-shadow: 0 0 25px var(--accent-glow);
        }

        .char-info-side { flex: 1; display: flex; flex-direction: column; }
        .char-detail-name { font-size: 2.2rem; color: var(--accent); font-weight: 700; margin-bottom: 6px; text-shadow: 0 0 12px var(--accent-glow); }
        .char-detail-badge { display: inline-block; font-size: 0.85rem; padding: 4px 12px; background: var(--accent-glow); color: var(--accent); border-radius: 12px; margin-bottom: 20px; width: fit-content; }
        .char-bio-title { font-size: 1.1rem; font-weight: 700; color: #ffffff; margin-bottom: 10px; border-bottom: 1px dashed var(--border-glow); padding-bottom: 6px; }
        .char-bio-text { color: var(--text-sub); line-height: 1.8; font-size: 1rem; margin-bottom: 30px; white-space: pre-line; flex-grow: 1; }

        .char-direct-link-box {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: linear-gradient(135deg, rgba(0, 210, 255, 0.12), rgba(0, 114, 255, 0.2));
            border: 2px dashed var(--accent);
            border-radius: 16px;
            padding: 18px 24px;
            text-decoration: none;
            color: #ffffff;
            transition: all 0.3s ease;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(0, 210, 255, 0.15);
        }
        .char-direct-link-box:hover {
            background: linear-gradient(135deg, rgba(0, 210, 255, 0.25), rgba(0, 114, 255, 0.4));
            border-style: solid;
            box-shadow: 0 0 25px var(--accent-glow);
            transform: translateY(-3px);
        }

        .link-box-left { display: flex; align-items: center; gap: 15px; }
        .link-box-icon { font-size: 1.8rem; color: var(--accent); }
        .link-box-texts { display: flex; flex-direction: column; }
        .link-box-label { font-size: 1.1rem; font-weight: 700; color: var(--accent); }
        .link-box-sub { font-size: 0.85rem; color: var(--text-sub); }

        .btn-back-char-list {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: transparent;
            color: var(--accent);
            border: 1px solid var(--accent);
            padding: 8px 18px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: 600;
            margin-bottom: 20px;
            transition: 0.3s;
        }
        .btn-back-char-list:hover { background: var(--accent); color: var(--bg-deep); box-shadow: 0 0 15px var(--accent); }

        /* ================== THANH PHÁT NHẠC ================== */
        .pill-music-player {
            position: fixed;
            bottom: 25px;
            left: 50%;
            transform: translateX(-50%);
            width: 90%;
            max-width: 480px;
            height: 72px;
            background: var(--player-bg);
            border: 1px solid rgba(255, 255, 255, 0.18);
            border-radius: 999px;
            box-shadow: 0 10px 35px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(18px);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 24px 0 28px;
            z-index: 990;
        }

        .track-info {
            display: flex;
            flex-direction: column;
            justify-content: center;
            overflow: hidden;
            max-width: 200px;
        }

        .track-title {
            font-size: 1.12rem;
            font-weight: 700;
            color: #ffffff;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .track-artist {
            font-size: 0.85rem;
            color: var(--text-sub);
            margin-top: 2px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .player-controls {
            display: flex;
            align-items: center;
            gap: 16px;
        }

        .ctrl-btn {
            background: none;
            border: none;
            color: rgba(255, 255, 255, 0.75);
            font-size: 1.15rem;
            cursor: pointer;
            transition: 0.2s;
        }
        .ctrl-btn:hover { color: #ffffff; transform: scale(1.15); }

        .play-main-btn {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background: linear-gradient(135deg, #00d2ff, #0077ff);
            border: none;
            color: #ffffff;
            font-size: 1.1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 0 16px rgba(0, 210, 255, 0.55);
            transition: 0.2s;
        }
        .play-main-btn:hover { transform: scale(1.08); box-shadow: 0 0 24px var(--accent); }

        /* ================== POPUP QUẢN LÝ / CHỌN NHẠC TỪ ALBUM MÁY ================== */
        .playlist-modal {
            position: fixed;
            bottom: 110px;
            left: 50%;
            transform: translateX(-50%) translateY(20px);
            width: 90%;
            max-width: 480px;
            background: var(--bg-card);
            border: 1px solid var(--border-glow);
            border-radius: 20px;
            padding: 20px;
            box-shadow: 0 15px 40px rgba(0,0,0,0.7);
            backdrop-filter: blur(16px);
            z-index: 991;
            display: none;
            opacity: 0;
            transition: all 0.3s ease;
        }
        .playlist-modal.active { display: block; opacity: 1; transform: translateX(-50%) translateY(0); }

        .playlist-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 14px;
            color: var(--accent);
            font-weight: 700;
        }

        /* Nút chọn bài hát từ album máy */
        .btn-upload-music {
            background: linear-gradient(135deg, #00d2ff, #0077ff);
            color: white;
            border: none;
            padding: 6px 14px;
            border-radius: 14px;
            font-size: 0.8rem;
            font-weight: 700;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            transition: 0.2s;
        }
        .btn-upload-music:hover { transform: scale(1.05); box-shadow: 0 0 12px var(--accent); }

        .song-list-scroll {
            max-height: 220px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .song-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 14px;
            border-radius: 10px;
            background: rgba(255, 255, 255, 0.04);
            border: 1px solid transparent;
            transition: 0.2s;
        }

        .song-item:hover, .song-item.current {
            background: var(--accent-glow);
            border-color: var(--accent);
            color: var(--accent);
        }

        .song-item-info {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
            flex-grow: 1;
            overflow: hidden;
        }

        .song-titles { display: flex; flex-direction: column; overflow: hidden; }
        .song-title-text { font-weight: 700; font-size: 0.9rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .song-artist-text { font-size: 0.75rem; opacity: 0.75; }

        .btn-delete-song {
            background: rgba(239, 71, 111, 0.15);
            border: 1px solid rgba(239, 71, 111, 0.4);
            color: #ef476f;
            cursor: pointer;
            width: 32px;
            height: 32px;
            border-radius: 8px;
            font-size: 0.9rem;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s;
            margin-left: 8px;
        }
        .btn-delete-song:hover {
            background: #ef476f;
            color: white;
            transform: scale(1.15);
        }

        /* ================== GIAO DIỆN CHỌN ẢNH TỪ ALBUM MÁY ================== */
        .image-upload-wrapper {
            display: flex;
            gap: 15px;
            align-items: center;
            background: rgba(255, 255, 255, 0.04);
            border: 1px dashed var(--border-glow);
            padding: 12px;
            border-radius: 12px;
        }

        .preview-thumbnail {
            width: 85px;
            height: 85px;
            border-radius: 10px;
            object-fit: cover;
            border: 2px solid var(--accent);
            background: #000;
            box-shadow: 0 0 10px var(--accent-glow);
        }

        .upload-controls {
            display: flex;
            flex-direction: column;
            flex-grow: 1;
            gap: 6px;
        }

        .btn-choose-file {
            background: linear-gradient(135deg, var(--accent), #0077ff);
            color: #fff;
            border: none;
            padding: 9px 16px;
            border-radius: 8px;
            font-weight: 700;
            font-size: 0.85rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            width: fit-content;
            transition: 0.2s;
        }

        .upload-hint {
            font-size: 0.75rem;
            color: var(--text-sub);
        }

        /* ================== MODAL MẬT MÃ BẢO MẬT (2512) ================== */
        .password-modal-box {
            background: var(--bg-deep);
            border: 2px solid var(--accent);
            box-shadow: 0 0 35px var(--accent-glow);
            width: 90%;
            max-width: 380px;
            border-radius: 18px;
            padding: 26px;
            text-align: center;
            animation: fadeIn 0.3s ease;
        }

        .password-input {
            width: 100%;
            text-align: center;
            font-size: 1.5rem;
            letter-spacing: 8px;
            padding: 10px;
            margin: 18px 0;
            background: rgba(255, 255, 255, 0.08);
            border: 1px solid var(--border-glow);
            border-radius: 10px;
            color: #ffffff;
            outline: none;
        }
        .password-input:focus { border-color: var(--accent); box-shadow: 0 0 10px var(--accent); }

        /* ================== MODAL FORM CHUNG ================== */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.75);
            backdrop-filter: blur(8px);
            z-index: 20000;
            display: none;
            align-items: center;
            justify-content: center;
        }
        .modal-backdrop.active { display: flex; }

        .modal-window {
            background: var(--bg-deep);
            border: 1px solid var(--accent);
            box-shadow: 0 0 30px var(--accent-glow);
            width: 90%;
            max-width: 520px;
            border-radius: 16px;
            padding: 24px;
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-title { color: var(--accent); font-size: 1.3rem; margin-bottom: 16px; }
        .form-group { margin-bottom: 14px; }
        .form-group label { display: block; font-size: 0.85rem; color: var(--text-sub); margin-bottom: 5px; }
        .form-input {
            width: 100%;
            padding: 10px 14px;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--border-glow);
            border-radius: 8px;
            color: var(--text-main);
            outline: none;
        }
        .form-input:focus { border-color: var(--accent); }
        .modal-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 20px; }

        @media (max-width: 768px) {
            .char-detail-card { flex-direction: column; padding: 20px; }
            .char-portrait-side { flex: none; width: 100%; }
            .char-portrait-img { height: 260px; }
            header { flex-direction: column; gap: 10px; }
            .nav-menu { flex-wrap: wrap; justify-content: center; }
            .image-upload-wrapper { flex-direction: column; align-items: flex-start; }
        }
    </style>
</head>
<body>

    <!-- THẺ AUDIO PHÁT NHẠC (MP3 CHỌN TỪ ALBUM MÁY HOẶC SẴN CÓ) -->
    <audio id="audioPlayer" preload="auto"></audio>

    <!-- INPUT CHỌN NHẠC TỪ ALBUM MÁY (ẨN) -->
    <input type="file" id="songFileInput" accept="audio/*" style="display:none;" onchange="handleDeviceSongUpload(event)">

    <!-- HÌNH NỀN VIDEO ĐÀN SỨA Ở LỚP 2 -->
    <div class="ocean-video-container">
        <video class="ocean-bg-video" autoplay loop muted playsinline>
            <source src="https://assets.mixkit.co/videos/25352/25352-720.mp4" type="video/mp4">
            <source src="https://assets.mixkit.co/videos/45404/45404-720.mp4" type="video/mp4">
        </video>
        <div class="ocean-bg-overlay"></div>
    </div>

    <!-- ================== LỚP 1: CỔNG MỞ ĐẦU (ĐỔI BIỂN THEO 4 MÀU) ================== -->
    <div id="layer-1">
        <p class="portal-text">Nhấn vào để vào trang</p>

        <div class="jellyfish-portal" onclick="enterReefAndPlayMusic()" title="Nhấn để khám phá">
            <svg class="jellyfish-svg" viewBox="0 0 64 64">
                <path d="M12,32 C12,18 20,8 32,8 C44,8 52,18 52,32 C48,34 44,32 40,34 C36,36 32,34 28,34 C24,32 20,35 16,33 C14,32 12,32 12,32 Z"/>
                <path d="M20,36 C22,42 19,48 22,56" stroke="currentColor" stroke-width="2" fill="none" stroke-linecap="round"/>
                <path d="M28,36 C30,44 26,50 29,58" stroke="currentColor" stroke-width="2.5" fill="none" stroke-linecap="round"/>
                <path d="M36,36 C34,44 38,50 35,58" stroke="currentColor" stroke-width="2.5" fill="none" stroke-linecap="round"/>
                <path d="M44,36 C42,42 45,48 42,56" stroke="currentColor" stroke-width="2" fill="none" stroke-linecap="round"/>
            </svg>
        </div>

        <!-- 4 NÚT MÀU BIỂN: ĐEN, XANH NAVY, SKYBLUE, HOÀNG HÔN -->
        <div class="theme-selector-box">
            <span style="font-size: 0.85rem; color: var(--text-sub);">Đổi biển:</span>
            <div class="theme-btn btn-black" onclick="setTheme('black')" title="Màu đen - Biển đêm"></div>
            <div class="theme-btn btn-navy" onclick="setTheme('navy')" title="Xanh navy - Biển xanh thẳm"></div>
            <div class="theme-btn btn-skyblue" onclick="setTheme('skyblue')" title="Xanh SkyBlue - Biển sáng"></div>
            <div class="theme-btn btn-sunset" onclick="setTheme('sunset')" title="Màu hoàng hôn - Biển hoàng hôn"></div>
        </div>
    </div>

    <!-- ================== NÚT BÁNH RĂNG KÉO THẢ (CẦN MÃ 2512 ĐỂ MỞ SỬA) ================== -->
    <div class="floating-gear-btn" id="gearEditBtn" title="Kéo để di chuyển, nhấp để sửa (Cần mã 2512)">
        <i class="fa-solid fa-gear"></i>
    </div>

    <!-- ================== LỚP 2: NỘI DUNG CHÍNH ================== -->
    <div id="layer-2">
        <header>
            <div class="logo">
                <i class="fa-solid fa-water"></i> Rạn Sứa Biển Sâu
                <span class="cloud-badge" id="cloudStatusBadge"><i class="fa-solid fa-wifi"></i> <span id="cloudStatusText">Live Sync</span></span>
            </div>

            <nav class="nav-menu">
                <button class="menu-btn active" id="btn-tab-character" onclick="switchLayer('character')">Character</button>
                <button class="menu-btn" id="btn-tab-commands" onclick="switchLayer('commands')">Lệnh</button>
                <button class="menu-btn" id="btn-tab-notes" onclick="switchLayer('notes')">Lưu ý</button>
                <button class="menu-btn" id="btn-tab-contact" onclick="switchLayer('contact')">Liên lạc</button>
            </nav>

            <button class="back-door-btn" onclick="exitToPortal()"><i class="fa-solid fa-arrow-left"></i> Cổng</button>
        </header>

        <main class="content-container">

            <!-- LỚP 1: CHARACTER -->
            <section id="layer-character" class="sub-layer active">

                <!-- THANH THÔNG BÁO Ở ĐẦU MỤC CHARACTER -->
                <div class="char-notice-banner" id="charNoticeBanner">
                    <p class="notice-content" id="noticeContentText">tớ đã mời thêm my love của tớ up char. Chúc các bạn trải nghiệm vui vẻ!</p>
                    <div class="notice-footer">
                        <div class="notice-tag">
                            <i class="fa-solid fa-sparkles"></i>
                            <span id="noticeTagText">Tham gia chợ cá chưa nào?</span>
                        </div>
                        <div style="display: flex; align-items: center; gap: 12px;">
                            <span id="noticeDateText">16/09/2026</span>
                            <button class="btn-edit-notice" onclick="openNoticeModal()"><i class="fa-solid fa-pen"></i> Sửa thông báo</button>
                        </div>
                    </div>
                </div>

                <div class="layer-top-bar">
                    <h2 class="layer-heading">Danh Sách Character</h2>
                    <div class="admin-controls-group">
                        <button class="btn-admin" onclick="openCloudConfigModal()"><i class="fa-solid fa-cloud-arrow-up"></i> Kết nối Realtime</button>
                        <button class="btn-admin" onclick="exportUpdatedWebsite()"><i class="fa-solid fa-download"></i> Xuất file Web mới</button>
                        <button class="btn-admin" onclick="openNoticeModal()"><i class="fa-solid fa-bullhorn"></i> Sửa thông báo</button>
                        <button class="btn-admin" onclick="openAddModal('character')"><i class="fa-solid fa-plus"></i> Thêm Character</button>
                    </div>
                </div>
                <div class="card-grid" id="grid-character"></div>
            </section>

            <!-- LỚP HỒ SƠ CHI TIẾT NHÂN VẬT -->
            <section id="layer-char-detail">
                <button class="btn-back-char-list" onclick="backToCharList()">
                    <i class="fa-solid fa-arrow-left"></i> Quay lại danh sách
                </button>

                <div class="char-detail-card">
                    <div class="char-portrait-side">
                        <img id="detailImg" class="char-portrait-img" src="" alt="Avatar">
                    </div>

                    <div class="char-info-side">
                        <h1 class="char-detail-name" id="detailName">Tên Nhân Vật</h1>
                        <span class="char-detail-badge" id="detailBadge"><i class="fa-solid fa-sparkles"></i> Hồ sơ thực thể</span>

                        <div class="char-bio-title">Thông Tin & Cốt Truyện</div>
                        <p class="char-bio-text" id="detailBio">Nội dung cốt truyện chi tiết...</p>

                        <!-- KHUNG CHỮ NHẤN VÀO LÀ VÀO THẲNG LINK -->
                        <a href="#" target="_blank" class="char-direct-link-box" id="detailDirectLink">
                            <div class="link-box-left">
                                <i class="fa-solid fa-arrow-up-right-from-square link-box-icon"></i>
                                <div class="link-box-texts">
                                    <span class="link-box-label" id="detailLinkLabel">Nhấn vào đây để vào thẳng link liên kết</span>
                                    <span class="link-box-sub" id="detailLinkUrl">https://...</span>
                                </div>
                            </div>
                            <i class="fa-solid fa-chevron-right" style="color: var(--accent);"></i>
                        </a>
                    </div>
                </div>
            </section>

            <!-- LỚP 2: LỆNH -->
            <section id="layer-commands" class="sub-layer">
                <div class="layer-top-bar">
                    <h2 class="layer-heading">Danh Sách Lệnh</h2>
                    <div class="admin-controls-group">
                        <button class="btn-admin" onclick="openAddModal('commands')"><i class="fa-solid fa-plus"></i> Thêm Lệnh</button>
                    </div>
                </div>
                <div class="card-grid" id="grid-commands"></div>
            </section>

            <!-- LỚP 3: LƯU Ý -->
            <section id="layer-notes" class="sub-layer">
                <div class="layer-top-bar">
                    <h2 class="layer-heading">Các Điểm Lưu Ý</h2>
                    <div class="admin-controls-group">
                        <button class="btn-admin" onclick="openAddModal('notes')"><i class="fa-solid fa-plus"></i> Thêm Lưu Ý</button>
                    </div>
                </div>
                <div class="card-grid" id="grid-notes"></div>
            </section>

            <!-- LỚP 4: LIÊN LẠC -->
            <section id="layer-contact" class="sub-layer">
                <div class="layer-top-bar">
                    <h2 class="layer-heading">Kênh Liên Lạc</h2>
                    <div class="admin-controls-group">
                        <button class="btn-admin" onclick="openAddModal('contact')"><i class="fa-solid fa-plus"></i> Thêm Kênh</button>
                    </div>
                </div>
                <div class="card-grid" id="grid-contact"></div>
            </section>

        </main>
    </div>

    <!-- ================== THANH PHÁT NHẠC ================== -->
    <div class="pill-music-player" id="pillPlayer">
        <div class="track-info">
            <span class="track-title" id="trackTitle">Young and Beautiful</span>
            <span class="track-artist" id="trackArtist">Lana Del Rey</span>
        </div>

        <div class="player-controls">
            <button class="ctrl-btn" onclick="prevTrack()" title="Bài trước"><i class="fa-solid fa-backward-step"></i></button>
            <button class="play-main-btn" onclick="togglePlay()" id="playMainBtn" title="Phát / Dừng">
                <i class="fa-solid fa-play" id="playIcon" style="margin-left: 2px;"></i>
            </button>
            <button class="ctrl-btn" onclick="nextTrack()" title="Bài tiếp"><i class="fa-solid fa-forward-step"></i></button>
            <button class="ctrl-btn" onclick="togglePlaylistModal()" title="Danh sách phát"><i class="fa-solid fa-bars-staggered"></i></button>
        </div>
    </div>

    <!-- ================== POPUP DANH SÁCH NHẠC (CHỌN TỪ ALBUM MÁY) ================== -->
    <div class="playlist-modal" id="playlistModal">
        <div class="playlist-header">
            <span><i class="fa-solid fa-music"></i> Danh Sách Phát</span>
            <!-- Nút chọn nhạc trực tiếp từ album máy -->
            <button class="btn-upload-music" onclick="triggerDeviceSongPicker()">
                <i class="fa-solid fa-folder-open"></i> Thêm nhạc từ máy
            </button>
        </div>

        <!-- Danh sách bài hát (Bấm biểu tượng thùng rác là xoá ngay) -->
        <div class="song-list-scroll" id="playlistContainer"></div>
    </div>

    <!-- ================== MODAL BẢO MẬT: MÃ 2512 ================== -->
    <div class="modal-backdrop" id="passwordModal">
        <div class="password-modal-box">
            <i class="fa-solid fa-shield-halved" style="font-size: 2.4rem; color: var(--accent); margin-bottom: 12px;"></i>
            <h3 style="color: var(--accent); font-size: 1.25rem;">Quyền Quản Trị Viên</h3>
            <p style="font-size: 0.85rem; color: var(--text-sub); margin-top: 6px;">Nhập mật khẩu (2512) để mở quyền sửa trang và xoá nhạc:</p>
            <input type="password" id="adminPasswordInput" class="password-input" maxlength="6" placeholder="••••">
            <div style="display:flex; justify-content:center; gap:12px;">
                <button class="back-door-btn" onclick="closePasswordModal()">Hủy</button>
                <button class="card-link" style="padding: 6px 20px;" onclick="verifyAdminPassword()">Mở khóa</button>
            </div>
        </div>
    </div>

    <!-- ================== MODAL KẾT NỐI REALTIME CLOUD ================== -->
    <div class="modal-backdrop" id="cloudConfigModal">
        <div class="modal-window">
            <h3 class="modal-title"><i class="fa-solid fa-satellite-dish"></i> Kết Nối Đồng Bộ Thời Gian Thực (Realtime)</h3>
            <p style="font-size:0.85rem; color:var(--text-sub); line-height:1.5; margin-bottom:15px;">
                Để người khác ở bất kỳ thiết bị nào cũng nhìn thấy cập nhật mới của bạn mà không thấy bản cũ, bạn chỉ cần dán <b>Link Firebase Database</b> của bạn vào đây (hoàn toàn miễn phí):
            </p>
            <div class="form-group">
                <label>Đường dẫn Firebase Realtime Database URL:</label>
                <input type="text" id="firebaseDbUrlInput" class="form-input" placeholder="https://ten-du-an-rtdb.firebaseio.com">
            </div>
            <div class="modal-actions">
                <button class="back-door-btn" onclick="closeCloudConfigModal()">Hủy</button>
                <button class="card-link" style="padding: 6px 18px;" onclick="saveCloudConfig()">Lưu & Bắt đầu đồng bộ</button>
            </div>
        </div>
    </div>

    <!-- ================== MODAL QUẢN LÝ THÔNG BÁO ================== -->
    <div class="modal-backdrop" id="noticeModal">
        <div class="modal-window">
            <h3 class="modal-title"><i class="fa-solid fa-bullhorn"></i> Quản Lý Thông Báo (Mục Character)</h3>
            <div class="form-group">
                <label>Nội dung thông báo:</label>
                <textarea id="formNoticeContent" class="form-input" rows="3"></textarea>
            </div>
            <div class="form-group">
                <label>Tiêu đề phụ / Lời nhắn:</label>
                <input type="text" id="formNoticeTag" class="form-input">
            </div>
            <div class="form-group">
                <label>Thời gian / Ngày tháng:</label>
                <input type="text" id="formNoticeDate" class="form-input">
            </div>
            <div class="form-group">
                <label>Trạng thái hiển thị:</label>
                <select id="formNoticeActive" class="form-input" style="background:#051026;">
                    <option value="true">Hiển thị thông báo</option>
                    <option value="false">Ẩn thông báo</option>
                </select>
            </div>
            <div class="modal-actions">
                <button class="back-door-btn" onclick="closeNoticeModal()">Hủy</button>
                <button class="card-link" style="padding: 6px 18px;" onclick="saveNoticeData()">Lưu thông báo</button>
            </div>
        </div>
    </div>

    <!-- ================== MODAL FORM SỬA / THÊM CARD ================== -->
    <div class="modal-backdrop" id="editModal">
        <div class="modal-window">
            <h3 class="modal-title" id="modalHeading">Chỉnh sửa mục</h3>
            <input type="hidden" id="formCategory">
            <input type="hidden" id="formIndex">

            <div class="form-group">
                <label>Tên / Tiêu đề:</label>
                <input type="text" id="formTitle" class="form-input">
            </div>

            <!-- CHỌN ẢNH TỪ ALBUM MÁY -->
            <div class="form-group">
                <label>Hình ảnh (Tải từ Album máy):</label>
                <div class="image-upload-wrapper">
                    <img id="formImgPreview" class="preview-thumbnail" src="" alt="Xem trước">
                    <div class="upload-controls">
                        <input type="file" id="formFileInput" accept="image/*" style="display:none;" onchange="handleDeviceImageSelect(event)">
                        <button type="button" class="btn-choose-file" onclick="document.getElementById('formFileInput').click()">
                            <i class="fa-solid fa-images"></i> Chọn ảnh từ Album máy
                        </button>
                        <span class="upload-hint">Tự động nén tối ưu, không lo đứt link ảnh</span>
                        <input type="text" id="formImgUrl" class="form-input" style="margin-top: 6px; font-size: 0.8rem;" placeholder="Hoặc dán URL ảnh trực tuyến..." oninput="handleManualUrlInput(event)">
                    </div>
                </div>
            </div>

            <div class="form-group">
                <label>Miêu tả ngắn (hiển thị ngoài thẻ):</label>
                <textarea id="formDesc" class="form-input" rows="2"></textarea>
            </div>
            <div class="form-group" id="groupDetailBio">
                <label>Tiểu sử / Cốt truyện chi tiết (hiển thị trong hồ sơ):</label>
                <textarea id="formDetailBio" class="form-input" rows="4"></textarea>
            </div>
            <div class="form-group">
                <label>Đường dẫn liên kết (Link đích khi nhấn vào khung chữ):</label>
                <input type="text" id="formLink" class="form-input" placeholder="https://...">
            </div>
            <div class="form-group">
                <label>Chữ hiển thị trên khung / nút bấm:</label>
                <input type="text" id="formBtnText" class="form-input">
            </div>

            <div class="modal-actions">
                <button class="back-door-btn" onclick="closeModal()">Hủy</button>
                <button class="card-link" style="padding: 6px 18px;" onclick="saveCardData()">Lưu thay đổi</button>
            </div>
        </div>
    </div>

    <!-- ================== SCRIPT VẬN HÀNH ================== -->
    <script>
        const STORAGE_KEY = 'jelly_data_v7';
        const FIREBASE_URL_KEY = 'jelly_firebase_url';

        const defaultData = {
            notice: {
                content: "tớ đã mời thêm my love của tớ up char. Chúc các bạn trải nghiệm vui vẻ!",
                tag: "Tham gia chợ cá chưa nào?",
                date: "16/09/2026",
                active: true
            },
            playlist: [
                {
                    title: "Young and Beautiful",
                    artist: "Lana Del Rey",
                    src: "https://raw.githubusercontent.com/piyushthawale19/Musci-Player/master/Lana%20Del%20Rey%20-%20Young%20and%20Beautiful.mp3"
                },
                {
                    title: "Deep Sea Echoes",
                    artist: "Lofi Ambient Ocean",
                    src: "https://cdn.pixabay.com/download/audio/2022/05/27/audio_1808fbf07a.mp3?filename=lofi-study-112191.mp3"
                }
            ],
            character: [
                {
                    title: "Aurelia (Sứa Dạ Quang)",
                    img: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=600&q=80",
                    desc: "Thực thể phát sáng tầng mặt, dẫn lối du khách đi qua các hang đá ngầm sâu nhất.",
                    detailBio: "Aurelia là sinh vật cổ đại ngự trị tại tầng biển khơi. Toàn thân nàng tỏa ra ánh sáng huỳnh quang xanh ngọc bích có khả năng thanh tẩy khí độc và định vị hải lưu ngầm.\n\nNàng thường xuất hiện để dẫn dắt những thợ lặn lạc lối tìm về rạn san hô an toàn, đồng thời tạo ra bức màn bọt khí bảo hộ trước áp suất vực sâu.",
                    link: "https://toyhou.se",
                    btnText: "Xem hồ sơ nhân vật",
                    linkBoxLabel: "Nhấn vào đây để xem hồ sơ gốc (Toyhouse / Drive)"
                },
                {
                    title: "Cyanea (Hộ Vệ Vực Thẳm)",
                    img: "https://images.unsplash.com/photo-1508873696983-2df5293cbdaf?auto=format&fit=crop&w=600&q=80",
                    desc: "Ẩn sĩ ngàn năm canh giữ rạn san hô cổ, mang sức mạnh tạo xung điện bảo vệ khu vực.",
                    detailBio: "Cyanea cư ngụ tại rãnh nứt địa chấn sâu hơn 4.000 mét. Mang chiếc khiên tinh thể màu xanh chàm, ông có thể phóng ra những đợt xung điện làm tê liệt quái vật đáy biển.\n\nBất cứ ai nhận được tín vật xúc tu của Cyanea đều có thể tự do di chuyển trong rạn san hô mà không bị ảnh hưởng bởi áp lực đại dương.",
                    link: "https://facebook.com",
                    btnText: "Xem hồ sơ nhân vật",
                    linkBoxLabel: "Nhấn vào đây để vào thẳng trang tư liệu nhân vật"
                }
            ],
            commands: [
                {
                    title: "/dive_abyss",
                    img: "https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=600&q=80",
                    desc: "Lệnh lặn sâu khẩn cấp xuống tầng nước đáy, kích hoạt bong bóng kháng áp suất.",
                    link: "#",
                    btnText: "Thực thi lệnh"
                }
            ],
            notes: [
                {
                    title: "Cảnh Báo Áp Suất",
                    img: "https://images.unsplash.com/photo-1551244072-5d12893278ab?auto=format&fit=crop&w=600&q=80",
                    desc: "Luôn giữ khiên nước kích hoạt. Nếu rời khỏi khu bảo tồn, áp suất sâu có thể gây nguy hiểm.",
                    link: "#",
                    btnText: "Đọc chi tiết"
                }
            ],
            contact: [
                {
                    title: "Máy Chủ Discord",
                    img: "https://images.unsplash.com/photo-1614680376593-902f749f7ffc?auto=format&fit=crop&w=600&q=80",
                    desc: "Phòng đàm thoại dưới đáy biển – kết nối thợ lặn và hỗ trợ kỹ thuật.",
                    link: "https://discord.com",
                    btnText: "Vào Discord"
                },
                {
                    title: "Fanpage Facebook",
                    img: "https://images.unsplash.com/photo-1611162617474-5b21e879e113?auto=format&fit=crop&w=600&q=80",
                    desc: "Theo dõi các cập nhật hành trình và cốt truyện mới.",
                    link: "https://facebook.com",
                    btnText: "Theo dõi Facebook"
                }
            ]
        };

        // Khởi tạo bộ nhớ
        let siteData = null;
        try {
            const saved = localStorage.getItem(STORAGE_KEY);
            if (saved) siteData = JSON.parse(saved);
        } catch (e) {
            console.warn(e);
        }

        if (!siteData) {
            siteData = JSON.parse(JSON.stringify(defaultData));
            localStorage.setItem(STORAGE_KEY, JSON.stringify(siteData));
        }

        let isEditing = false;
        let currentSongIndex = 0;
        let currentSelectedBase64 = '';
        const audio = document.getElementById('audioPlayer');

        // ================== HỆ THỐNG ĐỒNG BỘ THỜI GIAN THỰC (FIREBASE REALTIME CLOUD) ==================
        let cloudDatabase = null;
        let isCloudConnected = false;

        function initCloudSync() {
            const dbUrl = localStorage.getItem(FIREBASE_URL_KEY);
            if (!dbUrl) return;

            try {
                if (!firebase.apps.length) {
                    firebase.initializeApp({ databaseURL: dbUrl });
                }
                cloudDatabase = firebase.database();
                isCloudConnected = true;

                document.getElementById('cloudStatusText').textContent = "Đang kết nối Realtime";
                document.getElementById('cloudStatusBadge').style.borderColor = "#00d2ff";

                // Lắng nghe thay đổi thời gian thực: Bất cứ ai đang mở trang sẽ lập tức nhận dữ liệu mới!
                cloudDatabase.ref('deepsea_reef').on('value', snapshot => {
                    const cloudData = snapshot.val();
                    if (cloudData) {
                        siteData = cloudData;
                        localStorage.setItem(STORAGE_KEY, JSON.stringify(siteData));
                        renderAllCards();
                        renderNotice();
                        renderPlaylist();
                        document.getElementById('cloudStatusText').textContent = "Realtime Đã Đồng Bộ";
                    }
                });
            } catch (err) {
                console.warn("Chưa cấu hình Firebase Cloud:", err);
            }
        }

        function persistData() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(siteData));
            } catch (err) {
                console.error("Lỗi bộ nhớ:", err);
            }

            // Đồng bộ lên Đám Mây thời gian thực cho tất cả người xem
            if (isCloudConnected && cloudDatabase) {
                cloudDatabase.ref('deepsea_reef').set(siteData);
            }
        }

        function openCloudConfigModal() {
            document.getElementById('firebaseDbUrlInput').value = localStorage.getItem(FIREBASE_URL_KEY) || '';
            document.getElementById('cloudConfigModal').classList.add('active');
        }

        function closeCloudConfigModal() {
            document.getElementById('cloudConfigModal').classList.remove('active');
        }

        function saveCloudConfig() {
            const url = document.getElementById('firebaseDbUrlInput').value.trim();
            if (url) {
                localStorage.setItem(FIREBASE_URL_KEY, url);
                initCloudSync();
                persistData();
                showToast("✨ Đã kích hoạt đồng bộ thời gian thực!");
            }
            closeCloudConfigModal();
        }

        // ================== XUẤT FILE WEB MỚI (1-CLICK EXPORT) ==================
        // Người dùng có thể xuất file html đã nhúng sẵn dữ liệu mới để ai mở cũng thấy cập nhật
        function exportUpdatedWebsite() {
            const currentHtml = document.documentElement.outerHTML;
            // Nhúng dữ liệu hiện tại làm defaultData trong file xuất ra
            const regex = /const defaultData = \{[\s\S]*?\};\s*\/\/ Khởi tạo bộ nhớ/m;
            const updatedCode = currentHtml.replace(regex, `const defaultData = ${JSON.stringify(siteData, null, 4)};\n        // Khởi tạo bộ nhớ`);

            const blob = new Blob([`<!DOCTYPE html>\n${updatedCode}`], { type: 'text/html;charset=utf-8' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = 'index.html';
            a.click();
            showToast("📁 Đã xuất file web mới nhất!");
        }

        // ================== THÔNG BÁO DẠ QUANG (TOAST) ==================
        function showToast(msg) {
            let toast = document.getElementById('customToast');
            if (!toast) {
                toast = document.createElement('div');
                toast.id = 'customToast';
                toast.style.cssText = `
                    position: fixed;
                    top: 25px;
                    left: 50%;
                    transform: translateX(-50%) translateY(-20px);
                    background: rgba(10, 25, 54, 0.95);
                    color: #00d2ff;
                    border: 1px solid #00d2ff;
                    box-shadow: 0 0 20px rgba(0, 210, 255, 0.45);
                    padding: 10px 24px;
                    border-radius: 30px;
                    font-weight: 700;
                    font-size: 0.95rem;
                    z-index: 999999;
                    opacity: 0;
                    pointer-events: none;
                    transition: all 0.3s ease;
                    backdrop-filter: blur(12px);
                `;
                document.body.appendChild(toast);
            }
            toast.textContent = msg;
            toast.style.opacity = '1';
            toast.style.transform = 'translateX(-50%) translateY(0)';
            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateX(-50%) translateY(-20px)';
            }, 2200);
        }

        // ================== HÀM CHỌN NHẠC TỪ ALBUM / TỆP CỦA MÁY ==================
        function triggerDeviceSongPicker() {
            if (!isEditing) {
                const pass = prompt("Nhập mật khẩu (2512) để thêm nhạc:");
                if (pass !== "2512") {
                    if (pass !== null) alert("❌ Mật khẩu không đúng!");
                    return;
                }
                isEditing = true;
                document.body.classList.add('is-editing');
                gearBtn.classList.add('active');
            }
            document.getElementById('songFileInput').click();
        }

        function handleDeviceSongUpload(event) {
            const file = event.target.files[0];
            if (!file) return;

            // Đọc tên file và loại bỏ đuôi mở rộng
            let cleanName = file.name.replace(/\.[^/.]+$/, "");
            let artist = "Nhạc từ thiết bị";

            if (cleanName.includes("-")) {
                const parts = cleanName.split("-");
                artist = parts[0].trim();
                cleanName = parts[1].trim();
            }

            // Tạo đường dẫn blob âm thanh trực tiếp phát ngay lập tức
            const blobUrl = URL.createObjectURL(file);

            // Chuyển sang Base64 để lưu vĩnh viễn
            const reader = new FileReader();
            reader.onload = function(e) {
                const songDataUrl = e.target.result;
                siteData.playlist.push({
                    title: cleanName,
                    artist: artist,
                    src: songDataUrl
                });

                persistData();
                renderPlaylist();

                if (siteData.playlist.length === 1) {
                    loadTrack(0);
                }

                showToast(`Đã thêm bài: "${cleanName}"!`);
            };
            reader.readAsDataURL(file);
        }

        // ================== HÀM XỬ LÝ ẢNH TỪ ALBUM MÁY & NÉN CANVAS ==================
        function handleDeviceImageSelect(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    let width = img.width;
                    let height = img.height;
                    const maxDim = 700;

                    if (width > height && width > maxDim) {
                        height = Math.round((height * maxDim) / width);
                        width = maxDim;
                    } else if (height > maxDim) {
                        width = Math.round((width * maxDim) / height);
                        height = maxDim;
                    }

                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);

                    const optimizedDataUrl = canvas.toDataURL('image/jpeg', 0.82);
                    currentSelectedBase64 = optimizedDataUrl;
                    document.getElementById('formImgPreview').src = optimizedDataUrl;
                    document.getElementById('formImgUrl').value = '';
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        function handleManualUrlInput(event) {
            const url = event.target.value.trim();
            if (url) {
                currentSelectedBase64 = url;
                document.getElementById('formImgPreview').src = url;
            }
        }

        // ================== BÁNH RĂNG KÉO THẢ & BẢO MẬT (2512) ==================
        const gearBtn = document.getElementById('gearEditBtn');
        let isDraggingGear = false;
        let hasMovedGear = false;
        let startX, startY, origLeft, origTop;

        function onGearStart(e) {
            isDraggingGear = true;
            hasMovedGear = false;
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;
            startX = clientX;
            startY = clientY;

            const rect = gearBtn.getBoundingClientRect();
            origLeft = rect.left;
            origTop = rect.top;
            gearBtn.style.transition = 'none';
        }

        function onGearMove(e) {
            if (!isDraggingGear) return;
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;

            const dx = clientX - startX;
            const dy = clientY - startY;

            if (Math.abs(dx) > 5 || Math.abs(dy) > 5) hasMovedGear = true;

            let newX = origLeft + dx;
            let newY = origTop + dy;

            const maxX = window.innerWidth - gearBtn.offsetWidth - 10;
            const maxY = window.innerHeight - gearBtn.offsetHeight - 10;
            newX = Math.max(10, Math.min(newX, maxX));
            newY = Math.max(10, Math.min(newY, maxY));

            gearBtn.style.left = newX + 'px';
            gearBtn.style.top = newY + 'px';
            gearBtn.style.right = 'auto';
        }

        function onGearEnd() {
            if (!isDraggingGear) return;
            isDraggingGear = false;
            gearBtn.style.transition = '';

            if (!hasMovedGear) handleGearClick();
        }

        gearBtn.addEventListener('mousedown', onGearStart);
        window.addEventListener('mousemove', onGearMove);
        window.addEventListener('mouseup', onGearEnd);

        gearBtn.addEventListener('touchstart', onGearStart, { passive: true });
        window.addEventListener('touchmove', onGearMove, { passive: true });
        window.addEventListener('touchend', onGearEnd);

        function handleGearClick() {
            if (isEditing) {
                isEditing = false;
                document.body.classList.remove('is-editing');
                gearBtn.classList.remove('active');
                showToast("Đã khóa chế độ chỉnh sửa!");
            } else {
                document.getElementById('adminPasswordInput').value = '';
                document.getElementById('passwordModal').classList.add('active');
                setTimeout(() => document.getElementById('adminPasswordInput').focus(), 100);
            }
        }

        function closePasswordModal() {
            document.getElementById('passwordModal').classList.remove('active');
        }

        function verifyAdminPassword() {
            const pass = document.getElementById('adminPasswordInput').value.trim();
            if (pass === "2512") {
                isEditing = true;
                document.body.classList.add('is-editing');
                gearBtn.classList.add('active');
                closePasswordModal();
                showToast("✨ Đã mở khóa quyền chỉnh sửa!");
            } else {
                alert("❌ Mật khẩu không đúng! Vui lòng thử lại.");
                document.getElementById('adminPasswordInput').value = '';
                document.getElementById('adminPasswordInput').focus();
            }
        }

        document.getElementById('adminPasswordInput').addEventListener('keyup', (e) => {
            if (e.key === 'Enter') verifyAdminPassword();
        });

        // ================== HỆ THỐNG PHÁT NHẠC ==================
        function loadTrack(index) {
            if (!siteData.playlist || siteData.playlist.length === 0) {
                document.getElementById('trackTitle').textContent = "Chưa có bài hát";
                document.getElementById('trackArtist').textContent = "Danh sách trống";
                audio.pause();
                audio.src = "";
                renderPlaylist();
                return;
            }

            currentSongIndex = (index + siteData.playlist.length) % siteData.playlist.length;
            const song = siteData.playlist[currentSongIndex];

            document.getElementById('trackTitle').textContent = song.title;
            document.getElementById('trackArtist').textContent = song.artist || "Playlist website";

            audio.src = song.src;
            renderPlaylist();
        }

        function togglePlay() {
            if (!siteData.playlist || siteData.playlist.length === 0) return;
            if (audio.paused) {
                audio.play().then(() => {
                    document.getElementById('playIcon').className = "fa-solid fa-pause";
                }).catch(e => console.log(e));
            } else {
                audio.pause();
                document.getElementById('playIcon').className = "fa-solid fa-play";
            }
        }

        function nextTrack() {
            if (!siteData.playlist || siteData.playlist.length === 0) return;
            loadTrack(currentSongIndex + 1);
            audio.play().then(() => {
                document.getElementById('playIcon').className = "fa-solid fa-pause";
            }).catch(e => console.log(e));
        }

        function prevTrack() {
            if (!siteData.playlist || siteData.playlist.length === 0) return;
            loadTrack(currentSongIndex - 1);
            audio.play().then(() => {
                document.getElementById('playIcon').className = "fa-solid fa-pause";
            }).catch(e => console.log(e));
        }

        audio.addEventListener('ended', nextTrack);

        function togglePlaylistModal() {
            document.getElementById('playlistModal').classList.toggle('active');
        }

        function renderPlaylist() {
            const container = document.getElementById('playlistContainer');
            container.innerHTML = '';

            if (!siteData.playlist || siteData.playlist.length === 0) {
                container.innerHTML = '<div style="text-align:center; padding:15px; color:var(--text-sub); font-size:0.85rem;">Danh sách đang trống!</div>';
                return;
            }

            siteData.playlist.forEach((song, idx) => {
                const item = document.createElement('div');
                item.className = `song-item ${idx === currentSongIndex ? 'current' : ''}`;

                item.innerHTML = `
                    <div class="song-item-info" onclick="selectAndPlay(${idx})">
                        <i class="fa-solid fa-music" style="font-size:0.8rem; opacity:0.8;"></i>
                        <div class="song-titles">
                            <span class="song-title-text">${song.title}</span>
                            <span class="song-artist-text">${song.artist}</span>
                        </div>
                    </div>
                    <button class="btn-delete-song" onclick="deleteSong(event, ${idx})" title="Xoá bài này">
                        <i class="fa-solid fa-trash-can"></i>
                    </button>
                `;
                container.appendChild(item);
            });
        }

        function selectAndPlay(index) {
            loadTrack(index);
            audio.play().then(() => {
                document.getElementById('playIcon').className = "fa-solid fa-pause";
            }).catch(e => console.log(e));
        }

        // ================== HÀM XOÁ NHẠC VĨNH VIỄN ==================
        function deleteSong(event, index) {
            if (event) {
                event.preventDefault();
                event.stopPropagation();
            }

            if (!isEditing) {
                const pass = prompt("Nhập mật khẩu (2512) để xác nhận xoá bài hát này:");
                if (pass !== "2512") {
                    if (pass !== null) alert("❌ Mật khẩu không đúng!");
                    return;
                }
                isEditing = true;
                document.body.classList.add('is-editing');
                gearBtn.classList.add('active');
            }

            const removedSong = siteData.playlist.splice(index, 1)[0];
            persistData();

            if (siteData.playlist.length === 0) {
                currentSongIndex = 0;
                audio.pause();
                audio.src = "";
                document.getElementById('trackTitle').textContent = "Chưa có bài hát";
                document.getElementById('trackArtist').textContent = "Danh sách trống";
                document.getElementById('playIcon').className = "fa-solid fa-play";
            } else {
                if (index === currentSongIndex) {
                    currentSongIndex = currentSongIndex % siteData.playlist.length;
                    loadTrack(currentSongIndex);
                    audio.play().catch(e => console.log(e));
                } else if (index < currentSongIndex) {
                    currentSongIndex--;
                }
            }

            renderPlaylist();
            showToast(`Đã xoá bài: "${removedSong ? removedSong.title : ''}"!`);
        }

        // ================== QUẢN LÝ THÔNG BÁO Ở MỤC CHARACTER ==================
        function renderNotice() {
            const notice = siteData.notice || defaultData.notice;
            const banner = document.getElementById('charNoticeBanner');

            if (!notice.active) {
                banner.style.display = 'none';
                return;
            }
            banner.style.display = 'block';
            document.getElementById('noticeContentText').textContent = notice.content;
            document.getElementById('noticeTagText').textContent = notice.tag || "Thông báo từ rạn sứa";
            document.getElementById('noticeDateText').textContent = notice.date || "";
        }

        function openNoticeModal() {
            const notice = siteData.notice || defaultData.notice;
            document.getElementById('formNoticeContent').value = notice.content;
            document.getElementById('formNoticeTag').value = notice.tag || '';
            document.getElementById('formNoticeDate').value = notice.date || '';
            document.getElementById('formNoticeActive').value = notice.active ? "true" : "false";
            document.getElementById('noticeModal').classList.add('active');
        }

        function closeNoticeModal() {
            document.getElementById('noticeModal').classList.remove('active');
        }

        function saveNoticeData() {
            siteData.notice = {
                content: document.getElementById('formNoticeContent').value.trim() || 'Chưa có nội dung thông báo.',
                tag: document.getElementById('formNoticeTag').value.trim() || 'Thông báo',
                date: document.getElementById('formNoticeDate').value.trim() || 'Hôm nay',
                active: document.getElementById('formNoticeActive').value === "true"
            };
            persistData();
            renderNotice();
            closeNoticeModal();
            showToast("Đã cập nhật thông báo!");
        }

        // ================== HỒ SƠ CHI TIẾT NHÂN VẬT ==================
        function openCharDetail(index) {
            const char = siteData.character[index];
            if (!char) return;

            document.querySelectorAll('.sub-layer').forEach(l => l.classList.remove('active'));

            document.getElementById('detailImg').src = char.img;
            document.getElementById('detailName').textContent = char.title;
            document.getElementById('detailBio').textContent = char.detailBio || char.desc;

            const directLinkBox = document.getElementById('detailDirectLink');
            directLinkBox.href = char.link || '#';
            document.getElementById('detailLinkLabel').textContent = char.linkBoxLabel || `Truy cập liên kết: ${char.title}`;
            document.getElementById('detailLinkUrl').textContent = char.link || 'Chưa thiết lập liên kết';

            document.getElementById('layer-char-detail').classList.add('active');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function backToCharList() {
            document.getElementById('layer-char-detail').classList.remove('active');
            document.getElementById('layer-character').classList.add('active');
        }

        // ================== MENU & CARD ==================
        function switchLayer(catKey) {
            document.getElementById('layer-char-detail').classList.remove('active');
            document.querySelectorAll('.sub-layer').forEach(l => l.classList.remove('active'));
            document.querySelectorAll('.menu-btn').forEach(b => b.classList.remove('active'));

            const target = document.getElementById(`layer-${catKey}`);
            if(target) target.classList.add('active');

            const btn = document.getElementById(`btn-tab-${catKey}`);
            if(btn) btn.classList.add('active');
        }

        function renderAllCards() {
            ['character', 'commands', 'notes', 'contact'].forEach(cat => {
                const grid = document.getElementById(`grid-${cat}`);
                grid.innerHTML = '';

                siteData[cat].forEach((item, index) => {
                    const card = document.createElement('div');
                    card.className = 'card-item';

                    const actionBtn = (cat === 'character') 
                        ? `<button class="card-link" onclick="openCharDetail(${index})">${item.btnText || 'Xem hồ sơ nhân vật'} <i class="fa-solid fa-address-card"></i></button>`
                        : `<a href="${item.link}" target="_blank" class="card-link">${item.btnText || 'Truy cập'} <i class="fa-solid fa-arrow-right"></i></a>`;

                    card.innerHTML = `
                        <div class="card-edit-overlay">
                            <button class="action-icon-btn edit" onclick="openEditModal('${cat}', ${index})"><i class="fa-solid fa-pen"></i></button>
                            <button class="action-icon-btn delete" onclick="deleteCard('${cat}', ${index})"><i class="fa-solid fa-trash"></i></button>
                        </div>
                        <img class="card-img" src="${item.img}" alt="${item.title}">
                        <div class="card-body">
                            <h3 class="card-title">${item.title}</h3>
                            <p class="card-desc">${item.desc}</p>
                            ${actionBtn}
                        </div>
                    `;
                    grid.appendChild(card);
                });
            });
        }

        function enterReefAndPlayMusic() {
            document.getElementById('layer-1').classList.add('hidden');
            audio.play().then(() => {
                document.getElementById('playIcon').className = "fa-solid fa-pause";
            }).catch(e => console.log(e));
        }

        function exitToPortal() {
            document.getElementById('layer-1').classList.remove('hidden');
        }

        // ================== SỬA & XOÁ THẺ ==================
        function openAddModal(cat) {
            document.getElementById('modalHeading').textContent = "Thêm mục mới";
            document.getElementById('formCategory').value = cat;
            document.getElementById('formIndex').value = -1;
            document.getElementById('formTitle').value = '';
            
            currentSelectedBase64 = 'https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=600&q=80';
            document.getElementById('formImgPreview').src = currentSelectedBase64;
            document.getElementById('formImgUrl').value = '';

            document.getElementById('formDesc').value = '';
            document.getElementById('formDetailBio').value = '';
            document.getElementById('formLink').value = 'https://';
            document.getElementById('formBtnText').value = cat === 'character' ? 'Xem hồ sơ nhân vật' : 'Truy cập';

            document.getElementById('groupDetailBio').style.display = (cat === 'character') ? 'block' : 'none';
            document.getElementById('editModal').classList.add('active');
        }

        function openEditModal(cat, idx) {
            const item = siteData[cat][idx];
            document.getElementById('modalHeading').textContent = "Chỉnh sửa mục";
            document.getElementById('formCategory').value = cat;
            document.getElementById('formIndex').value = idx;
            document.getElementById('formTitle').value = item.title;

            currentSelectedBase64 = item.img || 'https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=600&q=80';
            document.getElementById('formImgPreview').src = currentSelectedBase64;
            document.getElementById('formImgUrl').value = item.img.startsWith('data:') ? '' : item.img;

            document.getElementById('formDesc').value = item.desc;
            document.getElementById('formDetailBio').value = item.detailBio || '';
            document.getElementById('formLink').value = item.link;
            document.getElementById('formBtnText').value = item.btnText;

            document.getElementById('groupDetailBio').style.display = (cat === 'character') ? 'block' : 'none';
            document.getElementById('editModal').classList.add('active');
        }

        function closeModal() {
            document.getElementById('editModal').classList.remove('active');
        }

        function saveCardData() {
            const cat = document.getElementById('formCategory').value;
            const index = parseInt(document.getElementById('formIndex').value);

            const finalImage = currentSelectedBase64 || 'https://images.unsplash.com/photo-1544551763-46a013bb70d5?auto=format&fit=crop&w=600&q=80';

            const newItem = {
                title: document.getElementById('formTitle').value.trim() || 'Chưa đặt tên',
                img: finalImage,
                desc: document.getElementById('formDesc').value.trim() || 'Mô tả tóm tắt...',
                detailBio: document.getElementById('formDetailBio').value.trim() || document.getElementById('formDesc').value.trim(),
                link: document.getElementById('formLink').value.trim() || '#',
                btnText: document.getElementById('formBtnText').value.trim() || 'Truy cập',
                linkBoxLabel: `Nhấn vào đây để xem liên kết của ${document.getElementById('formTitle').value.trim()}`
            };

            if (index === -1) {
                siteData[cat].push(newItem);
            } else {
                siteData[cat][index] = newItem;
            }

            persistData();
            renderAllCards();
            closeModal();
            showToast("Đã lưu thành công!");
        }

        function deleteCard(cat, idx) {
            const removed = siteData[cat].splice(idx, 1)[0];
            persistData();
            renderAllCards();
            showToast(`Đã xoá thẻ "${removed ? removed.title : ''}"!`);
        }

        function setTheme(t) {
            document.documentElement.setAttribute('data-theme', t);
            localStorage.setItem('jelly_theme_mode_v7', t);
        }

        // ================== KHỞI TẠO ==================
        window.addEventListener('DOMContentLoaded', () => {
            const t = localStorage.getItem('jelly_theme_mode_v7') || 'navy';
            document.documentElement.setAttribute('data-theme', t);
            renderAllCards();
            renderNotice();
            loadTrack(0);
            initCloudSync(); // Kích hoạt kết nối thời gian thực nếu đã cấu hình
        });

        function createBubble() {
            const b = document.createElement('div');
            b.classList.add('bubble');
            const s = Math.random() * 30 + 10 + 'px';
            b.style.width = s; b.style.height = s;
            b.style.left = Math.random() * 100 + 'vw';
            b.style.animationDuration = Math.random() * 6 + 6 + 's';
            document.body.appendChild(b);
            setTimeout(() => b.remove(), 12000);
        }
        setInterval(createBubble, 1400);
    </script>
</body>
</html>
