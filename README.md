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
      --admin: #7e22ce;
      --admin-light: #faf5ff;
      --director: #b45309;
      --director-light: #fffbeb;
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

    .user-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #fff;
      border: 1px solid #cbd5e1;
      border-radius: 10px;
      padding: 8px 12px;
      margin-bottom: 10px;
      gap: 8px;
    }

    .user-bar.admin-bar {
      background: var(--admin-light);
      border-color: #d8b4fe;
    }

    .user-bar.director-bar {
      background: var(--director-light);
      border-color: #fde68a;
    }

    .user-name {
      font-size: 14px;
      font-weight: 700;
      color: var(--text);
    }

    .user-bar.admin-bar .user-name {
      color: var(--admin);
    }

    .user-bar.director-bar .user-name {
      color: var(--director);
    }

    .user-sub {
      font-size: 11px;
      color: #16a34a;
      font-weight: 600;
    }

    .user-bar.admin-bar .user-sub {
      color: #6b21a8;
    }

    .user-bar.director-bar .user-sub {
      color: #92400e;
    }

    .btn-logout {
      background: #fee2e2;
      color: #b91c1c;
      border: none;
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      flex-shrink: 0;
    }

    .auth-card {
      background: #fff;
      border-radius: 14px;
      padding: 20px 16px;
      border: 1px solid #cbd5e1;
      text-align: center;
      margin-top: 20px;
    }

    .auth-title {
      font-size: 17px;
      font-weight: 800;
      color: var(--primary);
      margin-bottom: 6px;
    }

    .auth-desc {
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 16px;
    }

    .pin-input {
      width: 100%;
      height: 50px;
      font-size: 24px;
      font-weight: 800;
      letter-spacing: 8px;
      text-align: center;
      border: 2px solid var(--primary);
      border-radius: 12px;
      margin-bottom: 12px;
      outline: none;
      background: #f8fafc;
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
      gap: 8px;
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

    .photo-box {
      border: 1.5px dashed #94a3b8;
      border-radius: 10px;
      padding: 10px;
      background: #f8fafc;
      text-align: center;
    }

    .btn-photo {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      width: 100%;
      height: 40px;
      background: #fff;
      border: 1px solid var(--primary);
      color: var(--primary);
      border-radius: 9px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    .photo-preview-wrap {
      margin-top: 8px;
      position: relative;
      display: inline-block;
      max-width: 100%;
    }

    .photo-preview-wrap img {
      max-width: 100%;
      max-height: 150px;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      display: block;
    }

    .btn-remove-photo {
      margin-top: 6px;
      background: #fee2e2;
      color: #b91c1c;
      border: none;
      border-radius: 6px;
      padding: 4px 10px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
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

    .btn-refresh {
      background: #eff6ff;
      color: var(--primary);
      border: 1px solid #bfdbfe;
      border-radius: 8px;
      padding: 4px 9px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
      flex-shrink: 0;
    }

    .admin-filter {
      margin-bottom: 8px;
    }

    .table-wrap {
      width: 100%;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      border: 1px solid #e2e8f0;
      border-radius: 8px;
    }

    table.personal-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      text-align: left;
    }

    table.personal-table th {
      background: #f8fafc;
      color: #475569;
      font-weight: 700;
      padding: 8px 7px;
      border-bottom: 1px solid #cbd5e1;
      white-space: nowrap;
    }

    table.personal-table td {
      padding: 8px 7px;
      border-bottom: 1px solid #f1f5f9;
      vertical-align: top;
    }

    table.personal-table tr:last-child td {
      border-bottom: none;
    }

    .td-num {
      text-align: right;
      white-space: nowrap;
      font-weight: 700;
    }

    .td-zp { color: var(--primary); }
    .td-sut { color: var(--accent); font-size: 11px; }

    .photo-link {
      display: inline-block;
      margin-top: 3px;
      font-size: 11px;
      font-weight: 700;
      color: #0284c7;
      text-decoration: none;
      background: #e0f2fe;
      padding: 2px 6px;
      border-radius: 5px;
    }

    .hidden { display: none !important; }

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

    <!-- ЭКРАН АВТОРИЗАЦИИ ПО ПИН-КОДУ -->
    <div id="authScreen" class="auth-card hidden">
      <div class="auth-title">Вход в личный кабинет</div>
      <div class="auth-desc">Введите ваш персональный ПИН-код или код руководителя.</div>
      <input type="password" id="pinInput" class="pin-input" maxlength="6" placeholder="••••" inputmode="numeric" />
      <button type="button" class="btn-submit" id="loginBtn">Войти</button>
    </div>

    <!-- ЭКРАН ЗАГРУЗКИ -->
    <div id="loadingScreen" class="auth-card">
      <div class="auth-title">Проверка доступа...</div>
      <div class="auth-desc">Синхронизация с сервером ООО «РЕМАТЕХ-ГРУПП»</div>
    </div>

    <!-- ОСНОВНОЙ КАБИНЕТ -->
    <div id="mainScreen" class="hidden">
      <div class="user-bar" id="userBar">
        <div>
          <div class="user-name" id="currentEmployeeName">—</div>
          <div class="user-sub" id="userSubTitle">Персональный доступ подтвержден</div>
        </div>
        <button type="button" class="btn-logout" id="logoutBtn">Выйти / ПИН</button>
      </div>

      <div class="summary-grid">
        <div class="stat-card salary">
          <div class="stat-label" id="statSalaryLabel">Моя ЗП (месяц)</div>
          <div class="stat-value" id="statSalary">0 ₽</div>
          <div class="stat-sub" id="statTrips">Выездов: 0 | Стыков: 0</div>
        </div>
        <div class="stat-card perdiem">
          <div class="stat-label">Суточные (&gt;299,99 км)</div>
          <div class="stat-value" id="statPerDiem">0 ₽</div>
          <div class="stat-sub" id="statKm">Пробег: 0 км</div>
        </div>
      </div>

      <!-- КАРТОЧКА ВВОДА ВЫЕЗДА (СКРЫТА ДЛЯ ДИРЕКТОРА 7777) -->
      <div class="card" id="entryFormCard">
        <div class="card-title" id="formCardTitle">Записать мой выезд</div>

        <!-- ВЫБОР СОТРУДНИКА (ТОЛЬКО ДЛЯ АДМИНА 0102) -->
        <div class="form-group hidden" id="adminEmpSelectGroup">
          <label for="adminEmpSelect">Сотрудник (за кого вносится запись)</label>
          <select id="adminEmpSelect">
            <option value="">— Выберите сотрудника —</option>
          </select>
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

        <div class="form-group">
          <label>Фотоотчет выезда (опционально)</label>
          <div class="photo-box">
            <input type="file" id="photoFileInput" accept="image/*" class="hidden" />
            <button type="button" class="btn-photo" id="pickPhotoBtn">📷 Прикрепить фото / Снять</button>
            <div id="photoPreviewWrap" class="photo-preview-wrap hidden">
              <img id="photoPreviewImg" src="" alt="Предпросмотр" />
              <div>
                <button type="button" class="btn-remove-photo" id="removePhotoBtn">Удалить фото</button>
              </div>
            </div>
          </div>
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
          <span id="tableCardTitle">Моя таблица выездов</span>
          <button type="button" class="btn-refresh" id="refreshBtn">Обновить</button>
        </div>

        <!-- ФИЛЬТР ПО СОТРУДНИКУ ДЛЯ АДМИНА И ДИРЕКТОРА -->
        <div class="admin-filter hidden" id="adminFilterWrap">
          <select id="adminFilterEmp">
            <option value="ALL">Все сотрудники бригады</option>
          </select>
        </div>

        <div class="table-wrap">
          <table class="personal-table">
            <thead>
              <tr>
                <th>Дата</th>
                <th id="thEmpCol" class="hidden">Сотрудник</th>
                <th>КМ / Стыки</th>
                <th>Условия / Фото</th>
                <th style="text-align:right;">Начислено</th>
              </tr>
            </thead>
            <tbody id="personalTableBody">
              <tr><td colspan="5" style="color:#64748b; text-align:center; padding:14px;">Загрузка записей...</td></tr>
            </tbody>
          </table>
        </div>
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
      "Макушин Н.Н.",
      "Стадниченко Н.С."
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
    let authPin = "";
    let currentRole = "employee";
    let currentEmployee = "";
    let cachedTrips = [];
    let compressedPhotoBase64 = "";
    let compressedPhotoName = "";
    let memoryStorage = {};

    function safeGetItem(key) {
      try { return window.localStorage.getItem(key); } catch (e) { return memoryStorage[key] || null; }
    }

    function safeSetItem(key, val) {
      try { window.localStorage.setItem(key, val); } catch (e) { memoryStorage[key] = val; }
    }

    function safeRemoveItem(key) {
      try { window.localStorage.removeItem(key); } catch (e) { delete memoryStorage[key]; }
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.style.display = "block";
      setTimeout(() => { t.style.display = "none"; }, 3400);
    }

    function formatRub(num) {
      return Math.round(num).toLocaleString("ru-RU") + " ₽";
    }

    function showScreen(screenId) {
      document.getElementById("loadingScreen").classList.add("hidden");
      document.getElementById("authScreen").classList.add("hidden");
      document.getElementById("mainScreen").classList.add("hidden");
      document.getElementById(screenId).classList.remove("hidden");
    }

    function compressImageFile(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = function(event) {
          const img = new Image();
          img.onload = function() {
            const maxDim = 1200;
            let width = img.width;
            let height = img.height;
            if (width > maxDim || height > maxDim) {
              if (width > height) {
                height = Math.round((height * maxDim) / width);
                width = maxDim;
              } else {
                width = Math.round((width * maxDim) / height);
                height = maxDim;
              }
            }
            const canvas = document.createElement("canvas");
            canvas.width = width;
            canvas.height = height;
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, width, height);
            const dataUrl = canvas.toDataURL("image/jpeg", 0.72);
            resolve(dataUrl);
          };
          img.onerror = reject;
          img.src = event.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    async function initApp() {
      const today = new Date();
      const yyyy = today.getFullYear();
      const mm = String(today.getMonth() + 1).padStart(2, "0");
      const dd = String(today.getDate()).padStart(2, "0");
      document.getElementById("tripDate").value = `${yyyy}-${mm}-${dd}`;

      const adminEmpSelect = document.getElementById("adminEmpSelect");
      const adminFilterEmp = document.getElementById("adminFilterEmp");
      EMPLOYEES.forEach(emp => {
        const opt1 = document.createElement("option");
        opt1.value = emp;
        opt1.textContent = emp;
        adminEmpSelect.appendChild(opt1);

        const opt2 = document.createElement("option");
        opt2.value = emp;
        opt2.textContent = emp;
        adminFilterEmp.appendChild(opt2);
      });

      adminFilterEmp.addEventListener("change", () => {
        renderPersonalTable(cachedTrips);
      });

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

      const photoInput = document.getElementById("photoFileInput");
      document.getElementById("pickPhotoBtn").addEventListener("click", () => photoInput.click());
      photoInput.addEventListener("change", async (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        try {
          showToast("Сжатие фото...");
          compressedPhotoBase64 = await compressImageFile(file);
          compressedPhotoName = file.name || "photo.jpg";
          document.getElementById("photoPreviewImg").src = compressedPhotoBase64;
          document.getElementById("photoPreviewWrap").classList.remove("hidden");
          showToast("Фото готово к отправке");
        } catch (err) {
          showToast("Не удалось обработать фото");
        }
      });

      document.getElementById("removePhotoBtn").addEventListener("click", clearPhoto);

      document.getElementById("kmInput").addEventListener("input", recalculate);
      document.getElementById("extraInput").addEventListener("input", recalculate);
      document.getElementById("submitBtn").addEventListener("click", handleSave);
      document.getElementById("loginBtn").addEventListener("click", handleLogin);
      document.getElementById("refreshBtn").addEventListener("click", () => fetchPersonalData(true));
      document.getElementById("logoutBtn").addEventListener("click", () => {
        safeRemoveItem("remtekh_pin");
        authPin = "";
        currentRole = "employee";
        currentEmployee = "";
        cachedTrips = [];
        document.getElementById("pinInput").value = "";
        showScreen("authScreen");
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
          if (user && user.id) {
            maxUserId = String(user.id);
          }
        }
      } catch (e) {}

      recalculate();

      authPin = safeGetItem("remtekh_pin") || "";
      if (maxUserId || authPin) {
        await fetchPersonalData(false);
      } else {
        showScreen("authScreen");
      }
    }

    function clearPhoto() {
      compressedPhotoBase64 = "";
      compressedPhotoName = "";
      document.getElementById("photoFileInput").value = "";
      document.getElementById("photoPreviewImg").src = "";
      document.getElementById("photoPreviewWrap").classList.add("hidden");
    }

    function configureRoleUI() {
      const isAdmin = currentRole === "admin";
      const isDirector = currentRole === "director";
      const canSeeAll = isAdmin || isDirector;

      const userBar = document.getElementById("userBar");
      userBar.classList.remove("admin-bar", "director-bar");
      if (isAdmin) userBar.classList.add("admin-bar");
      if (isDirector) userBar.classList.add("director-bar");

      document.getElementById("currentEmployeeName").textContent = currentEmployee;

      if (isDirector) {
        document.getElementById("userSubTitle").textContent = "Режим директора (только просмотр всех списков)";
      } else if (isAdmin) {
        document.getElementById("userSubTitle").textContent = "Режим администратора (все выезды бригады)";
      } else {
        document.getElementById("userSubTitle").textContent = "Персональный доступ подтвержден";
      }

      document.getElementById("statSalaryLabel").textContent = canSeeAll
        ? "Общая ЗП (месяц)"
        : "Моя ЗП (месяц)";

      document.getElementById("formCardTitle").textContent = isAdmin
        ? "Добавить выезд за сотрудника"
        : "Записать мой выезд";

      document.getElementById("tableCardTitle").textContent = canSeeAll
        ? "Все выезды бригады"
        : "Моя таблица выездов";

      document.getElementById("entryFormCard").classList.toggle("hidden", isDirector);
      document.getElementById("adminEmpSelectGroup").classList.toggle("hidden", !isAdmin);
      document.getElementById("adminFilterWrap").classList.toggle("hidden", !canSeeAll);
      document.getElementById("thEmpCol").classList.toggle("hidden", !canSeeAll);
    }

    async function handleLogin() {
      const pinVal = document.getElementById("pinInput").value.trim();
      if (!pinVal) {
        showToast("Введите ПИН-код");
        return;
      }
      const btn = document.getElementById("loginBtn");
      btn.disabled = true;
      btn.textContent = "Проверка ПИН-кода...";

      authPin = pinVal;
      const ok = await fetchPersonalData(true);
      if (ok) {
        safeSetItem("remtekh_pin", authPin);
      } else {
        authPin = "";
      }

      btn.disabled = false;
      btn.textContent = "Войти";
    }

    async function fetchPersonalData(showFeedback) {
      try {
        const res = await fetch(GOOGLE_SCRIPT_URL, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify({
            action: "auth_and_get",
            pin: authPin,
            maxUserId: maxUserId
          })
        });
        const data = await res.json();

        if (data.status === "ok") {
          currentRole = data.role || "employee";
          currentEmployee = data.employee;
          cachedTrips = data.trips || [];
          configureRoleUI();
          renderPersonalTable(cachedTrips);
          showScreen("mainScreen");
          if (showFeedback) showToast("Данные обновлены");
          return true;
        } else {
          showScreen("authScreen");
          if (showFeedback && data.message) {
            showToast(data.message);
          }
          return false;
        }
      } catch (err) {
        showScreen("authScreen");
        if (showFeedback) showToast("Ошибка связи с сервером");
        return false;
      }
    }

    function renderPersonalTable(allTrips) {
      const canSeeAll = currentRole === "admin" || currentRole === "director";
      const filterEmp = canSeeAll ? document.getElementById("adminFilterEmp").value : "ALL";

      const visibleTrips = (canSeeAll && filterEmp !== "ALL")
        ? allTrips.filter(t => t.employee === filterEmp)
        : allTrips;

      let sumSalary = 0;
      let sumPerDiem = 0;
      let sumKm = 0;
      let sumSplices = 0;

      const now = new Date();
      const curMonthSuffix = "." + String(now.getMonth() + 1).padStart(2, "0") + "." + now.getFullYear();

      const monthTrips = visibleTrips.filter(t => String(t.date || "").endsWith(curMonthSuffix));

      monthTrips.forEach(t => {
        sumSalary += Number(t.totalSalary) || 0;
        sumPerDiem += Number(t.perDiem) || 0;
        sumKm += Number(t.km) || 0;
        sumSplices += Number(t.splicesCount) || 0;
      });

      document.getElementById("statSalary").textContent = formatRub(sumSalary);
      document.getElementById("statPerDiem").textContent = formatRub(sumPerDiem);
      document.getElementById("statTrips").textContent = `Выездов: ${monthTrips.length} | Стыков: ${sumSplices}`;
      document.getElementById("statKm").textContent = `Пробег: ${sumKm} км`;

      const tbody = document.getElementById("personalTableBody");
      const colSpan = canSeeAll ? 5 : 4;
      if (visibleTrips.length === 0) {
        tbody.innerHTML = `<tr><td colspan="${colSpan}" style="color:#64748b; text-align:center; padding:14px;">Записей пока нет</td></tr>`;
        return;
      }

      tbody.innerHTML = visibleTrips.map(t => {
        const conds = [];
        if (t.pereklad === "+") conds.push("Переклад");
        if (t.night === "+") conds.push("Ночь");
        if (t.weekend === "+") conds.push("Вых");
        if (t.dismantle === "+") conds.push("Дем≤30м");
        if (t.note) conds.push(t.note);

        const photoBadge = (t.photoUrl && t.photoUrl.startsWith("http"))
          ? `<div><a href="${t.photoUrl}" target="_blank" class="photo-link">📷 Фото</a></div>`
          : "";

        return `
          <tr>
            <td style="white-space:nowrap; font-weight:600;">${t.date}</td>
            ${canSeeAll ? `<td style="font-weight:700; color:#1e293b;">${t.employee || "—"}</td>` : ""}
            <td>${t.km} км<br><span style="color:#64748b; font-size:11px;">Стыков: ${t.splicesCount}</span></td>
            <td style="color:#475569; font-size:11px;">${conds.length ? conds.join(", ") : "—"}${photoBadge}</td>
            <td class="td-num">
              <div class="td-zp">${formatRub(t.totalSalary)}</div>
              ${Number(t.perDiem) > 0 ? `<div class="td-sut">+${formatRub(t.perDiem)} сут.</div>` : ""}
            </td>
          </tr>
        `;
      }).join("");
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
      if (currentRole === "director") {
        showToast("В режиме директора редактирование запрещено");
        return;
      }

      const isAdmin = currentRole === "admin";
      const targetEmp = isAdmin ? document.getElementById("adminEmpSelect").value : currentEmployee;

      if (isAdmin && !targetEmp) {
        showToast("Выберите сотрудника из списка");
        return;
      }

      const btn = document.getElementById("submitBtn");
      const rawDate = document.getElementById("tripDate").value;
      const formattedDate = formatDisplayDate(rawDate);
      const note = document.getElementById("noteInput").value.trim();
      const c = getCalculation();

      if (c.km === 0 && c.totalSpliceCount === 0 && c.extraPay === 0 && c.splicesTotal === 0) {
        showToast("Заполните пробег, стыки или доплаты");
        return;
      }

      btn.disabled = true;
      btn.textContent = compressedPhotoBase64 ? "Загрузка фото и данных..." : "Сохранение на сервер...";

      const payload = {
        action: "save_trip",
        pin: authPin,
        maxUserId: maxUserId,
        employee: targetEmp,
        date: formattedDate,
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
        photoBase64: compressedPhotoBase64,
        photoName: compressedPhotoName
      };

      try {
        const res = await fetch(GOOGLE_SCRIPT_URL, {
          method: "POST",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(payload)
        });
        const data = await res.json();

        if (data.status === "success") {
          showToast("Выезд успешно сохранен!");
          cachedTrips = data.trips || [];
          renderPersonalTable(cachedTrips);

          document.getElementById("kmInput").value = "";
          document.getElementById("extraInput").value = "";
          document.getElementById("noteInput").value = "";
          for (let i = 1; i <= 3; i++) {
            document.getElementById(`w${i}`).value = "";
            document.getElementById(`q${i}`).value = "";
          }
          Object.keys(toggles).forEach(k => toggles[k] = false);
          document.querySelectorAll(".toggle-btn").forEach(b => b.classList.remove("active"));
          clearPhoto();
          recalculate();
        } else {
          showToast(data.message || "Ошибка при сохранении");
        }
      } catch (err) {
        showToast("Ошибка сети. Проверьте интернет.");
      }

      btn.disabled = false;
      btn.textContent = "Сохранить и отправить";
    }

    initApp();
  </script>
</body>
</html>
