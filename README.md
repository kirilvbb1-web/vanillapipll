// ─── STATE ────────────────────────────────────────────────────────────────────
let token = localStorage.getItem('admin_token');
let appData = null;

// ─── INIT ─────────────────────────────────────────────────────────────────────
(async function init() {
  if (token) {
    const ok = await loadData();
    if (ok) showApp();
  }
})();

// ─── AUTH ─────────────────────────────────────────────────────────────────────
async function doLogin() {
  const username = document.getElementById('login-username').value.trim();
  const password = document.getElementById('login-password').value;
  const errEl = document.getElementById('login-error');
  errEl.classList.remove('show');

  try {
    const res = await fetch('/api/admin/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ username, password })
    });
    const data = await res.json();
    if (!res.ok) throw new Error(data.error || 'Error');
    token = data.token;
    localStorage.setItem('admin_token', token);
    await loadData();
    showApp();
  } catch {
    errEl.classList.add('show');
  }
}

// Enter key on login
document.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && document.getElementById('login-screen').style.display !== 'none') doLogin();
});

function logout() {
  localStorage.removeItem('admin_token');
  token = null;
  document.getElementById('admin-app').classList.remove('visible');
  document.getElementById('login-screen').style.display = 'flex';
  document.getElementById('login-password').value = '';
}

function showApp() {
  document.getElementById('login-screen').style.display = 'none';
  document.getElementById('admin-app').classList.add('visible');
  renderAll();
}

// ─── API HELPERS ──────────────────────────────────────────────────────────────
function authHeaders(extra = {}) {
  return { 'Authorization': 'Bearer ' + token, ...extra };
}

async function loadData() {
  try {
    const res = await fetch('/api/data');
    appData = await res.json();
    return true;
  } catch { return false; }
}

async function apiPost(url, body, isFormData = false) {
  const opts = {
    method: 'POST',
    headers: authHeaders(isFormData ? {} : { 'Content-Type': 'application/json' }),
    body: isFormData ? body : JSON.stringify(body)
  };
  const res = await fetch(url, opts);
  return res;
}

async function apiPut(url, body, isFormData = false) {
  const opts = {
    method: 'PUT',
    headers: authHeaders(isFormData ? {} : { 'Content-Type': 'application/json' }),
    body: isFormData ? body : JSON.stringify(body)
  };
  const res = await fetch(url, opts);
  return res;
}

async function apiDelete(url) {
  const res = await fetch(url, { method: 'DELETE', headers: authHeaders() });
  return res;
}

// ─── PANELS ───────────────────────────────────────────────────────────────────
const panelTitles = {
  server: 'Настройки сервера',
  donate: 'Донат & Поддержка',
  crafts: 'Уникальные крафты',
  rules: 'Правила сервера',
  security: 'Безопасность'
};

function switchPanel(name, link) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.getElementById('panel-' + name).classList.add('active');
  document.querySelectorAll('.sidebar-nav a').forEach(a => a.classList.remove('active'));
  link.classList.add('active');
  document.getElementById('panel-title').textContent = panelTitles[name];
  // Close mobile sidebar
  document.getElementById('admin-sidebar').classList.remove('open');
  return false;
}

function toggleSidebar() {
  document.getElementById('admin-sidebar').classList.toggle('open');
}

// ─── RENDER ALL ───────────────────────────────────────────────────────────────
function renderAll() {
  if (!appData) return;
  renderServer();
  renderDonate();
  renderCrafts();
  renderRules();
}

// ─── SERVER ───────────────────────────────────────────────────────────────────
function renderServer() {
  const s = appData.server;
  document.getElementById('srv-name').value = s.name || '';
  document.getElementById('srv-ip').value = s.ip || '';
  document.getElementById('srv-subtitle').value = s.subtitle || '';
  document.getElementById('srv-description').value = s.description || '';
}

async function saveServer() {
  const body = {
    name: document.getElementById('srv-name').value,
    ip: document.getElementById('srv-ip').value,
    subtitle: document.getElementById('srv-subtitle').value,
    description: document.getElementById('srv-description').value
  };
  const res = await apiPost('/api/admin/update/server', body);
  if (res.ok) {
    appData.server = { ...appData.server, ...body };
    toast('✅ Настройки сервера сохранены');
  } else {
    toast('❌ Ошибка сохранения', true);
  }
}

// ─── DONATE ───────────────────────────────────────────────────────────────────
function renderDonate() {
  const d = appData.donate;

  // Items table
  const tbody = document.getElementById('donate-tbody');
  tbody.innerHTML = (d.items || []).map(item => `
    <tr>
      <td><strong style="color:var(--text-1);">${esc(item.name)}</strong></td>
      <td>${esc(item.description)}</td>
      <td style="color:var(--amber);">${item.price > 0 ? item.price : 'Любая'}</td>
      <td>${esc(item.currency)}</td>
      <td>
        <button class="btn btn-secondary btn-sm" onclick="openEditDonateModal(${item.id})">✏️</button>
        <button class="btn btn-danger btn-sm" onclick="deleteDonateItem(${item.id})">🗑️</button>
      </td>
    </tr>
  `).join('');

  // Payments
  const p = d.payments || {};
  if (p.ukraine) {
    setToggle('ua-toggle', p.ukraine.enabled);
    document.getElementById('pay-ua-text').value = p.ukraine.text || '';
    document.getElementById('pay-ua-card').value = p.ukraine.card || '';
  }
  if (p.russia) {
    setToggle('ru-toggle', p.russia.enabled);
    document.getElementById('pay-ru-link').value = p.russia.link || '';
  }
}

