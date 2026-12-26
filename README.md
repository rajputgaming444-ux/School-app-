<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>उड़ान रिद्धि सिद्धि पब्लिक स्कूल • कछनारा (v5)</title>
  <link rel="manifest" href="./manifest.json" />
  <meta name="theme-color" content="#ea580c" />
  <style>
    :root {
      --bg: #f1f5f9;
      --card: #ffffff;
      --ink: #0f172a;
      --muted: #64748b;
      --primary: #ea580c;
      --primary-dark: #c2410c;
      --border: #e2e8f0;
      --ok: #15803d;
      --warn: #b45309;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, "Noto Sans Devanagari", sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--ink); }
    .lock-wrap {
      min-height: 100vh; display: grid; place-items: center; padding: 20px;
      background: linear-gradient(155deg, #3730a3 0%, #581c87 48%, #c2410c 100%);
    }
    .lock-card {
      width: 100%; max-width: 370px; background: #fff; border-radius: 24px;
      padding: 30px 24px; text-align: center; box-shadow: 0 24px 60px rgba(0,0,0,.32);
    }
    .logo-box {
      width: 72px; height: 72px; margin: 0 auto 14px; border-radius: 18px;
      background: #ff9800; color: #fff; display: grid; place-items: center;
      font-size: 36px; box-shadow: 0 10px 20px rgba(234,88,12,.25);
    }
    h1 { margin: 0; font-size: 22px; font-weight: 800; }
    .sub { color: var(--primary-dark); font-size: 13px; margin: 5px 0 18px; font-weight: 700; }
    input, select, button, textarea {
      width: 100%; padding: 11px 13px; border-radius: 12px; border: 1px solid var(--border); font-size: 14px;
    }
    .pin-box {
      border: 2px solid #cbd5e1; border-radius: 16px; padding: 10px 14px; margin-bottom: 14px; background: #fff;
    }
    .pin-input { border: none; outline: none; text-align: center; letter-spacing: 12px; font-size: 24px; padding: 4px; }
    button {
      background: linear-gradient(90deg, #f97316, #ea580c); color: #fff; border: none; font-weight: 700; cursor: pointer;
    }
    button.secondary { background: #eef2ff; color: #1e293b; border: 1px solid #cbd5e1; }
    button.ok { background: #16a34a; color: #fff; }
    button.danger { background: #fee2e2; color: #991b1b; }
    .msg { color: #b91c1c; font-size: 13px; min-height: 20px; margin-top: 8px; }
    .app { display: none; max-width: 1040px; margin: 0 auto; padding: 14px; }
    header {
      background: var(--card); border: 1px solid var(--border); border-radius: 18px;
      padding: 14px 16px; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; align-items: center;
    }
    .badge { background: #dcfce7; color: var(--ok); padding: 4px 10px; border-radius: 999px; font-size: 12px; font-weight: 700; }
    .warn-badge { background: #fef3c7; color: var(--warn); }
    .tabs { display: flex; gap: 8px; flex-wrap: wrap; margin: 12px 0; }
    .tab { width: auto; padding: 9px 14px; background: #fff; color: var(--ink); border: 1px solid var(--border); font-size: 14px; }
    .tab.active { background: var(--primary); color: #fff; border-color: var(--primary); }
    .panel { display: none; background: var(--card); border: 1px solid var(--border); border-radius: 18px; padding: 16px; }
    .panel.active { display: block; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(175px, 1fr)); gap: 10px; margin-bottom: 12px; }
    .stat { background: #f8fafc; border: 1px solid var(--border); border-radius: 14px; padding: 12px; }
    .stat b { font-size: 22px; display: block; margin-top: 4px; }
    .toolbar { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; align-items: center; }
    .toolbar > * { width: auto; }
    table { width: 100%; border-collapse: collapse; margin-top: 8px; font-size: 13.5px; }
    th, td { border-bottom: 1px solid var(--border); padding: 9px 7px; text-align: left; vertical-align: middle; }
    .row-actions { display: flex; gap: 6px; flex-wrap: wrap; }
    .row-actions button { width: auto; padding: 6px 10px; font-size: 12px; }
    .notice { background: #fff7ed; border: 1px solid #fed7aa; color: #9a3412; padding: 10px 12px; border-radius: 12px; font-size: 12.5px; margin-bottom: 12px; }
    .receipt-box {
      display: none; position: fixed; inset: 0; background: rgba(15,23,42,.6); z-index: 50;
      padding: 16px; overflow: auto;
    }
    .receipt-card {
      max-width: 520px; margin: 24px auto; background: #fff; border-radius: 16px; padding: 20px;
    }
    @media print {
      body * { visibility: hidden; }
      #receiptModal, #receiptModal * { visibility: visible; }
      #receiptModal { position: static; background: none; padding: 0; }
      .no-print { display: none !important; }
    }
  </style>
</head>
<body>
  <section id="lockScreen" class="lock-wrap">
    <form class="lock-card" onsubmit="unlockApp(event)">
      <div class="logo-box">🏫</div>
      <h1>उड़ान रिद्धि सिद्धि</h1>
      <div class="sub">पब्लिक स्कूल • कछनारा</div>
      <div id="protoNotice" class="notice" style="display:none;">
        लोकल फ़ाइल मोड सक्रिय है। परमानेंट सेविंग के लिए <b>https://rajputgaming444-ux.github.io/School-app-/</b> खोलें।
      </div>
      <label for="pinInput" style="display:block;font-size:13px;color:#475569;margin-bottom:8px;text-align:left;">Admin PIN (Default: 1234)</label>
      <div class="pin-box">
        <input id="pinInput" class="pin-input" type="password" inputmode="numeric" maxlength="6" placeholder="••••" required />
      </div>
      <button type="submit">डैशबोर्ड खोलें (Unlock)</button>
      <div id="lockMsg" class="msg"></div>
    </form>
  </section>

  <main id="appShell" class="app">
    <header>
      <div>
        <strong>उड़ान रिद्धि सिद्धि पब्लिक स्कूल, कछनारा</strong>
        <div style="font-size:12px;color:var(--muted);">URSPS Admin v5 • ब्लॉक डग, झालावाड़ • सत्र 2026-27</div>
      </div>
      <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;">
        <span id="envBadge" class="badge">Local Mode</span>
        <button class="secondary" style="width:auto;padding:7px 12px;" onclick="lockApp()">Lock</button>
      </div>
    </header>

    <div class="tabs">
      <button class="tab active" onclick="openTab('dash', this)">डैशबोर्ड</button>
      <button class="tab" onclick="openTab('students', this)">विद्यार्थी</button>
      <button class="tab" onclick="openTab('attendance', this)">Bulk उपस्थिति</button>
      <button class="tab" onclick="openTab('fees', this)">फ़ीस व रसीद</button>
      <button class="tab" onclick="openTab('tools', this)">डेटा सेफ्टी व सेटिंग्स</button>
    </div>

    <section id="dash" class="panel active">
      <div class="grid">
        <div class="stat"><span>कुल विद्यार्थी</span><b id="stCount">0</b></div>
        <div class="stat"><span>आज उपस्थित (P)</span><b id="stPresent">0</b></div>
        <div class="stat"><span>आज अनुपस्थित (A/L)</span><b id="stAbsent">0</b></div>
        <div class="stat"><span>कुल जमा फ़ीस (₹)</span><b id="stPaid">0</b></div>
        <div class="stat"><span>बकाया फ़ीस (₹)</span><b id="stDue">0</b></div>
      </div>
      <div class="toolbar">
        <button class="secondary" onclick="promoteSession()">अगले सत्र में कक्षा प्रमोट करें (Session Promotion)</button>
        <button onclick="exportCSV()">CSV Export</button>
      </div>
    </section>

    <section id="students" class="panel">
      <form onsubmit="saveStudent(event)">
        <input type="hidden" id="stuId" />
        <div class="grid">
          <input id="stuName" placeholder="विद्यार्थी का नाम" required />
          <input id="stuFather" placeholder="पिता का नाम" required />
          <select id="stuClass">
            <option>Nursery</option><option>LKG</option><option>UKG</option>
            <option>1st</option><option>2nd</option><option>3rd</option><option>4th</option>
            <option>5th</option><option>6th</option><option>7th</option><option>8th</option>
          </select>
          <input id="stuPhone" placeholder="WhatsApp नंबर (10 अंक)" inputmode="numeric" />
          <input id="stuFeeTotal" type="number" placeholder="कुल फ़ीस (₹)" value="6000" required />
          <input id="stuFeePaid" type="number" placeholder="जमा फ़ीस (₹)" value="0" required />
        </div>
        <div class="row-actions">
          <button type="submit">विद्यार्थी सेव / अपडेट करें</button>
          <button type="button" class="secondary" onclick="resetStudentForm()">फ़ॉर्म साफ़ करें</button>
        </div>
      </form>

      <div class="toolbar" style="margin-top:14px;">
        <input id="stuSearch" placeholder="नाम या पिता के नाम से खोजें..." oninput="renderAll()" />
        <select id="stuClassFilter" onchange="renderAll()">
          <option value="ALL">सभी कक्षाएं</option>
          <option>Nursery</option><option>LKG</option><option>UKG</option>
          <option>1st</option><option>2nd</option><option>3rd</option><option>4th</option>
          <option>5th</option><option>6th</option><option>7th</option><option>8th</option>
        </select>
      </div>

      <table>
        <thead>
          <tr><th>नाम / पिता</th><th>कक्षा</th><th>फ़ीस</th><th>कार्रवाई</th></tr>
        </thead>
        <tbody id="studentTable"></tbody>
      </table>
    </section>

    <section id="attendance" class="panel">
      <div class="toolbar">
        <select id="attClassFilter" onchange="renderAll()">
          <option value="ALL">सभी कक्षाएं</option>
          <option>Nursery</option><option>LKG</option><option>UKG</option>
          <option>1st</option><option>2nd</option><option>3rd</option><option>4th</option>
          <option>5th</option><option>6th</option><option>7th</option><option>8th</option>
        </select>
        <button class="ok" onclick="bulkMark('P')">फ़िल्टर में सभी को Present</button>
        <button class="danger" onclick="bulkMark('A')">फ़िल्टर में सभी को Absent</button>
        <button class="secondary" onclick="bulkMark('L')">सभी को Leave</button>
      </div>
      <table>
        <thead><tr><th>नाम</th><th>कक्षा</th><th>स्थिति</th></tr></thead>
        <tbody id="attTable"></tbody>
      </table>
    </section>

    <section id="fees" class="panel">
      <table>
        <thead><tr><th>नाम</th><th>जमा / कुल</th><th>बकाया</th><th>कार्रवाई</th></tr></thead>
        <tbody id="feeTable"></tbody>
      </table>
    </section>

    <section id="tools" class="panel">
      <div class="grid">
        <button onclick="exportCSV()">CSV बैकअप डाउनलोड करें</button>
        <button class="secondary" onclick="exportJSON()">JSON बैकअप डाउनलोड करें</button>
        <label class="secondary" style="display:grid;place-items:center;border-radius:12px;cursor:pointer;font-weight:700;">
          JSON Restore चुनें
          <input type="file" accept=".json" style="display:none;" onchange="importJSON(event)" />
        </label>
        <button class="secondary" onclick="changePin()">Admin PIN बदलें</button>
        <button class="danger" onclick="resetDemoData()">डेमो डेटा रीसेट करें</button>
      </div>
    </section>
  </main>

  <div id="receiptModal" class="receipt-box">
    <div class="receipt-card">
      <h3 style="margin:0 0 4px;">उड़ान रिद्धि सिद्धि पब्लिक स्कूल</h3>
      <div style="font-size:12px;color:#64748b;margin-bottom:12px;">कछनारा, ब्लॉक डग, झालावाड़ • फ़ीस रसीद (2026-27)</div>
      <div id="receiptBody" style="font-size:14px;line-height:1.7;"></div>
      <div class="row-actions no-print" style="margin-top:16px;">
        <button onclick="window.print()">Print / PDF सेव करें</button>
        <button class="secondary" onclick="closeReceipt()">बंद करें</button>
      </div>
    </div>
  </div>

  <script>
    const DB_KEY = "ursps_school_db_v5";
    const isHttp = location.protocol === "https:" || location.protocol === "http:";

    const defaultDB = () => ({
      pin: "1234",
      students: [
        { id: 1, name: "आर्यन सिंह", father: "राजेंद्र सिंह", cls: "6th", phone: "9876543210", feeTotal: 6000, feePaid: 3500, att: "P" },
        { id: 2, name: "प्रिया शर्मा", father: "महेश शर्मा", cls: "5th", phone: "9876543211", feeTotal: 5500, feePaid: 5500, att: "P" }
      ]
    });

    function loadDB() {
      try {
        const raw = localStorage.getItem(DB_KEY);
        if (!raw) return defaultDB();
        const parsed = JSON.parse(raw);
        return { pin: parsed.pin || "1234", students: Array.isArray(parsed.students) ? parsed.students : [] };
      } catch {
        return defaultDB();
      }
    }

    let db = loadDB();

    function saveDB() {
      try { localStorage.setItem(DB_KEY, JSON.stringify(db)); } catch {}
    }

    (function initEnv() {
      const badge = document.getElementById("envBadge");
      if (!isHttp) {
        document.getElementById("protoNotice").style.display = "block";
        badge.textContent = "Local File";
        badge.classList.add("warn-badge");
      } else if ("serviceWorker" in navigator) {
        navigator.serviceWorker.register("./sw.js").catch(() => {});
      }
    })();

    function unlockApp(e) {
      e.preventDefault();
      const entered = document.getElementById("pinInput").value.trim();
      if (entered === String(db.pin || "1234")) {
        document.getElementById("lockMsg").textContent = "";
        document.getElementById("lockScreen").style.display = "none";
        document.getElementById("appShell").style.display = "block";
        renderAll();
      } else {
        document.getElementById("lockMsg").textContent = "गलत PIN! डिफ़ॉल्ट PIN 1234 है।";
      }
    }

    function lockApp() {
      document.getElementById("pinInput").value = "";
      document.getElementById("appShell").style.display = "none";
      document.getElementById("lockScreen").style.display = "grid";
    }

    function openTab(id, btn) {
      document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
      document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
      document.getElementById(id).classList.add("active");
      btn.classList.add("active");
    }

    function renderAll() {
      const total = db.students.length;
      const present = db.students.filter(s => s.att === "P").length;
      const absent = total - present;
      const paid = db.students.reduce((a, s) => a + Number(s.feePaid || 0), 0);
      const due = db.students.reduce((a, s) => a + Math.max(0, Number(s.feeTotal || 0) - Number(s.feePaid || 0)), 0);

      document.getElementById("stCount").textContent = total;
      document.getElementById("stPresent").textContent = present;
      document.getElementById("stAbsent").textContent = absent;
      document.getElementById("stPaid").textContent = paid;
      document.getElementById("stDue").textContent = due;

      const q = (document.getElementById("stuSearch")?.value || "").trim().toLowerCase();
      const cf = document.getElementById("stuClassFilter")?.value || "ALL";
      const filteredStudents = db.students.filter(s =>
        (cf === "ALL" || s.cls === cf) &&
        (!q || s.name.toLowerCase().includes(q) || s.father.toLowerCase().includes(q))
      );

      document.getElementById("studentTable").innerHTML = filteredStudents.map(s => `
        <tr>
          <td><b>${s.name}</b><br><small style="color:#64748b">${s.father} • ${s.phone || "-"}</small></td>
          <td>${s.cls}</td>
          <td>₹${s.feePaid} / ₹${s.feeTotal}</td>
          <td class="row-actions">
            <button class="secondary" onclick="editStudent(${s.id})">Edit</button>
            <button class="danger" onclick="deleteStudent(${s.id})">Del</button>
          </td>
        </tr>
      `).join("");

      const acf = document.getElementById("attClassFilter")?.value || "ALL";
      const attList = db.students.filter(s => acf === "ALL" || s.cls === acf);
      document.getElementById("attTable").innerHTML = attList.map(s => `
        <tr>
          <td>${s.name}</td>
          <td>${s.cls}</td>
          <td>
            <select onchange="setAtt(${s.id}, this.value)" style="width:auto;padding:6px;">
              <option value="P" ${s.att === "P" ? "selected" : ""}>Present (P)</option>
              <option value="A" ${s.att === "A" ? "selected" : ""}>Absent (A)</option>
              <option value="L" ${s.att === "L" ? "selected" : ""}>Leave (L)</option>
            </select>
          </td>
        </tr>
      `).join("");

      document.getElementById("feeTable").innerHTML = db.students.map(s => {
        const rem = Math.max(0, Number(s.feeTotal || 0) - Number(s.feePaid || 0));
        const text = encodeURIComponent(`नमस्ते ${s.father} जी, उड़ान रिद्धि सिद्धि पब्लिक स्कूल (कछनारा) से ${s.name} की बकाया फ़ीस ₹${rem} है।`);
        return `
          <tr>
            <td><b>${s.name}</b> (${s.cls})</td>
            <td>₹${s.feePaid} / ₹${s.feeTotal}</td>
            <td>₹${rem}</td>
            <td class="row-actions">
              <button class="ok" onclick="addPartialFee(${s.id})">+ फ़ीस</button>
              <button class="secondary" onclick="openReceipt(${s.id})">रसीद</button>
              <a href="https://wa.me/91${(s.phone || "").replace(/\D/g, "")}?text=${text}" target="_blank" rel="noopener">
                <button type="button" class="secondary">WhatsApp</button>
              </a>
            </td>
          </tr>
        `;
      }).join("");

      saveDB();
    }

    function saveStudent(e) {
      e.preventDefault();
      const id = document.getElementById("stuId").value;
      const obj = {
        id: id ? Number(id) : Date.now(),
        name: document.getElementById("stuName").value.trim(),
        father: document.getElementById("stuFather").value.trim(),
        cls: document.getElementById("stuClass").value,
        phone: document.getElementById("stuPhone").value.trim(),
        feeTotal: Number(document.getElementById("stuFeeTotal").value || 0),
        feePaid: Number(document.getElementById("stuFeePaid").value || 0),
        att: "P"
      };
      if (id) {
        const idx = db.students.findIndex(s => s.id === Number(id));
        if (idx > -1) { obj.att = db.students[idx].att; db.students[idx] = obj; }
      } else {
        db.students.push(obj);
      }
      resetStudentForm();
      renderAll();
    }

    function editStudent(id) {
      const s = db.students.find(x => x.id === id);
      if (!s) return;
      document.getElementById("stuId").value = s.id;
      document.getElementById("stuName").value = s.name;
      document.getElementById("stuFather").value = s.father;
      document.getElementById("stuClass").value = s.cls;
      document.getElementById("stuPhone").value = s.phone || "";
      document.getElementById("stuFeeTotal").value = s.feeTotal;
      document.getElementById("stuFeePaid").value = s.feePaid;
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function resetStudentForm() {
      document.getElementById("stuId").value = "";
      document.getElementById("stuName").value = "";
      document.getElementById("stuFather").value = "";
      document.getElementById("stuPhone").value = "";
      document.getElementById("stuFeeTotal").value = "6000";
      document.getElementById("stuFeePaid").value = "0";
    }

    function deleteStudent(id) {
      if (confirm("क्या इस विद्यार्थी का रिकॉर्ड हटाना है?")) {
        db.students = db.students.filter(s => s.id !== id);
        renderAll();
      }
    }

    function setAtt(id, val) {
      const s = db.students.find(x => x.id === id);
      if (s) { s.att = val; renderAll(); }
    }

    function bulkMark(val) {
      const acf = document.getElementById("attClassFilter")?.value || "ALL";
      db.students.forEach(s => { if (acf === "ALL" || s.cls === acf) s.att = val; });
      renderAll();
    }

    function addPartialFee(id) {
      const s = db.students.find(x => x.id === id);
      if (!s) return;
      const amt = Number(prompt(`${s.name} के लिए नई जमा राशि (₹) लिखें:`, "500") || 0);
      if (amt > 0) {
        s.feePaid = Number(s.feePaid || 0) + amt;
        renderAll();
      }
