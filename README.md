
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101b30">
<title>DATA POCKET™ | Governance & Compliance</title>

<style>
:root {
  --bg:#0b1220;
  --panel:#111e32;
  --panel2:#172740;
  --border:#293c57;
  --text:#eef4ff;
  --muted:#9babc2;
  --blue:#3c91ff;
  --green:#27c78b;
  --yellow:#f4bc50;
  --red:#f16b76;
}

* { box-sizing:border-box; }

body {
  margin:0;
  background:var(--bg);
  color:var(--text);
  font-family:Inter,Segoe UI,Arial,sans-serif;
}

button,input,select,textarea { font:inherit; }

button { cursor:pointer; }

.app {
  display:flex;
  min-height:100vh;
}

/* SIDEBAR */

.sidebar {
  width:260px;
  background:#101b30;
  border-right:1px solid var(--border);
  padding:22px 14px;
  position:fixed;
  inset:0 auto 0 0;
  overflow-y:auto;
  z-index:10;
}

.brand {
  padding:10px 12px 25px;
  border-bottom:1px solid var(--border);
  margin-bottom:18px;
}

.brand h2 {
  font-size:20px;
  margin:0;
  letter-spacing:1px;
}

.brand span {
  color:var(--blue);
}

.brand small {
  display:block;
  margin-top:7px;
  color:var(--muted);
  font-size:11px;
  letter-spacing:2px;
}

.nav-label {
  color:#71839e;
  font-size:10px;
  font-weight:bold;
  letter-spacing:1.5px;
  padding:15px 12px 7px;
}

.nav-btn {
  display:flex;
  width:100%;
  padding:11px 12px;
  border:0;
  border-radius:8px;
  background:transparent;
  color:#b8c7dc;
  text-align:left;
  margin:3px 0;
  font-size:13px;
  gap:11px;
}

.nav-btn:hover,.nav-btn.active {
  background:#203653;
  color:white;
}

.nav-btn.active {
  border-left:3px solid var(--blue);
}

/* MAIN */

.main {
  margin-left:260px;
  width:calc(100% - 260px);
  min-width:0;
}

.topbar {
  min-height:70px;
  padding:15px 25px;
  border-bottom:1px solid var(--border);
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:15px;
  background:#0e192b;
}

.topbar h3 {
  margin:0;
  font-size:16px;
}

.topbar small {
  color:var(--muted);
}

.status {
  color:var(--green);
  font-size:12px;
}

.content {
  max-width:1500px;
  margin:auto;
  padding:28px;
}

.page { display:none; }
.page.active { display:block; }

h1 {
  font-size:27px;
  margin:0 0 8px;
}

.subtitle {
  color:var(--muted);
  margin:0 0 25px;
  line-height:1.6;
}

h2 { font-size:19px; }
h3 { font-size:15px; }

.grid {
  display:grid;
  grid-template-columns:repeat(4,minmax(0,1fr));
  gap:15px;
}

.grid.two {
  grid-template-columns:repeat(2,minmax(0,1fr));
}

.grid.three {
  grid-template-columns:repeat(3,minmax(0,1fr));
}

.card {
  background:var(--panel);
  border:1px solid var(--border);
  border-radius:12px;
  padding:19px;
  min-width:0;
  margin-bottom:16px;
}

.metric {
  font-size:27px;
  font-weight:700;
  margin:13px 0 5px;
}

.muted { color:var(--muted); }
.small { font-size:12px; }

.card-title {
  font-size:13px;
  color:var(--muted);
}

.section-title {
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
  margin:25px 0 14px;
}

.section-title h2 { margin:0; }

.tag {
  display:inline-block;
  padding:5px 9px;
  border-radius:20px;
  font-size:10px;
  background:#263b55;
  color:#c9ddf5;
}