function openAddDonateModal() {
  document.getElementById('donate-modal-title').textContent = 'Добавить товар';
  document.getElementById('donate-item-id').value = '';
  document.getElementById('donate-item-name').value = '';
  document.getElementById('donate-item-desc').value = '';
  document.getElementById('donate-item-price').value = '0';
  document.getElementById('donate-item-currency').value = 'UAH';
  document.getElementById('donate-modal').classList.add('open');
}

function openEditDonateModal(id) {
  const item = appData.donate.items.find(i => i.id === id);
  if (!item) return;
  document.getElementById('donate-modal-title').textContent = 'Редактировать товар';
  document.getElementById('donate-item-id').value = id;
  document.getElementById('donate-item-name').value = item.name;
  document.getElementById('donate-item-desc').value = item.description;
  document.getElementById('donate-item-price').value = item.price;
  document.getElementById('donate-item-currency').value = item.currency;
  document.getElementById('donate-modal').classList.add('open');
}

function closeDonateModal() {
  document.getElementById('donate-modal').classList.remove('open');
}

async function saveDonateItem() {
  const id = document.getElementById('donate-item-id').value;
  const itemData = {
    name: document.getElementById('donate-item-name').value,
    description: document.getElementById('donate-item-desc').value,
    price: parseFloat(document.getElementById('donate-item-price').value) || 0,
    currency: document.getElementById('donate-item-currency').value
  };

  if (id) {
    // Edit
    const idx = appData.donate.items.findIndex(i => i.id == id);
    if (idx !== -1) appData.donate.items[idx] = { ...appData.donate.items[idx], ...itemData };
  } else {
    // Add
    const newId = Math.max(0, ...appData.donate.items.map(i => i.id)) + 1;
    appData.donate.items.push({ id: newId, ...itemData });
  }

  const res = await apiPost('/api/admin/update/donate', appData.donate);
  if (res.ok) {
    toast('✅ Товар сохранён');
    closeDonateModal();
    renderDonate();
  } else {
    toast('❌ Ошибка', true);
  }
}

async function deleteDonateItem(id) {
  if (!confirm('Удалить товар?')) return;
  appData.donate.items = appData.donate.items.filter(i => i.id !== id);
  const res = await apiPost('/api/admin/update/donate', appData.donate);
  if (res.ok) { toast('✅ Товар удалён'); renderDonate(); }
}

async function savePayments() {
  appData.donate.payments = {
    ukraine: {
      enabled: isToggleOn('ua-toggle'),
      text: document.getElementById('pay-ua-text').value,
      card: document.getElementById('pay-ua-card').value
    },
    russia: {
      enabled: isToggleOn('ru-toggle'),
      link: document.getElementById('pay-ru-link').value
    }
  };
  const res = await apiPost('/api/admin/update/donate', appData.donate);
  if (res.ok) toast('✅ Способы оплаты сохранены');
  else toast('❌ Ошибка', true);
}

// ─── CRAFTS ───────────────────────────────────────────────────────────────────
let editingCraftId = null;

function renderCrafts() {
  const grid = document.getElementById('admin-crafts-grid');
  grid.innerHTML = (appData.crafts || []).map(c => `
    <div class="admin-craft-card">
      <div class="admin-craft-img">
        ${c.image && c.image !== '/images/default-craft.png'
          ? `<img src="${esc(c.image)}" alt="${esc(c.name)}" />`
          : craftEmoji(c.name)}
      </div>
      <div class="admin-craft-body">
        <h4>${esc(c.name)}</h4>
        <p>${esc(c.description)}</p>
        <div class="admin-craft-actions">
          <button class="btn btn-secondary btn-sm" onclick="openEditCraftModal(${c.id})">✏️ Изменить</button>
          <button class="btn btn-danger btn-sm" onclick="deleteCraft(${c.id})">🗑️</button>
        </div>
      </div>
    </div>
  `).join('') || '<p style="color:var(--text-3);padding:1rem;">Крафтов пока нет</p>';
}

function openCraftModal() {
  editingCraftId = null;
  document.getElementById('craft-modal-title').textContent = 'Добавить крафт';
  document.getElementById('craft-id').value = '';
  document.getElementById('craft-name').value = '';
  document.getElementById('craft-description').value = '';
  document.getElementById('craft-recipe').value = '';
  document.getElementById('craft-image').value = '';
  document.getElementById('craft-modal').classList.add('open');
}

