# My-site-html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Online Service Complaint Portal | OSCP</title>
<style>
:root{--navy:#102a43;--blue:#1769aa;--light:#f2f6fb;--ink:#203040;--muted:#627487;--line:#dbe4ee;--green:#18845b;--orange:#bd6b12}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--light);color:var(--ink)}
header{background:linear-gradient(120deg,#102a43,#1769aa);color:white;padding:28px 6%;display:flex;align-items:center;justify-content:space-between;gap:20px;flex-wrap:wrap}
.brand h1{margin:0;font-size:clamp(23px,3vw,34px);letter-spacing:.4px}.brand p{margin:7px 0 0;color:#d9e8f5}
.pill{border:1px solid #9ec5e5;border-radius:30px;padding:8px 14px;font-size:13px}
nav{background:white;padding:0 6%;display:flex;gap:8px;overflow-x:auto;border-bottom:1px solid var(--line)}
nav button{border:0;background:white;padding:16px 14px;font-weight:700;color:var(--muted);cursor:pointer;border-bottom:3px solid transparent;white-space:nowrap}
nav button.active,nav button:hover{color:var(--blue);border-color:var(--blue)}
main{max-width:1120px;margin:28px auto;padding:0 18px}
.intro{background:white;border:1px solid var(--line);border-radius:14px;padding:22px;margin-bottom:20px}
.intro h2{margin:0 0 8px;color:var(--navy)}.intro p{margin:0;color:var(--muted);line-height:1.55}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin:18px 0}
.stat{background:white;border:1px solid var(--line);border-radius:12px;padding:17px}.stat span{display:block;color:var(--muted);font-size:13px}.stat strong{display:block;font-size:28px;margin-top:7px;color:var(--navy)}
.panel{display:none;background:white;border:1px solid var(--line);border-radius:14px;padding:24px;margin-bottom:18px;box-shadow:0 5px 18px #102a430a}
.panel.active{display:block}.panel h2{margin:0 0 18px;color:var(--navy)}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:15px}
label{display:block;font-size:13px;font-weight:700;margin-bottom:7px;color:#34495e}
input,select,textarea{width:100%;border:1px solid #cbd7e2;border-radius:8px;padding:12px;font:inherit;background:white;color:var(--ink)}
textarea{min-height:110px;resize:vertical}.full{grid-column:1/-1}
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:17px}
.btn{border:0;border-radius:8px;padding:11px 16px;background:var(--blue);color:white;font-weight:700;cursor:pointer}.btn:hover{filter:brightness(.94)}.btn.secondary{background:#e8eef5;color:var(--navy)}.btn.green{background:var(--green)}
.notice{padding:12px 14px;border-radius:8px;background:#eaf5ff;color:#174c75;margin-top:15px;line-height:1.45}
.result{margin-top:16px;border:1px solid var(--line);border-radius:10px;padding:16px;background:#fbfdff;line-height:1.7}
.status{display:inline-block;border-radius:20px;padding:4px 10px;font-size:12px;font-weight:700;background:#edf1f5;color:#425466}
.status.REGISTERED{background:#fff1d9;color:#8a5100}.status.IN_PROGRESS{background:#e5f1ff;color:#145b9a}.status.RESOLVED{background:#e3f5ec;color:#12633f}
.table-wrap{overflow-x:auto}table{border-collapse:collapse;width:100%;min-width:650px}th,td{text-align:left;padding:12px;border-bottom:1px solid var(--line);font-size:14px}th{background:#f2f6fa;color:var(--navy)}
.empty{padding:25px;text-align:center;color:var(--muted)}
footer{text-align:center;color:var(--muted);font-size:13px;padding:28px}
@media(max-width:700px){.stats{grid-template-columns:1fr 1fr}.form-grid{grid-template-columns:1fr}.full{grid-column:auto}header{align-items:flex-start}}
</style>
</head>
<body>
<header>
  <div class="brand">
    <h1>Online Service Complaint Portal</h1>
    <p>OSCP · Register • Track • Resolve</p>
  </div>
  <div class="pill">Customer Support Portal</div>
</header>
<nav aria-label="Main navigation">
  <button class="active" data-tab="home">Dashboard</button>
  <button data-tab="register">Register Complaint</button>
  <button data-tab="track">Track Complaint</button>
  <button data-tab="admin">Admin Panel</button>
  <button data-tab="report">Summary Report</button>
</nav>
<main>
  <section class="intro">
    <h2>Welcome to OSCP</h2>
    <p>Submit a service complaint, keep its reference ID, and check the latest status. Administrators can review complaints and move them through the permitted stages.</p>
  </section>
  <section class="stats" aria-label="Complaint summary">
    <div class="stat"><span>Total complaints</span><strong id="totalCount">0</strong></div>
    <div class="stat"><span>Registered</span><strong id="registeredCount">0</strong></div>
    <div class="stat"><span>In progress</span><strong id="progressCount">0</strong></div>
    <div class="stat"><span>Resolved</span><strong id="resolvedCount">0</strong></div>
  </section>

  <section id="home" class="panel active">
    <h2>Recent Complaints</h2>
    <div id="recentList" class="table-wrap"></div>
    <div class="notice">Please save your complaint ID after registration. You will need it to track your complaint.</div>
  </section>

  <section id="register" class="panel">
    <h2>Register a New Complaint</h2>
    <form id="complaintForm">
      <div class="form-grid">
        <div><label for="userName">User name</label><input id="userName" required maxlength="70" placeholder="Enter your full name"></div>
        <div><label for="serviceType">Service type</label>
          <select id="serviceType" required><option value="">Select a service</option><option>Internet</option><option>Electricity</option><option>Water Supply</option><option>Banking</option><option>Institutional Service</option><option>Other</option></select>
        </div>
        <div class="full"><label for="description">Complaint description</label><textarea id="description" required maxlength="500" placeholder="Describe the issue clearly"></textarea></div>
      </div>
      <div class="actions"><button class="btn" type="submit">Submit Complaint</button><button class="btn secondary" type="reset">Clear</button></div>
    </form>
    <div id="registrationMessage" aria-live="polite"></div>
  </section>

  <section id="track" class="panel">
    <h2>Track Your Complaint</h2>
    <form id="trackForm">
      <div class="form-grid">
        <div><label for="trackId">Complaint ID</label><input id="trackId" type="number" min="1001" required placeholder="Example: 1001"></div>
        <div style="align-self:end"><button class="btn" type="submit">Find Complaint</button></div>
      </div>
    </form>
    <div id="trackResult" aria-live="polite"></div>
  </section>

  <section id="admin" class="panel">
    <h2>Administrator – Complaint Processing</h2>
    <p style="color:var(--muted)">Select a complaint and update it only to the next valid status.</p>
    <div id="adminList" class="table-wrap"></div>
    <div id="adminMessage" aria-live="polite"></div>
  </section>

  <section id="report" class="panel">
    <h2>Summary Report</h2>
    <div id="reportContent"></div>
    <div class="actions"><button class="btn secondary" onclick="window.print()">Print Report</button></div>
  </section>
</main>
<footer>OSCP · Academic Demonstration Project · Object Oriented Programming with Java (1BCS302)</footer>
<script>
const STORAGE_KEY = "oscp_demo_complaints_v1";
let complaints = [];
let nextId = 1001;

function loadData(){
  try { complaints = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]"); }
  catch(e){ complaints = []; }
  nextId = complaints.reduce((m,c)=>Math.max(m, Number(c.id)||1000),1000)+1;
}
function saveData(){ localStorage.setItem(STORAGE_KEY, JSON.stringify(complaints)); renderAll(); }
function escapeHTML(value){
  return String(value).replace(/[&<>"']/g, ch => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[ch]));
}
function statusTag(status){ return `<span class="status ${status}">${status.replace("_"," ")}</span>`; }
function counts(){
  return {
    total:complaints.length,
    registered:complaints.filter(c=>c.status==="REGISTERED").length,
    progress:complaints.filter(c=>c.status==="IN_PROGRESS").length,
    resolved:complaints.filter(c=>c.status==="RESOLVED").length
  };
}
function tableHTML(items, admin=false){
  if(!items.length) return '<div class="empty">No complaints available.</div>';
  return `<table><thead><tr><th>ID</th><th>User</th><th>Service</th><th>Date</th><th>Status</th>${admin?'<th>Action</th>':''}</tr></thead><tbody>`+
    items.map(c=>`<tr><td>${c.id}</td><td>${escapeHTML(c.name)}</td><td>${escapeHTML(c.service)}</td><td>${escapeHTML(c.date)}</td><td>${statusTag(c.status)}</td>`+
    (admin?`<td>${c.status==="REGISTERED"?`<button class="btn" onclick="updateStatus(${c.id},'IN_PROGRESS')">Start processing</button>`:c.status==="IN_PROGRESS"?`<button class="btn green" onclick="updateStatus(${c.id},'RESOLVED')">Mark resolved</button>`:'—'}</td>`:'')+
    `</tr>`).join("")+'</tbody></table>';
}
function renderAll(){
  const c=counts();
  document.getElementById("totalCount").textContent=c.total;
  document.getElementById("registeredCount").textContent=c.registered;
  document.getElementById("progressCount").textContent=c.progress;
  document.getElementById("resolvedCount").textContent=c.resolved;
  const recent=[...complaints].sort((a,b)=>b.id-a.id).slice(0,8);
  document.getElementById("recentList").innerHTML=tableHTML(recent);
  document.getElementById("adminList").innerHTML=tableHTML([...complaints].sort((a,b)=>a.id-b.id),true);
  document.getElementById("reportContent").innerHTML=`<div class="stats">
    <div class="stat"><span>Total complaints</span><strong>${c.total}</strong></div>
    <div class="stat"><span>Registered</span><strong>${c.registered}</strong></div>
    <div class="stat"><span>In progress</span><strong>${c.progress}</strong></div>
    <div class="stat"><span>Resolved</span><strong>${c.resolved}</strong></div></div>
    <p>Pending complaints (registered or in progress): <b>${c.registered+c.progress}</b></p>
    <p>Resolved complaints: <b>${c.resolved}</b></p>`;
}
document.querySelectorAll("nav button").forEach(button=>{
  button.addEventListener("click",()=>{
    document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
    document.querySelectorAll(".panel").forEach(p=>p.classList.remove("active"));
    button.classList.add("active");
    document.getElementById(button.dataset.tab).classList.add("active");
    renderAll();
  });
});
document.getElementById("complaintForm").addEventListener("submit",e=>{
  e.preventDefault();
  const name=document.getElementById("userName").value.trim();
  const service=document.getElementById("serviceType").value;
  const description=document.getElementById("description").value.trim();
  if(!name||!service||!description) return;
  const item={id:nextId++,name,service,description,date:new Date().toLocaleDateString("en-IN"),status:"REGISTERED"};
  complaints.push(item); saveData();
  document.getElementById("registrationMessage").innerHTML=`<div class="notice"><b>Complaint registered successfully!</b><br>Your Complaint ID is <strong>${item.id}</strong>. Save this ID to track your complaint.</div>`;
  e.target.reset();
});
document.getElementById("trackForm").addEventListener("submit",e=>{
  e.preventDefault();
  const id=Number(document.getElementById("trackId").value);
  const c=complaints.find(item=>item.id===id);
  const result=document.getElementById("trackResult");
  if(!c){result.innerHTML='<div class="notice">Complaint ID not found. Please check the ID and try again.</div>';return;}
  result.innerHTML=`<div class="result"><b>Complaint ID:</b> ${c.id}<br><b>User name:</b> ${escapeHTML(c.name)}<br><b>Service type:</b> ${escapeHTML(c.service)}<br><b>Description:</b> ${escapeHTML(c.description)}<br><b>Date:</b> ${escapeHTML(c.date)}<br><b>Status:</b> ${statusTag(c.status)}</div>`;
});
function updateStatus(id,next){
  const c=complaints.find(item=>item.id===id);
  if(!c) return;
  const valid=(c.status==="REGISTERED"&&next==="IN_PROGRESS")||(c.status==="IN_PROGRESS"&&next==="RESOLVED");
  const message=document.getElementById("adminMessage");
  if(!valid){message.innerHTML='<div class="notice">Invalid status transition.</div>';return;}
  c.status=next; saveData();
  message.innerHTML=`<div class="notice">Complaint ${id} updated to ${next.replace("_"," ")}.</div>`;
}
loadData(); renderAll();
</script>
</body>
</html>
