<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>РЕМАТЕХ-ГРУПП — Учет выездов</title>
<script src="https://st.max.ru/js/max-web-app.js"></script>
<style>
:root{--bg:#101216;--card:#1A1D24;--inp:#0D0F12;--brd:#374151;--txt:#FFFFFF;--mut:#9CA3AF;--org:#D94100;--org2:#F97316;--ok:#10B981;--err:#EF4444}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{width:100%;max-width:100vw;overflow-x:hidden;background:var(--bg);color:var(--txt);font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;font-size:15px;line-height:1.4;padding-bottom:calc(24px + env(safe-area-inset-bottom))}
.wrap{max-width:520px;margin:0 auto;padding:12px}
.hdr{display:flex;align-items:center;justify-content:space-between;background:var(--card);border:1px solid var(--brd);border-radius:14px;padding:12px 14px;margin-bottom:12px}
.brand{display:flex;align-items:center;gap:10px}
.brand-t{font-weight:800;font-size:16px;letter-spacing:.3px;color:#FFF}
.brand-s{font-size:11px;color:var(--mut)}
.btn-out{background:#262A34;color:#FFF;border:1px solid var(--brd);border-radius:8px;padding:6px 10px;font-size:12px;font-weight:600;cursor:pointer}
.card{background:var(--card);border:1px solid var(--brd);border-radius:14px;padding:14px;margin-bottom:12px}
.card-h{font-size:15px;font-weight:700;margin-bottom:10px;display:flex;align-items:center;justify-content:space-between;color:#FFF}
.lbl{display:block;font-size:12px;font-weight:600;color:#D1D5DB;margin:10px 0 5px}
.lbl:first-child{margin-top:0}
input,select,textarea{width:100%;max-width:100%;background:var(--inp);border:1px solid #4B5563;border-radius:10px;padding:11px 12px;color:#FFFFFF;font-size:15px;font-weight:600;outline:none}
input:focus,select:focus,textarea:focus{border-color:var(--org2)}
textarea{min-height:68px;resize:vertical}
.row{display:flex;gap:10px;align-items:stretch}
.col{flex:1;min-width:0;width:0}
.stat-grid{display:flex;gap:10px;margin-bottom:12px}
.stat{flex:1;min-width:0;background:var(--card);border:1px solid var(--brd);border-radius:12px;padding:12px}
.stat-l{font-size:11px;color:var(--mut);margin-bottom:4px}
.stat-v{font-size:19px;font-weight:800;color:var(--org2)}
.tabs{display:flex;gap:8px;margin-bottom:12px}
.tab{flex:1;padding:11px;border-radius:10px;border:1px solid var(--brd);background:var(--card);color:#FFF;font-weight:700;font-size:14px;cursor:pointer;text-align:center}
.tab.act{background:var(--org);border-color:var(--org2)}
.cnt-box{display:flex;align-items:center;justify-content:space-between;background:var(--inp);border:1px solid #4B5563;border-radius:10px;padding:4px}
.cnt-b{width:36px;height:36px;border-radius:8px;border:none;background:#262A34;color:#FFF;font-size:20px;font-weight:700;cursor:pointer}
.cnt-v{font-size:16px;font-weight:800;color:#FFF}
.btn-plus{width:34px;height:34px;border-radius:9px;border:none;background:var(--org);color:#FFF;font-size:22px;font-weight:800;cursor:pointer;display:flex;align-items:center;justify-content:center}
.j-item{background:#13161C;border:1px solid #4B5563;border-radius:12px;padding:12px;margin-top:10px}
.j-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px}
.j-del{background:#3F1D1D;color:#FCA5A5;border:1px solid #7F1D1D;border-radius:7px;padding:4px 9px;font-size:12px;font-weight:700;cursor:pointer}
.chk{display:flex;align-items:center;justify-content:space-between;background:var(--inp);border:1px solid #4B5563;border-radius:10px;padding:10px 12px;margin-top:8px;cursor:pointer;user-select:none}
.chk.on{border-color:var(--org2);background:rgba(217,65,0,.16)}
.chk-l{display:flex;align-items:center;gap:10px}
.box{width:22px;height:22px;border-radius:6px;border:2px solid #6B7280;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:900;color:transparent;background:#111318;flex-shrink:0}
.chk.on .box{background:var(--org);border-color:var(--org2);color:#FFF}
.chk-t{font-size:14px;font-weight:600;color:#FFF}
.chk-s{font-size:11px;color:var(--org2);font-weight:700}
.crew-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:6px}
.crew-item{display:flex;align-items:center;gap:8px;background:var(--inp);border:1px solid #4B5563;border-radius:10px;padding:10px;cursor:pointer;user-select:none}
.crew-item.selected{border-color:var(--org2);background:rgba(217,65,0,.22)}
.crew-dot{width:20px;height:20px;border-radius:50%;border:2px solid #6B7280;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:900;color:transparent;flex-shrink:0}
.crew-item.selected .crew-dot{background:var(--org);border-color:var(--org2);color:#FFF}
.crew-name{font-size:13px;font-weight:700;color:#FFF;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.btn-main{width:100%;padding:14px;border-radius:12px;border:none;background:var(--org);color:#FFF;font-size:16px;font-weight:800;cursor:pointer;margin-top:12px}
.btn-main:disabled{opacity:.5}
.btn-sec{width:100%;padding:10px;border-radius:10px;border:1px solid var(--org2);background:rgba(217,65,0,.15);color:#FFF;font-size:14px;font-weight:700;cursor:pointer;margin-top:8px}
.ord-card{background:#14171F;border:1.5px solid var(--org);border-radius:12px;padding:12px;margin-bottom:10px}
.ord-row{font-size:13px;color:#E5E7EB;margin-top:4px}
.ord-row b{color:#FFF}
.trip-it{border-bottom:1px solid var(--brd);padding:10px 0}
.trip-it:last-child{border-bottom:none}
.badge{display:inline-block;padding:2px 8px;border-radius:6px;font-size:11px;font-weight:700;background:#262A34;color:#FDBA74}
.hid{display:none!important}
.msg{padding:10px;border-radius:10px;font-size:13px;font-weight:600;margin-top:10px;text-align:center}
.msg.ok{background:rgba(16,185,129,.18);color:#6EE7B7;border:1px solid #059669}
.msg.err{background:rgba(239,68,68,.18);color:#FCA5A5;border:1px solid #DC2626}
.ver-footer{text-align:center;font-size:11px;color:#6B7280;margin-top:14px}
</style>
</head>
<body>
<div class="wrap">
  <div class="hdr">
    <div class="brand">
      <svg width="36" height="36" viewBox="0 0 64 64" fill="none">
        <circle cx="20" cy="18" r="8" stroke="#D94100" stroke-width="4"/>
        <circle cx="20" cy="18" r="2.5" fill="#D94100"/>
        <circle cx="46" cy="20" r="6" stroke="#D94100" stroke-width="3.5"/>
        <circle cx="32" cy="44" r="11" stroke="#D94100" stroke-width="4.5"/>
        <circle cx="32" cy="44" r="3.5" fill="#D94100"/>
        <path d="M13 22L22 49M42 50L51 23M20 10L46 14" stroke="#D94100" stroke-width="3" stroke-linecap="round"/>
      </svg>
      <div>
        <div class="brand-t">РЕМАТЕХ-ГРУПП</div>
        <div class="brand-s" id="userLabel">Авторизация...</div>
      </div>
    </div>
    <button class="btn-out hid" id="btnLogout" onclick="logout()">Выйти / ПИН</button>
  </div>

  <!-- ВХОД ПО ПИН-КОДУ -->
  <div class="card" id="loginCard">
    <div class="card-h">Вход в личный кабинет</div>
    <label class="lbl">Введите ваш 4-значный ПИН-код</label>
    <input type="password" inputmode="numeric" maxlength="4" id="pinInput" placeholder="••••" onkeydown="if(event.key==='Enter')doLogin()">
    <button class="btn-main" id="btnLogin" onclick="doLogin()">Войти</button>
    <div id="loginMsg"></div>
  </div>

  <!-- ОСНОВНОЙ ИНТЕРФЕЙС -->
  <div id="appArea" class="hid">
    <div class="stat-grid">
      <div class="stat">
        <div class="stat-l" id="lblStatZp">ЗП за месяц</div>
        <div class="stat-v" id="statZp">0 ₽</div>
      </div>
      <div class="stat">
        <div class="stat-l" id="lblStatSut">Суточные (>299.99 км)</div>
        <div class="stat-v" id="statSut">0 ₽</div>
      </div>
    </div>

    <!-- ВКЛАДКИ АДМИНА -->
    <div class="tabs hid" id="adminTabs">
      <div class="tab act" id="tabWork" onclick="switchTab('work')">Учет и выезды</div>
      <div class="tab" id="tabOrder" onclick="switchTab('order')">Назначить наряд</div>
    </div>

    <!-- БЛОК АКТИВНЫХ НАРЯДОВ -->
    <div id="ordersSection" class="hid">
      <div class="card-h" style="padding:0 2px"><span>📋 Активные наряды</span><span class="badge" id="ordersCount">0</span></div>
      <div id="ordersList"></div>
    </div>

    <!-- ВКЛАДКА УЧЕТА ВЫЕЗДОВ -->
    <div id="workSection">
      <div class="card" id="formCard">
        <div class="card-h">Новая запись о работе</div>

        <div id="adminEmpWrap" class="hid">
          <label class="lbl">Сотрудник</label>
          <select id="empSelect"></select>
        </div>

        <label class="lbl">Объект / Заказчик / Примечание</label>
        <input type="text" id="objInput" placeholder="Например: Неруд прогресс">

        <div class="row">
          <div class="col">
            <label class="lbl">Дата выезда</label>
            <input type="date" id="dateInput">
          </div>
          <div class="col">
            <label class="lbl">Дней выезда</label>
            <div class="cnt-box">
              <button type="button" class="cnt-b" onclick="chgDays(-1)">−</button>
              <span class="cnt-v" id="daysVal">1</span>
              <button type="button" class="cnt-b" onclick="chgDays(1)">+</button>
            </div>
          </div>
        </div>

        <label class="lbl">Пробег за выезд, КМ (туда-обратно)</label>
        <input type="number" inputmode="decimal" id="kmInput" placeholder="0" oninput="recalc()">

        <div style="margin-top:14px;padding-top:12px;border-top:1px solid var(--brd)">
          <div class="card-h" style="margin-bottom:4px">
            <span>Стыки <span class="badge" id="jTotalBadge">0 шт.</span></span>
            <button type="button" class="btn-plus" onclick="addJoint()">+</button>
          </div>
          <div id="jointsList"></div>
        </div>

        <div style="margin-top:14px;padding-top:12px;border-top:1px solid var(--brd)">
          <div class="card-h" style="margin-bottom:6px">Дополнительные работы</div>

          <div class="chk" id="chkDem" onclick="toggleMainChk('dem')">
            <div class="chk-l">
              <div class="box">✓</div>
              <div>
                <div class="chk-t">Демонтаж конвейера ≤ 30 м</div>
                <div class="chk-s hid" id="subDem">Включено в выезд</div>
              </div>
            </div>
            <div style="font-weight:800;color:#FDBA74">+3 500 ₽</div>
          </div>

          <div class="row" style="margin-top:6px">
            <div class="col">
              <label class="lbl">Работа на складе, ₽</label>
              <input type="number" inputmode="numeric" id="skladInput" placeholder="0" oninput="recalc()">
            </div>
            <div class="col">
              <label class="lbl">Доп. доплаты, ₽</label>
              <input type="number" inputmode="numeric" id="extraInput" placeholder="0" oninput="recalc()">
            </div>
          </div>

          <label class="lbl">Фото выезда (необязательно)</label>
          <input type="file" id="photoInput" accept="image/*" onchange="handlePhoto(this)">
          <div id="photoStatus" style="font-size:12px;color:var(--mut);margin-top:4px"></div>
        </div>

        <div style="background:#111318;border:1px solid var(--org);border-radius:12px;padding:12px;margin-top:14px">
          <div style="display:flex;justify-content:space-between;font-size:13px;color:#D1D5DB">
            <span>Дорога: <b id="calcRoad">0 ₽</b></span>
            <span>Стыки: <b id="calcJoints">0 ₽</b></span>
          </div>
          <div style="display:flex;justify-content:space-between;align-items:center;margin-top:6px;padding-top:6px;border-top:1px solid #262A34">
            <span style="font-weight:700">Итого за запись:</span>
            <span style="font-size:18px;font-weight:900;color:var(--org2)" id="calcTotal">0 ₽</span>
          </div>
          <div style="font-size:12px;color:#6EE7B7;margin-top:4px" id="calcSutText">Суточные: 0 ₽</div>
        </div>

        <button class="btn-main" id="btnSave" onclick="saveTrip()">Сохранить и отправить</button>
        <div id="saveMsg"></div>
      </div>

      <div class="card">
        <div class="card-h">
          <span>История записей</span>
          <select id="filterEmp" class="hid" style="width:auto;padding:5px 8px;font-size:12px" onchange="renderTrips()"></select>
        </div>
        <div id="tripsList"><div style="color:var(--mut);font-size:13px">Загрузка...</div></div>
      </div>
    </div>

    <!-- ВКЛАДКА НАЗНАЧЕНИЯ НАРЯДА (АДМИН) -->
    <div id="orderSection" class="hid">
      <div class="card">
        <div class="card-h">Новый наряд на выезд</div>
        <label class="lbl">Выберите бригаду <span class="badge" id="crewBadge">Выбрано: 0</span></label>
        <div class="crew-grid" id="crewGrid"></div>

        <label class="lbl">Дата и время сбора / выезда</label>
        <input type="text" id="ordDate" placeholder="Например: 15.12.26 к 10:00, от Аверсники">

        <label class="lbl">Заказчик / Объект</label>
        <input type="text" id="ordLoc" placeholder="Например: АЛЬФА-ГРУПП">

        <label class="lbl">Ссылка на Яндекс.Карты</label>
        <input type="url" id="ordMap" placeholder="https://yandex.ru/maps/...">

        <label class="lbl">Контакт на объекте (телефон, имя)</label>
        <input type="text" id="ordContact" placeholder="Антон +7-926-870-76-97">

        <label class="lbl">Техника и машина</label>
        <input type="text" id="ordEquip" placeholder="Машина 370, Пресс 1000">

        <label class="lbl">Лента с собой и стыки</label>
        <textarea id="ordTask" placeholder="Лента конвейерная 800 EP315/3 - 24,5 п.м., стыковка 3 шт"></textarea>

        <div class="row">
          <div class="col">
            <label class="lbl">Менеджер</label>
            <input type="text" id="ordMgr" placeholder="Богутинский М.С.">
          </div>
          <div class="col">
            <label class="lbl">Пробег, КМ</label>
            <input type="number" id="ordKm" placeholder="84">
          </div>
        </div>

        <button class="btn-main" id="btnSendOrder" onclick="sendOrder()">Отправить наряд в MAX</button>
        <div id="orderMsg"></div>
      </div>
    </div>
  </div>
  <div class="ver-footer">Версия интерфейса: v29 (Verified URL + Full Fix)</div>
</div>

<script>
const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/AKfycby8kszA6mBFlA_1UpmRSBczVjkE8PWGBJ2dO5YqJ_w9dYrkmyyO2xXt0zSo6nBREYfK/exec";
const BELT_RATES = {500:3000,650:3500,800:4000,1000:4500,1200:5000,1400:5500,1600:6000,1800:6500,2000:7000};
const DEFAULT_EMPS = ["Брякотин О.А.","Васильев Е.Р.","Вовченко Н.С.","Карпов А.С.","Малышев П.А.","Мареев И.В.","Пузаков В.А.","Солдатенко Н.Н.","Макушин Н.Н.","Стадниченко Н.С."];

let state = {
  pin: localStorage.getItem("rt_pin") || "",
  role: "",
  employee: "",
  employees: DEFAULT_EMPS,
  maxUserId: "",
  days: 1,
  dem: false,
  joints: [],
  selectedCrew: [],
  photoBase64: "",
  trips: [],
  orders: []
};

window.addEventListener("DOMContentLoaded", () => {
  try {
    if (window.WebApp) {
      window.WebApp.ready();
      window.WebApp.expand();
      const u = window.WebApp.initDataUnsafe && window.WebApp.initDataUnsafe.user;
      if (u && u.id) state.maxUserId = String(u.id);
    }
  } catch (e) {}

  document.getElementById("dateInput").value = new Date().toISOString().slice(0,10);
  if (state.pin) {
    document.getElementById("pinInput").value = state.pin;
    doLogin(true);
  }
});

async function api(payload) {
  const res = await fetch(GOOGLE_SCRIPT_URL, {
    method: "POST",
    body: JSON.stringify(payload)
  });
  return await res.json();
}

async function doLogin(auto = false) {
  const pin = document.getElementById("pinInput").value.trim();
  const msg = document.getElementById("loginMsg");
  if (!pin) {
    msg.innerHTML = '<div class="msg err">Введите 4-значный ПИН-код</div>';
    return;
  }
  msg.innerHTML = '<div class="msg ok">Проверка доступа...</div>';
  try {
    const r = await api({ action: "login", pin: pin, maxUserId: state.maxUserId });
    if (r.status !== "ok") {
      msg.innerHTML = `<div class="msg err">${r.message || "Неверный ПИН-код"}</div>`;
      if (auto) localStorage.removeItem("rt_pin");
      return;
    }
    state.pin = pin;
    state.role = r.role;
    state.employee = r.employee;
    if (r.employees && r.employees.length) state.employees = r.employees;
    localStorage.setItem("rt_pin", pin);

    document.getElementById("loginCard").classList.add("hid");
    document.getElementById("appArea").classList.remove("hid");
    document.getElementById("btnLogout").classList.remove("hid");
    document.getElementById("userLabel").textContent = state.employee;

    setupRoleUI();
    await loadData();
  } catch (e) {
    msg.innerHTML = '<div class="msg err">Ошибка сети при входе. Проверьте интернет или развертывание скрипта.</div>';
  }
}

function logout() {
  localStorage.removeItem("rt_pin");
  location.reload();
}

function setupRoleUI() {
  const isAdmin = state.role === "admin";
  const isDir = state.role === "director";

  if (isAdmin) {
    document.getElementById("adminTabs").classList.remove("hid");
    document.getElementById("adminEmpWrap").classList.remove("hid");
    const sel = document.getElementById("empSelect");
    sel.innerHTML = state.employees.map(e => `<option value="${e}">${e}</option>`).join("");
    buildCrewGrid();
  }

  if (isDir) {
    document.getElementById("formCard").classList.add("hid");
  }

  if (isAdmin || isDir) {
    document.getElementById("lblStatZp").textContent = "ЗП бригады (мес)";
    document.getElementById("lblStatSut").textContent = "Суточные бригады";
    const flt = document.getElementById("filterEmp");
    flt.classList.remove("hid");
    flt.innerHTML = '<option value="ALL">Все сотрудники</option>' + state.employees.map(e => `<option value="${e}">${e}</option>`).join("");
  }
}

function switchTab(t) {
  document.getElementById("tabWork").classList.toggle("act", t === "work");
  document.getElementById("tabOrder").classList.toggle("act", t === "order");
  document.getElementById("workSection").classList.toggle("hid", t !== "work");
  document.getElementById("orderSection").classList.toggle("hid", t !== "order");
}

function buildCrewGrid() {
  const grid = document.getElementById("crewGrid");
  grid.innerHTML = state.employees.map(name => {
    const sel = state.selectedCrew.includes(name);
    return `<div class="crew-item ${sel ? "selected" : ""}" data-emp="${name}" onclick="toggleCrew('${name}')">
      <div class="crew-dot">✓</div>
      <div class="crew-name">${name}</div>
    </div>`;
  }).join("");
  document.getElementById("crewBadge").textContent = `Выбрано: ${state.selectedCrew.length}`;
}

function toggleCrew(name) {
  const idx = state.selectedCrew.indexOf(name);
  if (idx >= 0) state.selectedCrew.splice(idx, 1);
  else state.selectedCrew.push(name);
  buildCrewGrid();
}

function chgDays(d) {
  state.days = Math.max(1, state.days + d);
  document.getElementById("daysVal").textContent = state.days;
  recalc();
}

function addJoint() {
  state.joints.push({ width: 1000, qty: 1, per: false, night: false, wknd: false });
  renderJoints();
  recalc();
}

function removeJoint(i) {
  state.joints.splice(i, 1);
  renderJoints();
  recalc();
}

function updJoint(i, key, val) {
  if (key === "qty") state.joints[i].qty = Math.max(1, state.joints[i].qty + val);
  else if (key === "width") state.joints[i].width = Number(val);
  else state.joints[i][key] = !state.joints[i][key];
  renderJoints();
  recalc();
}

function renderJoints() {
  const box = document.getElementById("jointsList");
  const totalQ = state.joints.reduce((s, j) => s + j.qty, 0);
  document.getElementById("jTotalBadge").textContent = `${totalQ} шт.`;

  if (!state.joints.length) {
    box.innerHTML = '<div style="font-size:12px;color:var(--mut);margin-top:6px">Нажмите «+» справа, чтобы добавить стык</div>';
    return;
  }

  box.innerHTML = state.joints.map((j, i) => `
    <div class="j-item">
      <div class="j-top">
        <span style="font-weight:800;font-size:13px;color:var(--org2)">Стык #${i + 1}</span>
        <button type="button" class="j-del" onclick="removeJoint(${i})">✕ Удалить</button>
      </div>
      <div class="row">
        <div class="col">
          <label class="lbl">Ширина ленты</label>
          <select onchange="updJoint(${i},'width',this.value)">
            ${Object.entries(BELT_RATES).map(([w, r]) => `<option value="${w}" ${j.width==w?"selected":""}>${w} мм (${r} ₽)</option>`).join("")}
          </select>
        </div>
        <div class="col">
          <label class="lbl">Количество</label>
          <div class="cnt-box">
            <button type="button" class="cnt-b" onclick="updJoint(${i},'qty',-1)">−</button>
            <span class="cnt-v">${j.qty}</span>
            <button type="button" class="cnt-b" onclick="updJoint(${i},'qty',1)">+</button>
          </div>
        </div>
      </div>
      <div class="chk ${j.per?"on":""}" onclick="updJoint(${i},'per')">
        <div class="chk-l"><div class="box">✓</div><div><div class="chk-t">Переклад (+1 500 ₽/шт)</div>${j.per?'<div class="chk-s">Добавлено к этому стыку</div>':''}</div></div>
        <div style="font-weight:700;font-size:13px">+${(1500*j.qty).toLocaleString()} ₽</div>
      </div>
      <div class="chk ${j.night?"on":""}" onclick="updJoint(${i},'night')">
        <div class="chk-l"><div class="box">✓</div><div><div class="chk-t">Ночной стык (+2 500 ₽/шт)</div>${j.night?'<div class="chk-s">Добавлено к этому стыку</div>':''}</div></div>
        <div style="font-weight:700;font-size:13px">+${(2500*j.qty).toLocaleString()} ₽</div>
      </div>
      <div class="chk ${j.wknd?"on":""}" onclick="updJoint(${i},'wknd')">
        <div class="chk-l"><div class="box">✓</div><div><div class="chk-t">Выходной стык (+2 500 ₽/шт)</div>${j.wknd?'<div class="chk-s">Добавлено к этому стыку</div>':''}</div></div>
        <div style="font-weight:700;font-size:13px">+${(2500*j.qty).toLocaleString()} ₽</div>
      </div>
    </div>
  `).join("");
}

function toggleMainChk(k) {
  if (k === "dem") {
    state.dem = !state.dem;
    document.getElementById("chkDem").classList.toggle("on", state.dem);
    document.getElementById("subDem").classList.toggle("hid", !state.dem);
  }
  recalc();
}

function recalc() {
  const km = Math.max(0, Number(document.getElementById("kmInput").value) || 0);
  const kmRate = km === 0 ? 0 : (km < 300 ? 4 : (km < 600 ? 6 : 8));
  const roadPay = Math.round(km * kmRate);

  let jointsBase = 0, perCount = 0, nightCount = 0, wkndCount = 0, jointsQty = 0;
  const descArr = [];

  state.joints.forEach(j => {
    const base = (BELT_RATES[j.width] || 0) * j.qty;
    jointsBase += base;
    jointsQty += j.qty;
    const tags = [];
    if (j.per) { perCount += j.qty; tags.push("Перекл."); }
    if (j.night) { nightCount += j.qty; tags.push("Ночн."); }
    if (j.wknd) { wkndCount += j.qty; tags.push("Вых."); }
    descArr.push(`${j.width}мм×${j.qty}${tags.length ? "["+tags.join(",")+"]" : ""}`);
  });

  const perPay = perCount * 1500;
  const nightPay = nightCount * 2500;
  const wkndPay = wkndCount * 2500;
  const demPay = state.dem ? 3500 : 0;
  const skladPay = Math.max(0, Number(document.getElementById("skladInput").value) || 0);
  const extraPay = Math.max(0, Number(document.getElementById("extraInput").value) || 0);

  const totalJointsAll = jointsBase + perPay + nightPay + wkndPay;
  const totalZp = roadPay + totalJointsAll + demPay + skladPay + extraPay;
  const sut = km > 299.99 ? state.days * 1400 : 0;

  document.getElementById("calcRoad").textContent = `${roadPay.toLocaleString()} ₽`;
  document.getElementById("calcJoints").textContent = `${totalJointsAll.toLocaleString()} ₽`;
  document.getElementById("calcTotal").textContent = `${totalZp.toLocaleString()} ₽`;
  document.getElementById("calcSutText").textContent = `Суточные (${state.days} дн.): ${sut.toLocaleString()} ₽`;

  return {
    km, kmRate, roadPay, jointsQty, jointsBase,
    perCount, nightCount, wkndCount, demPay, skladPay, extraPay,
    totalZp, sut, jointsDesc: descArr.join("; ")
  };
}

function handlePhoto(inp) {
  const file = inp.files && inp.files[0];
  if (!file) { state.photoBase64 = ""; return; }
  document.getElementById("photoStatus").textContent = "Сжатие фото...";
  const reader = new FileReader();
  reader.onload = e => {
    const img = new Image();
    img.onload = () => {
      const c = document.createElement("canvas");
      const max = 1280;
      let w = img.width, h = img.height;
      if (w > max || h > max) {
        if (w > h) { h = Math.round(h * max / w); w = max; }
        else { w = Math.round(w * max / h); h = max; }
      }
      c.width = w; c.height = h;
      c.getContext("2d").drawImage(img, 0, 0, w, h);
      state.photoBase64 = c.toDataURL("image/jpeg", 0.75);
      document.getElementById("photoStatus").textContent = "✅ Фото готово к отправке";
    };
    img.src = e.target.result;
  };
  reader.readAsDataURL(file);
}

async function saveTrip() {
  const btn = document.getElementById("btnSave");
  const msg = document.getElementById("saveMsg");
  const calc = recalc();
  const rawDate = document.getElementById("dateInput").value;
  if (!rawDate) { msg.innerHTML = '<div class="msg err">Укажите дату выезда</div>'; return; }

  const parts = rawDate.split("-");
  const dateRu = `${parts[2]}.${parts[1]}.${parts[0]}`;
  const emp = state.role === "admin" ? document.getElementById("empSelect").value : state.employee;
  const obj = document.getElementById("objInput").value.trim();

  btn.disabled = true;
  msg.innerHTML = '<div class="msg ok">Сохранение в таблицу...</div>';

  try {
    const r = await api({
      action: "save_trip",
      pin: state.pin,
      maxUserId: state.maxUserId,
      employee: emp,
      date: dateRu,
      days: state.days,
      objectName: obj,
      km: calc.km,
      kmRate: calc.kmRate,
      roadPay: calc.roadPay,
      jointsDesc: calc.jointsDesc,
      jointsCount: calc.jointsQty,
      jointsTotalPay: calc.jointsBase,
      perCount: calc.perCount,
      nightCount: calc.nightCount,
      weekendCount: calc.wkndCount,
      demontazh: state.dem,
      skladPay: calc.skladPay,
      extraPay: calc.extraPay,
      totalZp: calc.totalZp,
      sut: calc.sut,
      photoBase64: state.photoBase64
    });

    if (r.status === "ok") {
      msg.innerHTML = '<div class="msg ok">✅ Запись сохранена!</div>';
      state.joints = [];
      state.days = 1;
      state.dem = false;
      state.photoBase64 = "";
      document.getElementById("daysVal").textContent = "1";
      document.getElementById("kmInput").value = "";
      document.getElementById("objInput").value = "";
      document.getElementById("skladInput").value = "";
      document.getElementById("extraInput").value = "";
      document.getElementById("photoInput").value = "";
      document.getElementById("photoStatus").textContent = "";
      document.getElementById("chkDem").classList.remove("on");
      document.getElementById("subDem").classList.add("hid");
      renderJoints();
      recalc();
      await loadData();
    } else {
      msg.innerHTML = `<div class="msg err">${r.message || "Ошибка сохранения"}</div>`;
    }
  } catch (e) {
    msg.innerHTML = '<div class="msg err">Ошибка соединения с сервером</div>';
  }
  btn.disabled = false;
}

async function sendOrder() {
  const btn = document.getElementById("btnSendOrder");
  const msg = document.getElementById("orderMsg");

  let crewList = [...state.selectedCrew];
  if (!crewList.length) {
    document.querySelectorAll("#crewGrid .crew-item.selected").forEach(el => {
      const nm = el.getAttribute("data-emp") || el.innerText.replace("✓", "").trim();
      if (nm) crewList.push(nm);
    });
  }

  if (!crewList.length) {
    msg.innerHTML = '<div class="msg err">Выберите хотя бы одного сотрудника</div>';
    return;
  }
  const orderDate = document.getElementById("ordDate").value.trim();
  const location = document.getElementById("ordLoc").value.trim();
  if (!orderDate || !location) {
    msg.innerHTML = '<div class="msg err">Заполните дату/сбор и заказчика</div>';
    return;
  }

  btn.disabled = true;
  msg.innerHTML = '<div class="msg ok">Отправка наряда бригаде...</div>';

  try {
    const r = await api({
      action: "send_order",
      pin: state.pin,
      crew: crewList,
      employees: crewList,
      employee: crewList.join(", "),
      orderDate: orderDate,
      location: location,
      mapUrl: document.getElementById("ordMap").value.trim(),
      contact: document.getElementById("ordContact").value.trim(),
      equipment: document.getElementById("ordEquip").value.trim(),
      task: document.getElementById("ordTask").value.trim(),
      manager: document.getElementById("ordMgr").value.trim(),
      planKm: document.getElementById("ordKm").value.trim()
    });

    if (r.status === "ok") {
      msg.innerHTML = `<div class="msg ok">✅ Наряд отправлен! (${r.delivery || "Готово"})</div>`;
      state.selectedCrew = [];
      buildCrewGrid();
      ["ordDate","ordLoc","ordMap","ordContact","ordEquip","ordTask","ordMgr","ordKm"].forEach(id => document.getElementById(id).value = "");
      await loadData();
    } else {
      msg.innerHTML = `<div class="msg err">${r.message || "Ошибка отправки"}</div>`;
    }
  } catch (e) {
    msg.innerHTML = '<div class="msg err">Ошибка сети</div>';
  }
  btn.disabled = false;
}

async function loadData() {
  try {
    const r = await api({ action: "get_data", pin: state.pin });
    if (r.status === "ok") {
      state.trips = r.trips || [];
      state.orders = r.orders || [];
      renderOrders();
      renderTrips();
    }
  } catch (e) {}
}

function renderOrders() {
  const sec = document.getElementById("ordersSection");
  const list = document.getElementById("ordersList");
  document.getElementById("ordersCount").textContent = state.orders.length;

  if (!state.orders.length) {
    sec.classList.add("hid");
    return;
  }
  sec.classList.remove("hid");
  list.innerHTML = state.orders.map((o, idx) => `
    <div class="ord-card">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <b style="color:var(--org2);font-size:15px">${o.location || "Выезд"}</b>
        <span class="badge">${o.orderDate}</span>
      </div>
      <div class="ord-row">👷 Бригада: <b>${o.crew}</b></div>
      ${o.equipment ? `<div class="ord-row">🚛 Техника: <b>${o.equipment}</b></div>` : ""}
      ${o.task ? `<div class="ord-row">🔧 Задача: ${o.task}</div>` : ""}
      ${o.contact ? `<div class="ord-row">📞 Контакт: <b>${o.contact}</b></div>` : ""}
      ${o.manager ? `<div class="ord-row">👤 Менеджер: ${o.manager}</div>` : ""}
      ${o.planKm ? `<div class="ord-row">🚗 Пробег: <b>${o.planKm} км</b></div>` : ""}
      ${o.mapUrl ? `<a href="${o.mapUrl}" target="_blank" style="display:inline-block;margin-top:8px;color:#60A5FA;font-weight:700;font-size:13px;text-decoration:none">🗺 Открыть Яндекс.Карты ↗</a>` : ""}
      ${state.role !== "director" ? `<button type="button" class="btn-sec" onclick="fillFromOrder(${idx})">Заполнить отчет по наряду</button>` : ""}
    </div>
  `).join("");
}

function fillFromOrder(idx) {
  const o = state.orders[idx];
  if (!o) return;
  switchTab("work");
  document.getElementById("objInput").value = o.location || "";
  if (o.planKm) document.getElementById("kmInput").value = parseFloat(o.planKm) || "";
  const m = String(o.orderDate || "").match(/(\d{2})\.(\d{2})\.(\d{2,4})/);
  if (m) {
    const yr = m[3].length === 2 ? "20" + m[3] : m[3];
    document.getElementById("dateInput").value = `${yr}-${m[2]}-${m[1]}`;
  }
  recalc();
  document.getElementById("formCard").scrollIntoView({ behavior: "smooth" });
}

function renderTrips() {
  const box = document.getElementById("tripsList");
  const flt = document.getElementById("filterEmp").value || "ALL";
  const curMonth = "." + String(new Date().getMonth() + 1).padStart(2, "0") + "." + new Date().getFullYear();

  let sumZp = 0, sumSut = 0;
  const filtered = state.trips.filter(t => {
    if ((state.role === "admin" || state.role === "director") && flt !== "ALL" && t.employee !== flt) return false;
    if (String(t.date).includes(curMonth)) {
      sumZp += Number(t.totalZp) || 0;
      sumSut += Number(t.sut) || 0;
    }
    return true;
  });

  document.getElementById("statZp").textContent = `${sumZp.toLocaleString()} ₽`;
  document.getElementById("statSut").textContent = `${sumSut.toLocaleString()} ₽`;

  if (!filtered.length) {
    box.innerHTML = '<div style="color:var(--mut);font-size:13px">Записей пока нет</div>';
    return;
  }

  box.innerHTML = filtered.map(t => `
    <div class="trip-it">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div><b>${t.date}</b> · <span style="color:var(--org2);font-weight:700">${t.employee}</span></div>
        <div style="font-weight:800;color:#FFF">${Number(t.totalZp).toLocaleString()} ₽</div>
      </div>
      ${t.objectName ? `<div style="font-size:13px;color:#E5E7EB;margin-top:3px">📍 ${t.objectName}</div>` : ""}
      <div style="font-size:12px;color:var(--mut);margin-top:3px">
        ${t.km} км · ${t.days || 1} дн. · Стыков: ${t.jointsCount || 0} шт.
        ${Number(t.sut) > 0 ? ` · <span style="color:#6EE7B7">Суточные: ${t.sut} ₽</span>` : ""}
      </div>
      <div style="display:flex;gap:10px;align-items:center;margin-top:6px">
        ${t.photoUrl ? `<a href="${t.photoUrl}" target="_blank" style="font-size:12px;color:#60A5FA;font-weight:700;text-decoration:none">📷 Фото</a>` : ""}
        ${state.role !== "director" && t.recordId ? `<button type="button" class="j-del" onclick="delTrip('${t.recordId}')">🗑 Удалить</button>` : ""}
      </div>
    </div>
  `).join("");
}

async function delTrip(id) {
  if (!confirm("Удалить эту запись из журнала?")) return;
  try {
    const r = await api({ action: "delete_trip", pin: state.pin, recordId: id });
    if (r.status === "ok") await loadData();
    else alert(r.message || "Ошибка удаления");
  } catch (e) {
    alert("Ошибка сети");
  }
}

renderJoints();
</script>
</body>
</html>
