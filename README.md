from pathlib import Path

html = """<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Rota Segura v2</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:#f3f4f6;color:#111827}
header{background:#111827;color:#fff;padding:14px;display:flex;justify-content:space-between;align-items:center;gap:8px}
h1{font-size:20px;margin:0}small{opacity:.75}.panel{background:#fff;padding:12px;box-shadow:0 2px 8px #0001}
.row{display:flex;gap:8px;margin-bottom:8px}input{width:100%;padding:12px;border:1px solid #d1d5db;border-radius:10px;font-size:16px}
button{border:0;border-radius:10px;padding:11px;font-weight:bold}.blue{background:#2563eb;color:#fff}.green{background:#16a34a;color:#fff}.orange{background:#f59e0b}.gray{background:#e5e7eb}
#map{height:58vh;min-height:390px}.status{background:#fff;padding:10px 12px;font-size:14px;border-bottom:1px solid #ddd}
.cards{padding:12px;display:grid;gap:8px}.card{background:#fff;padding:12px;border-radius:12px;box-shadow:0 1px 5px #0001}.muted{font-size:13px;color:#6b7280}.good{color:#15803d;font-weight:bold}.bad{color:#dc2626;font-weight:bold}
.actions{display:grid;grid-template-columns:1fr 1fr;gap:8px}.legend{position:absolute;z-index:800;bottom:18px;left:12px;background:#fff;padding:9px;border-radius:10px;box-shadow:0 2px 8px #0002;font-size:12px}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:5px}.red{background:#dc2626}.yellow{background:#f59e0b}
</style>
</head>
<body>
<header><div><h1>🛡️ Rota Segura</h1><small>GPS para motoboys • versão 2</small></div><button class="orange" onclick="marcarRisco()">🚨 Risco</button></header>

<div class="panel">
  <div class="row"><input id="destino" placeholder="Digite o destino"><button class="blue" onclick="buscarDestino()">Buscar</button></div>
  <div class="row"><button class="green" style="flex:1" onclick="calcular('segura')">🛡️ Rota Segura</button><button class="gray" style="flex:1" onclick="calcular('rapida')">⚡ Mais Rápida</button></div>
</div>
<div class="status" id="status">📍 Permita o GPS para começar.</div>
<div id="map"><div class="legend"><div><span class="dot red"></span>Risco alto</div><div><span class="dot yellow"></span>Atenção</div></div></div>
<div class="cards" id="resultado"><div class="card"><b>Como testar</b><div class="muted">1. Minha localização. 2. Digite um destino. 3. Rota Segura.</div></div></div>
<div class="panel"><div class="actions"><button class="blue" onclick="minhaLocalizacao()">📍 Minha localização</button><button class="gray" onclick="centralizar()">🗺️ Centralizar</button></div></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
const map=L.map('map').setView([-22.9068,-43.1729],12);
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap'}).addTo(map);
let origem=null,destino=null,userMarker=null,destMarker=null,routeLayers=[],modoRisco=false;
const riscos=[
 {lat:-22.913,lng:-43.180,level:'alto'},
 {lat:-22.900,lng:-43.190,level:'medio'},
 {lat:-22.930,lng:-43.200,level:'alto'}
];
function status(t){document.getElementById('status').textContent=t}
function cor(l){return l==='alto'?'#dc2626':'#f59e0b'}
riscos.forEach(r=>L.circleMarker([r.lat,r.lng],{radius:10,color:cor(r.level),fillColor:cor(r.level),fillOpacity:.55}).addTo(map).bindPopup('Área de teste: '+r.level.toUpperCase()));

function minhaLocalizacao(){
 if(!navigator.geolocation)return status('❌ Este navegador não oferece GPS.');
 status('📡 Obtendo localização...');
 navigator.geolocation.getCurrentPosition(p=>{
  origem=[p.coords.latitude,p.coords.longitude];
  if(userMarker)map.removeLayer(userMarker);
  userMarker=L.marker(origem).addTo(map).bindPopup('📍 Você está aqui').openPopup();
  map.setView(origem,15); status('✅ Localização encontrada.');
 },()=>status('❌ GPS não autorizado ou indisponível.'),{enableHighAccuracy:true,timeout:15000,maximumAge:5000});
}
async function buscarDestino(){
 const q=document.getElementById('destino').value.trim();
 if(!q)return status('Digite um destino.');
 status('🔎 Procurando destino...');
 try{
  const r=await fetch('https://nominatim.openstreetmap.org/search?format=json&limit=1&countrycodes=br&q='+encodeURIComponent(q),{headers:{'Accept-Language':'pt-BR'}});
  const d=await r.json(); if(!d.length)return status('❌ Destino não encontrado.');
  destino=[+d[0].lat,+d[0].lon];
  if(destMarker)map.removeLayer(destMarker);
  destMarker=L.marker(destino).addTo(map).bindPopup('🏁 '+d[0].display_name).openPopup();
  if(origem)map.fitBounds(L.latLngBounds([origem,destino]),{padding:[30,30]});
  status('🏁 Destino encontrado.'); if(origem)calcular('segura');
 }catch(e){status('❌ Erro na pesquisa.')}
}
async function obterRotas(){
 const u=`https://router.project-osrm.org/route/v1/driving/${origem[1]},${origem[0]};${destino[1]},${destino[0]}?overview=full&geometries=geojson&alternatives=true`;
 const r=await fetch(u); if(!r.ok)throw Error(); return r.json();
}
function risco(geo){
 let n=0;
 geo.coordinates.forEach(p=>riscos.forEach(x=>{
  if(x.level==='alto' && L.latLng(p[1],p[0]).distanceTo([x.lat,x.lng])<700)n++;
 }));
 return n;
}
async function calcular(tipo){
 if(!origem){status('📍 Primeiro permita sua localização.');minhaLocalizacao();return}
 if(!destino){status('🏁 Primeiro pesquise um destino.');return}
 status('🛣️ Calculando rota real...');
 try{
  const data=await obterRotas(); if(data.code!=='Ok'||!data.routes.length)throw Error();
  routeLayers.forEach(x=>map.removeLayer(x)); routeLayers=[];
  let rs=data.routes.map((r,i)=>({...r,i,risco:risco(r.geometry)}));
  rs.sort((a,b)=>tipo==='segura'?(a.risco-b.risco)||(a.duration-b.duration):(a.duration-b.duration));
  const r=rs[0], coords=r.geometry.coordinates.map(p=>[p[1],p[0]]);
  const line=L.polyline(coords,{weight:7}).addTo(map); routeLayers.push(line); map.fitBounds(line.getBounds(),{padding:[30,30]});
  const minutos=Math.round(r.duration/60), km=(r.distance/1000).toFixed(1), alto=r.risco>0;
  document.getElementById('resultado').innerHTML=`<div class="card"><b>${tipo==='segura'?'🛡️ Rota segura recomendada':'⚡ Rota mais rápida'}</b><div class="muted">Distância: <b>${km} km</b></div><div class="muted">Tempo: <b>${minutos} min</b></div><div class="${alto?'bad':'good'}">Risco estimado: ${alto?'ALTO':'BAIXO'}</div></div>`;
  status('✅ Rota real calculada. As áreas de risco ainda são exemplos.');
 }catch(e){status('❌ Não foi possível calcular. Confira internet e GPS.')}
}
function centralizar(){if(userMarker)map.setView(origem,15);else map.setView([-22.9068,-43.1729],12)}
function marcarRisco(){modoRisco=true;status('👆 Toque no mapa para marcar uma área de risco.')}
map.on('click',e=>{
 if(!modoRisco)return;
 const n=prompt('Digite ALTO ou MEDIO','ALTO');if(!n)return;
 const l=n.toLowerCase().includes('alto')?'alto':'medio';
 L.circleMarker(e.latlng,{radius:10,color:cor(l),fillColor:cor(l),fillOpacity:.6}).addTo(map).bindPopup('🚨 Área marcada: '+l.toUpperCase()).openPopup();
 modoRisco=false;status('✅ Área marcada neste aparelho. O próximo passo é salvar no banco de dados.');
});
</script>
</body></html>"""

path = Path("/mnt/data/rota_segura_v2.html")
path.write_text(html, encoding="utf-8")
print("Criado:", path)