.tag.green { background:#123d34;color:#61e4b1; }
.tag.yellow { background:#453719;color:#ffdb80; }
.tag.red { background:#48272f;color:#ff9da7; }
.tag.blue { background:#193b68;color:#9ac7ff; }

/* BUTTONS */

.btn {
  border:1px solid var(--border);
  background:#1d3049;
  color:white;
  padding:9px 14px;
  border-radius:7px;
  font-size:12px;
}

.btn:hover { background:#294767; }

.btn.primary {
  background:#176bce;
  border-color:#176bce;
}

.btn.danger {
  background:#552b36;
  border-color:#783d48;
}

.actions {
  display:flex;
  flex-wrap:wrap;
  gap:8px;
}

/* TABLES */

.table-wrap {
  overflow-x:auto;
  width:100%;
}

table {
  border-collapse:collapse;
  width:100%;
  font-size:12px;
  min-width:550px;
}

th,td {
  padding:13px 12px;
  text-align:left;
  border-bottom:1px solid var(--border);
}

th {
  color:#8fa4c0;
  font-weight:600;
  background:#14243a;
}

td { color:#dce6f5; }

/* FORMS */

.form-grid {
  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:13px;
}

.field {
  display:flex;
  flex-direction:column;
  gap:7px;
  margin-bottom:12px;
}

.field label {
  font-size:12px;
  color:#b6c6dc;
}

.field input,.field select,.field textarea {
  width:100%;
  padding:11px;
  color:white;
  background:#0c1728;
  border:1px solid var(--border);
  border-radius:7px;
  outline:none;
}

.field textarea {
  min-height:90px;
  resize:vertical;
}

.field input:focus,.field select:focus,
.field textarea:focus {
  border-color:var(--blue);
}

.field option {
  background:#111e32;
}

.checkbox {
  display:flex;
  gap:9px;
  align-items:center;
  color:var(--muted);
  font-size:12px;
  margin:12px 0;
}

/* ITEMS */

.item {
  padding:13px;
  background:#14243a;
  border:1px solid var(--border);
  border-radius:8px;
  margin:9px 0;
}

.item strong {
  display:block;
  font-size:13px;
  margin-bottom:6px;
}

.item p {
  color:var(--muted);
  font-size:12px;
  line-height:1.5;
  margin:0;
}

.progress {
  height:7px;
  border-radius:10px;
  background:#26364b;
  overflow:hidden;
  margin:12px 0;
}

.progress span {
  display:block;
  height:100%;
  background:var(--green);
}

/* LOGIN */

.login-overlay {
  position:fixed;
  inset:0;
  z-index:50;
  display:none;
  align-items:center;
  justify-content:center;
  background:rgba(3,8,17,.96);
  padding:20px;
}

.login-box {
  width:100%;
  max-width:390px;
  background:var(--panel);
  border:1px solid var(--border);
  padding:28px;
  border-radius:15px;
}

.login-box h2 { margin-top:0; }

.login-box input {
  width:100%;
  padding:12px;
  margin:7px 0 14px;
  border-radius:7px;
  border:1px solid var(--border);
  background:#0c1728;
  color:white;
}

/* FOOTER */

footer {
  padding:25px 0;
  color:#71839e;
  border-top:1px solid var(--border);
  font-size:11px;
  margin-top:35px;
  line-height:1.8;
}

.notice {
  border-left:3px solid var(--yellow);
  background:#302a1c;
  padding:13px;
  border-radius:5px;
  color:#e8d4a4;
  font-size:12px;
  line-height:1.6;
  margin:15px 0;
}

.mobile-menu { display:none; }

@media(max-width:1050px) {
  .grid { grid-template-columns:repeat(2,1fr); }
  .grid.three { grid-template-columns:repeat(2,1fr); }
}

@media(max-width:700px) {
  .sidebar {
    display:none;
    width:260px;
  }

  .sidebar.open { display:block; }

  .main {
    margin-left:0;
    width:100%;
  }

  .mobile-menu { display:inline-block; }

  .content { padding:18px; }

  .grid,.grid.two,.grid.three,
  .form-grid {
    grid-template-columns:1fr;
  }

  .topbar { padding:13px; }
  h1 { font-size:22px; }
}
</style>
</head>

<body>

<div class="app">

<!-- SIDEBAR -->

<aside class="sidebar" id="sidebar">

  <div class="brand">
    <h2>DATA <span>POCKET™</span></h2>
    <small>GOVERNANCE & COMPLIANCE</small>
  </div>

  <div class="nav-label">MAIN CONTROL</div>

  <button class="nav-btn active" data-page="dashboard">◈ Dashboard</button>
  <button class="nav-btn" data-page="login">♙ Secure Login</button>
  <button class="nav-btn" data-page="governance">▦ Governance Authority</button>

  <div class="nav-label">OPERATIONS</div>

  <button class="nav-btn" data-page="services">◉ Live Services</button>
  <button class="nav-btn" data-page="users">♧ User Management</button>
  <button class="nav-btn" data-page="infrastructure">▤ Infrastructure</button>
  <button class="nav-btn" data-page="api">⌘ API & AI Gateway</button>

  <div class="nav-label">ACCOUNTABILITY</div>

  <button class="nav-btn" data-page="finance">＄ Finance & Accounting</button>
  <button class="nav-btn" data-page="privacy">◇ Data Protection</button>
  <button class="nav-btn" data-page="security">⬡ Security Operations</button>
  <button class="nav-btn" data-page="audit">☷ Audit & Records</button>

  <div class="nav-label">GOVERNANCE</div>

  <button class="nav-btn" data-page="legal">⚖ Legal Compliance</button>
  <button class="nav-btn" data-page="policies">▣ Policies & Documents</button>
  <button class="nav-btn" data-page="support">✉ Customer Support</button>
  <button class="nav-btn" data-page="lifecycle">⟳ Service Lifecycle</button>

  <div class="nav-label">SYSTEM</div>

  <button class="nav-btn" onclick="window.print()">▧ Print Report</button>

</aside>

<!-- MAIN -->

<main class="main">

<header class="topbar">
  <div style="display:flex;align-items:center;gap:13px">
    <button class="btn mobile-menu" onclick="toggleMenu()">☰</button>
    <div>
      <h3 id="pageTitle">Governance Dashboard</h3>
      <small>DATA POCKET™ Live Service Administration</small>
    </div>
  </div>

  <div class="actions">
    <span class="status">● LOCAL DEMO</span>
    <button class="btn" onclick="showLogin()">Account</button>
  </div>
</header>

<div class="content">

<!-- DASHBOARD -->

<section class="page active" id="dashboard">

  <h1>Governance Command Center</h1>
  <p class="subtitle">
    Centralized administration, operational oversight,
    legal compliance and financial accountability.
  </p>

  <div class="notice">
    DEMONSTRATION MODE: This HTML interface does not connect to a
    production server, authenticate real users, verify legal compliance,
    or process real financial transactions.
  </div>

  <div class="grid">

    <div class="card">
      <div class="card-title">Governance Departments</div>
      <div class="metric">8</div>
      <span class="tag green">Defined</span>
    </div>

    <div class="card">
      <div class="card-title">Governance Modules</div>
      <div class="metric">16</div>
      <span class="tag blue">Available</span>
    </div>

    <div class="card">
      <div class="card-title">Compliance Records</div>
      <div class="metric" id="complianceCount">0</div>
      <span class="tag yellow">Demo records</span>
    </div>

    <div class="card">
      <div class="card-title">Audit Events</div>
      <div class="metric" id="auditCount">0</div>
      <span class="tag green">Local activity</span>
    </div>

  </div>

  <div class="section-title">
    <h2>Governance Overview</h2>
  </div>

  <div class="grid two">

    <div class="card">
      <h3>Platform Administration</h3>
      <div class="item">
        <strong>Executive Governance</strong>
        <p>Authority, oversight, management and responsibility.</p>
      </div>
      <div class="item">
        <strong>Legal & Compliance</strong>
        <p>Applicable laws, regulations and policy controls.</p>
      </div>
      <div class="item">
        <strong>Finance & Accounting</strong>
        <p>Revenue, expenses, invoices and financial records.</p>
      </div>
    </div>

    <div class="card">
      <h3>Operational Management</h3>
      <div class="item">
        <strong>Technical Operations</strong>
        <p>Server infrastructure and service continuity.</p>
      </div>
      <div class="item">
        <strong>Security Operations</strong>
        <p>Access controls and security incident management.</p>
      </div>
      <div class="item">
        <strong>Data Protection</strong>
        <p>Privacy, data access and retention management.</p>
      </div>
    </div>

  </div>

  <div class="section-title">
    <h2>Latest Activity</h2>
  </div>

  <div class="card">
    <div class="table-wrap">
      <table>
        <thead>
          <tr><th>Time</th><th>Activity</th><th>Module</th></tr>
        </thead>
        <tbody id="dashboardActivity">
          <tr><td colspan="3">No activity recorded yet.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

</section>

<!-- LOGIN -->

<section class="page" id="login">

  <h1>Secure Login Management</h1>
  <p class="subtitle">Identity, authentication and account access governance.</p>

  <div class="grid two">

    <div class="card">
      <h2>Authentication Requirements</h2>

      <div class="item"><strong>Multi-Factor Authentication</strong>
        <p>Require an additional authentication factor for protected accounts.</p>
      </div>

      <div class="item"><strong>Passkey Support</strong>
        <p>Support phishing-resistant authentication where implemented.</p>
      </div>

      <div class="item"><strong>Session Management</strong>
        <p>Session expiry, revocation and device management.</p>
      </div>

      <div class="item"><strong>Account Recovery</strong>
        <p>Controlled account recovery and identity verification.</p>
      </div>
    </div>

    <div class="card">
      <h2>Login Interface Preview</h2>

      <div class="field">
        <label>Email Address</label>
        <input type="email" id="loginEmail" placeholder="administrator@example.com">
      </div>

      <div class="field">
        <label>Password</label>
        <input type="password" id="loginPassword" placeholder="Password">
      </div>

      <label class="checkbox">
        <input type="checkbox"> Remember this device
      </label>

      <button class="btn primary" onclick="demoLogin()">Sign In Preview</button>

      <p class="muted small" id="loginMessage">
        Demo interface only. No real authentication is performed.
      </p>
    </div>

  </div>

  <div class="notice">
    Production authentication must be implemented on a trusted backend.
    Never store real passwords or authentication secrets in browser
    JavaScript or localStorage.
  </div>

</section>

<!-- GOVERNANCE -->

<section class="page" id="governance">

  <h1>Governance Authority</h1>
  <p class="subtitle">Organizational authority and accountability framework.</p>

  <div class="card">
    <h2>Governance Hierarchy</h2>

    <div class="item">
      <strong>1. Executive Administration</strong>
      <p>Strategic direction, management decisions and organizational oversight.</p>
    </div>

    <div class="item">
      <strong>2. Legal & Compliance Department</strong>
      <p>Regulatory monitoring, contractual governance and legal coordination.</p>
    </div>

    <div class="item">
      <strong>3. Finance & Accounting Department</strong>
      <p>Financial controls, reporting, payment records and accounting.</p>
    </div>

    <div class="item">
      <strong>4. Data Protection Department</strong>
      <p>Privacy governance, data rights and information handling.</p>
    </div>

    <div class="item">
      <strong>5. Security Operations Department</strong>
      <p>Information security, incident management and access controls.</p>
    </div>

    <div class="item">
      <strong>6. Technical Operations Department</strong>
      <p>Live server, APIs, databases and infrastructure management.</p>
    </div>

    <div class="item">
      <strong>7. Customer Services Department</strong>
      <p>Customer assistance, complaints and dispute management.</p>
    </div>

    <div class="item">
      <strong>8. Internal Audit Department</strong>
      <p>Independent review of controls, records and operational accountability.</p>
    </div>
  </div>

  <div class="card">
    <h2>Authority and Approval Rules</h2>
    <p class="muted small">
      Every department must have a defined owner, written responsibilities,
      delegated authority and an escalation procedure.
    </p>

    <div class="table-wrap">
      <table>
        <thead>
          <tr><th>Action</th><th>Responsible Authority</th><th>Control</th></tr>
        </thead>
        <tbody>
          <tr><td>Platform policy approval</td><td>Executive Administration</td><td>Documented approval</td></tr>
          <tr><td>Legal review</td><td>Legal & Compliance</td><td>Legal assessment</td></tr>
          <tr><td>Financial approval</td><td>Authorized Finance Officer</td><td>Segregation of duties</td></tr>
          <tr><td>Data access approval</td><td>Authorized Data Owner</td><td>Least privilege</td></tr>
          <tr><td>Security response</td><td>Security Operations</td><td>Incident procedure</td></tr>
          <tr><td>Audit verification</td><td>Internal Audit</td><td>Independent review</td></tr>
        </tbody>
      </table>
    </div>
  </div>

</section>

<!-- SERVICES -->

<section class="page" id="services">

  <h1>Live Service Management</h1>
  <p class="subtitle">Service delivery, availability and operational controls.</p>

  <div class="grid three">

    <div class="card">
      <h3>Authentication Service</h3>
      <span class="tag blue">Defined</span>
      <p class="muted small">Account identity and secure access.</p>
    </div>

    <div class="card">
      <h3>API Gateway</h3>
      <span class="tag blue">Defined</span>
      <p class="muted small">Authenticated application communication.</p>
    </div>

    <div class="card">
      <h3>AI Services</h3>
      <span class="tag blue">Defined</span>
      <p class="muted small">Controlled AI service access.</p>
    </div>

    <div class="card">
      <h3>Synchronization</h3>
      <span class="tag blue">Defined</span>
      <p class="muted small">Data exchange and synchronization.</p>
    </div>

    <div class="card">
      <h3>Database Services</h3>
      <span class="tag blue">Defined</span>
      <p class="muted small">Managed data processing.</p>
    </div>

    <div class="card">
      <h3>Backup & Recovery</h3>
      <span class="tag blue">Defined</span>
      <p class="muted small">Recovery and continuity controls.</p>
    </div>

  </div>

  <div class="card">
    <h2>Service Governance Requirements</h2>
    <ul class="muted small" style="line-height:2">
      <li>Service ownership and responsibility.</li>
      <li>Defined service availability targets.</li>
      <li>Service monitoring and reporting.</li>
      <li>Maintenance scheduling and notification.</li>
      <li>Incident escalation and resolution.</li>
      <li>Service termination and customer notification.</li>
    </ul>
  </div>

</section>

<!-- USERS -->

<section class="page" id="users">

  <h1>User Management</h1>
  <p class="subtitle">Account administration and role-based access governance.</p>

  <div class="card">
    <h2>Account Registration Record</h2>

    <form id="userForm">
      <div class="form-grid">

        <div class="field">
          <label>Full Name</label>
          <input required id="userName">
        </div>

        <div class="field">
          <label>Email</label>
          <input type="email" required id="userEmail">
        </div>

        <div class="field">
          <label>Assigned Role</label>
          <select id="userRole">
            <option>Administrator</option>
            <option>Compliance Officer</option>
            <option>Finance Officer</option>
            <option>Security Officer</option>
            <option>Developer</option>
            <option>Customer</option>
          </select>
        </div>

        <div class="field">
          <label>Account Status</label>
          <select id="userStatus">
            <option>Pending Verification</option>
            <option>Active</option>
            <option>Suspended</option>
          </select>
        </div>

      </div>

      <button class="btn primary">Add Demo Record</button>
    </form>
  </div>

  <div class="card">
    <h2>Registered Accounts</h2>
    <div class="table-wrap">
      <table>
        <thead>
          <tr><th>Name</th><th>Email</th><th>Role</th><th>Status</th></tr>
        </thead>
        <tbody id="userTable">
          <tr><td colspan="4">No accounts registered.</td></tr>
        </tbody>
      </table>
    </div>
  </div>

</section>

<!-- INFRASTRUCTURE -->

<section class="page" id="infrastructure">

  <h1>Infrastructure Management</h1>
  <p class="subtitle">Live server, network and deployment governance.</p>

  <div class="grid two">
    <div class="card">
      <h2>Deployment Environments</h2>
      <div class="item"><strong>Development</strong><p>Development and testing infrastructure.</p></div>
      <div class="item"><strong>Staging</strong><p>Pre-production verification environment.</p>