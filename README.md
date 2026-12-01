<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>tiendungtravel - CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL</title>
    <meta name="description" content="CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL - Cho thuê xe du lịch, tự lái, hợp đồng, cưới hỏi, đưa đón sân bay 4 - 45 chỗ tại Hội An & Đà Nẵng. Hotline: 0905 494 974.">

    <!-- Ảnh thumbnail đại diện (Logo) khi chia sẻ link trang web lên Facebook, Zalo -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w256">
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="tiendungtravel">
    <meta property="og:title" content="tiendungtravel - CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL">
    <meta property="og:description" content="Dịch vụ cho thuê xe 4 - 45 chỗ đời mới, tự lái, đưa đón sân bay, xe cưới hỏi, hợp đồng uy tín tại Hội An - Đà Nẵng. Hotline: 0905 494 974.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="tiendungtravel - CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w1200">

    <!-- Font Inter & Font Awesome Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        /* =========================================================
           THIẾT LẬP MÀU SẮC THEO LOGO & PHONG CÁCH FLATSOME
           Dễ dàng đồng bộ vào Flatsome > Theme Options > Style
           ========================================================= */
        :root {
            --brand-primary: #0b4f8c;       /* Xanh dương đậm chủ đạo theo logo du lịch */
            --brand-primary-dark: #073866;  /* Xanh navy đậm cho hover & footer */
            --brand-accent: #f37021;        /* Cam vàng nổi bật cho nút CTA & giá KM */
            --brand-accent-hover: #d95d14;
            --brand-sale: #d92d20;          /* Đỏ badge giảm giá % Flatsome */
            --brand-bg-soft: #f4f7fb;
            --text-main: #1f2937;
            --text-muted: #526071;
            --border-light: #e5eaf0;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: var(--text-main);
            background-color: #ffffff;
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
        }

        /* =========================================================
           KHUNG CONTAINER CHUẨN:
           - Máy tính: Chiều ngang bằng 95% kích thước màn hình, căn giữa chuẩn
           - Điện thoại: 100% có padding gọn, không tràn viền hay lệch phải
           ========================================================= */
        .td-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }

        @media (min-width: 768px) {
            .td-container {
                width: 96%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        @media (min-width: 1024px) {
            .td-container {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* =========================================================
           HEADER 2 HÀNG FLATSOME:
           - Hàng trên: Logo gọn nhỏ + Tìm kiếm + Giỏ hàng (không nút gọi ngay)
           - Hàng dưới: Danh mục 1 hàng sắc nét, không xuống dòng tên danh mục
           ========================================================= */
        .site-header {
            position: sticky;
            top: 0;
            z-index: 60;
            background: #ffffff;
            box-shadow: 0 2px 12px rgba(7, 56, 102, 0.08);
            width: 100%;
        }

        .header-top-row {
            padding: 8px 0;
            border-bottom: 1px solid var(--border-light);
            background: #ffffff;
        }

        .brand-logo-img {
            height: 40px;
            width: auto;
            max-width: 150px;
            object-fit: contain;
            display: block;
            border-radius: 6px;
        }

        @media (min-width: 1024px) {
            .brand-logo-img {
                height: 46px;
                max-width: 170px;
            }
        }

        /* Hàng dưới: Thanh danh mục máy tính */
        .header-nav-bar {
            background: var(--brand-primary);
            width: 100%;
        }

        .desktop-nav-list {
            display: flex;
            align-items: center;
            justify-content: center;
            flex-wrap: nowrap;
            list-style: none;
            margin: 0;
            padding: 0;
            gap: 4px;
        }

        @media (min-width: 1200px) {
            .desktop-nav-list {
                gap: 10px;
            }
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            padding: 11px 12px;
            color: #ffffff;
            font-size: 13px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.01em;
            white-space: nowrap; /* Đảm bảo tên danh mục không bao giờ bị xuống dòng */
            text-decoration: none;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 6px;
        }

        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 13.5px;
                padding: 11px 15px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-item.active > .desktop-nav-link {
            background-color: rgba(255, 255, 255, 0.14);
            color: #ffd089;
        }

        /* Dropdown Flatsome gọn đẹp */
        .desktop-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #ffffff;
            border-radius: 0 0 10px 10px;
            box-shadow: 0 12px 28px rgba(7, 56, 102, 0.16);
            border: 1px solid var(--border-light);
            border-top: 3px solid var(--brand-accent);
            padding: 6px 0;
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 80;
            list-style: none;
        }

        .desktop-nav-item:hover .desktop-dropdown,
        .desktop-nav-item:focus-within .desktop-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .desktop-dropdown a {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 9px 16px;
            color: var(--text-main);
            font-size: 13px;
            font-weight: 500;
            white-space: nowrap;
            text-decoration: none;
            transition: all 0.15s ease;
        }

        .desktop-dropdown a:hover {
            background-color: var(--brand-bg-soft);
            color: var(--brand-primary);
            padding-left: 20px;
        }

        /* Thanh danh mục phụ dạng cuộn mượt trên mobile */
        .mobile-quick-nav {
            display: flex;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
            scrollbar-width: none;
            gap: 6px;
            padding: 8px 10px;
            background: var(--brand-primary);
        }

        .mobile-quick-nav::-webkit-scrollbar {
            display: none;
        }

        .mobile-quick-nav a {
            flex-shrink: 0;
            white-space: nowrap;
            color: #ffffff;
            font-size: 12px;
            font-weight: 600;
            padding: 5px 10px;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.13);
            text-decoration: none;
        }

        .mobile-quick-nav a:active {
            background: var(--brand-accent);
        }

        /* Thanh danh mục nhanh trên trang chủ - chữ nhỏ gọn, không xuống dòng tên danh mục */
        .home-category-strip {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 6px;
        }

        .home-cat-chip {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            padding: 6px 12px;
            font-size: 12px;
            font-weight: 600;
            white-space: nowrap; /* Không bao giờ ngắt dòng bên trong tên danh mục */
            border-radius: 999px;
            background: #ffffff;
            color: var(--brand-primary);
            border: 1px solid #d5e2f0;
            text-decoration: none;
            transition: all 0.2s ease;
        }

        @media (min-width: 1024px) {
            .home-cat-chip {
                font-size: 12.5px;
                padding: 6px 13px;
            }
        }

        .home-cat-chip:hover,
        .home-cat-chip.active {
            background: var(--brand-primary);
            color: #ffffff;
            border-color: var(--brand-primary);
        }

        /* =========================================================
           BANNER SLIDER TỰ TRƯỢT 3 GIÂY - TỐI ƯU MOBILE & DESKTOP
           ========================================================= */
        .hero-slider-wrap {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 12px;
            background-color: #0b3a66;
            box-shadow: 0 6px 20px rgba(7, 56, 102, 0.12);
        }

        .hero-slides-track {
            display: flex;
            width: 100%;
            transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hero-slide {
            min-width: 100%;
            width: 100%;
            position: relative;
            aspect-ratio: 16 / 8;
        }

        @media (min-width: 768px) {
            .hero-slide {
                aspect-ratio: 16 / 6;
            }
        }

        @media (min-width: 1280px) {
            .hero-slide {
                aspect-ratio: 21 / 7.4;
                max-height: 460px;
            }
        }

        .hero-slide img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center;
            display: block;
        }

        .slider-arrow {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: rgba(11, 79, 140, 0.65);
            color: #ffffff;
            border: 1px solid rgba(255, 255, 255, 0.4);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 10;
            transition: background 0.2s ease;
        }

        .slider-arrow:hover {
            background: var(--brand-accent);
        }

        .slider-dots {
            position: absolute;
            bottom: 10px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 8px;
            z-index: 10;
        }

        .slider-dot {
            width: 10px;
            height: 10px;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.55);
            border: none;
            cursor: pointer;
            padding: 0;
            transition: all 0.25s ease;
        }

        .slider-dot.active {
            width: 26px;
            background: var(--brand-accent);
        }

        /* =========================================================
           TIÊU ĐỀ SECTION CHUẨN FLATSOME (SECTION TITLE CENTER)
           ========================================================= */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 18px;
            text-align: center;
        }

        .flatsome-section-title::before,
        .flatsome-section-title::after {
            content: "";
            flex: 1;
            height: 2px;
            background: linear-gradient(90deg, transparent, #d5e2f0);
        }

        .flatsome-section-title::after {
            background: linear-gradient(90deg, #d5e2f0, transparent);
        }

        .flatsome-section-title h2 {
            font-size: 16px;
            font-weight: 800;
            color: var(--brand-primary);
            text-transform: uppercase;
            letter-spacing: 0.02em;
            margin: 0;
            line-height: 1.3;
        }

        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 21px;
            }
        }

        /* =========================================================
           LƯỚI SẢN PHẨM & DỊCH VỤ:
           - Mobile: 2 cột đều nhau, tên hiển thị đủ chữ, không tràn viền
           - Góc trên bên trái sản phẩm: Badge giảm giá % chuẩn Flatsome
           ========================================================= */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 10px;
        }

        @media (min-width: 768px) {
            .product-grid {
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 16px;
            }
        }

        @media (min-width: 1024px) {
            .product-grid.cols-4 {
                grid-template-columns: repeat(4, minmax(0, 1fr));
                gap: 18px;
            }
            .product-grid.cols-3 {
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 18px;
            }
        }

        .product-card {
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-radius: 10px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
            min-width: 0; /* Chống tràn grid */
        }

        .product-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px rgba(11, 79, 140, 0.12);
            border-color: #bdd4ec;
        }

        .product-thumb-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            background-color: #eef3f8;
            overflow: hidden;
        }

        .product-thumb-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
            transition: transform 0.35s ease;
        }

        .product-card:hover .product-thumb-wrap img {
            transform: scale(1.04);
        }

        /* Badge giảm giá % góc trên bên trái sản phẩm */
        .discount-badge-tl {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            background-color: var(--brand-sale);
            color: #ffffff;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 6px;
            box-shadow: 0 2px 6px rgba(217, 45, 32, 0.35);
        }

        @media (min-width: 768px) {
            .discount-badge-tl {
                font-size: 12px;
                padding: 6px 9px;
            }
        }

        .product-body {
            padding: 10px;
            display: flex;
            flex-direction: column;
            flex: 1;
            min-width: 0;
        }

        @media (min-width: 768px) {
            .product-body {
                padding: 14px;
            }
        }

        /* Tên sản phẩm: hiển thị đầy đủ, không cắt chữ, không tràn viền trên mobile */
        .product-title {
            font-size: 12.5px;
            font-weight: 600;
            color: #162436;
            line-height: 1.4;
            margin: 0 0 8px 0;
            white-space: normal;
            overflow-wrap: break-word;
            word-break: normal;
            cursor: pointer;
            transition: color 0.15s ease;
        }

        .product-title:hover {
            color: var(--brand-primary);
        }

        @media (min-width: 768px) {
            .product-title {
                font-size: 14.5px;
            }
        }

        .price-block {
            margin-top: auto;
            display: flex;
            flex-wrap: wrap;
            align-items: baseline;
            gap: 5px;
            margin-bottom: 10px;
        }

        .price-old {
            font-size: 11px;
            color: #8b98a8;
            text-decoration: line-through;
        }

        .price-new {
            font-size: 13.5px;
            font-weight: 800;
            color: var(--brand-sale);
        }

        @media (min-width: 768px) {
            .price-old {
                font-size: 12.5px;
            }
            .price-new {
                font-size: 16px;
            }
        }

        /* Card dịch vụ */
        .service-card {
            background: #ffffff;
            border: 1px solid var(--border-light);
            border-radius: 10px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            text-decoration: none;
            min-width: 0;
        }

        .service-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(11, 79, 140, 0.12);
        }

        .service-card-title {
            padding: 10px 8px;
            text-align: center;
            font-size: 12.5px;
            font-weight: 700;
            color: var(--brand-primary);
            line-height: 1.38;
            overflow-wrap: break-word;
        }

        @media (min-width: 768px) {
            .service-card-title {
                padding: 12px 10px;
                font-size: 14px;
            }
        }

        /* =========================================================
           BẢNG GIÁ THUÊ XE (GỌN, CUỘN NGANG TRONG KHUNG KHÔNG TRÀN TRANG)
           ========================================================= */
        .pricing-tab-btn {
            padding: 8px 14px;
            font-size: 12.5px;
            font-weight: 600;
            border-radius: 8px;
            border: 1px solid #d5e2f0;
            background: #ffffff;
            color: var(--brand-primary);
            cursor: pointer;
            white-space: nowrap;
            transition: all 0.2s ease;
        }

        .pricing-tab-btn.active {
            background: var(--brand-primary);
            color: #ffffff;
            border-color: var(--brand-primary);
        }

        .price-table-wrap {
            width: 100%;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
            border: 1px solid var(--border-light);
            border-radius: 10px;
            background: #ffffff;
        }

        .price-table {
            width: 100%;
            border-collapse: collapse;
            min-width: 520px;
            font-size: 13px;
        }

        .price-table th {
            background: var(--brand-primary);
            color: #ffffff;
            font-weight: 700;
            text-align: left;
            padding: 11px 12px;
            white-space: nowrap;
        }

        .price-table td {
            padding: 10px 12px;
            border-bottom: 1px solid var(--border-light);
            color: var(--text-main);
        }

        .price-table tbody tr:nth-child(even) {
            background-color: #f8fafd;
        }

        /* =========================================================
           NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE
           Tương thích mượt cả máy tính và điện thoại, không che nội dung
           ========================================================= */
        .floating-contact-dock {
            position: fixed;
            right: 12px;
            bottom: 16px;
            z-index: 70;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        @media (min-width: 768px) {
            .floating-contact-dock {
                right: 18px;
                bottom: 24px;
                gap: 12px;
            }
        }

        .float-btn {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            height: 44px;
            padding: 0 12px;
            border-radius: 999px;
            color: #ffffff;
            font-size: 13px;
            font-weight: 700;
            text-decoration: none;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            position: relative;
        }

        .float-btn:hover {
            transform: translateY(-2px) scale(1.03);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.28);
        }

        .float-btn-zalo {
            background: linear-gradient(135deg, #0084ff, #0068ff);
        }

        .float-btn-fb {
            background: linear-gradient(135deg, #1877f2, #0d5bd9);
        }

        .float-btn-phone {
            background: linear-gradient(135deg, #f37021, #e03c1f);
            animation: softPulse 2.2s infinite;
        }

        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(243, 112, 33, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(243, 112, 33, 0); }
            100% { box-shadow: 0 0 0 0 rgba(243, 112, 33, 0); }
        }

        .float-btn-label {
            display: none;
        }

        @media (min-width: 768px) {
            .float-btn-label {
                display: inline;
                white-space: nowrap;
            }
        }

        @media (max-width: 767px) {
            .float-btn {
                width: 46px;
                height: 46px;
                padding: 0;
                justify-content: center;
            }
        }

        /* =========================================================
           DRAWER MENU MOBILE & GIỎ HÀNG
           ========================================================= */
        .drawer-overlay {
            position: fixed;
            inset: 0;
            background: rgba(10, 24, 42, 0.52);
            z-index: 90;
            opacity: 0;
            visibility: hidden;
            transition: all 0.25s ease;
        }

        .drawer-overlay.open {
            opacity: 1;
            visibility: visible;
        }

        .drawer-panel-left {
            position: fixed;
            top: 0;
            left: 0;
            bottom: 0;
            width: 85%;
            max-width: 310px;
            background: #ffffff;
            z-index: 100;
            transform: translateX(-100%);
            transition: transform 0.28s ease;
            display: flex;
            flex-direction: column;
            overflow-y: auto;
        }

        .drawer-panel-left.open {
            transform: translateX(0);
        }

        .drawer-panel-right {
            position: fixed;
            top: 0;
            right: 0;
            bottom: 0;
            width: 90%;
            max-width: 380px;
            background: #ffffff;
            z-index: 100;
            transform: translateX(100%);
            transition: transform 0.28s ease;
            display: flex;
            flex-direction: column;
        }

        .drawer-panel-right.open {
            transform: translateX(0);
        }

        /* Toast thông báo thay thế hoàn toàn cho alert() */
        .toast-box {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%) translateY(-20px);
            background: #0b4f8c;
            color: #ffffff;
            padding: 12px 18px;
            border-radius: 10px;
            font-size: 13.5px;
            font-weight: 600;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.22);
            z-index: 140;
            opacity: 0;
            visibility: hidden;
            transition: all 0.25s ease;
            max-width: 92%;
            text-align: center;
        }

        .toast-box.show {
            opacity: 1;
            visibility: visible;
            transform: translateX(-50%) translateY(0);
        }
    </style>
