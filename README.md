# Phieproblox.com
cày thuê ib qua tik @username1536374648
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Phieproblox.com - Cày Thuê Blox Fruits</title>
  <style>
    :root {
      --bg: #0b1120;
      --panel: #111827;
      --card: #1e293b;
      --line: #334155;
      --blue: #3b82f6;
      --blue-dark: #2563eb;
      --gold: #f59e0b;
      --red: #ef4444;
      --text: #f8fafc;
      --muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      min-height: 100vh;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(11, 17, 32, 0.95);
      border-bottom: 1px solid var(--line);
    }

    .wrap {
      max-width: 1080px;
      margin: 0 auto;
      padding: 0 16px;
    }

    .nav {
      height: 60px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .logo {
      font-size: 1.15rem;
      font-weight: 800;
      letter-spacing: 0.4px;
    }

    .logo span {
      color: var(--blue);
    }

    .nav-cta {
      background: var(--blue);
      color: #fff;
      font-weight: 700;
      font-size: 0.9rem;
      padding: 8px 14px;
      border-radius: 8px;
    }

    .hero {
      margin-top: 20px;
      padding: 28px 20px;
      border-radius: 14px;
      border: 1px solid var(--line);
      background: linear-gradient(135deg, #1d4ed8 0%, #0f172a 65%);
      text-align: center;
    }

    .hero h1 {
      font-size: 1.65rem;
      margin-bottom: 8px;
    }

    .hero p {
      color: #dbeafe;
      max-width: 620px;
      margin: 0 auto 18px;
      font-size: 0.95rem;
    }

    .hero-actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 10px 16px;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.92rem;
      border: 1px solid transparent;
      cursor: pointer;
    }

    .btn-gold {
      background: var(--gold);
      color: #0b1120;
    }

    .btn-ghost {
      background: transparent;
      border-color: #64748b;
      color: #fff;
    }

    .notice {
      margin: 18px 0 24px;
      padding: 12px 14px;
      border-radius: 10px;
      background: var(--panel);
      border: 1px solid var(--line);
      border-left: 4px solid var(--gold);
      font-size: 0.92rem;
      color: #e2e8f0;
    }

    .section-title {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
      font-size: 1.15rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .section-title::before {
      content: "";
      width: 5px;
      height: 22px;
      border-radius: 4px;
      background: var(--blue);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 14px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .thumb {
      position: relative;
      height: 118px;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 12px;
      font-weight: 800;
      font-size: 1.05rem;
      color: #bfdbfe;
      background: linear-gradient(145deg, #1e3a8a, #0f172a);
    }

    .badge {
      position: absolute;
      top: 10px;
      left: 10px;
      background: var(--red);
      color: #fff;
      font-size: 0.72rem;
      font-weight: 800;
      padding: 3px 7px;
      border-radius: 5px;
    }

    .badge.pro {
      background: var(--blue);
    }

    .card-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      flex: 1;
    }

    .card-title {
      font-size: 1rem;
      font-weight: 700;
    }

    .card-desc {
      font-size: 0.86rem;
      color: var(--muted);
    }

    .price-box {
      margin-top: auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 0.88rem;
      color: var(--muted);
    }

    .price {
      color: var(--gold);
      font-weight: 800;
      font-size: 1.05rem;
    }

    .btn-buy {
      width: 100%;
      background: var(--blue);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 10px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-buy:hover {
      background: var(--blue-dark);
    }

    footer {
      margin-top: 34px;
      padding: 20px 0 32px;
      border-top: 1px solid var(--line);
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
    }

    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 100;
      background: rgba(0, 0, 0, 0.75);
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      width: 100%;
      max-width: 390px;
      background: var(--card);
      border: 1px solid var(--blue);
      border-radius: 14px;
      padding: 20px;
      text-align: center;
    }

    .modal h3 {
      color: var(--gold);
      margin-bottom: 10px;
    }

    .modal p {
      font-size: 0.93rem;
      color: #e2e8f0;
      margin-bottom: 12px;
    }

    .contact-chip {
      background: var(--bg);
      border: 1px dashed var(--blue);
      border-radius: 8px;
      padding: 10px;
      font-weight: 700;
      margin-bottom: 14px;
    }

    .modal-actions {
      display: flex;
      gap: 8px;
    }

    .modal-actions .btn {
      flex: 1;
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <a class="logo" href="#top">PHIEP<span>ROBLOX.COM</span></a>
      <a class="nav-cta" href="#goi-cay">Bảng Giá</a>
    </div>
  </header>

  <main id="top" class="wrap">
    <section class="hero">
      <h1>Shop Cày Thuê Blox Fruits</h1>
      <p>Nhận cày Level, Carry Raid thức tỉnh, farm Mastery &amp; Beli. Chốt đơn trực tiếp qua TikTok, giao diện gọn nhẹ trên mọi thiết bị.</p>
      <div class="hero-actions">
        <a class="btn btn-gold" href="#goi-cay">Chọn Gói Ngay</a>
        <a class="btn btn-ghost" href="https://www.tiktok.com/@username1536374648" target="_blank" rel="noopener">TikTok @username1536374648</a>
      </div>
    </section>

    <div class="notice">
      <strong>Lưu ý:</strong> Bấm <strong>Đặt Ngay</strong> ở gói mong muốn rồi nhắn tin qua TikTok <strong>@username1536374648</strong> để xác nhận lịch cày.
    </div>

    <h2 id="goi-cay" class="section-title">Dịch Vụ Blox Fruits</h2>

    <section class="grid">
      <article class="card">
        <div class="thumb">
          <span class="badge">HOT</span>
          LEVEL SEA 1 → 2
        </div>
        <div class="card-body">
          <div class="card-title">Cày Lên Level 700</div>
          <div class="card-desc">Mở khóa Sea 2, dự kiến 1 ngày.</div>
          <div class="price-box">
            <span>Giá gói</span>
            <span class="price">25.000đ</span>
          </div>
          <button class="btn-buy" type="button" onclick="openModal('Cày Lên Level 700', '25.000đ')">Đặt Ngay</button>
        </div>
      </article>

      <article class="card">
        <div class="thumb">
          <span class="badge">HOT</span>
          LEVEL SEA 2 → 3
        </div>
        <div class="card-body">
          <div class="card-title">Cày Lên Level 1500</div>
          <div class="card-desc">Mở khóa Sea 3, dự kiến 1–2 ngày.</div>
          <div class="price-box">
            <span>Giá gói</span>
            <span class="price">45.000đ</span>
          </div>
          <button class="btn-buy" type="button" onclick="openModal('Cày Lên Level 1500', '45.000đ')">Đặt Ngay</button>
