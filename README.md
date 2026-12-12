<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NEXUS-X V3</title>
<style>
  body { background: #0a0a0a; color: white; font-family: sans-serif; padding: 12px; }
  h1 { text-align: center; color: #00ff88; }
  .card { background: #1a1a1a; padding: 15px; border-radius: 15px; margin: 10px 0; cursor: pointer; border: 1px solid #333; }
  .card:active { border-color: #00ff88; }
  .menu { display: none; background: #111; padding: 12px; border-radius: 15px; margin: 10px 0; }
  input { width: 100%; padding: 10px; border-radius: 10px; border: none; margin: 5px 0; }
  button { background: #00ff88; border: none; padding: 10px 12px; border-radius: 10px; margin: 3px; font-weight: bold; }
  button.blue { background: #00aaff; color: white; }
  pre { background: black; padding: 10px; border-radius: 10px; white-space: pre-wrap; font-size: 12px; }
  .hasil { background: #1a1a1a; padding: 10px; border-radius: 10px; margin: 6px 0; }
  .hasil b { color: #00ff88; }
  .hasil a { color: #4da3ff; word-break: break-all; }
</style>
</head>
<body>

<h1>⚡ NEXUS-X V3</h1>
<p style="text-align:center; color:#aaa;">Cari SC Otomatis • Gampang di-CP</p>

<div class="card" onclick="buka('chat')">
  <h3>💬 Chat Memory</h3>
  <p>Simpan chat lu</p>
</div>

<div class="card" onclick="buka('cari')">
  <h3>🔍 Cari GitHub</h3>
  <p>Ketik kata, langsung ketemu SC</p>
</div>

<div class="card" onclick="buka('db')">
  <h3>🧠 Database SC</h3>
  <p>Lihat SC yang udah kesimpen</p>
</div>

<div class="card" onclick="buka('ambil')">
  <h3>⬇️ Ambil SC</h3>
  <p>Download dari link</p>
</div>

<!-- MENU CHAT -->
<div class="menu" id="menu-chat">
  <h3>💬 Chat</h3>
  <input id="in-chat" placeholder="Ketik chat lu...">
  <button onclick="kirimChat()">Simpan</button>
  <button class="blue" onclick="lihatChat()">Lihat</button>
  <pre id="out-chat">Belum ada chat.</pre>
</div>

<!-- MENU CARI -->
<div class="menu" id="menu-cari">
  <h3>🔍 Cari di GitHub</h3>
  <input id="in-cari" placeholder="Ketik: bot, game, kumo...">
  <button onclick="cariGithub()">CARI SEKARANG</button>
  <div id="out-cari"></div>
</div>

<!-- MENU DATABASE -->
<div class="menu" id="menu-db">
  <h3>🧠 Database SC</h3>
  <input id="in-db" placeholder="Tempel link SC...">
  <button onclick="tambahSC()">Simpan SC</button>
  <button class="blue" onclick="lihatSC()">Lihat Semua</button>
  <pre id="out-db">Belum ada SC.</pre>
</div>

<!-- MENU AMBIL -->
<div class="menu" id="menu-ambil">
  <h3>⬇️ Ambil SC</h3>
  <input id="in-url" placeholder="https://raw.githubusercontent.com/...">
  <button onclick="ambilSC()">AMBIL & SIMPAN</button>
  <pre id="out-ambil">Belum ada.</pre>
</div>

<script>
function load(k) {
  try { return JSON.parse(localStorage.getItem(k)) || []; }
  catch(e) { return []; }
}
function save(k, d) {
  localStorage.setItem(k, JSON.stringify(d));
}
function buka(n) {
  document.querySelectorAll('.menu').forEach(m => m.style.display = 'none');
  let m = document.getElementById('menu-' + n);
  m.style.display = 'block';
  m.scrollIntoView();
}
function kirimChat() {
  let t = document.getElementById('in-chat').value;
  if (!t) return alert('Ketik dulu!');
  let d = load('nx_chat');
  d.push(t);
  save('nx_chat', d);
  document.getElementById('in-chat').value = '';
  lihatChat();
}
function lihatChat() {
  let d = load('nx_chat');
  document.getElementById('out-chat').textContent =
    d.length ? d.join('\n') : 'Belum ada chat.';
}
function tambahSC() {
  let l = document.getElementById('in-db').value;
  if (!l) return alert('Tempel link!');
  let d = load('nx_sc');
  d.push(l);
  save('nx_sc', d);
  document.getElementById('in-db').value = '';
  lihatSC();
}
function lihatSC() {
  let d = load('nx_sc');
  document.getElementById('out-db').textContent =
    d.length ? d.join('\n') : 'Belum ada SC.';
}
function simpanRepo(u) {
  let d = load('nx_sc');
  d.push(u);
  save('nx_sc', d);
  alert('Kesimpen!');
  lihatSC();
}
async function cariGithub() {
  let q = document.getElementById('in-cari').value;
  let out = document.getElementById('out-cari');
  if (!q) return alert('Ketik kata dulu!');
  out.innerHTML = 'Lagi nyari "' + q + '"...';
  try {
    let r = await fetch('https://api.github.com/search/repositories?q=' + encodeURIComponent(q) + '&per_page=10&sort=stars');
    let data = await r.json();
    if (!data.items || !data.items.length) {
      out.innerHTML = 'Tidak ketemu.';
      return;
    }
    out.innerHTML = 'Ketemu ' + data.items.length + ' hasil:';
    data.items.forEach(it => {
      let div = document.createElement('div');
      div.className = 'hasil';
      div.innerHTML = '<b>' + it.full_name + '</b><br>' +
        (it.description || 'Tanpa deskripsi') + '<br>' +
        '<a href="' + it.html_url + '" target="_blank">' + it.html_url + '</a><br>' +
        '<button onclick="simpanRepo(\'' + it.html_url + '\')">Simpan</button> ' +
        '<button class="blue" onclick="lihatFile(\'' + it.full_name + '\')">Lihat File</button>';
      out.appendChild(div);
    });
  } catch(e) {
    out.innerHTML = 'GAGAL: ' + e.message;
  }
}
async function lihatFile(repo) {
  let out = document.getElementById('out-cari');
  out.innerHTML = 'Lagi buka file di ' + repo + '...';
  try {
    let r = await fetch('https://api.github.com/repos/' + repo + '/contents/');
    let data = await r.json();
    if (!Array.isArray(data)) {
      out.innerHTML = 'Repo kosong / private.';
      return;
    }
    out.innerHTML = '<b>File di ' + repo + '</b>';
    data.forEach(f => {
      let raw = 'https://raw.githubusercontent.com/' + repo + '/main/' + f.name;
      let div = document.createElement('div');
      div.className = 'hasil';
      div.innerHTML = f.name + '<br>' +
        '<button onclick="simpanRepo(\'' + raw + '\')">Simpan</button> ' +
        '<button class="blue" onclick="ambilLangsung(\'' + raw + '\')">Preview Isi</button>';
      out.appendChild(div);
    });
  } catch(e) {
    out.innerHTML = 'Gagal: ' + e.message;
  }
}
async function ambilSC() {
  let u = document.getElementById('in-url').value;
  let o = document.getElementById('out-ambil');
  if (!u) return alert('Tempel URL!');
  o.textContent = 'Lagi ngambil...';
  try {
    let r = await fetch(u);
    let t = await r.text();
    simpanRepo(u);
    o.textContent = 'BERHASIL! ' + t.length + ' huruf\n' + t.slice(0, 500);
  } catch(e) {
    o.textContent = 'GAGAL: ' + e.message;
  }
}
async function ambilLangsung(u) {
  buka('ambil');
  document.getElementById('in-url').value = u;
  ambilSC();
}
lihatChat();
lihatSC();
</script>

</body>
</html>