</head>
<body>

    <!-- =========================================================
         HEADER FLATSOME 2 HÀNG:
         Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút gọi ngay)
         Hàng 2: Danh mục trang web (Desktop 1 hàng gọn, Mobile cuộn ngang + Drawer)
         ========================================================= -->
    <header class="site-header" id="top">
        <!-- Hàng trên: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="header-top-row">
            <div class="td-container flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button type="button" id="openMobileMenuBtn" aria-label="Mở danh mục" class="lg:hidden w-9 h-9 rounded-lg border border-slate-200 flex items-center justify-center text-[#0b4f8c] hover:bg-slate-50">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#top" class="flex items-center gap-2 no-underline" title="tiendungtravel - Công ty TNHH Dịch Vụ Du Lịch Tiến Dũng Travel">
                        <img
                            src="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w600"
                            alt="Logo Tiến Dũng Travel"
                            class="brand-logo-img"
                            data-drive-id="1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv"
                            data-fallback-text="TIEN DUNG TRAVEL"
                            onerror="handleDriveImgError(this)">
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-[13px] md:text-[14px] font-extrabold tracking-tight text-[#0b4f8c] uppercase">Tiến Dũng Travel</span>
                            <span class="text-[10.5px] font-medium text-slate-500">Hội An • Đà Nẵng</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm ở giữa/phải hàng trên -->
                <div class="relative flex-1 max-w-xl">
                    <form id="headerSearchForm" class="flex items-center w-full">
                        <input
                            type="text"
                            id="headerSearchInput"
                            placeholder="Tìm xe 4 chỗ, 7 chỗ, 16 chỗ, Limousine..."
                            autocomplete="off"
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm rounded-full border border-slate-300 bg-slate-50 focus:bg-white focus:outline-none focus:border-[#0b4f8c] transition">
                        <button type="submit" aria-label="Tìm kiếm xe" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-[#0b4f8c] hover:bg-[#f37021] text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </form>
                    <!-- Gợi ý kết quả tìm kiếm nhanh -->
                    <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-72 overflow-y-auto p-1.5"></div>
                </div>

                <!-- Nút Giỏ hàng / Danh sách đặt xe ở hàng trên -->
                <div class="flex items-center shrink-0">
                    <button type="button" id="openCartBtn" class="relative inline-flex items-center gap-2 h-9 md:h-10 px-3 md:px-4 rounded-full bg-[#f4f7fb] hover:bg-[#0b4f8c] text-[#0b4f8c] hover:text-white border border-[#d5e2f0] font-semibold text-xs md:text-sm transition">
                        <i class="fa-solid fa-cart-shopping"></i>
                        <span class="hidden sm:inline">Giỏ xe</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full bg-[#f37021] text-white text-[11px] font-bold">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng dưới: Danh mục máy tính (Viết liền 1 hàng gọn gàng, không xuống dòng tên danh mục) -->
        <nav class="header-nav-bar hidden lg:block" aria-label="Danh mục chính">
            <div class="td-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item active">
                        <a href="#top" class="desktop-nav-link">Trang chủ</a>
                    </li>

                    <!-- Danh mục: Cho thuê xe -->
                    <li class="desktop-nav-item">
                        <a href="#xe-4-cho" class="desktop-nav-link">
                            <span>Cho thuê xe</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <ul class="desktop-dropdown">
                            <li><a href="#xe-4-cho" onclick="scrollAndHighlight('xe-4-cho')"><i class="fa-solid fa-car text-[#0b4f8c] text-xs"></i> Cho thuê xe 4 chỗ</a></li>
                            <li><a href="#xe-7-cho" onclick="scrollAndHighlight('xe-7-cho')"><i class="fa-solid fa-car-side text-[#0b4f8c] text-xs"></i> Cho thuê xe 7 chỗ</a></li>
                            <li><a href="#xe-hop-dong" onclick="scrollAndHighlight('xe-hop-dong', '16 chỗ')"><i class="fa-solid fa-van-shuttle text-[#0b4f8c] text-xs"></i> Cho thuê xe 16 chỗ</a></li>
                            <li><a href="#xe-hop-dong" onclick="scrollAndHighlight('xe-hop-dong', '29 chỗ')"><i class="fa-solid fa-bus text-[#0b4f8c] text-xs"></i> Cho thuê xe 29 chỗ</a></li>
                            <li><a href="#xe-hop-dong" onclick="scrollAndHighlight('xe-hop-dong', '35 chỗ')"><i class="fa-solid fa-bus-simple text-[#0b4f8c] text-xs"></i> Cho thuê xe 35 chỗ</a></li>
                            <li><a href="#xe-hop-dong" onclick="scrollAndHighlight('xe-hop-dong', '45 chỗ')"><i class="fa-solid fa-bus text-[#0b4f8c] text-xs"></i> Cho thuê xe 45 chỗ</a></li>
                        </ul>
                    </li>

                    <!-- Danh mục: Dịch vụ -->
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" class="desktop-nav-link">
                            <span>Dịch vụ</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <ul class="desktop-dropdown">
                            <li><a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe du lịch Đà Nẵng')"><i class="fa-solid fa-map-location-dot text-[#f37021] text-xs"></i> Cho thuê xe du lịch Đà Nẵng</a></li>
                            <li><a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe tự lái Đà Nẵng')"><i class="fa-solid fa-key text-[#f37021] text-xs"></i> Cho thuê xe tự lái Đà Nẵng</a></li>
                            <li><a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe điện Vinfast tự lái')"><i class="fa-solid fa-bolt text-[#f37021] text-xs"></i> Cho thuê xe điện Vinfast tự lái</a></li>
                            <li><a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe hợp đồng Đà Nẵng')"><i class="fa-solid fa-file-signature text-[#f37021] text-xs"></i> Cho thuê xe hợp đồng Đà Nẵng</a></li>
                            <li><a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe đám cưới Đà Nẵng')"><i class="fa-solid fa-heart text-[#f37021] text-xs"></i> Cho thuê xe đám cưới Đà Nẵng</a></li>
                            <li><a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe Limousine Đà Nẵng')"><i class="fa-solid fa-crown text-[#f37021] text-xs"></i> Cho thuê xe Limousine Đà Nẵng</a></li>
                        </ul>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">Bảng giá xe</a>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
                    </li>

                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Hàng dưới trên điện thoại: Thanh danh mục cuộn ngang gọn đẹp -->
        <nav class="mobile-quick-nav lg:hidden" aria-label="Danh mục nhanh trên điện thoại">
            <a href="#top">Trang chủ</a>
            <a href="#dich-vu">Dịch vụ</a>
            <a href="#xe-4-cho">Xe 4 chỗ</a>
            <a href="#xe-7-cho">Xe 7 chỗ</a>
            <a href="#xe-hop-dong">Xe 16-45 chỗ</a>
            <a href="#bang-gia">Bảng giá</a>
            <a href="#tin-tuc">Tin tức</a>
            <a href="#lien-he">Liên hệ</a>
        </nav>
    </header>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ (CẤU TRÚC UX BUILDER FLATSOME)
         ========================================================= -->
    <main class="w-full">

        <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT 3 GIÂY -->
        <section class="pt-3 pb-4 md:pt-4 md:pb-6 bg-[#f4f7fb]">
            <div class="td-container">
                <div class="hero-slider-wrap" id="heroSlider">
                    <div class="hero-slides-track" id="heroSlidesTrack">
                        <!-- Banner 1 -->
                        <div class="hero-slide">
                            <img
                                src="https://drive.google.com/thumbnail?id=1s5t8a5CgbAHBecpsFJnW59m2Ndwvu1K7&sz=w1600"
                                alt="Tiến Dũng Travel - Cho thuê xe du lịch Hội An Đà Nẵng"
                                data-drive-id="1s5t8a5CgbAHBecpsFJnW59m2Ndwvu1K7"
                                data-fallback-text="TIEN DUNG TRAVEL - CHO THUE XE DA NANG HOI AN"
                                onerror="handleDriveImgError(this)">
                        </div>
                        <!-- Banner 2 -->
                        <div class="hero-slide">
                            <img
                                src="https://drive.google.com/thumbnail?id=1hAbTE-m39Av4Iuu3xyWaelc6u-5cHSvd&sz=w1600"
                                alt="Tiến Dũng Travel - Dịch vụ xe 4 đến 45 chỗ đời mới"
                                data-drive-id="1hAbTE-m39Av4Iuu3xyWaelc6u-5cHSvd"
                                data-fallback-text="TIEN DUNG TRAVEL - XE DU LICH 4 - 45 CHO"
                                onerror="handleDriveImgError(this)">
                        </div>
                    </div>

                    <!-- Nút điều hướng slider -->
                    <button type="button" id="sliderPrevBtn" aria-label="Ảnh trước" class="slider-arrow left-2.5">
                        <i class="fa-solid fa-chevron-left text-xs"></i>
                    </button>
                    <button type="button" id="sliderNextBtn" aria-label="Ảnh tiếp theo" class="slider-arrow right-2.5">
                        <i class="fa-solid fa-chevron-right text-xs"></i>
                    </button>

                    <!-- Chấm chỉ báo 2 slide -->
                    <div class="slider-dots" id="sliderDots">
                        <button type="button" class="slider-dot active" data-index="0" aria-label="Banner 1"></button>
                        <button type="button" class="slider-dot" data-index="1" aria-label="Banner 2"></button>
                    </div>
                </div>

                <!-- Thanh danh mục lọc nhanh trên trang chủ (chữ nhỏ gọn, không xuống dòng từng mục) -->
                <div class="mt-3 md:mt-4 home-category-strip">
                    <a href="#xe-4-cho" class="home-cat-chip">Xe 4 chỗ</a>
                    <a href="#xe-7-cho" class="home-cat-chip">Xe 7 chỗ</a>
                    <a href="#xe-hop-dong" class="home-cat-chip">Xe 16 chỗ</a>
                    <a href="#xe-hop-dong" class="home-cat-chip">Xe 29 chỗ</a>
                    <a href="#xe-hop-dong" class="home-cat-chip">Xe 35 chỗ</a>
                    <a href="#xe-hop-dong" class="home-cat-chip">Xe 45 chỗ</a>
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe điện Vinfast tự lái')" class="home-cat-chip">Xe điện Vinfast tự lái</a>
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe Limousine Đà Nẵng')" class="home-cat-chip">Xe Limousine</a>
                    <a href="#bao-gia" class="home-cat-chip active">Nhận báo giá nhanh</a>
                </div>
            </div>
        </section>

        <!-- SECTION 2: GIỚI THIỆU NGẮN & 4 CAM KẾT (UX BUILDER ICON BOX 4 CỘT) -->
        <section class="py-6 md:py-8 bg-white border-b border-slate-100">
            <div class="td-container">
                <div class="text-center max-w-4xl mx-auto mb-5">
                    <h1 class="text-base sm:text-xl md:text-2xl font-extrabold text-[#0b4f8c] uppercase leading-snug">
                        CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL
                    </h1>
                    <p class="mt-1.5 text-xs sm:text-sm text-slate-600 leading-relaxed">
                        Chuyên cho thuê xe ô tô 4 chỗ, 7 chỗ, 16 chỗ, 29 chỗ, 35 chỗ, 45 chỗ đời mới tại <strong>Hội An – Đà Nẵng</strong> và các tỉnh miền Trung. Thủ tục nhanh gọn, giao xe tận nơi, giá trọn gói minh bạch.
                    </p>
                </div>

                <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 md:gap-4">
                    <div class="p-3 md:p-4 rounded-xl bg-[#f4f7fb] border border-[#e2ebf5] text-center">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-[#0b4f8c] text-white flex items-center justify-center text-base">
                            <i class="fa-solid fa-car-rear"></i>
                        </div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0b4f8c] mb-1">100% Xe Đời Mới</h3>
                        <p class="text-[11.5px] sm:text-xs text-slate-600 leading-snug">Xe sạch đẹp, bảo dưỡng định kỳ, điều hòa mát lạnh, đầy đủ tiện nghi.</p>
                    </div>
                    <div class="p-3 md:p-4 rounded-xl bg-[#f4f7fb] border border-[#e2ebf5] text-center">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-[#0b4f8c] text-white flex items-center justify-center text-base">
                            <i class="fa-solid fa-user-tie"></i>
                        </div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0b4f8c] mb-1">Tài Xế Chuyên Nghiệp</h3>
                        <p class="text-[11.5px] sm:text-xs text-slate-600 leading-snug">Lái xe nhiều năm kinh nghiệm, thông thạo tuyến Hội An – Đà Nẵng – Huế.</p>
                    </div>
                    <div class="p-3 md:p-4 rounded-xl bg-[#f4f7fb] border border-[#e2ebf5] text-center">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-[#f37021] text-white flex items-center justify-center text-base">
                            <i class="fa-solid fa-hand-holding-dollar"></i>
                        </div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0b4f8c] mb-1">Giá Trọn Gói Tốt Nhất</h3>
                        <p class="text-[11.5px] sm:text-xs text-slate-600 leading-snug">Báo giá rõ ràng, không phát sinh chi phí ẩn, ưu đãi đặt xe sớm.</p>
                    </div>
                    <div class="p-3 md:p-4 rounded-xl bg-[#f4f7fb] border border-[#e2ebf5] text-center">
                        <div class="w-10 h-10 mx-auto mb-2 rounded-full bg-[#f37021] text-white flex items-center justify-center text-base">
                            <i class="fa-solid fa-clock"></i>
                        </div>
                        <h3 class="text-xs sm:text-sm font-bold text-[#0b4f8c] mb-1">Hỗ Trợ 24/7 Tận Nơi</h3>
                        <p class="text-[11.5px] sm:text-xs text-slate-600 leading-snug">Đón tiễn đúng giờ tại sân bay Đà Nẵng, khách sạn Hội An, miễn phí nước suối.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: CÁC DỊCH VỤ CHO THUÊ XE Ô TÔ (8 DỊCH VỤ CHÍNH) -->
        <section id="dich-vu" class="py-7 md:py-10 bg-[#f4f7fb]">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Các Dịch Vụ Cho Thuê Xe Ô Tô Tại Tiến Dũng Travel</h2>
                </div>

                <!-- 8 ảnh dịch vụ Google Drive: 2 cột trên mobile, 4 cột trên máy tính -->
                <div class="product-grid cols-4" id="servicesGrid"></div>
            </div>
        </section>

        <!-- SECTION 4: MẪU XE Ô TÔ 4 CHỖ -->
        <section id="xe-4-cho" class="py-7 md:py-10 bg-white">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Mẫu Xe Ô Tô 4 Chỗ</h2>
                </div>
                <div class="product-grid cols-4" id="cars4Grid"></div>
            </div>
        </section>

        <!-- SECTION 5: MẪU XE Ô TÔ 7 CHỖ -->
        <section id="xe-7-cho" class="py-7 md:py-10 bg-[#f4f7fb]">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Mẫu Xe Ô Tô 7 Chỗ</h2>
                </div>
                <div class="product-grid cols-4" id="cars7Grid"></div>
            </div>
        </section>

        <!-- SECTION 6: XE TOUR, CƯỚI HỎI, ĐƯA ĐÓN, HỢP ĐỒNG (16 - 45 CHỖ) -->
        <section id="xe-hop-dong" class="py-7 md:py-10 bg-white">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Xe Tour, Cưới Hỏi, Đưa Đón, Hợp Đồng</h2>
                </div>
                <div class="product-grid cols-3" id="carsTourGrid"></div>
            </div>
        </section>

        <!-- SECTION 7: BẢNG GIÁ DỊCH VỤ THUÊ XE Ô TÔ (THEO MẪU HOPNHATTRAVEL) -->
        <section id="bang-gia" class="py-7 md:py-10 bg-[#f4f7fb]">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Bảng Giá Dịch Vụ Thuê Xe Ô Tô</h2>
                </div>

                <!-- Tab chuyển bảng giá gọn gàng -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-4">
                    <button type="button" class="pricing-tab-btn active" data-tab="hoian-dn">Đà Nẵng – Hội An</button>
                    <button type="button" class="pricing-tab-btn" data-tab="noithanh">Nội Thành Đà Nẵng</button>
                    <button type="button" class="pricing-tab-btn" data-tab="tulai">Bảng Giá Xe Tự Lái</button>
                    <button type="button" class="pricing-tab-btn" data-tab="ditinh">Đà Nẵng Đi Huế – Miền Trung</button>
                </div>

                <!-- Bảng giá 1: Đà Nẵng - Hội An -->
                <div class="pricing-panel" id="panel-hoian-dn">
                    <div class="price-table-wrap">
                        <table class="price-table">
                            <thead>
                                <tr>
                                    <th>Hành Trình</th>
                                    <th>ĐVT</th>
                                    <th>Xe 4 Chỗ</th>
                                    <th>Xe 7 Chỗ</th>
                                    <th>Xe 16 Chỗ</th>
                                    <th>Xe 29 Chỗ</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td class="font-medium">Sân bay Đà Nẵng ⇄ Hội An</td>
                                    <td>1 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">250.000₫</td>
                                    <td class="font-bold text-[#d92d20]">320.000₫</td>
                                    <td class="font-bold text-[#d92d20]">500.000₫</td>
                                    <td class="font-bold text-[#d92d20]">950.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Hội An (Khứ hồi trong ngày)</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">500.000₫</td>
                                    <td class="font-bold text-[#d92d20]">620.000₫</td>
                                    <td class="font-bold text-[#d92d20]">950.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.750.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng / Hội An ⇄ VinWonders Nam Hội An</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">850.000₫</td>
                                    <td class="font-bold text-[#d92d20]">950.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.300.000₫</td>
                                    <td class="font-bold text-[#d92d20]">2.000.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Rừng Dừa Bảy Mẫu – Hội An</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">600.000₫</td>
                                    <td class="font-bold text-[#d92d20]">750.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.100.000₫</td>
                                    <td class="font-bold text-[#d92d20]">2.100.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Cảng Cửa Đại (Cù Lao Chàm)</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">550.000₫</td>
                                    <td class="font-bold text-[#d92d20]">680.000₫</td>
                                    <td class="font-bold text-[#d92d20]">980.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.800.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Hội An / Đà Nẵng ⇄ Thánh Địa Mỹ Sơn</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">750.000₫</td>
                                    <td class="font-bold text-[#d92d20]">850.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.250.000₫</td>
                                    <td class="font-bold text-[#d92d20]">2.150.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Bảng giá 2: Nội thành Đà Nẵng -->
                <div class="pricing-panel hidden" id="panel-noithanh">
                    <div class="price-table-wrap">
                        <table class="price-table">
                            <thead>
                                <tr>
                                    <th>Hành Trình Nội Thành</th>
                                    <th>ĐVT</th>
                                    <th>Xe 4 Chỗ</th>
                                    <th>Xe 7 Chỗ</th>
                                    <th>Xe 16 Chỗ</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td class="font-medium">Đưa đón Sân bay Đà Nẵng ⇄ Khách sạn trung tâm</td>
                                    <td>1 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">120.000₫</td>
                                    <td class="font-bold text-[#d92d20]">150.000₫</td>
                                    <td class="font-bold text-[#d92d20]">350.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Bà Nà Hills</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">580.000₫</td>
                                    <td class="font-bold text-[#d92d20]">680.000₫</td>
                                    <td class="font-bold text-[#d92d20]">980.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Chùa Linh Ứng – Bán đảo Sơn Trà</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">300.000₫</td>
                                    <td class="font-bold text-[#d92d20]">350.000₫</td>
                                    <td class="font-bold text-[#d92d20]">550.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Ngũ Hành Sơn</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">290.000₫</td>
                                    <td class="font-bold text-[#d92d20]">350.000₫</td>
                                    <td class="font-bold text-[#d92d20]">580.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Công viên suối khoáng Núi Thần Tài</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">680.000₫</td>
                                    <td class="font-bold text-[#d92d20]">780.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.150.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">City Tour Đà Nẵng (10 tiếng / 100km)</td>
                                    <td>Trọn gói</td>
                                    <td class="font-bold text-[#d92d20]">1.100.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.350.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.550.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Bảng giá 3: Xe tự lái -->
                <div class="pricing-panel hidden" id="panel-tulai">
                    <div class="price-table-wrap">
                        <table class="price-table">
                            <thead>
                                <tr>
                                    <th>Dòng Xe Tự Lái</th>
                                    <th>Số Chỗ</th>
                                    <th>Hộp Số</th>
                                    <th>Giá Thuê / Ngày</th>
                                    <th>Thủ Tục</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td class="font-medium">Toyota Vios / Hyundai Accent</td>
                                    <td>4 - 5 chỗ</td>
                                    <td>Số tự động</td>
                                    <td class="font-bold text-[#d92d20]">600.000₫ / ngày</td>
                                    <td>CCCD + GPLX B1/B2</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Mazda 3 / VinFast VF e34 - VF 5 điện</td>
                                    <td>4 - 5 chỗ</td>
                                    <td>Số tự động</td>
                                    <td class="font-bold text-[#d92d20]">800.000₫ - 1.000.000₫</td>
                                    <td>CCCD + GPLX B1/B2</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">VinFast Lux A2.0</td>
                                    <td>4 - 5 chỗ</td>
                                    <td>Số tự động</td>
                                    <td class="font-bold text-[#d92d20]">1.400.000₫ / ngày</td>
                                    <td>CCCD + GPLX B1/B2</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Toyota Innova / Mitsubishi Xpander</td>
                                    <td>7 chỗ</td>
                                    <td>Số tự động</td>
                                    <td class="font-bold text-[#d92d20]">700.000₫ / ngày</td>
                                    <td>CCCD + GPLX B1/B2</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Toyota Fortuner / Kia Sedona - Carnival</td>
                                    <td>7 chỗ</td>
                                    <td>Số tự động</td>
                                    <td class="font-bold text-[#d92d20]">900.000₫ - 1.000.000₫</td>
                                    <td>CCCD + GPLX B1/B2</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Bảng giá 4: Đi Huế - Miền Trung -->
                <div class="pricing-panel hidden" id="panel-ditinh">
                    <div class="price-table-wrap">
                        <table class="price-table">
                            <thead>
                                <tr>
                                    <th>Tuyến Đường Liên Tỉnh</th>
                                    <th>ĐVT</th>
                                    <th>Xe 4 Chỗ</th>
                                    <th>Xe 7 Chỗ</th>
                                    <th>Xe 16 Chỗ</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td class="font-medium">Đà Nẵng / Hội An ⇄ Huế (Đi Hầm Hải Vân)</td>
                                    <td>1 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">980.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.150.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.450.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng / Hội An ⇄ City Tour Huế</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">1.290.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.490.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.850.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Đèo Hải Vân – Lăng Cô</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">590.000₫</td>
                                    <td class="font-bold text-[#d92d20]">690.000₫</td>
                                    <td class="font-bold text-[#d92d20]">890.000₫</td>
                                </tr>
                                <tr>
                                    <td class="font-medium">Đà Nẵng ⇄ Thánh Địa La Vang – Quảng Trị</td>
                                    <td>2 Chiều</td>
                                    <td class="font-bold text-[#d92d20]">1.690.000₫</td>
                                    <td class="font-bold text-[#d92d20]">1.790.000₫</td>
                                    <td class="font-bold text-[#d92d20]">2.250.000₫</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <p class="mt-3 text-center text-xs text-slate-500">
                    * Giá đã bao gồm xăng dầu, cầu đường, lương tài xế (đối với xe có tài). Liên hệ Hotline/Zalo <a href="tel:0905494974" class="font-bold text-[#0b4f8c]">0905 494 974</a> để nhận giá ưu đãi theo lịch trình riêng.
                </p>
            </div>
        </section>

        <!-- SECTION 8: FORM YÊU CẦU & NHẬN BÁO GIÁ TRANG CHỦ -->
        <section id="bao-gia" class="py-8 md:py-11 bg-white">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Gửi Yêu Cầu & Nhận Báo Giá Nhanh</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
                    <!-- Cột trái: Thông tin cam kết & hỗ trợ -->
                    <div class="lg:col-span-5 rounded-xl bg-gradient-to-br from-[#0b4f8c] to-[#073866] text-white p-5 md:p-7 flex flex-col justify-between">
                        <div>
                            <h3 class="text-lg md:text-xl font-extrabold mb-2">Đặt Xe Nhanh – Có Xe Sau 15 Phút</h3>
                            <p class="text-xs sm:text-sm text-blue-100 leading-relaxed mb-5">
                                Quý khách chỉ cần để lại thông tin hành trình, đội ngũ điều hành <strong>Tiến Dũng Travel</strong> sẽ liên hệ tư vấn dòng xe phù hợp và gửi báo giá trọn gói tốt nhất ngay lập tức.
                            </p>

                            <ul class="space-y-3 text-xs sm:text-sm">
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-circle-check text-[#f37021] mt-0.5"></i>
                                    <span>Đầy đủ các dòng xe 4, 7, 16, 29, 35, 45 chỗ & Limousine VIP.</span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-circle-check text-[#f37021] mt-0.5"></i>
                                    <span>Nhận hợp đồng du lịch, công tác, cưới hỏi, đưa đón sân bay 24/7.</span>
                                </li>
                                <li class="flex items-start gap-2.5">
                                    <i class="fa-solid fa-circle-check text-[#f37021] mt-0.5"></i>
                                    <span>Xuất hóa đơn VAT công ty đầy đủ cho doanh nghiệp và đoàn khách.</span>
                                </li>
                            </ul>
                        </div>

                        <div class="mt-6 pt-4 border-t border-white/20 space-y-2 text-xs sm:text-sm">
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-phone-volume text-[#f37021]"></i>
                                <span>Hotline / Zalo: <a href="tel:0905494974" class="font-bold text-white underline">0905 494 974</a></span>
                            </div>
                            <div class="flex items-center gap-2.5">
                                <i class="fa-solid fa-location-dot text-[#f37021]"></i>
                                <span>Trần Hưng Đạo, Hội An, Đà Nẵng</span>
                            </div>
                        </div>
                    </div>

                    <!-- Cột phải: Form báo giá Flatsome -->
                    <div class="lg:col-span-7 rounded-xl border border-[#dce6f2] bg-[#f8fafd] p-5 md:p-7">
                        <form id="quoteForm" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-[#0b4f8c]">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                <input type="tel" id="qPhone" required placeholder="VD: 0905 xxx xxx" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-[#0b4f8c]">
                            </div>
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần thuê</label>
                                <select id="qService" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-[#0b4f8c]">
                                    <option value="Cho thuê xe du lịch Đà Nẵng">Cho thuê xe du lịch Đà Nẵng</option>
                                    <option value="Cho thuê xe tự lái Đà Nẵng">Cho thuê xe tự lái Đà Nẵng</option>
                                    <option value="Cho thuê xe điện Vinfast tự lái">Cho thuê xe điện Vinfast tự lái</option>
                                    <option value="Xe đưa đón sân bay Đà Nẵng">Xe đưa đón sân bay Đà Nẵng</option>
                                    <option value="Cho thuê xe hợp đồng Đà Nẵng">Cho thuê xe hợp đồng Đà Nẵng</option>
                                    <option value="Cho thuê xe đám cưới Đà Nẵng">Cho thuê xe đám cưới Đà Nẵng</option>
                                    <option value="Cho thuê xe Limousine Đà Nẵng">Cho thuê xe Limousine Đà Nẵng</option>
                                    <option value="Cho thuê xe Đà Nẵng đi Hội An">Cho thuê xe Đà Nẵng đi Hội An</option>
                                </select>
                            </div>
                            <div>
                                <label for="qCarType" class="block text-xs font-semibold text-slate-700 mb-1">Loại xe mong muốn</label>
                                <select id="qCarType" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-[#0b4f8c]">
                                    <option value="Xe 4 chỗ (Vios, Accent, Mazda 3, Lux A2.0)">Xe 4 chỗ</option>
                                    <option value="Xe 7 chỗ (Innova, Xpander, Fortuner, Carnival)">Xe 7 chỗ</option>
                                    <option value="Xe 16 chỗ (Ford Transit, Sprinter, Luxury)">Xe 16 chỗ</option>
                                    <option value="Xe 29 chỗ (Hyundai County, Isuzu)">Xe 29 chỗ</option>
                                    <option value="Xe 35 chỗ (Hyundai Aero Town)">Xe 35 chỗ</option>
                                    <option value="Xe 45 chỗ (Hyundai Aero Space)">Xe 45 chỗ</option>
                                    <option value="Xe Limousine VIP">Xe Limousine VIP</option>
                                </select>
                            </div>
                            <div>
                                <label for="qDate" class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến khởi hành</label>
                                <input type="date" id="qDate" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-[#0b4f8c]">
                            </div>
                            <div>
                                <label for="qRoute" class="block text-xs font-semibold text-slate-700 mb-1">Điểm đón – Điểm đến</label>
                                <input type="text" id="qRoute" placeholder="VD: Sân bay Đà Nẵng - Hội An" class="w-full h-10 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-[#0b4f8c]">
                            </div>
                            <div class="sm:col-span-2">
                                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Yêu cầu chi tiết</label>
                                <textarea id="qNote" rows="3" placeholder="Số lượng khách, thời gian thuê, yêu cầu hóa đơn hoặc ghi chú thêm..." class="w-full p-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-[#0b4f8c]"></textarea>
                            </div>
                            <div class="sm:col-span-2 flex flex-wrap items-center justify-between gap-3 pt-1">
                                <button type="submit" class="w-full sm:w-auto px-7 h-11 rounded-lg bg-[#f37021] hover:bg-[#d95d14] text-white font-bold text-sm shadow-md transition inline-flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-paper-plane"></i>
                                    <span>Gửi Yêu Cầu Báo Giá</span>
                                </button>
                                <span class="text-xs text-slate-500">Hoặc gọi trực tiếp: <strong class="text-[#0b4f8c]">0905 494 974</strong></span>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 9: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
        <section id="tin-tuc" class="py-7 md:py-10 bg-[#f4f7fb]">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Tin Tức & Cẩm Nang Du Lịch</h2>
                </div>

                <!-- Danh mục bài viết trang chủ (chữ nhỏ gọn, không xuống dòng tên danh mục) -->
                <div class="home-category-strip mb-5" id="blogCategoryTabs">
                    <button type="button" class="home-cat-chip active" data-cat="all">Tất cả bài viết</button>
                    <button type="button" class="home-cat-chip" data-cat="kinh-nghiem">Kinh nghiệm thuê xe</button>
                    <button type="button" class="home-cat-chip" data-cat="du-lich">Du lịch Hội An – Đà Nẵng</button>
                    <button type="button" class="home-cat-chip" data-cat="uu-dai">Bảng giá & Ưu đãi</button>
                </div>

                <!-- Lưới bài viết: 2 cột trên điện thoại, 4 cột trên máy tính -->
                <div class="product-grid cols-4" id="blogGrid"></div>
            </div>
        </section>

        <!-- SECTION 10: BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="py-8 md:py-11 bg-white">
            <div class="td-container">
                <div class="flatsome-section-title">
                    <h2>Bản Đồ Chỉ Đường & Fanpage Tiến Dũng Travel</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <!-- Cột trái: Google Map Trần Hưng Đạo, Hội An, Đà Nẵng -->
                    <div class="lg:col-span-7 flex flex-col rounded-xl overflow-hidden border border-[#dce6f2] bg-[#f8fafd]">
                        <div class="px-4 py-3 bg-[#0b4f8c] text-white flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold">
                                <i class="fa-solid fa-map-location-dot text-[#f37021]"></i>
                                <span>Văn phòng: Trần Hưng Đạo, Hội An, Đà Nẵng</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=Tr%E1%BA%A7n+H%C6%B0ng+%C4%90%E1%BA%A1o,+H%E1%BB%99i+An,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener" class="text-[11.5px] font-semibold text-[#ffd089] hover:underline">
                                Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-0.5"></i>
                            </a>
                        </div>
                        <div class="w-full h-[320px] sm:h-[360px] bg-slate-100">
                            <iframe
                                title="Bản đồ Công ty TNHH Dịch Vụ Du Lịch Tiến Dũng Travel - Trần Hưng Đạo, Hội An, Đà Nẵng"
                                src="https://maps.google.com/maps?q=Tr%E1%BA%A7n+H%C6%B0ng+%C4%90%E1%BA%A1o,+H%E1%BB%99i+An&t=&z=15&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen>
                            </iframe>
                        </div>
                    </div>

                    <!-- Cột phải: Fanpage Facebook công khai ngay trên trang chủ -->
                    <div class="lg:col-span-5 flex flex-col rounded-xl overflow-hidden border border-[#dce6f2] bg-[#f8fafd]">
                        <div class="px-4 py-3 bg-[#1877f2] text-white flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold">
                                <i class="fa-brands fa-facebook"></i>
                                <span>Fanpage Tiến Dũng Travel</span>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100090744890108" target="_blank" rel="noopener" class="text-[11.5px] font-semibold text-white bg-white/20 hover:bg-white/30 px-2.5 py-1 rounded-full transition">
                                Theo dõi
                            </a>
                        </div>

                        <!-- Khung nhúng Fanpage Facebook + Thẻ thông tin dự phòng mượt mà -->
                        <div class="p-4 flex flex-col justify-between flex-1 gap-3">
                            <div class="w-full rounded-lg overflow-hidden border border-slate-200 bg-white min-h-[210px]">
                                <iframe
                                    title="Fanpage Tiến Dũng Travel"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100090744890108&tabs=timeline&width=500&height=230&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[230px] border-0"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>

                            <!-- Thẻ truy cập trực tiếp Fanpage -->
                            <div class="flex items-center justify-between gap-3 p-3 rounded-lg bg-white border border-slate-200">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w200"
                                        alt="Tiến Dũng Travel Fanpage"
                                        class="w-11 h-11 rounded-full object-contain border border-slate-200 bg-white p-0.5 shrink-0"
                                        data-drive-id="1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv"
                                        data-fallback-text="TD"
                                        onerror="handleDriveImgError(this)">
                                    <div class="min-w-0">
                                        <p class="text-xs sm:text-sm font-bold text-[#0b4f8c] truncate">Tiến Dũng Travel – Hội An Đà Nẵng</p>
                                        <p class="text-[11px] text-slate-500 truncate">Cập nhật xe mới & ưu đãi hàng ngày</p>
                                    </div>
                                </div>
                                <a href="https://www.facebook.com/profile.php?id=100090744890108" target="_blank" rel="noopener" class="shrink-0 px-3 py-2 rounded-lg bg-[#1877f2] hover:bg-[#0d5bd9] text-white text-xs font-bold transition">
                                    Vào Fanpage
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME (4 CỘT GỌN GÀNG)
         ========================================================= -->
    <footer class="bg-[#073866] text-blue-100 pt-9 pb-20 md:pb-8">
        <div class="td-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/15">
                <!-- Cột 1: Thông tin doanh nghiệp -->
                <div>
                    <div class="inline-block bg-white rounded-lg p-1.5 mb-3">
                        <img
                            src="https://drive.google.com/thumbnail?id=1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv&sz=w400"
                            alt="Logo Tiến Dũng Travel"
                            class="h-10 w-auto object-contain"
                            data-drive-id="1fUOErfIN1-DEnSH1pkAoXg3AhJ-O-Hwv"
                            data-fallback-text="TIEN DUNG TRAVEL"
                            onerror="handleDriveImgError(this)">
                    </div>
                    <h4 class="text-sm font-extrabold text-white uppercase mb-2">CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL</h4>
                    <ul class="space-y-1.5 text-xs text-blue-100/90">
                        <li><i class="fa-solid fa-building text-[#f37021] w-4"></i> MST: 4001344113</li>
                        <li><i class="fa-solid fa-location-dot text-[#f37021] w-4"></i> Địa chỉ: Trần Hưng Đạo, Hội An, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-[#f37021] w-4"></i> Hotline/Zalo: <a href="tel:0905494974" class="text-white font-bold hover:underline">0905 494 974</a></li>
                        <li><i class="fa-solid fa-globe text-[#f37021] w-4"></i> Website: tiendungtravel</li>
                    </ul>
                </div>

                <!-- Cột 2: Cho thuê xe -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Cho Thuê Xe</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#xe-4-cho" class="hover:text-[#ffd089] transition">Cho thuê xe 4 chỗ</a></li>
                        <li><a href="#xe-7-cho" class="hover:text-[#ffd089] transition">Cho thuê xe 7 chỗ</a></li>
                        <li><a href="#xe-hop-dong" class="hover:text-[#ffd089] transition">Cho thuê xe 16 chỗ</a></li>
                        <li><a href="#xe-hop-dong" class="hover:text-[#ffd089] transition">Cho thuê xe 29 chỗ</a></li>
                        <li><a href="#xe-hop-dong" class="hover:text-[#ffd089] transition">Cho thuê xe 35 chỗ</a></li>
                        <li><a href="#xe-hop-dong" class="hover:text-[#ffd089] transition">Cho thuê xe 45 chỗ</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Dịch vụ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Dịch Vụ Nổi Bật</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#dich-vu" class="hover:text-[#ffd089] transition">Cho thuê xe du lịch Đà Nẵng</a></li>
                        <li><a href="#dich-vu" class="hover:text-[#ffd089] transition">Cho thuê xe tự lái Đà Nẵng</a></li>
                        <li><a href="#dich-vu" class="hover:text-[#ffd089] transition">Cho thuê xe điện Vinfast tự lái</a></li>
                        <li><a href="#dich-vu" class="hover:text-[#ffd089] transition">Cho thuê xe hợp đồng Đà Nẵng</a></li>
                        <li><a href="#dich-vu" class="hover:text-[#ffd089] transition">Cho thuê xe đám cưới Đà Nẵng</a></li>
                        <li><a href="#dich-vu" class="hover:text-[#ffd089] transition">Cho thuê xe Limousine Đà Nẵng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối & Hỗ trợ -->
                <div>
                    <h4 class="text-sm font-bold text-white uppercase mb-3 pb-1.5 border-b border-white/15">Hỗ Trợ Khách Hàng</h4>
                    <ul class="space-y-2 text-xs mb-4">
                        <li><a href="#bang-gia" class="hover:text-[#ffd089] transition">Bảng giá xe mới nhất</a></li>
                        <li><a href="#bao-gia" class="hover:text-[#ffd089] transition">Form yêu cầu & báo giá nhanh</a></li>
                        <li><a href="#tin-tuc" class="hover:text-[#ffd089] transition">Tin tức & Cẩm nang du lịch</a></li>
                        <li><a href="#lien-he" class="hover:text-[#ffd089] transition">Bản đồ & Liên hệ văn phòng</a></li>
                    </ul>
                    <div class="flex items-center gap-2.5">
                        <a href="https://www.facebook.com/profile.php?id=100090744890108" target="_blank" rel="noopener" aria-label="Facebook Tiến Dũng Travel" class="w-9 h-9 rounded-full bg-[#1877f2] text-white flex items-center justify-center hover:opacity-90">
                            <i class="fa-brands fa-facebook-f"></i>
                        </a>
                        <a href="https://zalo.me/0905494974" target="_blank" rel="noopener" aria-label="Zalo Tiến Dũng Travel" class="w-9 h-9 rounded-full bg-[#0068ff] text-white flex items-center justify-center font-extrabold text-[11px] hover:opacity-90">
                            Zalo
                        </a>
                        <a href="tel:0905494974" aria-label="Gọi Hotline 0905 494 974" class="w-9 h-9 rounded-full bg-[#f37021] text-white flex items-center justify-center hover:opacity-90">
                            <i class="fa-solid fa-phone"></i>
                        </a>
                    </div>
                </div>
            </div>

            <div class="pt-5 text-center text-xs text-blue-200/80">
                © 2026 <strong class="text-white">tiendungtravel</strong> – CÔNG TY TNHH DỊCH VỤ DU LỊCH TIẾN DŨNG TRAVEL. Tất cả quyền được bảo lưu.
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích hoàn hảo trên máy tính và điện thoại
         ========================================================= -->
    <div class="floating-contact-dock" aria-label="Liên hệ nhanh">
        <a href="https://zalo.me/0905494974" target="_blank" rel="noopener" class="float-btn float-btn-zalo" title="Chat Zalo: 0905 494 974">
            <span class="w-6 h-6 rounded-full bg-white text-[#0068ff] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="float-btn-label">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=100090744890108" target="_blank" rel="noopener" class="float-btn float-btn-fb" title="Fanpage Facebook Tiến Dũng Travel">
            <i class="fa-brands fa-facebook-f text-base"></i>
            <span class="float-btn-label">Facebook</span>
        </a>
        <a href="tel:0905494974" class="float-btn float-btn-phone" title="Gọi ngay: 0905 494 974">
            <i class="fa-solid fa-phone-volume text-base"></i>
            <span class="float-btn-label">0905 494 974</span>
        </a>
    </div>

    <!-- =========================================================
         OVERLAY & DRAWER DANH MỤC MOBILE (FLATSOME STYLE)
         ========================================================= -->
    <div class="drawer-overlay" id="drawerOverlay"></div>

    <aside class="drawer-panel-left" id="mobileMenuDrawer" aria-label="Menu di động">
        <div class="flex items-center justify-between px-4 py-3 bg-[#0b4f8c] text-white">
            <span class="font-bold text-sm uppercase">Danh Mục Trang Web</span>
            <button type="button" id="closeMobileMenuBtn" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <nav class="p-3 space-y-1 text-sm font-semibold text-slate-800">
            <a href="#top" class="mobile-nav-close block px-3 py-2.5 rounded-lg hover:bg-slate-100 text-[#0b4f8c]">Trang chủ</a>

            <!-- Submenu Cho thuê xe -->
            <div class="border-t border-slate-100 pt-1">
                <button type="button" class="accordion-toggle w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-slate-100 text-left">
                    <span>Cho thuê xe</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
                </button>
                <div class="accordion-body hidden pl-4 space-y-1 text-xs font-medium text-slate-600 pb-2">
                    <a href="#xe-4-cho" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe 4 chỗ</a>
                    <a href="#xe-7-cho" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe 7 chỗ</a>
                    <a href="#xe-hop-dong" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe 16 chỗ</a>
                    <a href="#xe-hop-dong" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe 29 chỗ</a>
                    <a href="#xe-hop-dong" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe 35 chỗ</a>
                    <a href="#xe-hop-dong" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe 45 chỗ</a>
                </div>
            </div>

            <!-- Submenu Dịch vụ -->
            <div class="border-t border-slate-100 pt-1">
                <button type="button" class="accordion-toggle w-full flex items-center justify-between px-3 py-2.5 rounded-lg hover:bg-slate-100 text-left">
                    <span>Dịch vụ</span>
                    <i class="fa-solid fa-chevron-down text-xs text-slate-500 transition-transform"></i>
                </button>
                <div class="accordion-body hidden pl-4 space-y-1 text-xs font-medium text-slate-600 pb-2">
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe du lịch Đà Nẵng')" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe du lịch Đà Nẵng</a>
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe tự lái Đà Nẵng')" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe tự lái Đà Nẵng</a>
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe điện Vinfast tự lái')" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe điện Vinfast tự lái</a>
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe hợp đồng Đà Nẵng')" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe hợp đồng Đà Nẵng</a>
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe đám cưới Đà Nẵng')" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe đám cưới Đà Nẵng</a>
                    <a href="#dich-vu" onclick="selectServiceQuick('Cho thuê xe Limousine Đà Nẵng')" class="mobile-nav-close block py-2 px-2 rounded hover:bg-slate-100">+ Cho thuê xe Limousine Đà Nẵng</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-close block px-3 py-2.5 rounded-lg hover:bg-slate-100 border-t border-slate-100">Bảng giá xe</a>
            <a href="#tin-tuc" class="mobile-nav-close block px-3 py-2.5 rounded-lg hover:bg-slate-100">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-close block px-3 py-2.5 rounded-lg hover:bg-slate-100">Liên hệ</a>
        </nav>

        <div class="mt-auto p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
            <p class="font-bold text-[#0b4f8c]">TIẾN DŨNG TRAVEL</p>
            <p><i class="fa-solid fa-location-dot text-[#f37021] mr-1"></i> Trần Hưng Đạo, Hội An, Đà Nẵng</p>
            <p><i class="fa-solid fa-phone text-[#f37021] mr-1"></i> Hotline: <a href="tel:0905494974" class="font-bold text-[#0b4f8c]">0905 494 974</a></p>
        </div>
    </aside>

    <!-- =========================================================
         DRAWER GIỎ HÀNG / DANH SÁCH XE ĐÃ CHỌN
         ========================================================= -->
    <aside class="drawer-panel-right" id="cartDrawer" aria-label="Giỏ xe đặt thuê">
        <div class="flex items-center justify-between px-4 py-3 bg-[#0b4f8c] text-white shrink-0">
            <div class="flex items-center gap-2 font-bold text-sm uppercase">
                <i class="fa-solid fa-cart-shopping"></i>
                <span>Giỏ Xe Đặt Thuê</span>
            </div>
            <button type="button" id="closeCartBtn" aria-label="Đóng giỏ xe" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 shrink-0 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span class="text-slate-700">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-lg text-[#d92d20]">0 ₫</span>
            </div>
            <button type="button" id="checkoutCartBtn" class="w-full h-11 rounded-lg bg-[#f37021] hover:bg-[#d95d14] text-white font-bold text-sm transition">
                Gửi Yêu Cầu Đặt Các Xe Này
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL CHI TIẾT XE / ĐỌC BÀI VIẾT
         ========================================================= -->
    <div id="detailModal" class="fixed inset-0 z-[120] hidden items-center justify-center bg-black/55 p-3">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-white px-4 py-3 border-b border-slate-200 flex items-center justify-between gap-2 z-10">
                <h3 id="detailModalTitle" class="text-sm sm:text-base font-extrabold text-[#0b4f8c] leading-snug"></h3>
                <button type="button" id="closeDetailModalBtn" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="detailModalBody" class="p-4 sm:p-5"></div>
        </div>
    </div>

    <!-- Thông báo dạng Toast thân thiện -->
    <div id="toastBox" class="toast-box" role="status" aria-live="polite"></div>

    <script>
        /* =========================================================
           HÀM HỖ TRỢ TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH CÓ FALLBACK
           Thử thumbnail -> lh3.googleusercontent -> placehold.co
           ========================================================= */
        function driveUrl(fileId, size) {
            return 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w' + (size || 1000);
        }

        function handleDriveImgError(imgEl) {
            try {
                const attempt = parseInt(imgEl.dataset.attempt || '0', 10);
                const id = imgEl.dataset.driveId;
                const fallbackText = encodeURIComponent(imgEl.dataset.fallbackText || 'TIEN DUNG TRAVEL');
                if (attempt === 0 && id) {
                    imgEl.dataset.attempt = '1';
                    imgEl.src = 'https://lh3.googleusercontent.com/d/' + id;
                } else {
                    imgEl.onerror = null;
                    imgEl.src = 'https://placehold.co/640x480/0b4f8c/ffffff?text=' + fallbackText;
                }
            } catch (e) {
                imgEl.onerror = null;
            }
        }

        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + ' ₫';
        }

        /* =========================================================
           DỮ LIỆU 8 DỊCH VỤ CHÍNH (ĐÚNG LINK GOOGLE DRIVE NGƯỜI DÙNG GỬI)
           ========================================================= */
        const servicesData = [
            {
                title: 'Cho Thuê Xe Tự Lái Đà Nẵng',
                driveId: '1RTTI1o3CNxAASaK5jUufG1z9UHQzRQR4',
                target: '#xe-4-cho'
            },
            {
                title: 'Xe Đưa Đón Sân Bay Đà Nẵng',
                driveId: '1WgH5H1xGgD2bkdckUTuNdSXm0uiWsW3h',
                target: '#bang-gia'
            },
            {
                title: 'Cho Thuê Xe Du Lịch Đà Nẵng',
                driveId: '1oPjlNlM0slOJBEjepGBUuDgCTyLOoE22',
                target: '#xe-7-cho'
            },
            {
                title: 'Cho Thuê Xe 16 Chỗ Đà Nẵng',
                driveId: '1VGgh9yTeeTsr0RPMSkssgocyt2vaVH9t',
                target: '#xe-hop-dong'
            },
            {
                title: 'Cho Thuê Xe Đám Cưới Đà Nẵng',
                driveId: '1GpjASZLz30Scnzt3DyWJno6bVm0uvCRQ',
                target: '#bao-gia'
            },
            {
                title: 'Cho Thuê Xe Limousine Đà Nẵng',
                driveId: '1j1fJfF61xrhdWnoFV9RRh6B4WHhOOhdh',
                target: '#bao-gia'
            },
            {
                title: 'Cho Thuê Xe Hợp Đồng Đà Nẵng',
                driveId: '1eaKMp52ToH_9aC8RRfRVrqSLwvi4KxAb',
                target: '#xe-hop-dong'
            },
            {
                title: 'Cho Thuê Xe Đà Nẵng Đi Hội An',
                driveId: '1CyKgcWZy6r5nSOAMXIqtNJdviEbKdIbk',
                target: '#bang-gia'
            }
        ];

        /* =========================================================
           DỮ LIỆU SẢN PHẨM XE (ĐẦY ĐỦ 4 CHỖ, 7 CHỖ, 16-45 CHỖ)
           Có giá gốc, giá khuyến mãi và % giảm giá góc trên trái
           ========================================================= */
        const productsData = [
            // --- MẪU XE Ô TÔ 4 CHỖ ---
            {
                id: 'vios-4',
                group: 'cars4',
                seats: '4 chỗ',
                name: 'Thuê Xe Toyota Vios Tự Lái Thủ Tục Nhanh Gọn',
                driveId: '1VCCNtU6B1Vy_MTptDtnZeQgJml7Lx63t',
                oldPrice: 750000,
                price: 600000,
                discount: 20,
                unit: '/ ngày',
                specs: '4 - 5 chỗ • Số tự động • Giao xe tận nơi Hội An - Đà Nẵng • Tiết kiệm nhiên liệu'
            },
            {
                id: 'accent-4',
                group: 'cars4',
                seats: '4 chỗ',
                name: 'Cho Thuê Xe Hyundai Accent 4 Chỗ [Tự Lái – Du Lịch, Cưới Hỏi]',
                driveId: '1l_05EmpZKPmQIpDdUvkkyO-hZtQ2JE1t',
                oldPrice: 800000,
                price: 600000,
                discount: 25,
                unit: '/ ngày',
                specs: '4 - 5 chỗ • Số tự động • Nội thất rộng rãi • Phù hợp gia đình, cưới hỏi, công tác'
            },
            {
                id: 'lux-4',
                group: 'cars4',
                seats: '4 chỗ',
                name: 'Thuê Xe Vinfast Lux 2.0 4 Chỗ [ Tự Lái, Đám Cưới, Hợp Đồng ]',
                driveId: '1tA2P1_Geryq8RM8SQf_aYYvLok9c4PEw',
                oldPrice: 1600000,
                price: 1400000,
                discount: 13,
                unit: '/ ngày',
                specs: '4 - 5 chỗ hạng sang • Đầm chắc, cách âm vượt trội • Rất được ưa chuộng làm xe hoa cưới hỏi'
            },
            {
                id: 'mazda3-4',
                group: 'cars4',
                seats: '4 chỗ',
                name: 'Cho Thuê Xe MAZDA 3 ( 4 Chỗ ) [ Tự Lái, Hợp Đồng Tháng ]',
                driveId: '1l_05EmpZKPmQIpDdUvkkyO-hZtQ2JE1t',
                oldPrice: 1200000,
                price: 1000000,
                discount: 17,
                unit: '/ ngày',
                specs: '4 - 5 chỗ • Thiết kế trẻ trung sang trọng • Hỗ trợ thuê theo ngày hoặc hợp đồng tháng ưu đãi'
            },

            // --- MẪU XE Ô TÔ 7 CHỖ ---
            {
                id: 'innova-7',
                group: 'cars7',
                seats: '7 chỗ',
                name: 'Cho Thuê Xe Toyota Innova 7 Chỗ ( Hợp Đồng, Du Lịch)',
                driveId: '1p5CRbH5rlXsw-kZngs9qNOb2Dk21-EhO',
                oldPrice: 900000,
                price: 700000,
                discount: 22,
                unit: '/ ngày',
                specs: '7 chỗ rộng rãi • Khoang hành lý lớn • Phù hợp đi du lịch gia đình, đón tiễn sân bay'
            },
            {
                id: 'xpander-7',
                group: 'cars7',
                seats: '7 chỗ',
                name: 'Thuê Xe Mitsubishi Xpander 7 Chỗ Đà Nẵng Chỉ 700k/Ngày',
                driveId: '1wADXTPiiztVqCS5TxiKeUhNAWJS68y6G',
                oldPrice: 900000,
                price: 700000,
                discount: 22,
                unit: '/ ngày',
                specs: '7 chỗ đời mới • Số tự động vận hành êm ái • Cực kỳ tiết kiệm nhiên liệu cho nhóm 5-7 khách'
            },
            {
                id: 'fortuner-7',
                group: 'cars7',
                seats: '7 chỗ',
                name: 'Cho Thuê Xe Toyota Fortuner 7 Chỗ Du Lịch ( Siêu Xịn Xò )',
                driveId: '14a3eujzeC1qV5tx7mPHIrdJgfkoC931l',
                oldPrice: 1100000,
                price: 900000,
                discount: 18,
                unit: '/ ngày',
                specs: '7 chỗ SUV gầm cao • Mạnh mẽ chinh phục đèo Hải Vân, Bà Nà, Mỹ Sơn thoải mái'
            },
            {
                id: 'carnival-7',
                group: 'cars7',
                seats: '7 chỗ',
                name: 'Cho Thuê Xe Kia Sedona, Kia Carnival 7 Chỗ Tự Lái 5*',
                driveId: '1URAHXt9Ysqu2llwMlABTsZnZ31ZHPHG1',
                oldPrice: 1200000,
                price: 1000000,
                discount: 17,
                unit: '/ ngày',
                specs: '7 chỗ hạng thương gia • Cửa trượt điện, ghế ngồi siêu êm • Phục vụ khách VIP & gia đình'
            },

            // --- XE TOUR, CƯỚI HỎI, ĐƯA ĐÓN, HỢP ĐỒNG (16 - 45 CHỖ) ---
            {
                id: 'transit-16',
                group: 'carsTour',
                seats: '16 chỗ',
                name: 'Cho Thuê Xe Ford Transit 16 Chỗ',
                driveId: '1kAB-GHJB9Xbs_c8vnKerKwciYuM1klDC',
                oldPrice: 1400000,
                price: 1200000,
                discount: 14,
                unit: '/ chuyến',
                specs: '16 chỗ đời mới • Điều hòa mát sâu từng hàng ghế • Kèm tài xế chuyên tuyến Hội An – Đà Nẵng – Huế'
            },
            {
                id: 'sprinter-16',
                group: 'carsTour',
                seats: '16 chỗ',
                name: 'Cho Thuê Xe Mercedes Sprinter 16 Chỗ Hợp Đồng',
                driveId: '1qDKUgQhwtyITnZ-KHVgx-VsehL274lQH',
                oldPrice: 1600000,
                price: 1400000,
                discount: 13,
                unit: '/ chuyến',
                specs: '16 chỗ Mercedes bền bỉ, vận hành êm • Nhận hợp đồng du lịch, công tác, đưa đón chuyên gia'
            },
            {
                id: 'luxury-16',
                group: 'carsTour',
                seats: '16 chỗ',
                name: 'Cho Thuê Xe Ford Luxury 16 Chỗ [ Hợp Đồng, Cưới Hỏi]',
                driveId: '18lxQw5iq6mWRwrwXbrBrlXYprH26wsZ0',
                oldPrice: 1600000,
                price: 1400000,
                discount: 13,
                unit: '/ chuyến',
                specs: '16 chỗ phiên bản Luxury ghế da cao cấp • Sạch sang, lý tưởng cho cưới hỏi và đoàn khách VIP'
            },
            {
                id: 'county-29',
                group: 'carsTour',
                seats: '29 chỗ',
                name: 'Cho Thuê Xe Hợp Đồng Hyundai County, Isuzu 29 Chỗ',
                driveId: '1qvEEys9MaXy3wllxBpCBB8JlMvCpgg48',
                oldPrice: 2200000,
                price: 1800000,
                discount: 18,
                unit: '/ chuyến',
                specs: '29 chỗ rộng rãi, cốp hành lý lớn • Đầy đủ micro, âm thanh phục vụ đoàn công ty, trường học'
            },
            {
                id: 'aerotown-35',
                group: 'carsTour',
                seats: '35 chỗ',
                name: 'Thuê Xe Hợp Đồng Hyundai Aero Town 35 Chỗ',
                driveId: '1WZRO6aQix-sX11j-ua_7SoKoxkLQyldj',
                oldPrice: 3200000,
                price: 2800000,
                discount: 13,
                unit: '/ chuyến',
                specs: '35 chỗ ghế ngả cao cấp • Hầm hành lý rộng, phù hợp tour liên tỉnh Miền Trung & Teambuilding'
            },
            {
                id: 'aerospace-45',
                group: 'carsTour',
                seats: '45 chỗ',
                name: 'Thuê Xe Hợp Đồng Hyundai Aero Space 45 chỗ',
                driveId: '1RiO_Ul3g5y110PdfUnzjk-2Cf4hM_DM5',
                oldPrice: 3500000,
                price: 3000000,
                discount: 14,
                unit: '/ chuyến',
                specs: '45 chỗ cao cấp giảm xóc bầu hơi cực êm • Phục vụ đoàn du lịch lớn, sự kiện, hội nghị xuất VAT đầy đủ'
            }
        ];

        /* =========================================================
           DỮ LIỆU BÀI VIẾT / TIN TỨC TRANG CHỦ
           ========================================================= */
        const blogPostsData = [
            {
                id: 'post-1',
                category: 'kinh-nghiem',
                categoryLabel: 'Kinh nghiệm thuê xe',
                date: '28/11/2026',
                title: 'Kinh Nghiệm Thuê Xe Tự Lái Đà Nẵng – Hội An Thủ Tục Nhanh Gọn Nhất',
                driveId: '1RTTI1o3CNxAASaK5jUufG1z9UHQzRQR4',
                excerpt: 'Tổng hợp giấy tờ cần chuẩn bị, cách kiểm tra xe khi nhận và mẹo chọn dòng xe 4-7 chỗ tiết kiệm chi phí nhất.',
                content: 'Khi thuê xe tự lái tại Tiến Dũng Travel, quý khách chỉ cần chuẩn bị CCCD gắn chip (hoặc Hộ chiếu) và Giấy phép lái xe hạng B1/B2. Đội ngũ sẽ hỗ trợ giao xe tận nơi tại sân bay Đà Nẵng hoặc khu vực phố cổ Hội An hoàn toàn nhanh chóng. Trước khi nhận xe, khách hàng cùng nhân viên quay video ngoại thất, kiểm tra mức xăng và các tiện ích để chuyến đi an tâm tuyệt đối.'
            },
            {
                id: 'post-2',
                category: 'du-lich',
                categoryLabel: 'Du lịch Hội An – Đà Nẵng',
                date: '24/11/2026',
                title: 'Lịch Trình Thuê Xe Đà Nẵng Đi Hội An – Rừng Dừa Bảy Mẫu Trong 1 Ngày',
                driveId: '1CyKgcWZy6r5nSOAMXIqtNJdviEbKdIbk',
                excerpt: 'Gợi ý khung giờ đẹp đi Ngũ Hành Sơn, trải nghiệm thuyền thúng Rừng Dừa và dạo phố cổ Hội An lung linh đèn lồng.',
                content: 'Xuất phát từ Đà Nẵng lúc 8h30 sáng, xe Tiến Dũng Travel đón quý khách tham quan danh thắng Ngũ Hành Sơn, tiếp tục di chuyển đến Rừng Dừa Bảy Mẫu trải nghiệm múa thúng và dùng bữa trưa đặc sản Hội An. Buổi chiều tự do khám phá Chùa Cầu, thả hoa đăng trên sông Hoài trước khi xe đưa đoàn về lại khách sạn an toàn, thoải mái.'
            },
            {
                id: 'post-3',
                category: 'uu-dai',
                categoryLabel: 'Bảng giá & Ưu đãi',
                date: '19/11/2026',
                title: 'Bảng Giá Xe Đưa Đón Sân Bay Đà Nẵng Về Hội An Trọn Gói Không Phát Sinh',
                driveId: '1WgH5H1xGgD2bkdckUTuNdSXm0uiWsW3h',
                excerpt: 'Cập nhật giá xe 4 chỗ chỉ từ 250k, xe 7 chỗ từ 320k, miễn phí thời gian chờ khi chuyến bay bị trễ.',
                content: 'Dịch vụ xe đón tiễn sân bay Đà Nẵng của Tiến Dũng Travel hoạt động 24/7. Tài xế theo dõi trực tiếp mã chuyến bay của quý khách, chủ động đón tận sảnh ga đến và hỗ trợ hành lý tận tình. Giá cước báo trước trọn gói đã bao gồm vé vào cổng sân bay, cam kết không phụ thu giờ chờ.'
            },
            {
                id: 'post-4',
                category: 'kinh-nghiem',
                categoryLabel: 'Kinh nghiệm thuê xe',
                date: '14/11/2026',
                title: 'Nên Chọn Xe 16 Chỗ Hay Limousine Khi Đi Tour Gia Đình Tại Miền Trung?',
                driveId: '1j1fJfF61xrhdWnoFV9RRh6B4WHhOOhdh',
                excerpt: 'So sánh chi tiết không gian ghế ngồi, chi phí và tiện nghi giữa Ford Transit 16 chỗ và dòng Limousine VIP.',
                content: 'Với đoàn từ 10 – 15 người, Ford Transit 16 chỗ hoặc Ford Luxury là lựa chọn tối ưu chi phí mà vẫn rộng rãi. Nếu đoàn có từ 7 – 9 người muốn không gian ghế massage sang trọng, cổng sạc riêng và trải nghiệm nghỉ dưỡng cao cấp khi đi Bà Nà, Huế hoặc Hội An, dòng Limousine của Tiến Dũng Travel là sự lựa chọn hoàn hảo.'
            }
        ];

        /* =========================================================
           TRẠNG THÁI GIỎ HÀNG & TIỆN ÍCH THÔNG BÁO
           ========================================================= */
        let cart = [];

        function showToast(message) {
            const box = document.getElementById('toastBox');
            box.textContent = message;
            box.classList.add('show');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                box.classList.remove('show');
            }, 3000);
        }

        /* =========================================================
           RENDER 8 DỊCH VỤ CHÍNH
           ========================================================= */
        function renderServices() {
            const container = document.getElementById('servicesGrid');
            container.innerHTML = servicesData.map(item => `
                <a href="${item.target}" onclick="selectServiceQuick('${item.title.replace(/'/g, "\\'")}')" class="service-card">
                    <div class="product-thumb-wrap">
                        <img
                            src="${driveUrl(item.driveId, 800)}"
                            alt="${item.title}"
                            loading="lazy"
                            data-drive-id="${item.driveId}"
                            data-fallback-text="${item.title}"
                            onerror="handleDriveImgError(this)">
                    </div>
                    <div class="service-card-title">${item.title}</div>
                </a>
            `).join('');
        }

        /* =========================================================
           RENDER SẢN PHẨM XE (GÓC TRÊN TRÁI CÓ % GIẢM GIÁ, 2 CỘT MOBILE)
           ========================================================= */
        function createProductCardHTML(car) {
            return `
                <article class="product-card" data-car-id="${car.id}" data-seats="${car.seats}">
                    <div class="product-thumb-wrap cursor-pointer" onclick="openCarDetail('${car.id}')">
                        <span class="discount-badge-tl">-${car.discount}%</span>
                        <img
                            src="${driveUrl(car.driveId, 800)}"
                            alt="${car.name}"
                            loading="lazy"
                            data-drive-id="${car.driveId}"
                            data-fallback-text="${car.seats}"
                            onerror="handleDriveImgError(this)">
                    </div>
                    <div class="product-body">
                        <h3 class="product-title" onclick="openCarDetail('${car.id}')">${car.name}</h3>
                        <div class="price-block">
                            <span class="price-old">${formatVND(car.oldPrice)}</span>
                            <span class="price-new">${formatVND(car.price)}</span>
                        </div>
                        <div class="flex gap-1.5">
                            <button type="button" onclick="addToCart('${car.id}')" class="flex-1 py-2 px-2 rounded-lg bg-[#0b4f8c] hover:bg-[#073866] text-white text-[11.5px] sm:text-xs font-bold transition inline-flex items-center justify-center gap-1">
                                <i class="fa-solid fa-cart-plus"></i>
                                <span>Đặt xe</span>
                            </button>
                            <button type="button" onclick="openCarDetail('${car.id}')" aria-label="Xem chi tiết ${car.name}" class="px-2.5 py-2 rounded-lg bg-[#f4f7fb] hover:bg-[#e4edf7] text-[#0b4f8c] text-xs font-semibold border border-[#d5e2f0] transition">
                                <i class="fa-solid fa-eye"></i>
                            </button>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderProducts() {
            document.getElementById('cars4Grid').innerHTML = productsData
                .filter(c => c.group === 'cars4')
                .map(createProductCardHTML).join('');

            document.getElementById('cars7Grid').innerHTML = productsData
                .filter(c => c.group === 'cars7')
                .map(createProductCardHTML).join('');

            document.getElementById('carsTourGrid').innerHTML = productsData
                .filter(c => c.group === 'carsTour')
                .map(createProductCardHTML).join('');
        }

        /* =========================================================
           RENDER BÀI VIẾT TRANG CHỦ & BỘ LỌC DANH MỤC BÀI VIẾT
           ========================================================= */
        function renderBlogPosts(category) {
            const container = document.getElementById('blogGrid');
            const filtered = category === 'all'
                ? blogPostsData
                : blogPostsData.filter(p => p.category === category);

            container.innerHTML = filtered.map(post => `
                <article class="product-card cursor-pointer" onclick="openBlogDetail('${post.id}')">
                    <div class="product-thumb-wrap">
                        <img
                            src="${driveUrl(post.driveId, 800)}"
                            alt="${post.title}"
                            loading="lazy"
                            data-drive-id="${post.driveId}"
                            data-fallback-text="TIN TUC"
                            onerror="handleDriveImgError(this)">
                    </div>
                    <div class="product-body">
                        <div class="text-[11px] font-semibold text-[#f37021] mb-1">${post.categoryLabel} • ${post.date}</div>
                        <h3 class="product-title">${post.title}</h3>
                        <p class="text-[11.5px] sm:text-xs text-slate-500 leading-relaxed mb-2.5">${post.excerpt}</p>
                        <span class="mt-auto text-xs font-bold text-[#0b4f8c] inline-flex items-center gap-1">
                            Xem chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
           BANNER SLIDER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT ĐIỆN THOẠI
           ========================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderInterval = null;

        function goToSlide(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroSlidesTrack');
            track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';

            document.querySelectorAll('#sliderDots .slider-dot').forEach((dot, idx) => {
                dot.classList.toggle('active', idx === currentSlide);
            });
        }

        function startSliderAutoPlay() {
            stopSliderAutoPlay();
            sliderInterval = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000); // Tự trượt sau mỗi 3 giây
        }

        function stopSliderAutoPlay() {
            if (sliderInterval) clearInterval(sliderInterval);
        }

        function initSlider() {
            document.getElementById('sliderPrevBtn').addEventListener('click', () => {
                goToSlide(currentSlide - 1);
                startSliderAutoPlay();
            });
            document.getElementById('sliderNextBtn').addEventListener('click', () => {
                goToSlide(currentSlide + 1);
                startSliderAutoPlay();
            });
            document.querySelectorAll('#sliderDots .slider-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    goToSlide(parseInt(dot.dataset.index, 10));
                    startSliderAutoPlay();
                });
            });

            // Hỗ trợ vuốt cảm ứng trên điện thoại
            const sliderEl = document.getElementById('heroSlider');
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
                stopSliderAutoPlay();
            }, { passive: true });
            sliderEl.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                }
                startSliderAutoPlay();
            }, { passive: true });

            startSliderAutoPlay();
        }

        /* =========================================================
           CHỨC NĂNG GIỎ HÀNG / ĐẶT XE
           ========================================================= */
        function addToCart(carId) {
            const car = productsData.find(c => c.id === carId);
            if (!car) return;
            const existing = cart.find(i => i.id === carId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...car, qty: 1 });
            }
            updateCartUI();
            showToast('Đã thêm "' + car.name + '" vào giỏ xe!');
        }

        function changeCartQty(carId, delta) {
            const item = cart.find(i => i.id === carId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== carId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalMoney = cart.reduce((sum, i) => sum + (i.price * i.qty), 0);

            document.getElementById('cartCountBadge').textContent = totalQty;
            document.getElementById('cartTotalPrice').textContent = formatVND(totalMoney);

            const listEl = document.getElementById('cartItemsContainer');
            if (cart.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-10 text-slate-500">
                        <i class="fa-solid fa-car-side text-3xl text-slate-300 mb-2"></i>
                        <p class="text-sm font-medium">Chưa có xe nào trong giỏ đặt.</p>
                        <p class="text-xs mt-1">Hãy chọn mẫu xe yêu thích để nhận báo giá ngay.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img
                        src="${driveUrl(item.driveId, 300)}"
                        alt="${item.name}"
                        class="w-16 h-14 rounded-md object-cover shrink-0"
                        data-drive-id="${item.driveId}"
                        data-fallback-text="XE"
                        onerror="handleDriveImgError(this)">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-slate-800 leading-snug mb-1">${item.name}</p>
                        <p class="text-xs font-extrabold text-[#d92d20] mb-1.5">${formatVND(item.price)} <span class="font-normal text-slate-500">${item.unit}</span></p>
                        <div class="flex items-center gap-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-bold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        /* =========================================================
           MODAL CHI TIẾT XE & CHI TIẾT BÀI VIẾT
           ========================================================= */
        function openCarDetail(carId) {
            const car = productsData.find(c => c.id === carId);
            if (!car) return;

            document.getElementById('detailModalTitle').textContent = car.name;
            document.getElementById('detailModalBody').innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-xl overflow-hidden border border-slate-200">
                        <span class="discount-badge-tl">-${car.discount}%</span>
                        <img
                            src="${driveUrl(car.driveId, 900)}"
                            alt="${car.name}"
                            class="w-full aspect-[4/3] object-cover"
                            data-drive-id="${car.driveId}"
                            data-fallback-text="${car.seats}"
                            onerror="handleDriveImgError(this)">
                    </div>
                    <div class="space-y-3">
                        <div class="flex items-baseline gap-2">
                            <span class="text-xl font-extrabold text-[#d92d20]">${formatVND(car.price)}</span>
                            <span class="text-xs text-slate-500">${car.unit}</span>
                            <span class="text-xs text-slate-400 line-through">${formatVND(car.oldPrice)}</span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${car.specs}</p>
                        <div class="p-3 rounded-lg bg-[#f4f7fb] text-xs text-slate-700 space-y-1">
                            <p><strong>Đơn vị:</strong> Công ty TNHH DVDL Tiến Dũng Travel</p>
                            <p><strong>Khu vực:</strong> Hội An – Đà Nẵng – Miền Trung</p>
                            <p><strong>Hotline/Zalo:</strong> <a href="tel:0905494974" class="font-bold text-[#0b4f8c]">0905 494 974</a></p>
                        </div>
                        <div class="flex flex-col sm:flex-row gap-2 pt-1">
                            <button type="button" onclick="addToCart('${car.id}'); closeDetailModal();" class="flex-1 h-10 rounded-lg bg-[#0b4f8c] hover:bg-[#073866] text-white text-xs font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1"></i> Thêm vào giỏ xe
                            </button>
                            <button type="button" onclick="bookSingleCar('${car.id}')" class="flex-1 h-10 rounded-lg bg-[#f37021] hover:bg-[#d95d14] text-white text-xs font-bold transition">
                                <i class="fa-solid fa-paper-plane mr-1"></i> Đặt lịch ngay
                            </button>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('detailModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function openBlogDetail(postId) {
            const post = blogPostsData.find(p => p.id === postId);
            if (!post) return;

            document.getElementById('detailModalTitle').textContent = post.title;
            document.getElementById('detailModalBody').innerHTML = `
                <div class="space-y-4">
                    <div class="text-xs font-semibold text-[#f37021]">${post.categoryLabel} • Cập nhật ngày ${post.date}</div>
                    <img
                        src="${driveUrl(post.driveId, 1000)}"
                        alt="${post.title}"
                        class="w-full max-h-72 object-cover rounded-xl border border-slate-200"
                        data-drive-id="${post.driveId}"
                        data-fallback-text="TIEN DUNG TRAVEL"
                        onerror="handleDriveImgError(this)">
                    <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
                    <div class="p-3.5 rounded-lg bg-[#f4f7fb] border border-[#dce6f2] flex flex-wrap items-center justify-between gap-2">
                        <span class="text-xs sm:text-sm font-semibold text-[#0b4f8c]">Cần tư vấn lịch trình & báo giá xe?</span>
                        <a href="tel:0905494974" class="px-4 py-2 rounded-lg bg-[#f37021] text-white text-xs font-bold">Gọi 0905 494 974</a>
                    </div>
                </div>
            `;
            const modal = document.getElementById('detailModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function bookSingleCar(carId) {
            const car = productsData.find(c => c.id === carId);
            closeDetailModal();
            if (car) {
                document.getElementById('qNote').value = 'Tôi muốn hỏi báo giá và đặt xe: ' + car.name;
            }
            document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
            document.getElementById('qName').focus();
        }

        /* =========================================================
           ĐIỀU HƯỚNG NHANH & CHỌN DỊCH VỤ
           ========================================================= */
        function selectServiceQuick(serviceName) {
            const select = document.getElementById('qService');
            if (select) {
                for (let i = 0; i < select.options.length; i++) {
                    if (select.options[i].value.toLowerCase() === serviceName.toLowerCase()) {
                        select.selectedIndex = i;
                        break;
                    }
                }
            }
        }

        function scrollAndHighlight(sectionId, seatKeyword) {
            const section = document.getElementById(sectionId);
            if (section) {
                section.scrollIntoView({ behavior: 'smooth' });
            }
            if (seatKeyword) {
                document.querySelectorAll('#xe-hop-dong .product-card').forEach(card => {
                    const match = (card.dataset.seats || '').toLowerCase() === seatKeyword.toLowerCase();
                    card.style.boxShadow = match ? '0 0 0 2px #f37021' : '';
                });
            }
        }

        /* =========================================================
           TÌM KIẾM TRỰC TIẾP TRÊN HEADER
           ========================================================= */
        function initSearch() {
            const input = document.getElementById('headerSearchInput');
            const dropdown = document.getElementById('searchDropdown');
            const form = document.getElementById('headerSearchForm');

            function renderResults(keyword) {
                const q = keyword.trim().toLowerCase();
                if (!q) {
                    dropdown.classList.add('hidden');
                    return;
                }
                const matches = productsData.filter(c =>
                    c.name.toLowerCase().includes(q) || c.seats.toLowerCase().includes(q)
                );

                if (matches.length === 0) {
                    dropdown.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy mẫu xe phù hợp. Gọi <strong>0905 494 974</strong> để được tư vấn ngay!</div>`;
                } else {
                    dropdown.innerHTML = matches.map(car => `
                        <button type="button" onclick="openCarDetail('${car.id}'); document.getElementById('searchDropdown').classList.add('hidden');" class="w-full flex items-center gap-2.5 p-2 rounded-lg hover:bg-slate-100 text-left">
                            <img src="${driveUrl(car.driveId, 200)}" alt="${car.name}" class="w-12 h-10 rounded object-cover shrink-0" data-drive-id="${car.driveId}" data-fallback-text="XE" onerror="handleDriveImgError(this)">
                            <div class="min-w-0 flex-1">
                                <p class="text-xs font-bold text-slate-800 truncate">${car.name}</p>
                                <p class="text-[11px] font-bold text-[#d92d20]">${formatVND(car.price)} <span class="text-slate-400 line-through font-normal">${formatVND(car.oldPrice)}</span></p>
                            </div>
                        </button>
                    `).join('');
                }
                dropdown.classList.remove('hidden');
            }

            input.addEventListener('input', () => renderResults(input.value));
            form.addEventListener('submit', (e) => {
                e.preventDefault();
                renderResults(input.value);
            });

            document.addEventListener('click', (e) => {
                if (!form.contains(e.target) && !dropdown.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        }

        /* =========================================================
           KHỞI TẠO TOÀN BỘ SỰ KIỆN TRANG WEB
           ========================================================= */
        document.addEventListener('DOMContentLoaded', () => {
            renderServices();
            renderProducts();
            renderBlogPosts('all');
            updateCartUI();
            initSlider();
            initSearch();

            // Tab bảng giá xe
            document.querySelectorAll('.pricing-tab-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.pricing-tab-btn').forEach(b => b.classList.remove('active'));
                    document.querySelectorAll('.pricing-panel').forEach(p => p.classList.add('hidden'));
                    btn.classList.add('active');
                    const panel = document.getElementById('panel-' + btn.dataset.tab);
                    if (panel) panel.classList.remove('hidden');
                });
            });

            // Tab danh mục bài viết trang chủ
            document.querySelectorAll('#blogCategoryTabs .home-cat-chip').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('#blogCategoryTabs .home-cat-chip').forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');
                    renderBlogPosts(btn.dataset.cat);
                });
            });

            // Drawer Mobile Menu & Cart
            const overlay = document.getElementById('drawerOverlay');
            const mobileDrawer = document.getElementById('mobileMenuDrawer');
            const cartDrawer = document.getElementById('cartDrawer');

            function closeAllDrawers() {
                overlay.classList.remove('open');
                mobileDrawer.classList.remove('open');
                cartDrawer.classList.remove('open');
            }

            document.getElementById('openMobileMenuBtn').addEventListener('click', () => {
                overlay.classList.add('open');
                mobileDrawer.classList.add('open');
            });
            document.getElementById('closeMobileMenuBtn').addEventListener('click', closeAllDrawers);

            document.getElementById('openCartBtn').addEventListener('click', () => {
                overlay.classList.add('open');
                cartDrawer.classList.add('open');
            });
            document.getElementById('closeCartBtn').addEventListener('click', closeAllDrawers);
            overlay.addEventListener('click', closeAllDrawers);

            document.querySelectorAll('.mobile-nav-close').forEach(link => {
                link.addEventListener('click', closeAllDrawers);
            });

            // Accordion menu con trên điện thoại
            document.querySelectorAll('.accordion-toggle').forEach(btn => {
                btn.addEventListener('click', () => {
                    const body = btn.nextElementSibling;
                    const icon = btn.querySelector('i');
                    body.classList.toggle('hidden');
                    icon.classList.toggle('rotate-180');
                });
            });

            // Nút gửi yêu cầu từ giỏ xe
            document.getElementById('checkoutCartBtn').addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Giỏ xe đang trống. Vui lòng chọn mẫu xe trước!');
                    return;
                }
                const summary = cart.map(i => `${i.name} (x${i.qty})`).join('; ');
                document.getElementById('qNote').value = 'Danh sách xe cần đặt: ' + summary;
                closeAllDrawers();
                document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
                document.getElementById('qName').focus();
                showToast('Đã chuyển danh sách xe vào form báo giá. Vui lòng điền SĐT để xác nhận!');
            });

            // Đóng modal chi tiết
            document.getElementById('closeDetailModalBtn').addEventListener('click', closeDetailModal);
            document.getElementById('detailModal').addEventListener('click', (e) => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });

            // Xử lý Form yêu cầu báo giá trang chủ
            document.getElementById('quoteForm').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                if (!name || !phone) {
                    showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
                    return;
                }
                showToast('Cảm ơn ' + name + '! Tiến Dũng Travel (0905 494 974) đã nhận yêu cầu và sẽ gọi báo giá ngay.');
                e.target.reset();
            });
        });
    </script>
</body>
</html>
