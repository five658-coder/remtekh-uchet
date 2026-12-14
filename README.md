<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>РЕМАТЕХ-ГРУПП — Учет выездов</title>
<script src="https://st.max.ru/js/max-web-app.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{background:#101216;color:#FFF;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif;font-size:15px;line-height:1.35;overflow-x:hidden;max-width:100vw;padding-bottom:calc(28px + env(safe-area-inset-bottom))}
.app{max-width:520px;margin:0 auto;padding:12px;width:100%}
.hdr{display:flex;align-items:center;justify-content:space-between;background:#1A1D24;border:1px solid #374151;border-radius:14px;padding:10px 14px;margin-bottom:12px}
.brand{display:flex;align-items:center;gap:10px;min-width:0}
.brand-txt{font-weight:800;font-size:16px;letter-spacing:.4px;color:#FFF;white-space:nowrap}
.brand-sub{font-size:11px;color:#F97316;font-weight:600}
.btn-out{background:#262A34;color:#FFF;border:1px solid #4B5563;border-radius:8px;padding:6px 10px;font-size:12px;font-weight:600;cursor:pointer;flex-shrink:0}
.card{background:#1A1D24;border:1px solid #374151;border-radius:14px;padding:14px;margin-bottom:12px;width:100%}
.ttl{font-size:14px;font-weight:700;color:#F97316;text-transform:uppercase;letter-spacing:.5px;margin-bottom:10px;display:flex;align-items:center;justify-content:space-between}
.lbl{display:block;font-size:12px;font-weight:600;color:#D1D5DB;margin-bottom:5px}
.inp,.sel{width:100%;max-width:100%;background:#0D0F12;color:#FFF;border:1.5px solid #4B5563;border-radius:10px;padding:11px 12px;font-size:15px;font-weight:600;outline:none;appearance:none}
.inp:focus,.sel:focus{border-color:#D94100}
.row{display:flex;gap:10px;width:100%;margin-bottom:10px}
.col{flex:1;min-width:0}
.cnt{display:flex;align-items:center;background:#0D0F12;border:1.5px solid #4B5563;border-radius:10px;overflow:hidden;height:44px}
.cnt button{width:40px;height:100%;background:#262A34;color:#FFF;border:none;font-size:20px;font-weight:700;cursor:pointer}
.cnt button:active{background:#D94100}
.cnt span{flex:1;text-align:center;font-weight:700;font-size:16px;color:#FFF}
.btn-plus{width:34px;height:34px;border-radius:10px;background:#D94100;color:#FFF;border:none;font-size:22px;font-weight:700;display:flex;align-items:center;justify-content:center;cursor:pointer}
.btn-plus:active{background:#EA580C}
.j-box{background:#13161C;border:1.5px solid #4B5563;border-radius:12px;padding:10px;margin-bottom:10px}
.j-top{display:flex;gap:8px;align-items:center;margin-bottom:8px}
.btn-del{width:36px;height:42px;background:#2A1618;color:#F87171;border:1px solid #7F1D1D;border-radius:9px;font-weight:700;cursor:pointer;flex-shrink:0}
.chk{display:flex;align-items:center;gap:10px;background:#0D0F12;border:1.5px solid #4B5563;border-radius:10px;padding:9px 11px;margin-top:6px;cursor:pointer;user-select:none}
.chk.on{border-color:#D94100;background:#231610}
.box{width:22px;height:22px;border-radius:6px;border:2px solid #6B7280;background:#1A1D24;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:900;color:transparent;flex-shrink:0}
.chk.on .box{background:#D94100;border-color:#D94100;color:#FFF}
.chk-txt{flex:1;min-width:0}
.chk-t{font-size:14px;font-weight:600;color:#FFF}
.chk-s{font-size:11px;color:#9CA3AF}
.chk.on .chk-s{color:#FDBA74}
.stats{display:flex;gap:8px;margin-bottom:12px}
.st{flex:1;min-width:0;background:#1A1D24;border:1px solid #374151;border-radius:12px;padding:10px}
.st-l{font-size:11px;color:#D1D5DB;margin-bottom:2px}
.st-v{font-size:18px;font-weight:800;color:#FFF}
.st-v.org{color:#F97316}
.tot-bar{background:#0D0F12;border:1.5px solid #D94100;border-radius:12px;padding:12px;margin:12px 0;display:flex;justify-content:space-between;align-items:center}
.btn-main{width:100%;background:#D94100;color:#FFF;border:none;border-radius:12px;padding:14px;font-size:16px;font-weight:700;cursor:pointer}
.btn-main:disabled{opacity:.5}
.tabs{display:flex;gap:8px;margin-bottom:12px}
.tab{flex:1;background:#1A1D24;color:#D1D5DB;border:1px solid #374151;border-radius:10px;padding:10px;font-weight:700;font-size:13px;text-align:center;cursor:pointer}
.tab.act{background:#D94100;color:#FFF;border-color:#D94100}
.item{background:#0D0F12;border:1px solid #374151;border-radius:10px;padding:10px;margin-bottom:8px;font-size:13px}
.item-h{display:flex;justify-content:space-between;font-weight:700;color:#FFF;margin-bottom:4px}
.item-f{display:flex;justify-content:space-between;align-items:center;margin-top:8px;padding-top:6px;border-top:1px solid #1F2937}
.badge{display:inline-block;background:#262A34;color:#FDBA74;border:1px solid #D94100;border-radius:6px;padding:2px 6px;font-size:11px;font-weight:600;margin-top:4px;margin-right:4px}
.photo-lnk{color:#F97316;font-weight:700;text-decoration:none;font-size:12px}
.btn-rm{background:#2A1618;color:#F87171;border:1px solid #7F1D1D;border-radius:7px;padding:4px 9px;font-size:12px;font-weight:600;cursor:pointer}
.hide{display:none!important}
.pin-box{text-align:center;padding:24px 14px}
.pin-inp{text-align:center;font-size:24px;letter-spacing:8px;max-width:200px;margin:14px auto}
.err{color:#F87171;font-size:13px;font-weight:600;margin-top:8px}
</style>
</head>
<body>
<div class="app">
  <div class="hdr">
    <div class="brand">
      <svg width="36" height="36" viewBox="0 0 100 100" fill="none">
        <line x1="34" y1="22" x2="66" y2="22" stroke="#D94100" stroke-width="5" stroke-linecap="round"/>
        <line x1="20" y1="53" x2="32" y2="73" stroke="#D94100" stroke-width="5" stroke-linecap="round"/>
        <line x1="84" y1="45" x2="76" y2="66" stroke="#D94100" stroke-width="5" stroke-linecap="round"/>
        <circle cx="28" cy="34" r="18" stroke="#D94100" stroke-width="5"/>
        <circle cx="28" cy="34" r="10" stroke="#D94100" stroke-width="4"/>
        <circle cx="28" cy="34" r="3.5" fill="#D94100"/>
        <circle cx="74" cy="30" r="14" stroke="#D94100" stroke-width="4.5"/>
        <circle cx="74" cy="30" r="7.5" stroke="#D94100" stroke-width="3.5"/>
        <circle cx="74" cy="30" r="2.5" fill="#D94100"/>
        <circle cx="54" cy="68" r="22" stroke="#D94100" stroke-width="5.5"/>
        <circle cx="54" cy="68" r="13" stroke="#D94100" stroke-width="4.5"/>
        <circle cx="54" cy="68" r="4.5" fill="#D94100"/>
      </svg>
      <div>
        <div class="brand-txt">РЕМАТЕХ-ГРУПП</div>
        <div class="brand-sub" id="userLabel">Авторизация...</div>
      </div>
    </div>
    <button class="btn-out hide" id="btnLogout" onclick="logout()">Выйти</button>
  </div>

  <!-- ВХОД ПО ПИН-КОДУ -->
  <div id="loginView" class="card pin-box">
    <div style="font-size:17px;font-weight:700;margin-bottom:6px">Вход в систему учета</div>
    <div style="font-size:13px;color:#D1D5DB">Введите ваш персональный 4-значный ПИН-код</div>
    <input type="tel" maxlength="4" id="pinInput" class="inp pin-inp" placeholder="••••">
    <button class="btn-main" id="btnLogin" onclick="doLogin()">Войти</button>
    <div id="loginErr" class="err"></div>
  </div>

  <!-- ОСНОВНОЙ ИНТЕРФЕЙС -->
  <div id="mainView" class="hide">
    <div id="adminTabs" class="tabs hide">
      <div class="tab act" id="tabWork" onclick="switchTab('work')">Учет выездов</div>
      <div class="tab" id="tabOrder" onclick="switchTab('order')">Назначить выезд</div>
    </div>

    <!-- СВОДКА ЗА МЕСЯЦ -->
    <div class="stats">
      <div class="st">
        <div class="st-l" id="stZpLbl">Мои начисления (месяц)</div>
        <div class="st-v org" id="stZp">0 ₽</div>
        <div style="font-size:11px;color:#9CA3AF;margin-top:2px" id="stMeta">0 выездов • 0 стыков</div>
      </div>
      <div class="st">
        <div class="st-l">Суточные (>299.99 км)</div>
        <div class="st-v" id="stSut">0 ₽</div>
        <div style="font-size:11px;color:#9CA3AF;margin-top:2px" id="stDays">0 дн. по 1 400 ₽</div>
      </div>
    </div>

    <!-- ВКЛАДКА УЧЕТА ВЫЕЗДОВ -->
    <div id="workSection">
      <div id="formCard" class="card">
        <div class="ttl">Новая смена / выезд</div>

        <div id="empSelectWrap" class="hide" style="margin-bottom:10px">
          <label class="lbl">Сотрудник</label>
          <select id="empSelect" class="sel"></select>
        </div>

        <div style="margin-bottom:10px">
          <label class="lbl">Объект / Примечание</label>
          <input type="text" id="tripObj" class="inp" placeholder="Например: Сегежский ЦБК, ЛК №56">
        </div>

        <div style="margin-bottom:10px">
          <label class="lbl">Дата выезда</label>
          <input type="date" id="tripDate" class="inp">
        </div>

        <div class="row">
          <div class="col">
            <label class="lbl">Пробег (КМ)</label>
            <input type="number" id="tripKm" class="inp" placeholder="0" inputmode="decimal" oninput="recalc()">
          </div>
          <div class="col">
            <label class="lbl">Дней выезда</label>
            <div class="cnt">
              <button type="button" onclick="chgDays(-1)">−</button>
              <span id="daysVal">1</span>
              <button type="button" onclick="chgDays(1)">+</button>
            </div>
          </div>
        </div>

        <!-- ДИНАМИЧЕСКИЕ СТЫКИ -->
        <div style="margin-top:14px;margin-bottom:12px">
          <div class="ttl" style="margin-bottom:8px">
            <span>Стыки <span id="jBadge" style="color:#FFF;font-size:12px">(0 шт.)</span></span>
            <button type="button" class="btn-plus" onclick="addJoint()">+</button>
          </div>
          <div id="jointsList"></div>
        </div>

        <!-- ОБЩИЕ ДОПЛАТЫ, СКЛАД И ДОП. ДОПЛАТЫ -->
        <div class="ttl" style="margin-top:12px">Доплаты и цех</div>
        <div class="chk" id="chkDemontazh" onclick="toggleDemontazh()">
          <div class="box">✓</div>
          <div class="chk-txt">
            <div class="chk-t">Демонтаж конвейера ≤ 30 м (+3 500 ₽)</div>
            <div class="chk-s" id="subDemontazh">Нажмите, чтобы включить в выезд</div>
          </div>
        </div>

        <div class="row" style="margin-top:10px;margin-bottom:0">
          <div class="col">
            <label class="lbl">Работа на складе, ₽</label>
            <input type="number" id="warehouseInp" class="inp" placeholder="0" inputmode="numeric" oninput="recalc()">
          </div>
          <div class="col">
            <label class="lbl">Доп. доплаты, ₽</label>
            <input type="number" id="extraInp" class="inp" placeholder="0" inputmode="numeric" oninput="recalc()">
          </div>
        </div>

        <div style="margin-top:10px">
          <label class="lbl">Фото выезда (необязательно)</label>
          <input type="file" id="photoInp" accept="image/*" class="inp" style="padding:8px;font-size:13px" onchange="handlePhoto(this)">
          <div id="photoStatus" style="font-size:12px;color:#F97316;margin-top:4px"></div>
        </div>

        <div class="tot-bar">
          <div>
            <div style="font-size:12px;color:#D1D5DB">Итого за смену (ЗП):</div>
            <div style="font-size:20px;font-weight:800;color:#F97316" id="calcZp">0 ₽</div>
          </div>
          <div style="text-align:right">
            <div style="font-size:12px;color:#D1D5DB">Суточные:</div>
            <div style="font-size:16px;font-weight:700;color:#FFF" id="calcSut">0 ₽</div>
          </div>
        </div>

        <button class="btn-main" id="btnSave" onclick="saveTrip()">Сохранить и отправить</button>
      </div>

      <!-- СПИСОК ЗАПИСЕЙ -->
      <div class="card">
        <div class="ttl">
          <span id="histTitle">История записей</span>
          <select id="filterEmp" class="sel hide" style="width:auto;padding:4px 8px;font-size:12px" onchange="renderTrips()"></select>
        </div>
        <div id="tripsList" style="color:#9CA3AF;font-size:13px">Загрузка данных...</div>
      </div>
    </div>

    <!-- ВКЛАДКА НАРЯДОВ (ТОЛЬКО АДМИН) -->
    <div id="orderSection" class="card hide">
      <div class="ttl">Назначить выезд (Наряд в MAX)</div>
      <div style="margin-bottom:10px">
        <label class="lbl">Исполнитель</label>
        <select id="ordEmp" class="sel"></select>
      </div>
      <div style="margin-bottom:10px">
        <label class="lbl">Дата и время выезда</label>
        <input type="text" id="ordDate" class="inp" placeholder="Например: 15.12.2026 в 08:00">
      </div>
      <div style="margin-bottom:10px">
        <label class="lbl">Объект / Адрес</label>
        <input type="text" id="ordLoc" class="inp" placeholder="г. Сегежа, ЦБК / Конвейер №56">
      </div>
      <div style="margin-bottom:12px">
        <label class="lbl">Задача и ширина ленты</label>
        <input type="text" id="ordTask" class="inp" placeholder="Замена и горячая вулканизация 1200 мм (2 стыка)">
      </div>
      <button class="btn-main" id="btnOrder" onclick="sendOrder()">Отправить наряд в чат и ЛС</button>
    </div>
  </div>
</div>

<script>
const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/AKfycby8kszA6mBFlA_1UpmRSBczVjkE8PWGBJ2dO5YqJ_w9dYrkmyyO2xXt0zSo6nBREYfK/exec";

const WIDTH_PRICES = {500:3000,650:3500,800:4000,1000:4500,1200:5000,1400:5500,1600:6000,1800:6500,2000:7000};
const EMPLOYEES = ["Брякотин О.А.","Васильев Е.Р.","Вовченко Н.С.","Карпов А.С.","Малышев П.А.","Мареев И.В.","Пузаков В.А.","Солдатенко Н.Н.","Макушин Н.Н.","Стадниченко Н.С."];

let memStore = {};
function getStore(k){try{return localStorage.getItem(k)}catch(e){return memStore[k]||null}}
function setStore(k,v){try{localStorage.setItem(k,v)}catch(e){memStore[k]=v}}
function delStore(k){try{localStorage.removeItem(k)}catch(e){delete memStore[k]}}

let state = {
  pin: getStore("rt_pin") || "",
  role: getStore("rt_role") || "",
  employee: getStore("rt_emp") || "",
  maxUserId: "",
  days: 1,
  joints: [],
  demontazh: false,
  photoBase64: "",
  trips: []
};

window.addEventListener("DOMContentLoaded", () => {
  try {
    if (window.WebApp) {
      window.WebApp.ready();
      if (window.WebApp.expand) window.WebApp.expand();
      const u = window.WebApp.initDataUnsafe && window.WebApp.initDataUnsafe.user;
      if (u && u.id) state.maxUserId = String(u.id);
    }
  } catch (e) {}

  const today = new Date().toISOString().split("T")[0];
  document.getElementById("tripDate").value = today;

  if (state.pin && state.role) {
    applySession();
  } else {
    document.getElementById("userLabel").textContent = "Требуется вход";
  }
});

async function apiCall(payload) {
  const resp = await fetch(GOOGLE_SCRIPT_URL, {
    method: "POST",
    body: JSON.stringify(payload)
  });
  return await resp.json();
}

async function doLogin() {
  const pin = document.getElementById("pinInput").value.trim();
  const err = document.getElementById("loginErr");
  if (pin.length < 4) { err.textContent = "Введите 4 цифры ПИН-кода"; return; }
  err.textContent = "";
  const btn = document.getElementById("btnLogin");
  btn.disabled = true; btn.textContent = "Проверка...";

  try {
    const res = await apiCall({ action: "login", pin: pin, maxUserId: state.maxUserId });
    if (res.status === "ok") {
      state.pin = pin;
      state.role = res.role;
      state.employee = res.employee;
      setStore("rt_pin", pin);
      setStore("rt_role", res.role);
      setStore("rt_emp", res.employee);
      applySession();
    } else {
      err.textContent = res.message || "Неверный ПИН-код";
    }
  } catch (e) {
    err.textContent = "Ошибка соединения с сервером";
  }
  btn.disabled = false; btn.textContent = "Войти";
}

function logout() {
  delStore("rt_pin"); delStore("rt_role"); delStore("rt_emp");
  state.pin = ""; state.role = ""; state.employee = "";
  document.getElementById("mainView").classList.add("hide");
  document.getElementById("btnLogout").classList.add("hide");
  document.getElementById("loginView").classList.remove("hide");
  document.getElementById("userLabel").textContent = "Требуется вход";
}

function applySession() {
  document.getElementById("loginView").classList.add("hide");
  document.getElementById("mainView").classList.remove("hide");
  document.getElementById("btnLogout").classList.remove("hide");
  document.getElementById("userLabel").textContent = state.employee;

  const empSel = document.getElementById("empSelect");
  const ordSel = document.getElementById("ordEmp");
  const fltSel = document.getElementById("filterEmp");
  empSel.innerHTML = EMPLOYEES.map(e => `<option value="${e}">${e}</option>`).join("");
  ordSel.innerHTML = empSel.innerHTML;
  fltSel.innerHTML = `<option value="ALL">Все сотрудники</option>` + empSel.innerHTML;

  if (state.role === "admin") {
    document.getElementById("adminTabs").classList.remove("hide");
    document.getElementById("empSelectWrap").classList.remove("hide");
    document.getElementById("formCard").classList.remove("hide");
    fltSel.classList.remove("hide");
    document.getElementById("stZpLbl").textContent = "Общая ЗП бригады (месяц)";
  } else if (state.role === "director") {
    document.getElementById("adminTabs").classList.add("hide");
    document.getElementById("formCard").classList.add("hide");
    fltSel.classList.remove("hide");
    document.getElementById("stZpLbl").textContent = "Общая ЗП бригады (месяц)";
  } else {
    document.getElementById("adminTabs").classList.add("hide");
    document.getElementById("empSelectWrap").classList.add("hide");
    document.getElementById("formCard").classList.remove("hide");
    fltSel.classList.add("hide");
    document.getElementById("stZpLbl").textContent = "Мои начисления (месяц)";
  }

  loadTrips();
}

function switchTab(t) {
  document.getElementById("tabWork").classList.toggle("act", t === "work");
  document.getElementById("tabOrder").classList.toggle("act", t === "order");
  document.getElementById("workSection").classList.toggle("hide", t !== "work");
  document.getElementById("orderSection").classList.toggle("hide", t !== "order");
}

function chgDays(d) {
  state.days = Math.max(1, state.days + d);
  document.getElementById("daysVal").textContent = state.days;
  recalc();
}

function addJoint() {
  state.joints.push({ id: Date.now() + Math.random(), width: 1000, qty: 1, pereklad: false, night: false, weekend: false });
  renderJoints();
  recalc();
}

function delJoint(id) {
  state.joints = state.joints.filter(j => j.id !== id);
  renderJoints();
  recalc();
}

function updJoint(id, field, val) {
  const j = state.joints.find(x => x.id === id);
  if (!j) return;
  if (field === "qty") j.qty = Math.max(1, j.qty + val);
  else if (field === "width") j.width = Number(val);
  else if (field === "pereklad") j.pereklad = !j.pereklad;
  else if (field === "night") j.night = !j.night;
  else if (field === "weekend") j.weekend = !j.weekend;
  renderJoints();
  recalc();
}

function renderJoints() {
  const box = document.getElementById("jointsList");
  const totalQty = state.joints.reduce((s, j) => s + j.qty, 0);
  document.getElementById("jBadge").textContent = `(${totalQty} шт.)`;

  if (!state.joints.length) {
    box.innerHTML = `<div style="font-size:12px;color:#9CA3AF;padding:6px 0">Стыки не добавлены. Нажмите оранжевый «+» выше.</div>`;
    return;
  }

  box.innerHTML = state.joints.map(j => {
    const opts = Object.keys(WIDTH_PRICES).map(w =>
      `<option value="${w}" ${Number(w)===j.width?"selected":""}>${w} мм (${WIDTH_PRICES[w]} ₽)</option>`
    ).join("");
    return `
    <div class="j-box">
      <div class="j-top">
        <select class="sel" style="flex:1;padding:9px" onchange="updJoint(${j.id},'width',this.value)">${opts}</select>
        <div class="cnt" style="width:104px;height:40px;flex-shrink:0">
          <button type="button" style="width:32px" onclick="updJoint(${j.id},'qty',-1)">−</button>
          <span style="font-size:14px">${j.qty}</span>
          <button type="button" style="width:32px" onclick="updJoint(${j.id},'qty',1)">+</button>
        </div>
        <button type="button" class="btn-del" onclick="delJoint(${j.id})">✕</button>
      </div>
      <div class="chk ${j.pereklad?'on':''}" onclick="updJoint(${j.id},'pereklad')">
        <div class="box">✓</div>
        <div class="chk-txt">
          <div class="chk-t">Переклад (+1 500 ₽/шт)</div>
          <div class="chk-s">${j.pereklad ? 'Добавлено к этому стыку (+' + (j.qty*1500) + ' ₽)' : 'Отметить переклад'}</div>
        </div>
      </div>
      <div class="chk ${j.night?'on':''}" onclick="updJoint(${j.id},'night')">
        <div class="box">✓</div>
        <div class="chk-txt">
          <div class="chk-t">Ночной стык (+2 500 ₽/шт)</div>
          <div class="chk-s">${j.night ? 'Добавлено к этому стыку (+' + (j.qty*2500) + ' ₽)' : 'Отметить как ночной'}</div>
        </div>
      </div>
      <div class="chk ${j.weekend?'on':''}" onclick="updJoint(${j.id},'weekend')">
        <div class="box">✓</div>
        <div class="chk-txt">
          <div class="chk-t">Выходной стык (+2 500 ₽/шт)</div>
          <div class="chk-s">${j.weekend ? 'Добавлено к этому стыку (+' + (j.qty*2500) + ' ₽)' : 'Отметить как выходной'}</div>
        </div>
      </div>
    </div>`;
  }).join("");
}

function toggleDemontazh() {
  state.demontazh = !state.demontazh;
  const el = document.getElementById("chkDemontazh");
  const sub = document.getElementById("subDemontazh");
  el.classList.toggle("on", state.demontazh);
  sub.textContent = state.demontazh ? "Включено в выезд" : "Нажмите, чтобы включить в выезд";
  recalc();
}

function recalc() {
  const km = Math.max(0, Number(document.getElementById("tripKm").value) || 0);
  const kmRate = km === 0 ? 0 : (km < 300 ? 4 : (km < 600 ? 6 : 8));
  const roadPay = Math.round(km * kmRate);

  let jointsTotalPay = 0, jointsCount = 0, perekladCount = 0, nightCount = 0, weekendCount = 0;
  const descArr = [];

  state.joints.forEach(j => {
    const base = (WIDTH_PRICES[j.width] || 0) * j.qty;
    const pAdd = j.pereklad ? 1500 * j.qty : 0;
    const nAdd = j.night ? 2500 * j.qty : 0;
    const wAdd = j.weekend ? 2500 * j.qty : 0;
    jointsTotalPay += base + pAdd + nAdd + wAdd;
    jointsCount += j.qty;
    if (j.pereklad) perekladCount += j.qty;
    if (j.night) nightCount += j.qty;
    if (j.weekend) weekendCount += j.qty;
    const tags = [];
    if (j.pereklad) tags.push("Перекл.");
    if (j.night) tags.push("Ночн.");
    if (j.weekend) tags.push("Вых.");
    descArr.push(`${j.width}мм×${j.qty}${tags.length ? "["+tags.join(",")+"]" : ""}`);
  });

  const demPay = state.demontazh ? 3500 : 0;
  const whPay = Math.max(0, Number(document.getElementById("warehouseInp").value) || 0);
  const exPay = Math.max(0, Number(document.getElementById("extraInp").value) || 0);

  const totalZp = roadPay + jointsTotalPay + demPay + whPay + exPay;
  const sut = km > 299.99 ? state.days * 1400 : 0;

  document.getElementById("calcZp").textContent = totalZp.toLocaleString("ru-RU") + " ₽";
  document.getElementById("calcSut").textContent = sut.toLocaleString("ru-RU") + " ₽";

  return { km, kmRate, roadPay, jointsTotalPay, jointsCount, perekladCount, nightCount, weekendCount, jointsDesc: descArr.join("; "), whPay, exPay, totalZp, sut };
}

function handlePhoto(inp) {
  const file = inp.files && inp.files[0];
  if (!file) { state.photoBase64 = ""; document.getElementById("photoStatus").textContent = ""; return; }
  document.getElementById("photoStatus").textContent = "Сжатие фото...";
  const reader = new FileReader();
  reader.onload = e => {
    const img = new Image();
    img.onload = () => {
      const c = document.createElement("canvas");
      const maxW = 1000;
      const scale = Math.min(1, maxW / img.width);
      c.width = img.width * scale;
      c.height = img.height * scale;
      c.getContext("2d").drawImage(img, 0, 0, c.width, c.height);
      state.photoBase64 = c.toDataURL("image/jpeg", 0.72);
      document.getElementById("photoStatus").textContent = "✓ Фото готово к отправке";
    };
    img.src = e.target.result;
  };
  reader.readAsDataURL(file);
}

async function saveTrip() {
  const c = recalc();
  const rawDate = document.getElementById("tripDate").value;
  if (!rawDate) { alert("Укажите дату выезда"); return; }
  const parts = rawDate.split("-");
  const fmtDate = `${parts[2]}.${parts[1]}.${parts[0]}`;
  const emp = state.role === "admin" ? document.getElementById("empSelect").value : state.employee;
  const objNote = document.getElementById("tripObj").value.trim();

  const btn = document.getElementById("btnSave");
  btn.disabled = true; btn.textContent = "Сохранение...";

  try {
    const res = await apiCall({
      action: "save_trip",
      pin: state.pin,
      maxUserId: state.maxUserId,
      employee: emp,
      date: fmtDate,
      objectNote: objNote,
      days: state.days,
      km: c.km,
      kmRate: c.kmRate,
      roadPay: c.roadPay,
      jointsDesc: c.jointsDesc,
      jointsCount: c.jointsCount,
      jointsTotalPay: c.jointsTotalPay,
      perekladCount: c.perekladCount,
      nightCount: c.nightCount,
      weekendCount: c.weekendCount,
      demontazh: state.demontazh,
      warehousePay: c.whPay,
      extraPay: c.exPay,
      totalZp: c.totalZp,
      sut: c.sut,
      photoBase64: state.photoBase64
    });
    if (res.status === "ok") {
      state.joints = []; state.demontazh = false; state.days = 1; state.photoBase64 = "";
      document.getElementById("tripObj").value = "";
      document.getElementById("tripKm").value = "";
      document.getElementById("warehouseInp").value = "";
      document.getElementById("extraInp").value = "";
      document.getElementById("photoInp").value = "";
      document.getElementById("photoStatus").textContent = "";
      document.getElementById("daysVal").textContent = "1";
      document.getElementById("chkDemontazh").classList.remove("on");
      renderJoints(); recalc();
      await loadTrips();
      alert("✓ Запись успешно сохранена!");
    } else {
      alert(res.message || "Ошибка сохранения");
    }
  } catch (e) {
    alert("Ошибка сети при отправке");
  }
  btn.disabled = false; btn.textContent = "Сохранить и отправить";
}

async function deleteTrip(rowIndex, dateStr, empName) {
  if (!confirm(`Удалить запись от ${dateStr} (${empName})?`)) return;
  try {
    const res = await apiCall({ action: "delete_trip", pin: state.pin, rowIndex: rowIndex });
    if (res.status === "ok") {
      await loadTrips();
    } else {
      alert(res.message || "Не удалось удалить запись");
    }
  } catch (e) {
    alert("Ошибка сети при удалении");
  }
}

async function loadTrips() {
  try {
    const res = await apiCall({ action: "get_trips", pin: state.pin });
    if (res.status === "ok") {
      state.trips = res.trips || [];
      renderTrips();
    }
  } catch (e) {}
}

function renderTrips() {
  const flt = document.getElementById("filterEmp").value || "ALL";
  const now = new Date();
  const curMonthSuffix = `.${String(now.getMonth()+1).padStart(2,"0")}.${now.getFullYear()}`;

  let list = state.trips;
  if ((state.role === "admin" || state.role === "director") && flt !== "ALL") {
    list = list.filter(t => t.employee === flt);
  }

  let mZp = 0, mSut = 0, mTrips = 0, mJoints = 0, mSutDays = 0;
  list.forEach(t => {
    if (t.date.endsWith(curMonthSuffix)) {
      mZp += t.totalZp;
      mSut += t.sut;
      mTrips += 1;
      mJoints += t.jointsCount;
      if (t.sut > 0) mSutDays += (t.days || 1);
    }
  });

  document.getElementById("stZp").textContent = mZp.toLocaleString("ru-RU") + " ₽";
  document.getElementById("stMeta").textContent = `${mTrips} выездов • ${mJoints} стыков`;
  document.getElementById("stSut").textContent = mSut.toLocaleString("ru-RU") + " ₽";
  document.getElementById("stDays").textContent = `${mSutDays} дн. по 1 400 ₽`;

  const box = document.getElementById("tripsList");
  if (!list.length) {
    box.innerHTML = `<div style="color:#9CA3AF">Записей пока нет</div>`;
    return;
  }

  const canDel = state.role !== "director";
  box.innerHTML = list.slice(0, 50).map(t => `
    <div class="item">
      <div class="item-h">
        <span>${t.date} • ${t.employee}</span>
        <span style="color:#F97316">${t.totalZp.toLocaleString("ru-RU")} ₽</span>
      </div>
      ${t.objectNote ? `<div style="color:#FDBA74;font-weight:600;margin-bottom:3px">📍 ${t.objectNote}</div>` : ""}
      <div style="color:#D1D5DB">Пробег: ${t.km} км (${t.days || 1} дн.) • Стыки: ${t.jointsDesc || "нет"}</div>
      <div>
        ${t.warehousePay > 0 ? `<span class="badge">Склад: ${t.warehousePay} ₽</span>` : ""}
        ${t.extraPay > 0 ? `<span class="badge">Доплата: ${t.extraPay} ₽</span>` : ""}
        ${t.sut > 0 ? `<span class="badge">Суточные: ${t.sut} ₽</span>` : ""}
        ${t.demontazh ? `<span class="badge">Демонтаж ≤30м</span>` : ""}
      </div>
      ${(t.photoUrl || (canDel && t.rowIndex)) ? `
      <div class="item-f">
        <div>${t.photoUrl ? `<a href="${t.photoUrl}" target="_blank" class="photo-lnk">📷 Фотоотчет</a>` : ""}</div>
        ${(canDel && t.rowIndex) ? `<button type="button" class="btn-rm" onclick="deleteTrip(${t.rowIndex},'${t.date}','${t.employee}')">🗑 Удалить</button>` : ""}
      </div>` : ""}
    </div>
  `).join("");
}

async function sendOrder() {
  const emp = document.getElementById("ordEmp").value;
  const orderDate = document.getElementById("ordDate").value.trim();
  const location = document.getElementById("ordLoc").value.trim();
  const task = document.getElementById("ordTask").value.trim();
  if (!orderDate || !location || !task) { alert("Заполните все поля наряда"); return; }

  const btn = document.getElementById("btnOrder");
  btn.disabled = true; btn.textContent = "Отправка...";
  try {
    const res = await apiCall({ action: "send_order", pin: state.pin, employee: emp, orderDate, location, task });
    if (res.status === "ok") {
      document.getElementById("ordDate").value = "";
      document.getElementById("ordLoc").value = "";
      document.getElementById("ordTask").value = "";
      alert("✓ Наряд отправлен! Статус: " + res.delivery);
    } else {
      alert(res.message || "Ошибка отправки наряда");
    }
  } catch (e) {
    alert("Ошибка соединения");
  }
  btn.disabled = false; btn.textContent = "Отправить наряд в чат и ЛС";
}

renderJoints();
</script>
</body>
</html>
