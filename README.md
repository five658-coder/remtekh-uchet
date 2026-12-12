[index.html](https://github.com/user-attachments/files/36264910/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Учет выездов — РЕМАТЕХ-ГРУПП</title>
  <!-- Официальная библиотека MAX Bridge -->
  <script src="https://st.max.ru/js/max-web-app.js"></script>
  <style>
    :root {
      --bg: #f3f5f9;
      --card: #ffffff;
      --primary: #2f5597;
      --primary-dark: #1f3c70;
      --teal: #2b7a78;
      --text: #1a1f2c;
      --muted: #64748b;
      --border: #dce3ec;
      --accent-bg: #edf2f8;
      --success: #16a34a;
      --danger: #dc2626;
      --radius: 14px;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      margin: 0;
      padding: 12px 12px 96px 12px;
      background-color: var(--bg);
      color: var(--text);
      font-size: 15px;
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }

    .header h1 {
      font-size: 18px;
      margin: 0;
      color: var(--primary-dark);
    }

    .badge {
      font-size: 12px;
      background: var(--accent-bg);
      color: var(--primary);
      padding: 4px 10px;
      border-radius: 20px;
      font-weight: 600;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }

    .kpi-card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 10px 12px;
      border: 1px solid var(--border);
    }

    .kpi-card.highlight {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .kpi-card.teal {
      background: var(--teal);
      color: #fff;
      border-color: var(--teal);
    }

    .kpi-label {
      font-size: 11px;
      opacity: 0.85;
      margin-bottom: 2px;
      text-transform: uppercase;
      letter-spacing: 0.3px;
    }

    .kpi-val {
      font-size: 18px;
      font-weight: 700;
    }

    .tabs {
      display: flex;
      background: #e2e8f0;
      padding: 4px;
      border-radius: 12px;
      margin-bottom: 12px;
    }

    .tab-btn {
      flex: 1;
      border: none;
      background: transparent;
      padding: 10px;
      font-size: 14px;
      font-weight: 600;
      border-radius: 9px;
      color: var(--muted);
      cursor: pointer;
    }

    .tab-btn.active {
      background: var(--card);
      color: var(--primary-dark);
      box-shadow: 0 1px 3px rgba(0,0,0,0.08);
    }

    .section {
      display: none;
    }

    .section.active {
      display: block;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 14px;
      margin-bottom: 12px;
      border: 1px solid var(--border);
    }

    .card-title {
      font-size: 14px;
      font-weight: 700;
      color: var(--primary-dark);
      margin: 0 0 10px 0;
    }

    .row-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .field {
      margin-bottom: 10px;
    }

    .field:last-child {
      margin-bottom: 0;
    }

    label {
      display: block;
      font-size: 12px;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 5px;
    }

    select, input[type="number"], input[type="date"], input[type="text"] {
      width: 100%;
      height: 44px;
      padding: 0 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #fff;
      font-size: 15px;
      color: var(--text);
      outline: none;
    }

    select:focus, input:focus {
      border-color: var(--primary);
    }

    .splice-row {
      display: grid;
      grid-template-columns: 1.4fr 0.8fr auto;
      gap: 8px;
      align-items: center;
      margin-bottom: 8px;
      background: #f8fafc;
      padding: 8px;
      border-radius: 10px;
      border: 1px solid var(--border);
    }

    .btn-icon {
      width: 38px;
      height: 38px;
      border-radius: 9px;
      border: none;
      background: #fee2e2;
      color: var(--danger);
      font-size: 18px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-add {
      width: 100%;
      height: 40px;
      border-radius: 10px;
      border: 1px dashed var(--primary);
      background: var(--accent-bg);
      color: var(--primary-dark);
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
    }

    .toggle-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .toggle-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1.5px solid var(--border);
      background: #fff;
      cursor: pointer;
      user-select: none;
    }

    .toggle-item.checked {
      border-color: var(--primary);
      background: var(--accent-bg);
    }

    .toggle-info {
      display: flex;
      flex-direction: column;
    }

    .toggle-name {
      font-size: 13px;
      font-weight: 700;
    }

    .toggle-price {
      font-size: 11px;
      color: var(--muted);
    }

    .toggle-badge {
      width: 24px;
      height: 24px;
      border-radius: 6px;
      border: 1.5px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      font-size: 14px;
      color: transparent;
    }

    .toggle-item.checked .toggle-badge {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }

    .preview-box {
      background: var(--accent-bg);
      border-radius: 12px;
      padding: 12px;
      border: 1px solid #cbd5e1;
    }

    .preview-line {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      margin-bottom: 5px;
      color: var(--muted);
    }

    .preview-total {
      display: flex;
      justify-content: space-between;
      font-size: 16px;
      font-weight: 700;
      color: var(--primary-dark);
      border-top: 1px solid #cbd5e1;
      padding-top: 8px;
      margin-top: 6px;
    }

    .preview-perdiem {
      display: flex;
      justify-content: space-between;
      font-size: 14px;
      font-weight: 700;
      color: var(--teal);
      margin-top: 6px;
    }

    .bottom-bar {
      position: fixed;
      left: 0;
      right: 0;
      bottom: 0;
      background: var(--card);
      padding: 10px 12px;
      border-top: 1px solid var(--border);
      display: flex;
      gap: 8px;
      z-index: 100;
    }

    .btn-submit {
      flex: 1;
      height: 48px;
      border-radius: 12px;
      border: none;
      background: var(--primary);
      color: #fff;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-submit:disabled {
      opacity: 0.6;
    }

    .history-item {
      background: var(--card);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 8px;
      border: 1px solid var(--border);
    }

    .history-top {
      display: flex;
      justify-content: space-between;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .history-meta {
      font-size: 12px;
      color: var(--muted);
      line-height: 1.4;
    }

    .status-pill {
      display: inline-block;
      font-size: 11px;
      padding: 2px 8px;
      border-radius: 6px;
      margin-top: 6px;
      font-weight: 600;
    }

    .status-ok {
      background: #dcfce7;
      color: #166534;
    }

    .status-local {
      background: #fef3c7;
      color: #92400e;
    }

    .warn-banner {
      background: #fef2f2;
      border: 1px solid #fecaca;
      color: #991b1b;
      padding: 10px 12px;
      border-radius: 12px;
      font-size: 12px;
      margin-bottom: 12px;
      display: none;
    }

    .toast {
      position: fixed;
      top: 14px;
      left: 12px;
      right: 12px;
      background: #1e293b;
      color: #fff;
      padding: 12px 16px;
      border-radius: 12px;
      font-size: 14px;
      font-weight: 600;
      text-align: center;
      z-index: 999;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s;
    }

    .toast.show {
      opacity: 1;
    }
  </style>
</head>
<body>

  <div id="toast" class="toast"></div>

  <div class="header">
    <h1>Учет выездов</h1>
    <span class="badge" id="maxUserBadge">MAX Mini App</span>
  </div>

  <!-- Предупреждение, если не вставлена ссылка Google Apps Script -->
  <div id="configWarning" class="warn-banner">
    <strong>Внимание:</strong> Ссылка на Google Таблицу (<code>GOOGLE_SCRIPT_URL</code>) еще не указана в коде. Данные будут сохраняться только на телефоне до настройки ссылки.
  </div>

  <!-- Сводка за выбранный месяц -->
  <div class="kpi-grid">
    <div class="kpi-card highlight">
      <div class="kpi-label">Зарплата за месяц</div>
      <div class="kpi-val" id="kpiSalary">0 ₽</div>
    </div>
    <div class="kpi-card teal">
      <div class="kpi-label">Суточные (&gt;299,99 км)</div>
      <div class="kpi-val" id="kpiPerDiem">0 ₽</div>
    </div>
    <div class="kpi-card">
      <div class="kpi-label">Выездов / Пробег</div>
      <div class="kpi-val" id="kpiTripsKm">0 / 0 км</div>
    </div>
    <div class="kpi-card">
      <div class="kpi-label">Всего стыков</div>
      <div class="kpi-val" id="kpiSplices">0 шт.</div>
    </div>
  </div>

  <!-- Переключатель экранов -->
  <div class="tabs">
    <button type="button" class="tab-btn active" onclick="switchTab('form', this)">Новый выезд</button>
    <button type="button" class="tab-btn" onclick="switchTab('history', this)">История (<span id="histCount">0</span>)</button>
  </div>

  <!-- ЭКРАН 1: ФОРМА ВВОДА ВЫЕЗДА -->
  <div id="tab-form" class="section active">
    <div class="card">
      <div class="card-title">1. Сотрудник и маршрут</div>
      <div class="field">
        <label for="employeeSelect">Сотрудник</label>
        <select id="employeeSelect" onchange="onEmployeeChange()">
          <option value="Брякотин О.А.">Брякотин О.А.</option>
          <option value="Васильев Е.Р.">Васильев Е.Р.</option>
          <option value="Вовченко Н.С.">Вовченко Н.С.</option>
          <option value="Карпов А.С.">Карпов А.С.</option>
          <option value="Малышев П.А.">Малышев П.А.</option>
          <option value="Мареев И.В.">Мареев И.В.</option>
          <option value="Пузаков В.А.">Пузаков В.А.</option>
          <option value="Солдатенко Н.Н.">Солдатенко Н.Н.</option>
          <option value="Макушин Н.Н.">Макушин Н.Н.</option>
        </select>
      </div>
      <div class="row-2">
        <div class="field">
          <label for="tripDate">Дата выезда</label>
          <input type="date" id="tripDate" onchange="recalc()" />
        </div>
        <div class="field">
          <label for="kmInput">Пробег (КМ)</label>
          <input type="number" id="kmInput" inputmode="decimal" placeholder="0" min="0" step="1" oninput="recalc()" />
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">2. Стыковка ленты (до 3 позиций)</div>
      <div id="splicesContainer"></div>
      <button type="button" class="btn-add" id="addSpliceBtn" onclick="addSpliceRow()">+ Добавить ширину стыка</button>
    </div>

    <div class="card">
      <div class="card-title">3. Условия и доплаты (+)</div>
      <div class="toggle-grid">
        <div class="toggle-item" id="tog-pereklad" onclick="toggleBonus('pereklad')">
          <div class="toggle-info">
            <span class="toggle-name">Переклад</span>
            <span class="toggle-price">+1 500 ₽</span>
          </div>
          <div class="toggle-badge">+</div>
        </div>
        <div class="toggle-item" id="tog-night" onclick="toggleBonus('night')">
          <div class="toggle-info">
            <span class="toggle-name">Ночные</span>
            <span class="toggle-price">+2 500 ₽</span>
          </div>
          <div class="toggle-badge">+</div>
        </div>
        <div class="toggle-item" id="tog-weekend" onclick="toggleBonus('weekend')">
          <div class="toggle-info">
            <span class="toggle-name">Выходной</span>
            <span class="toggle-price">+2 500 ₽</span>
          </div>
          <div class="toggle-badge">+</div>
        </div>
        <div class="toggle-item" id="tog-dismantle" onclick="toggleBonus('dismantle')">
          <div class="toggle-info">
            <span class="toggle-name">Демонтаж ≤30м</span>
            <span class="toggle-price">+3 500 ₽</span>
          </div>
          <div class="toggle-badge">+</div>
        </div>
      </div>

      <div class="row-2" style="margin-top: 10px;">
        <div class="field">
          <label for="extraPay">Прочие доплаты, ₽</label>
          <input type="number" id="extraPay" inputmode="numeric" placeholder="0" min="0" oninput="recalc()" />
        </div>
        <div class="field">
          <label for="noteInput">Объект / Заметка</label>
          <input type="text" id="noteInput" placeholder="Например: ЛК №56" />
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Предварительный расчет</div>
      <div class="preview-box">
        <div class="preview-line">
          <span>Оплата пути (<span id="prevRate">0</span> ₽/км):</span>
          <strong id="prevPath">0 ₽</strong>
        </div>
        <div class="preview-line">
          <span>Стыки + надбавки (+):</span>
          <strong id="prevSplices">0 ₽</strong>
        </div>
        <div class="preview-line">
          <span>Прочие доплаты:</span>
          <strong id="prevExtra">0 ₽</strong>
        </div>
        <div class="preview-total">
          <span>ИТОГО за выезд (ЗП):</span>
          <span id="prevTotal">0 ₽</span>
        </div>
        <div class="preview-perdiem">
          <span>Суточные (&gt;299,99 км):</span>
          <span id="prevPerDiem">0 ₽</span>
        </div>
      </div>
    </div>
  </div>

  <!-- ЭКРАН 2: ИСТОРИЯ ВЫЕЗДОВ СОТРУДНИКА -->
  <div id="tab-history" class="section">
    <div id="historyList"></div>
  </div>

  <!-- НИЖНЯЯ ПАНЕЛЬ ДЕЙСТВИЯ -->
  <div class="bottom-bar" id="bottomBar">
    <button type="button" class="btn-submit" id="saveBtn" onclick="saveTrip()">Сохранить и отправить</button>
  </div>

  <script>
    // =========================================================================
    // НАСТРОЙКА: Вставьте сюда URL веб-приложения Google Apps Script
    // =========================================================================
    const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/library/d/1QyjMOQM5mgTF9YqmrWpBBit6TVrDiCYojXqUrMR1iWiu2bMx5TWy8Eir/1";

    const SPLICE_RATES = {
      500: 3000,
      650: 3500,
      800: 4000,
      1000: 4500,
      1200: 5000,
      1400: 5500,
      1600: 6000,
      1800: 6500,
      2000: 7000
    };

    const BONUS_RATES = {
      pereklad: 1500,
      night: 2500,
      weekend: 2500,
      dismantle: 3500
    };

    const PER_DIEM_THRESHOLD = 299.99;
    const PER_DIEM_AMOUNT = 1300;

    let bonuses = {
      pereklad: false,
      night: false,
      weekend: false,
      dismantle: false
    };

    let splices = [
      { width: 800, qty: 1 }
    ];

    // Безопасная работа с localStorage (не падает в песочницах и приватном режиме)
    const memoryStorage = {};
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

    // Безопасная инициализация MAX Bridge
    let maxUser = null;
    function getMaxApp() {
      try {
        return window.WebApp || null;
      } catch (e) {
        return null;
      }
    }

    function initMaxBridge() {
      const app = getMaxApp();
      if (!app) return;
      try {
        if (typeof app.ready === "function") app.ready();
        if (typeof app.expand === "function") app.expand();
        if (app.initDataUnsafe && app.initDataUnsafe.user) {
          maxUser = app.initDataUnsafe.user;
          const fullName = [maxUser.last_name, maxUser.first_name].filter(Boolean).join(" ");
          if (fullName) {
            document.getElementById("maxUserBadge").textContent = fullName;
            autoSelectEmployeeByLastName(maxUser.last_name);
          }
        }
      } catch (e) {
        console.warn("MAX Bridge init skipped:", e);
      }
    }

    function autoSelectEmployeeByLastName(lastName) {
      if (!lastName) return;
      const select = document.getElementById("employeeSelect");
      const cleanLast = lastName.trim().toLowerCase();
      for (let i = 0; i < select.options.length; i++) {
        if (select.options[i].value.toLowerCase().startsWith(cleanLast)) {
          select.selectedIndex = i;
          safeSetItem("remtekh_selected_emp", select.value);
          break;
        }
      }
    }

    function triggerHaptic(type) {
      const app = getMaxApp();
      try {
        if (app && app.HapticFeedback) {
          if (type === "success") {
            app.HapticFeedback.notificationOccurred("success");
          } else {
            app.HapticFeedback.impactOccurred(type || "light");
          }
        }
      } catch (e) {}
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 2600);
    }

    function formatMoney(num) {
      return Math.round(num).toLocaleString("ru-RU") + " ₽";
    }

    function getKmRate(km) {
      if (km <= 0) return 0;
      if (km < 300) return 4;
      if (km < 600) return 6;
      return 8;
    }

    function renderSplices() {
      const container = document.getElementById("splicesContainer");
      container.innerHTML = "";
      splices.forEach((item, idx) => {
        const row = document.createElement("div");
        row.className = "splice-row";

        const sel = document.createElement("select");
        Object.keys(SPLICE_RATES).forEach(w => {
          const opt = document.createElement("option");
          opt.value = w;
          opt.textContent = `${w} мм (${SPLICE_RATES[w].toLocaleString("ru-RU")} ₽)`;
          if (Number(w) === Number(item.width)) opt.selected = true;
          sel.appendChild(opt);
        });
        sel.onchange = (e) => {
          splices[idx].width = Number(e.target.value);
          recalc();
        };

        const qtyInp = document.createElement("input");
        qtyInp.type = "number";
        qtyInp.inputMode = "numeric";
        qtyInp.min = 1;
        qtyInp.max = 20;
        qtyInp.value = item.qty;
        qtyInp.placeholder = "Шт";
        qtyInp.oninput = (e) => {
          splices[idx].qty = Math.max(0, Number(e.target.value) || 0);
          recalc();
        };

        const delBtn = document.createElement("button");
        delBtn.type = "button";
        delBtn.className = "btn-icon";
        delBtn.textContent = "×";
        delBtn.onclick = () => {
          splices.splice(idx, 1);
          triggerHaptic("light");
          renderSplices();
          recalc();
        };

        row.appendChild(sel);
        row.appendChild(qtyInp);
        row.appendChild(delBtn);
        container.appendChild(row);
      });

      document.getElementById("addSpliceBtn").style.display = splices.length >= 3 ? "none" : "block";
    }

    function addSpliceRow() {
      if (splices.length >= 3) return;
      splices.push({ width: 1000, qty: 1 });
      triggerHaptic("light");
      renderSplices();
      recalc();
    }

    function toggleBonus(key) {
      bonuses[key] = !bonuses[key];
      const el = document.getElementById("tog-" + key);
      if (bonuses[key]) {
        el.classList.add("checked");
      } else {
        el.classList.remove("checked");
      }
      triggerHaptic("light");
      recalc();
    }

    function calculateCurrent() {
      const km = Math.max(0, Number(document.getElementById("kmInput").value) || 0);
      const kmRate = getKmRate(km);
      const pathSum = km * kmRate;

      let splicesBaseSum = 0;
      let totalSpliceCount = 0;
      splices.forEach(s => {
        const rate = SPLICE_RATES[s.width] || 0;
        const q = Number(s.qty) || 0;
        splicesBaseSum += rate * q;
        totalSpliceCount += q;
      });

      let bonusesSum = 0;
      if (bonuses.pereklad) bonusesSum += BONUS_RATES.pereklad;
      if (bonuses.night) bonusesSum += BONUS_RATES.night;
      if (bonuses.weekend) bonusesSum += BONUS_RATES.weekend;
      if (bonuses.dismantle) bonusesSum += BONUS_RATES.dismantle;

      const splicesTotalWithBonuses = splicesBaseSum + bonusesSum;
      const extraPay = Math.max(0, Number(document.getElementById("extraPay").value) || 0);
      const totalSalary = pathSum + splicesTotalWithBonuses + extraPay;
      const perDiem = km > PER_DIEM_THRESHOLD ? PER_DIEM_AMOUNT : 0;

      return {
        km,
        kmRate,
        pathSum,
        splicesTotalWithBonuses,
        totalSpliceCount,
        extraPay,
        totalSalary,
        perDiem
      };
    }

    function recalc() {
      const calc = calculateCurrent();
      document.getElementById("prevRate").textContent = calc.kmRate;
      document.getElementById("prevPath").textContent = formatMoney(calc.pathSum);
      document.getElementById("prevSplices").textContent = formatMoney(calc.splicesTotalWithBonuses);
      document.getElementById("prevExtra").textContent = formatMoney(calc.extraPay);
      document.getElementById("prevTotal").textContent = formatMoney(calc.totalSalary);
      document.getElementById("prevPerDiem").textContent = formatMoney(calc.perDiem);
    }

    function getStorageKey(emp) {
      const d = new Date();
      const ym = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}`;
      return `remtekh_trips_${ym}_${emp}`;
    }

    function loadHistory() {
      const emp = document.getElementById("employeeSelect").value;
      const raw = safeGetItem(getStorageKey(emp));
      if (!raw) return [];
      try {
        return JSON.parse(raw);
      } catch (e) {
        return [];
      }
    }

    function saveHistory(list) {
      const emp = document.getElementById("employeeSelect").value;
      safeSetItem(getStorageKey(emp), JSON.stringify(list));
    }

    function updateDashboard() {
      const list = loadHistory();
      let sumSalary = 0;
      let sumPerDiem = 0;
      let sumKm = 0;
      let sumSplices = 0;

      list.forEach(item => {
        sumSalary += Number(item.totalSalary) || 0;
        sumPerDiem += Number(item.perDiem) || 0;
        sumKm += Number(item.km) || 0;
        sumSplices += Number(item.totalSpliceCount) || 0;
      });

      document.getElementById("kpiSalary").textContent = formatMoney(sumSalary);
      document.getElementById("kpiPerDiem").textContent = formatMoney(sumPerDiem);
      document.getElementById("kpiTripsKm").textContent = `${list.length} / ${sumKm} км`;
      document.getElementById("kpiSplices").textContent = `${sumSplices} шт.`;
      document.getElementById("histCount").textContent = list.length;

      renderHistoryList(list);
    }

    function renderHistoryList(list) {
      const container = document.getElementById("historyList");
      if (!list.length) {
        container.innerHTML = '<div class="card" style="text-align:center;color:var(--muted);">В этом месяце записей пока нет.</div>';
        return;
      }

      container.innerHTML = "";
      list.slice().reverse().forEach(item => {
        const div = document.createElement("div");
        div.className = "history-item";

        const flags = [];
        if (item.pereklad === "+") flags.push("Переклад");
        if (item.night === "+") flags.push("Ночные");
        if (item.weekend === "+") flags.push("Выходной");
        if (item.dismantle === "+") flags.push("Демонтаж ≤30м");

        const statusHtml = item.synced
          ? '<span class="status-pill status-ok">✓ Отправлено в таблицу</span>'
          : '<span class="status-pill status-local">Сохранено локально</span>';

        div.innerHTML = `
          <div class="history-top">
            <span>${item.dateFormatted} • ${item.km} км</span>
            <span style="color:var(--primary-dark)">${formatMoney(item.totalSalary)}</span>
          </div>
          <div class="history-meta">
            Стыки: ${item.splicesSummary || "нет"} ${flags.length ? "• " + flags.join(", ") : ""}<br/>
            ${item.perDiem > 0 ? "Суточные: <strong>" + formatMoney(item.perDiem) + "</strong> • " : ""}
            ${item.note ? "Объект: " + item.note : ""}
          </div>
          ${statusHtml}
        `;
        container.appendChild(div);
      });
    }

    async function saveTrip() {
      const emp = document.getElementById("employeeSelect").value;
      const dateVal = document.getElementById("tripDate").value;
      if (!dateVal) {
        showToast("Укажите дату выезда");
        return;
      }

      const calc = calculateCurrent();
      if (calc.km === 0 && calc.totalSpliceCount === 0 && calc.extraPay === 0) {
        showToast("Заполните пробег или количество стыков");
        return;
      }

      const btn = document.getElementById("saveBtn");
      btn.disabled = true;
      btn.textContent = "Отправка...";

      const parts = dateVal.split("-");
      const dateFormatted = parts.length === 3 ? `${parts[2]}.${parts[1]}.${parts[0]}` : dateVal;

      const s1 = splices[0] || { width: "", qty: "" };
      const s2 = splices[1] || { width: "", qty: "" };
      const s3 = splices[2] || { width: "", qty: "" };

      const splicesSummary = splices
        .filter(s => s.qty > 0)
        .map(s => `${s.width}мм×${s.qty}`)
        .join(", ");

      const app = getMaxApp();
      const payload = {
        date: dateFormatted,
        employee: emp,
        km: calc.km,
        kmRate: calc.kmRate,
        pathSum: calc.pathSum,
        w1: s1.width, q1: s1.qty,
        w2: s2.width, q2: s2.qty,
        w3: s3.width, q3: s3.qty,
        pereklad: bonuses.pereklad ? "+" : "",
        night: bonuses.night ? "+" : "",
        weekend: bonuses.weekend ? "+" : "",
        dismantle: bonuses.dismantle ? "+" : "",
        splicesTotal: calc.splicesTotalWithBonuses,
        extraPay: calc.extraPay,
        totalSalary: calc.totalSalary,
        perDiem: calc.perDiem,
        note: document.getElementById("noteInput").value.trim(),
        maxUserId: maxUser ? String(maxUser.id) : "",
        initData: app && app.initData ? app.initData : ""
      };

      let synced = false;
      const isUrlConfigured = GOOGLE_SCRIPT_URL && GOOGLE_SCRIPT_URL.indexOf("https://script.google.com/") === 0;

      if (isUrlConfigured) {
        try {
          await fetch(GOOGLE_SCRIPT_URL, {
            method: "POST",
            mode: "no-cors",
            headers: { "Content-Type": "text/plain;charset=utf-8" },
            body: JSON.stringify(payload)
          });
          synced = true;
        } catch (err) {
          console.error("Sync error:", err);
        }
      }

      const history = loadHistory();
      history.push({
        ...payload,
        dateFormatted,
        totalSpliceCount: calc.totalSpliceCount,
        splicesSummary,
        synced
      });
      saveHistory(history);

      triggerHaptic("success");
      showToast(synced ? "Выезд отправлен в таблицу!" : "Сохранено в историю (ссылка не задана)");

      document.getElementById("kmInput").value = "";
      document.getElementById("extraPay").value = "";
      document.getElementById("noteInput").value = "";
      splices = [{ width: 800, qty: 1 }];
      bonuses = { pereklad: false, night: false, weekend: false, dismantle: false };
      ["pereklad", "night", "weekend", "dismantle"].forEach(k => {
        document.getElementById("tog-" + k).classList.remove("checked");
      });

      renderSplices();
      recalc();
      updateDashboard();

      btn.disabled = false;
      btn.textContent = "Сохранить и отправить";
    }

    function switchTab(tabName, btnEl) {
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      btnEl.classList.add("active");

      document.querySelectorAll(".section").forEach(s => s.classList.remove("active"));
      document.getElementById("tab-" + tabName).classList.add("active");

      document.getElementById("bottomBar").style.display = tabName === "form" ? "flex" : "none";
      triggerHaptic("light");
    }

    function onEmployeeChange() {
      const emp = document.getElementById("employeeSelect").value;
      safeSetItem("remtekh_selected_emp", emp);
      updateDashboard();
    }

    function bootstrap() {
      const today = new Date().toISOString().split("T")[0];
      const dateInp = document.getElementById("tripDate");
      if (dateInp && !dateInp.value) dateInp.value = today;

      const isUrlConfigured = GOOGLE_SCRIPT_URL && GOOGLE_SCRIPT_URL.indexOf("https://script.google.com/") === 0;
      if (!isUrlConfigured) {
        document.getElementById("configWarning").style.display = "block";
      }

      const savedEmp = safeGetItem("remtekh_selected_emp");
      if (savedEmp) {
        document.getElementById("employeeSelect").value = savedEmp;
      }

      initMaxBridge();
      renderSplices();
      recalc();
      updateDashboard();
    }

    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", bootstrap);
    } else {
      bootstrap();
    }
  </script>
</body>
</html>
