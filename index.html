<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Расписание — Mavi</title>
  <style>
    :root {
      --bg: #0f1117;
      --card: #181b24;
      --card-2: #1f2430;
      --text: #eef1f6;
      --muted: #9aa3b2;
      --accent: #6c8cff;
      --ok: #38c172;
      --warn: #f59e0b;
      --bad: #ef4444;
      --border: #2a3040;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 20px;
    }
    .wrap { max-width: 820px; margin: 0 auto; }
    h1 { margin: 0 0 16px; font-size: 24px; }
    .controls {
      display: flex; flex-wrap: wrap; gap: 10px;
      background: var(--card); padding: 14px; border-radius: 14px;
      border: 1px solid var(--border); margin-bottom: 16px;
    }
    select, input, button {
      background: var(--card-2); color: var(--text);
      border: 1px solid var(--border); border-radius: 10px;
      padding: 9px 12px; font-size: 14px;
    }
    button { background: var(--accent); border: none; font-weight: 600; cursor: pointer; }
    button:hover { opacity: 0.92; }
    .meta { color: var(--muted); font-size: 14px; margin-bottom: 12px; }
    .lesson {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 14px; padding: 14px 16px; margin-bottom: 10px;
    }
    .lesson.replaced { border-color: rgba(245, 158, 11, 0.55); }
    .lesson.canceled { border-color: rgba(239, 68, 68, 0.55); opacity: 0.85; }
    .top { display: flex; justify-content: space-between; gap: 10px; align-items: center; }
    .num { font-weight: 700; color: var(--accent); }
    .time { color: var(--muted); font-size: 13px; }
    .badge {
      font-size: 12px; padding: 3px 8px; border-radius: 999px; font-weight: 600;
    }
    .badge.ok { background: rgba(56, 193, 114, 0.15); color: var(--ok); }
    .badge.warn { background: rgba(245, 158, 11, 0.16); color: var(--warn); }
    .badge.bad { background: rgba(239, 68, 68, 0.16); color: var(--bad); }
    .items { margin-top: 8px; display: grid; gap: 6px; }
    .item { background: var(--card-2); padding: 8px 10px; border-radius: 8px; font-size: 14px; }
    .sub { font-weight: 600; }
    .extra { color: var(--muted); font-size: 13px; margin-top: 2px; }
  </style>
