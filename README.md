<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0" />
  <title>WorkTrack — Mobile Attendance & Admin App</title>
  <style>
    :root {
      --bg: #f3f6fb;
      --card: #ffffff;
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --soft-blue: #eff6ff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
      --green-bg: #dcfce7;
      --green-text: #15803d;
      --amber-bg: #fef3c7;
      --amber-text: #b45309;
      --red-bg: #fee2e2;
      --red-text: #b91c1c;
    }
    * { box-sizing: border-box; font-family: "Inter", "Segoe UI", Roboto, Arial, sans-serif; -webkit-tap-highlight-color: transparent; }
    body { margin: 0; background: var(--bg); color: var(--text); padding-bottom: 24px; }

    .app-shell { max-width: 520px; margin: 0 auto; padding: 12px; }
    @media (min-width: 768px) {
      .app-shell.wide { max-width: 1080px; padding: 18px; }
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 16px;
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.05);
      margin-bottom: 12px;
    }
    .login-card { margin-top: 32px; padding: 22px; }

    .brand-row { display: flex; align-items: center; gap: 12px; }
    .brand-icon {
      width: 44px; height: 44px; border-radius: 14px;
      background: linear-gradient(135deg, #2563eb, #3b82f6);
      color: #fff; font-weight: 800; font-size: 20px;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 6px 14px rgba(37, 99, 235, 0.25);
      flex-shrink: 0;
    }

    h2, h3 { margin: 0 0 8px; font-weight: 700; }
    p.sub { margin: 0 0 14px; color: var(--muted); font-size: 13px; line-height: 1.4; }
    label { display: block; font-size: 12px; font-weight: 600; margin-bottom: 5px; color: #334155; }

    input, select, textarea {
      width: 100%; padding: 10px 12px; border: 1px solid #cbd5e1;
      border-radius: 12px; font-size: 14px; margin-bottom: 10px; background: #fff;
    }
    input:focus, select:focus, textarea:focus {
      outline: none; border-color: var(--primary); box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.12);
    }

    button {
      background: var(--primary); color: #fff; border: none; border-radius: 12px;
      padding: 10px 14px; font-size: 13px; font-weight: 600; cursor: pointer;
    }
    button:hover { background: var(--primary-dark); }
    button:disabled { opacity: 0.6; cursor: not-allowed; }
    button.secondary { background: #eef2f6; color: #1e293b; }
    button.secondary:hover { background: #e2e8f0; }
    button.success { background: #16a34a; }
    button.success:hover { background: #15803d; }
    button.danger { background: #dc2626; }
    button.danger:hover { background: #b91c1c; }

    .inline-row { display: flex; gap: 6px; flex-wrap: wrap; margin-bottom: 8px; }
    .inline-row input { margin-bottom: 0; flex: 1; min-width: 140px; }

    .face-box {
      border: 1.5px dashed #93c5fd;
      background: #f8faff;
      border-radius: 16px;
      padding: 12px;
      margin-bottom: 12px;
      text-align: center;
    }
    .face-frame {
      position: relative;
      width: 220px;
      height: 220px;
      margin: 0 auto 10px;
      border-radius: 999px;
      overflow: hidden;
      border: 3px solid var(--primary);
      background: #0f172a;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    video, img.face-preview {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transform: scaleX(-1);
    }
    .face-placeholder {
      color: #cbd5e1;
      font-size: 12px;
      padding: 16px;
    }
    .face-btns { display: flex; justify-content: center; gap: 8px; flex-wrap: wrap; }

    .msg {
      padding: 10px 12px; border-radius: 12px; font-size: 12.5px; margin-top: 10px; display: none;
    }
    .msg.error { display: block; background: var(--red-bg); color: var(--red-text); }
    .msg.success { display: block; background: var(--green-bg); color: var(--green-text); }

    .topbar { display: flex; justify-content: space-between; align-items: center; gap: 10px; }
    .pill {
      display: inline-block; background: var(--soft-blue); color: var(--primary);
      border: 1px solid #bfdbfe; padding: 3px 10px; border-radius: 999px;
      font-size: 11.5px; font-weight: 600;
    }

    .status-pill { display: inline-block; padding: 3px 8px; border-radius: 999px; font-size: 11px; font-weight: 700; }
    .st-p { background: var(--green-bg); color: var(--green-text); }
    .st-l, .st-wo { background: var(--amber-bg); color: var(--amber-text); }
    .st-a { background: var(--red-bg); color: var(--red-text); }
    .st-hd { background: var(--soft-blue); color: var(--primary); }

    .tab-strip {
      display: flex; gap: 8px; overflow-x: auto; padding-bottom: 4px; margin-bottom: 12px;
      scrollbar-width: none;
    }
    .tab-strip::-webkit-scrollbar { display: none; }
    .tab-btn {
      background: #fff; color: #334155; border: 1px solid var(--border);
      border-radius: 999px; padding: 8px 14px; font-size: 12px; white-space: nowrap; flex-shrink: 0;
    }
    .tab-btn.active { background: var(--primary); color: #fff; border-color: var(--primary); }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 10px; }
    .filter-bar { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 8px; margin-bottom: 12px; }
    .filter-bar input, .filter-bar select { margin-bottom: 0; }

    .stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 14px; }
    @media (min-width: 640px) { .stats-grid { grid-template-columns: repeat(4, 1fr); } }
    .stat-tile {
      background: #f8faff; border: 1px solid #e2e8f0; border-radius: 14px; padding: 12px;
    }
    .stat-tile .num { font-size: 20px; font-weight: 800; color: var(--primary); }
    .stat-tile .lbl { font-size: 11.5px; color: var(--muted); margin-top: 3px; font-weight: 500; }

    .quick-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
    @media (min-width: 640px) { .quick-grid { grid-template-columns: repeat(3, 1fr); } }
    .quick-btn {
      background: #f8faff; color: #0f172a; border: 1px solid #dbeafe;
      border-radius: 14px; padding: 12px; text-align: center; font-size: 12px; font-weight: 700;
    }
    .quick-btn:hover { background: var(--soft-blue); border-color: #93c5fd; }

    .table-wrap { overflow-x: auto; border-radius: 12px; border: 1px solid var(--border); }
    table { width: 100%; border-collapse: collapse; font-size: 12px; background: #fff; }
    th, td { border-bottom: 1px solid #e2e8f0; border-right: 1px solid #f1f5f9; padding: 8px; text-align: left; white-space: nowrap; }
    th { background: #f8fafc; font-weight: 700; color: #334155; }
    .hidden { display: none; }
    .actions { display: flex; gap: 6px; }
  </style>
</head>
<body>
  <!-- LOGIN SCREEN -->
  <div id="loginView" class="app-shell">
    <div class="card login-card">
      <div class="brand-row" style="margin-bottom:14px;">
        <div class="brand-icon">W</div>
        <div>
          <h2 style="margin:0;">WorkTrack</h2>
          <div style="font-size:12px;color:var(--muted);">Mobile Attendance & Admin App</div>
        </div>
      </div>
      <p class="sub">Sign in with your Employee ID or Name and Password.</p>

      <label for="loginId">Employee ID or Name</label>
      <input id="loginId" type="text" placeholder="e.g. FTBLR001 or Srinath" autocomplete="username" />

      <label for="loginPass">Password</label>
      <input id="loginPass" type="password" placeholder="Enter password" autocomplete="current-password" />

      <button id="loginBtn" style="width:100%;" onclick="handleLogin()">Login →</button>
      <div id="loginMsg" class="msg"></div>
    </div>
  </div>

  <!-- APP VIEW -->
  <div id="portalView" class="app-shell hidden">
    <div class="card topbar">
      <div class="brand-row">
        <div class="brand-icon">W</div>
        <div>
          <h3 id="welcomeTitle" style="margin-bottom:3px;">Welcome</h3>
          <span id="userMeta" class="pill"></span>
        </div>
      </div>
      <button class="secondary" onclick="handleLogout()">Logout</button>
    </div>

    <!-- EMPLOYEE TABS -->
    <div id="empTabs" class="tab-strip hidden">
      <button class="tab-btn active" data-tab="empPresentTab" onclick="switchEmpTab('empPresentTab', this)">Mark Today's Attendance & OT</button>
      <button class="tab-btn" data-tab="empLeaveTab" onclick="switchEmpTab('empLeaveTab', this)">Apply Leave / WO</button>
      <button class="tab-btn" data-tab="empMonthTab" onclick="switchEmpTab('empMonthTab', this)">My Attendance</button>
    </div>

    <!-- ADMIN TABS -->
    <div id="adminTabs" class="tab-strip hidden">
      <button class="tab-btn active" data-tab="admHomeTab" onclick="switchAdminTab('admHomeTab', this)">Dashboard</button>
      <button class="tab-btn" data-tab="admDetailsTab" onclick="switchAdminTab('admDetailsTab', this)">Employees</button>
      <button class="tab-btn" data-tab="admCreateTab" onclick="switchAdminTab('admCreateTab', this)">Create ID</button>
      <button class="tab-btn" data-tab="admExportTab" onclick="switchAdminTab('admExportTab', this)">Excel Export</button>
      <button class="tab-btn" data-tab="admLeavesTab" onclick="switchAdminTab('admLeavesTab', this)">Leave Approvals</button>
      <button class="tab-btn" data-tab="admAllAttTab" onclick="switchAdminTab('admAllAttTab', this)">All Attendance</button>
      <button class="tab-btn" data-tab="admDocsTab" onclick="switchAdminTab('admDocsTab', this)">Documents</button>
    </div>

    <!-- ================= EMPLOYEE VIEWS ================= -->
    <div id="empPresentTab" class="card emp-panel hidden">
      <h3>Mark Today's Attendance & OT</h3>
      <p class="sub">Default time is auto-set. Capture your face, set OT hours, and submit.</p>

      <!-- FACE AUTH CAMERA BOX -->
      <div class="face-box">
        <div class="face-frame">
          <video id="faceVideo" autoplay playsinline muted class="hidden"></video>
          <img id="facePreviewImg" class="face-preview hidden" alt="Captured Face" />
          <div id="facePlaceholder" class="face-placeholder">Camera off<br/>Tap "Start Camera"</div>
        </div>
        <canvas id="faceCanvas" width="320" height="320" class="hidden"></canvas>

        <div id="faceBadgeWrap" style="margin-bottom:8px;">
          <span id="faceStatusBadge" class="status-pill st-l">Face Not Captured</span>
        </div>

        <div class="face-btns">
          <button type="button" id="startCamBtn" onclick="startFaceCamera()">Start Camera</button>
          <button type="button" id="captureFaceBtn" class="success hidden" onclick="captureFacePhoto()">Capture Face</button>
          <button type="button" id="retakeFaceBtn" class="secondary hidden" onclick="retakeFacePhoto()">Retake</button>
        </div>
      </div>

      <div class="grid-2">
        <div>
          <label for="attStatus">Status</label>
          <select id="attStatus">
            <option value="P">Present (P)</option>
            <option value="HD">Half Day (HD)</option>
            <option value="A">Absent (A)</option>
            <option value="WO">Week Off (WO)</option>
            <option value="L">Leave (L)</option>
          </select>
        </div>
        <div>
          <label for="otHours">OT Hours (Today)</label>
          <input id="otHours" type="number" step="0.5" min="0" value="0" />
        </div>
      </div>

      <label for="logoutTime">Default / Logout Time (Auto-set)</label>
      <div class="inline-row">
        <input id="logoutTime" type="text" placeholder="HH:MM:SS" />
        <button type="button" onclick="setLogoutNow()">Set Now</button>
      </div>
      <div class="inline-row">
        <button type="button" class="secondary" onclick="setLogoutVal('17:30:00')">17:30</button>
        <button type="button" class="secondary" onclick="setLogoutVal('18:30:00')">18:30</button>
        <button type="button" class="secondary" onclick="setLogoutVal('20:00:00')">20:00</button>
        <button type="button" class="secondary" onclick="setLogoutVal('')">Clear</button>
      </div>

      <button id="submitAttBtn" style="width:100%;" onclick="handleSubmitAttendance()">Submit Attendance</button>
      <div id="attMsg" class="msg"></div>
    </div>

    <div id="empLeaveTab" class="card emp-panel hidden">
      <h3>Apply Leave / Week Off</h3>
      <div class="grid-2">
        <div><label for="fromDate">From Date</label><input id="fromDate" type="date" /></div>
        <div><label for="toDate">To Date</label><input id="toDate" type="date" /></div>
        <div>
          <label for="leaveType">Type</label>
          <select id="leaveType">
            <option value="L">Leave (L)</option>
            <option value="WO">Week Off (WO)</option>
          </select>
        </div>
        <div><label for="reason">Reason</label><input id="reason" type="text" placeholder="Enter reason" /></div>
      </div>
      <button id="submitLeaveBtn" style="width:100%;" onclick="handleSubmitLeave()">Submit Request</button>
      <div id="leaveMsg" class="msg"></div>

      <h3 style="margin-top:18px;">My Recent Requests</h3>
      <div class="table-wrap">
        <table>
          <thead><tr><th>From</th><th>To</th><th>Days</th><th>Type</th><th>Reason</th><th>Status</th></tr></thead>
          <tbody id="myLeaveBody"></tbody>
        </table>
      </div>
    </div>

    <div id="empMonthTab" class="card emp-panel hidden">
      <h3>My Month Attendance & Day-wise OT</h3>
      <div id="mySummaryStats" class="stats-grid"></div>
      <div class="table-wrap">
        <table>
          <thead><tr id="myMonthHead"></tr></thead>
          <tbody id="myMonthBody"></tbody>
        </table>
      </div>
    </div>

    <!-- ================= ADMIN VIEWS ================= -->
    <div id="admHomeTab" class="card adm-panel hidden">
      <h3>Admin Dashboard</h3>
      <p class="sub">Live overview of workforce, daily attendance, OT, leave approvals, and documents.</p>
      <div id="adminStats" class="stats-grid"></div>
      <h3>Quick Actions</h3>
      <div class="quick-grid">
        <button type="button" class="quick-btn" onclick="jumpAdminTab('admDetailsTab')">All Employees</button>
        <button type="button" class="quick-btn" onclick="jumpAdminTab('admCreateTab')">Create Single ID</button>
        <button type="button" class="quick-btn" onclick="jumpAdminTab('admExportTab')">Excel Export</button>
        <button type="button" class="quick-btn" onclick="jumpAdminTab('admLeavesTab')">Leave Approvals</button>
        <button type="button" class="quick-btn" onclick="jumpAdminTab('admAllAttTab')">All Attendance</button>
        <button type="button" class="quick-btn" onclick="jumpAdminTab('admDocsTab')">Documents</button>
      </div>
    </div>

    <div id="admDetailsTab" class="card adm-panel hidden">
      <h3>All Employees Details</h3>
      <div class="filter-bar">
        <input id="detSearch" type="text" placeholder="Search ID, Name, Father, PAN..." oninput="renderEmpDetailsTable()" />
        <select id="detRoleFilter" onchange="renderEmpDetailsTable()"><option value="">All Roles</option></select>
        <select id="detTeamFilter" onchange="renderEmpDetailsTable()"><option value="">All Teams</option></select>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Emp ID</th><th>Name</th><th>Father Name</th><th>DOB</th>
              <th>Permanent Address</th><th>Present Address</th><th>Aadhaar Status</th>
              <th>PAN Card Number</th><th>Role</th><th>Team</th><th>Phone</th>
            </tr>
          </thead>
          <tbody id="empDetailsBody"></tbody>
        </table>
      </div>
    </div>

    <div id="admCreateTab" class="card adm-panel hidden">
      <h3>Create Employee ID (Default Random ID)</h3>
      <div class="grid-2">
        <div>
          <label for="newEmpId">Employee ID * (Auto Random Default)</label>
          <div class="inline-row">
            <input id="newEmpId" type="text" placeholder="Auto random ID" />
            <button type="button" class="secondary" onclick="setRandomEmpId()">Random ID</button>
          </div>
        </div>
        <div><label for="newEmpName">Employee Name *</label><input id="newEmpName" type="text" placeholder="Full Name" /></div>
        <div><label for="newEmpPass">Password *</label><input id="newEmpPass" type="text" placeholder="Password" /></div>
        <div><label for="newEmpFather">Father Name</label><input id="newEmpFather" type="text" placeholder="Father's Name" /></div>
        <div><label for="newEmpDob">DOB</label><input id="newEmpDob" type="date" /></div>
        <div><label for="newEmpPhone">Phone</label><input id="newEmpPhone" type="text" placeholder="Mobile Number" /></div>
        <div><label for="newEmpPermAddr">Permanent Address</label><input id="newEmpPermAddr" type="text" placeholder="Permanent Address" /></div>
        <div><label for="newEmpPresAddr">Present Address</label><input id="newEmpPresAddr" type="text" placeholder="Present Address" /></div>
        <div><label for="newEmpAadhaar">Aadhaar Number</label><input id="newEmpAadhaar" type="text" placeholder="12-digit Aadhaar Number" /></div>
        <div><label for="newEmpPan">PAN Card Number</label><input id="newEmpPan" type="text" placeholder="PAN Number" /></div>
        <div><label for="newEmpRole">Role</label><input id="newEmpRole" type="text" value="Loader(WH)" /></div>
        <div><label for="newEmpTeam">Team</label><input id="newEmpTeam" type="text" value="Inventory" /></div>
      </div>
      <button style="width:100%;" onclick="handleCreateEmployee()">Create Single Employee ID</button>
      <div id="createEmpMsg" class="msg"></div>
    </div>

    <div id="admExportTab" class="card adm-panel hidden">
      <h3>Excel Download with Filter</h3>
      <div class="filter-bar">
        <input id="expSearch" type="text" placeholder="Filter by ID or Name..." />
        <select id="expRole"><option value="">All Roles</option></select>
        <select id="expDay"><option value="">All Days (1-31)</option></select>
      </div>
      <div class="grid-2">
        <button onclick="downloadFilteredDetailsExcel()">Download All Employees Details (Excel)</button>
        <button class="success" onclick="downloadFilteredAttendanceExcel()">Download Day-wise & Month Attendance (Excel)</button>
      </div>
      <div id="exportMsg" class="msg"></div>
    </div>

    <div id="admLeavesTab" class="card adm-panel hidden">
      <h3>Leave Request Approvals</h3>
      <div id="adminLeaveMsg" class="msg"></div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Emp ID</th><th>Name</th><th>From</th><th>To</th><th>Days</th><th>Type</th><th>Reason</th><th>Status</th><th>Action</th>
            </tr>
          </thead>
          <tbody id="adminLeaveBody"></tbody>
        </table>
      </div>
    </div>

    <div id="admAllAttTab" class="card adm-panel hidden">
      <h3>All Employees Attendance (Search & Filter)</h3>
      <div class="filter-bar">
        <input id="attSearch" type="text" placeholder="Search ID or Name..." oninput="renderAllAttendanceTable()" />
        <select id="attRoleFilter" onchange="renderAllAttendanceTable()"><option value="">All Roles</option></select>
        <select id="attDaySelect" onchange="renderAllAttendanceTable()"><option value="">All Days (1-31)</option></select>
        <select id="attDayStatusFilter" onchange="renderAllAttendanceTable()">
          <option value="">All Statuses</option>
          <option value="P">Present (P)</option>
          <option value="HD">Half Day (HD)</option>
          <option value="A">Absent (A)</option>
          <option value="WO">Week Off (WO)</option>
          <option value="L">Leave (L)</option>
        </select>
      </div>
      <div class="table-wrap">
        <table>
          <thead><tr id="allEmpHead"></tr></thead>
          <tbody id="allEmpBody"></tbody>
        </table>
      </div>
    </div>

    <div id="admDocsTab" class="card adm-panel hidden">
      <h3>Employees Documents Update</h3>
      <div class="grid-2">
        <div><label for="docEmpId">Employee ID *</label><input id="docEmpId" type="text" placeholder="e.g. FTPLW142" /></div>
        <div><label for="docEmpName">Employee Name</label><input id="docEmpName" type="text" placeholder="Employee Name" /></div>
        <div>
          <label for="docAadhaar">Aadhaar Status</label>
          <select id="docAadhaar"><option value="Pending">Pending</option><option value="Submitted">Submitted</option><option value="Verified">Verified</option></select>
        </div>
        <div>
          <label for="docPan">PAN Status</label>
          <select id="docPan"><option value="Pending">Pending</option><option value="Submitted">Submitted</option><option value="Verified">Verified</option></select>
        </div>
        <div>
          <label for="docPhoto">Photo Status</label>
          <select id="docPhoto"><option value="Pending">Pending</option><option value="Submitted">Submitted</option><option value="Verified">Verified</option></select>
        </div>
        <div>
          <label for="docAgree">Agreement / ID Status</label>
          <select id="docAgree"><option value="Pending">Pending</option><option value="Submitted">Submitted</option><option value="Verified">Verified</option></select>
        </div>
        <div><label for="docRef">Document Reference / Link</label><input id="docRef" type="text" placeholder="Drive link or note" /></div>
      </div>
      <button style="width:100%;" onclick="handleUpdateDocs()">Update Documents</button>
      <div id="docMsg" class="msg"></div>

      <h3 style="margin-top:18px;">Documents Status List</h3>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Emp ID</th><th>Name</th><th>Aadhaar</th><th>PAN</th><th>Photo</th><th>Agreement / ID</th><th>Reference</th><th>Updated At</th>
            </tr>
          </thead>
          <tbody id="empDocsBody"></tbody>
        </table>
      </div>
    </div>
  </div>

  <script>
    // Replace with your deployed Google Apps Script Web App URL (https://script.google.com/macros/s/.../exec)
    const GAS_WEB_APP_URL = "https://script.google.com/macros/s/AKfycbx_HPit4ErwE86GrwqSNxmvaj0kFuPhhmMdHYkDb60olO3012SuLOLo1lHy1oW9Zza4/exec";

    let currentUser = null;
    let cameraStream = null;
    let capturedFaceBase64 = "";
    let adminCache = {
      dashboard: null,
      employeeDetails: [],
      employeeDocuments: [],
      allLeaveRequests: [],
      allEmployees: []
    };

    async function callBackend(bodyObj) {
      if (!GAS_WEB_APP_URL || GAS_WEB_APP_URL.includes("YOUR_GAS_WEB_APP_URL")) {
        throw new Error("Please set GAS_WEB_APP_URL in index.html first.");
      }
      const res = await fetch(GAS_WEB_APP_URL, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify(bodyObj)
      });
      if (!res.ok) {
        throw new Error("HTTP " + res.status);
      }
      return await res.json();
    }

    function getFormattedNowTime() {
      const now = new Date();
      const pad = n => String(n).padStart(2, "0");
      return `${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
    }

    function setLogoutNow() {
      document.getElementById("logoutTime").value = getFormattedNowTime();
    }

    function setLogoutVal(val) {
      document.getElementById("logoutTime").value = val;
    }

    function generateRandomEmpId() {
      const existingIds = new Set(
        (adminCache.employeeDetails || []).map(d => String(d.empId || "").trim().toUpperCase())
      );
      let candidate = "";
      let attempts = 0;
      do {
        const randNum = Math.floor(1000 + Math.random() * 9000);
        candidate = "FTBLR" + randNum;
        attempts++;
      } while (existingIds.has(candidate) && attempts < 50);
      return candidate;
    }

    function setRandomEmpId() {
      document.getElementById("newEmpId").value = generateRandomEmpId();
    }

    function initDaySelectors() {
      const dayOpts = Array.from({ length: 31 }, (_, i) => `<option value="${i + 1}">Day ${i + 1}</option>`).join("");
      document.getElementById("attDaySelect").innerHTML = `<option value="">All Days (1-31)</option>` + dayOpts;
      document.getElementById("expDay").innerHTML = `<option value="">All Days (1-31)</option>` + dayOpts;
    }

    function stopFaceCamera() {
      if (cameraStream) {
        cameraStream.getTracks().forEach(t => t.stop());
        cameraStream = null;
      }
      const video = document.getElementById("faceVideo");
      video.srcObject = null;
      video.classList.add("hidden");
    }

    async function startFaceCamera() {
      clearMsg("attMsg");
      capturedFaceBase64 = "";
      document.getElementById("facePreviewImg").classList.add("hidden");
      document.getElementById("facePlaceholder").classList.add("hidden");
      document.getElementById("retakeFaceBtn").classList.add("hidden");

      try {
        stopFaceCamera();
        cameraStream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: "user", width: { ideal: 480 }, height: { ideal: 480 } },
          audio: false
        });
        const video = document.getElementById("faceVideo");
        video.srcObject = cameraStream;
        video.classList.remove("hidden");
        document.getElementById("startCamBtn").classList.add("hidden");
        document.getElementById("captureFaceBtn").classList.remove("hidden");
        const badge = document.getElementById("faceStatusBadge");
        badge.className = "status-pill st-hd";
        badge.textContent = "Camera Active — Capture Face";
      } catch (err) {
        document.getElementById("facePlaceholder").classList.remove("hidden");
        showMsg("attMsg", "Camera permission denied or unavailable: " + (err && err.message ? err.message : err), true);
      }
    }

    function captureFacePhoto() {
      const video = document.getElementById("faceVideo");
      const canvas = document.getElementById("faceCanvas");
      if (!video || !video.videoWidth) {
        showMsg("attMsg", "Camera feed not ready yet.", true);
        return;
      }

      const ctx = canvas.getContext("2d");
      canvas.width = 320;
      canvas.height = 320;
      ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

      capturedFaceBase64 = canvas.toDataURL("image/jpeg", 0.82);
      const preview = document.getElementById("facePreviewImg");
      preview.src = capturedFaceBase64;
      preview.classList.remove("hidden");

      stopFaceCamera();
      document.getElementById("captureFaceBtn").classList.add("hidden");
      document.getElementById("startCamBtn").classList.add("hidden");
      document.getElementById("retakeFaceBtn").classList.remove("hidden");

      const badge = document.getElementById("faceStatusBadge");
      badge.className = "status-pill st-p";
      badge.textContent = "Face Captured ✓";
    }

    function retakeFacePhoto() {
      capturedFaceBase64 = "";
      const badge = document.getElementById("faceStatusBadge");
      badge.className = "status-pill st-l";
      badge.textContent = "Face Not Captured";
      startFaceCamera();
    }

    function resetFaceBox() {
      stopFaceCamera();
      capturedFaceBase64 = "";
      document.getElementById("facePreviewImg").classList.add("hidden");
      document.getElementById("facePlaceholder").classList.remove("hidden");
      document.getElementById("startCamBtn").classList.remove("hidden");
      document.getElementById("captureFaceBtn").classList.add("hidden");
      document.getElementById("retakeFaceBtn").classList.add("hidden");
      const badge = document.getElementById("faceStatusBadge");
      badge.className = "status-pill st-l";
      badge.textContent = "Face Not Captured";
    }

    function showMsg(elId, text, isError) {
      const el = document.getElementById(elId);
      el.textContent = text;
      el.className = "msg " + (isError ? "error" : "success");
    }

    function clearMsg(elId) {
      const el = document.getElementById(elId);
      el.textContent = "";
      el.className = "msg";
    }

    async function handleLogin() {
      clearMsg("loginMsg");
      initDaySelectors();
      const idVal = document.getElementById("loginId").value.trim();
      const passVal = document.getElementById("loginPass").value.trim();
      const btn = document.getElementById("loginBtn");
      btn.disabled = true;
      btn.textContent = "Logging in...";

      try {
        const res = await callBackend({ action: "login", userId: idVal, password: passVal });
        btn.disabled = false;
        btn.textContent = "Login →";

        if (!res || !res.ok) {
          showMsg("loginMsg", (res && res.message) || "Login failed.", true);
          return;
        }
        currentUser = res.user;
        const shell = document.getElementById("portalView");
        document.getElementById("loginView").classList.add("hidden");
        shell.classList.remove("hidden");
        document.getElementById("welcomeTitle").textContent = "Welcome, " + currentUser.empName;
        document.getElementById("userMeta").textContent =
          `${currentUser.empId} • ${currentUser.role} • ${currentUser.team}`;

        document.querySelectorAll(".emp-panel").forEach(p => p.classList.add("hidden"));
        document.querySelectorAll(".adm-panel").forEach(p => p.classList.add("hidden"));

        if (currentUser.isAdmin) {
          resetFaceBox();
          shell.classList.add("wide");
          document.getElementById("empTabs").classList.add("hidden");
          document.getElementById("adminTabs").classList.remove("hidden");

          adminCache = {
            dashboard: res.dashboard,
            employeeDetails: res.employeeDetails || [],
            employeeDocuments: res.employeeDocuments || [],
            allLeaveRequests: res.allLeaveRequests || [],
            allEmployees: res.allEmployees || []
          };
          populateRoleFilters();
          renderAdminDashboard();
          renderEmpDetailsTable();
          renderAdminLeavesTable();
          renderAllAttendanceTable();
          renderEmpDocsTable();
          setRandomEmpId();

          const firstAdmBtn = document.querySelector("#adminTabs .tab-btn");
          switchAdminTab("admHomeTab", firstAdmBtn);
        } else {
          resetFaceBox();
          setLogoutNow();
          shell.classList.remove("wide");
          document.getElementById("adminTabs").classList.add("hidden");
          document.getElementById("empTabs").classList.remove("hidden");

          renderMonthSummary(res.monthSummary);
          renderMyLeaves(res.leaveHistory || []);

          const firstEmpBtn = document.querySelector("#empTabs .tab-btn");
          switchEmpTab("empPresentTab", firstEmpBtn);
        }
      } catch (err) {
        btn.disabled = false;
        btn.textContent = "Login →";
        showMsg("loginMsg", "Error: " + (err && err.message ? err.message : err), true);
      }
    }

    function handleLogout() {
      resetFaceBox();
      currentUser = null;
      document.getElementById("loginPass").value = "";
      document.getElementById("portalView").classList.add("hidden");
      document.getElementById("loginView").classList.remove("hidden");
    }

    function switchEmpTab(tabId, btnEl) {
      if (tabId !== "empPresentTab") stopFaceCamera();
      else if (!document.getElementById("logoutTime").value.trim()) setLogoutNow();
      document.querySelectorAll(".emp-panel").forEach(p => p.classList.add("hidden"));
      document.getElementById(tabId).classList.remove("hidden");
      document.querySelectorAll("#empTabs .tab-btn").forEach(b => b.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
    }

    function switchAdminTab(tabId, btnEl) {
      if (tabId === "admCreateTab" && !document.getElementById("newEmpId").value.trim()) {
        setRandomEmpId();
      }
      document.querySelectorAll(".adm-panel").forEach(p => p.classList.add("hidden"));
      document.getElementById(tabId).classList.remove("hidden");
      document.querySelectorAll("#adminTabs .tab-btn").forEach(b => b.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
    }

    function jumpAdminTab(tabId) {
      const btn = document.querySelector(`#adminTabs .tab-btn[data-tab="${tabId}"]`);
      switchAdminTab(tabId, btn);
    }

    async function handleSubmitAttendance() {
      if (!currentUser || currentUser.isAdmin) return;
      clearMsg("attMsg");

      if (!capturedFaceBase64) {
        showMsg("attMsg", "Please start camera and capture your face photo before submitting.", true);
        return;
      }

      if (!document.getElementById("logoutTime").value.trim()) {
        setLogoutNow();
      }

      const btn = document.getElementById("submitAttBtn");
      btn.disabled = true;

      const payload = {
        empId: currentUser.empId,
        empName: currentUser.empName,
        role: currentUser.role,
        status: document.getElementById("attStatus").value,
        otHours: document.getElementById("otHours").value,
        logoutTime: document.getElementById("logoutTime").value.trim(),
        facePhotoBase64: capturedFaceBase64,
        faceCheckNote: "Face Captured"
      };

      try {
        const res = await callBackend({ action: "submitAttendance", payload: payload });
        btn.disabled = false;
        if (!res || !res.ok) {
          showMsg("attMsg", (res && res.message) || "Failed to save.", true);
          return;
        }
        showMsg("attMsg", res.message, false);
        if (res.monthSummary) renderMonthSummary(res.monthSummary);
      } catch (err) {
        btn.disabled = false;
        showMsg("attMsg", "Error: " + err.message, true);
      }
    }

    async function handleSubmitLeave() {
      if (!currentUser || currentUser.isAdmin) return;
      clearMsg("leaveMsg");
      const btn = document.getElementById("submitLeaveBtn");
      btn.disabled = true;

      const payload = {
        empId: currentUser.empId,
        empName: currentUser.empName,
        fromDate: document.getElementById("fromDate").value,
        toDate: document.getElementById("toDate").value,
        leaveType: document.getElementById("leaveType").value,
        reason: document.getElementById("reason").value.trim()
      };

      try {
        const res = await callBackend({ action: "submitLeave", payload: payload });
        btn.disabled = false;
        if (!res || !res.ok) {
          showMsg("leaveMsg", (res && res.message) || "Request failed.", true);
          return;
        }
        showMsg("leaveMsg", res.message, false);
        document.getElementById("reason").value = "";
        renderMyLeaves(res.leaveHistory || []);
        if (res.monthSummary) renderMonthSummary(res.monthSummary);
      } catch (err) {
        btn.disabled = false;
        showMsg("leaveMsg", "Error: " + err.message, true);
      }
    }

    function statusBadgeClass(st) {
      const u = String(st || "").toUpperCase();
      if (u === "P" || u === "APPROVED" || u === "VERIFIED") return "status-pill st-p";
      if (u === "A" || u === "REJECTED") return "status-pill st-a";
      if (u === "L" || u === "WO" || u === "PENDING") return "status-pill st-l";
      if (u === "HD") return "status-pill st-hd";
      return "";
    }

    function renderMyLeaves(list) {
      const tbody = document.getElementById("myLeaveBody");
      if (!list.length) {
        tbody.innerHTML = `<tr><td colspan="6">No leave requests found.</td></tr>`;
        return;
      }
      tbody.innerHTML = list.map(r => `
        <tr>
          <td>${r.fromDate}</td><td>${r.toDate}</td><td>${r.days}</td>
          <td>${r.type}</td><td>${r.reason}</td>
          <td><span class="${statusBadgeClass(r.status)}">${r.status}</span></td>
        </tr>
      `).join("");
    }

    function renderMonthSummary(s) {
      if (!s) return;
      document.getElementById("mySummaryStats").innerHTML = `
        <div class="stat-tile"><div class="num">${s.totalPresent}</div><div class="lbl">Present</div></div>
        <div class="stat-tile"><div class="num">${s.totalAbsent}</div><div class="lbl">Absent</div></div>
        <div class="stat-tile"><div class="num">${s.totalHalfDay}</div><div class="lbl">Half Day</div></div>
        <div class="stat-tile"><div class="num">${s.totalOt}h</div><div class="lbl">Total OT</div></div>
        <div class="stat-tile"><div class="num">${s.totalWeekOff}</div><div class="lbl">Week Off</div></div>
        <div class="stat-tile"><div class="num">${s.totalLeave}</div><div class="lbl">Leave</div></div>
      `;

      const days = Array.from({ length: 31 }, (_, i) => i + 1);
      document.getElementById("myMonthHead").innerHTML =
        `<th>Emp ID</th><th>Name</th>` + days.map(d => `<th>${d}</th>`).join("") + `<th>Total OT</th>`;

      const dayCells = days.map((_, idx) => {
        const st = (s.days && s.days[idx]) || "-";
        const ot = (s.daysOt && s.daysOt[idx]) || 0;
        return `<td>${st}${ot > 0 ? `<br><small>(${ot}h)</small>` : ""}</td>`;
      }).join("");

      document.getElementById("myMonthBody").innerHTML = `
        <tr><td>${s.empId}</td><td>${s.empName}</td>${dayCells}<td><b>${s.totalOt}h</b></td></tr>
      `;
    }

    function populateRoleFilters() {
      const roles = new Set();
      const teams = new Set();
      (adminCache.employeeDetails || []).forEach(d => {
        if (d.role) roles.add(d.role);
        if (d.team) teams.add(d.team);
      });
      const roleOpts = `<option value="">All Roles</option>` + Array.from(roles).map(r => `<option value="${r}">${r}</option>`).join("");
      const teamOpts = `<option value="">All Teams</option>` + Array.from(teams).map(t => `<option value="${t}">${t}</option>`).join("");
      document.getElementById("detRoleFilter").innerHTML = roleOpts;
      document.getElementById("detTeamFilter").innerHTML = teamOpts;
      document.getElementById("attRoleFilter").innerHTML = roleOpts;
      document.getElementById("expRole").innerHTML = roleOpts;
    }

    function renderAdminDashboard() {
      const dash = adminCache.dashboard;
      if (!dash) return;
      document.getElementById("adminStats").innerHTML = `
        <div class="stat-tile"><div class="num">${dash.totalEmployees}</div><div class="lbl">Total Staff</div></div>
        <div class="stat-tile"><div class="num">${dash.presentToday}</div><div class="lbl">Present Today</div></div>
        <div class="stat-tile"><div class="num">${dash.absentToday}</div><div class="lbl">Absent Today</div></div>
        <div class="stat-tile"><div class="num">${dash.leaveToday}</div><div class="lbl">On Leave</div></div>
        <div class="stat-tile"><div class="num">${dash.weekOffToday}</div><div class="lbl">Week Off</div></div>
        <div class="stat-tile"><div class="num">${dash.otHoursToday}h</div><div class="lbl">OT Today</div></div>
        <div class="stat-tile"><div class="num">${dash.pendingRequests}</div><div class="lbl">Pending Leaves</div></div>
        <div class="stat-tile"><div class="num">${dash.verifiedDocsCount}</div><div class="lbl">Verified Docs</div></div>
      `;
    }

    function getFilteredEmployeeDetails() {
      const q = (document.getElementById("detSearch").value || "").trim().toLowerCase();
      const rFilter = document.getElementById("detRoleFilter").value;
      const tFilter = document.getElementById("detTeamFilter").value;

      return (adminCache.employeeDetails || []).filter(d => {
        const matchQ = !q ||
          String(d.empId || "").toLowerCase().includes(q) ||
          String(d.empName || "").toLowerCase().includes(q) ||
          String(d.fatherName || "").toLowerCase().includes(q) ||
          String(d.panNumber || "").toLowerCase().includes(q);
        const matchR = !rFilter || d.role === rFilter;
        const matchT = !tFilter || d.team === tFilter;
        return matchQ && matchR && matchT;
      });
    }

    function renderEmpDetailsTable() {
      const list = getFilteredEmployeeDetails();
      const tbody = document.getElementById("empDetailsBody");
      if (!list.length) {
        tbody.innerHTML = `<tr><td colspan="11">No employee details found.</td></tr>`;
        return;
      }
      tbody.innerHTML = list.map(d => `
        <tr>
          <td>${d.empId}</td><td>${d.empName}</td><td>${d.fatherName}</td><td>${d.dob}</td>
          <td>${d.permanentAddress}</td><td>${d.presentAddress}</td><td>[Aadhaar Redacted]</td>
          <td>${d.panNumber}</td><td>${d.role}</td><td>${d.team}</td><td>${d.phone}</td>
        </tr>
      `).join("");
    }

    function renderAdminLeavesTable() {
      const leaves = adminCache.allLeaveRequests || [];
      const lBody = document.getElementById("adminLeaveBody");
      if (!leaves.length) {
        lBody.innerHTML = `<tr><td colspan="9">No leave requests.</td></tr>`;
        return;
      }
      lBody.innerHTML = leaves.map(r => `
        <tr>
          <td>${r.empId}</td><td>${r.empName}</td><td>${r.fromDate}</td><td>${r.toDate}</td>
          <td>${r.days}</td><td>${r.type}</td><td>${r.reason}</td>
          <td><span class="${statusBadgeClass(r.status)}">${r.status}</span></td>
          <td class="actions">
            <button class="success" onclick="handleDecision(${r.rowIndex}, 'Approved')">Approve</button>
            <button class="danger" onclick="handleDecision(${r.rowIndex}, 'Rejected')">Reject</button>
          </td>
        </tr>
      `).join("");
    }

    function getFilteredAttendanceList(searchVal, roleVal, dayVal, statusVal) {
      const q = (searchVal || "").trim().toLowerCase();
      const dayNum = dayVal ? Number(dayVal) : 0;
      const stFilter = (statusVal || "").trim().toUpperCase();

      return (adminCache.allEmployees || []).filter(e => {
        const matchQ = !q ||
          String(e.empId || "").toLowerCase().includes(q) ||
          String(e.empName || "").toLowerCase().includes(q);
        const matchR = !roleVal || e.role === roleVal;
        let matchDayStatus = true;
        if (dayNum >= 1 && dayNum <= 31 && stFilter) {
          const val = String((e.days && e.days[dayNum - 1]) || "").trim().toUpperCase();
          matchDayStatus = (val === stFilter);
        } else if (stFilter) {
          matchDayStatus = (e.days || []).some(v => String(v || "").trim().toUpperCase() === stFilter);
        }
        return matchQ && matchR && matchDayStatus;
      });
    }

    function renderAllAttendanceTable() {
      const q = document.getElementById("attSearch").value;
      const r = document.getElementById("attRoleFilter").value;
      const dSel = document.getElementById("attDaySelect").value;
      const stSel = document.getElementById("attDayStatusFilter").value;

      const list = getFilteredAttendanceList(q, r, dSel, stSel);
      const days = Array.from({ length: 31 }, (_, i) => i + 1);
      document.getElementById("allEmpHead").innerHTML =
        `<th>Emp ID</th><th>Name</th><th>Role</th>` +
        days.map(d => `<th>${d}</th>`).join("") +
        `<th>P</th><th>A</th><th>HD</th><th>WO</th><th>L</th><th>OT</th>`;

      document.getElementById("allEmpBody").innerHTML = list.map(e => {
        const dCells = days.map((_, idx) => {
          const st = (e.days && e.days[idx]) || "";
          const ot = (e.daysOt && e.daysOt[idx]) || 0;
          return `<td>${st}${ot > 0 ? `<br><small>${ot}h</small>` : ""}</td>`;
        }).join("");
        return `
          <tr>
            <td>${e.empId}</td><td>${e.empName}</td><td>${e.role}</td>${dCells}
            <td>${e.totalPresent}</td><td>${e.totalAbsent}</td><td>${e.totalHalfDay}</td>
            <td>${e.totalWeekOff}</td><td>${e.totalLeave}</td><td><b>${e.totalOt}h</b></td>
          </tr>
        `;
      }).join("");
    }

    function renderEmpDocsTable() {
      const docs = adminCache.employeeDocuments || [];
      const tbody = document.getElementById("empDocsBody");
      if (!docs.length) {
        tbody.innerHTML = `<tr><td colspan="8">No document records.</td></tr>`;
        return;
      }
      tbody.innerHTML = docs.map(dc => `
        <tr>
          <td>${dc.empId}</td><td>${dc.empName}</td>
          <td><span class="${statusBadgeClass(dc.aadhaarStatus)}">${dc.aadhaarStatus}</span></td>
          <td><span class="${statusBadgeClass(dc.panStatus)}">${dc.panStatus}</span></td>
          <td><span class="${statusBadgeClass(dc.photoStatus)}">${dc.photoStatus}</span></td>
          <td><span class="${statusBadgeClass(dc.agreementStatus)}">${dc.agreementStatus}</span></td>
          <td>${dc.docRef}</td><td>${dc.updatedAt}</td>
        </tr>
      `).join("");
    }

    async function handleDecision(rowIndex, decision) {
      if (!currentUser || !currentUser.isAdmin) return;
      clearMsg("adminLeaveMsg");
      try {
        const res = await callBackend({
          action: "updateLeaveDecision",
          adminId: currentUser.empId,
          adminName: currentUser.empName,
          adminRole: currentUser.role,
          rowIndex: rowIndex,
          decision: decision
        });
        if (!res || !res.ok) {
          showMsg("adminLeaveMsg", (res && res.message) || "Action failed.", true);
          return;
        }
        showMsg("adminLeaveMsg", res.message, false);
        adminCache.dashboard = res.dashboard;
        adminCache.allLeaveRequests = res.allLeaveRequests || [];
        adminCache.allEmployees = res.allEmployees || [];
        renderAdminDashboard();
        renderAdminLeavesTable();
        renderAllAttendanceTable();
      } catch (err) {
        showMsg("adminLeaveMsg", "Error: " + err.message, true);
      }
    }

    async function handleCreateEmployee() {
      if (!currentUser || !currentUser.isAdmin) return;
      clearMsg("createEmpMsg");
      const idInput = document.getElementById("newEmpId");
      if (!idInput.value.trim()) {
        setRandomEmpId();
      }

      const payload = {
        empId: idInput.value.trim(),
        empName: document.getElementById("newEmpName").value.trim(),
        password: document.getElementById("newEmpPass").value.trim(),
        fatherName: document.getElementById("newEmpFather").value.trim(),
        dob: document.getElementById("newEmpDob").value,
        phone: document.getElementById("newEmpPhone").value.trim(),
        permanentAddress: document.getElementById("newEmpPermAddr").value.trim(),
        presentAddress: document.getElementById("newEmpPresAddr").value.trim(),
        aadhaarNumber: document.getElementById("newEmpAadhaar").value.trim(),
        panNumber: document.getElementById("newEmpPan").value.trim(),
        role: document.getElementById("newEmpRole").value.trim(),
        team: document.getElementById("newEmpTeam").value.trim()
      };

      try {
        const res = await callBackend({
          action: "createEmployee",
          adminId: currentUser.empId,
          adminName: currentUser.empName,
          adminRole: currentUser.role,
          payload: payload
        });
        if (!res || !res.ok) {
          showMsg("createEmpMsg", (res && res.message) || "Failed.", true);
          return;
        }
        showMsg("createEmpMsg", res.message, false);
        adminCache.employeeDetails = res.employeeDetails || adminCache.employeeDetails;
        adminCache.employeeDocuments = res.employeeDocuments || adminCache.employeeDocuments;
        adminCache.allEmployees = res.allEmployees || adminCache.allEmployees;
        adminCache.dashboard = res.dashboard || adminCache.dashboard;
        populateRoleFilters();
        renderAdminDashboard();
        renderEmpDetailsTable();
        renderEmpDocsTable();
        document.getElementById("newEmpName").value = "";
        document.getElementById("newEmpPass").value = "";
        setRandomEmpId();
      } catch (err) {
        showMsg("createEmpMsg", "Error: " + err.message, true);
      }
    }

    async function handleUpdateDocs() {
      if (!currentUser || !currentUser.isAdmin) return;
      clearMsg("docMsg");
      const payload = {
        empId: document.getElementById("docEmpId").value.trim(),
        empName: document.getElementById("docEmpName").value.trim(),
        aadhaarStatus: document.getElementById("docAadhaar").value,
        panStatus: document.getElementById("docPan").value,
        photoStatus: document.getElementById("docPhoto").value,
        agreementStatus: document.getElementById("docAgree").value,
        docRef: document.getElementById("docRef").value.trim()
      };

      try {
        const res = await callBackend({
          action: "updateDocs",
          adminId: currentUser.empId,
          adminName: currentUser.empName,
          adminRole: currentUser.role,
          payload: payload
        });
        if (!res || !res.ok) {
          showMsg("docMsg", (res && res.message) || "Failed.", true);
          return;
        }
        showMsg("docMsg", res.message, false);
        adminCache.employeeDocuments = res.employeeDocuments || adminCache.employeeDocuments;
        renderEmpDocsTable();
      } catch (err) {
        showMsg("docMsg", "Error: " + err.message, true);
      }
    }

    function triggerCsvDownload(filename, rows) {
      const csvContent = rows.map(r =>
        r.map(val => `"${String(val === undefined || val === null ? "" : val).replace(/"/g, '""')}"`).join(",")
      ).join("\n");
      const blob = new Blob(["\uFEFF" + csvContent], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    function downloadFilteredDetailsExcel() {
      clearMsg("exportMsg");
      const q = (document.getElementById("expSearch").value || "").trim().toLowerCase();
      const rFilter = document.getElementById("expRole").value;
      const rowsData = (adminCache.employeeDetails || []).filter(d => {
        const matchQ = !q ||
          String(d.empId || "").toLowerCase().includes(q) ||
          String(d.empName || "").toLowerCase().includes(q);
        const matchR = !rFilter || d.role === rFilter;
        return matchQ && matchR;
      });

      const header = [
        "Emp ID", "Employee Name", "Father Name", "DOB", "Permanent Address",
        "Present Address", "Aadhaar Status", "PAN Card Number", "Role", "Team", "Phone"
      ];
      const matrix = [header].concat(rowsData.map(d => [
        d.empId, d.empName, d.fatherName, d.dob, d.permanentAddress,
        d.presentAddress, "[Aadhaar Redacted]", d.panNumber, d.role, d.team, d.phone
      ]));
      triggerCsvDownload("All_Employees_Details.csv", matrix);
      showMsg("exportMsg", `Exported ${rowsData.length} employee detail record(s).`, false);
    }

    function downloadFilteredAttendanceExcel() {
      clearMsg("exportMsg");
      const q = document.getElementById("expSearch").value;
      const rFilter = document.getElementById("expRole").value;
      const daySel = document.getElementById("expDay").value;
      const list = getFilteredAttendanceList(q, rFilter, daySel, "");

      const days = Array.from({ length: 31 }, (_, i) => `Day ${i + 1}`);
      const header = [
        "Emp ID", "Employee Name", "Role", "Team", ...days,
        "Total Present", "Total Absent", "Total Half Day", "Total OT (Hrs)", "Total Week Off", "Total Leave"
      ];
      const matrix = [header].concat(list.map(e => [
        e.empId, e.empName, e.role, e.team, ...(e.days || Array(31).fill("")),
        e.totalPresent, e.totalAbsent, e.totalHalfDay, e.totalOt, e.totalWeekOff, e.totalLeave
      ]));
      triggerCsvDownload("Day_Wise_And_Month_Attendance.csv", matrix);
      showMsg("exportMsg", `Exported ${list.length} attendance record(s).`, false);
    }
  </script>
</body>
</html>
