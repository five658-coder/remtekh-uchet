<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>РЕМАТЕХ-ГРУПП — Учет выездов</title>
  <script src="https://st.max.ru/js/max-web-app.js"></script>
  <style>
    :root {
      --bg: #101216;
      --card: #1A1D24;
      --input-bg: #0D0F12;
      --border: #4B5563;
      --accent: #D94100;
      --accent-hover: #EA580C;
      --text: #FFFFFF;
      --muted: #D1D5DB;
      --danger: #EF4444;
      --success: #22C55E;
    }
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100vw;
      overflow-x: hidden;
      background-color: var(--bg);
      color: var(--text);
      padding-bottom: calc(24px + env(safe-area-inset-bottom));
    }
    .container {
      width: 100%;
      max-width: 520px;
      margin: 0 auto;
      padding: 12px;
    }
    .header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 14px;
      margin-bottom: 12px;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }
    .brand-title {
      font-weight: 800;
      font-size: 15px;
      letter-spacing: 0.4px;
      color: #FFFFFF;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .brand-sub {
      font-size: 11px;
      color: var(--muted);
      font-weight: 600;
    }
    .btn-logout {
      background: #262A34;
      color: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 6px 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      flex-shrink: 0;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
      width: 100%;
    }
    .card-title {
      font-size: 15px;
      font-weight: 800;
      margin: 0 0 10px 0;
      color: #FFFFFF;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    label {
      display: block;
      font-size: 12px;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 5px;
    }
    input[type="text"], input[type="number"], input[type="date"], input[type="password"], select, textarea {
      width: 100%;
      max-width: 100%;
      background: var(--input-bg);
      color: #FFFFFF;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 15px;
      font-weight: 600;
      outline: none;
    }
    input:focus, select:focus, textarea:focus {
      border-color: var(--accent);
    }
    .row {
      display: flex;
      gap: 10px;
      width: 100%;
    }
    .col {
      flex: 1;
      width: 0;
      min-width: 0;
    }
    .stats-grid {
      display: flex;
      gap: 10px;
      margin-bottom: 12px;
    }
    .stat-box {
      flex: 1;
      width: 0;
      background: var(--card);
      border: 1.5px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
    }
    .stat-box.accent {
      border-color: var(--accent);
      background: linear-gradient(145deg, #1A1D24 0%, #2B1710 100%);
    }
    .stat-label {
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 4px;
    }
    .stat-val {
      font-size: 18px;
      font-weight: 800;
      color: #FFFFFF;
    }
    .stat-sub {
      font-size: 11px;
      color: #FDBA74;
      font-weight: 600;
      margin-top: 2px;
    }
    .tabs {
      display: flex;
      gap: 8px;
      margin-bottom: 12px;
    }
    .tab-btn {
      flex: 1;
      padding: 10px;
      border-radius: 10px;
      border: 1.5px solid var(--border);
      background: var(--card);
      color: #FFFFFF;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
    }
    .tab-btn.active {
      background: var(--accent);
      border-color: var(--accent);
    }
    .counter-box {
      display: flex;
      align-items: center;
      background: var(--input-bg);
      border: 1.5px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      height: 42px;
    }
    .counter-btn {
      width: 40px;
      height: 100%;
      background: #262A34;
      border: none;
      color: #FFFFFF;
      font-size: 20px;
      font-weight: 800;
      cursor: pointer;
    }
    .counter-val {
      flex: 1;
      text-align: center;
      font-size: 16px;
      font-weight: 800;
      color: #FFFFFF;
    }
    .btn-add-joint {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: var(--accent);
      border: none;
      color: #FFFFFF;
      font-size: 22px;
      font-weight: 800;
      line-height: 1;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .joint-item {
      background: #14171D;
      border: 1.5px solid var(--border);
      border-radius: 12px;
      padding: 10px;
      margin-bottom: 10px;
    }
    .joint-top {
      display: flex;
      gap: 8px;
      align-items: center;
      margin-bottom: 8px;
    }
    .btn-del-joint {
      width: 38px;
      height: 42px;
      border-radius: 10px;
      background: #2D1618;
      border: 1px solid #7F1D1D;
      color: #FCA5A5;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
      flex-shrink: 0;
    }
    .check-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--input-bg);
      border: 1.5px solid var(--border);
      border-radius: 10px;
      padding: 9px 11px;
      margin-bottom: 6px;
      cursor: pointer;
      user-select: none;
    }
    .check-row.checked {
      border-color: var(--accent);
      background: #261610;
    }
    .check-left {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }
    .checkbox-box {
      width: 22px;
      height: 22px;
      border-radius: 6px;
      border: 2px solid #9CA3AF;
      background: #0D0F12;
      display: flex;
      align-items: center;
      justify-content: center;
      color: transparent;
      font-size: 15px;
      font-weight: 900;
      flex-shrink: 0;
    }
    .check-row.checked .checkbox-box {
      background: var(--accent);
      border-color: var(--accent);
      color: #FFFFFF;
    }
    .check-title {
      font-size: 13px;
      font-weight: 700;
      color: #FFFFFF;
    }
    .check-sub {
      font-size: 11px;
      color: #FDBA74;
      font-weight: 600;
    }
    .btn-primary {
      width: 100%;
      background: var(--accent);
      color: #FFFFFF;
      border: none;
      border-radius: 12px;
      padding: 14px;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
      margin-top: 6px;
    }
    .btn-primary:disabled {
      opacity: 0.6;
    }
    .order-card {
      background: linear-gradient(160deg, #1E1B18 0%, #1A1D24 100%);
      border: 2px solid var(--accent);
      border-radius: 14px;
      padding: 12px;
      margin-bottom: 12px;
    }
    .order-badge {
      display: inline-block;
      background: var(--accent);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 800;
      padding: 3px 8px;
      border-radius: 6px;
      margin-bottom: 6px;
    }
    .order-line {
      font-size: 13px;
      color: #FFFFFF;
      margin-bottom: 4px;
      line-height: 1.35;
    }
    .order-line span {
      color: var(--muted);
      font-weight: 600;
    }
    .order-actions {
      display: flex;
      gap: 8px;
      margin-top: 10px;
    }
    .btn-map {
      flex: 1;
      text-align: center;
      background: #262A34;
      color: #FFFFFF;
      text-decoration: none;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px;
      font-size: 13px;
      font-weight: 700;
    }
    .btn-fill-order {
      flex: 1.4;
      background: var(--accent);
      color: #FFFFFF;
      border: none;
      border-radius: 10px;
      padding: 10px;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
    }
    .trip-card {
      background: #14171D;
      border: 1.5px solid var(--border);
      border-radius: 12px;
      padding: 11px;
      margin-bottom: 8px;
    }
    .trip-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 6px;
      gap: 8px;
    }
    .trip-date {
      font-weight: 800;
      font-size: 14px;
      color: #FFFFFF;
    }
    .trip-emp {
      font-size: 12px;
      color: #FDBA74;
      font-weight: 700;
    }
    .trip-sum {
      font-weight: 800;
      font-size: 15px;
      color: #FFFFFF;
      text-align: right;
    }
    .trip-details {
      font-size: 12px;
      color: var(--muted);
      line-height: 1.4;
    }
    .trip-foot {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px solid #2C313A;
    }
    .btn-photo-link {
      background: #262A34;
      color: #FFFFFF;
      text-decoration: none;
      padding: 5px 10px;
      border-radius: 7px;
      font-size: 12px;
      font-weight: 700;
      border: 1px solid var(--border);
    }
    .btn-del-trip {
      background: #2D1618;
      color: #FCA5A5;
      border: 1px solid #7F1D1D;
      padding: 5px 10px;
      border-radius: 7px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .brigade-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      margin-bottom: 10px;
    }
    .brigade-item {
      display: flex;
      align-items: center;
      gap: 7px;
      background: var(--input-bg);
      border: 1.5px solid var(--border);
      border-radius: 8px;
      padding: 7px 8px;
      font-size: 12px;
      font-weight: 700;
      color: #FFFFFF;
      cursor: pointer;
    }
    .brigade-item.checked {
      border-color: var(--accent);
      background: #261610;
    }
    .hidden { display: none !important; }
    .login-box {
      max-width: 380px;
      margin: 40px auto;
      text-align: center;
    }
    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: #1F2937;
      color: #FFFFFF;
      border: 1.5px solid var(--accent);
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 700;
      z-index: 9999;
      max-width: 90%;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- ЭКРАН ВХОДА -->
    <div id="loginScreen" class="card login-box">
      <div style="display:flex; justify-content:center; margin-bottom:12px;">
        <svg width="54" height="54" viewBox="0 0 64 64" fill="none">
          <circle cx="20" cy="20" r="9" stroke="#D94100" stroke-width="3.5"/>
          <circle cx="20" cy="20" r="3" fill="#D94100"/>
          <circle cx="44" cy="20" r="9" stroke="#D94100" stroke-width="3.5"/>
          <circle cx="44" cy="20" r="3" fill="#D94100"/>
          <circle cx="32" cy="44" r="11" stroke="#D94100" stroke-width="4"/>
          <circle cx="32" cy="44" r="4" fill="#D94100"/>
          <line x1="20" y1="11" x2="44" y2="11" stroke="#D94100" stroke-width="3"/>
          <line x1="12" y1="24" x2="22" y2="48" stroke="#D94100" stroke-width="3"/>
          <line x1="52" y1="24" x2="42" y2="48" stroke="#D94100" stroke-width="3"/>
        </svg>
      </div>
      <div style="font-size:18px; font-weight:800; margin-bottom:4px;">РЕМАТЕХ-ГРУПП</div>
      <div style="font-size:12px; color:var(--muted); margin-bottom:16px;">Введите ваш персональный ПИН-код</div>
      <input type="password" id="pinInput" inputmode="numeric" maxlength="6" placeholder="••••" style="text-align:center; font-size:22px; letter-spacing:6px; margin-bottom:12px;" />
      <button class="btn-primary" id="loginBtn" onclick="doLogin()">Войти в систему</button>
      <div id="loginError" style="color:#FCA5A5; font-size:12px; font-weight:700; margin-top:10px;"></div>
    </div>

    <!-- ОСНОВНОЕ ПРИЛОЖЕНИЕ -->
    <div id="appScreen" class="hidden">
      <div class="header">
        <div class="brand">
          <svg width="34" height="34" viewBox="0 0 64 64" fill="none" style="flex-shrink:0;">
            <circle cx="20" cy="20" r="9" stroke="#D94100" stroke-width="3.5"/>
            <circle cx="20" cy="20" r="3" fill="#D94100"/>
            <circle cx="44" cy="20" r="9" stroke="#D94100" stroke-width="3.5"/>
            <circle cx="44" cy="20" r="3" fill="#D94100"/>
            <circle cx="32" cy="44" r="11" stroke="#D94100" stroke-width="4"/>
            <circle cx="32" cy="44" r="4" fill="#D94100"/>
            <line x1="20" y1="11" x2="44" y2="11" stroke="#D94100" stroke-width="3"/>
            <line x1="12" y1="24" x2="22" y2="48" stroke="#D94100" stroke-width="3"/>
            <line x1="52" y1="24" x2="42" y2="48" stroke="#D94100" stroke-width="3"/>
          </svg>
          <div style="min-width:0;">
            <div class="brand-title">РЕМАТЕХ-ГРУПП</div>
            <div class="brand-sub" id="userBadge">Сотрудник</div>
          </div>
        </div>
        <button class="btn-logout" onclick="doLogout()">Выйти</button>
      </div>

      <!-- СВОДКА ЗА ТЕКУЩИЙ МЕСЯЦ -->
      <div class="stats-grid">
        <div class="stat-box accent">
          <div class="stat-label" id="statZpLabel">Начислено за месяц</div>
          <div class="stat-val" id="statZpVal">0 ₽</div>
          <div class="stat-sub" id="statTripsSub">0 смен · 0 км · 0 стыков</div>
        </div>
        <div class="stat-box">
          <div class="stat-label">Суточные за месяц</div>
          <div class="stat-val" id="statSutVal">0 ₽</div>
          <div class="stat-sub" id="statSutDays">1 400 ₽/день (&gt;299.99 км)</div>
        </div>
      </div>

      <!-- ВКЛАДКИ ДЛЯ АДМИНИСТРАТОРА (0102) -->
      <div id="adminTabs" class="tabs hidden">
        <button class="tab-btn active" id="tabWorkBtn" onclick="switchTab('work')">Учет и выезды</button>
        <button class="tab-btn" id="tabOrderBtn" onclick="switchTab('order')">Назначить наряд</button>
      </div>

      <!-- ВКЛАДКА 1: РАБОЧАЯ (НАРЯДЫ + ФОРМА ОТЧЕТА + ИСТОРИЯ) -->
      <div id="workTab">
        <!-- БЛОК АКТИВНЫХ НАРЯДОВ -->
        <div id="ordersSection" class="hidden">
          <div style="font-size:13px; font-weight:800; color:#FDBA74; margin-bottom:8px;">📋 АКТИВНЫЕ НАРЯДЫ НА ВЫЕЗД</div>
          <div id="ordersList"></div>
        </div>

        <!-- ФОРМА ВВОДА ВЫЕЗДА / СМЕНЫ (СКРЫТА ДЛЯ ДИРЕКТОРА 7777) -->
        <div id="entryFormCard" class="card">
          <div class="card-title">
            <span>Новая запись смены</span>
            <span id="liveTotalBadge" style="color:#FDBA74; font-size:14px;">0 ₽</span>
          </div>

          <!-- ВЫБОР СОТРУДНИКА ДЛЯ АДМИНА -->
          <div id="adminEmpSelectBox" class="hidden" style="margin-bottom:10px;">
            <label>Сотрудник (за кого вносится запись)</label>
            <select id="adminEmpSelect"></select>
          </div>

          <div style="margin-bottom:10px;">
            <label>Объект / Заказчик / Примечание</label>
            <input type="text" id="objectInput" placeholder="Например: Неруд прогресс, ЛК №2" />
          </div>

          <div class="row" style="margin-bottom:10px;">
            <div class="col">
              <label>Дата выезда</label>
              <input type="date" id="dateInput" />
            </div>
            <div class="col">
              <label>Пробег (КМ)</label>
              <input type="number" id="kmInput" inputmode="decimal" placeholder="0" oninput="recalc()" />
            </div>
          </div>

          <div style="margin-bottom:12px;">
            <label>Количество дней выезда (для суточных &gt; 299.99 км)</label>
            <div class="counter-box">
              <button type="button" class="counter-btn" onclick="changeDays(-1)">−</button>
              <div class="counter-val" id="daysVal">1 дн.</div>
              <button type="button" class="counter-btn" onclick="changeDays(1)">+</button>
            </div>
          </div>

          <!-- ДИНАМИЧЕСКИЕ СТЫКИ -->
          <div style="margin-bottom:12px;">
            <div class="card-title" style="margin-bottom:8px;">
              <span>Стыки <span id="jointsBadge" style="color:#FDBA74; font-size:12px;">(0 шт.)</span></span>
              <button type="button" class="btn-add-joint" onclick="addJoint()" title="Добавить стык">+</button>
            </div>
            <div id="jointsContainer"></div>
            <div id="noJointsHint" style="font-size:12px; color:var(--muted); text-align:center; padding:8px; border:1px dashed var(--border); border-radius:10px;">
              Нажмите оранжевую кнопку <b>+</b> справа, чтобы добавить стык
            </div>
          </div>

          <!-- ОБЩИЕ ДОПЛАТЫ И СКЛАД -->
          <div style="margin-bottom:10px;">
            <label>Дополнительные работы и надбавки</label>
            <div class="check-row" id="demontazhRow" onclick="toggleDemontazh()">
              <div class="check-left">
                <div class="checkbox-box">✓</div>
                <div>
                  <div class="check-title">Демонтаж конвейера ≤ 30 м</div>
                  <div class="check-sub" id="demontazhSub">+3 500 ₽ к выезду</div>
                </div>
              </div>
            </div>
          </div>

          <div class="row" style="margin-bottom:10px;">
            <div class="col">
              <label>Работа на складе, ₽</label>
              <input type="number" id="warehouseInput" inputmode="numeric" placeholder="0" oninput="recalc()" />
            </div>
            <div class="col">
              <label>Доп. доплаты, ₽</label>
              <input type="number" id="extraInput" inputmode="numeric" placeholder="0" oninput="recalc()" />
            </div>
          </div>

          <!-- ФОТООТЧЕТ -->
          <div style="margin-bottom:12px;">
            <label>Фотоотчет с объекта (необязательно)</label>
            <input type="file" id="photoInput" accept="image/*" onchange="handlePhoto(this)" style="padding:8px; font-size:13px;" />
            <div id="photoStatus" style="font-size:11px; color:#FDBA74; margin-top:4px;"></div>
          </div>

          <!-- ИТОГО ПО ТЕКУЩЕЙ ЗАПИСИ -->
          <div style="background:#101216; border:1px solid var(--border); border-radius:10px; padding:10px; margin-bottom:10px; display:flex; justify-content:space-between; align-items:center;">
            <div>
              <div style="font-size:11px; color:var(--muted); font-weight:700;">К начислению за смену:</div>
              <div style="font-size:18px; font-weight:800; color:#FFFFFF;" id="calcZpText">0 ₽</div>
            </div>
            <div style="text-align:right;">
              <div style="font-size:11px; color:var(--muted); font-weight:700;">Суточные:</div>
              <div style="font-size:16px; font-weight:800; color:#FDBA74;" id="calcSutText">0 ₽</div>
            </div>
          </div>

          <button type="button" class="btn-primary" id="saveBtn" onclick="saveTrip()">Сохранить и отправить</button>
        </div>

        <!-- ИСТОРИЯ ЗАПИСЕЙ -->
        <div class="card">
          <div class="card-title">
            <span>История записей</span>
            <button type="button" onclick="loadServerData()" style="background:#262A34; color:#FFF; border:1px solid var(--border); border-radius:7px; padding:4px 8px; font-size:11px; font-weight:700; cursor:pointer;">Обновить</button>
          </div>

          <div id="filterBox" class="hidden" style="margin-bottom:10px;">
            <select id="empFilterSelect" onchange="renderTrips()">
              <option value="ALL">Все сотрудники бригады</option>
            </select>
          </div>

          <div id="tripsList">
            <div style="text-align:center; color:var(--muted); font-size:13px; padding:12px;">Загрузка записей...</div>
          </div>
        </div>
      </div>

      <!-- ВКЛАДКА 2: НАЗНАЧИТЬ НАРЯД (ТОЛЬКО ДЛЯ АДМИНА 0102) -->
      <div id="orderTab" class="hidden">
        <div class="card">
          <div class="card-title"><span>Новый наряд на выезд</span></div>

          <label>Выберите бригаду (можно отметить несколько)</label>
          <div id="brigadeCheckboxes" class="brigade-grid"></div>

          <div style="margin-bottom:10px;">
            <label>Дата и время сбора / выезда</label>
            <input type="text" id="ordDate" placeholder="Например: 15.12.2026 к 10:00, от Аверсники" />
          </div>

          <div style="margin-bottom:10px;">
            <label>Заказчик / Объект</label>
            <input type="text" id="ordCustomer" placeholder="Например: Неруд прогресс" />
          </div>

          <div class="row" style="margin-bottom:10px;">
            <div class="col">
              <label>Техника и машина</label>
              <input type="text" id="ordTech" placeholder="Пресс 1200, Машина 370" />
            </div>
            <div class="col">
              <label>Пробег (км)</label>
              <input type="number" id="ordKm" inputmode="decimal" placeholder="360" />
            </div>
          </div>

          <div style="margin-bottom:10px;">
            <label>Лента с собой и задача</label>
            <textarea id="ordTask" rows="3" placeholder="1. Лента 1000 EP500/4 - 51,6 м/п. Стыковка - 3 шт"></textarea>
          </div>

          <div class="row" style="margin-bottom:10px;">
            <div class="col">
              <label>Контакт на объекте</label>
              <input type="text" id="ordContact" placeholder="+7985... Николай" />
            </div>
            <div class="col">
              <label>Менеджер</label>
              <input type="text" id="ordManager" placeholder="Маркова Н.В." />
            </div>
          </div>

          <div style="margin-bottom:12px;">
            <label>Ссылка на Яндекс.Карты</label>
            <input type="text" id="ordMap" placeholder="https://yandex.ru/maps..." />
          </div>

          <button type="button" class="btn-primary" id="sendOrderBtn" onclick="sendOrder()">Отправить наряд в MAX и ЛС</button>
        </div>
      </div>
    </div>
  </div>

  <div id="toast" class="toast hidden"></div>

  <script>
    const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/AKfycby8kszA6mBFlA_1UpmRSBczVjkE8PWGBJ2dO5YqJ_w9dYrkmyyO2xXt0zSo6nBREYfK/exec";

    const BELT_PRICES = {
      500: 3000, 650: 3500, 800: 4000, 1000: 4500,
      1200: 5000, 1400: 5500, 1600: 6000, 1800: 6500, 2000: 7000
    };

    const EMPLOYEES_LIST = [
      "Брякотин О.А.", "Васильев Е.Р.", "Вовченко Н.С.", "Карпов А.С.",
      "Малышев П.А.", "Мареев И.В.", "Пузаков В.А.", "Солдатенко Н.Н.",
      "Макушин Н.Н.", "Стадниченко Н.С."
    ];

    let memStore = {};
    function getStore(k) {
      try { return localStorage.getItem(k); } catch (e) { return memStore[k] || null; }
    }
    function setStore(k, v) {
      try { localStorage.setItem(k, v); } catch (e) { memStore[k] = v; }
    }
    function delStore(k) {
      try { localStorage.removeItem(k); } catch (e) { delete memStore[k]; }
    }

    let state = {
      pin: getStore("rt_pin") || "",
      role: getStore("rt_role") || "",
      employee: getStore("rt_emp") || "",
      maxUserId: "",
      days: 1,
      joints: [],
      demontazh: false,
      photoBase64: "",
      trips: [],
      orders: [],
      selectedBrigade: []
    };

    // Инициализация MAX Bridge
    try {
      if (window.WebApp) {
        window.WebApp.ready();
        if (window.WebApp.expand) window.WebApp.expand();
        if (window.WebApp.initDataUnsafe && window.WebApp.initDataUnsafe.user) {
          state.maxUserId = String(window.WebApp.initDataUnsafe.user.id || "");
        }
      }
    } catch (e) {}

    window.addEventListener("DOMContentLoaded", () => {
      document.getElementById("dateInput").value = new Date().toISOString().split("T")[0];
      initAdminControls();
      if (state.pin && state.employee) {
        enterApp();
      }
    });

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.remove("hidden");
      setTimeout(() => t.classList.add("hidden"), 3200);
    }

    async function apiCall(payload) {
      const resp = await fetch(GOOGLE_SCRIPT_URL, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify(payload)
      });
      return await resp.json();
    }

    async function doLogin() {
      const pin = document.getElementById("pinInput").value.trim();
      const errEl = document.getElementById("loginError");
      const btn = document.getElementById("loginBtn");
      errEl.textContent = "";
      if (!pin) { errEl.textContent = "Введите ПИН-код"; return; }

      btn.disabled = true;
      btn.textContent = "Проверка...";
      try {
        const res = await apiCall({ action: "login", pin: pin, maxUserId: state.maxUserId });
        if (res.status === "ok") {
          state.pin = pin;
          state.role = res.role;
          state.employee = res.employee;
          setStore("rt_pin", pin);
          setStore("rt_role", res.role);
          setStore("rt_emp", res.employee);
          enterApp();
        } else {
          errEl.textContent = res.message || "Неверный ПИН-код";
        }
      } catch (e) {
        errEl.textContent = "Ошибка соединения с сервером";
      } finally {
        btn.disabled = false;
        btn.textContent = "Войти в систему";
      }
    }

    function doLogout() {
      delStore("rt_pin");
      delStore("rt_role");
      delStore("rt_emp");
      state.pin = "";
      state.role = "";
      state.employee = "";
      document.getElementById("appScreen").classList.add("hidden");
      document.getElementById("loginScreen").classList.remove("hidden");
      document.getElementById("pinInput").value = "";
    }

    function enterApp() {
      document.getElementById("loginScreen").classList.add("hidden");
      document.getElementById("appScreen").classList.remove("hidden");
      document.getElementById("userBadge").textContent = state.employee;

      const isAdmin = state.role === "admin";
      const isDirector = state.role === "director";

      document.getElementById("adminTabs").classList.toggle("hidden", !isAdmin);
      document.getElementById("adminEmpSelectBox").classList.toggle("hidden", !isAdmin);
      document.getElementById("entryFormCard").classList.toggle("hidden", isDirector);
      document.getElementById("filterBox").classList.toggle("hidden", !(isAdmin || isDirector));

      if (isAdmin || isDirector) {
        document.getElementById("statZpLabel").textContent = "Общая ЗП бригады (месяц)";
      } else {
        document.getElementById("statZpLabel").textContent = "Моя ЗП за месяц";
      }

      recalc();
      loadServerData();
    }

    function initAdminControls() {
      const admSel = document.getElementById("adminEmpSelect");
      const fltSel = document.getElementById("empFilterSelect");
      const brgBox = document.getElementById("brigadeCheckboxes");

      EMPLOYEES_LIST.forEach(emp => {
        const o1 = document.createElement("option");
        o1.value = emp; o1.textContent = emp;
        admSel.appendChild(o1);

        const o2 = document.createElement("option");
        o2.value = emp; o2.textContent = emp;
        fltSel.appendChild(o2);

        const div = document.createElement("div");
        div.className = "brigade-item";
        div.innerHTML = `<div class="checkbox-box" style="width:18px;height:18px;font-size:12px;">✓</div><span>${emp}</span>`;
        div.onclick = () => {
          const idx = state.selectedBrigade.indexOf(emp);
          if (idx === -1) {
            state.selectedBrigade.push(emp);
            div.classList.add("checked");
          } else {
            state.selectedBrigade.splice(idx, 1);
            div.classList.remove("checked");
          }
        };
        brgBox.appendChild(div);
      });
    }

    function switchTab(tab) {
      document.getElementById("tabWorkBtn").classList.toggle("active", tab === "work");
      document.getElementById("tabOrderBtn").classList.toggle("active", tab === "order");
      document.getElementById("workTab").classList.toggle("hidden", tab !== "work");
      document.getElementById("orderTab").classList.toggle("hidden", tab !== "order");
    }

    function changeDays(delta) {
      state.days = Math.max(1, state.days + delta);
      document.getElementById("daysVal").textContent = state.days + " дн.";
      recalc();
    }

    function addJoint() {
      state.joints.push({
        id: Date.now() + Math.random(),
        width: 1000,
        qty: 1,
        pereklad: false,
        night: false,
        weekend: false
      });
      renderJoints();
      recalc();
    }

    function removeJoint(id) {
      state.joints = state.joints.filter(j => j.id !== id);
      renderJoints();
      recalc();
    }

    function updateJoint(id, field, val) {
      const j = state.joints.find(item => item.id === id);
      if (!j) return;
      if (field === "qty") {
        j.qty = Math.max(1, j.qty + val);
      } else if (field === "width") {
        j.width = Number(val);
      } else {
        j[field] = !j[field];
      }
      renderJoints();
      recalc();
    }

    function renderJoints() {
      const cont = document.getElementById("jointsContainer");
      const hint = document.getElementById("noJointsHint");
      const badge = document.getElementById("jointsBadge");
      const totalQty = state.joints.reduce((s, j) => s + j.qty, 0);
      badge.textContent = `(${totalQty} шт.)`;

      if (state.joints.length === 0) {
        cont.innerHTML = "";
        hint.classList.remove("hidden");
        return;
      }
      hint.classList.add("hidden");

      cont.innerHTML = state.joints.map(j => {
        const opts = Object.keys(BELT_PRICES).map(w =>
          `<option value="${w}" ${Number(w) === j.width ? "selected" : ""}>${w} мм (${BELT_PRICES[w].toLocaleString("ru-RU")} ₽)</option>`
        ).join("");

        return `
          <div class="joint-item">
            <div class="joint-top">
              <div style="flex:1.5; min-width:0;">
                <select onchange="updateJoint(${j.id}, 'width', this.value)">${opts}</select>
              </div>
              <div style="flex:1; min-width:94px;">
                <div class="counter-box" style="height:40px;">
                  <button type="button" class="counter-btn" style="width:30px;" onclick="updateJoint(${j.id}, 'qty', -1)">−</button>
                  <div class="counter-val" style="font-size:14px;">${j.qty}</div>
                  <button type="button" class="counter-btn" style="width:30px;" onclick="updateJoint(${j.id}, 'qty', 1)">+</button>
                </div>
              </div>
              <button type="button" class="btn-del-joint" onclick="removeJoint(${j.id})">✕</button>
            </div>

            <div class="check-row ${j.pereklad ? "checked" : ""}" onclick="updateJoint(${j.id}, 'pereklad')">
              <div class="check-left">
                <div class="checkbox-box">✓</div>
                <div>
                  <div class="check-title">Переклад (+1 500 ₽/шт)</div>
                  <div class="check-sub">${j.pereklad ? "Добавлено к этому стыку: +" + (j.qty * 1500).toLocaleString("ru-RU") + " ₽" : "Нажмите, чтобы отметить"}</div>
                </div>
              </div>
            </div>

            <div class="check-row ${j.night ? "checked" : ""}" onclick="updateJoint(${j.id}, 'night')">
              <div class="check-left">
                <div class="checkbox-box">✓</div>
                <div>
                  <div class="check-title">Ночной стык (+2 500 ₽/шт)</div>
                  <div class="check-sub">${j.night ? "Добавлено к этому стыку: +" + (j.qty * 2500).toLocaleString("ru-RU") + " ₽" : "Нажмите, чтобы отметить"}</div>
                </div>
              </div>
            </div>

            <div class="check-row ${j.weekend ? "checked" : ""}" style="margin-bottom:0;" onclick="updateJoint(${j.id}, 'weekend')">
              <div class="check-left">
                <div class="checkbox-box">✓</div>
                <div>
                  <div class="check-title">Выходной стык (+2 500 ₽/шт)</div>
                  <div class="check-sub">${j.weekend ? "Добавлено к этому стыку: +" + (j.qty * 2500).toLocaleString("ru-RU") + " ₽" : "Нажмите, чтобы отметить"}</div>
                </div>
              </div>
            </div>
          </div>
        `;
      }).join("");
    }

    function toggleDemontazh() {
      state.demontazh = !state.demontazh;
      const row = document.getElementById("demontazhRow");
      const sub = document.getElementById("demontazhSub");
      row.classList.toggle("checked", state.demontazh);
      sub.textContent = state.demontazh ? "Включено в выезд (+3 500 ₽)" : "+3 500 ₽ к выезду";
      recalc();
    }

    function getCalculation() {
      const km = parseFloat(document.getElementById("kmInput").value) || 0;
      let kmRate = 0;
      if (km > 0 && km < 300) kmRate = 4;
      else if (km >= 300 && km <= 599) kmRate = 6;
      else if (km >= 600) kmRate = 8;
      const roadPay = Math.round(km * kmRate);

      let jointsCount = 0;
      let jointsBasePay = 0;
      let perekladCount = 0;
      let nightCount = 0;
      let weekendCount = 0;
      const descParts = [];

      state.joints.forEach(j => {
        jointsCount += j.qty;
        jointsBasePay += (BELT_PRICES[j.width] || 0) * j.qty;
        const tags = [];
        if (j.pereklad) { perekladCount += j.qty; tags.push("Перекл."); }
        if (j.night) { nightCount += j.qty; tags.push("Ночн."); }
        if (j.weekend) { weekendCount += j.qty; tags.push("Вых."); }
        const tagStr = tags.length ? ` [${tags.join(",")}]` : "";
        descParts.push(`${j.width}мм×${j.qty}${tagStr}`);
      });

      const perekladPay = perekladCount * 1500;
      const nightPay = nightCount * 2500;
      const weekendPay = weekendCount * 2500;
      const jointsTotalPay = jointsBasePay + perekladPay + nightPay + weekendPay;

      const demontazhPay = state.demontazh ? 3500 : 0;
      const warehousePay = parseFloat(document.getElementById("warehouseInput").value) || 0;
      const extraPay = parseFloat(document.getElementById("extraInput").value) || 0;

      const totalZp = roadPay + jointsTotalPay + demontazhPay + warehousePay + extraPay;
      const sut = km > 299.99 ? state.days * 1400 : 0;

      return {
        km, kmRate, roadPay,
        jointsDesc: descParts.join("; "),
        jointsCount, jointsBasePay, jointsTotalPay,
        perekladCount, nightCount, weekendCount,
        demontazhPay, warehousePay, extraPay,
        totalZp, sut
      };
    }

    function recalc() {
      const c = getCalculation();
      document.getElementById("calcZpText").textContent = c.totalZp.toLocaleString("ru-RU") + " ₽";
      document.getElementById("calcSutText").textContent = c.sut.toLocaleString("ru-RU") + " ₽";
      document.getElementById("liveTotalBadge").textContent = (c.totalZp + c.sut).toLocaleString("ru-RU") + " ₽";
    }

    function handlePhoto(input) {
      const file = input.files[0];
      const statusEl = document.getElementById("photoStatus");
      if (!file) { state.photoBase64 = ""; statusEl.textContent = ""; return; }
      statusEl.textContent = "Сжатие фото...";

      const reader = new FileReader();
      reader.onload = e => {
        const img = new Image();
        img.onload = () => {
          const canvas = document.createElement("canvas");
          const maxW = 1024;
          let w = img.width, h = img.height;
          if (w > maxW) { h = Math.round(h * (maxW / w)); w = maxW; }
          canvas.width = w; canvas.height = h;
          canvas.getContext("2d").drawImage(img, 0, 0, w, h);
          state.photoBase64 = canvas.toDataURL("image/jpeg", 0.72);
          statusEl.textContent = "Фото готово к отправке ✓";
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function formatDateRu(isoStr) {
      if (!isoStr) return "";
      const p = isoStr.split("-");
      return p.length === 3 ? `${p[2]}.${p[1]}.${p[0]}` : isoStr;
    }

    async function saveTrip() {
      const btn = document.getElementById("saveBtn");
      const rawDate = document.getElementById("dateInput").value;
      if (!rawDate) { showToast("Укажите дату выезда"); return; }

      const c = getCalculation();
      const targetEmp = state.role === "admin"
        ? document.getElementById("adminEmpSelect").value
        : state.employee;

      const payload = {
        action: "save_trip",
        pin: state.pin,
        maxUserId: state.maxUserId,
        employee: targetEmp,
        date: formatDateRu(rawDate),
        objectName: document.getElementById("objectInput").value.trim(),
        days: state.days,
        km: c.km,
        kmRate: c.kmRate,
        roadPay: c.roadPay,
        jointsDesc: c.jointsDesc,
        jointsCount: c.jointsCount,
        jointsBasePay: c.jointsBasePay,
        jointsTotalPay: c.jointsTotalPay,
        perekladCount: c.perekladCount,
        nightCount: c.nightCount,
        weekendCount: c.weekendCount,
        demontazh: state.demontazh,
        warehousePay: c.warehousePay,
        extraPay: c.extraPay,
        totalZp: c.totalZp,
        sut: c.sut,
        photoBase64: state.photoBase64
      };

      btn.disabled = true;
      btn.textContent = "Отправка данных...";
      try {
        const res = await apiCall(payload);
        if (res.status === "ok") {
          showToast("Запись сохранена и отправлена в MAX!");
          resetForm();
          await loadServerData();
        } else {
          showToast(res.message || "Ошибка при сохранении");
        }
      } catch (e) {
        showToast("Ошибка сети при отправке");
      } finally {
        btn.disabled = false;
        btn.textContent = "Сохранить и отправить";
      }
    }

    function resetForm() {
      document.getElementById("objectInput").value = "";
      document.getElementById("kmInput").value = "";
      document.getElementById("warehouseInput").value = "";
      document.getElementById("extraInput").value = "";
      document.getElementById("photoInput").value = "";
      document.getElementById("photoStatus").textContent = "";
      state.photoBase64 = "";
      state.days = 1;
      document.getElementById("daysVal").textContent = "1 дн.";
      state.joints = [];
      renderJoints();
      if (state.demontazh) toggleDemontazh();
      recalc();
    }

    async function loadServerData() {
      try {
        const res = await apiCall({ action: "get_data", pin: state.pin });
        if (res.status === "ok") {
          state.trips = res.trips || [];
          state.orders = res.orders || [];
          renderOrders();
          renderTrips();
        }
      } catch (e) {}
    }

    function renderOrders() {
      const sec = document.getElementById("ordersSection");
      const list = document.getElementById("ordersList");
      if (!state.orders || state.orders.length === 0) {
        sec.classList.add("hidden");
        return;
      }
      sec.classList.remove("hidden");

      list.innerHTML = state.orders.map((ord, idx) => {
        const mapBtn = ord.mapUrl
          ? `<a href="${ord.mapUrl}" target="_blank" class="btn-map">🗺 Яндекс.Карты</a>`
          : "";
        const fillBtn = state.role !== "director"
          ? `<button type="button" class="btn-fill-order" onclick="applyOrderToForm(${idx})">Заполнить отчет по наряду</button>`
          : "";

        return `
          <div class="order-card">
            <div class="order-badge">НАРЯД · ${ord.orderDate}</div>
            <div style="font-size:15px; font-weight:800; color:#FFFFFF; margin-bottom:6px;">${ord.customer || "Объект"}</div>
            <div class="order-line"><span>Бригада:</span> ${ord.brigade}</div>
            ${ord.tech ? `<div class="order-line"><span>Техника:</span> ${ord.tech}</div>` : ""}
            ${ord.task ? `<div class="order-line"><span>Задача:</span> ${ord.task}</div>` : ""}
            ${ord.contact ? `<div class="order-line"><span>Контакт:</span> ${ord.contact}</div>` : ""}
            ${ord.manager ? `<div class="order-line"><span>Менеджер:</span> ${ord.manager}</div>` : ""}
            ${ord.km > 0 ? `<div class="order-line"><span>Расстояние:</span> ${ord.km} км</div>` : ""}
            <div class="order-actions">${mapBtn}${fillBtn}</div>
          </div>
        `;
      }).join("");
    }

    function applyOrderToForm(idx) {
      const ord = state.orders[idx];
      if (!ord) return;
      document.getElementById("objectInput").value = ord.customer || "";
      if (ord.km > 0) document.getElementById("kmInput").value = ord.km;

      // Пробуем распознать дату ДД.ММ.ГГГГ или ДД.ММ.ГГ из строки наряда
      const m = String(ord.orderDate || "").match(/(\d{2})\.(\d{2})\.(\d{2,4})/);
      if (m) {
        const yr = m[3].length === 2 ? "20" + m[3] : m[3];
        document.getElementById("dateInput").value = `${yr}-${m[2]}-${m[1]}`;
      }
      recalc();
      document.getElementById("entryFormCard").scrollIntoView({ behavior: "smooth" });
      showToast("Данные из наряда подставлены — проверьте и дополните форму");
    }

    function renderTrips() {
      const list = document.getElementById("tripsList");
      const filterVal = (state.role === "admin" || state.role === "director")
        ? document.getElementById("empFilterSelect").value
        : "ALL";

      const now = new Date();
      const curMonthSuffix = `.${String(now.getMonth() + 1).padStart(2, "0")}.${now.getFullYear()}`;

      let monthZp = 0, monthSut = 0, monthTrips = 0, monthKm = 0, monthJoints = 0;

      const filtered = state.trips.filter(t => {
        if (filterVal !== "ALL" && t.employee !== filterVal) return false;
        return true;
      });

      filtered.forEach(t => {
        if (String(t.date).endsWith(curMonthSuffix)) {
          monthZp += t.totalZp;
          monthSut += t.sut;
          monthTrips += 1;
          monthKm += t.km;
          monthJoints += t.jointsCount;
        }
      });

      document.getElementById("statZpVal").textContent = monthZp.toLocaleString("ru-RU") + " ₽";
      document.getElementById("statSutVal").textContent = monthSut.toLocaleString("ru-RU") + " ₽";
      document.getElementById("statTripsSub").textContent = `${monthTrips} смен · ${monthKm} км · ${monthJoints} стыков`;

      if (filtered.length === 0) {
        list.innerHTML = `<div style="text-align:center; color:var(--muted); font-size:13px; padding:12px;">Записей пока нет</div>`;
        return;
      }

      list.innerHTML = filtered.slice(0, 40).map(t => {
        const canDel = state.role === "admin" || (state.role === "employee" && t.employee === state.employee);
        const photoBtn = t.photoUrl
          ? `<a href="${t.photoUrl}" target="_blank" class="btn-photo-link">📷 Фото</a>`
          : `<span></span>`;
        const delBtn = canDel
          ? `<button type="button" class="btn-del-trip" onclick="deleteTrip(${t.rowIndex})">🗑 Удалить</button>`
          : "";

        return `
          <div class="trip-card">
            <div class="trip-head">
              <div>
                <div class="trip-date">${t.date} ${t.days > 1 ? `(${t.days} дн.)` : ""}</div>
                <div class="trip-emp">${t.employee}${t.objectName ? " · " + t.objectName : ""}</div>
              </div>
              <div class="trip-sum">
                ${t.totalZp.toLocaleString("ru-RU")} ₽
                ${t.sut > 0 ? `<div style="font-size:11px; color:#FDBA74;">+${t.sut.toLocaleString("ru-RU")} ₽ сут.</div>` : ""}
              </div>
            </div>
            <div class="trip-details">
              ${t.km > 0 ? `Пробег: ${t.km} км · ` : ""}
              ${t.jointsCount > 0 ? `Стыки (${t.jointsCount} шт.): ${t.jointsDesc}` : "Без стыков"}
              ${t.warehousePay > 0 ? ` · Склад: ${t.warehousePay.toLocaleString("ru-RU")} ₽` : ""}
              ${t.extraPay > 0 ? ` · Доп.: ${t.extraPay.toLocaleString("ru-RU")} ₽` : ""}
            </div>
            ${(t.photoUrl || canDel) ? `<div class="trip-foot">${photoBtn}${delBtn}</div>` : ""}
          </div>
        `;
      }).join("");
    }

    async function deleteTrip(rowIndex) {
      if (!confirm("Удалить эту запись из журнала?")) return;
      showToast("Удаление...");
      try {
        const res = await apiCall({ action: "delete_trip", pin: state.pin, rowIndex: rowIndex });
        if (res.status === "ok") {
          showToast("Запись удалена");
          await loadServerData();
        } else {
          showToast(res.message || "Ошибка удаления");
        }
      } catch (e) {
        showToast("Ошибка соединения");
      }
    }

    async function sendOrder() {
      if (state.selectedBrigade.length === 0) {
        showToast("Отметьте хотя бы одного сотрудника в бригаде");
        return;
      }
      const ordDate = document.getElementById("ordDate").value.trim();
      const ordCustomer = document.getElementById("ordCustomer").value.trim();
      if (!ordDate || !ordCustomer) {
        showToast("Укажите дату сбора и заказчика");
        return;
      }

      const btn = document.getElementById("sendOrderBtn");
      btn.disabled = true;
      btn.textContent = "Рассылка наряда...";

      try {
        const res = await apiCall({
          action: "send_order",
          pin: state.pin,
          employees: state.selectedBrigade,
          orderDate: ordDate,
          customer: ordCustomer,
          tech: document.getElementById("ordTech").value.trim(),
          km: parseFloat(document.getElementById("ordKm").value) || 0,
          task: document.getElementById("ordTask").value.trim(),
          contact: document.getElementById("ordContact").value.trim(),
          manager: document.getElementById("ordManager").value.trim(),
          mapUrl: document.getElementById("ordMap").value.trim()
        });

        if (res.status === "ok") {
          showToast("Наряд отправлен в MAX! (" + (res.delivery || "ОК") + ")");
          document.getElementById("ordDate").value = "";
          document.getElementById("ordCustomer").value = "";
          document.getElementById("ordTech").value = "";
          document.getElementById("ordKm").value = "";
          document.getElementById("ordTask").value = "";
          document.getElementById("ordContact").value = "";
          document.getElementById("ordManager").value = "";
          document.getElementById("ordMap").value = "";
          state.selectedBrigade = [];
          document.querySelectorAll(".brigade-item").forEach(el => el.classList.remove("checked"));
          switchTab("work");
          await loadServerData();
        } else {
          showToast(res.message || "Ошибка отправки наряда");
        }
      } catch (e) {
        showToast("Ошибка сети");
      } finally {
        btn.disabled = false;
        btn.textContent = "Отправить наряд в MAX и ЛС";
      }
    }
  </script>
</body>
</html>
