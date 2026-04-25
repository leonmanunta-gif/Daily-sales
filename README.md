# Daily-sales
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: var(--font-sans); font-size: 14px; color: var(--color-text-primary); }
.screen { display: none; padding: 1rem 0; }
.screen.active { display: block; }
.card { background: var(--color-background-primary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg); padding: 1rem 1.25rem; margin-bottom: 12px; }
.badge { font-size: 11px; padding: 3px 8px; border-radius: var(--border-radius-md); font-weight: 500; }
.badge-admin { background: #EEEDFE; color: #3C3489; }
.badge-worker { background: #E1F5EE; color: #085041; }
.badge-low { background: #FAEEDA; color: #633806; }
.badge-ok { background: #EAF3DE; color: #27500A; }
.badge-archived { background: var(--color-background-secondary); color: var(--color-text-secondary); }
.badge-hidden { background: #FAEEDA; color: #633806; }
.btn { padding: 7px 16px; border-radius: var(--border-radius-md); border: 0.5px solid var(--color-border-secondary); background: var(--color-background-primary); color: var(--color-text-primary); cursor: pointer; font-size: 13px; font-family: var(--font-sans); }
.btn:hover { background: var(--color-background-secondary); }
.btn-primary { background: #534AB7; color: #fff; border-color: #534AB7; }
.btn-primary:hover { background: #3C3489; }
.btn-danger { background: transparent; color: #993C1D; border-color: #F0997B; }
.btn-danger:hover { background: #FAECE7; }
.btn-restore { background: transparent; color: #0F6E56; border-color: #5DCAA5; }
.btn-restore:hover { background: #E1F5EE; }
.btn-sm { padding: 4px 10px; font-size: 12px; }
.top-bar { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1.5rem; padding-bottom: 12px; border-bottom: 0.5px solid var(--color-border-tertiary); }
.tab-bar { display: flex; gap: 4px; margin-bottom: 1.5rem; flex-wrap: wrap; }
.tab { padding: 6px 14px; border-radius: var(--border-radius-md); cursor: pointer; font-size: 13px; color: var(--color-text-secondary); border: 0.5px solid transparent; }
.tab.active { border-color: var(--color-border-secondary); color: var(--color-text-primary); background: var(--color-background-primary); font-weight: 500; }
.metric-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 10px; margin-bottom: 1.5rem; }
.metric { background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 12px 14px; }
.metric-label { font-size: 12px; color: var(--color-text-secondary); margin-bottom: 4px; }
.metric-value { font-size: 22px; font-weight: 500; }
table { width: 100%; border-collapse: collapse; font-size: 13px; table-layout: fixed; }
th { text-align: left; padding: 6px 8px; font-weight: 500; color: var(--color-text-secondary); border-bottom: 0.5px solid var(--color-border-tertiary); font-size: 12px; }
td { padding: 8px 8px; border-bottom: 0.5px solid var(--color-border-tertiary); word-break: break-word; vertical-align: middle; }
tr:last-child td { border-bottom: none; }
tr.archived-row { opacity: 0.45; }
tr.hidden-today-row td:not(:last-child) { opacity: 0.5; }
select, input[type=text], input[type=number], input[type=password] { width: 100%; padding: 7px 10px; border: 0.5px solid var(--color-border-secondary); border-radius: var(--border-radius-md); font-size: 13px; font-family: var(--font-sans); background: var(--color-background-primary); color: var(--color-text-primary); }
.field { margin-bottom: 12px; }
.field label { display: block; font-size: 12px; color: var(--color-text-secondary); margin-bottom: 4px; }
.row { display: flex; gap: 10px; align-items: flex-end; flex-wrap: wrap; }
.row .field { flex: 1; margin-bottom: 0; min-width: 80px; }
.section-title { font-size: 12px; font-weight: 500; color: var(--color-text-secondary); margin-bottom: 10px; text-transform: uppercase; letter-spacing: 0.05em; }
.alert { padding: 10px 14px; border-radius: var(--border-radius-md); font-size: 13px; margin-bottom: 12px; }
.alert-success { background: #EAF3DE; color: #27500A; }
.alert-error { background: #FCEBEB; color: #791F1F; }
.alert-info { background: #E6F1FB; color: #0C447C; }
.cat-pill { display: inline-block; font-size: 11px; padding: 2px 7px; border-radius: 20px; background: var(--color-background-secondary); color: var(--color-text-secondary); }
.revenue-bar-wrap { background: var(--color-background-secondary); border-radius: 4px; height: 8px; width: 100%; margin-top: 4px; }
.revenue-bar { background: #534AB7; border-radius: 4px; height: 8px; }
.toggle { position: relative; display: inline-block; width: 36px; height: 20px; flex-shrink: 0; }
.toggle input { opacity: 0; width: 0; height: 0; }
.toggle-slider { position: absolute; inset: 0; background: var(--color-background-secondary); border: 0.5px solid var(--color-border-secondary); border-radius: 20px; cursor: pointer; transition: background 0.2s; }
.toggle-slider:before { content: ''; position: absolute; width: 14px; height: 14px; left: 2px; top: 2px; background: var(--color-text-secondary); border-radius: 50%; transition: transform 0.2s, background 0.2s; }
.toggle input:checked + .toggle-slider { background: #534AB7; border-color: #534AB7; }
.toggle input:checked + .toggle-slider:before { transform: translateX(16px); background: #fff; }
</style>

<div id="login-screen" class="screen active">
  <div style="max-width:340px;margin:2rem auto;">
    <div style="text-align:center;margin-bottom:2rem;">
      <div style="font-size:22px;font-weight:500;margin-bottom:4px;">StockTrack</div>
      <div style="font-size:13px;color:var(--color-text-secondary);">Sign in to your account</div>
    </div>
    <div class="card">
      <div class="field"><label>Username</label><input type="text" id="login-user" value="admin1" /></div>
      <div class="field"><label>Password</label>
        <div style="position:relative;">
          <input type="password" id="login-pass" placeholder="Password" style="padding-right:52px;" />
          <button id="pass-vis-btn" onclick="togglePassVis()" style="position:absolute;right:8px;top:50%;transform:translateY(-50%);background:none;border:none;cursor:pointer;font-size:11px;color:var(--color-text-secondary);padding:2px 4px;font-family:var(--font-sans);">Show</button>
        </div>
      </div>
      <div id="login-error" style="display:none;" class="alert alert-error">Invalid credentials</div>
      <div style="margin-bottom:12px;">
        <div class="section-title" style="margin-bottom:8px;">Quick demo</div>
        <div style="display:flex;flex-wrap:wrap;gap:6px;">
          <button class="btn btn-sm" onclick="quickLogin('admin1')">Admin 1</button>
          <button class="btn btn-sm" onclick="quickLogin('admin2')">Admin 2</button>
          <button class="btn btn-sm" onclick="quickLogin('worker1')">Worker 1</button>
          <button class="btn btn-sm" onclick="quickLogin('worker2')">Worker 2</button>
        </div>
      </div>
      <button class="btn btn-primary" style="width:100%;" onclick="doLogin()">Sign in</button>
    </div>
  </div>
</div>

<div id="worker-screen" class="screen">
  <div class="top-bar">
    <div><span style="font-weight:500;" id="worker-name"></span><span class="badge badge-worker" style="margin-left:8px;">Worker</span></div>
    <button class="btn btn-sm" onclick="logout()">Sign out</button>
  </div>
  <div class="tab-bar">
    <div class="tab active" onclick="workerTab(this,'w-stock')">Stock</div>
    <div class="tab" onclick="workerTab(this,'w-sale')">Log a sale</div>
    <div class="tab" onclick="workerTab(this,'w-history')">My history</div>
  </div>
  <div id="w-stock" class="worker-panel">
    <div class="field"><input type="text" id="w-search" placeholder="Search products..." oninput="renderWorkerStock()" /></div>
    <div class="field"><select id="w-cat-filter" onchange="renderWorkerStock()"><option value="">All categories</option></select></div>
    <div id="worker-stock-list"></div>
  </div>
  <div id="w-sale" class="worker-panel" style="display:none;">
    <div class="card">
      <div class="section-title">Record a sale</div>
      <div class="field"><label>Category</label><select id="sale-cat" onchange="filterSaleProducts()"><option value="">All categories</option></select></div>
      <div class="field"><label>Product</label><select id="sale-product" onchange="updateSaleHint()"></select></div>
      <div class="field"><label>Quantity sold</label><input type="number" id="sale-qty" value="1" min="1" oninput="updateSaleHint()" /></div>
      <div id="sale-hint" style="font-size:13px;color:var(--color-text-secondary);margin-bottom:12px;line-height:1.6;"></div>
      <div id="sale-alert" style="display:none;" class="alert"></div>
      <button class="btn btn-primary" onclick="logSale()">Confirm sale</button>
    </div>
  </div>
  <div id="w-history" class="worker-panel" style="display:none;">
    <div class="section-title">My recent sales</div>
    <div class="card" style="padding:0;overflow:hidden;">
      <table>
        <colgroup><col style="width:25%"><col style="width:35%"><col style="width:15%"><col style="width:25%"></colgroup>
        <thead><tr><th>Time</th><th>Product</th><th>Qty</th><th>Revenue</th></tr></thead>
        <tbody id="worker-history-body"></tbody>
      </table>
    </div>
    <div style="margin-top:10px;font-size:13px;color:var(--color-text-secondary);">My total: <span id="worker-total" style="font-weight:500;color:var(--color-text-primary);">€0.00</span></div>
  </div>
</div>

<div id="admin-screen" class="screen">
  <div class="top-bar">
    <div><span style="font-weight:500;" id="admin-name"></span><span class="badge badge-admin" style="margin-left:8px;">Admin</span></div>
    <button class="btn btn-sm" onclick="logout()">Sign out</button>
  </div>
  <div class="tab-bar">
    <div class="tab active" onclick="adminTab(this,'a-dash')">Dashboard</div>
    <div class="tab" onclick="adminTab(this,'a-products')">Products</div>
    <div class="tab" onclick="adminTab(this,'a-revenue')">Revenue</div>
    <div class="tab" onclick="adminTab(this,'a-log')">Audit log</div>
    <div class="tab" onclick="adminTab(this,'a-users')">Users</div>
  </div>

  <div id="a-dash" class="admin-panel">
    <div class="metric-grid" id="admin-metrics"></div>
    <div class="section-title">Low stock alerts</div>
    <div id="low-stock-list"></div>
    <div class="section-title" style="margin-top:1rem;">Recent activity</div>
    <div class="card" style="padding:0;overflow:hidden;">
      <table>
        <colgroup><col style="width:18%"><col style="width:18%"><col style="width:18%"><col style="width:28%"><col style="width:9%"><col style="width:9%"></colgroup>
        <thead><tr><th>Time</th><th>User</th><th>Action</th><th>Product</th><th>Qty</th><th>Rev.</th></tr></thead>
        <tbody id="recent-log"></tbody>
      </table>
    </div>
  </div>

  <div id="a-products" class="admin-panel" style="display:none;">
    <div class="card">
      <div class="section-title">Add product</div>
      <div class="row">
        <div class="field" style="min-width:120px;"><label>Name</label><input type="text" id="new-name" placeholder="Product name" /></div>
        <div class="field" style="min-width:90px;"><label>Category</label><input type="text" id="new-cat" placeholder="e.g. Drinks" /></div>
        <div class="field" style="max-width:80px;"><label>Price (€)</label><input type="number" id="new-price" value="1.00" min="0" step="0.01" /></div>
        <div class="field" style="max-width:70px;"><label>Stock</label><input type="number" id="new-stock" value="50" min="0" /></div>
        <div class="field" style="max-width:70px;"><label>Alert at</label><input type="number" id="new-alert" value="10" min="0" /></div>
        <div><button class="btn btn-primary" onclick="addProduct()">Add</button></div>
      </div>
      <div id="add-product-alert" style="display:none;margin-top:10px;" class="alert"></div>
    </div>

```
<div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;flex-wrap:wrap;gap:8px;">
  <div class="section-title" style="margin-bottom:0;">Product list</div>
  <div style="display:flex;gap:12px;align-items:center;">
    <label style="font-size:12px;color:var(--color-text-secondary);display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="show-hidden" onchange="renderProductTable()" /> Show hidden today</label>
    <label style="font-size:12px;color:var(--color-text-secondary);display:flex;align-items:center;gap:6px;cursor:pointer;"><input type="checkbox" id="show-archived" onchange="renderProductTable()" /> Show archived</label>
  </div>
</div>
<div class="alert alert-info" style="font-size:12px;">Products hidden today are invisible to workers and reset to visible automatically tomorrow.</div>
<div style="position:relative;">
  <div id="confirm-modal" style="display:none;position:absolute;inset:0;background:rgba(0,0,0,0.3);z-index:10;border-radius:var(--border-radius-lg);align-items:center;justify-content:center;">
    <div style="background:var(--color-background-primary);border:0.5px solid var(--color-border-primary);border-radius:var(--border-radius-lg);padding:1.25rem;max-width:280px;width:90%;">
      <div style="font-weight:500;margin-bottom:6px;">Archive product?</div>
      <div id="confirm-text" style="font-size:13px;color:var(--color-text-secondary);margin-bottom:1rem;"></div>
      <div style="display:flex;gap:8px;">
        <button class="btn btn-danger" style="flex:1;" onclick="confirmArchive()">Archive</button>
        <button class="btn" style="flex:1;" onclick="closeConfirm()">Cancel</button>
      </div>
    </div>
  </div>
  <div class="card" style="padding:0;overflow:hidden;">
    <table>
      <colgroup><col style="width:20%"><col style="width:12%"><col style="width:10%"><col style="width:8%"><col style="width:8%"><col style="width:18%"><col style="width:12%"><col style="width:12%"></colgroup>
      <thead><tr><th>Name</th><th>Category</th><th>Price</th><th>Stock</th><th>Alert</th><th>Adjust stock</th><th>Today</th><th>Archive</th></tr></thead>
      <tbody id="product-table-body"></tbody>
    </table>
  </div>
</div>
```

  </div>

  <div id="a-revenue" class="admin-panel" style="display:none;">
    <div class="metric-grid" id="rev-metrics"></div>
    <div class="section-title">Revenue by category</div>
    <div id="rev-by-cat" class="card"></div>
    <div class="section-title" style="margin-top:1rem;">Revenue by staff</div>
    <div id="rev-by-user" class="card"></div>
    <div class="section-title" style="margin-top:1rem;">Top products by revenue</div>
    <div class="card" style="padding:0;overflow:hidden;">
      <table>
        <colgroup><col style="width:40%"><col style="width:20%"><col style="width:20%"><col style="width:20%"></colgroup>
        <thead><tr><th>Product</th><th>Units sold</th><th>Price</th><th>Revenue</th></tr></thead>
        <tbody id="rev-by-product"></tbody>
      </table>
    </div>
  </div>

  <div id="a-log" class="admin-panel" style="display:none;">
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:12px;">
      <select id="log-user-filter" onchange="renderLog()" style="width:auto;flex:1;min-width:120px;"><option value="">All users</option></select>
      <select id="log-action-filter" onchange="renderLog()" style="width:auto;flex:1;min-width:120px;">
        <option value="">All actions</option>
        <option value="Sale">Sales only</option>
        <option value="Stock">Stock adjustments</option>
        <option value="Product">Product changes</option>
      </select>
    </div>
    <div class="card" style="padding:0;overflow:hidden;">
      <table>
        <colgroup><col style="width:15%"><col style="width:15%"><col style="width:12%"><col style="width:13%"><col style="width:26%"><col style="width:8%"><col style="width:11%"></colgroup>
        <thead><tr><th>Time</th><th>User</th><th>Role</th><th>Action</th><th>Product</th><th>Qty</th><th>Rev.</th></tr></thead>
        <tbody id="full-log-body"></tbody>
      </table>
    </div>
  </div>

  <div id="a-users" class="admin-panel" style="display:none;">
    <div id="delete-user-modal" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,0.35);z-index:100;align-items:center;justify-content:center;">
      <div style="background:var(--color-background-primary);border:0.5px solid var(--color-border-primary);border-radius:var(--border-radius-lg);padding:1.25rem;max-width:300px;width:90%;margin:1rem;">
        <div style="font-weight:500;margin-bottom:6px;">Delete user?</div>
        <div id="delete-user-text" style="font-size:13px;color:var(--color-text-secondary);margin-bottom:1rem;"></div>
        <div style="display:flex;gap:8px;">
          <button class="btn btn-danger" style="flex:1;" onclick="confirmDeleteUser()">Delete</button>
          <button class="btn" style="flex:1;" onclick="closeDeleteUser()">Cancel</button>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="section-title">Add user</div>
      <div class="row">
        <div class="field"><label>Username</label><input type="text" id="new-user-name" placeholder="Username" /></div>
        <div class="field"><label>Password</label><input type="password" id="new-user-pass" placeholder="Password" /></div>
        <div class="field"><label>Role</label><select id="new-user-role"><option value="Worker">Worker</option><option value="Admin">Admin</option></select></div>
        <div><button class="btn btn-primary" onclick="addUser()">Add user</button></div>
      </div>
      <div id="add-user-alert" style="display:none;margin-top:10px;" class="alert"></div>
    </div>
    <div class="section-title">All users</div>
    <div class="card" style="padding:0;overflow:hidden;">
      <table>
        <colgroup><col style="width:22%"><col style="width:14%"><col style="width:14%"><col style="width:16%"><col style="width:10%"><col style="width:14%"><col style="width:10%"></colgroup>
        <thead><tr><th>Username</th><th>Role</th><th>Password</th><th>Revenue</th><th>Sales</th><th>Last active</th><th>Delete</th></tr></thead>
        <tbody id="user-table-body"></tbody>
      </table>
    </div>
  </div>
</div>

<script>
let pendingArchiveId = null;
const TODAY = new Date().toDateString();

let state = {
  currentUser: null,
  users: [
    {id:'admin1',name:'Admin 1',role:'Admin',password:'admin1',lastActive:null},
    {id:'admin2',name:'Admin 2',role:'Admin',password:'admin2',lastActive:null},
    {id:'admin3',name:'Admin 3',role:'Admin',password:'admin3',lastActive:null},
    {id:'admin4',name:'Admin 4',role:'Admin',password:'admin4',lastActive:null},
    {id:'worker1',name:'Worker 1',role:'Worker',password:'worker1',lastActive:null},
    {id:'worker2',name:'Worker 2',role:'Worker',password:'worker2',lastActive:null},
  ],
  products: [
    {id:1,name:'Cola 330ml',category:'Drinks',price:1.50,stock:42,alert:10,archived:false,hiddenDate:null},
    {id:2,name:'Water 500ml',category:'Drinks',price:0.90,stock:8,alert:15,archived:false,hiddenDate:null},
    {id:3,name:'Orange Juice',category:'Drinks',price:2.20,stock:24,alert:10,archived:false,hiddenDate:null},
    {id:4,name:'Chocolate Bar',category:'Snacks',price:1.20,stock:55,alert:10,archived:false,hiddenDate:null},
    {id:5,name:'Crisps Original',category:'Snacks',price:1.10,stock:6,alert:12,archived:false,hiddenDate:null},
    {id:6,name:'Granola Bar',category:'Snacks',price:1.80,stock:30,alert:8,archived:false,hiddenDate:null},
    {id:7,name:'Notebook A5',category:'Stationery',price:3.50,stock:18,alert:5,archived:false,hiddenDate:null},
    {id:8,name:'Ballpoint Pen',category:'Stationery',price:0.80,stock:3,alert:10,archived:false,hiddenDate:null},
    {id:9,name:'Sticky Notes',category:'Stationery',price:2.00,stock:22,alert:5,archived:false,hiddenDate:null},
    {id:10,name:'Hand Sanitiser',category:'Health',price:2.50,stock:14,alert:8,archived:false,hiddenDate:null},
    {id:11,name:'Face Mask',category:'Health',price:0.50,stock:5,alert:10,archived:false,hiddenDate:null},
    {id:12,name:'Paracetamol',category:'Health',price:3.00,stock:20,alert:6,archived:false,hiddenDate:null},
  ],
  log: [],
  nextProductId: 13,
};

const fmt = v => '€' + parseFloat(v).toFixed(2);
const ts = () => new Date().toLocaleTimeString('en-GB',{hour:'2-digit',minute:'2-digit',second:'2-digit'});
const isHiddenToday = p => p.hiddenDate === TODAY;
const isVisible = p => !p.archived && !isHiddenToday(p);
const activeProducts = () => state.products.filter(p => !p.archived);
const visibleProducts = () => state.products.filter(isVisible);
const categories = () => [...new Set(visibleProducts().map(p=>p.category))].sort();

function addLog(action,product,qty,revenue,notes) {
  state.log.unshift({time:ts(),userId:state.currentUser.id,userName:state.currentUser.name,role:state.currentUser.role,action,product,qty:qty||'',revenue:revenue||0,notes:notes||''});
}

function quickLogin(id) {
  const user = state.users.find(x=>x.id===id);
  document.getElementById('login-user').value=id;
  document.getElementById('login-pass').value=user?user.password:'';
  doLogin();
}
function doLogin() {
  const u = document.getElementById('login-user').value.trim();
  const pw = document.getElementById('login-pass').value;
  const user = state.users.find(x=>x.id===u);
  const errEl = document.getElementById('login-error');
  if (!user || (user.password && user.password !== pw)) { errEl.style.display='block'; return; }
  errEl.style.display='none';
  state.currentUser = user; user.lastActive = ts();
  showScreen(user.role==='Admin'?'admin':'worker');
}
function logout() { state.currentUser=null; showScreen('login'); }
function showScreen(name) {
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(name+'-screen').classList.add('active');
  if (name==='worker') initWorker();
  if (name==='admin') initAdmin();
}

function initWorker() {
  document.getElementById('worker-name').textContent = state.currentUser.name;
  populateCatFilter('w-cat-filter');
  populateSaleCats();
  renderWorkerStock();
}
function workerTab(el,panel) {
  document.querySelectorAll('#worker-screen .tab').forEach(t=>t.classList.remove('active'));
  el.classList.add('active');
  document.querySelectorAll('.worker-panel').forEach(p=>p.style.display='none');
  document.getElementById(panel).style.display='block';
  if (panel==='w-history') renderWorkerHistory();
  if (panel==='w-sale') { filterSaleProducts(); updateSaleHint(); }
}
function adminTab(el,panel) {
  document.querySelectorAll('#admin-screen .tab').forEach(t=>t.classList.remove('active'));
  el.classList.add('active');
  document.querySelectorAll('.admin-panel').forEach(p=>p.style.display='none');
  document.getElementById(panel).style.display='block';
  if (panel==='a-dash') renderAdminDash();
  if (panel==='a-products') renderProductTable();
  if (panel==='a-revenue') renderRevenue();
  if (panel==='a-log') { populateLogFilters(); renderLog(); }
  if (panel==='a-users') renderUsers();
}

function populateCatFilter(id) {
  const sel = document.getElementById(id);
  const cur = sel.value;
  sel.innerHTML = '<option value="">All categories</option>';
  categories().forEach(c=>sel.insertAdjacentHTML('beforeend',`<option value="${c}">${c}</option>`));
  sel.value = cur;
}

function renderWorkerStock() {
  const search = document.getElementById('w-search').value.toLowerCase();
  const cat = document.getElementById('w-cat-filter').value;
  const filtered = visibleProducts().filter(p=>(!cat||p.category===cat)&&(!search||p.name.toLowerCase().includes(search)));
  const grouped = {};
  filtered.forEach(p=>{ if (!grouped[p.category]) grouped[p.category]=[]; grouped[p.category].push(p); });
  let html = '';
  Object.keys(grouped).sort().forEach(c=>{
    html += `<div class="section-title">${c}</div><div class="card" style="padding:0;overflow:hidden;margin-bottom:12px;"><table><colgroup><col style="width:45%"><col style="width:20%"><col style="width:15%"><col style="width:20%"></colgroup><thead><tr><th>Product</th><th>Price</th><th>Stock</th><th>Status</th></tr></thead><tbody>`;
    grouped[c].forEach(p=>{ html+=`<tr><td>${p.name}</td><td>${fmt(p.price)}</td><td style="font-weight:500;">${p.stock}</td><td><span class="badge ${p.stock<=p.alert?'badge-low':'badge-ok'}">${p.stock<=p.alert?'Low':'OK'}</span></td></tr>`; });
    html += '</tbody></table></div>';
  });
  document.getElementById('worker-stock-list').innerHTML = html||'<div style="color:var(--color-text-secondary);font-size:13px;">No products available today</div>';
}

function populateSaleCats() {
  const sel = document.getElementById('sale-cat');
  sel.innerHTML = '<option value="">All categories</option>';
  categories().forEach(c=>sel.insertAdjacentHTML('beforeend',`<option value="${c}">${c}</option>`));
  filterSaleProducts();
}
function filterSaleProducts() {
  const cat = document.getElementById('sale-cat').value;
  const sel = document.getElementById('sale-product');
  const filtered = visibleProducts().filter(p=>!cat||p.category===cat);
  sel.innerHTML = filtered.map(p=>`<option value="${p.id}">${p.name} — ${fmt(p.price)}</option>`).join('');
  updateSaleHint();
}
function updateSaleHint() {
  const pid = parseInt(document.getElementById('sale-product').value);
  const qty = parseInt(document.getElementById('sale-qty').value)||1;
  const p = state.products.find(x=>x.id===pid);
  if (p) document.getElementById('sale-hint').innerHTML = `Stock: <strong>${p.stock}</strong> units &nbsp;|&nbsp; Price: <strong>${fmt(p.price)}</strong> &nbsp;|&nbsp; Total: <strong>${fmt(p.price*qty)}</strong>`;
}
function logSale() {
  const pid = parseInt(document.getElementById('sale-product').value);
  const qty = parseInt(document.getElementById('sale-qty').value);
  const alertEl = document.getElementById('sale-alert');
  const p = state.products.find(x=>x.id===pid);
  if (!p) return;
  if (!qty||qty<1) { alertEl.className='alert alert-error'; alertEl.textContent='Enter a valid quantity'; alertEl.style.display='block'; return; }
  if (qty>p.stock) { alertEl.className='alert alert-error'; alertEl.textContent=`Only ${p.stock} in stock`; alertEl.style.display='block'; return; }
  const revenue = parseFloat((p.price*qty).toFixed(2));
  p.stock -= qty;
  addLog('Sale',p.name,qty,revenue);
  state.currentUser.lastActive = ts();
  alertEl.className='alert alert-success'; alertEl.textContent=`Sale recorded: ${qty}x ${p.name} — ${fmt(revenue)}`; alertEl.style.display='block';
  filterSaleProducts();
  setTimeout(()=>alertEl.style.display='none',3000);
}
function renderWorkerHistory() {
  const mine = state.log.filter(l=>l.userId===state.currentUser.id&&l.action==='Sale');
  const total = mine.reduce((s,l)=>s+l.revenue,0);
  document.getElementById('worker-history-body').innerHTML = mine.length
    ? mine.slice(0,20).map(l=>`<tr><td>${l.time}</td><td>${l.product}</td><td>${l.qty}</td><td>${fmt(l.revenue)}</td></tr>`).join('')
    : '<tr><td colspan="4" style="text-align:center;color:var(--color-text-secondary);padding:16px;">No sales yet</td></tr>';
  document.getElementById('worker-total').textContent = fmt(total);
}

function initAdmin() {
  document.getElementById('admin-name').textContent = state.currentUser.name;
  renderAdminDash();
}
function renderAdminDash() {
  const totalStock = visibleProducts().reduce((s,p)=>s+p.stock,0);
  const salesLog = state.log.filter(l=>l.action==='Sale');
  const totalRevenue = salesLog.reduce((s,l)=>s+l.revenue,0);
  const totalUnits = salesLog.reduce((s,l)=>s+(parseInt(l.qty)||0),0);
  const lowCount = visibleProducts().filter(p=>p.stock<=p.alert).length;
  const hiddenCount = activeProducts().filter(p=>isHiddenToday(p)).length;
  document.getElementById('admin-metrics').innerHTML = `
    <div class="metric"><div class="metric-label">Active products</div><div class="metric-value">${visibleProducts().length}</div></div>
    <div class="metric"><div class="metric-label">Units in stock</div><div class="metric-value">${totalStock}</div></div>
    <div class="metric"><div class="metric-label">Revenue (session)</div><div class="metric-value" style="font-size:18px;">${fmt(totalRevenue)}</div></div>
    <div class="metric"><div class="metric-label">Hidden today</div><div class="metric-value" style="color:#BA7517;">${hiddenCount}</div></div>
  `;
  const low = visibleProducts().filter(p=>p.stock<=p.alert);
  document.getElementById('low-stock-list').innerHTML = low.length
    ? low.map(p=>`<div class="card" style="padding:10px 14px;display:flex;justify-content:space-between;align-items:center;"><span>${p.name} <span class="cat-pill">${p.category}</span></span><span style="font-weight:500;color:#D85A30;">${p.stock} left</span></div>`).join('')
    : '<div style="font-size:13px;color:var(--color-text-secondary);padding:8px 0;">No low stock items</div>';
  const recent = state.log.slice(0,5);
  document.getElementById('recent-log').innerHTML = recent.length
    ? recent.map(l=>`<tr><td>${l.time}</td><td>${l.userName}</td><td>${l.action}</td><td>${l.product}</td><td>${l.qty}</td><td>${l.revenue?fmt(l.revenue):''}</td></tr>`).join('')
    : '<tr><td colspan="6" style="text-align:center;color:var(--color-text-secondary);padding:16px;">No activity yet</td></tr>';
}

function toggleHiddenToday(pid) {
  const p = state.products.find(x=>x.id===pid);
  if (!p) return;
  if (isHiddenToday(p)) {
    p.hiddenDate = null;
    addLog('Product', p.name, '', 0, 'Shown today');
  } else {
    p.hiddenDate = TODAY;
    addLog('Product', p.name, '', 0, 'Hidden today');
  }
  state.currentUser.lastActive = ts();
  renderProductTable();
}

function renderProductTable() {
  const showHidden = document.getElementById('show-hidden').checked;
  const showArchived = document.getElementById('show-archived').checked;
  let list = state.products;
  if (!showArchived) list = list.filter(p=>!p.archived);
  if (!showHidden) list = list.filter(p=>!isHiddenToday(p)||p.archived);

  document.getElementById('product-table-body').innerHTML = list.map(p => {
    const hidden = isHiddenToday(p);
    const rowClass = p.archived ? 'archived-row' : (hidden ? 'hidden-today-row' : '');
    const adjCell = (p.archived || hidden) ? '—' : `<div style="display:flex;gap:6px;align-items:center;"><input type="number" id="adj-${p.id}" value="0" style="width:50px;padding:4px 6px;" /><button class="btn btn-sm" onclick="adjustStock(${p.id})">Apply</button></div>`;
    const todayCell = p.archived ? '—' : `<label class="toggle"><input type="checkbox" ${hidden?'':'checked'} onchange="toggleHiddenToday(${p.id})" /><span class="toggle-slider"></span></label>`;
    const archiveCell = p.archived
      ? `<button class="btn btn-restore btn-sm" onclick="restoreProduct(${p.id})">Restore</button>`
      : `<button class="btn btn-danger btn-sm" onclick="promptArchive(${p.id})">Archive</button>`;
    return `<tr class="${rowClass}">
      <td>${p.name}${p.archived?' <span class="badge badge-archived">archived</span>':hidden?' <span class="badge badge-hidden">hidden today</span>':''}</td>
      <td><span class="cat-pill">${p.category}</span></td>
      <td>${fmt(p.price)}</td>
      <td style="font-weight:500;${!p.archived&&!hidden&&p.stock<=p.alert?'color:#D85A30;':''}">${p.stock}</td>
      <td>${p.alert}</td>
      <td>${adjCell}</td>
      <td style="text-align:center;">${todayCell}</td>
      <td>${archiveCell}</td>
    </tr>`;
  }).join('');
}

function promptArchive(pid) {
  const p = state.products.find(x=>x.id===pid);
  pendingArchiveId = pid;
  document.getElementById('confirm-text').textContent = `"${p.name}" will be permanently hidden from workers. Sales history is kept. You can restore it anytime.`;
  const modal = document.getElementById('confirm-modal');
  modal.style.display = 'flex';
}
function closeConfirm() { document.getElementById('confirm-modal').style.display='none'; pendingArchiveId=null; }
function confirmArchive() {
  const p = state.products.find(x=>x.id===pendingArchiveId);
  if (p) { p.archived=true; addLog('Product',p.name,'',0,'Archived'); }
  closeConfirm(); renderProductTable();
}
function restoreProduct(pid) {
  const p = state.products.find(x=>x.id===pid);
  if (p) { p.archived=false; addLog('Product',p.name,'',0,'Restored'); }
  renderProductTable();
}
function adjustStock(pid) {
  const p = state.products.find(x=>x.id===pid);
  const adj = parseInt(document.getElementById('adj-'+pid).value)||0;
  if (adj===0) return;
  const prev = p.stock; p.stock = Math.max(0,p.stock+adj);
  addLog('Stock',p.name,adj>0?'+'+adj:adj,0,`From ${prev} to ${p.stock}`);
  state.currentUser.lastActive = ts();
  renderProductTable();
}
function addProduct() {
  const name = document.getElementById('new-name').value.trim();
  const cat = document.getElementById('new-cat').value.trim();
  const price = parseFloat(document.getElementById('new-price').value)||0;
  const stock = parseInt(document.getElementById('new-stock').value)||0;
  const alert = parseInt(document.getElementById('new-alert').value)||10;
  const alertEl = document.getElementById('add-product-alert');
  if (!name||!cat) { alertEl.className='alert alert-error'; alertEl.textContent='Name and category required'; alertEl.style.display='block'; return; }
  state.products.push({id:state.nextProductId++,name,category:cat,price,stock,alert,archived:false,hiddenDate:null});
  addLog('Product',name,stock,0,'Added');
  alertEl.className='alert alert-success'; alertEl.textContent=`"${name}" added`; alertEl.style.display='block';
  document.getElementById('new-name').value='';
  renderProductTable();
  setTimeout(()=>alertEl.style.display='none',3000);
}

function populateLogFilters() {
  const sel = document.getElementById('log-user-filter');
  sel.innerHTML = '<option value="">All users</option>';
  state.users.forEach(u=>sel.insertAdjacentHTML('beforeend',`<option value="${u.id}">${u.name}</option>`));
}
function renderLog() {
  const userF = document.getElementById('log-user-filter').value;
  const actionF = document.getElementById('log-action-filter').value;
  const filtered = state.log.filter(l=>(!userF||l.userId===userF)&&(!actionF||l.action.includes(actionF)));
  document.getElementById('full-log-body').innerHTML = filtered.length
    ? filtered.map(l=>`<tr><td>${l.time}</td><td>${l.userName}</td><td><span class="badge ${l.role==='Admin'?'badge-admin':'badge-worker'}">${l.role}</span></td><td>${l.action}</td><td>${l.product}</td><td>${l.qty}</td><td>${l.revenue?fmt(l.revenue):''}</td></tr>`).join('')
    : '<tr><td colspan="7" style="text-align:center;color:var(--color-text-secondary);padding:16px;">No entries</td></tr>';
}

function renderRevenue() {
  const salesLog = state.log.filter(l=>l.action==='Sale');
  const totalRev = salesLog.reduce((s,l)=>s+l.revenue,0);
  const totalUnits = salesLog.reduce((s,l)=>s+(parseInt(l.qty)||0),0);
  const txCount = salesLog.length;
  document.getElementById('rev-metrics').innerHTML = `
    <div class="metric"><div class="metric-label">Total revenue</div><div class="metric-value" style="font-size:18px;">${fmt(totalRev)}</div></div>
    <div class="metric"><div class="metric-label">Transactions</div><div class="metric-value">${txCount}</div></div>
    <div class="metric"><div class="metric-label">Units sold</div><div class="metric-value">${totalUnits}</div></div>
    <div class="metric"><div class="metric-label">Avg. sale</div><div class="metric-value" style="font-size:18px;">${txCount?fmt(totalRev/txCount):'€0.00'}</div></div>
  `;
  const byCat={};
  salesLog.forEach(l=>{ const p=state.products.find(x=>x.name===l.product); const cat=p?p.category:'Other'; if(!byCat[cat])byCat[cat]={rev:0,units:0}; byCat[cat].rev+=l.revenue; byCat[cat].units+=parseInt(l.qty)||0; });
  const maxCat=Math.max(...Object.values(byCat).map(x=>x.rev),0.01);
  document.getElementById('rev-by-cat').innerHTML = Object.keys(byCat).length
    ? Object.entries(byCat).sort((a,b)=>b[1].rev-a[1].rev).map(([cat,d])=>`<div style="margin-bottom:14px;"><div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px;"><span>${cat}</span><span style="font-weight:500;">${fmt(d.rev)} <span style="color:var(--color-text-secondary);font-weight:400;">(${d.units} units)</span></span></div><div class="revenue-bar-wrap"><div class="revenue-bar" style="width:${Math.round(d.rev/maxCat*100)}%"></div></div></div>`).join('')
    : '<div style="font-size:13px;color:var(--color-text-secondary);">No sales yet</div>';
  const byUser={};
  salesLog.forEach(l=>{ if(!byUser[l.userName])byUser[l.userName]={rev:0,count:0}; byUser[l.userName].rev+=l.revenue; byUser[l.userName].count++; });
  const maxUser=Math.max(...Object.values(byUser).map(x=>x.rev),0.01);
  document.getElementById('rev-by-user').innerHTML = Object.keys(byUser).length
    ? Object.entries(byUser).sort((a,b)=>b[1].rev-a[1].rev).map(([u,d])=>`<div style="margin-bottom:14px;"><div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px;"><span>${u}</span><span style="font-weight:500;">${fmt(d.rev)} <span style="color:var(--color-text-secondary);font-weight:400;">(${d.count} sales)</span></span></div><div class="revenue-bar-wrap"><div class="revenue-bar" style="width:${Math.round(d.rev/maxUser*100)}%"></div></div></div>`).join('')
    : '<div style="font-size:13px;color:var(--color-text-secondary);">No sales yet</div>';
  const byProd={};
  salesLog.forEach(l=>{ const p=state.products.find(x=>x.name===l.product); if(!byProd[l.product])byProd[l.product]={rev:0,units:0,price:p?p.price:0}; byProd[l.product].rev+=l.revenue; byProd[l.product].units+=parseInt(l.qty)||0; });
  document.getElementById('rev-by-product').innerHTML = Object.keys(byProd).length
    ? Object.entries(byProd).sort((a,b)=>b[1].rev-a[1].rev).map(([name,d])=>`<tr><td>${name}</td><td>${d.units}</td><td>${fmt(d.price)}</td><td style="font-weight:500;">${fmt(d.rev)}</td></tr>`).join('')
    : '<tr><td colspan="4" style="text-align:center;color:var(--color-text-secondary);padding:16px;">No sales yet</td></tr>';
}

let pendingDeleteUserId = null;
function renderUsers() {
  document.getElementById('user-table-body').innerHTML = state.users.map(u=>{
    const uSales=state.log.filter(l=>l.userId===u.id&&l.action==='Sale');
    const uRev=uSales.reduce((s,l)=>s+l.revenue,0);
    const isSelf = state.currentUser && state.currentUser.id === u.id;
    const deleteBtn = isSelf
      ? `<button class="btn btn-sm" disabled style="opacity:0.35;cursor:not-allowed;">Delete</button>`
      : `<button class="btn btn-danger btn-sm" onclick="promptDeleteUser('${u.id}')">Delete</button>`;
    return `<tr>
      <td style="font-weight:500;">${u.name}</td>
      <td><span class="badge ${u.role==='Admin'?'badge-admin':'badge-worker'}">${u.role}</span></td>
      <td style="font-family:monospace;font-size:12px;color:var(--color-text-primary);">${u.password||'—'}</td>
      <td>${fmt(uRev)}</td>
      <td>${uSales.length}</td>
      <td>${u.lastActive||'—'}</td>
      <td>${deleteBtn}</td>
    </tr>`;
  }).join('');
}
function promptDeleteUser(uid) {
  if (state.currentUser && state.currentUser.id === uid) return;
  pendingDeleteUserId = uid;
  const u = state.users.find(x=>x.id===uid);
  document.getElementById('delete-user-text').textContent = `"${u.name}" will be permanently removed. This cannot be undone.`;
  document.getElementById('delete-user-modal').style.display = 'flex';
}
function closeDeleteUser() { document.getElementById('delete-user-modal').style.display='none'; pendingDeleteUserId=null; }
function confirmDeleteUser() {
  if (!pendingDeleteUserId) return;
  state.users = state.users.filter(u=>u.id!==pendingDeleteUserId);
  closeDeleteUser();
  renderUsers();
  populateLogFilters();
}
function addUser() {
  const name=document.getElementById('new-user-name').value.trim();
  const role=document.getElementById('new-user-role').value;
  const pass=document.getElementById('new-user-pass').value;
  const alertEl=document.getElementById('add-user-alert');
  if (!name) { alertEl.className='alert alert-error'; alertEl.textContent='Username required'; alertEl.style.display='block'; return; }
  if (!pass) { alertEl.className='alert alert-error'; alertEl.textContent='Password required'; alertEl.style.display='block'; return; }
  if (state.users.find(u=>u.id===name)) { alertEl.className='alert alert-error'; alertEl.textContent='Username already exists'; alertEl.style.display='block'; return; }
  state.users.push({id:name,name,role,password:pass,lastActive:null});
  alertEl.className='alert alert-success'; alertEl.textContent=`"${name}" created as ${role}`; alertEl.style.display='block';
  document.getElementById('new-user-name').value='';
  document.getElementById('new-user-pass').value='';
  renderUsers();
  setTimeout(()=>alertEl.style.display='none',3000);
}
function togglePassVis() {
  const inp = document.getElementById('login-pass');
  const btn = document.getElementById('pass-vis-btn');
  if (inp.type === 'password') { inp.type = 'text'; btn.textContent = 'Hide'; }
  else { inp.type = 'password'; btn.textContent = 'Show'; }
}
document.getElementById('sale-product').addEventListener('change',updateSaleHint);
</script>
