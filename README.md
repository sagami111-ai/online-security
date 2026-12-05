                                              # online-security как обезопасить себя в интернете!
# Киберщит

Учебный сайт о безопасности в интернете. Здесь собраны простые советы по защите аккаунтов, личных данных и устройств.

## На сайте
- Как создавать надёжные пароли
- Зачем нужна двухфакторная аутентификация
- Как распознавать подозрительные ссылки и сообщения
- Как безопаснее пользоваться общественным Wi‑Fi
- Что делать для защиты устройств и личных данных
 ## Технологии
HTML и CSS.      
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Советы по созданию и защите надёжных паролей.">
  <title>Надёжные пароли — Киберщит</title>
  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #f2f5ff;
      background: #0b1020;
    }

    .container {
      width: min(100% - 32px, 1000px);
      margin: 0 auto;
    }

    header, footer { border-color: #28344f; }

    header { border-bottom: 1px solid #28344f; }

    nav {
      min-height: 68px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
    }

    .logo {
      color: #72e3c0;
      font-size: 1.2rem;
      font-weight: bold;
      text-decoration: none;
    }

    nav ul {
      display: flex;
      gap: 16px;
      flex-wrap: wrap;
      list-style: none;
      margin: 0;
      padding: 0;
    }

    nav ul a {
      color: #b6c0d8;
      text-decoration: none;
    }

    nav ul a:hover { color: #72e3c0; }

    .hero {
      padding: 64px 0 48px;
      text-align: center;
    }

    .tag {
      color: #72e3c0;
      font-size: .85rem;
      font-weight: bold;
      letter-spacing: .08em;
      text-transform: uppercase;
    }

    h1 {
      margin: 12px 0;
      font-size: clamp(2.2rem, 7vw, 4rem);
      line-height: 1.15;
    }

    .hero p, .intro, .card p { color: #b6c0d8; }

    .hero p {
      max-width: 650px;
      margin: 0 auto;
      font-size: 1.1rem;
    }

    section { padding: 36px 0; }

    h2 {
      margin: 0 0 10px;
      font-size: clamp(1.6rem, 4vw, 2.3rem);
    }

    .intro { margin: 0 0 22px; }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 16px;
    }

    .card {
      padding: 20px;
      background: #141c31;
      border: 1px solid #28344f;
      border-radius: 14px;
    }

    .icon { font-size: 1.8rem; }

    .card h3 { margin: 8px 0; }

    .example, .warning {
      margin-top: 18px;
      padding: 18px;
      border-radius: 12px;
    }

    .example {
      background: #10251f;
      border: 1px solid #356a60;
    }

    .example strong { color: #72e3c0; }

    .warning {
      background: #282315;
      border-left: 4px solid #f5c96a;
    }

    footer {
      margin-top: 24px;
      padding: 22px 0;
      border-top: 1px solid #28344f;
      color: #b6c0d8;
      text-align: center;
    }

    @media (max-width: 560px) {
      nav { padding: 14px 0; }
      .hero { padding-top: 44px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <nav aria-label="Основная навигация">
        <a class="logo" href="#">Киберщит</a>
        <ul>
          <li><a href="#советы">Советы</a></li>
          <li><a href="#пример">Пример</a></li>
          <li><a href="#защита">Защита аккаунта</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <div class="tag">Безопасность в интернете</div>
        <h1>Создавай надёжные пароли</h1>
        <p>Длинный уникальный пароль помогает защитить аккаунты и личные данные.</p>
      </div>
    </section>

    <section id="советы">
      <div class="container">
        <h2>Как придумать хороший пароль</h2>
        <p class="intro">Пароль должен быть трудным для угадывания и не повторяться на других сайтах.</p>

        <div class="grid">
          <article class="card">
            <div class="icon" aria-hidden="true">📏</div>
            <h3>Сделай его длинным</h3>
            <p>Используй не менее 12 символов. Длинную парольную фразу обычно проще запомнить.</p>
          </article>

          <article class="card">
            <div class="icon" aria-hidden="true">🧩</div>
            <h3>Избегай очевидного</h3>
