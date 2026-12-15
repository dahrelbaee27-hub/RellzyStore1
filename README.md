# RellzyStore1
GAME STORE DIGITAL 
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RellzyStore - Digital Game Store</title>
  <!-- Google Fonts: Tipografi Grafiti & Sans-Serif Modern -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Permanent+Marker&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-color: #ffffff;
      --surface-color: #ffffff;
      --surface-muted: #f5f5f5;
      --primary-black: #0a0a0a;
      --text-main: #0a0a0a;
      --text-muted: #525252;
      --border-color: #e5e5e5;
      --border-dark: #0a0a0a;
      --open-green: #16a34a;
      --closed-red: #dc2626;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-main);
      padding-bottom: 85px;
      max-width: 540px;
      margin: 0 auto;
      min-height: 100vh;
      border-left: 1px solid #f0f0f0;
      border-right: 1px solid #f0f0f0;
    }

    /* HEADER */
    header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: #ffffff;
      border-bottom: 2px solid var(--primary-black);
      padding: 14px 16px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .hamburger-btn {
      position: absolute;
      left: 16px;
      background: #ffffff;
      border: 2px solid var(--primary-black);
      border-radius: 10px;
      width: 42px;
      height: 42px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      gap: 5px;
      cursor: pointer;
      transition: 0.15s;
    }

    .hamburger-btn:active {
      transform: scale(0.95);
      background: #f3f3f3;
    }

    .hamburger-btn span {
      display: block;
      width: 20px;
      height: 2.5px;
      background: var(--primary-black);
      border-radius: 2px;
    }

    .store-title {
      font-family: 'Permanent Marker', cursive;
      font-size: 2rem;
      letter-spacing: 1.5px;
      color: var(--primary-black);
      text-shadow: 2px 2px 0px rgba(0, 0, 0, 0.12);
      user-select: none;
    }

    /* SIDEBAR MENU (GARIS TIGA) */
    .sidebar-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.5);
      z-index: 90;
      display: none;
    }

    .sidebar-overlay.active {
      display: block;
    }

    .sidebar {
      position: fixed;
      top: 0;
      left: -320px;
      width: 295px;
      max-width: 85vw;
      height: 100vh;
      background: #ffffff;
      border-right: 2px solid var(--primary-black);
      z-index: 100;
      transition: left 0.25s ease;
      padding: 20px 16px;
      overflow-y: auto;
    }

    .sidebar.active {
      left: 0;
    }

    .sidebar-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid var(--primary-black);
      padding-bottom: 12px;
      margin-bottom: 16px;
    }

    .sidebar-header h3 {
      font-family: 'Permanent Marker', cursive;
      font-size: 1.4rem;
    }

    .close-btn {
      background: var(--primary-black);
      color: #ffffff;
      border: none;
      width: 32px;
      height: 32px;
      border-radius: 8px;
      font-weight: 800;
      cursor: pointer;
    }

    .menu-item-btn {
      width: 100%;
      text-align: left;
      padding: 12px 14px;
      margin-bottom: 10px;
      background: #ffffff;
      border: 2px solid var(--primary-black);
      border-radius: 10px;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .menu-item-btn.active-tab {
      background: var(--primary-black);
      color: #ffffff;
    }

    .sidebar-panel {
      margin-top: 12px;
      padding: 12px;
      background: var(--surface-muted);
      border: 1.5px solid var(--primary-black);
      border-radius: 10px;
      font-size: 0.85rem;
    }

    .search-order-box {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .search-order-box input {
      width: 100%;
      padding: 10px;
      border: 1.5px solid var(--primary-black);
      border-radius: 8px;
      font-size: 0.85rem;
      background: #ffffff;
    }

    .btn-black {
      background: var(--primary-black);
      color: #ffffff;
      border: none;
      padding: 10px 14px;
      border-radius: 8px;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.85rem;
      text-align: center;
    }

    /* CONTAINER */
    .container {
      padding: 16px;
    }

    /* KOTAK INFO TOKO */
    .store-info-box {
      background: #ffffff;
      border: 2px solid var(--primary-black);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 18px;
      box-shadow: 4px 4px 0px var(--primary-black);
    }

    .info-top-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }

    .clock-badge {
      background: var(--primary-black);
      color: #ffffff;
      padding: 6px 12px;
      border-radius: 8px;
      font-size: 0.82rem;
      font-weight: 700;
      letter-spacing: 0.4px;
    }

    .status-badge {
      padding: 6px 12px;
      border-radius: 8px;
      font-size: 0.82rem;
      font-weight: 800;
      border: 2px solid var(--primary-black);
    }

    .status-open {
      background: #dcfce7;
      color: var(--open-green);
      border-color: var(--open-green);
    }

    .status-closed {
      background: #fee2e2;
      color: var(--closed-red);
      border-color: var(--closed-red);
    }

    .store-desc {
      font-size: 0.88rem;
      line-height: 1.5;
      color: #171717;
      margin-bottom: 12px;
      padding-bottom: 12px;
      border-bottom: 1px dashed #a3a3a3;
    }

    .schedule-list {
      font-size: 0.82rem;
      color: #262626;
      margin-bottom: 14px;
      display: grid;
      gap: 4px;
    }

    .schedule-list strong {
      color: var(--primary-black);
    }

    .admin-footer-box {
      text-align: center;
      padding-top: 10px;
      border-top: 1.5px solid var(--primary-black);
    }

    .admin-wa-btn {
      display: inline-block;
      background: var(--primary-black);
      color: #ffffff;
      text-decoration: none;
      padding: 8px 16px;
      border-radius: 8px;
      font-size: 0.84rem;
      font-weight: 800;
      letter-spacing: 0.3px;
    }

    /* NAVIGASI KATEGORI */
    .category-nav {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 8px;
      margin-bottom: 12px;
      scrollbar-width: none;
    }

    .category-nav::-webkit-scrollbar {
      display: none;
    }

    .cat-btn {
      white-space: nowrap;
      padding: 8px 14px;
      border-radius: 99px;
      border: 2px solid var(--primary-black);
      background: #ffffff;
      color: var(--primary-black);
      font-size: 0.8rem;
      font-weight: 800;
      cursor: pointer;
      transition: 0.15s;
    }

    .cat-btn.active {
      background: var(--primary-black);
      color: #ffffff;
    }

    /* CARI PRODUK */
    .search-product-wrap {
      margin-bottom: 16px;
      position: relative;
    }

    .search-product-wrap input {
      width: 100%;
      padding: 11px 14px;
      border: 2px solid var(--primary-black);
      border-radius: 10px;
      font-size: 0.9rem;
      font-weight: 600;
      background: #ffffff;
      color: var(--primary-black);
    }

    /* GRID PRODUK 2 - 2 KEBAWAH */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      margin-bottom: 28px;
    }

    .product-card {
      background: #ffffff;
      border: 2px solid var(--primary-black);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 3px 3px 0px var(--primary-black);
    }

    .product-cat-tag {
      font-size: 0.68rem;
      font-weight: 800;
      text-transform: uppercase;
      background: #f0f0f0;
      color: var(--primary-black);
      padding: 3px 7px;
      border-radius: 5px;
      align-self: flex-start;
      margin-bottom: 6px;
      border: 1px solid #d4d4d4;
    }

    .product-name {
      font-size: 0.94rem;
      font-weight: 800;
      color: var(--primary-black);
      margin-bottom: 4px;
      line-height: 1.3;
    }

    .product-price {
      font-size: 0.95rem;
      font-weight: 800;
      color: var(--primary-black);
      margin-bottom: 12px;
    }

    .product-actions {
      display: grid;
      grid-template-columns: 1.2fr 1fr;
      gap: 6px;
      margin-bottom: 8px;
    }

    .btn-cart {
      background: #ffffff;
      color: var(--primary-black);
      border: 1.5px solid var(--primary-black);
      border-radius: 7px;
      padding: 7px 4px;
      font-size: 0.72rem;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-cart:active {
      background: #f0f0f0;
    }

    .btn-buy {
      background: var(--primary-black);
      color: #ffffff;
      border: 1.5px solid var(--primary-black);
      border-radius: 7px;
      padding: 7px 4px;
      font-size: 0.75rem;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-buy:active {
      opacity: 0.85;
    }

    .sold-count {
      font-size: 0.73rem;
      color: var(--text-muted);
      font-weight: 600;
      text-align: center;
      border-top: 1px solid #ececec;
      padding-top: 6px;
    }

    /* KOMENTAR PEMBELI */
    .reviews-section {
      border-top: 2px solid var(--primary-black);
      padding-top: 20px;
      margin-top: 10px;
    }

    .section-title {
      font-size: 1.05rem;
      font-weight: 800;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .review-form {
      background: var(--surface-muted);
      border: 1.5px solid var(--primary-black);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 14px;
      display: grid;
      gap: 8px;
    }

    .review-form input,
    .review-form textarea {
      width: 100%;
      padding: 9px 10px;
      border: 1.5px solid var(--primary-black);
      border-radius: 8px;
      font-size: 0.84rem;
      background: #ffffff;
    }

    .review-card {
      border: 1.5px solid var(--primary-black);
      border-radius: 10px;
      padding: 12px;
      margin-bottom: 10px;
      background: #ffffff;
    }

    .review-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.82rem;
      font-weight: 800;
      margin-bottom: 4px;
    }

    .review-product-badge {
      font-size: 0.72rem;
      background: var(--primary-black);
      color: #ffffff;
      padding: 2px 7px;
      border-radius: 4px;
    }

    .review-text {
      font-size: 0.84rem;
      color: #262626;
      line-height: 1.4;
    }

    /* BOTTOM NAVIGATION */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 540px;
      background: #ffffff;
      border-top: 2px solid var(--primary-black);
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      z-index: 45;
    }

    .nav-tab {
      padding: 12px 6px;
      text-align: center;
      background: #ffffff;
      border: none;
      font-size: 0.82rem;
      font-weight: 800;
      color: var(--text-muted);
      cursor: pointer;
      position: relative;
    }

    .nav-tab.active {
      background: var(--primary-black);
      color: #ffffff;
    }

    .cart-badge {
      display: inline-block;
      background: #dc2626;
      color: #ffffff;
      font-size: 0.68rem;
      padding: 1px 6px;
      border-radius: 99px;
      margin-left: 4px;
    }

    /* HALAMAN TAB (KERANJANG & PROFIL) */
    .page-section {
      display: none;
    }

    .page-section.active {
      display: block;
    }

    .cart-item-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border: 1.5px solid var(--primary-black);
      border-radius: 10px;
      padding: 12px;
      margin-bottom: 10px;
    }

    /* MODAL ORDER */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.65);
      z-index: 120;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.active {
      display: flex;
    }

    .modal-box {
      background: #ffffff;
      border: 2.5px solid var(--primary-black);
      border-radius: 16px;
      width: 100%;
      max-width: 440px;
      padding: 18px;
      box-shadow: 6px 6px 0px var(--primary-black);
      max-height: 90vh;
      overflow-y: auto;
    }

    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 2px solid var(--primary-black);
      padding-bottom: 10px;
      margin-bottom: 14px;
    }

    .modal-header h3 {
      font-size: 1.05rem;
      font-weight: 800;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 0.8rem;
      font-weight: 800;
      margin-bottom: 5px;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      width: 100%;
      padding: 10px;
      border: 2px solid var(--primary-black);
      border-radius: 8px;
      font-size: 0.88rem;
      font-weight: 600;
      background: #ffffff;
    }

    .qty-control-box {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border: 2px solid var(--primary-black);
      border-radius: 10px;
      padding: 8px 12px;
      background: var(--surface-muted);
    }

    .qty-btn {
      width: 34px;
      height: 34px;
      background: var(--primary-black);
      color: #ffffff;
      border: none;
      border-radius: 8px;
      font-size: 1.1rem;
      font-weight: 800;
      cursor: pointer;
    }

    .order-code-box {
      background: #f5f5f5;
      border: 2px dashed var(--primary-black);
      border-radius: 10px;
      padding: 10px 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .order-code-text {
      font-weight: 800;
      font-size: 0.95rem;
      letter-spacing: 0.5px;
    }

    .copy-pill {
      background: var(--primary-black);
      color: #ffffff;
      border: none;
      padding: 5px 10px;
      border-radius: 6px;
      font-size: 0.75rem;
      font-weight: 700;
      cursor: pointer;
    }

    .auto-price-banner {
      background: var(--primary-black);
      color: #ffffff;
      padding: 12px;
      border-radius: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }

    .toast {
      position: fixed;
      top: 74px;
      left: 50%;
      transform: translateX(-50%);
      background: var(--primary-black);
      color: #ffffff;
      padding: 10px 18px;
      border-radius: 99px;
      font-size: 0.82rem;
      font-weight: 700;
      z-index: 200;
      display: none;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
    }
  </style>
</head>
<body>

  <!-- TOAST NOTIFICATION -->
  <div id="toast" class="toast">Berhasil!</div>

  <!-- HEADER DENGAN TOMBOL GARIS TIGA & JUDUL GRAFITI -->
  <header>
    <button class="hamburger-btn" onclick="toggleSidebar()" aria-label="Menu">
      <span></span>
      <span></span>
      <span></span>
    </button>
    <div class="store-title">RellzyStore</div>
  </header>

  <!-- SIDEBAR MENU (GARIS TIGA) -->
  <div id="sidebarOverlay" class="sidebar-overlay" onclick="toggleSidebar()"></div>
  <aside id="sidebar" class="sidebar">
    <div class="sidebar-header">
      <h3>Menu Store</h3>
      <button class="close-btn" onclick="toggleSidebar()">✕</button>
    </div>

    <button class="menu-item-btn active-tab" onclick="switchSidebarTab('riwayat', this)">
      <span>📜 RIWAYAT</span>
      <span>›</span>
    </button>
    <button class="menu-item-btn" onclick="switchSidebarTab('pesanan', this)">
      <span>🧾 RIWAYAT PESANAN</span>
      <span>›</span>
    </button>
    <button class="menu-item-btn" onclick="switchSidebarTab('cari', this)">
      <span>🔍 CARI PESANAN (R3L / USN)</span>
      <span>›</span>
    </button>

    <div id="sidebarContent" class="sidebar-panel"></div>
  </aside>

  <!-- KONTEN UTAMA -->
  <main class="container">

    <!-- HALAMAN 1: PRODUK -->
    <section id="page-produk" class="page-section active">

      <!-- KOTAK DETAIL TOKO & JAM OPERASIONAL -->
      <div class="store-info-box">
        <div class="info-top-row">
          <div id="indoClock" class="clock-badge">🕒 Memuat WIB...</div>
          <div id="storeStatusBadge" class="status-badge status-open">● BUKA</div>
        </div>

        <p class="store-desc">
          <strong>RellzyStore</strong> — Digital Game Store terpercaya yang menjual <strong>Gamepass DDS</strong>, <strong>Uang DDS</strong>, dan <strong>Robux</strong> dengan proses cepat, aman, anti rip/HB/nilep, serta harga bersahabat!
        </p>

        <div class="schedule-list">
          <div>📅 <strong>Senin – Jumat :</strong> 08.00 – 22.30 WIB</div>
          <div>📅 <strong>Sabtu – Minggu :</strong> 08.00 – 23.30 WIB</div>
          <div>📅 <strong>Tanggal Merah :</strong> Akan Diinformasikan</div>
        </div>

        <div class="admin-footer-box">
          <a href="https://wa.me/6285811069720" target="_blank" class="admin-wa-btn">
            📞 NO ADMIN 1 : 085811069720
          </a>
        </div>
      </div>

      <!-- NAVIGASI KATEGORI -->
      <div class="category-nav">
        <button class="cat-btn active" onclick="filterCategory('SEMUA', this)">SEMUA</button>
        <button class="cat-btn" onclick="filterCategory('GAMEPASS DDS', this)">GAMEPASS DDS</button>
        <button class="cat-btn" onclick="filterCategory('UANG DDS', this)">UANG DDS</button>
        <button class="cat-btn" onclick="filterCategory('ROBUX', this)">ROBUX</button>
      </div>

      <!-- CARI PRODUK -->
      <div class="search-product-wrap">
        <input type="text" id="searchProductInput" placeholder="🔍 Cari produk (contoh: Luxury, 50 Juta, 100 Robux)..." oninput="renderProducts()" />
      </div>

      <!-- PRICE LIST 2 - 2 KEBAWAH -->
      <div id="productGrid" class="product-grid"></div>

      <!-- KOMENTAR PEMBELI PALING BAWAH -->
      <div class="reviews-section">
        <div class="section-title">
          <span>💬 Komentar Pembeli RellzyStore</span>
          <span style="font-size: 0.78rem; color: #525252;" id="reviewCountLabel">(4 Ulasan)</span>
        </div>

        <form class="review-form" onsubmit="submitReview(event)">
          <input type="text" id="revUsn" placeholder="Username Roblox kamu..." required />
          <input type="text" id="revProduct" placeholder="Produk yang dibeli (misal: Luxury / 100 Robux)..." required />
          <textarea id="revText" rows="2" placeholder="Tulis pengalaman belanja kamu di RellzyStore..." required></textarea>
          <button type="submit" class="btn-black">Kirim Komentar</button>
        </form>

        <div id="reviewsList"></div>
      </div>
    </section>

    <!-- HALAMAN 2: KERANJANG -->
    <section id="page-keranjang" class="page-section">
      <div class="section-title">
        <span>🛒 Keranjang Belanja</span>
        <button class="btn-black" style="padding: 6px 10px; font-size: 0.75rem;" onclick="clearCart()">Kosongkan</button>
      </div>
      <div id="c
