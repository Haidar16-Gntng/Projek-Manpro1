<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Pengukur Bidang Tanah</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.css">
<style>
  :root{--ink:#1b2a2f;--green:#2f6f4f;--yellow:#f2b705;--paper:#f4f7f6;--line:#d5dfdc;--white:#fff;
        --st-survei:#d64545;--st-proses:#f2b705;--st-selesai:#2f9e5b}
  *{box-sizing:border-box}
  body{margin:0;font-family:"Segoe UI",system-ui,sans-serif;color:var(--ink);background:var(--paper);height:100vh;display:flex}
  aside{width:320px;min-width:320px;background:var(--white);border-right:1px solid var(--line);overflow-y:auto;padding:18px;display:flex;flex-direction:column;gap:16px}
  #map{flex:1;min-height:100%}
  h1{font-size:20px;margin:0}
  h2{font-size:15px;margin:0 0 8px}
  p.sub{margin:4px 0 0;font-size:13px;color:#52656b}
  .box{border:1px solid var(--line);border-radius:8px;padding:12px}
  .result{display:grid;grid-template-columns:1fr 1fr;gap:8px}
  .result div{background:var(--paper);border-radius:6px;padding:8px}
  .result b{display:block;font-size:18px;font-variant-numeric:tabular-nums}
  .result span{font-size:12px;color:#52656b}
  input,select,button{font:inherit;padding:8px 10px;border-radius:6px;border:1px solid var(--line);width:100%}
  input,select{margin-bottom:8px;background:var(--white)}
  .row{display:flex;gap:8px}
  button{cursor:pointer;background:var(--white);font-weight:600}
  button:hover{background:var(--paper)}
  button.primary{background:var(--green);color:#fff;border-color:var(--green)}
  button.primary:hover{background:#265a40}
  button:disabled{opacity:.45;cursor:not-allowed}
  button:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid var(--yellow);outline-offset:1px}
  .item{display:flex;gap:8px;align-items:center;padding:8px 0;border-top:1px solid var(--line)}
  .item:first-child{border-top:0}
  .dot{width:12px;height:12px;border-radius:50%;flex:none}
  .item .info{flex:1;cursor:pointer;font-size:14px}
  .item .info small{display:block;color:#52656b}
  .item button{width:auto;padding:4px 8px;font-size:12px}
  .empty{font-size:13px;color:#52656b}
  .hint{font-size:13px;background:#fff8e1;border-left:4px solid var(--yellow);padding:8px 10px;border-radius:4px}
  .lbl{background:var(--ink);color:#fff;border:0;border-radius:4px;padding:1px 6px;font-size:11px;box-shadow:none}
  .lbl:before{display:none}
  .search{position:absolute;top:12px;right:12px;z-index:1000;width:260px}
  .search input{margin:0;box-shadow:0 1px 4px rgba(0,0,0,.25)}
  @media (max-width:560px){
    body{flex-direction:column;height:auto;min-height:100vh}
    #map{order:1;width:100%;height:60vh;min-height:60vh;flex:none}
    aside{order:2;width:100%;min-width:0;border-right:0;border-top:1px solid var(--line)}
    .search{width:calc(100% - 80px);max-width:260px}
  }
</style>
</head>
<body>
<aside>
  <div>
    <h1>Pengukur Bidang Tanah</h1>
    <p class="sub">Klik sudut-sudut tanah di peta untuk menghitung luas dan keliling.</p>
  </div>

  <div class="hint">Hasil ini estimasi awal sebelum survei lapangan. Ukuran resmi tetap dari BPN atau surveyor berlisensi.</div>

  <div class="box">
    <h2>Hasil pengukuran</h2>
    <div class="result">
      <div><b id="luasM2">0</b><span>Luas (m²)</span></div>
      <div><b id="luasHa">0</b><span>Luas (hektar)</span></div>
      <div><b id="keliling">0</b><span>Keliling (m)</span></div>
      <div><b id="jmlTitik">0</b><span>Jumlah titik</span></div>
    </div>
    <div class="row" style="margin-top:10px">
      <button id="btnUndo">Hapus titik terakhir</button>
      <button id="btnReset">Ulangi</button>
    </div>
  </div>

  <div class="box">
    <h2>Simpan bidang tanah</h2>
    <input id="nama" placeholder="Nama klien">
    <input id="lokasi" placeholder="Lokasi / keterangan (opsional)">
    <select id="status">
      <option value="survei">Survei</option>
      <option value="proses">Dalam proses</option>
      <option value="selesai">Selesai</option>
    </select>
    <button id="btnSimpan" class="primary" disabled>Simpan bidang</button>
    <p class="sub" id="pesan">Tandai minimal 3 titik dulu.</p>
  </div>

  <div class="box">
    <h2>Bidang tersimpan (<span id="jml">0</span>)</h2>
    <div id="daftar"></div>
  </div>
</aside>

<div id="map"></div>
<div class="search"><input id="cari" type="search" placeholder="Cari lokasi, lalu tekan Enter"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.js"></script>
<script>
const WARNA = {survei:'#d64545', proses:'#f2b705', selesai:'#2f9e5b'};
const NAMA_STATUS = {survei:'Survei', proses:'Dalam proses', selesai:'Selesai'};
const KUNCI = 'bidang-tanah-v1';

// ---------- Peta ----------
const osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {maxZoom:19, attribution:'&copy; OpenStreetMap'});
const sat = L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}', {maxZoom:19, attribution:'Esri World Imagery'});
const map = L.map('map', {layers:[sat]}).setView([-6.9175, 107.6191], 15); // Bandung
L.control.layers({'Satelit':sat, 'Peta jalan':osm}).addTo(map);

// ---------- State ----------
let titik = [];            // [{lat,lng}] bidang yang sedang digambar
let penanda = [];          // marker draggable
let poligon = null;        // polygon sementara
let labelSisi = L.layerGroup().addTo(map);
let tersimpan = muat();
let lapisTersimpan = L.layerGroup().addTo(map);

// ---------- Hitung ----------
function hitung(pts){
  const n = pts.length;
  if(n < 2) return {luas:0, keliling:0, sisi:[]};
  const lat0 = pts.reduce((s,p)=>s+p.lat,0)/n, lng0 = pts.reduce((s,p)=>s+p.lng,0)/n;
  const kx = 111320*Math.cos(lat0*Math.PI/180), ky = 110540;
  const xy = pts.map(p=>[(p.lng-lng0)*kx, (p.lat-lat0)*ky]);
  let luas = 0, keliling = 0, sisi = [];
  for(let i=0;i<n;i++){
    const j=(i+1)%n;
    if(n>=3) luas += xy[i][0]*xy[j][1]-xy[j][0]*xy[i][1];
    if(n>2 || i===0){
      const d = map.distance([pts[i].lat,pts[i].lng],[pts[j].lat,pts[j].lng]);
      keliling += d; sisi.push({a:pts[i], b:pts[j], d});
    }
  }
  return {luas:Math.abs(luas)/2, keliling:n>2?keliling:keliling, sisi};
}
const fmt = (x,d=0)=>x.toLocaleString('id-ID',{minimumFractionDigits:d,maximumFractionDigits:d});

// ---------- Gambar bidang aktif ----------
function gambar(){
  if(poligon){map.removeLayer(poligon);poligon=null}
  labelSisi.clearLayers();
  const ll = titik.map(p=>[p.lat,p.lng]);
  if(ll.length>=3) poligon = L.polygon(ll,{color:'#f2b705',weight:3,fillColor:'#f2b705',fillOpacity:.25}).addTo(map);
  else if(ll.length===2) poligon = L.polyline(ll,{color:'#f2b705',weight:3}).addTo(map);
  const h = hitung(titik);
  if(titik.length>=3) h.sisi.forEach(s=>{
    const tengah = [(s.a.lat+s.b.lat)/2,(s.a.lng+s.b.lng)/2];
    L.marker(tengah,{icon:L.divIcon({className:'',html:`<span class="lbl">${fmt(s.d,1)} m</span>`,iconSize:[0,0]}),interactive:false}).addTo(labelSisi);
  });
  const luas = titik.length>=3 ? h.luas : 0;
  document.getElementById('luasM2').textContent = fmt(luas,1);
  document.getElementById('luasHa').textContent = fmt(luas/10000,4);
  document.getElementById('keliling').textContent = fmt(titik.length>=3?h.keliling:0,1);
  document.getElementById('jmlTitik').textContent = titik.length;
  document.getElementById('btnSimpan').disabled = titik.length<3;
  document.getElementById('pesan').textContent = titik.length<3 ? `Tandai minimal 3 titik dulu (baru ${titik.length}).` : 'Siap disimpan.';
}
function tambahTitik(latlng){
  titik.push({lat:latlng.lat,lng:latlng.lng});
  const i = titik.length-1;
  const m = L.circleMarker(latlng,{radius:7,color:'#fff',weight:2,fillColor:'#2f6f4f',fillOpacity:1}).addTo(map);
  // geser titik: pakai marker biasa yang bisa di-drag
  map.removeLayer(m);
  const mk = L.marker(latlng,{draggable:true,icon:L.divIcon({className:'',html:'<div style="width:14px;height:14px;border-radius:50%;background:#2f6f4f;border:2px solid #fff;box-shadow:0 0 3px #000"></div>',iconSize:[14,14],iconAnchor:[7,7]})}).addTo(map);
  mk.on('drag',e=>{const idx=penanda.indexOf(mk);titik[idx]={lat:e.latlng.lat,lng:e.latlng.lng};gambar()});
  penanda.push(mk);
  gambar();
}
function bersihkan(){
  penanda.forEach(m=>map.removeLayer(m)); penanda=[]; titik=[]; gambar();
}
map.on('click',e=>tambahTitik(e.latlng));
document.getElementById('btnUndo').onclick=()=>{if(!titik.length)return;titik.pop();map.removeLayer(penanda.pop());gambar()};
document.getElementById('btnReset').onclick=bersihkan;

// ---------- Simpan / muat ----------
function muat(){try{return JSON.parse(localStorage.getItem(KUNCI))||[]}catch(e){return []}}
function simpanKeBrowser(){try{localStorage.setItem(KUNCI,JSON.stringify(tersimpan))}catch(e){alert('Data tidak bisa disimpan di browser ini.')}}

document.getElementById('btnSimpan').onclick=()=>{
  const nama = document.getElementById('nama').value.trim();
  if(!nama){alert('Isi nama klien dulu.');document.getElementById('nama').focus();return}
  const h = hitung(titik);
  tersimpan.push({id:Date.now(),nama,lokasi:document.getElementById('lokasi').value.trim(),
    status:document.getElementById('status').value,titik:titik.slice(),luas:h.luas,keliling:h.keliling});
  simpanKeBrowser(); bersihkan();
  document.getElementById('nama').value='';document.getElementById('lokasi').value='';
  tampilkan();
};

function tampilkan(){
  lapisTersimpan.clearLayers();
  const box = document.getElementById('daftar');
  document.getElementById('jml').textContent = tersimpan.length;
  if(!tersimpan.length){box.innerHTML='<p class="empty">Belum ada bidang. Gambar satu di peta, lalu simpan.</p>';return}
  box.innerHTML='';
  tersimpan.forEach(b=>{
    const poly = L.polygon(b.titik.map(p=>[p.lat,p.lng]),{color:WARNA[b.status],weight:2,fillOpacity:.35}).addTo(lapisTersimpan);
    poly.bindPopup(`<b>${esc(b.nama)}</b><br>${esc(b.lokasi)}<br>Luas: ${fmt(b.luas,1)} m²<br>Keliling: ${fmt(b.keliling,1)} m<br>Status: ${NAMA_STATUS[b.status]}`);
    const el = document.createElement('div'); el.className='item';
    el.innerHTML=`<span class="dot" style="background:${WARNA[b.status]}"></span>
      <div class="info"><b>${esc(b.nama)}</b><small>${fmt(b.luas,1)} m² · ${NAMA_STATUS[b.status]}</small></div>
      <button aria-label="Hapus ${esc(b.nama)}">Hapus</button>`;
    el.querySelector('.info').onclick=()=>{map.fitBounds(poly.getBounds(),{maxZoom:19});poly.openPopup()};
    el.querySelector('button').onclick=()=>{if(confirm(`Hapus bidang ${b.nama}?`)){tersimpan=tersimpan.filter(x=>x.id!==b.id);simpanKeBrowser();tampilkan()}};
    box.appendChild(el);
  });
}
function esc(s){return String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}

// ---------- Cari lokasi ----------
document.getElementById('cari').addEventListener('keydown',async e=>{
  if(e.key!=='Enter')return;
  const q=e.target.value.trim(); if(!q)return;
  try{
    const r=await fetch('https://nominatim.openstreetmap.org/search?format=json&limit=1&q='+encodeURIComponent(q));
    const d=await r.json();
    if(d.length) map.setView([d[0].lat,d[0].lon],17); else alert('Lokasi tidak ditemukan.');
  }catch(err){alert('Pencarian gagal. Cek koneksi internet.')}
});

gambar(); tampilkan();
</script>
</body>
</html>