</head>
<body>
  <div class="wrap">
    <h1>📅 Расписание</h1>
    <div class="controls">
      <select id="classSelect"></select>
      <input id="dateInput" type="date" value="2026-12-03" />
      <button id="todayBtn" type="button">03.12.2026</button>
    </div>
    <div id="meta" class="meta"></div>
    <div id="list"></div>
  </div>

  <!-- Твой файл расписания должен объявлять глобальный объект NIKA -->
  <script src="schedule.js"></script>
  <script>
    const DAY_SHORT = ["Пн", "Вт", "Ср", "Чт", "Пт", "Сб", "Вс"];

    function parseDMY(str) {
      const [d, m, y] = str.split(".").map(Number);
      return new Date(y, m - 1, d);
    }

    function toDMY(isoDate) {
      const [y, m, d] = isoDate.split("-");
      return `${d}.${m}.${y}`;
    }

    function decodeItem(item, nika) {
      if (!item) return [];
      const subjects = nika.SUBJECTS || {};
      const teachers = nika.TEACHERS || {};
      const rooms = nika.ROOMS || {};
      const groups = nika.CLASSGROUPS || {};

      const sList = Array.isArray(item.s) ? item.s : (item.s ? [item.s] : []);
      const tList = Array.isArray(item.t) ? item.t : [];
      const rList = Array.isArray(item.r) ? item.r : [];
      const gList = Array.isArray(item.g) ? item.g : [];

      return sList.map((sc, i) => ({
        subject: (subjects[sc] || sc || "").trim(),
        teacher: (teachers[tList[i]] || "").trim(),
        room: (rooms[rList[i]] || "").trim(),
        group: (groups[gList[i]] || "").trim(),
      }));
    }

    function init() {
      const nika = window.NIKA;
      const classSelect = document.getElementById("classSelect");
      const dateInput = document.getElementById("dateInput");
      const todayBtn = document.getElementById("todayBtn");

      if (!nika) {
        document.getElementById("meta").textContent =
          "Не найден объект NIKA. Проверь, что файл schedule.js лежит рядом с index.html и объявляет NIKA.";
        return;
      }

      const classes = nika.CLASSES || {};
      const entries = Object.entries(classes).sort((a, b) =>
        a[1].localeCompare(b[1], "ru", { numeric: true })
      );

      for (const [id, name] of entries) {
        const opt = document.createElement("option");
        opt.value = id;
        opt.textContent = name.trim();
        if (name.trim() === "7г") opt.selected = true;
        classSelect.appendChild(opt);
      }

      function render() {
        const classId = classSelect.value;
        const className = (classes[classId] || "").trim();
        const dmy = toDMY(dateInput.value || "2026-12-03");
        const dt = parseDMY(dmy);
        const jsDay = dt.getDay(); // 0=Вс, 1=Пн..6=Сб
        const weekdayNum = jsDay === 0 ? 7 : jsDay;
        const dayNames = nika.DAY_NAMES || DAY_SHORT;
        const dayTitle = dayNames[weekdayNum - 1] || DAY_SHORT[weekdayNum - 1];

        let activePeriod = null;
        for (const [pid, p] of Object.entries(nika.PERIODS || {})) {
          const b = parseDMY(p.b);
          const e = parseDMY(p.e);
          if (b <= dt && dt <= e) {
            activePeriod = pid;
            break;
          }
        }

        const metaEl = document.getElementById("meta");
        const listEl = document.getElementById("list");
        listEl.innerHTML = "";

        if (!activePeriod) {
          metaEl.textContent = `Класс ${className} · ${dayTitle}, ${dmy} — вне активного периода`;
          return;
        }

        const baseSched = ((nika.CLASS_SCHEDULE || {})[activePeriod] || {})[classId] || {};
        const exchanges = ((nika.CLASS_EXCHANGE || {})[classId] || {})[dmy] || {};
        const times = nika.LESSON_TIMES || {};

        const dayBase = {};
        for (const [code, item] of Object.entries(baseSched)) {
          if (/^\d/.test(code) && Number(code[0]) === weekdayNum) {
            const num = Number(code.slice(1));
            if (!Number.isNaN(num)) dayBase[num] = item;
          }
        }

        const nums = Array.from(new Set([
          ...Object.keys(dayBase).map(Number),
          ...Object.keys(exchanges).filter(k => /^\d+$/.test(k)).map(Number),
        ])).sort((a, b) => a - b);

        metaEl.textContent = `Класс ${className} · ${dayTitle}, ${dmy}`;

        if (!nums.length) {
          listEl.innerHTML = `<div class="lesson">Занятий нет.</div>`;
          return;
        }

        for (const n of nums) {
          const [t0 = "", t1 = ""] = times[String(n)] || [];
          const tStr = [t0, t1].filter(Boolean).join("–");
          const baseItems = dayBase[n] ? decodeItem(dayBase[n], nika) : [];
          const ex = exchanges[String(n)];

          let statusClass = "ok";
          let statusText = "По расписанию";
          let cardClass = "lesson";
          let rowsHtml = "";

          if (ex && ex.s === "F") {
            statusClass = "bad";
            statusText = "Отменён";
            cardClass += " canceled";
            const names = baseItems.map(x => x.subject).filter(Boolean).join(", ") || "Урок";
            rowsHtml = `<div class="item"><div class="sub">${names}</div></div>`;
          } else if (ex) {
            statusClass = "warn";
            statusText = "Замена";
            cardClass += " replaced";
            const newItems = decodeItem(ex, nika);
            rowsHtml = newItems.map((ni, idx) => {
              const oi = baseItems[idx] || {};
              const grp = ni.group ? ` (${ni.group})` : "";
              const subj = (oi.subject && oi.subject !== ni.subject)
                ? `${oi.subject} → ${ni.subject}`
                : ni.subject;
              const room = (oi.room && oi.room !== ni.room)
                ? `каб. ${oi.room} → ${ni.room}`
                : (ni.room ? `каб. ${ni.room}` : "");
              const teacher = (oi.teacher && oi.teacher !== ni.teacher)
                ? `${oi.teacher} → ${ni.teacher}`
                : ni.teacher;
              const extra = [teacher, room].filter(Boolean).join(" · ");
              return `<div class="item"><div class="sub">${subj}${grp}</div>${extra ? `<div class="extra">${extra}</div>` : ""}</div>`;
            }).join("");
          } else {
            rowsHtml = baseItems.map(bi => {
              const grp = bi.group ? ` (${bi.group})` : "";
              const extra = [bi.teacher, bi.room ? `каб. ${bi.room}` : ""].filter(Boolean).join(" · ");
              return `<div class="item"><div class="sub">${bi.subject}${grp}</div>${extra ? `<div class="extra">${extra}</div>` : ""}</div>`;
            }).join("");
          }

          const card = document.createElement("div");
          card.className = cardClass;
          card.innerHTML = `
            <div class="top">
              <div><span class="num">${n} урок</span> <span class="time">${tStr}</span></div>
              <span class="badge ${statusClass}">${statusText}</span>
            </div>
            <div class="items">${rowsHtml}</div>
          `;
          listEl.appendChild(card);
        }
      }

      classSelect.addEventListener("change", render);
      dateInput.addEventListener("change", render);
      todayBtn.addEventListener("click", () => {
        dateInput.value = "2026-12-03";
        render();
      });

      render();
    }

    init();
  </script>
</body>
</html>
