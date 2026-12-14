<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>РЕМАТЕХ-ГРУПП — Учет выездов</title>
<script src="https://max.ru"></script>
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
    <input type="password" inputmode="numeric" maxlength="4" id="pinInput" placeholder="••••">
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
