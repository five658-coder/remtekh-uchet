<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>РЕМАТЕХ-ГРУПП — Учет выездов</title>
<script src="https://st.max.ru/js/max-web-app.js"></script>
<style>
:root{--bg:#292D32;--card:#353A40;--inp:#22262B;--brd:#50565E;--txt:#FFFFFF;--mut:#9CA3AF;--org:#FF7900;--org2:#FF9B45;--ok:#10B981;--err:#EF4444}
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
.j-del{background:#3F1D1D;color:#FCA5A5;border:1px solid #7F1D1D;border-radius:7px;padding:5px 10px;font-size:12px;font-weight:700;cursor:pointer}
.j-edit{background:#1E293B;color:#93C5FD;border:1px solid #3B82F6;border-radius:7px;padding:5px 10px;font-size:12px;font-weight:700;cursor:pointer}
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
.btn-cancel{width:100%;padding:12px;border-radius:12px;border:1px solid #4B5563;background:#262A34;color:#FFF;font-size:14px;font-weight:700;cursor:pointer;margin-top:8px}
.btn-sec{width:100%;padding:10px;border-radius:10px;border:1px solid var(--org2);background:rgba(217,65,0,.15);color:#FFF;font-size:14px;font-weight:700;cursor:pointer;margin-top:8px}
.ord-card{background:#14171F;border:1.5px solid var(--org);border-radius:12px;padding:12px;margin-bottom:10px}
.ord-row{font-size:13px;color:#E5E7EB;margin-top:4px}
.ord-row b{color:#FFF}
.trip-it{border-bottom:1px solid var(--brd);padding:10px 0}
.trip-it:last-child{border-bottom:none}
.badge{display:inline-block;padding:2px 8px;border-radius:6px;font-size:11px;font-weight:700;background:#262A34;color:#FDBA74}
.edit-banner{background:rgba(59,130,246,.18);border:1px solid #3B82F6;color:#93C5FD;padding:8px 12px;border-radius:10px;font-size:13px;font-weight:700;margin-bottom:10px;display:flex;justify-content:space-between;align-items:center}
.hid{display:none!important}
.msg{padding:10px;border-radius:10px;font-size:13px;font-weight:600;margin-top:10px;text-align:center}
.msg.ok{background:rgba(16,185,129,.18);color:#6EE7B7;border:1px solid #059669}
.msg.err{background:rgba(239,68,68,.18);color:#FCA5A5;border:1px solid #DC2626}
.ver{text-align:center;font-size:11px;color:#6B7280;margin-top:14px}
html,body{background-color:#292D32;background-image:repeating-linear-gradient(135deg,rgba(255,255,255,.025) 0 1px,transparent 1px 7px),linear-gradient(145deg,#30353B,#22262B);background-attachment:fixed}
.card,.hdr,.stat{box-shadow:0 4px 14px #0003}.ord-card,.j-item{background:#30353B}.btn-main,.tab.act,.btn-plus{color:#17191C}.btn-remove-order{width:100%;margin-top:8px;padding:10px;border:1px solid #A84B4B;border-radius:10px;background:#492C30;color:#FFB4B4;font-weight:700;cursor:pointer}.btn-remove-order:disabled{opacity:.5}.badge{overflow-wrap:anywhere}
input[type=date],input[type=time]{color-scheme:dark} input::-webkit-calendar-picker-indicator{filter:brightness(0) invert(1);opacity:1}
body{background-image:linear-gradient(#292d32bb,#292d32ee),url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 500 800'%3E%3Ccircle cx='365' cy='140' r='65' fill='%23ff7900'/%3E%3Cpath d='M0 380L150 100 245 280 340 180 500 420V800H0Z' fill='%23565b61'/%3E%3Cpath d='M0 470L190 260 340 440 500 310V800H0Z' fill='%233c4147'/%3E%3Cpath d='M90 510h180l45 45h55v65H70v-65z' fill='%2322262b'/%3E%3Ccircle cx='135' cy='620' r='30' fill='%23191c20'/%3E%3Ccircle cx='310' cy='620' r='30' fill='%23191c20'/%3E%3C/svg%3E");background-size:cover;background-attachment:fixed}
.card,.hdr,.stat{background-color:#353a40ed} #orderPreview{white-space:pre-wrap;overflow-wrap:anywhere;padding:12px;background:var(--inp);border-radius:10px;margin:10px 0}

/* v33 mobile: landscape is inside the form, not outside the viewport. */
body{background-image:none;background-color:#292D32}
#formCard,#orderSection>.card{background-color:#303840;background-image:linear-gradient(rgba(22,28,34,.32),rgba(22,28,34,.42)),url("data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2MDAgOTAwIj48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9InMiIHgyPSIwIiB5Mj0iMSI+PHN0b3Agc3RvcC1jb2xvcj0iIzc4ODE4YSIvPjxzdG9wIG9mZnNldD0iMSIgc3RvcC1jb2xvcj0iIzI5MzQzYiIvPjwvbGluZWFyR3JhZGllbnQ+PC9kZWZzPjxwYXRoIGZpbGw9InVybCgjcykiIGQ9Ik0wIDBINjAwVjkwMEgwWiIvPjxjaXJjbGUgY3g9IjQxMCIgY3k9IjE4MCIgcj0iODMiIGZpbGw9IiNiNTRiMzIiLz48cGF0aCBmaWxsPSIjYTJhNWEzIiBkPSJNMCA0NDBMOTUgMzQwIDE0NSAzNTUgMzAwIDE1MCA0NDAgMzU1IDQ5MCAzMzAgNjAwIDQzMFY5MDBIMFoiLz48cGF0aCBmaWxsPSIjZDFkMGM4IiBkPSJNMjA1IDI3NUwzMDAgMTUwIDM5MCAyODIgMzQwIDI1NSAzMjAgMjcwIDI5MyAyNDIgMjY1IDI2NSAyNDUgMjUwWiIvPjxwYXRoIGZpbGw9IiM1MTVlNjUiIGQ9Ik0wIDQ4NUw5MCAzNjUgMTY1IDQyMCAyNDUgMzUwIDM2MCA0OTUgNDcwIDM5MCA2MDAgNDcwVjkwMEgwWiIvPjxwYXRoIGZpbGw9IiNjMGMzYmMiIG9wYWNpdHk9Ii4zOCIgZD0iTTAgNDcwUTE1MCA0MjUgMzAwIDQ4MFQ2MDAgNDYwVjUxMFE0NTAgNTUwIDMwMCA1MTBUMCA1MjVaIi8+PHBhdGggZmlsbD0iIzMwM2I0MiIgZD0iTTAgNTgwTDExNSA0NjAgMjIwIDU3MCAzMTAgNTA1IDQ1MCA2MTAgNjAwIDQ4MFY5MDBIMFoiLz48cGF0aCBmaWxsPSIjMjAyYjMyIiBkPSJNMCA3MzBRMTEwIDYyMCAyNTAgNzMwVDYwMCA2NTBWOTAwSDBaIi8+PGcgc3Ryb2tlPSIjMWMyNzJkIiBzdHJva2Utd2lkdGg9IjYiIGZpbGw9Im5vbmUiPjxwYXRoIGQ9Ik00NSA5MDBRNjAgNzQwIDM4IDU5ME00NSA3MTBMMTIwIDY1ME00NSA3NTVMMCA2OTAiLz48cGF0aCBkPSJNNTQwIDkwMFE1MTAgNzMwIDU1MCA2MjBNNTMwIDc0MEw0NzAgNjkwIi8+PC9nPjwvc3ZnPg==");background-size:100% auto,100% auto;background-repeat:repeat-y;background-position:center top;}
#formCard input,#formCard select,#formCard textarea,#orderSection input,#orderSection select,#orderSection textarea,#formCard .cnt-box,#formCard .chk,#orderSection .crew-item,#orderPreview{background-color:rgba(20,25,31,.69);border-color:#8b949e80;}
#formCard .j-item{background-color:rgba(20,25,31,.72)}
#formCard .lbl,#orderSection .lbl{color:#f1f3f5;text-shadow:0 1px 3px #10151a}
#formCard input::placeholder,#orderSection input::placeholder,#orderSection textarea::placeholder{color:#c4cbd1}
#formCard .chk.on,#orderSection .crew-item.selected{background-color:rgba(139,70,24,.65)}
input[type=date],input[type=time],input[type=datetime-local]{color-scheme:dark}
.pay-row{display:flex;justify-content:space-between;gap:12px;padding:12px 0;border-bottom:1px solid #ffffff20}.pay-row strong{white-space:nowrap;color:#ffb16b}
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

  <div class="card" id="loginCard">
    <div class="card-h">Вход в личный кабинет</div>
    <label class="lbl">Введите ваш 4-значный ПИН-код</label>
    <input type="password" inputmode="numeric" maxlength="4" id="pinInput" placeholder="••••" onkeydown="if(event.key==='Enter')doLogin()">
    <button class="btn-main" id="btnLogin" onclick="doLogin()">Войти</button>
    <div id="loginMsg"></div>
  </div>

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

    <div class="tabs hid" id="adminTabs">
      <div class="tab act" id="tabWork" onclick="switchTab('work')">Учет и выезды</div>
      <div class="tab" id="tabOrder" onclick="switchTab('order')">Назначить наряд</div>
    </div>

    <div id="ordersSection" class="hid">
      <div class="card-h" style="padding:0 2px"><span>📋 Активные наряды</span><span class="badge" id="ordersCount">0</span></div>
      <div id="ordersList"></div>
    </div>

    <div id="directorPayroll" class="card hid"><div class="card-h">Зарплата сотрудников</div><label class="lbl" for="payMonth">Месяц начисления</label><input type="month" id="payMonth" onchange="renderPayroll33()"><div id="payRows"></div><div class="card-h" style="margin-top:12px">Итого по сотрудникам <span id="payTotal">0 ₽</span></div><button type="button" class="btn-main" onclick="loadData()">Обновить</button></div>
    <div id="workSection">
      <div class="card" id="formCard">
        <div class="edit-banner hid" id="editBanner">
          <span>✏️ Редактирование записи</span>
          <span style="text-decoration:underline;cursor:pointer" onclick="cancelEdit()">Отмена</span>
        </div>

        <div class="card-h" id="formTitle">Новая запись о работе</div>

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

        <label class="lbl">Расстояние до объекта в одну сторону, км</label>
        <input type="number" inputmode="decimal" id="kmInput" placeholder="0" oninput="recalc()">

        <label class="lbl">Километры, которые проехал лично водитель</label>
        <input type="number" min="0" step="any" inputmode="decimal" id="driverKm" placeholder="0 (пассажир)" oninput="recalc()">
        <div class="caption" style="font-size:12px;color:var(--mut);margin-top:5px">Тариф по расстоянию до объекта: до 300 км — 4 ₽/км; свыше 300 до 700 — 6 ₽/км; свыше 700 — 8 ₽/км.</div>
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

        <button class="btn-main" id="btnSave" onclick="saveTrip()">Сохранить отчёт</button>
        <button type="button" class="btn-cancel hid" id="btnCancelEdit" onclick="cancelEdit()">Отменить редактирование</button>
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

    <div id="orderSection" class="hid">
      <div class="card">
        <div class="card-h">Новый наряд на выезд</div>
        <label class="lbl">Выберите бригаду <span class="badge" id="crewBadge">Выбрано: 0</span></label>
        <div class="crew-grid" id="crewGrid"></div>

        <label class="lbl">Вставить готовый наряд из MAX</label><textarea id="ordPaste" placeholder="Вставьте текст сообщения"></textarea><button type="button" class="btn-main" onclick="parseOrder32()">Распознать наряд</button>
        <label class="lbl">Дата выезда</label><input type="date" id="ordDate">
        <label class="lbl">Время прибытия на объект (МСК)</label><input type="time" id="ordArrival">
        <label class="lbl">Время и место сбора (необязательно)</label><input type="text" id="ordGather">

        <label class="lbl">Заказчик / Объект</label>
        <input type="text" id="ordLoc" placeholder="Неруд прогресс">

        <label class="lbl">Ссылка на Яндекс.Карты</label>
        <input type="url" id="ordMap" placeholder="https://yandex.ru/maps/...">

        <label class="lbl">Контакт на объекте (телефон, имя)</label>
        <input type="text" id="ordContact" placeholder="+7 985 255-07-03 Николай Николаевич">

        <label class="lbl">Техника и машина</label>
        <input type="text" id="ordEquip" placeholder="Пресс 1200, Машина 370">

        <label class="lbl">Лента с собой и стыки</label>
        <textarea id="ordTask" placeholder="Лента 1000 EP500/4 - 51,6 м/п. Стыковка - 3 шт"></textarea>

        <div class="row">
          <div class="col">
            <label class="lbl">Менеджер</label>
            <input type="text" id="ordMgr" placeholder="Маркова Н.В.">
          </div>
          <div class="col">
            <label class="lbl">Расстояние в одну сторону, км</label>
            <input type="number" id="ordKm" placeholder="360">
          </div>
        </div>

        <label class="lbl">Куда отправить</label><select id="ordTarget"><option value="both">Общий чат и личные сообщения</option><option value="group">Общий чат</option><option value="personal">Личные сообщения бригаде</option></select><button type="button" class="btn-main" onclick="previewOrder32()">Предпросмотр</button><pre id="orderPreview" hidden></pre><button class="btn-main" id="btnSendOrder" onclick="sendOrder()">Отправить наряд в MAX</button>
        <div id="orderMsg"></div>
      </div>
    </div>
  </div>
  <div class="ver">Версия интерфейса: v33 (Graphite)</div>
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
  existingPhotoUrl: "",
  editingRecordId: "",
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
  if (!pin) return;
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
    msg.innerHTML = '<div class="msg err">Ошибка сети. Попробуйте снова.</div>';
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
    document.getElementById("directorPayroll").classList.remove("hid");
    document.getElementById("payMonth").value = new Intl.DateTimeFormat("sv-SE",{timeZone:"Europe/Moscow",year:"numeric",month:"2-digit"}).format(new Date());
    setInterval(()=>{if(state.role==="director" && !document.hidden) loadData();},30000);
  }

  if (isAdmin || isDir) {
    document.getElementById("lblStatZp").textContent = "ЗП бригады (мес)";
    document.getElementById("lblStatSut").textContent = "Суточные бригады";
    const flt = document.getElementById("filterEmp");
    if (isAdmin) flt.classList.remove("hid");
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
    return `<div class="crew-item ${sel ? "selected" : ""}" data-name="${name}" onclick="toggleCrew('${name}')">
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
  const driverKm = Math.max(0, Number(document.getElementById("driverKm").value) || 0);
  const kmRate = km === 0 ? 0 : (km <= 300 ? 4 : (km <= 700 ? 6 : 8));
  const roadPay = Math.round(driverKm * kmRate);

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
    km, driverKm, kmRate, roadPay, jointsQty, jointsBase,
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
      document.getElementById("photoStatus").textContent = "✅ Новое фото готово к отправке";
    };
    img.src = e.target.result;
  };
  reader.readAsDataURL(file);
}

function startEdit(idx) {
  const t = state.trips[idx];
  if (!t) return;
  state.editingRecordId = t.recordId;
  state.existingPhotoUrl = t.photoUrl || "";
  state.photoBase64 = "";

  switchTab("work");
  document.getElementById("editBanner").classList.remove("hid");
  document.getElementById("formTitle").textContent = "Изменение записи";
  document.getElementById("btnSave").textContent = "Сохранить изменения";
  document.getElementById("btnCancelEdit").classList.remove("hid");

  if (state.role === "admin") {
    document.getElementById("empSelect").value = t.employee;
  }
  document.getElementById("objInput").value = t.objectName || "";

  const m = String(t.date || "").match(/(\d{2})\.(\d{2})\.(\d{4})/);
  if (m) document.getElementById("dateInput").value = `${m[3]}-${m[2]}-${m[1]}`;

  state.days = Math.max(1, Number(t.days) || 1);
  document.getElementById("daysVal").textContent = state.days;
  document.getElementById("kmInput").value = t.routeKm ?? "";
  document.getElementById("driverKm").value = t.driverKm ?? "";

  state.dem = (t.demontazh === true || t.demontazh === "+" || Number(t.demPay) > 0);
  document.getElementById("chkDem").classList.toggle("on", state.dem);
  document.getElementById("subDem").classList.toggle("hid", !state.dem);

  document.getElementById("skladInput").value = t.skladPay || "";
  document.getElementById("extraInput").value = t.extraPay || "";
  document.getElementById("photoInput").value = "";
  document.getElementById("photoStatus").textContent = state.existingPhotoUrl ? "📷 Сохранено прошлое фото (выберите файл, чтобы заменить)" : "";

  if (Array.isArray(t.joints || t.jointsList) && (t.joints || t.jointsList).length) {
    state.joints = JSON.parse(JSON.stringify(t.joints || t.jointsList));
  } else if (t.jointsDesc) {
    state.joints = parseJointsFallback(t.jointsDesc);
  } else {
    state.joints = [];
  }

  renderJoints();
  recalc();
  document.getElementById("formCard").scrollIntoView({ behavior: "smooth" });
}

function parseJointsFallback(desc) {
  const res = [];
  String(desc).split(";").forEach(part => {
    const m = part.trim().match(/(\d+)\s*мм\s*[×xX*]\s*(\d+)/);
    if (m) {
      res.push({
        width: Number(m[1]),
        qty: Number(m[2]),
        per: part.includes("Перекл"),
        night: part.includes("Ночн"),
        wknd: part.includes("Вых")
      });
    }
  });
  return res;
}

function cancelEdit() {
  state.editingRecordId = "";
  state.existingPhotoUrl = "";
  state.photoBase64 = "";
  state.joints = [];
  state.days = 1;
  state.dem = false;

  document.getElementById("editBanner").classList.add("hid");
  document.getElementById("formTitle").textContent = "Новая запись о работе";
  document.getElementById("btnSave").textContent = "Сохранить отчёт";
  document.getElementById("btnCancelEdit").classList.add("hid");

  document.getElementById("daysVal").textContent = "1";
  document.getElementById("dateInput").value = new Date().toISOString().slice(0,10);
  document.getElementById("kmInput").value = "";
  document.getElementById("driverKm").value = "";
  document.getElementById("objInput").value = "";
  document.getElementById("skladInput").value = "";
  document.getElementById("extraInput").value = "";
  document.getElementById("photoInput").value = "";
  document.getElementById("photoStatus").textContent = "";
  document.getElementById("chkDem").classList.remove("on");
  document.getElementById("subDem").classList.add("hid");
  document.getElementById("saveMsg").innerHTML = "";

  renderJoints();
  recalc();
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
  const isEdit = Boolean(state.editingRecordId);
  if (!state.serverV31) { msg.textContent = "Сначала обновите сервер Code.gs до v33. Сохранение временно заблокировано."; return; }
  if (document.getElementById("kmInput").value === "" || document.getElementById("driverKm").value === "" || calc.driverKm > calc.km * 2) { msg.textContent = "Укажите расстояние до объекта и личный пробег водителя (0 для пассажира, не более двойного расстояния)."; return; }

  btn.disabled = true;
  msg.innerHTML = `<div class="msg ok">${isEdit ? "Обновление записи..." : "Сохранение в таблицу..."}</div>`;

  try {
    const r = await api({
      action: isEdit ? "update_trip" : "save_trip",
      recordId: state.editingRecordId,
      pin: state.pin,
      maxUserId: state.maxUserId,
      employee: emp,
      date: dateRu,
      days: state.days,
      objectName: obj,
      km: calc.driverKm,
      routeKm: calc.km,
      driverKm: calc.driverKm,
      kmRate: calc.kmRate,
      roadPay: calc.roadPay,
      jointsDesc: calc.jointsDesc,
      jointsJson: JSON.stringify(state.joints),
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
      photoBase64: state.photoBase64,
      existingPhotoUrl: state.existingPhotoUrl
    });

    if (r.status === "ok") {
      cancelEdit();
      msg.innerHTML = `<div class="msg ok">${isEdit ? "✅ Изменения сохранены!" : "✅ Запись сохранена!"}</div>`;
      await loadData();
    } else {
      msg.innerHTML = `<div class="msg err">${r.message || "Ошибка сохранения"}</div>`;
    }
  } catch (e) {
    msg.innerHTML = '<div class="msg err">Ошибка соединения с сервером</div>';
  }
  btn.disabled = false;
}

function val32(id){return document.getElementById(id).value.trim()}
function previewOrder32(){const d=val32('ordDate').split('-').reverse().join('.');const lines=['НАРЯД НА ВЫЕЗД (ООО «РЕМАТЕХ-ГРУПП»)','Дата выезда: '+d,'Прибытие: '+val32('ordArrival')+' МСК','Бригада: '+state.selectedCrew.join(', ')];for(const [label,id] of [['Сбор','ordGather'],['Объект','ordLoc'],['Карты','ordMap'],['Контакт','ordContact'],['Техника','ordEquip'],['Задача','ordTask'],['Менеджер','ordMgr'],['Пробег, км','ordKm']])if(val32(id))lines.push(label+': '+val32(id));const el=document.getElementById('orderPreview');el.textContent=lines.join('\n');el.hidden=false;return el.textContent}
function parseOrder32(){const t=val32('ordPaste');const date=t.match(/(\d{2})[.](\d{2})[.](\d{4}|\d{2})/);if(date)document.getElementById('ordDate').value=(date[3].length===2?'20':'')+date[3]+'-'+date[2]+'-'+date[1];const time=t.match(/(?:прибытие|на объекте|к)\s*[:к]?\s*(\d{1,2}:\d{2})/i);if(time)document.getElementById('ordArrival').value=time[1].padStart(5,'0');const map=t.match(/https?:\/\/[^\s]+/);if(map)document.getElementById('ordMap').value=map[0];for(const [id,re] of [['ordLoc',/(?:объект|заказчик)\s*[:—-]\s*(.+)/i],['ordContact',/контакт[^:\n]*:\s*(.+)/i],['ordEquip',/(?:техника|машина)\s*:\s*(.+)/i],['ordTask',/(?:задача|лента)\s*:\s*(.+)/i],['ordMgr',/менеджер\s*:\s*(.+)/i],['ordKm',/(?:пробег|расстояние)[^\n]*?(\d+)\s*км/i]]){const m=t.match(re);if(m)document.getElementById(id).value=m[1]}document.getElementById('orderMsg').textContent='Проверьте распознанные поля и выберите бригаду.';previewOrder32()}
async function sendOrder() {
  const btn = document.getElementById("btnSendOrder");
  const msg = document.getElementById("orderMsg");

  if (!state.serverV31) {msg.textContent="Требуется сервер v33. Отправка заблокирована.";return;}
  let crew = state.selectedCrew.slice();
  if (!crew.length) {
    document.querySelectorAll("#crewGrid .crew-item.selected").forEach(el => {
      if (el.dataset.name) crew.push(el.dataset.name);
    });
  }

  if (!crew.length) {
    msg.innerHTML = '<div class="msg err">Выберите хотя бы одного сотрудника</div>';
    return;
  }
  const orderDate = document.getElementById("ordDate").value.trim();
  const location = document.getElementById("ordLoc").value.trim();
  if (!orderDate || !location || !val32("ordArrival")) {
    msg.innerHTML = '<div class="msg err">Заполните дату/сбор и заказчика</div>';
    return;
  }

  if (!confirm(previewOrder32()+"\n\nОтправить наряд?")) return;
  btn.disabled = true;
  msg.innerHTML = '<div class="msg ok">Отправка наряда бригаде...</div>';

  try {
    const r = await api({
      action: "send_order",
      pin: state.pin,
      crew: crew,
      employees: crew,
      employee: crew.join(", "),
      orderDate: orderDate.split("-").reverse().join("."),
      departureDate: orderDate, arrivalTime: val32("ordArrival"), gathering: val32("ordGather"), deliveryTarget: val32("ordTarget"),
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
      ["ordDate","ordArrival","ordGather","ordPaste","ordLoc","ordMap","ordContact","ordEquip","ordTask","ordMgr","ordKm"].forEach(id => document.getElementById(id).value = "");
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
      state.serverV31 = r.apiVersion === 33;
      state.trips = r.trips || [];
      if (state.role === "director" && Array.isArray(r.employees)) state.employees = r.employees;
      renderPayroll33();
      state.orders = r.orders || [];
      renderOrders();
      renderTrips();
    }
  } catch (e) {}
}

function formatOrderDate(value) {
  const s = String(value || "");
  if (/^(Mon|Tue|Wed|Thu|Fri|Sat|Sun)\s/.test(s) || /^\d{4}-\d{2}-\d{2}/.test(s)) {
    const d = new Date(s); if (!isNaN(d)) return d.toLocaleDateString("ru-RU", {timeZone:"Europe/Moscow"});
  }
  return s;
}
async function removeOrder(idx, btn) {
  const o = state.orders[idx];
  if (state.role !== "admin" || !o || !o.orderId || !state.serverV31) return;
  if (!confirm("Снять наряд у всей бригады? Запись останется в истории.")) return;
  btn.disabled = true;
  try { const r = await api({action:"cancel_order",pin:state.pin,orderId:o.orderId});
    if (r.status !== "ok") throw new Error(r.message || "Не удалось снять наряд");
    await loadData();
  } catch(e) { alert(e.message); } finally { btn.disabled = false; }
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
        <span class="badge">${formatOrderDate(o.orderDate)}</span>
      </div>
      <div class="ord-row">👷 Бригада: <b>${o.crew}</b></div>
      ${o.arrivalTime ? `<div class="ord-row">Прибытие: ${o.arrivalTime} МСК</div>` : ""}
      ${o.equipment ? `<div class="ord-row">🚛 Техника: <b>${o.equipment}</b></div>` : ""}
      ${o.task ? `<div class="ord-row">🔧 Задача: ${o.task}</div>` : ""}
      ${o.contact ? `<div class="ord-row">📞 Контакт: <b>${o.contact}</b></div>` : ""}
      ${o.manager ? `<div class="ord-row">👤 Менеджер: ${o.manager}</div>` : ""}
      ${o.planKm ? `<div class="ord-row">🚗 Пробег: <b>${o.planKm} км</b></div>` : ""}
      ${o.mapUrl ? `<a href="${o.mapUrl}" target="_blank" style="display:inline-block;margin-top:8px;color:#60A5FA;font-weight:700;font-size:13px;text-decoration:none">🗺 Открыть Яндекс.Карты ↗</a>` : ""}
      ${state.role !== "director" ? `<button type="button" class="btn-sec" onclick="fillFromOrder(${idx})">Заполнить отчет по наряду</button>` : ""}
      ${state.role === "admin" ? `<button type="button" class="btn-remove-order" ${state.serverV31 && o.orderId ? "" : "disabled"} onclick="removeOrder(${idx},this)">Снять наряд</button>` : ""}
    </div>
  `).join("");
}

function fillFromOrder(idx) {
  const o = state.orders[idx];
  if (!o) return;
  cancelEdit();
  switchTab("work");
  document.getElementById("objInput").value = o.location || "";
  if (o.planKm) document.getElementById("kmInput").value = parseFloat(o.planKm) || "";
  const m = formatOrderDate(o.orderDate).match(/(\d{2})\.(\d{2})\.(\d{2,4})/);
  if (m) {
    const yr = m[3].length === 2 ? "20" + m[3] : m[3];
    document.getElementById("dateInput").value = `${yr}-${m[2]}-${m[1]}`;
  }
  recalc();
  document.getElementById("formCard").scrollIntoView({ behavior: "smooth" });
}

function renderPayroll33() {
  if(state.role !== "director") return;
  const month=document.getElementById("payMonth").value;
  const sums=new Map(state.employees.map(n=>[n,0]));
  for(const t of state.trips){const m=String(t.date).match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})$/); if(!m || m[3]+"-"+m[2].padStart(2,"0")!==month) continue; if(t.employee) sums.set(t.employee,(sums.get(t.employee)||0)+(Number(t.totalZp)||0));}
  const box=document.getElementById("payRows"); box.replaceChildren(); let total=0;
  for(const [name,amount] of [...sums].sort((a,b)=>a[0].localeCompare(b[0],"ru"))){const row=document.createElement("div");row.className="pay-row";const n=document.createElement("span"),v=document.createElement("strong");n.textContent=name;v.textContent=amount.toLocaleString("ru-RU")+" ₽";row.append(n,v);box.append(row);total+=amount;}
  document.getElementById("payTotal").textContent=total.toLocaleString("ru-RU")+" ₽";
}
function renderTrips() {
  const box = document.getElementById("tripsList");
  const flt = document.getElementById("filterEmp").value || "ALL";
  const curMonth = "." + String(new Date().getMonth() + 1).padStart(2, "0") + "." + new Date().getFullYear();

  let sumZp = 0, sumSut = 0;
  const rowsHtml = [];

  state.trips.forEach((t, idx) => {
    if ((state.role === "admin" || state.role === "director") && flt !== "ALL" && t.employee !== flt) return;
    if (String(t.date).includes(curMonth)) {
      sumZp += Number(t.totalZp) || 0;
      sumSut += Number(t.sut) || 0;
    }
    rowsHtml.push(`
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
        <div style="display:flex;gap:8px;align-items:center;margin-top:7px;flex-wrap:wrap">
          ${t.photoUrl ? `<a href="${t.photoUrl}" target="_blank" style="font-size:12px;color:#60A5FA;font-weight:700;text-decoration:none;margin-right:4px">📷 Фото</a>` : ""}
          ${state.role !== "director" && t.recordId ? `<button type="button" class="j-edit" onclick="startEdit(${idx})">✏️ Изменить</button>` : ""}
          ${state.role !== "director" && t.recordId ? `<button type="button" class="j-del" onclick="delTrip('${t.recordId}')">🗑 Удалить</button>` : ""}
        </div>
      </div>
    `);
  });

  document.getElementById("statZp").textContent = `${sumZp.toLocaleString()} ₽`;
  document.getElementById("statSut").textContent = `${sumSut.toLocaleString()} ₽`;

  box.innerHTML = rowsHtml.length ? rowsHtml.join("") : '<div style="color:var(--mut);font-size:13px">Записей пока нет</div>';
}

async function delTrip(id) {
  if (!confirm("Удалить эту запись из журнала?")) return;
  try {
    const r = await api({ action: "delete_trip", pin: state.pin, recordId: id });
    if (r.status === "ok") {
      if (state.editingRecordId === id) cancelEdit();
      await loadData();
    } else alert(r.message || "Ошибка удаления");
  } catch (e) {
    alert("Ошибка сети");
  }
}

renderJoints();
</script>
</body>
</html>
