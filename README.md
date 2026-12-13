<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Учет выездов — РЕМАТЕХ-ГРУПП</title>
  <script src="https://st.max.ru/js/max-web-app.js"></script>
  <style>
    :root {
      --bg: #f1f5f9;
      --card: #ffffff;
      --primary: #1e40af;
      --primary-light: #eff6ff;
      --accent: #0f766e;
      --accent-light: #f0fdfa;
      --text: #0f172a;
      --muted: #64748b;
      --border: #cbd5e1;
      --radius: 12px;
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    html {
      width: 100%;
      overflow-x: hidden;
    }

    body {
      width: 100%;
      max-width: 100vw;
      overflow-x: hidden;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.35;
      -webkit-text-size-adjust: 100%;
      padding: 10px 10px calc(28px + env(safe-area-inset-bottom));
    }

    .container {
      width: 100%;
      max-width: 460px;
      margin: 0 auto;
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      padding: 2px;
    }

    .header h1 {
      font-size: 17px;
      font-weight: 700;
      color: var(--primary);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .badge {
      font-size: 11px;
      font-weight: 600;
      padding: 3px 9px;
      border-radius: 20px;
      background: #e2e8f0;
      color: #334155;
      flex-shrink: 0;
    }

    .badge.max-active {
      background: #dcfce7;
      color: #166534;
    }

    .summary-grid {
      display: flex;
      gap: 8px;
      width: 100%;
      margin-bottom: 10px;
    }

    .stat-card {
      flex: 1 1 0;
      width: 0;
      min-width: 0;
      background: var(--card);
      border-radius: var(--radius);
      padding: 9px 10px;
      border: 1px solid #e2e8f0;
    }

    .stat-card.salary {
      background: var(--primary-light);
      border-color: #bfdbfe;
    }

    .stat-card.perdiem {
      background: var(--accent-light);
      border-color: #99f6e4;
    }

    .stat-label {
      font-size: 10px;
      color: var(--muted);
      font-weight: 700;
      text-transform: uppercase;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .stat-value {
      font-size: 16px;
      font-weight: 800;
      margin-top: 2px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .stat-card.salary .stat-value { color: var(--primary); }
    .stat-card.perdiem .stat-value { color: var(--accent); }

    .stat-sub {
      font-size: 10px;
      color: var(--muted);
      margin-top: 2px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 12px;
      border: 1px solid #e2e8f0;
      margin-bottom: 10px;
      width: 100%;
    }

    .card-title {
      font-size: 14px;
      font-weight: 700;
      margin-bottom: 10px;
      color: var(--text);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .form-group {
      margin-bottom: 10px;
      width: 100%;
      min-width: 0;
    }

    label {
      display: block;
      font-size: 11px;
      font-weight: 600;
      color: #334155;
      margin-bottom: 4px;
    }

    select, input[type="date"], input[type="number"], input[type="text"] {
      display: block;
      width: 100%;
      max-width: 100%;
      min-width: 0;
      height: 40px;
      padding: 0 10px;
      font-size: 16px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background-color: #fff;
      color: var(--text);
      outline: none;
      -webkit-appearance: none;
      appearance: none;
    }

    select {
      padding-right: 26px;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%23475569' stroke-width='2.5' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
      background-repeat: no-repeat;
      background-position: right 9px center;
      text-overflow: ellipsis;
      white-space: nowrap;
      overflow: hidden;
    }

    input[type="date"] {
      line-height: 38px;
      padding-right: 8px;
    }

    select:focus, input:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 2px rgba(30, 64, 175, 0.14);
    }

    .flex-row {
      display: flex;
      gap: 8px;
      width: 100%;
    }

    .flex-col-half {
      flex: 1 1 0;
      width: 0;
      min-width: 0;
    }

    .splice-row {
      display: flex;
      gap: 8px;
      width: 100%;
      margin-bottom: 6px;
    }

    .splice-select-wrap {
      flex: 2.3 1 0;
      width: 0;
      min-width: 0;
    }

    .splice-qty-wrap {
      flex: 1 1 0;
      width: 0;
      min-width: 0;
    }

    .toggles-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      width: 100%;
      margin-top: 4px;
    }

    .toggle-btn {
      flex: 1 1 calc(50% - 3px);
      max-width: calc(50% - 3px);
      min-width: 0;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      padding: 8px 9px;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      background: #fff;
      cursor: pointer;
      text-align: left;
    }

    .toggle-btn.active {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    .toggle-title {
      font-size: 12px;
      font-weight: 700;
      color: var(--text);
      line-height: 1.2;
      width: 100%;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .toggle-btn.active .toggle-title {
      color: var(--primary);
    }

    .toggle-price {
      font-size: 10px;
      color: var(--muted);
      margin-top: 2px;
    }

    .live-calc {
      background: #f8fafc;
      border: 1px dashed #94a3b8;
      border-radius: 10px;
      padding: 10px;
      margin: 10px 0;
      width: 100%;
    }

    .calc-line {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      margin-bottom: 3px;
      color: #475569;
    }

    .calc-total {
      display: flex;
      justify-content: space-between;
      font-size: 15px;
      font-weight: 800;
      color: var(--primary);
      border-top: 1px solid #cbd5e1;
      padding-top: 6px;
      margin-top: 5px;
    }

    .calc-perdiem {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      font-weight: 700;
      color: var(--accent);
      margin-top: 3px;
    }

    .btn-submit {
      display: block;
      width: 100%;
      height: 46px;
      background: var(--primary);
      color: #fff;
      font-size: 15px;
      font-weight: 700;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      box-shadow: 0 2px 6px rgba(30, 64, 175, 0.25);
    }

    .btn-submit:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .history-item {
      border-bottom: 1px solid #e2e8f0;
      padding: 8px 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      width: 100%;
    }

    .history-item:last-child {
      border-bottom: none;
    }

    .h-info {
      min-width: 0;
      flex: 1;
    }

    .h-date {
      font-size: 12px;
      font-weight: 700;
    }

    .h-desc {
      font-size: 11px;
      color: var(--muted);
      margin-top: 2px;
      word-break: break-word;
    }

    .h-sum {
      text-align: right;
      flex-shrink: 0;
    }

    .h-zp {
      font-size: 13px;
      font-weight: 700;
      color: var(--primary);
    }

    .h-sut {
      font-size: 10px;
      font-weight: 600;
      color: var(--accent);
    }

    .btn-clear {
      background: none;
      border: none;
      color: #dc2626;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .toast {
      position: fixed;
      bottom: 16px;
      left: 50%;
      transform: translateX(-50%);
      background: #0f172a;
      color: #fff;
      padding: 10px 16px;
      border-radius: 24px;
      font-size: 13px;
      font-weight: 600;
      z-index: 999;
      display: none;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      text-align: center;
      width: max-content;
      max-width: 88vw;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>Учет выездов</h1>
      <span id="envBadge" class="badge">Веб-режим</span>
    </div>

    <div class="summary-grid">
      <div class="stat-card salary">
        <div class="stat-label">ЗП за месяц</div>
        <div class="stat-value" id="statSalary">0 ₽</div>
        <div class="stat-sub" id="statTrips">Выездов: 0 | Стыков: 0</div>
      </div>
      <div class="stat-card perdiem">
        <div class="stat-label">Суточные (&gt;299,99 км)</div>
        <div class="stat-value" id="statPerDiem">0 ₽</div>
        <div class="stat-sub" id="statKm">Пробег: 0 км</div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Новый выезд</div>

      <div class="form-group">
        <label for="employeeSelect">Сотрудник</label>
        <select id="employeeSelect"></select>
      </div>

      <div class="form-group">
        <label for="tripDate">Дата выезда</label>
        <input type="date" id="tripDate" />
      </div>

      <div class="flex-row">
        <div class="form-group flex-col-half">
          <label for="kmInput">Пробег (КМ)</label>
          <input type="number" id="kmInput" placeholder="0" min="0" inputmode="numeric" />
        </div>
        <div class="form-group flex-col-half">
          <label for="extraInput">Доплаты (₽)</label>
          <input type="number" id="extraInput" placeholder="0" min="0" inputmode="numeric" />
        </div>
      </div>

      <div class="form-group">
        <label>Стыковка ленты (ширина и кол-во)</label>
        <div id="splicesContainer"></div>
      </div>

      <div class="form-group">
        <label>Условия и надбавки</label>
        <div class="toggles-grid">
          <button type="button" class="toggle-btn" data-key="pereklad" data-price="1500">
            <span class="toggle-title">Переклад</span>
            <span class="toggle-price">+1 500 ₽ к стыку</span>
          </button>
          <button type="button" class="toggle-btn" data-key="night" data-price="2500">
            <span class="toggle-title">Ночной выезд</span>
            <span class="toggle-price">+2 500 ₽ к стыку</span>
          </button>
          <button type="button" class="toggle-btn" data-key="weekend" data-price="2500">
            <span class="toggle-title">Выходной день</span>
            <span class="toggle-price">+2 500 ₽ к стыку</span>
          </button>
          <button type="button" class="toggle-btn" data-key="dismantle" data-price="3500">
            <span class="toggle-title">Демонтаж ≤ 30 м</span>
            <span class="toggle-price">+3 500 ₽ к стыку</span>
          </button>
        </div>
      </div>

      <div class="form-group">
        <label for="noteInput">Объект / Примечание</label>
        <input type="text" id="noteInput" placeholder="Например: Сегежа, ЛК №56" />
      </div>

      <div class="live-calc">
        <div class="calc-line">
          <span>Путь (<span id="calcKmRate">4</span> ₽/км):</span>
          <strong id="calcPathSum">0 ₽</strong>
        </div>
        <div class="calc-line">
          <span>Стыки и надбавки:</span>
          <strong id="calcSplicesSum">0 ₽</strong>
        </div>
        <div class="calc-total">
          <span>ИТОГО за выезд (ЗП):</span>
          <span id="calcTotalSalary">0 ₽</span>
        </div>
        <div class="calc-perdiem">
          <span>Суточные (отдельно):</span>
          <span id="calcPerDiem">0 ₽</span>
        </div>
      </div>

      <button type="button" class="btn-submit" id="submitBtn">Сохранить и отправить</button>
    </div>

    <div class="card">
      <div class="card-title">
        <span>Мои записи (локально)</span>
        <button type="button" class="btn-clear" id="clearHistoryBtn">Очистить</button>
      </div>
      <div id="historyList">
        <div class="h-desc">Записей пока нет</div>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/AKfycby8kszA6mBFlA_1UpmRSBczVjkE8PWGBJ2dO5YqJ_w9dYrkmyyO2xXt0zSo6nBREYfK/exec";

    const EMPLOYEES = [
      "Брякотин О.А.",
      "Васильев Е.Р.",
      "Вовченко Н.С.",
      "Карпов А.С.",
      "Малышев П.А.",
      "Мареев И.В.",
      "Пузаков В.А.",
      "Солдатенко Н.Н.",
      "Макушин Н.Н."
    ];

    const SPLICE_PRICES = {
      "": 0,
      "500": 3000,
      "650": 3500,
      "800": 4000,
      "1000": 4500,
      "1200": 5000,
      "1400": 5500,
      "1600": 6000,
      "1800": 6500,
      "2000": 7000
    };

    const toggles = {
      pereklad: false,
      night: false,
      weekend: false,
      dismantle: false
    };

    let maxUserId = "";
    let memoryStorage = {};

    function safeGetItem(key) {
      try {
        return window.localStorage.getItem(key);
      } catch (e) {
        return memoryStorage[key] || null;
      }
    }

    function safeSetItem(key, val) {
      try {
        window.localStorage.setItem(key, val);
      } catch (e) {
        memoryStorage[key] = val;
      }
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.style.display = "block";
      setTimeout(() => { t.style.display = "none"; }, 3200);
    }

    function formatRub(num) {
      return Math.round(num).toLocaleString("ru-RU") + " ₽";
    }

    function initApp() {
      const empSelect = document.getElementById("employeeSelect");
      EMPLOYEES.forEach(name => {
        const opt = document.createElement("option");
        opt.value = name;
        opt.textContent = name;
        empSelect.appendChild(opt);
      });

      const savedEmp = safeGetItem("remtekh_selected_emp");
      if (savedEmp && EMPLOYEES.includes(savedEmp)) {
        empSelect.value = savedEmp;
      }

      const today = new Date();
      const yyyy = today.getFullYear();
      const mm = String(today.getMonth() + 1).padStart(2, "0");
      const dd = String(today.getDate()).padStart(2, "0");
      document.getElementById("tripDate").value = `${yyyy}-${mm}-${dd}`;

      const splicesContainer = document.getElementById("splicesContainer");
      const widths = ["", "500", "650", "800", "1000", "1200", "1400", "1600", "1800", "2000"];
      for (let i = 1; i <= 3; i++) {
        const row = document.createElement("div");
        row.className = "splice-row";

        const selWrap = document.createElement("div");
        selWrap.className = "splice-select-wrap";
        const sel = document.createElement("select");
        sel.id = `w${i}`;
        widths.forEach(w => {
          const o = document.createElement("option");
          o.value = w;
          o.textContent = w ? `${w} мм (${SPLICE_PRICES[w].toLocaleString("ru-RU")} ₽)` : `Лента ${i}: нет`;
          sel.appendChild(o);
        });
        selWrap.appendChild(sel);

        const qtyWrap = document.createElement("div");
        qtyWrap.className = "splice-qty-wrap";
        const qty = document.createElement("input");
        qty.type = "number";
        qty.id = `q${i}`;
        qty.placeholder = "Шт.";
        qty.min = "0";
        qty.inputMode = "numeric";
        qtyWrap.appendChild(qty);

        sel.addEventListener("change", () => {
          if (sel.value && !qty.value) qty.value = "1";
          if (!sel.value) qty.value = "";
          recalculate();
        });
        qty.addEventListener("input", recalculate);

        row.appendChild(selWrap);
        row.appendChild(qtyWrap);
        splicesContainer.appendChild(row);
      }

      document.querySelectorAll(".toggle-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          const key = btn.dataset.key;
          toggles[key] = !toggles[key];
          btn.classList.toggle("active", toggles[key]);
          recalculate();
        });
      });

      document.getElementById("kmInput").addEventListener("input", recalculate);
      document.getElementById("extraInput").addEventListener("input", recalculate);
      empSelect.addEventListener("change", () => {
        safeSetItem("remtekh_selected_emp", empSelect.value);
        renderHistory();
      });

      document.getElementById("submitBtn").addEventListener("click", handleSave);
      document.getElementById("clearHistoryBtn").addEventListener("click", () => {
        safeSetItem("remtekh_trips", "[]");
        renderHistory();
        showToast("Локальная история очищена");
      });

      try {
        if (window.WebApp) {
          window.WebApp.ready();
          if (typeof window.WebApp.expand === "function") {
            window.WebApp.expand();
          }
          const badge = document.getElementById("envBadge");
          badge.textContent = "MAX Mini App";
          badge.classList.add("max-active");

          const user = window.WebApp.initDataUnsafe && window.WebApp.initDataUnsafe.user;
          if (user) {
            maxUserId = String(user.id || "");
            const lastName = (user.last_name || "").trim().toLowerCase();
            if (lastName) {
              const matched = EMPLOYEES.find(e => e.toLowerCase().startsWith(lastName));
              if (matched) {
                empSelect.value = matched;
                safeSetItem("remtekh_selected_emp", matched);
              }
            }
          }
        }
      } catch (e) {}

      recalculate();
      renderHistory();
    }

    function getCalculation() {
      const km = Math.max(0, Number(document.getElementById("kmInput").value) || 0);
      let kmRate = 4;
      if (km >= 600) kmRate = 8;
      else if (km >= 300) kmRate = 6;

      const pathSum = km * kmRate;

      let baseSplices = 0;
      let totalSpliceCount = 0;
      const items = [];

      for (let i = 1; i <= 3; i++) {
        const w = document.getElementById(`w${i}`).value;
        const q = Math.max(0, Number(document.getElementById(`q${i}`).value) || 0);
        if (w && q > 0) {
          baseSplices += (SPLICE_PRICES[w] || 0) * q;
          totalSpliceCount += q;
        }
        items.push({ w, q: q > 0 ? q : "" });
      }

      let bonuses = 0;
      if (toggles.pereklad) bonuses += 1500;
      if (toggles.night) bonuses += 2500;
      if (toggles.weekend) bonuses += 2500;
      if (toggles.dismantle) bonuses += 3500;

      const splicesTotal = baseSplices + bonuses;
      const extraPay = Math.max(0, Number(document.getElementById("extraInput").value) || 0);
      const totalSalary = pathSum + splicesTotal + extraPay;
      const perDiem = km > 299.99 ? 1400 : 0;

      return {
        km,
        kmRate,
        pathSum,
        items,
        totalSpliceCount,
        splicesTotal,
        extraPay,
        totalSalary,
        perDiem
      };
    }

    function recalculate() {
      const c = getCalculation();
      document.getElementById("calcKmRate").textContent = c.kmRate;
      document.getElementById("calcPathSum").textContent = formatRub(c.pathSum);
      document.getElementById("calcSplicesSum").textContent = formatRub(c.splicesTotal);
      document.getElementById("calcTotalSalary").textContent = formatRub(c.totalSalary);
      document.getElementById("calcPerDiem").textContent = formatRub(c.perDiem);
    }

    function formatDisplayDate(isoDate) {
      if (!isoDate || !isoDate.includes("-")) return isoDate;
      const parts = isoDate.split("-");
      return `${parts[2]}.${parts[1]}.${parts[0]}`;
    }

    async function handleSave() {
      const btn = document.getElementById("submitBtn");
      const emp = document.getElementById("employeeSelect").value;
      const rawDate = document.getElementById("tripDate").value;
      const formattedDate = formatDisplayDate(rawDate);
      const note = document.getElementById("noteInput").value.trim();
      const c = getCalculation();

      if (c.km === 0 && c.totalSpliceCount === 0 && c.extraPay === 0 && c.splicesTotal === 0) {
        showToast("Заполните пробег, стыки или доплаты");
        return;
      }

      btn.disabled = true;
      btn.textContent = "Отправка в таблицу...";

      const payload = {
        date: formattedDate,
        employee: emp,
        km: c.km,
        kmRate: c.kmRate,
        pathSum: c.pathSum,
        w1: c.items[0].w,
        q1: c.items[0].q,
        w2: c.items[1].w,
        q2: c.items[1].q,
        w3: c.items[2].w,
        q3: c.items[2].q,
        pereklad: toggles.pereklad ? "+" : "",
        night: toggles.night ? "+" : "",
        weekend: toggles.weekend ? "+" : "",
        dismantle: toggles.dismantle ? "+" : "",
        splicesTotal: c.splicesTotal,
        extraPay: c.extraPay,
        totalSalary: c.totalSalary,
        perDiem: c.perDiem,
        note: note,
        maxUserId: maxUserId
      };

      try {
        await fetch(GOOGLE_SCRIPT_URL, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        });
        showToast("Выезд отправлен в Google Таблицу!");
      } catch (err) {
        showToast("Сохранено локально (ошибка сети)");
      }

      let trips = [];
      try {
        trips = JSON.parse(safeGetItem("remtekh_trips") || "[]");
      } catch (e) {
        trips = [];
      }
      trips.unshift(payload);
      safeSetItem("remtekh_trips", JSON.stringify(trips));

      document.getElementById("kmInput").value = "";
      document.getElementById("extraInput").value = "";
      document.getElementById("noteInput").value = "";
      for (let i = 1; i <= 3; i++) {
        document.getElementById(`w${i}`).value = "";
        document.getElementById(`q${i}`).value = "";
      }
      Object.keys(toggles).forEach(k => toggles[k] = false);
      document.querySelectorAll(".toggle-btn").forEach(b => b.classList.remove("active"));

      recalculate();
      renderHistory();

      btn.disabled = false;
      btn.textContent = "Сохранить и отправить";
    }

    function renderHistory() {
      const emp = document.getElementById("employeeSelect").value;
      let trips = [];
      try {
        trips = JSON.parse(safeGetItem("remtekh_trips") || "[]");
      } catch (e) {
        trips = [];
      }

      const myTrips = trips.filter(t => t.employee === emp);

      let sumSalary = 0;
      let sumPerDiem = 0;
      let sumKm = 0;
      let sumSplices = 0;

      myTrips.forEach(t => {
        sumSalary += Number(t.totalSalary) || 0;
        sumPerDiem += Number(t.perDiem) || 0;
        sumKm += Number(t.km) || 0;
        sumSplices += (Number(t.q1) || 0) + (Number(t.q2) || 0) + (Number(t.q3) || 0);
      });

      document.getElementById("statSalary").textContent = formatRub(sumSalary);
      document.getElementById("statPerDiem").textContent = formatRub(sumPerDiem);
      document.getElementById("statTrips").textContent = `Выездов: ${myTrips.length} | Стыков: ${sumSplices}`;
      document.getElementById("statKm").textContent = `Пробег: ${sumKm} км`;

      const list = document.getElementById("historyList");
      if (myTrips.length === 0) {
        list.innerHTML = '<div class="h-desc">Записей пока нет</div>';
        return;
      }

      list.innerHTML = myTrips.map(t => {
        const flags = [];
        if (t.pereklad === "+") flags.push("Переклад");
        if (t.night === "+") flags.push("Ночь");
        if (t.weekend === "+") flags.push("Выходной");
        if (t.dismantle === "+") flags.push("Демонтаж ≤30м");
        const qTotal = (Number(t.q1) || 0) + (Number(t.q2) || 0) + (Number(t.q3) || 0);
        const sub = `${t.km} км • Стыков: ${qTotal}${flags.length ? " • " + flags.join(", ") : ""}${t.note ? " (" + t.note + ")" : ""}`;

        return `
          <div class="history-item">
            <div class="h-info">
              <div class="h-date">${t.date}</div>
              <div class="h-desc">${sub}</div>
            </div>
            <div class="h-sum">
              <div class="h-zp">${formatRub(t.totalSalary)}</div>
              ${t.perDiem > 0 ? `<div class="h-sut">+ суточные ${formatRub(t.perDiem)}</div>` : ""}
            </div>
          </div>
        `;
      }).join("");
    }

    initApp();
  </script>
</body>
</html>
