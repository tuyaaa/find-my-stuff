<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Find My Stuff</title>
<meta name="claude:search" content="A personal web tool for recording where things are stored at home. Add items with a photo, description, category and a nested location such as bedroom > closet > drawer, then search by name or filter by place. Sign-up is local to the browser. Paper-toned layout with a green accent. Similar to a home inventory or where-did-I-put-it tracker.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Montserrat:wght@600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#F5F3EE;--surface:#fff;--primary:#2F6F62;--primary-ink:#fff;--sel:#E6F0EC;--accent:#E9A23B;--ink:#1E2A2D;--muted:#5E6B6D;--line:#DDD9CF;--danger:#B3412F;--r:12px;
--head:'Montserrat','Noto Sans KR','Malgun Gothic',sans-serif;--body:'Inter','Noto Sans KR','Malgun Gothic',system-ui,sans-serif}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font:15px/1.55 var(--body)}
body.modal-open{overflow:hidden}
h1,h2,h3{font-family:var(--head);margin:0;line-height:1.25}
button{font:inherit;color:inherit;cursor:pointer}
input,select,textarea{font:inherit;color:var(--ink);background:#fff;border:1px solid var(--line);border-radius:8px;padding:9px 11px;width:100%}
input:focus,select:focus,textarea:focus,button:focus-visible{outline:2px solid var(--primary);outline-offset:1px}
label{display:grid;gap:5px;font-size:13px;font-weight:500;color:var(--muted)}
.muted{color:var(--muted)}.small{font-size:13px}
.btn{border:1px solid var(--line);background:#fff;border-radius:8px;padding:9px 15px;font-weight:600;white-space:nowrap}
.btn.primary{background:var(--primary);border-color:var(--primary);color:var(--primary-ink)}
.btn.primary:hover{background:#265a50}
.btn.ghost{background:transparent}.btn.ghost:hover{background:var(--sel)}
.btn.danger{color:var(--danger);border-color:#e5c3bb}.btn.danger:hover{background:#fbeeea}
.btn.small{padding:5px 10px;font-size:13px}.btn.block{width:100%;padding:11px}
.danger-text{color:var(--danger)}
.icon-btn{border:0;background:transparent;font-size:18px;padding:6px 10px;border-radius:8px}.icon-btn:hover{background:var(--sel)}
.form-error{color:var(--danger);min-height:1.2em;margin:0;font-size:13px}

/* auth */
.auth{min-height:100vh;display:grid;grid-template-columns:1.1fr .9fr;gap:48px;align-items:center;max-width:1040px;margin:0 auto;padding:32px 24px}
.eyebrow{font:700 13px var(--head);letter-spacing:.12em;text-transform:uppercase;color:var(--primary);margin:0 0 14px}
.auth-hero h1{font-size:clamp(30px,4.4vw,46px);letter-spacing:-.02em}
.lead{color:var(--muted);font-size:17px;max-width:30em}
.points{list-style:none;padding:0;margin:22px 0 0;display:grid;gap:8px}
.points li{padding-left:22px;position:relative}.points li:before{content:'';position:absolute;left:0;top:.6em;width:10px;height:3px;border-radius:2px;background:var(--accent)}
.auth-card{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:26px;box-shadow:0 10px 30px rgba(30,42,45,.06)}
.auth-form{display:grid;gap:14px}
.tabs{display:flex;gap:4px;background:var(--bg);padding:4px;border-radius:10px}
.tab{flex:1;border:0;background:transparent;padding:8px;border-radius:7px;font-weight:600;color:var(--muted)}
.tab.active{background:#fff;color:var(--ink);box-shadow:0 1px 3px rgba(0,0,0,.08)}

/* shell */
.topbar{position:sticky;top:0;z-index:10;display:flex;align-items:center;gap:12px;padding:12px 24px;background:rgba(245,243,238,.94);backdrop-filter:blur(6px);border-bottom:1px solid var(--line)}
.brand{font:700 17px var(--head);color:var(--primary);display:flex;align-items:center;gap:8px;white-space:nowrap}
.logo{display:grid;place-items:center;width:30px;height:30px;border-radius:9px;background:var(--primary);color:#fff;font-size:18px}
.search{flex:1;max-width:460px}
.topbar select{width:auto}
.user{margin-left:auto;display:flex;align-items:center;gap:8px;color:var(--muted);font-size:13px}
.layout{display:grid;grid-template-columns:260px 1fr;gap:28px;max-width:1240px;margin:0 auto;padding:24px}
.sidebar{position:sticky;top:76px;align-self:start;display:grid;gap:6px;max-height:calc(100vh - 92px);overflow:auto;padding-right:4px}
.sidebar h2{font-size:12px;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);margin:16px 0 4px}
.tree{display:grid;gap:2px}
.nav-item{display:flex;justify-content:space-between;align-items:center;gap:8px;width:100%;text-align:left;border:0;background:transparent;padding:7px 10px 7px calc(10px + var(--d,0)*16px);border-radius:8px}
.nav-item:hover{background:rgba(47,111,98,.07)}
.nav-item.active{background:var(--sel);color:var(--primary);font-weight:600}
.nav-item.all{font-weight:600}
.count{font-size:12px;color:var(--muted);background:#ece9e0;border-radius:99px;padding:0 8px;min-width:22px;text-align:center}
.active .count{background:#fff;color:var(--primary)}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chip{border:1px solid var(--line);background:#fff;border-radius:99px;padding:4px 10px;font-size:13px;display:inline-flex;gap:6px;align-items:center}
.chip.active{background:var(--sel);border-color:var(--primary);color:var(--primary);font-weight:600}
.manage{margin-top:10px}
.summary{display:flex;flex-wrap:wrap;align-items:center;gap:10px;margin-bottom:16px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(290px,1fr));gap:16px}
.card{display:flex;gap:14px;text-align:left;background:var(--surface);border:1px solid var(--line);border-radius:var(--r);padding:10px;transition:transform .15s,box-shadow .15s,border-color .15s}
.card:hover{transform:translateY(-2px);box-shadow:0 8px 20px rgba(30,42,45,.08);border-color:#c9d6d1}
.thumb{flex:0 0 96px;height:96px;border-radius:9px;background:var(--sel);overflow:hidden;display:grid;place-items:center;font:700 34px var(--head);color:var(--primary)}
.thumb img,.detail-img img{width:100%;height:100%;object-fit:cover;display:block}
.meta{min-width:0;display:grid;align-content:center;gap:5px}
.meta h3{font-size:16px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.path{margin:0;color:var(--primary);font-size:13px;font-weight:500}
.path.big{font-size:16px}
.tag{justify-self:start;background:#fbefd9;color:#8a5a0e;border-radius:6px;padding:1px 8px;font-size:12px;font-weight:600}
.empty{text-align:center;padding:64px 16px;color:var(--muted);display:grid;gap:14px;justify-items:center;border:1px dashed var(--line);border-radius:var(--r)}

/* modal */
.overlay{position:fixed;inset:0;z-index:50;background:rgba(30,42,45,.45);display:grid;place-items:center;padding:16px;overflow:auto}
.modal{background:var(--surface);border-radius:16px;width:min(520px,100%);max-height:calc(100vh - 32px);overflow:auto;box-shadow:0 20px 60px rgba(0,0,0,.25)}
.modal.wide{width:min(760px,100%)}
.modal-head{display:flex;justify-content:space-between;align-items:center;padding:16px 20px;border-bottom:1px solid var(--line);position:sticky;top:0;background:var(--surface);z-index:1}
.modal-head h2{font-size:18px}
.form,.manage,.detail{padding:20px}
.form{display:grid;gap:14px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.preview{display:flex;align-items:center;gap:12px;margin-top:-6px}
.preview img{width:96px;height:96px;object-fit:cover;border-radius:9px;border:1px solid var(--line)}
.actions{display:flex;align-items:center;gap:8px;margin-top:6px}.spacer{flex:1}
.detail{display:grid;grid-template-columns:260px 1fr;gap:22px}
.detail-img{aspect-ratio:1;border-radius:12px;background:var(--sel);overflow:hidden;display:grid;place-items:center;font:700 72px var(--head);color:var(--primary)}
.detail-info{display:grid;gap:12px;align-content:start}
.desc{margin:0;white-space:pre-wrap}
.manage{display:grid;grid-template-columns:1.3fr 1fr;gap:28px}
.manage h3{font-size:16px;margin-bottom:6px}
.inline-add{display:flex;gap:8px;margin:10px 0}
.list{list-style:none;margin:0;padding:0;display:grid;gap:2px}
.list li{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:5px 6px 5px calc(6px + var(--d,0)*18px);border-radius:8px}
.list li:hover{background:var(--bg)}
.row-actions{display:flex;gap:2px;flex-wrap:wrap;justify-content:flex-end}
#toast{position:fixed;left:50%;bottom:24px;transform:translate(-50%,20px);background:var(--ink);color:#fff;padding:10px 18px;border-radius:10px;opacity:0;pointer-events:none;transition:.25s;z-index:100;max-width:90vw}
#toast.show{opacity:1;transform:translate(-50%,0)}#toast.error{background:var(--danger)}

/* mobile */
@media(max-width:820px){
 .auth{grid-template-columns:1fr;gap:24px;padding:24px 16px}
 .topbar{flex-wrap:wrap;padding:10px 16px}.search{order:5;flex:1 1 100%;max-width:none}.user span{display:none}
 .layout{grid-template-columns:1fr;gap:14px;padding:14px 16px}
 .sidebar{position:static;max-height:none;display:flex;gap:8px;overflow-x:auto;padding-bottom:6px;align-items:center;-webkit-overflow-scrolling:touch}
 .sidebar h2{display:none}.tree,.chips{display:flex;flex-wrap:nowrap;gap:8px}
 .sidebar .nav-item,.sidebar .chip{flex:0 0 auto;width:auto;border:1px solid var(--line);background:#fff;border-radius:99px;padding:6px 12px;white-space:nowrap}
 .sidebar .nav-item.active,.sidebar .chip.active{background:var(--sel);border-color:var(--primary)}
 .manage.btn,.sidebar .manage{flex:0 0 auto}
 .grid{grid-template-columns:1fr}
 .detail,.manage,.row{grid-template-columns:1fr}.detail-img{max-width:280px}
}
.dialog{z-index:80;background:rgba(30,42,45,.5)}
.small-modal{width:min(380px,100%);padding:20px;display:grid;gap:14px}
.dialog-msg{margin:0;white-space:pre-line}

html{background:#F5F3EE}
</style>
<div id="app"></div>
<div id="modal-host"></div>
<script>
/* 도메인 계층: 순수 도메인 모델 (UI/저장소 세부사항 없음) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  FMS.SCHEMA_VERSION = 2;
  FMS.MAX_LOCATION_DEPTH = 3; // 방 > 가구 > 서랍/선반/상자
  FMS.uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2, 8);

  FMS.models = {
    user: (username, passHash, salt) => ({ id: FMS.uid(), username, passHash, salt, createdAt: Date.now() }),
    location: (name, parentId = null) => ({ id: FMS.uid(), name, parentId }),
    category: (name) => ({ id: FMS.uid(), name }),
    item: (f) => {
      const now = Date.now();
      return {
        id: FMS.uid(),
        name: f.name.trim(),
        description: (f.description || '').trim(),
        imageData: f.imageData || null,
        locationId: f.locationId || null,
        categoryId: f.categoryId || null,
        createdAt: now,
        updatedAt: now,
      };
    },
    emptySpace: () => ({ schemaVersion: FMS.SCHEMA_VERSION, locations: [], categories: [], items: [] }),
  };
})(window);

/* 영속성 어댑터: 사용자별 키 격리, JSON 직렬화, schemaVersion 마이그레이션 */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const isDev = location.protocol === 'file:' || ['localhost', '127.0.0.1', ''].includes(location.hostname);
  const PREFIX = isDev ? 'fms_dev_' : 'fms_prod_';
  const K = { users: PREFIX + 'users', session: PREFIX + 'session', space: (id) => PREFIX + 'space_' + id };

  function read(key, fallback) {
    try {
      const raw = localStorage.getItem(key);
      return raw ? JSON.parse(raw) : fallback;
    } catch (e) { return fallback; }
  }
  function write(key, value) {
    try { localStorage.setItem(key, JSON.stringify(value)); return { ok: true }; }
    catch (e) {
      const quota = e && (e.name === 'QuotaExceededError' || e.code === 22);
      return { ok: false, error: quota ? '저장 공간(약 5MB)이 부족합니다. 사진을 지우거나 물건을 정리해 주세요.' : '저장에 실패했습니다.' };
    }
  }

  // 구버전 데이터 → 현재 스키마 (하위 호환)
  function migrate(data) {
    const d = data && typeof data === 'object' ? data : FMS.models.emptySpace();
    d.locations = Array.isArray(d.locations) ? d.locations : [];
    d.categories = Array.isArray(d.categories) ? d.categories : [];
    d.items = Array.isArray(d.items) ? d.items : [];
    if (!d.schemaVersion || d.schemaVersion < 2) {
      d.items.forEach((it) => {
        it.updatedAt = it.updatedAt || it.createdAt || Date.now();
        it.createdAt = it.createdAt || it.updatedAt;
        it.description = it.description || '';
        it.imageData = it.imageData || null;
        it.locationId = it.locationId || null;
        it.categoryId = it.categoryId || null;
      });
    }
    d.schemaVersion = FMS.SCHEMA_VERSION;
    return d;
  }

  FMS.storage = {
    prefix: PREFIX,
    migrate,
    getUsers: () => read(K.users, []),
    saveUsers: (users) => write(K.users, users),
    getSession: () => read(K.session, null),
    setSession: (userId) => write(K.session, userId),
    clearSession: () => { try { localStorage.removeItem(K.session); } catch (e) {} },
    loadSpace: (userId) => migrate(read(K.space(userId), null)),
    saveSpace: (userId, space) => write(K.space(userId), space),
  };
})(window);

/* 애플리케이션 계층: 화면 전환 및 전역 상태 관리 */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const defaults = () => ({ q: '', locationId: '', categoryId: '', sort: 'recent' });
  let S = { user: null, space: null, filters: defaults(), modal: null };
  const subs = [];
  const notify = () => subs.forEach((f) => f(S));

  FMS.state = {
    get: () => S,
    subscribe: (f) => subs.push(f),
    set(p) { S = Object.assign({}, S, p); notify(); },
    setFilters(p) { S = Object.assign({}, S, { filters: Object.assign({}, S.filters, p) }); notify(); },
    resetFilters() { S = Object.assign({}, S, { filters: Object.assign(defaults(), { sort: S.filters.sort }) }); notify(); },
    openModal(m) { this.set({ modal: m }); },
    closeModal() { this.set({ modal: null }); },
    login(user) {
      FMS.storage.setSession(user.id);
      this.set({ user, space: FMS.storage.loadSpace(user.id), filters: defaults(), modal: null });
    },
    logout() {
      FMS.storage.clearSession();
      this.set({ user: null, space: null, filters: defaults(), modal: null });
    },
    // 서비스가 space를 수정한 뒤 호출. 저장 실패 시 저장된 상태로 롤백.
    commit() {
      const r = FMS.storage.saveSpace(S.user.id, S.space);
      if (!r.ok) S = Object.assign({}, S, { space: FMS.storage.loadSpace(S.user.id) });
      notify();
      return r;
    },
  };
})(window);

/* 인증/공간 서비스 (FR-09): 비밀번호 단방향 해시, 사용자별 공간 격리 */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const hex = (buf) => Array.from(new Uint8Array(buf)).map((b) => b.toString(16).padStart(2, '0')).join('');

  async function hash(password, salt) {
    const text = salt + ':' + password;
    if (g.crypto && g.crypto.subtle) {
      return hex(await g.crypto.subtle.digest('SHA-256', new TextEncoder().encode(text)));
    }
    let h = 2166136261; // 대체: FNV-1a (보안 컨텍스트가 아닐 때)
    for (let i = 0; i < text.length; i++) { h ^= text.charCodeAt(i); h = Math.imul(h, 16777619); }
    return 'f' + (h >>> 0).toString(16);
  }
  const newSalt = () => hex(g.crypto.getRandomValues(new Uint8Array(8)));

  FMS.auth = {
    restoreSession() {
      const id = FMS.storage.getSession();
      const user = id && FMS.storage.getUsers().find((u) => u.id === id);
      if (user) FMS.state.login(user);
    },
    async register(username, password) {
      username = (username || '').trim();
      if (username.length < 2) return { ok: false, error: '아이디는 2자 이상이어야 합니다.' };
      if ((password || '').length < 4) return { ok: false, error: '비밀번호는 4자 이상이어야 합니다.' };
      const users = FMS.storage.getUsers();
      if (users.some((u) => u.username.toLowerCase() === username.toLowerCase()))
        return { ok: false, error: '이미 사용 중인 아이디입니다.' };
      const salt = newSalt();
      const user = FMS.models.user(username, await hash(password, salt), salt);
      users.push(user);
      const space = FMS.models.emptySpace();
      FMS.spaces.seed(space);
      const r1 = FMS.storage.saveUsers(users);
      const r2 = r1.ok && FMS.storage.saveSpace(user.id, space);
      if (!r1.ok || !r2.ok) return { ok: false, error: (r1.ok ? r2 : r1).error };
      FMS.state.login(user);
      return { ok: true };
    },
    async login(username, password) {
      const u = FMS.storage.getUsers().find((x) => x.username.toLowerCase() === (username || '').trim().toLowerCase());
      if (!u || (await hash(password || '', u.salt)) !== u.passHash)
        return { ok: false, error: '아이디 또는 비밀번호가 올바르지 않습니다.' };
      FMS.state.login(u);
      return { ok: true };
    },
    logout: () => FMS.state.logout(),
  };
})(window);

/* 계층형 보관 공간 & 카테고리 서비스 (FR-05, FR-06) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const st = () => FMS.state.get().space;
  const fin = () => { const r = FMS.state.commit(); return r.ok ? { ok: true } : { ok: false, error: r.error }; };
  const dup = (list, name, parentId, exceptId) =>
    list.some((x) => x.id !== exceptId && (x.parentId || null) === (parentId || null) && x.name.toLowerCase() === name.toLowerCase());
  const clean = (n) => (n || '').trim();

  const S = (FMS.spaces = {
    seed(space) {
      const add = (n, p) => { const l = FMS.models.location(n, p); space.locations.push(l); return l.id; };
      const living = add('거실'), bed = add('침실'), work = add('작업방'), entry = add('현관');
      add('소파 서랍', living); const closet = add('옷장', bed); add('2단 서랍', closet);
      add('선반', work); add('트레이', entry);
      ['의류', '전자기기', '서류', '생활용품'].forEach((n) => space.categories.push(FMS.models.category(n)));
    },
    depth(space, id) { let d = 0, cur = space.locations.find((l) => l.id === id); while (cur) { d++; cur = space.locations.find((l) => l.id === cur.parentId); } return d; },
    path(space, id) {
      const parts = []; let cur = space.locations.find((l) => l.id === id);
      while (cur) { parts.unshift(cur.name); cur = space.locations.find((l) => l.id === cur.parentId); }
      return parts.join(' > ');
    },
    children: (space, id) => space.locations.filter((l) => (l.parentId || null) === (id || null)),
    descendantIds(space, id) {
      const out = [id]; S.children(space, id).forEach((c) => out.push(...S.descendantIds(space, c.id))); return out;
    },
    // 트리를 깊이 우선 순서로 평탄화 [{loc, depth}]
    flatten(space) {
      const out = []; const walk = (pid, d) => S.children(space, pid).forEach((l) => { out.push({ loc: l, depth: d }); walk(l.id, d + 1); });
      walk(null, 1); return out;
    },
    addLocation(name, parentId) {
      const space = st(); name = clean(name);
      if (!name) return { ok: false, error: '장소 이름을 입력해 주세요.' };
      if (parentId && S.depth(space, parentId) >= FMS.MAX_LOCATION_DEPTH) return { ok: false, error: '장소는 최대 3단계(방 > 가구 > 서랍)까지 만들 수 있습니다.' };
      if (dup(space.locations, name, parentId)) return { ok: false, error: '같은 위치에 이미 있는 이름입니다.' };
      const l = FMS.models.location(name, parentId || null); space.locations.push(l);
      const r = fin(); return r.ok ? { ok: true, id: l.id } : r;
    },
    renameLocation(id, name) {
      const space = st(); name = clean(name); const l = space.locations.find((x) => x.id === id);
      if (!l || !name) return { ok: false, error: '이름을 입력해 주세요.' };
      if (dup(space.locations, name, l.parentId, id)) return { ok: false, error: '같은 위치에 이미 있는 이름입니다.' };
      l.name = name; return fin();
    },
    deleteLocation(id) {
      const space = st();
      if (S.children(space, id).length) return { ok: false, error: '하위 장소가 있어 삭제할 수 없습니다. 먼저 하위 장소를 정리해 주세요.' };
      const n = space.items.filter((i) => i.locationId === id).length;
      if (n) return { ok: false, error: `이 장소에 물건이 ${n}개 있어 삭제할 수 없습니다. 먼저 다른 장소로 옮겨 주세요.` };
      space.locations = space.locations.filter((l) => l.id !== id); return fin();
    },
    addCategory(name) {
      const space = st(); name = clean(name);
      if (!name) return { ok: false, error: '카테고리 이름을 입력해 주세요.' };
      if (space.categories.some((c) => c.name.toLowerCase() === name.toLowerCase())) return { ok: false, error: '이미 있는 카테고리입니다.' };
      const c = FMS.models.category(name); space.categories.push(c);
      const r = fin(); return r.ok ? { ok: true, id: c.id } : r;
    },
    renameCategory(id, name) {
      const space = st(); name = clean(name); const c = space.categories.find((x) => x.id === id);
      if (!c || !name) return { ok: false, error: '이름을 입력해 주세요.' };
      if (space.categories.some((x) => x.id !== id && x.name.toLowerCase() === name.toLowerCase())) return { ok: false, error: '이미 있는 카테고리입니다.' };
      c.name = name; return fin();
    },
    deleteCategory(id) {
      const space = st();
      space.items.forEach((i) => { if (i.categoryId === id) i.categoryId = null; });
      space.categories = space.categories.filter((c) => c.id !== id); return fin();
    },
  });
})(window);

/* 물건 생명주기 처리 서비스 (FR-01 ~ FR-04) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const ALLOWED = ['image/jpeg', 'image/png', 'image/webp'];
  const MAX_BYTES = 5 * 1024 * 1024; // DC-02
  const st = () => FMS.state.get().space;
  const fin = (extra) => { const r = FMS.state.commit(); return r.ok ? Object.assign({ ok: true }, extra) : { ok: false, error: r.error }; };

  function validate(f) {
    const space = st();
    if (!f.name || !f.name.trim()) return '물건 이름은 필수입니다.';
    if (f.name.trim().length > 60) return '물건 이름은 60자 이하로 입력해 주세요.';
    if (f.locationId && !space.locations.some((l) => l.id === f.locationId)) return '존재하지 않는 보관 장소입니다.';
    if (f.categoryId && !space.categories.some((c) => c.id === f.categoryId)) return '존재하지 않는 카테고리입니다.';
    return null;
  }

  FMS.items = {
    validateImage(file) {
      if (!ALLOWED.includes(file.type)) return 'JPG, PNG, WebP 형식의 이미지만 등록할 수 있습니다.';
      if (file.size > MAX_BYTES) return '이미지는 파일당 5MB 이하여야 합니다.';
      return null;
    },
    // localStorage 용량 한계 대응: 긴 변 640px, JPEG 압축
    compressImage(file) {
      return new Promise((resolve, reject) => {
        const url = URL.createObjectURL(file); const img = new Image();
        img.onload = () => {
          const s = Math.min(1, 640 / Math.max(img.width, img.height));
          const c = document.createElement('canvas'); c.width = Math.round(img.width * s); c.height = Math.round(img.height * s);
          const ctx = c.getContext('2d'); ctx.fillStyle = '#fff'; ctx.fillRect(0, 0, c.width, c.height); ctx.drawImage(img, 0, 0, c.width, c.height);
          URL.revokeObjectURL(url); resolve(c.toDataURL('image/jpeg', 0.75));
        };
        img.onerror = () => { URL.revokeObjectURL(url); reject(new Error('이미지를 읽을 수 없습니다.')); };
        img.src = url;
      });
    },
    create(f) {
      const err = validate(f); if (err) return { ok: false, error: err };
      const item = FMS.models.item(f); st().items.unshift(item); return fin({ item });
    },
    update(id, f) {
      const err = validate(f); if (err) return { ok: false, error: err };
      const it = st().items.find((i) => i.id === id); if (!it) return { ok: false, error: '물건을 찾을 수 없습니다.' };
      Object.assign(it, { name: f.name.trim(), description: (f.description || '').trim(), imageData: f.imageData || null, locationId: f.locationId || null, categoryId: f.categoryId || null, updatedAt: Date.now() });
      return fin({ item: it });
    },
    move(id, locationId) {
      const it = st().items.find((i) => i.id === id); if (!it) return { ok: false, error: '물건을 찾을 수 없습니다.' };
      it.locationId = locationId || null; it.updatedAt = Date.now(); return fin();
    },
    remove(id) { const s = st(); s.items = s.items.filter((i) => i.id !== id); return fin(); },
  };
})(window);

/* 다중 조건 검색·필터링 서비스 (FR-07, FR-08) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  FMS.search = {
    query(space, f) {
      const q = (f.q || '').trim().toLowerCase();
      const locIds = f.locationId ? FMS.spaces.descendantIds(space, f.locationId) : null;
      let out = space.items.filter((it) =>
        (!q || it.name.toLowerCase().includes(q) || (it.description || '').toLowerCase().includes(q)) &&
        (!locIds || locIds.includes(it.locationId)) &&
        (!f.categoryId || it.categoryId === f.categoryId));
      const sorters = {
        recent: (a, b) => b.updatedAt - a.updatedAt,
        oldest: (a, b) => a.createdAt - b.createdAt,
        name: (a, b) => a.name.localeCompare(b.name, 'ko'),
      };
      return out.sort(sorters[f.sort] || sorters.recent);
    },
    countsByLocation(space) {
      const direct = {}; space.items.forEach((i) => { if (i.locationId) direct[i.locationId] = (direct[i.locationId] || 0) + 1; });
      const total = {}; space.locations.forEach((l) => { total[l.id] = FMS.spaces.descendantIds(space, l.id).reduce((s, id) => s + (direct[id] || 0), 0); });
      return total;
    },
    countsByCategory(space) {
      const c = {}; space.items.forEach((i) => { if (i.categoryId) c[i.categoryId] = (c[i.categoryId] || 0) + 1; }); return c;
    },
  };
})(window);

/* UI 공용 헬퍼 (DOM 생성, 토스트) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  FMS.ui = FMS.ui || {};
  FMS.ui.el = function (tag, attrs, ...kids) {
    const n = document.createElement(tag);
    attrs = attrs || {};
    for (const [k, v] of Object.entries(attrs)) {
      if (v == null || v === false || k === 'value') continue;
      if (k === 'class') n.className = v;
      else if (k.startsWith('on')) n.addEventListener(k.slice(2), v);
      else if (['checked', 'disabled', 'selected', 'hidden'].includes(k)) n[k] = v;
      else n.setAttribute(k, v === true ? '' : v);
    }
    for (const c of kids.flat(Infinity)) { if (c == null || c === false) continue; n.append(c.nodeType ? c : document.createTextNode(String(c))); }
    if (attrs.value != null) n.value = attrs.value; // select는 option 추가 후 값 설정
    return n;
  };
  FMS.ui.clear = (n) => { while (n.firstChild) n.removeChild(n.firstChild); };
  let timer;
  FMS.ui.toast = (msg, kind) => {
    let t = document.getElementById('toast');
    if (!t) { t = FMS.ui.el('div', { id: 'toast', role: 'status' }); document.body.append(t); }
    t.textContent = msg; t.className = 'show ' + (kind || '');
    clearTimeout(timer); timer = setTimeout(() => (t.className = ''), 3200);
  };
  // 페이지 내부 확인/입력 대화상자 (Promise 반환)
  FMS.ui.dialog = function (msg, o) {
    o = o || {}; const el = FMS.ui.el;
    return new Promise((resolve) => {
      let ov;
      const done = (v) => { ov.remove(); resolve(v); };
      const inp = o.input ? el('input', { type: 'text', value: o.def || '', maxlength: 30, 'aria-label': msg }) : null;
      const ok = el('button', { class: 'btn ' + (o.danger ? 'danger' : 'primary'), onclick: () => done(inp ? inp.value : true) }, o.okLabel || '확인');
      ov = el('div', { class: 'overlay dialog', onmousedown: (e) => { if (e.target === ov) done(inp ? null : false); },
        onkeydown: (e) => { if (e.key === 'Escape') { e.stopPropagation(); done(inp ? null : false); } if (e.key === 'Enter' && inp) done(inp.value); } },
        el('div', { class: 'modal small-modal', role: 'alertdialog', 'aria-modal': 'true' },
          el('p', { class: 'dialog-msg' }, msg), inp,
          el('div', { class: 'actions' }, el('span', { class: 'spacer' }), el('button', { class: 'btn ghost', onclick: () => done(inp ? null : false) }, '취소'), ok)));
      document.body.append(ov); (inp || ok).focus();
    });
  };
  FMS.ui.confirm = (msg, o) => FMS.ui.dialog(msg, Object.assign({ danger: true, okLabel: '삭제' }, o));
  FMS.ui.prompt = (msg, def) => FMS.ui.dialog(msg, { input: true, def, okLabel: '확인' });
  FMS.ui.fail = (r) => { if (r && !r.ok) FMS.ui.toast(r.error, 'error'); return r && r.ok; };
})(window);

/* 인증·세션 화면 (FR-09) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const { el } = FMS.ui;
  FMS.ui.authView = {
    mount(root) {
      let mode = 'login';
      const err = el('p', { class: 'form-error', role: 'alert' });
      const user = el('input', { type: 'text', autocomplete: 'username', placeholder: '아이디', required: true });
      const pass = el('input', { type: 'password', autocomplete: 'current-password', placeholder: '비밀번호', required: true });
      const submit = el('button', { class: 'btn primary block', type: 'submit' }, '로그인');
      const tabs = ['login', 'register'].map((m) =>
        el('button', { type: 'button', class: 'tab', onclick: () => { mode = m; sync(); } }, m === 'login' ? '로그인' : '회원가입'));
      function sync() {
        tabs.forEach((t, i) => t.classList.toggle('active', (i === 0) === (mode === 'login')));
        submit.textContent = mode === 'login' ? '로그인' : '내 공간 만들기';
        pass.setAttribute('autocomplete', mode === 'login' ? 'current-password' : 'new-password');
        err.textContent = '';
      }
      const form = el('form', { class: 'auth-form', onsubmit: async (e) => {
        e.preventDefault(); submit.disabled = true;
        const r = mode === 'login' ? await FMS.auth.login(user.value, pass.value) : await FMS.auth.register(user.value, pass.value);
        submit.disabled = false; if (!r.ok) err.textContent = r.error;
      } }, el('div', { class: 'tabs' }, tabs), el('label', {}, '아이디', user), el('label', {}, '비밀번호', pass), err, submit);
      FMS.ui.clear(root);
      root.append(el('main', { class: 'auth' },
        el('section', { class: 'auth-hero' },
          el('p', { class: 'eyebrow' }, 'Find My Stuff'),
          el('h1', {}, '어디에 뒀더라?', el('br'), '이제 바로 찾으세요.'),
          el('p', { class: 'lead' }, '물건의 사진과 보관 위치(침실 > 옷장 > 2단 서랍)를 기록해 두고, 이름 검색 한 번으로 찾아보세요.'),
          el('ul', { class: 'points' }, el('li', {}, '방 · 가구 · 서랍까지 계층형 위치 관리'), el('li', {}, '이름·설명 실시간 검색, 장소·카테고리 필터'), el('li', {}, '데이터는 이 브라우저에만 저장됩니다'))),
        el('section', { class: 'auth-card' }, form)));
      sync();
    },
  };
})(window);

/* 물건 조회·검색·필터 화면 (FR-02, FR-07, FR-08) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const { el, clear } = FMS.ui; let aside, main;

  FMS.ui.itemListView = {
    mount(root) {
      const S = () => FMS.state.get();
      const search = el('input', { type: 'search', class: 'search', placeholder: '물건 이름·설명 검색', 'aria-label': '물건 검색', value: S().filters.q,
        oninput: (e) => FMS.state.setFilters({ q: e.target.value }) });
      const sort = el('select', { 'aria-label': '정렬', value: S().filters.sort, onchange: (e) => FMS.state.setFilters({ sort: e.target.value }) },
        el('option', { value: 'recent' }, '최근 수정순'), el('option', { value: 'oldest' }, '등록 오래된순'), el('option', { value: 'name' }, '이름순'));
      aside = el('aside', { class: 'sidebar' });
      main = el('section', { class: 'content', 'aria-live': 'polite' });
      clear(root);
      root.append(
        el('header', { class: 'topbar' },
          el('div', { class: 'brand' }, el('span', { class: 'logo', 'aria-hidden': 'true' }, '⌕'), 'Find My Stuff'),
          search,
          el('button', { class: 'btn primary', onclick: () => FMS.state.openModal({ type: 'form' }) }, '+ 물건 등록'),
          sort,
          el('div', { class: 'user' }, el('span', {}, S().user.username), el('button', { class: 'btn ghost small', onclick: FMS.auth.logout }, '로그아웃'))),
        el('div', { class: 'layout' }, aside, main));
    },
    update() {
      const { space, filters: f } = FMS.state.get();
      const locCount = FMS.search.countsByLocation(space), catCount = FMS.search.countsByCategory(space);
      const noFilter = !f.locationId && !f.categoryId && !f.q;
      clear(aside);
      aside.append(
        el('button', { class: 'nav-item all' + (!f.locationId && !f.categoryId ? ' active' : ''), onclick: () => FMS.state.setFilters({ locationId: '', categoryId: '' }) },
          '전체 물건', el('span', { class: 'count' }, space.items.length)),
        el('h2', {}, '보관 장소'),
        el('div', { class: 'tree' }, FMS.spaces.flatten(space).map(({ loc, depth }) =>
          el('button', { class: 'nav-item' + (f.locationId === loc.id ? ' active' : ''), style: `--d:${depth - 1}`, onclick: () => FMS.state.setFilters({ locationId: f.locationId === loc.id ? '' : loc.id }) },
            loc.name, el('span', { class: 'count' }, locCount[loc.id] || 0)))),
        el('h2', {}, '카테고리'),
        el('div', { class: 'chips' }, space.categories.map((c) =>
          el('button', { class: 'chip' + (f.categoryId === c.id ? ' active' : ''), onclick: () => FMS.state.setFilters({ categoryId: f.categoryId === c.id ? '' : c.id }) },
            c.name, el('span', { class: 'count' }, catCount[c.id] || 0)))),
        el('button', { class: 'btn ghost small manage', onclick: () => FMS.state.openModal({ type: 'manage' }) }, '장소·카테고리 관리'));

      const list = FMS.search.query(space, f);
      clear(main);
      const crumbs = [];
      if (f.locationId) crumbs.push('장소: ' + FMS.spaces.path(space, f.locationId));
      if (f.categoryId) { const c = space.categories.find((x) => x.id === f.categoryId); if (c) crumbs.push('카테고리: ' + c.name); }
      if (f.q.trim()) crumbs.push('검색: “' + f.q.trim() + '”');
      main.append(el('div', { class: 'summary' }, el('strong', {}, list.length + '개의 물건'), crumbs.length ? el('span', { class: 'muted' }, crumbs.join(' · ')) : null,
        crumbs.length ? el('button', { class: 'btn ghost small', onclick: () => FMS.state.resetFilters() }, '필터 초기화') : null));
      if (!list.length) {
        main.append(el('div', { class: 'empty' },
          el('p', {}, space.items.length ? '조건에 맞는 물건이 없습니다.' : '아직 등록한 물건이 없습니다.'),
          space.items.length ? null : el('button', { class: 'btn primary', onclick: () => FMS.state.openModal({ type: 'form' }) }, '+ 첫 물건 등록하기')));
        return;
      }
      main.append(el('div', { class: 'grid' }, list.map((it) => {
        const cat = space.categories.find((c) => c.id === it.categoryId);
        return el('button', { class: 'card', onclick: () => FMS.state.openModal({ type: 'detail', itemId: it.id }) },
          el('div', { class: 'thumb' }, it.imageData ? el('img', { src: it.imageData, alt: it.name, loading: 'lazy' }) : el('span', { 'aria-hidden': 'true' }, it.name.slice(0, 1))),
          el('div', { class: 'meta' },
            el('h3', {}, it.name),
            el('p', { class: 'path' }, it.locationId ? '📍 ' + FMS.spaces.path(space, it.locationId) : '📍 위치 미지정'),
            cat ? el('span', { class: 'tag' }, cat.name) : null));
      })));
    },
  };
})(window);

/* 물건 등록·수정·상세·삭제 확인 화면 (FR-01 ~ FR-04) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const { el, clear } = FMS.ui;
  const close = () => FMS.state.closeModal();
  const frame = (title, body, wide) => {
    const ov = el('div', { class: 'overlay', onmousedown: (e) => { if (e.target === ov) close(); } },
      el('div', { class: 'modal' + (wide ? ' wide' : ''), role: 'dialog', 'aria-modal': 'true', 'aria-label': title },
        el('div', { class: 'modal-head' }, el('h2', {}, title), el('button', { class: 'icon-btn', 'aria-label': '닫기', onclick: close }, '✕')), body));
    return ov;
  };
  const locationOptions = (space, emptyLabel) => [el('option', { value: '' }, emptyLabel),
    ...FMS.spaces.flatten(space).map(({ loc }) => el('option', { value: loc.id }, FMS.spaces.path(space, loc.id)))];
  const confirmDelete = (it) => FMS.ui.confirm(`'${it.name}' 물건을 삭제할까요?\n삭제하면 되돌릴 수 없습니다.`);

  FMS.ui.itemFormView = {
    renderForm(host, { itemId }) {
      const { space } = FMS.state.get();
      const item = itemId ? space.items.find((i) => i.id === itemId) : null;
      let imageData = item ? item.imageData : null;
      const err = el('p', { class: 'form-error', role: 'alert' });
      const name = el('input', { type: 'text', maxlength: 60, placeholder: '예: 흰색 운동화', value: item ? item.name : '', required: true });
      const desc = el('textarea', { rows: 3, placeholder: '색상, 크기, 특징 등', value: item ? item.description : '' });
      const preview = el('div', { class: 'preview' });
      const drawPreview = () => {
        clear(preview);
        if (imageData) preview.append(el('img', { src: imageData, alt: '미리보기' }), el('button', { type: 'button', class: 'btn ghost small', onclick: () => { imageData = null; drawPreview(); } }, '사진 삭제'));
        else preview.append(el('span', { class: 'muted' }, 'JPG/PNG/WEBP · 5MB 이하'));
      };
      const file = el('input', { type: 'file', accept: 'image/jpeg,image/png,image/webp', onchange: async () => {
        const f = file.files[0]; if (!f) return;
        const e = FMS.items.validateImage(f); if (e) { err.textContent = e; file.value = ''; return; }
        try { imageData = await FMS.items.compressImage(f); err.textContent = ''; drawPreview(); } catch (x) { err.textContent = x.message; }
      } });
      drawPreview();
      const loc = el('select', { value: item ? item.locationId || '' : '' }, locationOptions(space, '위치 미지정'));
      const cat = el('select', { value: item ? item.categoryId || '' : '' }, el('option', { value: '' }, '카테고리 없음'), space.categories.map((c) => el('option', { value: c.id }, c.name)));
      const newCat = el('input', { type: 'text', placeholder: '새 카테고리 이름 (선택)', maxlength: 20 });
      const form = el('form', { class: 'form', onsubmit: (e) => {
        e.preventDefault(); let categoryId = cat.value;
        if (newCat.value.trim()) { const r = FMS.spaces.addCategory(newCat.value); if (!r.ok) { err.textContent = r.error; return; } categoryId = r.id; }
        const data = { name: name.value, description: desc.value, imageData, locationId: loc.value, categoryId };
        const r = item ? FMS.items.update(item.id, data) : FMS.items.create(data);
        if (!r.ok) { err.textContent = r.error; return; }
        FMS.ui.toast(item ? '수정했습니다.' : '물건을 등록했습니다.');
        close();
      } },
        el('label', {}, '물건 이름 *', name), el('label', {}, '상세 설명', desc),
        el('label', {}, '사진', file), preview,
        el('div', { class: 'row' }, el('label', {}, '보관 장소', loc), el('label', {}, '카테고리', cat)),
        el('label', {}, '새 카테고리 추가', newCat), err,
        el('div', { class: 'actions' },
          item ? el('button', { type: 'button', class: 'btn danger', onclick: async () => { if (await confirmDelete(item) && FMS.ui.fail(FMS.items.remove(item.id))) { FMS.ui.toast('삭제했습니다.'); close(); } } }, '삭제') : null,
          el('span', { class: 'spacer' }),
          el('button', { type: 'button', class: 'btn ghost', onclick: close }, '취소'),
          el('button', { type: 'submit', class: 'btn primary' }, item ? '저장' : '등록')));
      clear(host); host.append(frame(item ? '물건 수정' : '물건 등록', form)); name.focus();
    },
    renderDetail(host, { itemId }) {
      const { space } = FMS.state.get();
      const it = space.items.find((i) => i.id === itemId);
      if (!it) { close(); return; }
      const cat = space.categories.find((c) => c.id === it.categoryId);
      const move = el('select', { 'aria-label': '위치 이동', value: it.locationId || '', onchange: (e) => { if (FMS.ui.fail(FMS.items.move(it.id, e.target.value))) FMS.ui.toast('위치를 이동했습니다.'); } }, locationOptions(space, '위치 미지정'));
      const body = el('div', { class: 'detail' },
        el('div', { class: 'detail-img' }, it.imageData ? el('img', { src: it.imageData, alt: it.name }) : el('span', { 'aria-hidden': 'true' }, it.name.slice(0, 1))),
        el('div', { class: 'detail-info' },
          el('p', { class: 'path big' }, it.locationId ? '📍 ' + FMS.spaces.path(space, it.locationId) : '📍 위치 미지정'),
          cat ? el('span', { class: 'tag' }, cat.name) : null,
          el('p', { class: 'desc' }, it.description || '설명이 없습니다.'),
          el('label', {}, '위치 이동', move),
          el('p', { class: 'muted small' }, '등록 ' + new Date(it.createdAt).toLocaleDateString('ko-KR') + ' · 수정 ' + new Date(it.updatedAt).toLocaleDateString('ko-KR')),
          el('div', { class: 'actions' },
            el('button', { class: 'btn danger', onclick: async () => { if (await confirmDelete(it) && FMS.ui.fail(FMS.items.remove(it.id))) { FMS.ui.toast('삭제했습니다.'); close(); } } }, '삭제'),
            el('span', { class: 'spacer' }),
            el('button', { class: 'btn primary', onclick: () => FMS.state.openModal({ type: 'form', itemId: it.id }) }, '수정'))));
      clear(host); host.append(frame(it.name, body, true));
    },
  };
})(window);

/* 보관 공간·카테고리 설정 화면 (FR-05, FR-06) */
(function (g) {
  const FMS = (g.FMS = g.FMS || {});
  const { el, clear } = FMS.ui;
  const run = (r) => FMS.ui.fail(r);

  FMS.ui.spaceCategoryView = {
    render(host) {
      const { space } = FMS.state.get();
      const close = () => FMS.state.closeModal();
      const addRoom = el('input', { type: 'text', placeholder: '새 방 이름 (예: 거실)', maxlength: 20 });
      const addCat = el('input', { type: 'text', placeholder: '새 카테고리 이름', maxlength: 20 });
      const ask = (msg, def) => FMS.ui.prompt(msg, def);
      const locRows = FMS.spaces.flatten(space).map(({ loc, depth }) => el('li', { style: `--d:${depth - 1}` },
        el('span', { class: 'name' }, loc.name),
        el('span', { class: 'row-actions' },
          depth < FMS.MAX_LOCATION_DEPTH ? el('button', { class: 'btn ghost small', onclick: async () => { const n = await ask(`'${loc.name}' 안에 만들 하위 장소 이름`, ''); if (n != null) run(FMS.spaces.addLocation(n, loc.id)); } }, '+ 하위') : null,
          el('button', { class: 'btn ghost small', onclick: async () => { const n = await ask('새 이름', loc.name); if (n != null) run(FMS.spaces.renameLocation(loc.id, n)); } }, '이름 변경'),
          el('button', { class: 'btn ghost small danger-text', onclick: async () => { if (await FMS.ui.confirm(`'${loc.name}' 장소를 삭제할까요?`)) run(FMS.spaces.deleteLocation(loc.id)); } }, '삭제'))));
      const catRows = space.categories.map((c) => el('li', {},
        el('span', { class: 'name' }, c.name),
        el('span', { class: 'row-actions' },
          el('button', { class: 'btn ghost small', onclick: async () => { const n = await ask('새 이름', c.name); if (n != null) run(FMS.spaces.renameCategory(c.id, n)); } }, '이름 변경'),
          el('button', { class: 'btn ghost small danger-text', onclick: async () => { if (await FMS.ui.confirm(`'${c.name}' 카테고리를 삭제할까요?\n이 카테고리의 물건은 '카테고리 없음'이 됩니다.`)) run(FMS.spaces.deleteCategory(c.id)); } }, '삭제'))));
      const body = el('div', { class: 'manage' },
        el('section', {}, el('h3', {}, '보관 장소'), el('p', { class: 'muted small' }, '방 > 가구 > 서랍/선반/상자 (최대 3단계)'),
          el('form', { class: 'inline-add', onsubmit: (e) => { e.preventDefault(); if (run(FMS.spaces.addLocation(addRoom.value, null))) addRoom.value = ''; } }, addRoom, el('button', { class: 'btn primary small' }, '방 추가')),
          el('ul', { class: 'list tree-list' }, locRows)),
        el('section', {}, el('h3', {}, '카테고리'),
          el('form', { class: 'inline-add', onsubmit: (e) => { e.preventDefault(); if (run(FMS.spaces.addCategory(addCat.value))) addCat.value = ''; } }, addCat, el('button', { class: 'btn primary small' }, '추가')),
          el('ul', { class: 'list' }, catRows)));
      clear(host);
      const ov = el('div', { class: 'overlay', onmousedown: (e) => { if (e.target === ov) close(); } },
        el('div', { class: 'modal wide', role: 'dialog', 'aria-modal': 'true', 'aria-label': '장소·카테고리 관리' },
          el('div', { class: 'modal-head' }, el('h2', {}, '장소·카테고리 관리'), el('button', { class: 'icon-btn', 'aria-label': '닫기', onclick: close }, '✕')), body));
      host.append(ov);
    },
  };
})(window);

/* 진입점: 상태 구독 → 화면 렌더링 */
(function (g) {
  const FMS = g.FMS; const root = document.getElementById('app'), host = document.getElementById('modal-host');
  let mounted = null, lastModal = null;

  function renderModal() {
    const m = FMS.state.get().modal;
    document.body.classList.toggle('modal-open', !!m);
    if (!m) { FMS.ui.clear(host); lastModal = null; return; }
    if (m.type === 'form' && lastModal === m) return; // 입력 중인 폼은 다시 그리지 않음
    lastModal = m;
    if (m.type === 'form') FMS.ui.itemFormView.renderForm(host, m);
    else if (m.type === 'detail') FMS.ui.itemFormView.renderDetail(host, m);
    else if (m.type === 'manage') FMS.ui.spaceCategoryView.render(host);
  }
  function render() {
    const s = FMS.state.get();
    if (!s.user) {
      if (mounted !== 'auth') { FMS.ui.authView.mount(root); mounted = 'auth'; }
      FMS.ui.clear(host); return;
    }
    if (mounted !== 'list') { FMS.ui.itemListView.mount(root); mounted = 'list'; }
    FMS.ui.itemListView.update(); renderModal();
  }
  document.addEventListener('keydown', (e) => { if (e.key === 'Escape' && FMS.state.get().modal) FMS.state.closeModal(); });
  FMS.state.subscribe(render);
  FMS.auth.restoreSession();
  render();
})(window);

</script>

</body></html>