function openEditCraftModal(id) {
  const craft = appData.crafts.find(c => c.id === id);
  if (!craft) return;
  editingCraftId = id;
  document.getElementById('craft-modal-title').textContent = 'Редактировать крафт';
  document.getElementById('craft-id').value = id;
  document.getElementById('craft-name').value = craft.name;
  document.getElementById('craft-description').value = craft.description;
  document.getElementById('craft-recipe').value = craft.recipe || '';
  document.getElementById('craft-image').value = '';
  document.getElementById('craft-modal').classList.add('open');
}

function closeCraftModal() {
  document.getElementById('craft-modal').classList.remove('open');
}

async function saveCraft() {
  const id = document.getElementById('craft-id').value;
  const fd = new FormData();
  fd.append('name', document.getElementById('craft-name').value);
  fd.append('description', document.getElementById('craft-description').value);
  fd.append('recipe', document.getElementById('craft-recipe').value);
  const imgFile = document.getElementById('craft-image').files[0];
  if (imgFile) fd.append('image', imgFile);

  let res;
  if (id) {
    res = await apiPut('/api/admin/crafts/' + id, fd, true);
  } else {
    res = await apiPost('/api/admin/crafts/add', fd, true);
  }

  if (res.ok) {
    await loadData();
    renderCrafts();
    closeCraftModal();
    toast('✅ Крафт сохранён');
  } else {
    toast('❌ Ошибка сохранения', true);
  }
}

async function deleteCraft(id) {
  if (!confirm('Удалить крафт?')) return;
  const res = await apiDelete('/api/admin/crafts/' + id);
  if (res.ok) {
    await loadData();
    renderCrafts();
    toast('✅ Крафт удалён');
  }
}

// ─── RULES ────────────────────────────────────────────────────────────────────
function renderRules() {
  const container = document.getElementById('rules-editor');
  container.innerHTML = (appData.rules || []).map((rule, i) => `
    <div class="rule-item" data-index="${i}">
      <span class="rule-drag">⠿</span>
      <textarea onchange="updateRule(${i}, this.value)">${esc(rule)}</textarea>
      <button class="btn btn-danger btn-sm" onclick="deleteRule(${i})">✕</button>
    </div>
  `).join('');
}

function addRule() {
  appData.rules = appData.rules || [];
  appData.rules.push('Новое правило');
  renderRules();
}

function updateRule(i, val) {
  appData.rules[i] = val;
}

function deleteRule(i) {
  appData.rules.splice(i, 1);
  renderRules();
}

async function saveRules() {
  // Sync any textarea changes
  document.querySelectorAll('.rule-item textarea').forEach((ta, i) => {
    appData.rules[i] = ta.value;
  });

  const res = await apiPost('/api/admin/update/rules', { rules: appData.rules });
  if (res.ok) toast('✅ Правила сохранены');
  else toast('❌ Ошибка', true);
}

// ─── SECURITY ─────────────────────────────────────────────────────────────────
async function changePassword() {
  const np = document.getElementById('new-password').value;
  const cp = document.getElementById('confirm-password').value;
  if (np.length < 6) return toast('❌ Пароль слишком короткий (мин. 6 символов)', true);
  if (np !== cp) return toast('❌ Пароли не совпадают', true);

  const res = await apiPost('/api/admin/change-password', { newPassword: np });
  if (res.ok) {
    toast('✅ Пароль изменён');
    document.getElementById('new-password').value = '';
    document.getElementById('confirm-password').value = '';
  } else {
    toast('❌ Ошибка смены пароля', true);
  }
}

// ─── TOGGLE HELPERS ───────────────────────────────────────────────────────────
function togglePayment(id) {
  document.getElementById(id).classList.toggle('on');
}
function setToggle(id, val) {
  const el = document.getElementById(id);
  if (val) el.classList.add('on');
  else el.classList.remove('on');
}
function isToggleOn(id) {
  return document.getElementById(id).classList.contains('on');
}

// ─── TOAST ────────────────────────────────────────────────────────────────────
function toast(msg, isError = false) {
  const t = document.createElement('div');
  t.className = 'toast' + (isError ? ' error' : '');
  t.textContent = msg;
  document.body.appendChild(t);
  setTimeout(() => t.remove(), 2700);
}

// ─── UTILS ───────────────────────────────────────────────────────────────────
function esc(str) {
  if (str == null) return '';
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

function craftEmoji(name) {
  const n = (name || '').toLowerCase();
  if (n.includes('меч') || n.includes('sword')) return '⚔️';
  if (n.includes('плащ') || n.includes('cloak')) return '🧥';
  if (n.includes('зелье') || n.includes('potion')) return '🧪';
  if (n.includes('лук') || n.includes('bow')) return '🏹';
  if (n.includes('артефакт') || n.includes('totem') || n.includes('возрожд')) return '💎';
  return '⚗️';
}

// Close modals on overlay click
document.querySelectorAll('.modal-overlay').forEach(overlay => {
  overlay.addEventListener('click', (e) => {
    if (e.target === overlay) overlay.classList.remove('open');
  });
});
