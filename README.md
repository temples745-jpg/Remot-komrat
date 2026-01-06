<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ProfiMester | Комплексный ремонт в Гагаузии</title>
    <style>
        :root { --primary: #ce1212; --dark: #1a1a1a; --light: #f4f4f4; }
        body { font-family: 'Helvetica Neue', Arial, sans-serif; margin: 0; color: var(--dark); scroll-behavior: smooth; line-height: 1.6; }
        header { background: #fff; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 10px rgba(0,0,0,0.1); position: sticky; top: 0; z-index: 1000; }
        .hero { background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=1500'); 
                height: 75vh; background-size: cover; background-position: center; display: flex; align-items: center; justify-content: center; text-align: center; color: white; padding: 0 20px; }
        .hero h1 { font-size: 2.8rem; text-transform: uppercase; margin-bottom: 10px; }
        .hero p { font-size: 1.2rem; max-width: 700px; margin: 0 auto 25px; }
        .btn { background: var(--primary); color: white; padding: 16px 32px; border: none; border-radius: 4px; font-weight: bold; cursor: pointer; text-decoration: none; display: inline-block; transition: 0.3s; }
        .btn:hover { background: #a00d0d; transform: translateY(-2px); }
        .section { padding: 80px 5%; text-align: center; }
        .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 25px; margin-top: 40px; }
        .service-card { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 10px 30px rgba(0,0,0,0.05); text-align: left; border-top: 5px solid var(--primary); }
        .service-card h3 { margin-top: 0; color: var(--primary); font-size: 1.4rem; }
        .service-card ul { padding-left: 20px; font-size: 0.95rem; }
        .contact-footer { background: var(--light); padding: 60px 5%; border-radius: 20px; margin: 40px 5%; }
        .social-link { display: inline-block; padding: 15px 30px; color: white; border-radius: 5px; text-decoration: none; margin: 10px; font-weight: bold; }
        .viber { background: #7360f2; }
        .whatsapp { background: #25d366; }
        footer { background: var(--dark); color: #999; text-align: center; padding: 40px; font-size: 0.9rem; }
    </style>
</head>
<body>

<header>
    <div style="font-weight: bold; font-size: 1.6rem; letter-spacing: -1px;">Profi<span style="color:var(--primary)">Mester</span></div>
    <div style="text-align: right;">
        <div style="font-size: 0.8rem; color: #666;">Гагаузия: Комрат, Чадыр-Лунга</div>
        <a href="tel:+373948017586" style="text-decoration:none; color:var(--dark); font-weight:bold; font-size: 1.2rem;">+373 948 017 586</a>
    </div>
</header>

<section class="hero">
    <div>
        <h1>Ремонт квартир и домов под ключ</h1>
        <p>От демонтажа до чистовой отделки. Профессиональная бригада в Комратском и Чадыр-Лунгском районе.</p>
        <a href="#services" class="btn">Наши услуги</a>
        <a href="https://wa.me/373948017586" class="btn" style="background:#25d366; margin-left: 10px;">Консультация в WhatsApp</a>
    </div>
</section>

<section id="services" class="section">
    <h2 style="font-size: 2rem;">Что мы делаем</h2>
    <p>Полный цикл работ — вам не нужно искать разных мастеров</p>
    
    <div class="services-grid">
        <div class="service-card">
            <h3>🔨 Демонтаж и перепланировка</h3>
            <ul>
                <li>Снос перегородок и стен</li>
                <li>Демонтаж старой плитки, полов, дверей</li>
                <li>Вынос и вывоз строительного мусора</li>
            </ul>
        </div>
        <div class="service-card">
            <h3>⚡ Электрика и Сантехника</h3>
            <ul>
                <li>Полная замена проводки, сборка щитов</li>
                <li>Монтаж розеток, выключателей, люстр</li>
                <li>Разводка труб, установка санфаянса</li>
            </ul>
        </div>
        <div class="service-card">
            <h3>🧱 Монтаж и выравнивание</h3>
            <ul>
                <li>Возведение стен (пеноблок, гипсокартон)</li>
                <li>Шпаклевка и штукатурка под маяк</li>
                <li>Стяжка пола и наливные полы</li>
            </ul>
        </div>
        <div class="service-card">
            <h3>🎨 Малярные и отделочные работы</h3>
            <ul>
                <li>Покраска стен и потолков (в т.ч. Airless)</li>
                <li>Поклейка всех видов обоев</li>
                <li>Декоративная штукатурка</li>
            </ul>
        </div>
        <div class="service-card">
            <h3>🛁 Плитка и Напольные покрытия</h3>
            <ul>
                <li>Укладка керамогранита и мозаики</li>
                <li>Обустройство ванных комнат под ключ</li>
                <li>Укладка ламината, винила, линолеума</li>
            </ul>
        </div>
        <div class="service-card" style="background: var(--dark); color: white;">
            <h3 style="color: var(--accent);">✅ Почему мы?</h3>
            <ul style="list-style: none; padding-left: 0;">
                <li>📍 Работаем по всей Южной Молдове</li>
                <li>💰 Фиксированная смета</li>
                <li>📏 Замер и консультация — 0 MDL</li>
            </ul>
        </div>
    </div>
</section>

<section class="contact-footer">
    <h2>Нужен качественный ремонт?</h2>
    <p>Бесплатно приедем на замер, составим список материалов и посчитаем стоимость работ.</p>
    <div style="margin-top: 30px;">
        <a href="viber://chat?number=+373948017586" class="social-link viber">Viber</a>
        <a href="https://wa.me/373948017586" class="social-link whatsapp">WhatsApp</a>
    </div>
    <p style="font-size: 1.5rem; margin-top: 20px;">Звоните: <strong>+373 948 017 586</strong></p>
</section>

<footer>
    <p><strong>ProfiMester — Строительная бригада в Гагаузии</strong></p>
    <p>Комрат, Чадыр-Лунга, Вулканешты и окрестности.</p>
    <p style="margin-top: 20px;">© 2026 Все права защищены.</p>
</footer>

</body>
</html>
