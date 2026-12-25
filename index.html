<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NovaSkill — Аналитика отдела продаж</title>
  <style>
    :root {
      --bg: #0b0f19;
      --surface: #131929;
      --surface-2: #1a2236;
      --border: #26314d;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --accent: #3b82f6;
      --green: #10b981;
      --amber: #f59e0b;
      --red: #ef4444;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 20px 16px 60px;
    }
    .wrap { max-width: 1100px; margin: 0 auto; display: flex; flex-direction: column; gap: 22px; }
    .hero {
      background: linear-gradient(135deg, #131b2e, #0f172a);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 24px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 18px;
    }
    .badge {
      display: inline-block;
      font-size: 12px;
      font-weight: 600;
      color: #60a5fa;
      background: rgba(59,130,246,0.14);
      border: 1px solid rgba(59,130,246,0.3);
      padding: 4px 10px;
      border-radius: 99px;
      margin-bottom: 10px;
    }
    h1 { font-size: clamp(22px, 3vw, 29px); line-height: 1.2; margin-bottom: 8px; }
    .sub { color: var(--muted); font-size: 14px; max-width: 630px; }
    .btn {
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 14px 22px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
    }
    .btn:hover { background: #2563eb; }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 22px;
    }
    .head {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
    }
    .title { font-size: 18px; font-weight: 700; }
    .desc { font-size: 13px; color: var(--muted); }
    .tabs {
      display: inline-flex;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 4px;
      gap: 4px;
    }
    .tabs button {
      background: transparent;
      border: none;
      color: var(--muted);
      padding: 7px 14px;
      border-radius: 7px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }
    .tabs button.active { background: var(--accent); color: #fff; }
    .kpis { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 14px; }
    .kpi { background: var(--surface-2); border: 1px solid var(--border); border-radius: 12px; padding: 16px; }
    .kpi-l { font-size: 12px; color: var(--muted); margin-bottom: 6px; }
    .kpi-v { font-size: 26px; font-weight: 700; }
    .kpi-s { font-size: 12px; margin-top: 6px; color: var(--muted); }
    .up { color: var(--green); }
    .bad { color: var(--red); }
    .strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 12px;
      margin-top: 16px;
      padding-top: 16px;
      border-top: 1px solid var(--border);
    }
    .mini { background: rgba(239,68,68,0.08); border: 1px solid rgba(239,68,68,0.25); border-radius: 10px; padding: 12px; }
    .mini strong { display: block; font-size: 18px; color: #fca5a5; }
    .mini span { font-size: 12px; color: var(--muted); }
    .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
    @media (max-width: 820px) { .grid2 { grid-template-columns: 1fr; } }
    .bars { display: flex; flex-direction: column; gap: 14px; }
    .bar-m { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 5px; }
    .track { width: 100%; height: 12px; background: var(--bg); border-radius: 99px; overflow: hidden; border: 1px solid var(--border); }
    .fill { height: 100%; border-radius: 99px; transition: width 0.3s ease; }
    .sim { background: var(--surface-2); border: 1px solid var(--border); border-radius: 14px; padding: 18px; display: flex; flex-direction: column; gap: 14px; }
    input[type="range"] { width: 100%; accent-color: var(--accent); cursor: pointer; }
    .pill { padding: 4px 12px; border-radius: 99px; font-size: 12px; font-weight: 700; }
    .p-red { background: rgba(239,68,68,0.15); color: #fca5a5; border: 1px solid var(--red); }
    .p-grn { background: rgba(16,185,129,0.15); color: #6ee7b7; border: 1px solid var(--green); }
    .p-amb { background: rgba(245,158,11,0.15); color: #fcd34d; border: 1px solid var(--amber); }
    table { width: 100%; border-collapse: collapse; font-size: 13px; margin-top: 8px; }
    td { padding: 9px 6px; border-bottom: 1px solid var(--border); }
    td:last-child { text-align: right; font-weight: 700; }
    .modal-bg {
      position: fixed; inset: 0; background: rgba(5,8,17,0.82);
      display: none; align-items: center; justify-content: center; padding: 16px; z-index: 99;
    }
    .modal-bg.open { display: flex; }
    .modal {
      background: var(--surface); border: 1px solid var(--border); border-radius: 18px;
      max-width: 620px; width: 100%; padding: 24px; max-height: 90vh; overflow-y: auto;
    }
    .verdict { background: rgba(16,185,129,0.1); border: 1px solid rgba(16,185,129,0.35); border-radius: 12px; padding: 14px; margin: 12px 0; font-size: 14px; }
    ul { padding-left: 18px; font-size: 14px; color: #cbd5e1; display: flex; flex-direction: column; gap: 8px; }
  </style>
</head>
<body>
  <div class="wrap">
    <header class="hero">
      <div>
        <div class="badge">NovaSkill • EdTech • Аналитика продаж (Июнь–Август 2026)</div>
        <h1>Переход на собственный отдел продаж: расчёт загрузки и штата</h1>
        <p class="sub">Поток обращений за лето вырос на <strong>+91%</strong>, но аутсорс теряет конверсию из-за задержки первого касания (медиана 8 ч 40 мин) и вечернего пика (64% лидов с 18:30 до 22:30).</p>
      </div>
      <button class="btn" id="openBtn">Показать рекомендацию</button>
    </header>

    <section class="card">
      <div class="head">
        <div>
          <div class="title">1. Динамика потока и скорость реакции аутсорса</div>
          <div class="desc">Переключайте месяц для пересчёта суточных показателей</div>
        </div>
        <div class="tabs" id="pTabs">
          <button data-p="jun">Июнь</button>
          <button data-p="jul">Июль</button>
          <button data-p="aug" class="active">Август</button>
        </div>
      </div>
      <div class="kpis">
        <div class="kpi"><div class="kpi-l">Новые тёплые контакты / день</div><div class="kpi-v" id="kWarm">176</div><div class="kpi-s up" id="kWarmT">+91% к июню (пик запуска: до 690)</div></div>
        <div class="kpi"><div class="kpi-l">Горячие заявки / день</div><div class="kpi-v" id="kHot">18</div><div class="kpi-s up" id="kHotT">+100% к июню (1 заявка на 9,8 контакта)</div></div>
        <div class="kpi"><div class="kpi-l">Ожидаемые оплаты за 14 дней / мес</div><div class="kpi-v" id="kSales">~602</div><div class="kpi-s" id="kSalesS">370 из тёплых + 232 из горячих</div></div>
        <div class="kpi"><div class="kpi-l">Доля быстрых ответов (до 15 мин)</div><div class="kpi-v bad">6%</div><div class="kpi-s">64% лидов приходят с 18:30 до 22:30</div></div>
      </div>
      <div class="strip">
        <div class="mini"><strong>8 ч 40 мин</strong><span>Медиана первого касания</span></div>
        <div class="mini"><strong>34%</strong><span>Получают ответ в пределах 3 часов</span></div>
        <div class="mini"><strong>65%</strong><span>Сообщений закрывает только бот</span></div>
        <div class="mini"><strong>9,2 чел.</strong><span>Средняя смена аутсорса (из 12)</span></div>
      </div>
    </section>

    <div class="grid2">
      <section class="card">
        <div class="head">
          <div>
            <div class="title">2. Воронка конверсии (на 100 лидов)</div>
            <div class="desc">Горячие заявки конвертируются в 6,1 раза лучше</div>
          </div>
          <div class="tabs" id="fTabs">
            <button data-f="warm">Тёплые</button>
            <button data-f="hot" class="active">Горячие</button>
          </div>
        </div>
        <div class="bars" id="fChart"></div>
        <p class="desc" style="margin-top:14px;">Менеджер аутсорса делает 96 звонков и 118 сообщений в день (6,2 ч активности), но из-за вечернего перекоса горячие лиды остывают до утра.</p>
      </section>

      <section class="card">
        <div class="head">
          <div>
            <div class="title">3. Симулятор нагрузки и штата</div>
            <div class="desc">Потребность: 48 полезных часов/день (норма: 7 ч/смена)</div>
          </div>
        </div>
        <div class="sim">
          <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px;">
            <span>Менеджеров в смене: <strong id="sCnt">7 чел.</strong></span>
            <span class="pill p-grn" id="sPill">Баланс (норма 7 ч/смена)</span>
          </div>
          <input type="range" id="sRange" min="4" max="14" value="7" />
          <div class="kpis" style="grid-template-columns:1fr 1fr;">
            <div class="kpi"><div class="kpi-l">Нагрузка на 1 менеджера</div><div class="kpi-v" style="font-size:20px;" id="sLoad">6,9 ч/день</div></div>
            <div class="kpi"><div class="kpi-l">Дефицит / запас смены</div><div class="kpi-v" style="font-size:20px;" id="sCap">+1 ч</div></div>
          </div>
        </div>
        <table>
          <tr><td>Потребность в смену (48 ч ÷ 7 ч)</td><td>6,86 → 7 чел./день</td></tr>
          <tr><td>Штат при графике 6/1 (без выходных)</td><td>9 чел.</td></tr>
          <tr><td>Базовый штат при графике 5/2</td><td>10 чел.</td></tr>
          <tr><td>Рекомендуемый штат 5/2 (+20% резерв)</td><td>12–13 чел.</td></tr>
        </table>
      </section>
    </div>
  </div>

  <div class="modal-bg" id="modal">
    <div class="modal">
      <div style="display:flex;justify-content:space-between;align-items:center;">
        <strong style="font-size:18px;">Управленческий вывод для КД</strong>
        <button id="closeBtn" style="background:#1a2236;border:1px solid #26314d;color:#fff;width:32px;height:32px;border-radius:8px;cursor:pointer;">✕</button>
      </div>
      <div class="verdict">
        <strong>Решение: переходить на гибридную модель (своё ядро + автопрогрев), а не «рубить» аутсорс одним днём.</strong><br/>
        При росте потока на +91% аутсорс теряет выручку на горячих заявках (61% в заказ, 43% в оплату) из-за 8-часовой задержки ответа и вечернего пика (18:30–22:30).
      </div>
      <ul>
        <li><strong>Шаг 1 (Недели 1–3):</strong> Нанять <strong>6–7 штатных менеджеров</strong> со сдвинутым графиком (14:00–23:00 МСК) и забрать на них 100% горячих заявок с SLA ответа до 15 минут.</li>
        <li><strong>Шаг 2 (Недели 4–6):</strong> Доукомплектовать штат до <strong>12–13 человек (5/2 с резервом)</strong>, закрыв весь базовый поток 48 ч/день.</li>
        <li><strong>Шаг 3 (Пики запусков):</strong> На 2-дневные пики вебинаров (до 690 контактов и 86 заявок) использовать квалификацию чат-ботом и временный резерв подрядчика на холодный дожим.</li>
      </ul>
    </div>
  </div>

  <script>
    const P = {
      jun: { w: 92, wt: "Базовый месяц наблюдения (30 дней)", h: 9, ht: "1 горячая заявка на 10,2 контакта", s: "~310", ss: "193 из тёплых + 117 из горячих" },
      jul: { w: 127, wt: "+38% к июню (ускорение трафика)", h: 14, ht: "+55% к июню (1 заявка на 9,1 контакта)", s: "~453", ss: "275 из тёплых + 178 из горячих" },
      aug: { w: 176, wt: "+91% к июню (пик запуска: до 690)", h: 18, ht: "+100% к июню (1 заявка на 9,8 контакта)", s: "~602", ss: "370 из тёплых + 232 из горячих" }
    };
    const F = {
      warm: [
        { l: "Входящий тёплый контакт", v: 100, c: "#475569" },
        { l: "Начали диалог", v: 64, c: "#3b82f6" },
        { l: "Оформили заказ / предоплату", v: 18, c: "#8b5cf6" },
        { l: "Полностью оплатили за 14 дней", v: 7, c: "#10b981" }
      ],
      hot: [
        { l: "Горячая заявка с вебинара", v: 100, c: "#475569" },
        { l: "Начали диалог", v: 82, c: "#3b82f6" },
        { l: "Оформили заказ / предоплату", v: 61, c: "#8b5cf6" },
        { l: "Полностью оплатили за 14 дней", v: 43, c: "#10b981" }
      ]
    };
    document.getElementById("pTabs").onclick = e => {
      if (e.target.tagName !== "BUTTON") return;
      document.querySelectorAll("#pTabs button").forEach(b => b.classList.remove("active"));
      e.target.classList.add("active");
      const d = P[e.target.dataset.p];
      document.getElementById("kWarm").textContent = d.w;
      document.getElementById("kWarmT").textContent = d.wt;
      document.getElementById("kHot").textContent = d.h;
      document.getElementById("kHotT").textContent = d.ht;
      document.getElementById("kSales").textContent = d.s;
      document.getElementById("kSalesS").textContent = d.ss;
    };
    function drawF(k) {
      document.getElementById("fChart").innerHTML = F[k].map(x =>
        `<div><div class="bar-m"><span>${x.l}</span><strong>${x.v}%</strong></div><div class="track"><div class="fill" style="width:${x.v}%;background:${x.c}"></div></div></div>`
      ).join("");
    }
    drawF("hot");
    document.getElementById("fTabs").onclick = e => {
      if (e.target.tagName !== "BUTTON") return;
      document.querySelectorAll("#fTabs button").forEach(b => b.classList.remove("active"));
      e.target.classList.add("active");
      drawF(e.target.dataset.f);
    };
    const rng = document.getElementById("sRange");
    function updS() {
      const n = +rng.value, load = 48 / n, cap = n * 7 - 48;
      document.getElementById("sCnt").textContent = n + " чел.";
      document.getElementById("sLoad").textContent = load.toFixed(1).replace(".", ",") + " ч/день";
      document.getElementById("sCap").textContent = (cap >= 0 ? "+" : "") + cap + " ч";
      const p = document.getElementById("sPill");
      p.className = "pill " + (load > 7.1 ? "p-red" : n >= 9 ? "p-amb" : "p-grn");
      p.textContent = load > 7.1 ? "Дефицит (очередь и выгорание)" : n >= 9 ? "Резерв (запас под вечерние пики)" : "Баланс (норма 7 ч/смена)";
    }
    rng.oninput = updS; updS();
    const m = document.getElementById("modal");
    document.getElementById("openBtn").onclick = () => m.classList.add("open");
    document.getElementById("closeBtn").onclick = () => m.classList.remove("open");
    m.onclick = e => { if (e.target === m) m.classList.remove("open"); };
  </script>
</body>
</html>
