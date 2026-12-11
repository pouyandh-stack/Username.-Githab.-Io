# Username.-Githab.-Io
ساخت وب سایت
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>وب‌سایت من</title>
  <meta name="description" content="وب‌سایت شخصی و پروژه‌های من">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #f7f8fb;
      --card: #ffffff;
      --text: #161a23;
      --muted: #5b6475;
      --line: #e3e6ee;
      --accent: #3b5bdb;
      --accent-soft: #e8edff;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0f1218;
        --card: #171b24;
        --text: #eceef4;
        --muted: #9aa3b5;
        --line: #262c3a;
        --accent: #7c93ff;
        --accent-soft: #1d2440;
      }
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: "Vazirmatn", Tahoma, system-ui, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.9;
    }
    a { color: inherit; text-decoration: none; }
    .wrap { max-width: 880px; margin: 0 auto; padding: 0 16px; }

    header {
      position: sticky; top: 0; z-index: 10;
      background: color-mix(in srgb, var(--bg) 85%, transparent);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--line);
    }
    nav { display: flex; align-items: center; justify-content: space-between; height: 60px; }
    .logo { font-weight: 800; }
    nav ul { display: flex; gap: 20px; list-style: none; font-size: 15px; color: var(--muted); }
    nav a:hover { color: var(--accent); }

    .hero { padding: 88px 0 64px; }
    .tag {
      display: inline-block; font-size: 13px; padding: 2px 12px;
      border-radius: 999px; background: var(--accent-soft); color: var(--accent);
      margin-bottom: 16px;
    }
    h1 { font-size: clamp(32px, 7vw, 54px); font-weight: 800; line-height: 1.4; }
    h1 span { color: var(--accent); }
    .hero p { margin-top: 16px; max-width: 560px; color: var(--muted); font-size: 18px; }
    .btns { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 28px; }
    .btn {
      padding: 10px 22px; border-radius: 10px; font-weight: 500;
      border: 1px solid var(--line); background: var(--card);
      transition: transform .15s, border-color .15s;
    }
    .btn:hover { transform: translateY(-2px); border-color: var(--accent); }
    .btn.primary { background: var(--accent); border-color: var(--accent); color: #fff; }
    @media (prefers-color-scheme: dark) { .btn.primary { color: #0f1218; } }

    section { padding: 48px 0; border-top: 1px solid var(--line); }
    h2 { font-size: 24px; margin-bottom: 20px; }
    .about p { color: var(--muted); max-width: 640px; }

    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px; }
    .card {
      background: var(--card); border: 1px solid var(--line);
      border-radius: 14px; padding: 20px;
      transition: transform .15s, border-color .15s;
    }
    .card:hover { transform: translateY(-3px); border-color: var(--accent); }
    .card h3 { font-size: 18px; margin-bottom: 6px; }
    .card p { color: var(--muted); font-size: 15px; }
    .card .go { display: inline-block; margin-top: 12px; color: var(--accent); font-size: 14px; }

    .contact p { color: var(--muted); margin-bottom: 16px; }
    footer { padding: 32px 0 48px; text-align: center; color: var(--muted); font-size: 14px; border-top: 1px solid var(--line); }

    @media (max-width: 560px) {
      nav ul { gap: 14px; font-size: 14px; }
      .hero { padding: 56px 0 40px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <nav>
        <a class="logo" href="#top">pouyandh</a>
        <ul>
          <li><a href="#about">درباره</a></li>
          <li><a href="#projects">پروژه‌ها</a></li>
          <li><a href="#contact">تماس</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main id="top">
    <div class="wrap">
      <div class="hero">
        <span class="tag">خوش آمدید</span>
        <h1>سلام، این <span>وب‌سایت من</span> است</h1>
        <p>اینجا پروژه‌هایی را که می‌سازم و کارهایی را که روی آن‌ها کار می‌کنم جمع کرده‌ام.</p>
        <div class="btns">
          <a class="btn primary" href="#projects">دیدن پروژه‌ها</a>
          <a class="btn" href="https://github.com/pouyandh-stack" target="_blank" rel="noopener">گیت‌هاب من</a>
        </div>
      </div>

      <section id="about" class="about">
        <h2>درباره</h2>
        <p>من روی ساخت برنامه و ابزارهای کاربردی کار می‌کنم و دوست دارم ایده‌ها را به محصولی ساده و قابل‌استفاده تبدیل کنم. کدهای پروژه‌هایم را در گیت‌هاب منتشر می‌کنم.</p>
      </section>

      <section id="projects">
        <h2>پروژه‌ها</h2>
        <div class="grid">
          <a class="card" href="https://github.com/pouyandh-stack/CallGeo" target="_blank" rel="noopener">
            <h3>CallGeo</h3>
            <p>یکی از پروژه‌های من. کد و جزئیات آن در گیت‌هاب در دسترس است.</p>
            <span class="go">مشاهده در گیت‌هاب ←</span>
          </a>
          <a class="card" href="https://github.com/pouyandh-stack?tab=repositories" target="_blank" rel="noopener">
            <h3>بقیه‌ی مخزن‌ها</h3>
            <p>فهرست کامل پروژه‌های عمومی من را ببینید.</p>
            <span class="go">همه‌ی مخزن‌ها ←</span>
          </a>
        </div>
      </section>

      <section id="contact" class="contact">
        <h2>تماس</h2>
        <p>برای همکاری یا پیشنهاد، از طریق گیت‌هاب با من در ارتباط باشید.</p>
        <a class="btn primary" href="https://github.com/pouyandh-stack" target="_blank" rel="noopener">github.com/pouyandh-stack</a>
      </section>
    </div>
  </main>

  <footer>
    <div class="wrap">© <span id="y">2026</span> · ساخته‌شده با HTML و GitHub Pages</div>
  </footer>

  <script>document.getElementById("y").textContent = new Date().getFullYear();</script>
</body>
</html>