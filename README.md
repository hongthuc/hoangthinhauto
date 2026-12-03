<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Hoàng Thịnh Auto | Gara Sửa Chữa &amp; Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng - hoangthinhauto.com</title>
  <meta name="description" content="Hoàng Thịnh Auto - 252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện - điện lạnh ô tô và cứu hộ 24/7. Hotline: 0905 928 928 - 0932 583 648." />

  <!-- Ảnh thumbnail chia sẻ link trang web (Open Graph & Twitter Card sử dụng Logo Hoàng Thịnh Auto) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Hoàng Thịnh Auto" />
  <meta property="og:title" content="Hoàng Thịnh Auto - Trung Tâm Sửa Chữa &amp; Bảo Dưỡng Ô Tô Đà Nẵng" />
  <meta property="og:description" content="Bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện lạnh ô tô, cứu hộ 24/7 tại 252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng." />
  <meta property="og:url" content="https://hoangthinhauto.com" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_=w800" />
  <meta property="og:image:alt" content="Logo Hoàng Thịnh Auto" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Hoàng Thịnh Auto - hoangthinhauto.com" />
  <meta name="twitter:description" content="Gara sửa chữa ô tô chuyên nghiệp tại 252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_=w800" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_=w256" />

  <!-- Font Inter chuẩn tiếng Việt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              red: '#c81e1e',
              redDark: '#9b1c1c',
              navy: '#0f1e36',
              navyLight: '#1c3152',
              gold: '#d97706',
              light: '#f5f7fa',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ==========================================================================
       CẤU HÌNH CHUNG - CHUẨN FLATSOME UX BUILDER & CHỐNG TRÀN VIỀN TUYỆT ĐỐI
       ========================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #ffffff;
      color: #1e293b;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 95% kích thước màn hình máy tính */
    .ht-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 768px) {
      .ht-container {
        width: 95%;
        max-width: 95%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* ==========================================================================
       BANNER TỰ TRƯỢT CHUYÊN NGHIỆP
       - Máy tính: tỷ lệ chuẩn 1920 x 1000 px
       - Điện thoại: tỷ lệ chuẩn 300 x 250 px
       - Chữ và hình ảnh nằm trọn trong khung an toàn, cách xa viền
       ========================================================================== */
    .ht-banner-viewport {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #0f1e36;
      aspect-ratio: 300 / 250;
      border-radius: 10px;
    }

    @media (min-width: 768px) {
      .ht-banner-viewport {
        aspect-ratio: 1920 / 1000;
        border-radius: 12px;
      }
    }

    .ht-banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .ht-banner-slide {
      position: relative;
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      overflow: hidden;
    }

    .ht-banner-bg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
    }

    .ht-banner-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(95deg, rgba(11, 23, 42, 0.90) 0%, rgba(15, 30, 54, 0.72) 55%, rgba(15, 30, 54, 0.42) 100%);
    }

    /* Vùng nội dung an toàn cách xa 4 mép banner trên cả điện thoại và máy tính */
    .ht-banner-safe {
      position: relative;
      z-index: 2;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 20px 38px 30px 38px;
    }

    @media (min-width: 768px) {
      .ht-banner-safe {
        padding: 48px 96px 56px 96px;
      }
    }

    @media (min-width: 1280px) {
      .ht-banner-safe {
        padding: 64px 128px 72px 128px;
      }
    }

    .ht-banner-title {
      font-weight: 800;
      color: #ffffff;
      line-height: 1.25;
      font-size: clamp(14px, 4.3vw, 19px);
      max-width: 100%;
      word-break: break-word;
    }

    .ht-banner-sub {
      color: #e2e8f0;
      line-height: 1.4;
      font-size: clamp(10.5px, 3vw, 13px);
      max-width: 100%;
      margin-top: 6px;
    }

    @media (min-width: 768px) {
      .ht-banner-title {
        font-size: clamp(24px, 3.2vw, 50px);
        max-width: 78%;
        line-height: 1.18;
      }
      .ht-banner-sub {
        font-size: clamp(14px, 1.35vw, 20px);
        max-width: 65%;
        margin-top: 14px;
        line-height: 1.55;
      }
    }

    /* ==========================================================================
       MENU MÁY TÍNH 1 HÀNG KHÔNG XUỐNG DÒNG & DROPDOWN FLATSOME
       ========================================================================== */
    .ht-nav-link {
      white-space: nowrap;
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.01em;
      transition: color 0.2s ease, background-color 0.2s ease;
    }

    .ht-dropdown:hover .ht-dropdown-menu,
    .ht-dropdown:focus-within .ht-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .ht-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
    }

    /* Đường gạch chân tiêu đề phong cách Flatsome */
    .ht-section-heading {
      position: relative;
      display: inline-block;
      padding-bottom: 10px;
    }
    .ht-section-heading::after {
      content: "";
      position: absolute;
      left: 50%;
      bottom: 0;
      transform: translateX(-50%);
      width: 56px;
      height: 3px;
      background-color: #c81e1e;
      border-radius: 999px;
    }
    .ht-section-heading-left::after {
      left: 0;
      transform: none;
    }

    /* Đảm bảo tên sản phẩm 2 cột trên mobile hiển thị đầy đủ, không tràn viền */
    .ht-product-title {
      word-break: break-word;
      overflow-wrap: anywhere;
      line-height: 1.38;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi bật */
    @keyframes htPulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.55); }
      70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(200, 30, 30, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 30, 30, 0); }
    }
    .ht-hotline-pulse {
      animation: htPulseRing 2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-slate-800">

  <!-- ======================================================================
       HEADER CHUẨN FLATSOME (KHÔNG CÓ THANH CHỈNH SỬA UXBUILDER, KHÔNG NÚT GỌI NGAY)
       - Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng
       - Hàng dưới (Máy tính): Menu danh mục 1 hàng gọn đẹp không xuống dòng
       ====================================================================== -->
  <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
    <!-- Hàng 1: Logo + Tìm kiếm + Giỏ hàng -->
    <div class="ht-container py-2.5 md:py-3">
      <div class="flex items-center justify-between gap-2 md:gap-6">
        <!-- Nút mở menu trên điện thoại + Logo -->
        <div class="flex items-center gap-2 min-w-0 shrink-0">
          <button
            id="mobileMenuBtn"
            type="button"
            aria-label="Mở danh mục trang web"
            class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-100 active:scale-95 transition shrink-0"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>

          <!-- Logo chỉnh gọn nhỏ lại -->
          <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
            <img
              src="https://lh3.googleusercontent.com/d/1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_=w400"
              data-drive-id="1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_"
              data-fallback-label="HOANG THINH AUTO"
              onerror="handleImgFallback(this)"
              alt="Logo Hoàng Thịnh Auto"
              class="h-9 sm:h-10 md:h-11 w-auto max-w-[118px] sm:max-w-[140px] object-contain rounded"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-sm md:text-base font-extrabold text-brand-navy tracking-tight group-hover:text-brand-red transition">HOÀNG THỊNH AUTO</span>
              <span class="text-[11px] font-medium text-slate-500">hoangthinhauto.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm trên máy tính / tablet -->
        <form id="desktopSearchForm" class="hidden md:flex flex-1 max-w-xl items-center">
          <div class="relative w-full">
            <input
              id="desktopSearchInput"
              type="text"
              placeholder="Tìm dịch vụ bảo dưỡng, động cơ, gầm, điện lạnh, phụ tùng..."
              class="w-full h-10 pl-4 pr-11 text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1 h-8 w-9 inline-flex items-center justify-center rounded-md bg-brand-red text-white hover:bg-brand-redDark transition"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
            </button>
          </div>
        </form>

        <!-- Nút Tìm kiếm (Mobile) & Giỏ hàng (Mobile + Desktop) - KHÔNG để nút gọi ngay tránh tràn viền -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobileSearchToggle"
            type="button"
            aria-label="Tìm kiếm trên điện thoại"
            class="md:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 bg-slate-50 text-brand-navy hover:bg-slate-100 transition"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </button>

          <button
            id="openCartBtn"
            type="button"
            aria-label="Mở giỏ hàng"
            class="relative inline-flex items-center gap-1.5 h-9 md:h-10 px-2.5 md:px-3.5 rounded-lg border border-slate-200 bg-slate-50 hover:border-brand-red hover:bg-red-50 text-brand-navy transition"
          >
            <svg class="w-5 h-5 text-brand-red shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2 9m12-9l2 9m-9-4a1 1 0 100 2 1 1 0 000-2zm8 0a1 1 0 100 2 1 1 0 000-2z" />
            </svg>
            <span class="hidden sm:inline text-xs md:text-sm font-semibold whitespace-nowrap">Giỏ hàng</span>
            <span id="cartCount" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold text-white bg-brand-red rounded-full">0</span>
          </button>
        </div>
      </div>

      <!-- Thanh tìm kiếm sổ xuống trên điện thoại -->
      <form id="mobileSearchForm" class="hidden md:hidden mt-2.5">
        <div class="relative w-full">
          <input
            id="mobileSearchInput"
            type="text"
            placeholder="Tìm dịch vụ, phụ tùng ô tô..."
            class="w-full h-9 pl-3 pr-10 text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white"
          />
          <button
            type="submit"
            aria-label="Tìm"
            class="absolute right-1 top-1 h-7 w-8 inline-flex items-center justify-center rounded-md bg-brand-red text-white"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m1.85-5.15a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </button>
        </div>
      </form>
    </div>

    <!-- Hàng 2 (Máy tính): Danh mục chính viết liền trên 1 hàng, chữ gọn nhỏ, không xuống dòng -->
    <nav aria-label="Danh mục chính" class="hidden md:block bg-brand-navy text-white border-t border-slate-800">
      <div class="ht-container">
        <ul class="flex flex-nowrap items-center justify-between lg:justify-center lg:gap-8 h-11">
          <li class="shrink-0">
            <a href="#trang-chu" class="ht-nav-link inline-flex items-center h-11 px-2 text-white hover:text-amber-300">Trang chủ</a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="ht-nav-link inline-flex items-center h-11 px-2 text-white hover:text-amber-300">Giới thiệu</a>
          </li>
          <!-- Dropdown Dịch vụ sửa chữa -->
          <li class="relative ht-dropdown shrink-0">
            <a href="#dich-vu" class="ht-nav-link inline-flex items-center gap-1 h-11 px-2 text-white hover:text-amber-300">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="ht-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <a href="#dich-vu" onclick="focusService(0)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">Bảo dưỡng định kỳ</a>
              <a href="#dich-vu" onclick="focusService(1)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">Sửa chữa Động cơ – Hộp số</a>
              <a href="#dich-vu" onclick="focusService(2)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
              <a href="#dich-vu" onclick="focusService(3)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">Điện – Điện lạnh ô tô</a>
              <a href="#dich-vu" onclick="focusService(4)" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red">Cứu hộ ô tô 24/7</a>
            </div>
          </li>
          <li class="shrink-0">
            <a href="#bang-gia" class="ht-nav-link inline-flex items-center h-11 px-2 text-white hover:text-amber-300">Bảng giá</a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="ht-nav-link inline-flex items-center h-11 px-2 text-white hover:text-amber-300">Tin tức</a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="ht-nav-link inline-flex items-center h-11 px-2 text-white hover:text-amber-300">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục nhanh gọn trên điện thoại (cuộn ngang mượt, chữ nhỏ gọn không tràn) -->
    <div class="md:hidden bg-brand-navy text-white border-t border-slate-800">
      <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2.5 py-2">
        <a href="#trang-chu" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded bg-white/10 text-white">Trang chủ</a>
        <a href="#gioi-thieu" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded text-slate-100 hover:bg-white/10">Giới thiệu</a>
        <a href="#dich-vu" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded text-slate-100 hover:bg-white/10">Dịch vụ sửa chữa</a>
        <a href="#bang-gia" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded text-slate-100 hover:bg-white/10">Bảng giá</a>
        <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded text-slate-100 hover:bg-white/10">Tin tức</a>
        <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11.5px] font-semibold px-2.5 py-1 rounded text-slate-100 hover:bg-white/10">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- MENU DRAWER TRÊN ĐIỆN THOẠI -->
  <div id="mobileDrawer" class="fixed inset-0 z-50 hidden">
    <div id="mobileDrawerBackdrop" class="absolute inset-0 bg-slate-900/60"></div>
    <aside class="relative w-72 max-w-[85vw] h-full bg-white shadow-2xl flex flex-col overflow-y-auto">
      <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
        <div class="flex items-center gap-2">
          <img
            src="https://lh3.googleusercontent.com/d/1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_=w256"
            data-drive-id="1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_"
            data-fallback-label="HOANG THINH"
            onerror="handleImgFallback(this)"
            alt="Logo Hoàng Thịnh Auto"
            class="h-8 w-auto bg-white rounded px-1 object-contain"
          />
          <span class="text-sm font-bold">HOÀNG THỊNH AUTO</span>
        </div>
        <button id="closeMobileDrawer" type="button" aria-label="Đóng menu" class="w-8 h-8 inline-flex items-center justify-center rounded-lg bg-white/10 text-white">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <nav class="p-3 flex flex-col gap-1 text-sm font-semibold text-slate-800">
        <a href="#trang-chu" class="mobile-nav-item px-3 py-2.5 rounded-lg hover:bg-slate-100">Trang chủ</a>
        <a href="#gioi-thieu" class="mobile-nav-item px-3 py-2.5 rounded-lg hover:bg-slate-100">Giới thiệu</a>
        <div class="border border-slate-200 rounded-lg overflow-hidden my-1">
          <button id="mobileSubToggle" type="button" class="w-full flex items-center justify-between px-3 py-2.5 bg-slate-50 text-brand-navy font-semibold">
            <span>Dịch vụ sửa chữa</span>
            <svg id="mobileSubIcon" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </button>
          <div id="mobileSubList" class="flex flex-col text-[13px] font-medium text-slate-700 bg-white">
            <a href="#dich-vu" onclick="focusService(0)" class="mobile-nav-item px-4 py-2 border-t border-slate-100 hover:text-brand-red">• Bảo dưỡng định kỳ</a>
            <a href="#dich-vu" onclick="focusService(1)" class="mobile-nav-item px-4 py-2 border-t border-slate-100 hover:text-brand-red">• Sửa chữa Động cơ – Hộp số</a>
            <a href="#dich-vu" onclick="focusService(2)" class="mobile-nav-item px-4 py-2 border-t border-slate-100 hover:text-brand-red">• Sửa chữa Gầm – Lái – Phanh</a>
            <a href="#dich-vu" onclick="focusService(3)" class="mobile-nav-item px-4 py-2 border-t border-slate-100 hover:text-brand-red">• Điện – Điện lạnh ô tô</a>
            <a href="#dich-vu" onclick="focusService(4)" class="mobile-nav-item px-4 py-2 border-t border-slate-100 hover:text-brand-red">• Cứu hộ ô tô 24/7</a>
          </div>
        </div>
        <a href="#bang-gia" class="mobile-nav-item px-3 py-2.5 rounded-lg hover:bg-slate-100">Bảng giá</a>
        <a href="#tin-tuc" class="mobile-nav-item px-3 py-2.5 rounded-lg hover:bg-slate-100">Tin tức</a>
        <a href="#lien-he" class="mobile-nav-item px-3 py-2.5 rounded-lg hover:bg-slate-100">Liên hệ</a>
      </nav>
      <div class="mt-auto p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
        <p class="font-bold text-brand-navy">252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</p>
        <p>Hotline: <a href="tel:0905928928" class="font-bold text-brand-red">0905 928 928</a> - <a href="tel:0932583648" class="font-bold text-brand-red">0932 583 648</a></p>
        <p>Website: hoangthinhauto.com</p>
      </div>
    </aside>
  </div>

  <!-- ======================================================================
       MAIN CONTENT - BỐ CỤC ĐƠN GIẢN, CHUẨN FLATSOME UX BUILDER
       ====================================================================== -->
  <main id="trang-chu" class="w-full">

    <!-- ====================================================================
         SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP
         - Kích thước máy tính tỷ lệ 1920 x 1000 px
         - Kích thước điện thoại tỷ lệ 300 x 250 px
         - Chữ cách xa viền ảnh, không bao giờ bị thiếu chữ
         ==================================================================== -->
    <section class="pt-3 md:pt-4 pb-6 md:pb-8 bg-white">
      <div class="ht-container">
        <div id="heroBanner" class="ht-banner-viewport shadow-md">
          <div id="bannerTrack" class="ht-banner-track">

            <!-- Banner 1 -->
            <div class="ht-banner-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1syjrTL2RU3N-e5HpJtDPgptscK8F-cWw=w1920"
                data-drive-id="1syjrTL2RU3N-e5HpJtDPgptscK8F-cWw"
                data-fallback-label="HOANG THINH AUTO DA NANG"
                onerror="handleImgFallback(this)"
                alt="Gara sửa chữa ô tô Hoàng Thịnh Auto Đà Nẵng"
                class="ht-banner-bg"
              />
              <div class="ht-banner-overlay"></div>
              <div class="ht-banner-safe">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400 mb-1 md:mb-2">
                  HOÀNG THỊNH AUTO • 252 LÊ ĐẠI HÀNH, ĐÀ NẴNG
                </p>
                <h1 class="ht-banner-title">
                  TRUNG TÂM BẢO DƯỠNG &amp; SỬA CHỮA Ô TÔ CHUYÊN NGHIỆP
                </h1>
                <p class="ht-banner-sub">
                  Chẩn đoán lỗi chuẩn hãng – Bảo dưỡng định kỳ – Đại tu Động cơ, Hộp số, Gầm phanh &amp; Điện lạnh uy tín tại Đà Nẵng.
                </p>
                <div class="mt-3 md:mt-6 flex flex-wrap items-center gap-2 md:gap-3">
                  <a href="#form-bao-gia" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] md:text-sm font-bold shadow transition">
                    Nhận báo giá nhanh
                  </a>
                  <a href="#dich-vu" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/95 hover:bg-white text-brand-navy text-[11px] md:text-sm font-bold shadow transition">
                    Xem dịch vụ
                  </a>
                </div>
              </div>
            </div>

            <!-- Banner 2 -->
            <div class="ht-banner-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w1920"
                data-drive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy"
                data-fallback-label="CUU HO O TO 24/7 HOANG THINH AUTO"
                onerror="handleImgFallback(this)"
                alt="Dịch vụ cứu hộ và sửa chữa kỹ thuật Hoàng Thịnh Auto"
                class="ht-banner-bg"
              />
              <div class="ht-banner-overlay"></div>
              <div class="ht-banner-safe">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400 mb-1 md:mb-2">
                  CỨU HỘ Ô TÔ 24/7 • HỖ TRỢ NHANH CHÓNG
                </p>
                <h2 class="ht-banner-title">
                  SỬA CHỮA CHUYÊN SÂU – PHỤ TÙNG CHÍNH HÃNG MINH BẠCH
                </h2>
                <p class="ht-banner-sub">
                  Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe sự cố 24/7. Báo giá rõ ràng trước khi sửa, bảo hành chu đáo.
                </p>
                <div class="mt-3 md:mt-6 flex flex-wrap items-center gap-2 md:gap-3">
                  <a href="tel:0905928928" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] md:text-sm font-bold shadow transition">
                    Hotline: 0905 928 928
                  </a>
                  <a href="#bang-gia" class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/95 hover:bg-white text-brand-navy text-[11px] md:text-sm font-bold shadow transition">
                    Xem bảng giá
                  </a>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển trái/phải đặt sát mép không đè chữ -->
          <button
            id="prevSlideBtn"
            type="button"
            aria-label="Banner trước"
            class="absolute left-1.5 md:left-4 top-1/2 -translate-y-1/2 z-10 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition"
          >
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
          <button
            id="nextSlideBtn"
            type="button"
            aria-label="Banner tiếp theo"
            class="absolute right-1.5 md:right-4 top-1/2 -translate-y-1/2 z-10 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition"
          >
            <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>

          <!-- Chấm chỉ báo 2 banner -->
          <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
            <button type="button" data-slide="0" aria-label="Chuyển tới banner 1" class="banner-dot w-6 h-1.5 md:h-2 rounded-full bg-brand-red transition-all"></button>
            <button type="button" data-slide="1" aria-label="Chuyển tới banner 2" class="banner-dot w-2.5 h-1.5 md:h-2 rounded-full bg-white/60 transition-all"></button>
          </div>
        </div>

        <!-- 4 Giá trị cam kết gọn gàng kiểu otobaokhoa.com (không dùng nhãn dán nổi) -->
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 md:gap-4 mt-4">
          <div class="flex items-center gap-3 p-3 md:p-4 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs md:text-sm font-bold text-brand-navy leading-snug">Cứu hộ ô tô 24/7</p>
              <p class="text-[11px] md:text-xs text-slate-600 truncate">Hỗ trợ nhanh tại Đà Nẵng</p>
            </div>
          </div>
          <div class="flex items-center gap-3 p-3 md:p-4 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs md:text-sm font-bold text-brand-navy leading-snug">Phụ tùng chính hãng</p>
              <p class="text-[11px] md:text-xs text-slate-600 truncate">Bảo hành minh bạch</p>
            </div>
          </div>
          <div class="flex items-center gap-3 p-3 md:p-4 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-navy text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M14.7 6.3a1 1 0 000 1.4l1.6 1.6a1 1 0 001.4 0l3.77-3.77a6 6 0 01-7.94 7.94l-6.91 6.91a2.12 2.12 0 01-3-3l6.91-6.91a6 6 0 017.94-7.94l-3.76 3.76z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs md:text-sm font-bold text-brand-navy leading-snug">Kỹ thuật viên giỏi</p>
              <p class="text-[11px] md:text-xs text-slate-600 truncate">Kinh nghiệm đa dòng xe</p>
            </div>
          </div>
          <div class="flex items-center gap-3 p-3 md:p-4 rounded-xl bg-slate-50 border border-slate-200">
            <div class="w-9 h-9 md:w-11 md:h-11 rounded-lg bg-brand-red text-white flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg>
            </div>
            <div class="min-w-0">
              <p class="text-xs md:text-sm font-bold text-brand-navy leading-snug">Báo giá rõ ràng</p>
              <p class="text-[11px] md:text-xs text-slate-600 truncate">Duyệt giá trước khi làm</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ====================================================================
         SECTION 2: DANH MỤC DỊCH VỤ SỬA CHỮA (5 DỊCH VỤ CHÍNH + ĐÚNG 5 ẢNH DRIVE)
         - Chữ danh mục nhỏ gọn, dễ nhìn trên cả điện thoại và máy tính
         ==================================================================== -->
    <section id="dich-vu" class="py-10 md:py-14 bg-slate-50 border-y border-slate-200">
      <div class="ht-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-10">
          <h2 class="ht-section-heading text-xl md:text-3xl font-extrabold text-brand-navy uppercase">
            Dịch Vụ Sửa Chữa Ô Tô
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600">
            Hoàng Thịnh Auto cung cấp đầy đủ giải pháp bảo dưỡng, sửa chữa và cứu hộ ô tô chuẩn kỹ thuật tại Cẩm Lệ, Đà Nẵng.
          </p>
        </div>

        <!-- Lưới 5 dịch vụ chính: 2 cột trên điện thoại, 5 cột gọn đẹp trên màn hình máy tính -->
        <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 md:gap-4">
          <!-- Render tự động bằng JS từ dữ liệu chuẩn -->
        </div>
      </div>
    </section>

    <!-- ====================================================================
         SECTION 3: GIỚI THIỆU HOÀNG THỊNH AUTO (PHONG CÁCH OTOBAOKHOA.COM)
         ==================================================================== -->
    <section id="gioi-thieu" class="py-10 md:py-16 bg-white">
      <div class="ht-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-10 items-center">
          <!-- Ảnh tổng quan Gara -->
          <div class="lg:col-span-6">
            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1syjrTL2RU3N-e5HpJtDPgptscK8F-cWw=w1200"
                data-drive-id="1syjrTL2RU3N-e5HpJtDPgptscK8F-cWw"
                data-fallback-label="GARA HOANG THINH AUTO"
                onerror="handleImgFallback(this)"
                alt="Xưởng sửa chữa ô tô Hoàng Thịnh Auto 252 Lê Đại Hành Đà Nẵng"
                class="w-full h-60 sm:h-80 md:h-[380px] object-cover"
              />
            </div>
          </div>

          <!-- Nội dung giới thiệu -->
          <div class="lg:col-span-6 space-y-4">
            <h2 class="ht-section-heading ht-section-heading-left text-xl md:text-3xl font-extrabold text-brand-navy uppercase">
              Về Hoàng Thịnh Auto
            </h2>
            <p class="text-sm md:text-base text-slate-700 leading-relaxed">
              Tọa lạc tại mặt tiền đường <strong>252 Lê Đại Hành, Phường Hòa Thọ Đông, Quận Cẩm Lệ, TP. Đà Nẵng</strong>,
              <strong>Công ty TNHH Dịch Vụ và Thương Mại Hoàng Thịnh Auto</strong> là trung tâm bảo dưỡng, sửa chữa và cứu hộ ô tô được đông đảo chủ xe tin tưởng lựa chọn.
            </p>
            <p class="text-sm md:text-base text-slate-600 leading-relaxed">
              Xưởng được đầu tư đầy đủ cầu nâng 2 trụ chuyên dụng, máy đọc lỗi chẩn đoán điện tử hiện đại cùng đội ngũ thợ kỹ thuật tay nghề cao, chuyên sửa chữa các dòng xe phổ thông đến cao cấp (Toyota, Hyundai, Mazda, Kia, Honda, Ford, Mitsubishi, Mercedes, BMW...).
            </p>

            <div class="grid grid-cols-2 gap-3 pt-2">
              <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                <p class="text-lg md:text-2xl font-extrabold text-brand-red">5.000+</p>
                <p class="text-xs md:text-sm font-medium text-slate-600">Lượt xe bảo dưỡng &amp; sửa chữa</p>
              </div>
              <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200">
                <p class="text-lg md:text-2xl font-extrabold text-brand-navy">100%</p>
                <p class="text-xs md:text-sm font-medium text-slate-600">Báo giá minh bạch trước khi làm</p>
              </div>
            </div>

            <div class="pt-2 flex flex-wrap gap-3">
              <a href="#form-bao-gia" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition">
                Đặt lịch bảo dưỡng
              </a>
              <a href="#hinh-anh-gara" class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-sm font-bold transition">
                Xem hình ảnh xưởng
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ====================================================================
         SECTION 4: GÓI DỊCH VỤ & PHỤ TÙNG CHÍNH HÃNG (SẢN PHẨM)
         - Chia thành 2 cột trên giao diện điện thoại (grid-cols-2)
         - Tên sản phẩm hiển thị đầy đủ rõ nét, không bị tràn hay thiếu chữ
         - Kết nối trực tiếp với nút tìm kiếm và giỏ hàng trên Header
         ==================================================================== -->
    <section id="san-pham" class="py-10 md:py-14 bg-slate-50 border-t border-slate-200">
      <div class="ht-container">
        <div class="text-center max-w-2xl mx-auto mb-6">
          <h2 class="ht-section-heading text-xl md:text-3xl font-extrabold text-brand-navy uppercase">
            Gói Dịch Vụ &amp; Phụ Tùng Ô Tô
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600">
            Lựa chọn gói bảo dưỡng và phụ tùng thay thế chính hãng, thêm vào giỏ hàng để nhận báo giá ưu đãi.
          </p>
        </div>

        <!-- Bộ lọc danh mục gọn gàng (chữ nhỏ gọn, không tràn viền) -->
        <div id="productFilterBar" class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6">
          <button type="button" data-cat="all" class="filter-btn active px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-brand-red text-white transition">Tất cả</button>
          <button type="button" data-cat="bao-duong" class="filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand-red hover:text-brand-red transition">Bảo dưỡng định kỳ</button>
          <button type="button" data-cat="dong-co" class="filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand-red hover:text-brand-red transition">Động cơ – Hộp số</button>
          <button type="button" data-cat="gam-phanh" class="filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand-red hover:text-brand-red transition">Gầm – Lái – Phanh</button>
          <button type="button" data-cat="dien-lanh" class="filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand-red hover:text-brand-red transition">Điện – Điện lạnh</button>
          <button type="button" data-cat="cuu-ho" class="filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand-red hover:text-brand-red transition">Cứu hộ 24/7</button>
        </div>

        <!-- Thông báo kết quả tìm kiếm (nếu có) -->
        <div id="searchStatusBar" class="hidden mb-4 flex items-center justify-between bg-white border border-slate-200 rounded-lg px-4 py-2.5 text-xs sm:text-sm">
          <span id="searchStatusText" class="text-slate-700 font-medium"></span>
          <button id="clearSearchBtn" type="button" class="text-brand-red font-bold hover:underline ml-2 shrink-0">Xóa tìm kiếm</button>
        </div>

        <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4 cột trên máy tính -->
        <div id="productsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5">
          <!-- Render bằng JS -->
        </div>
      </div>
    </section>

    <!-- ====================================================================
         SECTION 5: BẢNG GIÁ DỊCH VỤ MINH BẠCH
         ==================================================================== -->
    <section id="bang-gia" class="py-10 md:py-14 bg-white border-t border-slate-200">
      <div class="ht-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-10">
          <h2 class="ht-section-heading text-xl md:text-3xl font-extrabold text-brand-navy uppercase">
            Bảng Giá Dịch Vụ Tham Khảo
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600">
            Mức giá niêm yết công khai. Chi phí thực tế sẽ được kỹ thuật viên kiểm tra và báo chính xác theo dòng xe trước khi thực hiện.
          </p>
        </div>

        <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
          <table class="w-full text-left border-collapse min-w-[560px]">
            <thead>
              <tr class="bg-brand-navy text-white text-xs sm:text-sm uppercase">
                <th class="py-3.5 px-4 font-bold">Hạng mục dịch vụ</th>
                <th class="py-3.5 px-4 font-bold">Nội dung công việc tiêu chuẩn</th>
                <th class="py-3.5 px-4 font-bold text-right whitespace-nowrap">Giá tham khảo</th>
                <th class="py-3.5 px-4 font-bold text-center whitespace-nowrap">Đặt lịch</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-xs sm:text-sm bg-white">
              <tr class="hover:bg-slate-50">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 5.000km</td>
                <td class="py-3.5 px-4 text-slate-600">Thay nhớt động cơ, vệ sinh lọc gió động cơ/điều hòa, kiểm tra 18 hạng mục an toàn</td>
                <td class="py-3.5 px-4 font-bold text-brand-red text-right whitespace-nowrap">Từ 650.000đ</td>
                <td class="py-3.5 px-4 text-center"><button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="px-3 py-1.5 rounded-md bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Đặt ngay</button></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 10.000km - 40.000km</td>
                <td class="py-3.5 px-4 text-slate-600">Thay nhớt, lọc nhớt, lọc gió, vệ sinh họng ga, bảo dưỡng 4 bánh phanh, kiểm tra gầm</td>
                <td class="py-3.5 px-4 font-bold text-brand-red text-right whitespace-nowrap">Từ 1.250.000đ</td>
                <td class="py-3.5 px-4 text-center"><button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="px-3 py-1.5 rounded-md bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Đặt ngay</button></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                <td class="py-3.5 px-4 text-slate-600">Xử lý chảy nhớt, máy yếu, hao xăng, bảo dưỡng/đại tu động cơ &amp; hộp số tự động/số sàn</td>
                <td class="py-3.5 px-4 font-bold text-brand-red text-right whitespace-nowrap">Kiểm tra báo giá</td>
                <td class="py-3.5 px-4 text-center"><button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 rounded-md bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Đặt ngay</button></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Hệ thống Gầm – Lái – Phanh</td>
                <td class="py-3.5 px-4 text-slate-600">Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng thắng/má phanh, thay rô-tuyn</td>
                <td class="py-3.5 px-4 font-bold text-brand-red text-right whitespace-nowrap">Từ 450.000đ</td>
                <td class="py-3.5 px-4 text-center"><button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 rounded-md bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Đặt ngay</button></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                <td class="py-3.5 px-4 text-slate-600">Vệ sinh dàn lạnh nội soi, bơm gas lạnh, đọc lỗi ECU chuyên dụng, sửa máy phát/đề</td>
                <td class="py-3.5 px-4 font-bold text-brand-red text-right whitespace-nowrap">Từ 500.000đ</td>
                <td class="py-3.5 px-4 text-center"><button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 rounded-md bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Đặt ngay</button></td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7</td>
                <td class="py-3.5 px-4 text-slate-600">Kích bình ắc quy tận nơi, thay lốp dự phòng, cẩu kéo xe gặp sự cố về xưởng</td>
                <td class="py-3.5 px-4 font-bold text-brand-red text-right whitespace-nowrap">Từ 300.000đ</td>
                <td class="py-3.5 px-4 text-center"><button type="button" onclick="selectQuoteService('Cứu hộ ô tô 24/7')" class="px-3 py-1.5 rounded-md bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">Đặt ngay</button></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ====================================================================
         SECTION 6: HÌNH ẢNH THỰC TẾ TẠI GARA (ĐỦ 9 ẢNH THỰC TẾ TỪ GOOGLE DRIVE)
         ==================================================================== -->
    <section id="hinh-anh-gara" class="py-10 md:py-14 bg-slate-50 border-t border-slate-200">
      <div class="ht-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-10">
          <h2 class="ht-section-heading text-xl md:text-3xl font-extrabold text-brand-navy uppercase">
            Hình Ảnh Thực Tế Tại Gara
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600">
            Cơ sở vật chất và quy trình sửa chữa thực tế hàng ngày tại Hoàng Thịnh Auto – 252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng.
          </p>
        </div>

        <div id="galleryGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 sm:gap-4">
          <!-- Render đủ 9 ảnh thực tế bằng JS -->
        </div>
      </div>
    </section>

    <!-- ====================================================================
         SECTION 7: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC - 3 ẢNH DRIVE)
         ==================================================================== -->
    <section id="tin-tuc" class="py-10 md:py-14 bg-white border-t border-slate-200">
      <div class="ht-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-10">
          <h2 class="ht-section-heading text-xl md:text-3xl font-extrabold text-brand-navy uppercase">
            Tin Tức &amp; Cẩm Nang Ô Tô
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600">
            Chia sẻ kinh nghiệm chăm sóc, bảo dưỡng định kỳ và xử lý sự cố xe an toàn từ kỹ thuật viên Hoàng Thịnh Auto.
          </p>
        </div>

        <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-4 md:gap-6">
          <!-- Render 3 bài viết với 3 ảnh tin tức chuẩn từ Google Drive -->
        </div>
      </div>
    </section>

    <!-- ====================================================================
         SECTION 8: FORM YÊU CẦU & BÁO GIÁ + GOOGLE MAP + FANPAGE TRANG CHỦ
         ==================================================================== -->
    <section id="lien-he" class="py-10 md:py-16 bg-slate-50 border-t border-slate-200">
      <div class="ht-container">
        <div class="text-center max-w-2xl mx-auto mb-7 md:mb-10">
          <h2 class="ht-section-heading text-xl md:text-3xl font-extrabold text-brand-navy uppercase">
            Yêu Cầu Báo Giá &amp; Liên Hệ Gara
          </h2>
          <p class="mt-3 text-xs sm:text-sm md:text-base text-slate-600">
            Để lại thông tin dòng xe và tình trạng cần kiểm tra, Hoàng Thịnh Auto sẽ liên hệ tư vấn và báo giá nhanh nhất.
          </p>
        </div>

        <!-- Hàng 1: Form yêu cầu báo giá + Thông tin liên hệ & Fanpage -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 mb-6">
          <!-- Form Yêu Cầu & Báo Giá Trang Chủ -->
          <div id="form-bao-gia" class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm p-5 md:p-7">
            <h3 class="text-lg md:text-xl font-extrabold text-brand-navy mb-1">Gửi Yêu Cầu Tư Vấn &amp; Báo Giá</h3>
            <p class="text-xs sm:text-sm text-slate-600 mb-5">Miễn phí kiểm tra tổng quát và báo giá chi tiết từng hạng mục trước khi sửa chữa.</p>

            <form id="quoteForm" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qName" class="block text-xs font-bold text-slate-700 mb-1.5">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-bold text-slate-700 mb-1.5">Số điện thoại *</label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0905 xxx xxx" class="w-full h-10 px-3.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qCar" class="block text-xs font-bold text-slate-700 mb-1.5">Dòng xe / Đời xe</label>
                  <input id="qCar" type="text" placeholder="VD: Mazda 3 2021, Toyota Vios..." class="w-full h-10 px-3.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="qService" class="block text-xs font-bold text-slate-700 mb-1.5">Dịch vụ cần báo giá</label>
                  <select id="qService" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-red">
                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km...)</option>
                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                    <option value="Tư vấn phụ tùng &amp; hạng mục khác">Tư vấn phụ tùng &amp; hạng mục khác</option>
                  </select>
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-bold text-slate-700 mb-1.5">Tình trạng xe / Yêu cầu cụ thể</label>
                <textarea id="qNote" rows="3" placeholder="Mô tả tình trạng xe (máy yếu, điều hòa không mát, cần thay nhớt, báo giá phụ tùng...)" class="w-full p-3.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red"></textarea>
              </div>

              <button type="submit" class="w-full sm:w-auto px-7 py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold shadow-sm transition">
                Gửi yêu cầu báo giá ngay
              </button>
            </form>
          </div>

          <!-- Khối Fanpage Facebook Hoàng Thịnh Auto đưa ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm p-5 flex flex-col justify-between">
            <div>
              <h3 class="text-lg font-extrabold text-brand-navy mb-1">Fanpage Hoàng Thịnh Auto</h3>
              <p class="text-xs sm:text-sm text-slate-600 mb-4">Theo dõi Fanpage để cập nhật hình ảnh sửa chữa thực tế và ưu đãi bảo dưỡng mới nhất.</p>

              <!-- Thẻ giới thiệu Fanpage trực quan + Plugin nhúng Facebook -->
              <div class="rounded-xl border border-slate-200 overflow-hidden bg-slate-50 mb-4">
                <div class="p-3.5 bg-brand-navy text-white flex items-center gap-3">
                  <img
                    src="https://lh3.googleusercontent.com/d/1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_=w256"
                    data-drive-id="1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_"
                    data-fallback-label="HT"
                    onerror="handleImgFallback(this)"
                    alt="Avatar Fanpage Hoàng Thịnh Auto"
                    class="w-12 h-12 rounded-lg bg-white p-1 object-contain shrink-0"
                  />
                  <div class="min-w-0">
                    <p class="text-sm font-bold truncate">Hoàng Thịnh Auto Đà Nẵng</p>
                    <p class="text-[11px] text-slate-300 truncate">252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</p>
                  </div>
                </div>
                <!-- Facebook Page Plugin iframe -->
                <div class="w-full bg-white overflow-hidden">
                  <iframe
                    title="Fanpage Hoàng Thịnh Auto"
                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100057459009104&tabs=timeline&width=500&height=230&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                    class="w-full h-[230px] border-0 block"
                    scrolling="no"
                    allowfullscreen="true"
                    loading="lazy"
                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                  ></iframe>
                </div>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-2.5">
              <a
                href="https://www.facebook.com/profile.php?id=100057459009104"
                target="_blank"
                rel="noopener noreferrer"
                class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-[#1877F2] hover:bg-[#1464cc] text-white text-xs sm:text-sm font-bold transition"
              >
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12.07C22 6.5 17.52 2 12 2S2 6.5 2 12.07c0 5.02 3.66 9.18 8.44 9.93v-7.03H7.9v-2.9h2.54V9.85c0-2.52 1.49-3.91 3.78-3.91 1.09 0 2.24.2 2.24.2v2.47h-1.26c-1.24 0-1.63.78-1.63 1.57v1.89h2.78l-.44 2.9h-2.34V22c4.78-.75 8.43-4.91 8.43-9.93z"/></svg>
                Truy cập Fanpage
              </a>
              <a
                href="https://zalo.me/0905928928"
                target="_blank"
                rel="noopener noreferrer"
                class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-[#0068FF] hover:bg-[#0055d4] text-white text-xs sm:text-sm font-bold transition"
              >
                Chat Zalo báo giá
              </a>
            </div>
          </div>
        </div>

        <!-- Hàng 2: Bản đồ Google Map đưa trực tiếp ra ngoài trang chủ -->
        <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="p-4 sm:p-5 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
            <div>
              <h3 class="text-base md:text-lg font-extrabold text-brand-navy">Bản Đồ Chỉ Đường Đến Gara Hoàng Thịnh Auto</h3>
              <p class="text-xs sm:text-sm text-slate-600">Địa chỉ: 252 Lê Đại Hành, Phường Hòa Thọ Đông, Quận Cẩm Lệ, TP. Đà Nẵng</p>
            </div>
            <a
              href="https://www.google.com/maps/search/?api=1&query=252+L%C3%AA+%C4%90%E1%BA%A1i+H%C3%A0nh,+C%E1%BA%A9m+L%E1%BB%87,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs sm:text-sm font-bold transition shrink-0"
            >
              Mở Google Maps chỉ đường
            </a>
          </div>
          <div class="w-full h-72 sm:h-80 md:h-[400px] bg-slate-100">
            <iframe
              title="Bản đồ Hoàng Thịnh Auto 252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng"
              src="https://maps.google.com/maps?q=252%20L%C3%AA%20%C4%90%E1%BA%A1i%20H%C3%A0nh,%20C%E1%BA%A9m%20L%E1%BB%87,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full border-0 block"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              allowfullscreen
            ></iframe>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ======================================================================
       FOOTER CHUẨN FLATSOME
       ====================================================================== -->
  <footer class="bg-brand-navy text-slate-200 pt-10 pb-20 md:pb-8">
    <div class="ht-container">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-slate-700/80">
        <!-- Cột 1: Thông tin Gara -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_=w300"
              data-drive-id="1BSs8TrkfzH8It7upHT5eWW4QSaqMVvt_"
              data-fallback-label="HOANG THINH AUTO"
              onerror="handleImgFallback(this)"
              alt="Logo Hoàng Thịnh Auto"
              class="h-10 w-auto bg-white rounded-md p-1 object-contain"
            />
            <div>
              <p class="text-base font-extrabold text-white">HOÀNG THỊNH AUTO</p>
              <p class="text-xs text-amber-400">hoangthinhauto.com</p>
            </div>
          </div>
          <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
            Trung tâm sửa chữa, bảo dưỡng định kỳ, điện lạnh ô tô và cứu hộ 24/7 uy tín hàng đầu tại Cẩm Lệ, Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Liên hệ -->
        <div class="space-y-2.5 text-xs sm:text-sm">
          <h4 class="text-sm font-bold uppercase text-white tracking-wide">Thông tin liên hệ</h4>
          <p class="text-slate-300"><strong>Địa chỉ:</strong> 252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</p>
          <p class="text-slate-300">
            <strong>Hotline:</strong>
            <a href="tel:0905928928" class="text-amber-300 hover:underline font-bold">0905 928 928</a> -
            <a href="tel:0932583648" class="text-amber-300 hover:underline font-bold">0932 583 648</a>
          </p>
          <p class="text-slate-300"><strong>Website:</strong> hoangthinhauto.com</p>
          <p class="text-slate-300"><strong>Giờ làm việc:</strong> 07:30 – 17:30 (Cứu hộ 24/7)</p>
        </div>

        <!-- Cột 3: Dịch vụ -->
        <div class="space-y-2 text-xs sm:text-sm">
          <h4 class="text-sm font-bold uppercase text-white tracking-wide">Dịch vụ sửa chữa</h4>
          <ul class="space-y-1.5 text-slate-300">
            <li><a href="#dich-vu" onclick="focusService(0)" class="hover:text-amber-300 transition">Bảo dưỡng định kỳ</a></li>
            <li><a href="#dich-vu" onclick="focusService(1)" class="hover:text-amber-300 transition">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" onclick="focusService(2)" class="hover:text-amber-300 transition">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" onclick="focusService(3)" class="hover:text-amber-300 transition">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" onclick="focusService(4)" class="hover:text-amber-300 transition">Cứu hộ ô tô 24/7</a></li>
          </ul>
        </div>

        <!-- Cột 4: Liên kết nhanh -->
        <div class="space-y-2 text-xs sm:text-sm">
          <h4 class="text-sm font-bold uppercase text-white tracking-wide">Danh mục trang web</h4>
          <ul class="space-y-1.5 text-slate-300">
            <li><a href="#trang-chu" class="hover:text-amber-300 transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Cẩm nang</a></li>
            <li><a href="#lien-he" class="hover:text-amber-300 transition">Liên hệ &amp; Đặt lịch</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400 text-center sm:text-left">
        <p>&copy; 2026 Hoàng Thịnh Auto (hoangthinhauto.com). Bảo lưu mọi quyền.</p>
        <p>252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng • 0905 928 928 - 0932 583 648</p>
      </div>
    </div>
  </footer>

  <!-- ======================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       - Tương thích hoàn hảo cả trên máy tính và điện thoại, không tràn viền
       ====================================================================== -->
  <!-- Trên Máy tính (góc phải dưới) -->
  <div class="hidden md:flex fixed right-4 bottom-5 z-40 flex-col gap-2.5">
    <a
      href="https://zalo.me/0905928928"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo Hoàng Thịnh Auto"
      class="flex items-center gap-2.5 pl-3 pr-4 py-2.5 rounded-full bg-[#0068FF] hover:bg-[#0052cc] text-white shadow-lg transition hover:-translate-y-0.5"
    >
      <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <a
      href="https://www.facebook.com/profile.php?id=100057459009104"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Hoàng Thịnh Auto"
      class="flex items-center gap-2.5 pl-3 pr-4 py-2.5 rounded-full bg-[#1877F2] hover:bg-[#1464cc] text-white shadow-lg transition hover:-translate-y-0.5"
    >
      <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12.07C22 6.5 17.52 2 12 2S2 6.5 2 12.07c0 5.02 3.66 9.18 8.44 9.93v-7.03H7.9v-2.9h2.54V9.85c0-2.52 1.49-3.91 3.78-3.91 1.09 0 2.24.2 2.24.2v2.47h-1.26c-1.24 0-1.63.78-1.63 1.57v1.89h2.78l-.44 2.9h-2.34V22c4.78-.75 8.43-4.91 8.43-9.93z"/></svg>
      </span>
      <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <a
      href="tel:0905928928"
      aria-label="Gọi Hotline 0905 928 928"
      class="ht-hotline-pulse flex items-center gap-2.5 pl-3 pr-4 py-2.5 rounded-full bg-brand-red hover:bg-brand-redDark text-white shadow-xl transition"
    >
      <span class="w-7 h-7 rounded-full bg-white text-brand-red flex items-center justify-center shrink-0">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
      </span>
      <span class="text-xs font-extrabold whitespace-nowrap">0905 928 928</span>
    </a>
  </div>

  <!-- Thanh liên hệ nổi bật dưới đáy màn hình trên Điện thoại (3 nút đều nhau, không tràn viền) -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] px-2 py-1.5">
    <div class="grid grid-cols-3 gap-1.5">
      <a
        href="https://zalo.me/0905928928"
        target="_blank"
        rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#0068FF] text-white text-xs font-bold"
      >
        <span>Zalo</span>
      </a>
      <a
        href="https://www.facebook.com/profile.php?id=100057459009104"
        target="_blank"
        rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#1877F2] text-white text-xs font-bold"
      >
        <span>Facebook</span>
      </a>
      <a
        href="tel:0905928928"
        class="flex items-center justify-center gap-1 py-2 rounded-lg bg-brand-red text-white text-xs font-extrabold"
      >
        <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
        <span>Hotline</span>
      </a>
    </div>
  </div>

  <!-- ======================================================================
       DRAWER GIỎ HÀNG TƯƠNG TÁC
       ====================================================================== -->
  <div id="cartDrawer" class="fixed inset-0 z-50 hidden">
    <div id="cartBackdrop" class="absolute inset-0 bg-slate-900/60"></div>
    <aside class="absolute right-0 top-0 bottom-0 w-80 sm:w-96 max-w-[92vw] bg-white shadow-2xl flex flex-col">
      <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
        <h3 class="text-sm sm:text-base font-bold">Giỏ hàng dịch vụ &amp; phụ tùng</h3>
        <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg bg-white/10 hover:bg-white/20 flex items-center justify-center">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
        <!-- Nội dung giỏ hàng -->
      </div>
      <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex items-center justify-between text-sm font-bold text-brand-navy">
          <span>Tạm tính:</span>
          <span id="cartTotalPrice" class="text-base text-brand-red">0đ</span>
        </div>
        <button id="checkoutCartBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition">
          Chuyển sang form báo giá
        </button>
      </div>
    </aside>
  </div>

  <!-- ======================================================================
       MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / THÔNG BÁO (KHÔNG DÙNG ALERT)
       ====================================================================== -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4">
    <div id="detailModalBackdrop" class="absolute inset-0 bg-slate-900/65"></div>
    <div class="relative bg-white rounded-xl shadow-2xl w-full max-w-2xl max-h-[88vh] overflow-y-auto z-10">
      <div class="sticky top-0 bg-white border-b border-slate-200 px-4 sm:px-6 py-3.5 flex items-center justify-between gap-3">
        <h3 id="modalTitle" class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug"></h3>
        <button id="closeDetailModal" type="button" aria-label="Đóng cửa sổ" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- LIGHTBOX XEM ẢNH THỰC TẾ TẠI GARA -->
  <div id="lightboxModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 bg-black/85">
    <button id="closeLightbox" type="button" aria-label="Đóng ảnh" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/30 text-white flex items-center justify-center">
      <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
    </button>
    <img id="lightboxImg" src="" alt="Hình ảnh thực tế Hoàng Thịnh Auto" class="max-w-full max-h-[85vh] rounded-lg object-contain shadow-2xl" />
  </div>

  <!-- TOAST THÔNG BÁO GỌN -->
  <div id="toastBox" class="fixed top-20 right-4 z-50 hidden bg-brand-navy text-white text-xs sm:text-sm font-semibold px-4 py-3 rounded-lg shadow-xl border-l-4 border-brand-red"></div>

  <!-- ======================================================================
       JAVASCRIPT ĐIỀU KHIỂN DỮ LIỆU, BANNER, TÌM KIẾM, GIỎ HÀNG & FALLBACK ẢNH
       ====================================================================== -->
  <script>
    /* Hàm xử lý tự động dự phòng tải ảnh Google Drive cực kỳ ổn định */
    function handleImgFallback(img) {
      try {
        const driveId = img.getAttribute('data-drive-id');
        const label = img.getAttribute('data-fallback-label') || 'Hoang Thinh Auto';
        const step = parseInt(img.getAttribute('data-step') || '0', 10);

        if (driveId && step === 0) {
          img.setAttribute('data-step', '1');
          img.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
        } else if (driveId && step === 1) {
          img.setAttribute('data-step', '2');
          img.src = 'https://drive.google.com/uc?export=view&id=' + driveId;
        } else {
          img.onerror = null;
          img.src = 'https://placehold.co/800x600/0f1e36/ffffff?text=' + encodeURIComponent(label);
        }
      } catch (err) {
        img.onerror = null;
      }
    }

    function driveImgUrl(id, size) {
      return 'https://lh3.googleusercontent.com/d/' + id + '=w' + (size || 900);
    }

    /* Dữ liệu 5 Dịch vụ sửa chữa chính (đúng mô tả & đúng 5 ảnh Google Drive) */
    const SERVICES = [
      {
        id: 'bao-duong',
        title: 'Bảo dưỡng định kỳ',
        shortDesc: 'Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).',
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
        details: [
          'Thay dầu nhớt động cơ chính hãng phù hợp từng dòng xe xăng/dầu.',
          'Thay lọc nhớt, vệ sinh hoặc thay mới lọc gió động cơ & lọc gió điều hòa.',
          'Bảo dưỡng đầy đủ theo các mốc 5.000km, 10.000km, 20.000km, 40.000km, 80.000km.',
          'Kiểm tra nước làm mát, dầu phanh, ắc quy, lốp và hệ thống chiếu sáng miễn phí.'
        ]
      },
      {
        id: 'dong-co',
        title: 'Sửa chữa Động cơ – Hộp số',
        shortDesc: 'Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.',
        driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
        details: [
          'Kiểm tra, đại tu động cơ chuyên sâu cho xe bị thủy kích, quá nhiệt, hao dầu.',
          'Sửa chữa, thay nhớt tuần hoàn hộp số tự động (AT/CVT/DCT) và hộp số sàn.',
          'Xử lý triệt để tình trạng chảy nhớt mặt máy, phớt trục cơ, cacte.',
          'Khắc phục lỗi động cơ rung giật, máy yếu, lì ga, hao nhiên liệu bất thường.'
        ]
      },
      {
        id: 'gam-phanh',
        title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
        shortDesc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.',
        driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
        details: [
          'Cân chỉnh thước lái, xử lý nhao lái, rung vô lăng khi chạy tốc độ cao.',
          'Thay phuộc giảm xóc, càng A, cao su chân máy, cao su cân bằng, rô-tuyn lái/trụ.',
          'Bảo dưỡng vệ sinh 4 cụm phanh, láng đĩa phanh, thay má phanh chính hãng.',
          'Khắc phục triệt để tiếng kêu lục cục dưới gầm khi đi qua ổ gà.'
        ]
      },
      {
        id: 'dien-lanh',
        title: 'Điện – Điện lạnh ô tô',
        shortDesc: 'Sửa chữa điều hòa (bơm gas, vệ sinh dàn lạnh), đọc lỗi chuyên dụng, sửa đề/máy phát.',
        driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
        details: [
          'Vệ sinh dàn lạnh điều hòa, nạp gas lạnh R134a/R1234yf tiêu chuẩn, thay lọc gas.',
          'Chẩn đoán lỗi hộp đen ECU, đèn check engine bằng máy đọc lỗi chuyên hãng.',
          'Sửa chữa hệ thống khởi động (củ đề), máy phát điện, hệ thống sạc ắc quy.',
          'Xử lý chập điện thân xe, quạt làm mát động cơ, hệ thống đèn chiếu sáng.'
        ]
      },
      {
        id: 'cuu-ho',
        title: 'Cứu hộ ô tô 24/7',
        shortDesc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng tại Đà Nẵng.',
        driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
        details: [
          'Hỗ trợ kích bình ắc quy, thay mới bình ắc quy tận nơi 24/7.',
          'Vá lốp lưu động, hỗ trợ thay lốp dự phòng an toàn nhanh chóng.',
          'Xe cẩu kéo, cứu hộ vận chuyển ô tô gặp sự cố về xưởng Hoàng Thịnh Auto.',
          'Tổng đài trực cứu hộ 24/7: 0905 928 928 – 0932 583 648.'
        ]
      }
    ];

    /* Dữ liệu Sản phẩm & Gói dịch vụ (hiển thị 2 cột trên điện thoại, 4 cột trên máy tính) */
    const PRODUCTS = [
      {
        id: 'sp-1',
        cat: 'bao-duong',
        name: 'Gói Bảo Dưỡng Cấp 5.000km (Nhớt + Kiểm Tra 18 Mục)',
        price: 650000,
        driveId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0'
      },
      {
        id: 'sp-2',
        cat: 'bao-duong',
        name: 'Gói Bảo Dưỡng Cấp 40.000km Toàn Diện Chuẩn Hãng',
        price: 1850000,
        driveId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu'
      },
      {
        id: 'sp-3',
        cat: 'dong-co',
        name: 'Dịch Vụ Thay Nhớt Hộp Số Tự Động Tuần Hoàn',
        price: 1450000,
        driveId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX'
      },
      {
        id: 'sp-4',
        cat: 'dong-co',
        name: 'Vệ Sinh Buồng Đốt & Kim Phun Khắc Phục Hao Xăng',
        price: 750000,
        driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby'
      },
      {
        id: 'sp-5',
        cat: 'gam-phanh',
        name: 'Gói Bảo Dưỡng 4 Bánh Phanh & Cân Chỉnh Thước Lái',
        price: 550000,
        driveId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0'
      },
      {
        id: 'sp-6',
        cat: 'gam-phanh',
        name: 'Bộ Phuộc Giảm Xóc & Rô-Tuyn Gầm Chính Hãng',
        price: 1650000,
        driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB'
      },
      {
        id: 'sp-7',
        cat: 'dien-lanh',
        name: 'Gói Vệ Sinh Dàn Lạnh & Bơm Gas Điều Hòa Ô Tô',
        price: 600000,
        driveId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ'
      },
      {
        id: 'sp-8',
        cat: 'cuu-ho',
        name: 'Thay Bình Ắc Quy Ô Tô 12V & Kích Bình Tận Nơi 24/7',
        price: 1350000,
        driveId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514'
      }
    ];

    /* 9 ảnh thực tế tại Gara Hoàng Thịnh Auto */
    const GALLERY_IMAGES = [
      { driveId: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận và kiểm tra xe tại xưởng' },
      { driveId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Bảo dưỡng định kỳ trên cầu nâng chuyên dụng' },
      { driveId: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Kỹ thuật viên kiểm tra khoang động cơ tỉ mỉ' },
      { driveId: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Kiểm tra và sửa chữa hệ thống gầm – phanh' },
      { driveId: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Hoạt động sửa chữa hàng ngày tại Hoàng Thịnh Auto' },
      { driveId: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Kiểm tra hệ thống điện và điều hòa ô tô' },
      { driveId: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Bảo dưỡng tổng thể trước khi bàn giao xe' },
      { driveId: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Trang thiết bị hiện đại phục vụ đa dòng xe' },
      { driveId: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Không gian xưởng rộng rãi tại 252 Lê Đại Hành' }
    ];

    /* 3 Bài viết Tin tức trang chủ sử dụng đúng 3 ảnh Tin tức từ Google Drive */
    const NEWS_POSTS = [
      {
        id: 'news-1',
        date: '15/11/2026',
        title: 'Các mốc bảo dưỡng ô tô định kỳ 5.000km – 10.000km – 40.000km cần nhớ',
        excerpt: 'Tuân thủ đúng lịch bảo dưỡng giúp động cơ vận hành êm ái, tiết kiệm nhiên liệu và phòng tránh hư hỏng lớn tốn kém.',
        driveId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        content: 'Bảo dưỡng định kỳ là yếu tố quan trọng nhất giúp duy trì tuổi thọ ô tô. Ở mốc 5.000km, chủ xe cần thay nhớt máy và vệ sinh lọc gió. Ở mốc 10.000km cần thay thêm lọc nhớt, đảo lốp và kiểm tra phanh. Đặc biệt tại mốc bảo dưỡng lớn 40.000km, kỹ thuật viên tại Hoàng Thịnh Auto sẽ kiểm tra toàn diện hệ thống gầm, thay dầu phanh, nước làm mát, bugi và lọc nhiên liệu giúp xe luôn vận hành an toàn như mới.'
      },
      {
        id: 'news-2',
        date: '02/11/2026',
        title: 'Dấu hiệu nhận biết hệ thống gầm, thước lái và phanh ô tô cần kiểm tra ngay',
        excerpt: 'Tiếng kêu lục cục dưới gầm, vô lăng bị lệch hoặc phanh kêu rít là những cảnh báo an toàn chủ xe không nên bỏ qua.',
        driveId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        content: 'Hệ thống gầm – lái – phanh chịu tải trọng trực tiếp mỗi khi xe lăn bánh. Nếu bạn nhận thấy xe bị nhao lái sang một bên, lốp mòn không đều, đạp phanh bị rung hoặc phát ra âm thanh lạ khi đi qua đoạn đường xấu, hãy đưa xe đến Hoàng Thịnh Auto (252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng) để được kiểm tra phuộc giảm xóc, rô-tuyn, má phanh và cân chỉnh thước lái kịp thời.'
      },
      {
        id: 'news-3',
        date: '20/10/2026',
        title: 'Cách sử dụng điều hòa ô tô mát sâu, bền lốc lạnh và tiết kiệm xăng',
        excerpt: 'Vệ sinh dàn lạnh định kỳ, thay lọc gió điều hòa và kiểm tra lượng gas giúp khoang xe luôn mát mẻ, không có mùi hôi.',
        driveId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        content: 'Với thời tiết nắng nóng tại Đà Nẵng, hệ thống điều hòa ô tô phải hoạt động với cường độ cao. Để điều hòa luôn mát sâu và tránh hư hỏng lốc lạnh, chủ xe nên vệ sinh lọc gió điều hòa mỗi 5.000km, thay mới mỗi 20.000km và bảo dưỡng vệ sinh dàn lạnh, kiểm tra áp suất gas định kỳ mỗi năm một lần tại xưởng sửa chữa uy tín.'
      }
    ];

    /* Biến trạng thái */
    let currentSlide = 0;
    let slideTimer = null;
    let activeCategory = 'all';
    let currentSearchTerm = '';
    let cart = [];

    function formatVND(num) {
      return num.toLocaleString('vi-VN') + 'đ';
    }

    function showToast(message) {
      const box = document.getElementById('toastBox');
      box.textContent = message;
      box.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    /* ======================================================================
       RENDER DỊCH VỤ, SẢN PHẨM, GALLERY, TIN TỨC
       ====================================================================== */
    function renderServices() {
      const grid = document.getElementById('servicesGrid');
      grid.innerHTML = SERVICES.map((svc, idx) => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[4/3] w-full bg-slate-100 overflow-hidden">
            <img
              src="${driveImgUrl(svc.driveId, 700)}"
              data-drive-id="${svc.driveId}"
              data-fallback-label="${svc.title}"
              onerror="handleImgFallback(this)"
              alt="${svc.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-3 sm:p-4 flex flex-col flex-1">
            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug mb-1.5 ht-product-title">${svc.title}</h3>
            <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed flex-1">${svc.shortDesc}</p>
            <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-2">
              <button
                type="button"
                onclick="openServiceModal(${idx})"
                class="text-[11.5px] sm:text-xs font-bold text-brand-red hover:underline"
              >
                Chi tiết &rarr;
              </button>
              <button
                type="button"
                onclick="selectQuoteService('${svc.title}')"
                class="text-[11px] font-semibold px-2.5 py-1 rounded bg-slate-100 hover:bg-brand-navy hover:text-white text-brand-navy transition"
              >
                Báo giá
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function renderProducts() {
      const grid = document.getElementById('productsGrid');
      const statusBar = document.getElementById('searchStatusBar');
      const statusText = document.getElementById('searchStatusText');

      const filtered = PRODUCTS.filter(p => {
        const matchCat = activeCategory === 'all' || p.cat === activeCategory;
        const q = currentSearchTerm.trim().toLowerCase();
        const matchSearch = !q || p.name.toLowerCase().includes(q);
        return matchCat && matchSearch;
      });

      if (currentSearchTerm.trim()) {
        statusBar.classList.remove('hidden');
        statusText.textContent = 'Kết quả tìm kiếm cho "' + currentSearchTerm + '": ' + filtered.length + ' mục phù hợp.';
      } else {
        statusBar.classList.add('hidden');
      }

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-2 md:col-span-3 lg:col-span-4 bg-white border border-slate-200 rounded-xl p-8 text-center">
            <p class="text-sm font-semibold text-slate-700 mb-2">Không tìm thấy sản phẩm hoặc gói dịch vụ phù hợp.</p>
            <button type="button" onclick="resetProductFilters()" class="px-4 py-2 rounded-lg bg-brand-red text-white text-xs font-bold">Xem tất cả gói dịch vụ</button>
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered.map(item => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[4/3] w-full bg-slate-100 overflow-hidden">
            <img
              src="${driveImgUrl(item.driveId, 700)}"
              data-drive-id="${item.driveId}"
              data-fallback-label="${item.name}"
              onerror="handleImgFallback(this)"
              alt="${item.name}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-2.5 sm:p-4 flex flex-col flex-1">
            <h3 class="text-[12px] sm:text-sm font-bold text-brand-navy ht-product-title mb-2 flex-1">${item.name}</h3>
            <p class="text-xs sm:text-base font-extrabold text-brand-red mb-2.5">${formatVND(item.price)}</p>
            <button
              type="button"
              onclick="addToCart('${item.id}')"
              class="w-full py-2 px-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-bold transition"
            >
              Thêm vào giỏ
            </button>
          </div>
        </article>
      `).join('');
    }

    function renderGallery() {
      const grid = document.getElementById('galleryGrid');
      grid.innerHTML = GALLERY_IMAGES.map((img, idx) => `
        <figure
          onclick="openLightbox('${img.driveId}', '${img.caption}')"
          class="group cursor-pointer bg-white rounded-xl overflow-hidden border border-slate-200 shadow-sm"
        >
          <div class="aspect-[4/3] w-full bg-slate-100 overflow-hidden">
            <img
              src="${driveImgUrl(img.driveId, 800)}"
              data-drive-id="${img.driveId}"
              data-fallback-label="Gara Hoang Thinh ${idx + 1}"
              onerror="handleImgFallback(this)"
              alt="${img.caption}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
            />
          </div>
          <figcaption class="px-2.5 py-2 text-[11px] sm:text-xs font-medium text-slate-700 truncate">${img.caption}</figcaption>
        </figure>
      `).join('');
    }

    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = NEWS_POSTS.map((post, idx) => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] w-full bg-slate-100 overflow-hidden">
            <img
              src="${driveImgUrl(post.driveId, 800)}"
              data-drive-id="${post.driveId}"
              data-fallback-label="Tin tuc Hoang Thinh Auto"
              onerror="handleImgFallback(this)"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition duration-500"
            />
          </div>
          <div class="p-4 flex flex-col flex-1">
            <p class="text-[11px] font-semibold text-slate-500 mb-1.5">${post.date} • Hoàng Thịnh Auto</p>
            <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug mb-2 ht-product-title">${post.title}</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed flex-1 mb-3">${post.excerpt}</p>
            <button
              type="button"
              onclick="openNewsModal(${idx})"
              class="self-start text-xs sm:text-sm font-bold text-brand-red hover:underline"
            >
              Đọc chi tiết &rarr;
            </button>
          </div>
        </article>
      `).join('');
    }

    /* ======================================================================
       SLIDER 2 BANNER TỰ TRƯỢT + HỖ TRỢ VUỐT CẢM ỨNG TRÊN ĐIỆN THOẠI
       ====================================================================== */
    function updateBannerSlide(index) {
      const total = 2;
      currentSlide = (index + total) % total;
      const track = document.getElementById('bannerTrack');
      track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';

      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.remove('w-2.5', 'bg-white/60');
          dot.classList.add('w-6', 'bg-brand-red');
        } else {
          dot.classList.remove('w-6', 'bg-brand-red');
          dot.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function startBannerAutoSlide() {
      clearInterval(slideTimer);
      slideTimer = setInterval(() => {
        updateBannerSlide(currentSlide + 1);
      }, 5000);
    }

    function initBannerControls() {
      document.getElementById('prevSlideBtn').addEventListener('click', () => {
        updateBannerSlide(currentSlide - 1);
        startBannerAutoSlide();
      });
      document.getElementById('nextSlideBtn').addEventListener('click', () => {
        updateBannerSlide(currentSlide + 1);
        startBannerAutoSlide();
      });
      document.querySelectorAll('.banner-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          updateBannerSlide(parseInt(dot.getAttribute('data-slide'), 10));
          startBannerAutoSlide();
        });
      });

      const bannerEl = document.getElementById('heroBanner');
      bannerEl.addEventListener('mouseenter', () => clearInterval(slideTimer));
      bannerEl.addEventListener('mouseleave', startBannerAutoSlide);

      /* Vuốt cảm ứng trái/phải trên điện thoại */
      let touchStartX = 0;
      bannerEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      bannerEl.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          updateBannerSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
          startBannerAutoSlide();
        }
      }, { passive: true });

      startBannerAutoSlide();
    }

    /* ======================================================================
       GIỎ HÀNG TƯƠNG TÁC
       ====================================================================== */
    function addToCart(productId) {
      const prod = PRODUCTS.find(p => p.id === productId);
      if (!prod) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + prod.name + '" vào giỏ hàng.');
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
      document.getElementById('cartCount').textContent = totalCount;
      document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

      const listEl = document.getElementById('cartItemsList');
      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-slate-500 text-sm">
            <p class="mb-2">Giỏ hàng hiện đang trống.</p>
            <p class="text-xs">Hãy chọn gói bảo dưỡng hoặc phụ tùng cần báo giá.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="${driveImgUrl(item.driveId, 200)}"
            data-drive-id="${item.driveId}"
            data-fallback-label="SP"
            onerror="handleImgFallback(this)"
            alt="${item.name}"
            class="w-16 h-16 rounded-md object-cover shrink-0 bg-slate-100"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-bold text-brand-navy ht-product-title">${item.name}</p>
            <p class="text-xs font-extrabold text-brand-red mt-1">${formatVND(item.price)}</p>
            <div class="flex items-center gap-2 mt-2">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-bold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cartDrawer').classList.remove('hidden');
    }

    function closeCartDrawer() {
      document.getElementById('cartDrawer').classList.add('hidden');
    }

    /* ======================================================================
       MODALS CHI TIẾT DỊCH VỤ, BÀI VIẾT, LIGHTBOX & FORM BÁO GIÁ
       ====================================================================== */
    function openModal(title, htmlContent) {
      document.getElementById('modalTitle').textContent = title;
      document.getElementById('modalBody').innerHTML = htmlContent;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openServiceModal(idx) {
      const svc = SERVICES[idx];
      if (!svc) return;
      const html = `
        <div class="space-y-4">
          <img
            src="${driveImgUrl(svc.driveId, 1000)}"
            data-drive-id="${svc.driveId}"
            data-fallback-label="${svc.title}"
            onerror="handleImgFallback(this)"
            alt="${svc.title}"
            class="w-full h-52 sm:h-64 object-cover rounded-xl border border-slate-200"
          />
          <p class="text-sm text-slate-700 leading-relaxed font-medium">${svc.shortDesc}</p>
          <div class="bg-slate-50 rounded-xl p-4 border border-slate-200">
            <p class="text-xs font-bold uppercase text-brand-navy mb-2">Hạng mục thực hiện tại Hoàng Thịnh Auto:</p>
            <ul class="space-y-1.5 text-xs sm:text-sm text-slate-700 list-disc pl-5">
              ${svc.details.map(d => `<li>${d}</li>`).join('')}
            </ul>
          </div>
          <div class="flex flex-wrap gap-2.5 pt-2">
            <button type="button" onclick="closeModal(); selectQuoteService('${svc.title}')" class="px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition">
              Đăng ký báo giá dịch vụ này
            </button>
            <a href="tel:0905928928" class="px-5 py-2.5 rounded-lg bg-brand-navy text-white text-xs sm:text-sm font-bold">
              Gọi 0905 928 928
            </a>
          </div>
        </div>
      `;
      openModal(svc.title, html);
    }

    function focusService(idx) {
      setTimeout(() => openServiceModal(idx), 250);
    }

    function openNewsModal(idx) {
      const post = NEWS_POSTS[idx];
      if (!post) return;
      const html = `
        <div class="space-y-4">
          <img
            src="${driveImgUrl(post.driveId, 1000)}"
            data-drive-id="${post.driveId}"
            data-fallback-label="${post.title}"
            onerror="handleImgFallback(this)"
            alt="${post.title}"
            class="w-full h-52 sm:h-64 object-cover rounded-xl border border-slate-200"
          />
          <p class="text-xs font-semibold text-slate-500">Ngày đăng: ${post.date} • Hoàng Thịnh Auto Đà Nẵng</p>
          <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 text-xs sm:text-sm text-slate-700">
            <strong>Cần tư vấn kỹ thuật trực tiếp?</strong> Ghé ngay <strong>252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng</strong> hoặc gọi <strong>0905 928 928 - 0932 583 648</strong>.
          </div>
        </div>
      `;
      openModal(post.title, html);
    }

    function openLightbox(driveId, caption) {
      const lb = document.getElementById('lightboxModal');
      const img = document.getElementById('lightboxImg');
      img.setAttribute('data-drive-id', driveId);
      img.setAttribute('data-step', '0');
      img.setAttribute('data-fallback-label', caption);
      img.onerror = function () { handleImgFallback(this); };
      img.src = driveImgUrl(driveId, 1600);
      img.alt = caption;
      lb.classList.remove('hidden');
      lb.classList.add('flex');
    }

    function selectQuoteService(serviceName) {
      const selectEl = document.getElementById('qService');
      for (let i = 0; i < selectEl.options.length; i++) {
        if (selectEl.options[i].value === serviceName) {
          selectEl.selectedIndex = i;
          break;
        }
      }
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth', block: 'center' });
      document.getElementById('qName').focus();
    }

    function resetProductFilters() {
      activeCategory = 'all';
      currentSearchTerm = '';
      document.getElementById('desktopSearchInput').value = '';
      document.getElementById('mobileSearchInput').value = '';
      document.querySelectorAll('.filter-btn').forEach(btn => {
        const isAll = btn.getAttribute('data-cat') === 'all';
        btn.className = isAll
          ? 'filter-btn active px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-brand-red text-white transition'
          : 'filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand-red hover:text-brand-red transition';
      });
      renderProducts();
    }

    /* ======================================================================
       KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
       ====================================================================== */
    window.addEventListener('DOMContentLoaded', () => {
      renderServices();
      renderProducts();
      renderGallery();
      renderNews();
      updateCartUI();
      initBannerControls();

      /* Bộ lọc danh mục sản phẩm */
      document.querySelectorAll('.filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          activeCategory = btn.getAttribute('data-cat');
          document.querySelectorAll('.filter-btn').forEach(b => {
            b.className = 'filter-btn px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand-red hover:text-brand-red transition';
          });
          btn.className = 'filter-btn active px-3 py-1.5 rounded-lg text-xs sm:text-[13px] font-semibold bg-brand-red text-white transition';
          renderProducts();
        });
      });

      /* Tìm kiếm trên máy tính & điện thoại */
      function performSearch(term) {
        currentSearchTerm = term;
        activeCategory = 'all';
        renderProducts();
        document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
      }

      document.getElementById('desktopSearchForm').addEventListener('submit', e => {
        e.preventDefault();
        performSearch(document.getElementById('desktopSearchInput').value);
      });

      document.getElementById('mobileSearchForm').addEventListener('submit', e => {
        e.preventDefault();
        performSearch(document.getElementById('mobileSearchInput').value);
      });

      document.getElementById('clearSearchBtn').addEventListener('click', resetProductFilters);

      document.getElementById('mobileSearchToggle').addEventListener('click', () => {
        const form = document.getElementById('mobileSearchForm');
        form.classList.toggle('hidden');
        if (!form.classList.contains('hidden')) {
          document.getElementById('mobileSearchInput').focus();
        }
      });

      /* Drawer Menu Mobile */
      const mobileDrawer = document.getElementById('mobileDrawer');
      document.getElementById('mobileMenuBtn').addEventListener('click', () => mobileDrawer.classList.remove('hidden'));
      document.getElementById('closeMobileDrawer').addEventListener('click', () => mobileDrawer.classList.add('hidden'));
      document.getElementById('mobileDrawerBackdrop').addEventListener('click', () => mobileDrawer.classList.add('hidden'));
      document.querySelectorAll('.mobile-nav-item').forEach(el => {
        el.addEventListener('click', () => mobileDrawer.classList.add('hidden'));
      });
      document.getElementById('mobileSubToggle').addEventListener('click', () => {
        document.getElementById('mobileSubList').classList.toggle('hidden');
        document.getElementById('mobileSubIcon').classList.toggle('rotate-180');
      });

      /* Giỏ hàng */
      document.getElementById('openCartBtn').addEventListener('click', openCartDrawer);
      document.getElementById('closeCartBtn').addEventListener('click', closeCartDrawer);
      document.getElementById('cartBackdrop').addEventListener('click', closeCartDrawer);
      document.getElementById('checkoutCartBtn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Vui lòng thêm ít nhất 1 gói dịch vụ hoặc phụ tùng.');
          return;
        }
        const summary = cart.map(c => c.name + ' (x' + c.qty + ')').join(', ');
        document.getElementById('qNote').value = 'Yêu cầu báo giá các mục trong giỏ hàng: ' + summary;
        closeCartDrawer();
        document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth', block: 'center' });
        document.getElementById('qName').focus();
      });

      /* Đóng Modal & Lightbox */
      document.getElementById('closeDetailModal').addEventListener('click', closeModal);
      document.getElementById('detailModalBackdrop').addEventListener('click', closeModal);
      document.getElementById('closeLightbox').addEventListener('click', () => {
        const lb = document.getElementById('lightboxModal');
        lb.classList.add('hidden');
        lb.classList.remove('flex');
      });
      document.getElementById('lightboxModal').addEventListener('click', e => {
        if (e.target.id === 'lightboxModal') {
          e.currentTarget.classList.add('hidden');
          e.currentTarget.classList.remove('flex');
        }
      });

      /* Gửi Form Yêu Cầu & Báo Giá */
      document.getElementById('quoteForm').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        const car = document.getElementById('qCar').value.trim() || 'Chưa cung cấp';
        const service = document.getElementById('qService').value;
        const note = document.getElementById('qNote').value.trim() || 'Không có ghi chú thêm';

        const confirmHtml = `
          <div class="space-y-3 text-sm text-slate-700">
            <div class="p-4 rounded-xl bg-green-50 border border-green-200 text-green-800 font-semibold">
              Cảm ơn anh/chị <strong>${name}</strong>! Hoàng Thịnh Auto đã tiếp nhận yêu cầu báo giá và sẽ liên hệ lại trong ít phút.
            </div>
            <div class="bg-slate-50 rounded-xl p-4 border border-slate-200 space-y-1.5 text-xs sm:text-sm">
              <p><strong>Số điện thoại:</strong> ${phone}</p>
              <p><strong>Dòng xe:</strong> ${car}</p>
              <p><strong>Dịch vụ:</strong> ${service}</p>
              <p><strong>Ghi chú:</strong> ${note}</p>
            </div>
            <p class="text-xs text-slate-500">Hỗ trợ khẩn cấp 24/7: <strong>0905 928 928 – 0932 583 648</strong> (252 Lê Đại Hành, Cẩm Lệ, Đà Nẵng).</p>
            <button type="button" onclick="closeModal()" class="w-full py-2.5 rounded-lg bg-brand-navy text-white text-sm font-bold">Đóng thông báo</button>
          </div>
        `;
        openModal('Gửi yêu cầu báo giá thành công', confirmHtml);
        e.target.reset();
      });
    });
  </script>
</body>
</html>
