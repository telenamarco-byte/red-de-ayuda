<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
<title>Red de Ayuda · Terremoto Venezuela</title>
<meta name="description" content="Pide o ofrece ayuda tras el terremoto en Venezuela. Mira en vivo lo que pasa y encuentra los puntos de ayuda más cercanos a ti." />

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Sora:wght@600;700;800&display=swap" rel="stylesheet">

<style>
:root{
  --ink:#101828; --muted:#667085; --line:#E6E9EF;
  --bg:#F5F7FA; --surface:#FFFFFF;
  --brand:#16386E; --brand-2:#1E5BB8; --brand-soft:#E9F0FB;
  --need:#E0263D; --need-soft:#FDECEE;
  --offer:#0E8C7F; --offer-soft:#E3F4F1;
  --punto:#2563EB; --punto-soft:#E7EEFD;
  --hope:#F4B400;
  --r:18px; --r-sm:12px;
  --sh:0 8px 30px rgba(16,24,40,.08); --sh-sm:0 2px 10px rgba(16,24,40,.06);
  --maxw:1100px;
}
*{box-sizing:border-box}
html,body{margin:0;padding:0}
body{font-family:'Inter',system-ui,-apple-system,sans-serif;color:var(--ink);background:var(--bg);-webkit-font-smoothing:antialiased;line-height:1.5;padding-bottom:84px}
h1,h2,h3{font-family:'Sora',sans-serif;margin:0;line-height:1.12;letter-spacing:-.02em}
img{max-width:100%;display:block}
button{font-family:inherit;cursor:pointer;border:none;background:none}
a{color:var(--brand-2);text-decoration:none}
.wrap{max-width:var(--maxw);margin:0 auto;padding:0 16px}
.hidden{display:none!important}

/* Barra de emergencia */
.emergency{background:var(--ink);color:#fff;font-size:.8rem;text-align:center;padding:7px 14px}
.emergency strong{color:var(--hope)}

/* Encabezado */
header.top{position:sticky;top:0;z-index:600;background:rgba(255,255,255,.92);backdrop-filter:saturate(160%) blur(8px);border-bottom:1px solid var(--line)}
.top-inner{max-width:var(--maxw);margin:0 auto;padding:11px 16px;display:flex;align-items:center;gap:12px;justify-content:space-between}
.brand{display:flex;align-items:center;gap:11px;min-width:0}
.brand .mark{width:40px;height:40px;border-radius:12px;background:linear-gradient(145deg,var(--brand-2),var(--brand));display:grid;place-items:center;flex:0 0 auto;box-shadow:var(--sh-sm)}
.brand .mark span{color:#fff;font-family:'Sora';font-weight:800;font-size:1.15rem}
.brand h1{font-size:1.05rem;font-weight:800}
.brand p{margin:1px 0 0;font-size:.72rem;color:var(--muted)}
.share-btn{background:var(--brand-soft);color:var(--brand);font-weight:700;font-size:.82rem;padding:9px 15px;border-radius:10px;white-space:nowrap;transition:filter .12s}
.share-btn:hover{filter:brightness(.97)}

/* Hero */
.hero{padding:26px 0 6px}
.hero h2{font-size:1.7rem;font-weight:800;letter-spacing:-.03em}
.hero h2 em{font-style:normal;color:var(--brand-2)}
.hero .lead{color:var(--muted);margin:10px 0 20px;max-width:62ch;font-size:1rem}
.actions{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}
@media(max-width:760px){.actions{grid-template-columns:1fr}}
.act{position:relative;border-radius:var(--r);padding:18px;text-align:left;color:#fff;display:flex;align-items:center;gap:14px;box-shadow:var(--sh);transition:transform .12s,filter .12s;overflow:hidden}
.act:active{transform:scale(.985)} .act:hover{filter:brightness(1.05)}
.act .ico{width:46px;height:46px;flex:0 0 auto;border-radius:13px;background:rgba(255,255,255,.22);display:grid;place-items:center;font-size:1.5rem}
.act .tx .t{font-family:'Sora';font-weight:800;font-size:1.08rem;display:block}
.act .tx .d{font-size:.83rem;opacity:.92;display:block;margin-top:2px}
.act .arr{margin-left:auto;font-size:1.2rem;opacity:.8}
.act.need{background:linear-gradient(145deg,#EE3651,var(--need))}
.act.offer{background:linear-gradient(145deg,#13A493,var(--offer))}
.act.punto{background:linear-gradient(145deg,#3B7BF6,var(--punto))}

/* Barra de ubicación */
.locbar{margin:20px 0 4px;background:var(--surface);border:1px solid var(--line);border-radius:var(--r);box-shadow:var(--sh-sm);padding:14px 16px}
.locbar .lbl{font-family:'Sora';font-weight:700;font-size:.95rem;display:flex;align-items:center;gap:8px;margin-bottom:10px}
.locbar .row{display:flex;gap:9px;flex-wrap:wrap}
.locbar input{flex:1;min-width:180px;border:1px solid var(--line);border-radius:11px;padding:12px 13px;font:inherit;color:var(--ink)}
.locbar input:focus{outline:2px solid var(--brand-2);border-color:transparent}
.locbar .gps{background:var(--brand);color:#fff;font-weight:700;font-size:.88rem;padding:12px 16px;border-radius:11px;white-space:nowrap;display:flex;align-items:center;gap:7px}
.locbar .go{background:var(--brand-soft);color:var(--brand);font-weight:700;font-size:.88rem;padding:12px 16px;border-radius:11px}
.locbar .set{display:flex;align-items:center;gap:10px;justify-content:space-between;flex-wrap:wrap}
.locbar .set .who{font-size:.9rem;color:var(--offer);font-weight:600;display:flex;align-items:center;gap:7px}
.locbar .set .clear{font-size:.83rem;color:var(--muted);font-weight:600;text-decoration:underline}
.loc-msg{font-size:.82rem;margin-top:9px;color:var(--muted)}
.loc-msg.err{color:var(--need)}

/* Toolbar */
.toolbar{display:flex;flex-wrap:wrap;gap:11px;align-items:center;padding:22px 0 4px}
.seg{display:inline-flex;background:var(--surface);border:1px solid var(--line);border-radius:13px;padding:4px;box-shadow:var(--sh-sm)}
.seg button{color:var(--muted);font-weight:700;font-size:.86rem;padding:9px 15px;border-radius:9px;display:flex;align-items:center;gap:7px;transition:.12s}
.seg button.on{background:var(--ink);color:#fff}
.live-dot{width:8px;height:8px;border-radius:50%;background:var(--need);box-shadow:0 0 0 0 rgba(224,38,61,.6);animation:pulse 1.6s infinite}
.seg button.on .live-dot{background:#fff;box-shadow:0 0 0 0 rgba(255,255,255,.6)}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(224,38,61,.5)}70%{box-shadow:0 0 0 7px rgba(224,38,61,0)}100%{box-shadow:0 0 0 0 rgba(224,38,61,0)}}
.filters{display:flex;flex-wrap:wrap;gap:7px;margin-left:auto}
.chip-f{background:var(--surface);border:1px solid var(--line);color:var(--muted);font-size:.8rem;font-weight:700;padding:8px 13px;border-radius:999px;transition:.12s}
.chip-f.on{background:var(--brand);border-color:var(--brand);color:#fff}
.count{font-size:.82rem;color:var(--muted);padding:8px 2px 2px}

/* Mapa */
#map{height:52vh;min-height:340px;border-radius:var(--r);border:1px solid var(--line);box-shadow:var(--sh-sm);margin-top:4px;z-index:1}
.legend{display:flex;gap:16px;flex-wrap:wrap;font-size:.82rem;color:var(--muted);padding:11px 2px}
.legend i{display:inline-block;width:11px;height:11px;border-radius:50%;margin-right:6px;vertical-align:middle}

/* En vivo */
.live-head{display:flex;align-items:center;gap:9px;font-size:.85rem;color:var(--muted);padding:6px 2px 12px}
.live-head .badge{display:inline-flex;align-items:center;gap:7px;background:var(--need-soft);color:var(--need);font-weight:800;font-size:.74rem;letter-spacing:.05em;padding:5px 11px;border-radius:999px}
.near-block{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);box-shadow:var(--sh-sm);padding:6px 6px 8px;margin-bottom:16px}
.near-block .h{font-family:'Sora';font-weight:700;font-size:.92rem;padding:12px 12px 8px;display:flex;align-items:center;gap:8px}
.feed{display:flex;flex-direction:column;gap:11px;padding-bottom:20px}
.fitem{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);box-shadow:var(--sh-sm);display:flex;gap:13px;padding:14px;position:relative;overflow:hidden}
.fitem::before{content:"";position:absolute;left:0;top:0;bottom:0;width:5px}
.fitem.solicitud::before{background:var(--need)} .fitem.oferta::before{background:var(--offer)} .fitem.punto::before{background:var(--punto)}
.fitem.resuelto::before{background:#cfd5de}
.fitem .av{width:44px;height:44px;flex:0 0 auto;border-radius:13px;display:grid;place-items:center;font-size:1.35rem}
.fitem.solicitud .av{background:var(--need-soft)} .fitem.oferta .av{background:var(--offer-soft)} .fitem.punto .av{background:var(--punto-soft)}
.fitem .ct{flex:1;min-width:0}
.fitem .toprow{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-bottom:3px}
.kind{font-size:.72rem;font-weight:800;text-transform:uppercase;letter-spacing:.04em}
.kind.solicitud{color:var(--need)} .kind.oferta{color:var(--offer)} .kind.punto{color:var(--punto)}
.fitem h3{font-size:1rem;font-family:'Inter';font-weight:700;margin:1px 0}
.fitem .desc{font-size:.9rem;color:#344054;word-wrap:break-word}
.dist{font-size:.72rem;font-weight:800;background:var(--brand-soft);color:var(--brand);padding:3px 9px;border-radius:999px}
.when{font-size:.76rem;color:var(--muted)}
.cats{display:flex;flex-wrap:wrap;gap:6px;margin-top:7px}
.cats span{font-size:.72rem;background:#F0F3F8;color:#475467;padding:3px 8px;border-radius:6px;font-weight:600}
.fmeta{display:flex;flex-wrap:wrap;gap:13px;font-size:.8rem;color:var(--muted);margin-top:8px}
.facts{display:flex;gap:8px;flex-wrap:wrap;margin-top:11px}
.btn-sm{font-size:.81rem;font-weight:700;padding:8px 13px;border-radius:9px}
.btn-wa{background:#25D366;color:#fff} .btn-loc{background:var(--brand-soft);color:var(--brand)} .btn-done{background:#F0F3F8;color:var(--muted)}

/* Lista (tarjetas con foto) */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(290px,1fr));gap:15px;padding:6px 0 30px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:var(--r);overflow:hidden;display:flex;flex-direction:column;box-shadow:var(--sh-sm)}
.card .ph{height:160px;background:#EEF1F6 center/cover no-repeat}
.card .body{padding:15px;display:flex;flex-direction:column;gap:9px;flex:1}
.tag{display:inline-flex;align-items:center;gap:6px;font-size:.72rem;font-weight:800;padding:5px 10px;border-radius:999px;width:fit-content;text-transform:uppercase;letter-spacing:.03em}
.tag.solicitud{background:var(--need-soft);color:var(--need)} .tag.oferta{background:var(--offer-soft);color:var(--offer)} .tag.punto{background:var(--punto-soft);color:var(--punto)} .tag.resuelto{background:#EDF0F4;color:var(--muted)}
.card h3{font-size:1.05rem;font-family:'Inter';font-weight:700}
.card .desc{font-size:.9rem;color:#344054}
.card .fmeta{margin-top:auto}
.card-actions{display:flex;gap:8px;padding:0 15px 15px}
.card-actions .btn-sm{flex:1;text-align:center}

/* FAB */
.fab{position:fixed;right:18px;bottom:calc(18px + env(safe-area-inset-bottom));z-index:700}
.fab-btn{width:60px;height:60px;border-radius:50%;background:linear-gradient(145deg,var(--brand-2),var(--brand));color:#fff;font-size:1.9rem;display:grid;place-items:center;box-shadow:0 10px 26px rgba(22,56,110,.4);transition:transform .15s}
.fab-btn:active{transform:scale(.92)}
.fab.open .fab-btn{transform:rotate(45deg)}
.fab-menu{position:absolute;right:4px;bottom:72px;display:flex;flex-direction:column;gap:9px;align-items:flex-end;opacity:0;pointer-events:none;transform:translateY(8px);transition:.16s}
.fab.open .fab-menu{opacity:1;pointer-events:auto;transform:none}
.fab-menu button{display:flex;align-items:center;gap:9px;background:var(--surface);color:var(--ink);font-weight:700;font-size:.88rem;padding:11px 15px;border-radius:13px;box-shadow:var(--sh);white-space:nowrap}
.fab-menu button .e{width:30px;height:30px;border-radius:9px;display:grid;place-items:center;font-size:1.1rem}
.fab-menu .need .e{background:var(--need-soft)} .fab-menu .offer .e{background:var(--offer-soft)} .fab-menu .punto .e{background:var(--punto-soft)}

/* Modal / formulario */
.overlay{position:fixed;inset:0;background:rgba(16,24,40,.55);backdrop-filter:blur(2px);z-index:1000;display:none;align-items:flex-end;justify-content:center}
.overlay.show{display:flex}
.sheet{background:var(--surface);width:100%;max-width:560px;max-height:93vh;overflow-y:auto;border-radius:24px 24px 0 0;padding:20px 18px calc(24px + env(safe-area-inset-bottom))}
@media(min-width:600px){.overlay{align-items:center}.sheet{border-radius:24px}}
.grab{width:40px;height:4px;border-radius:99px;background:var(--line);margin:-6px auto 12px}
.sheet-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:4px}
.sheet-head h2{font-size:1.3rem;font-weight:800}
.sheet-head p{margin:4px 0 0;font-size:.86rem;color:var(--muted)}
.x{background:#F0F3F8;color:var(--ink);width:36px;height:36px;border-radius:10px;font-size:1.1rem;flex:0 0 auto}
.field{margin-top:15px}
.field label{display:block;font-size:.86rem;font-weight:700;margin-bottom:6px}
.field .hint{font-weight:400;color:var(--muted)}
input[type=text],input[type=tel],input[type=number],textarea{width:100%;border:1px solid var(--line);border-radius:12px;padding:12px;font:inherit;color:var(--ink);background:#fff}
input:focus,textarea:focus{outline:2px solid var(--brand-2);border-color:transparent}
textarea{min-height:86px;resize:vertical}
.chipset{display:flex;flex-wrap:wrap;gap:8px}
.chipset button{background:#fff;border:1px solid var(--line);color:var(--muted);font-size:.82rem;font-weight:600;padding:8px 13px;border-radius:999px;transition:.12s}
.chipset button.on{background:var(--brand);border-color:var(--brand);color:#fff}
.loc-row{display:flex;gap:8px;flex-wrap:wrap}
.loc-row button{background:var(--brand-soft);color:var(--brand);font-weight:700;font-size:.85rem;padding:11px 14px;border-radius:12px;display:flex;align-items:center;gap:7px}
.loc-status{font-size:.82rem;margin-top:8px}
.loc-status.ok{color:var(--offer)} .loc-status.err{color:var(--need)}
#pickmap{height:210px;border-radius:13px;border:1px solid var(--line);margin-top:10px;display:none}
.filebox{border:1.5px dashed var(--line);border-radius:13px;padding:17px;text-align:center;color:var(--muted);font-size:.86rem;cursor:pointer}
.filebox.has{border-style:solid;border-color:var(--offer);color:var(--offer);font-weight:700}
.submit{width:100%;margin-top:19px;color:#fff;font-family:'Sora';font-weight:700;font-size:1.02rem;padding:15px;border-radius:14px;transition:filter .12s}
.submit:hover{filter:brightness(1.04)}
.submit.solicitud{background:var(--need)} .submit.oferta{background:var(--offer)} .submit.punto{background:var(--punto)}
.submit:disabled{opacity:.6}
.form-msg{margin-top:11px;font-size:.86rem;text-align:center}
.form-msg.err{color:var(--need)} .form-msg.ok{color:var(--offer)}
.dupwarn{display:none;margin-top:16px;background:#FFF7E6;border:1px solid #F4D27A;border-radius:14px;padding:14px 15px}
.dupwarn.show{display:block}
.dupwarn .dw-h{font-family:'Sora';font-weight:800;font-size:.98rem;color:#8a610a}
.dupwarn p{margin:7px 0;font-size:.86rem;color:#5b4a1f}
.dupwarn .dw-card{background:#fff;border:1px solid #F0E2BC;border-radius:10px;padding:10px;font-size:.85rem;color:#344054}
.dupwarn .dw-q{font-weight:700}
.dupwarn .dw-acts{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
.dupwarn button{font-weight:700;font-size:.84rem;padding:11px 13px;border-radius:10px;border:none}
.dupwarn .dw-cancel{background:#F0F3F8;color:#475467;flex:1}
.dupwarn .dw-force{background:#8a610a;color:#fff;flex:1}

/* Estados */
.empty{text-align:center;color:var(--muted);padding:48px 16px}
.empty .big{font-size:2.2rem;margin-bottom:8px}
.setup{display:none;margin:18px 0;background:#FFF7E6;border:1px solid #F4D27A;border-radius:var(--r);padding:16px 18px}
.setup.show{display:block}
.setup h3{font-size:1.02rem;margin-bottom:6px}
.setup code{background:#fff;border:1px solid var(--line);border-radius:6px;padding:2px 6px;font-size:.84rem}
footer{border-top:1px solid var(--line);padding:24px 16px;text-align:center;color:var(--muted);font-size:.8rem;margin-top:10px}
.spin{display:inline-block;width:15px;height:15px;border:2px solid rgba(255,255,255,.5);border-top-color:#fff;border-radius:50%;animation:sp .7s linear infinite;vertical-align:-2px;margin-right:6px}
@keyframes sp{to{transform:rotate(360deg)}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<div class="emergency">Emergencia en curso · <strong>911</strong> · Protección Civil <strong>0800-3367824</strong> · Bomberos <strong>171</strong></div>

<header class="top">
  <div class="top-inner">
    <div class="brand">
      <div class="mark"><span>RA</span></div>
      <div><h1>Red de Ayuda</h1><p>Terremoto · Venezuela</p></div>
    </div>
    <button class="share-btn" id="shareBtn">Compartir</button>
  </div>
</header>

<main class="wrap">

  <section class="hero">
    <h2>Ayuda que <em>llega más rápido</em> a quien la necesita</h2>
    <p class="lead">Pide o ofrece ayuda, mira en vivo lo que está pasando y encuentra los puntos de ayuda más cercanos a tu ubicación.</p>
    <div class="actions">
      <button class="act need" onclick="openForm('solicitud')">
        <span class="ico">🆘</span><span class="tx"><span class="t">Necesito ayuda</span><span class="d">Agua, comida, medicinas, rescate</span></span><span class="arr">→</span>
      </button>
      <button class="act offer" onclick="openForm('oferta')">
        <span class="ico">🤝</span><span class="tx"><span class="t">Puedo ayudar</span><span class="d">Materiales, transporte, tu tiempo</span></span><span class="arr">→</span>
      </button>
      <button class="act punto" onclick="openForm('punto')">
        <span class="ico">📍</span><span class="tx"><span class="t">Punto de ayuda</span><span class="d">Refugio, acopio, agua, médico</span></span><span class="arr">→</span>
      </button>
    </div>
  </section>

  <div class="setup" id="setupNotice">
    <h3>⚙️ Falta conectar la base de datos</h3>
    <p style="margin:0;font-size:.9rem">Pega tus claves de Supabase en <code>SUPABASE_URL</code> y <code>SUPABASE_ANON_KEY</code> dentro del archivo para guardar las publicaciones.</p>
  </div>

  <!-- ¿Dónde te encuentras? -->
  <section class="locbar">
    <div class="lbl">📍 ¿Dónde te encuentras?</div>
    <div id="locInput">
      <div class="row">
        <input type="text" id="addrInput" placeholder="Escribe tu zona, sector o ciudad (ej. Chacao, Caracas)" />
        <button class="go" id="addrGo">Buscar</button>
        <button class="gps" id="locGps">📡 Usar mi GPS</button>
      </div>
      <div class="loc-msg" id="locMsg">Al indicar tu ubicación, te mostramos lo más cercano primero y la distancia a cada lugar.</div>
    </div>
    <div id="locSet" class="set hidden">
      <span class="who">✓ Mostrando resultados cerca de <b id="locName" style="margin-left:4px"></b></span>
      <button class="clear" id="locClear">Cambiar ubicación</button>
    </div>
  </section>

  <!-- Toolbar -->
  <div class="toolbar">
    <div class="seg" id="viewSeg">
      <button class="on" data-view="envivo"><span class="live-dot"></span>En vivo</button>
      <button data-view="mapa">🗺️ Mapa</button>
      <button data-view="lista">📋 Lista</button>
    </div>
    <div class="filters" id="filters">
      <button class="chip-f on" data-f="todos">Todo</button>
      <button class="chip-f" data-f="solicitud">🆘 Piden</button>
      <button class="chip-f" data-f="oferta">🤝 Ofrecen</button>
      <button class="chip-f" data-f="punto">📍 Puntos</button>
      <button class="chip-f" data-f="activos">Activos</button>
    </div>
  </div>
  <div class="count" id="count"></div>

  <!-- Vista: En vivo -->
  <div id="envivoView">
    <div class="live-head">
      <span class="badge"><span class="live-dot"></span>EN VIVO</span>
      <span id="liveAgo">Actualizando…</span>
    </div>
    <div id="nearBlock"></div>
    <div class="feed" id="feed"></div>
  </div>

  <!-- Vista: Mapa -->
  <div id="mapView" class="hidden">
    <div id="map"></div>
    <div class="legend">
      <span><i style="background:var(--need)"></i>Necesita ayuda</span>
      <span><i style="background:var(--offer)"></i>Puede ayudar</span>
      <span><i style="background:var(--punto)"></i>Punto de ayuda</span>
      <span><i style="background:#9AA4B2"></i>Resuelto</span>
    </div>
  </div>

  <!-- Vista: Lista -->
  <div id="listView" class="hidden"><div class="grid" id="grid"></div></div>

</main>

<!-- Botón flotante publicar -->
<div class="fab" id="fab">
  <div class="fab-menu">
    <button class="need" onclick="openForm('solicitud')"><span class="e">🆘</span>Necesito ayuda</button>
    <button class="offer" onclick="openForm('oferta')"><span class="e">🤝</span>Puedo ayudar</button>
    <button class="punto" onclick="openForm('punto')"><span class="e">📍</span>Punto de ayuda</button>
  </div>
  <button class="fab-btn" id="fabBtn" aria-label="Publicar">+</button>
</div>

<footer>
  Red de Ayuda es una herramienta comunitaria y abierta · Verifica la información antes de actuar<br>
  En caso de peligro inmediato, llama a los servicios de emergencia.
</footer>

<!-- Modal formulario -->
<div class="overlay" id="overlay">
  <div class="sheet" role="dialog" aria-modal="true">
    <div class="grab"></div>
    <div class="sheet-head">
      <div><h2 id="formTitle">Necesito ayuda</h2><p id="formSub"></p></div>
      <button class="x" onclick="closeForm()" aria-label="Cerrar">✕</button>
    </div>
    <form id="form" onsubmit="return false">
      <div class="field">
        <label id="nameLabel">Nombre</label>
        <input type="text" id="nombre" placeholder="Ej: Familia Pérez / Brigada El Valle" />
      </div>
      <div class="field">
        <label id="descLabel">¿Qué necesitas? *</label>
        <textarea id="descripcion"></textarea>
      </div>
      <div class="field">
        <label id="catLabel">Tipo de ayuda <span class="hint">(toca los que apliquen)</span></label>
        <div class="chipset" id="cats"></div>
      </div>
      <div class="field">
        <label id="persLabel">¿Cuántas personas? <span class="hint">(opcional)</span></label>
        <input type="number" id="personas" min="1" placeholder="Ej: 4" />
      </div>
      <div class="field">
        <label>Teléfono / WhatsApp <span class="hint">(para que te contacten)</span></label>
        <input type="tel" id="telefono" placeholder="Ej: 0414 1234567" />
      </div>
      <div class="field">
        <label>Ubicación *</label>
        <input type="text" id="direccion" placeholder="Escribe tu dirección: sector, calle, casa o edificio, ciudad…" />
        <div class="loc-row" style="margin-top:10px">
          <button type="button" id="addrBtn">✍️ Usar esta dirección</button>
          <button type="button" id="geoBtn">📡 Mi GPS</button>
          <button type="button" id="pickBtn">🗺️ Marcar en el mapa</button>
        </div>
        <div id="pickmap"></div>
        <div class="loc-status" id="locStatus">Puedes escribir tu dirección y pulsar “Usar esta dirección”, o usar el GPS o el mapa.</div>
      </div>
      <div class="field">
        <label>Foto <span class="hint">(opcional, ayuda mucho)</span></label>
        <div class="filebox" id="filebox" onclick="document.getElementById('foto').click()">📷 Toca para añadir una foto</div>
        <input type="file" id="foto" accept="image/*" capture="environment" class="hidden" />
      </div>
      <div class="dupwarn" id="dupWarn"></div>
      <button class="submit solicitud" id="submitBtn">Publicar</button>
      <div class="form-msg" id="formMsg"></div>
    </form>
  </div>
</div>

<script>
/* ===== CONFIG: claves de Supabase ===== */
const SUPABASE_URL      = "https://ubhyvozdcmerbivblgzr.supabase.co";
const SUPABASE_ANON_KEY = "sb_publishable_3Kp015NUNXfDrptVQGvRRQ_1PT_HUT6";
/* ====================================== */

const CATEGORIAS = ["Agua","Comida","Medicinas","Refugio","Ropa/Cobijas","Rescate","Transporte","Herramientas","Atención médica","Electricidad","Otro"];
const META = {
  solicitud:{emoji:"🆘", titulo:"Necesito ayuda", sub:"Cuéntanos qué necesitas y dónde estás.", color:"var(--need)",
    name:"Nombre <span class='hint'>(o del grupo)</span>", desc:"¿Qué necesitas? *", descPh:"Ej: Somos 4 personas sin agua ni comida desde ayer…",
    cat:"¿Qué necesitas? <span class='hint'>(toca los que apliquen)</span>", pers:"¿Cuántas personas necesitan ayuda? <span class='hint'>(opcional)</span>", kind:"Necesita ayuda"},
  oferta:{emoji:"🤝", titulo:"Puedo ayudar", sub:"Cuéntanos cómo puedes ayudar y dónde.", color:"var(--offer)",
    name:"Nombre <span class='hint'>(o del grupo)</span>", desc:"¿Cómo puedes ayudar? *", descPh:"Ej: Tengo camioneta y puedo transportar agua o personas…",
    cat:"¿Qué puedes aportar? <span class='hint'>(toca los que apliquen)</span>", pers:"¿Para cuántas personas? <span class='hint'>(opcional)</span>", kind:"Puede ayudar"},
  punto:{emoji:"📍", titulo:"Punto de ayuda", sub:"Registra un lugar al que la gente puede acudir.", color:"var(--punto)",
    name:"Nombre del lugar *", desc:"¿Qué hay en este lugar? *", descPh:"Ej: Refugio con cupo para 50 personas, agua potable y atención médica básica…",
    cat:"¿Qué hay disponible? <span class='hint'>(toca los que apliquen)</span>", pers:"Capacidad / cupos <span class='hint'>(opcional)</span>", kind:"Punto de ayuda"}
};

const configurado = SUPABASE_URL.startsWith("http") && SUPABASE_ANON_KEY.length > 20;
let sb = configurado ? supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;
if(!sb) document.getElementById("setupNotice").classList.add("show");

let publicaciones=[], filtro="todos", vista="envivo", tipoActual="solicitud", catsSel=new Set(), coords={lat:null,lng:null}, fotoFile=null, userLoc=null, lastSync=Date.now();

/* ===== Mapa principal ===== */
const map=L.map("map",{scrollWheelZoom:false}).setView([8.0,-66.0],6);
L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",{attribution:"© OpenStreetMap",maxZoom:19}).addTo(map);
let markers=[], youMarker=null;
const COLORS={solicitud:"#E0263D",oferta:"#0E8C7F",punto:"#2563EB",resuelto:"#9AA4B2"};
function pin(c){return L.divIcon({className:"",html:`<div style="width:22px;height:22px;border-radius:50% 50% 50% 0;background:${c};transform:rotate(-45deg);border:2px solid #fff;box-shadow:0 2px 5px rgba(0,0,0,.35)"></div>`,iconSize:[22,22],iconAnchor:[11,22]});}

/* ===== Distancia ===== */
function distKm(a,b,c,d){const R=6371,r=Math.PI/180,x=((c-a)*r),y=((d-b)*r);const h=Math.sin(x/2)**2+Math.cos(a*r)*Math.cos(c*r)*Math.sin(y/2)**2;return R*2*Math.atan2(Math.sqrt(h),Math.sqrt(1-h));}
function fmtDist(km){if(km==null)return"";return km<1?`a ${Math.round(km*1000)} m`:`a ${km.toFixed(1)} km`;}
function conDist(p){if(userLoc&&p.latitud!=null)return distKm(userLoc.lat,userLoc.lng,p.latitud,p.longitud);return null;}

/* ===== Carga ===== */
async function cargar(){
  if(!sb){render();return;}
  const {data,error}=await sb.from("publicaciones").select("*").order("created_at",{ascending:false});
  if(error){console.error(error);return;}
  publicaciones=data||[]; lastSync=Date.now(); render();
}
function visibles(){
  let arr=publicaciones.filter(p=>{
    if(filtro==="activos")return p.estado!=="resuelto";
    if(["solicitud","oferta","punto"].includes(filtro))return p.tipo===filtro;
    return true;
  });
  if(userLoc) arr=[...arr].sort((a,b)=>{const da=conDist(a),db=conDist(b);if(da==null)return 1;if(db==null)return -1;return da-db;});
  return arr;
}
function render(){
  const items=visibles();
  const ns=publicaciones.filter(p=>p.tipo==="solicitud").length, no=publicaciones.filter(p=>p.tipo==="oferta").length, np=publicaciones.filter(p=>p.tipo==="punto").length;
  document.getElementById("count").textContent=`${items.length} mostradas · ${ns} piden · ${no} ofrecen · ${np} puntos`;
  renderEnVivo(items); renderMapa(items); renderLista(items); tickAgo();
}

/* ===== En vivo ===== */
function renderEnVivo(items){
  const near=document.getElementById("nearBlock");
  if(userLoc){
    const cercanos=items.filter(p=>conDist(p)!=null&&p.estado!=="resuelto").slice(0,4);
    near.innerHTML=cercanos.length?`<div class="near-block"><div class="h">📍 Más cerca de ti</div>${cercanos.map(p=>feedRow(p,true)).join("")}</div>`:"";
  } else near.innerHTML="";
  const feed=document.getElementById("feed");
  const ordenados=userLoc?items:[...items].sort((a,b)=>new Date(b.created_at)-new Date(a.created_at));
  feed.innerHTML=ordenados.length?ordenados.map(p=>feedRow(p,false)).join(""):`<div class="empty"><div class="big">📡</div>Aún no hay publicaciones. En cuanto alguien publique, aparecerá aquí al instante.</div>`;
}
function feedRow(p,compact){
  const t=p.tipo, m=META[t]||META.solicitud, resuelto=p.estado==="resuelto";
  const d=conDist(p), dist=d!=null?`<span class="dist">${fmtDist(d)}</span>`:"";
  const cats=(p.categorias||[]).map(c=>`<span>${esc(c)}</span>`).join("");
  return `<article class="fitem ${resuelto?'resuelto':t}">
    <div class="av">${resuelto?'✓':m.emoji}</div>
    <div class="ct">
      <div class="toprow">
        <span class="kind ${t}">${resuelto?'Resuelto':m.kind}</span>${dist}
        <span class="when">· ${tiempo(p.created_at)}</span>
      </div>
      <h3>${esc(p.nombre||'Anónimo')}</h3>
      <div class="desc">${esc(p.descripcion||'')}</div>
      ${!compact&&cats?`<div class="cats">${cats}</div>`:""}
      <div class="fmeta">
        ${p.personas?`<span>👥 ${p.personas} personas</span>`:""}
        ${p.direccion?`<span>📍 ${esc(p.direccion)}</span>`:""}
      </div>
      <div class="facts">
        ${p.telefono?`<a class="btn-sm btn-wa" href="${waLink(p)}" target="_blank">WhatsApp</a>`:""}
        ${p.latitud!=null?`<a class="btn-sm btn-loc" href="https://www.google.com/maps?q=${p.latitud},${p.longitud}" target="_blank">Cómo llegar</a>`:""}
        ${!resuelto&&t!=='punto'?`<button class="btn-sm btn-done" onclick="marcarResuelto('${p.id}')">Resuelto</button>`:""}
      </div>
    </div>
  </article>`;
}

/* ===== Mapa ===== */
function renderMapa(items){
  markers.forEach(m=>map.removeLayer(m)); markers=[];
  const pts=[];
  items.forEach(p=>{
    if(p.latitud==null||p.longitud==null)return;
    const color=p.estado==="resuelto"?COLORS.resuelto:COLORS[p.tipo];
    const mk=L.marker([p.latitud,p.longitud],{icon:pin(color)}).addTo(map);
    mk.bindPopup(popupHTML(p)); markers.push(mk); pts.push([p.latitud,p.longitud]);
  });
  if(userLoc){
    if(youMarker)map.removeLayer(youMarker);
    youMarker=L.marker([userLoc.lat,userLoc.lng],{icon:L.divIcon({className:"",html:`<div style="width:18px;height:18px;border-radius:50%;background:#16386E;border:3px solid #fff;box-shadow:0 0 0 4px rgba(22,56,110,.25)"></div>`,iconSize:[18,18],iconAnchor:[9,9]})}).addTo(map).bindPopup("Tú estás aquí");
    pts.push([userLoc.lat,userLoc.lng]);
  }
  if(pts.length)map.fitBounds(pts,{padding:[45,45],maxZoom:14});
}
function popupHTML(p){
  const m=META[p.tipo]||META.solicitud, d=conDist(p);
  const wa=p.telefono?`<a href="${waLink(p)}" target="_blank" style="display:inline-block;margin-top:6px;background:#25D366;color:#fff;padding:6px 10px;border-radius:8px;font-weight:600">WhatsApp</a>`:"";
  const cats=(p.categorias||[]).map(c=>`<span style="font-size:11px;background:#EEF2F8;color:#475467;padding:2px 6px;border-radius:5px;margin:2px 2px 0 0;display:inline-block">${esc(c)}</span>`).join("");
  return `<div style="font-family:Inter,sans-serif;min-width:180px;max-width:230px">
    <div style="font-weight:800;color:${m.color};font-size:12px;text-transform:uppercase">${m.emoji} ${m.kind}${p.estado==='resuelto'?' · resuelto':''}</div>
    <div style="font-weight:700;margin:3px 0">${esc(p.nombre||'Anónimo')}</div>
    <div style="font-size:13px;color:#344054">${esc(p.descripcion||'')}</div>
    <div style="margin-top:4px">${cats}</div>
    ${p.direccion?`<div style="font-size:12px;color:#667085;margin-top:5px">📍 ${esc(p.direccion)}</div>`:''}
    ${d!=null?`<div style="font-size:12px;color:#16386E;font-weight:700;margin-top:3px">${fmtDist(d)} de ti</div>`:''}
    ${wa}
  </div>`;
}

/* ===== Lista ===== */
function renderLista(items){
  const grid=document.getElementById("grid");
  if(!items.length){grid.innerHTML=`<div class="empty" style="grid-column:1/-1"><div class="big">🌱</div>No hay publicaciones aquí todavía.</div>`;return;}
  grid.innerHTML=items.map(p=>{
    const t=p.tipo,m=META[t]||META.solicitud,resuelto=p.estado==="resuelto",d=conDist(p);
    const tagClass=resuelto?"resuelto":t, tagText=resuelto?"✓ Resuelto":`${m.emoji} ${m.kind}`;
    const cats=(p.categorias||[]).map(c=>`<span>${esc(c)}</span>`).join("");
    return `<article class="card">
      ${p.foto_url?`<div class="ph" style="background-image:url('${esc(p.foto_url)}')"></div>`:""}
      <div class="body">
        <span class="tag ${tagClass}">${tagText}</span>
        <h3>${esc(p.nombre||"Anónimo")}</h3>
        <div class="desc">${esc(p.descripcion||"")}</div>
        ${cats?`<div class="cats">${cats}</div>`:""}
        <div class="fmeta">
          ${d!=null?`<span class="dist">${fmtDist(d)}</span>`:""}
          ${p.personas?`<span>👥 ${p.personas}</span>`:""}
          ${p.direccion?`<span>📍 ${esc(p.direccion)}</span>`:""}
          <span>🕒 ${tiempo(p.created_at)}</span>
        </div>
      </div>
      <div class="card-actions">
        ${p.telefono?`<a class="btn-sm btn-wa" href="${waLink(p)}" target="_blank">WhatsApp</a>`:""}
        ${p.latitud!=null?`<a class="btn-sm btn-loc" href="https://www.google.com/maps?q=${p.latitud},${p.longitud}" target="_blank">Cómo llegar</a>`:""}
        ${!resuelto&&t!=='punto'?`<button class="btn-sm btn-done" onclick="marcarResuelto('${p.id}')">Resuelto</button>`:""}
      </div>
    </article>`;
  }).join("");
}

/* ===== Utils ===== */
function esc(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function waLink(p){const n=(p.telefono||"").replace(/[^\d]/g,"");const num=n.startsWith("58")?n:("58"+n.replace(/^0/,""));return `https://wa.me/${num}?text=${encodeURIComponent("Hola, te escribo desde Red de Ayuda sobre tu publicación.")}`;}
function tiempo(ts){const d=(Date.now()-new Date(ts).getTime())/1000;if(d<60)return"hace instantes";if(d<3600)return`hace ${Math.floor(d/60)} min`;if(d<86400)return`hace ${Math.floor(d/3600)} h`;return`hace ${Math.floor(d/86400)} d`;}
function tickAgo(){const s=Math.round((Date.now()-lastSync)/1000);document.getElementById("liveAgo").textContent=s<5?"Actualizado ahora":`Actualizado hace ${s<60?s+" s":Math.floor(s/60)+" min"}`;}

/* ===== Ubicación del usuario ===== */
function setUserLoc(lat,lng,label){
  userLoc={lat,lng,label};
  document.getElementById("locInput").classList.add("hidden");
  document.getElementById("locSet").classList.remove("hidden");
  document.getElementById("locName").textContent=label;
  render(); if(vista==="mapa")setTimeout(()=>map.invalidateSize(),80);
}
document.getElementById("locGps").addEventListener("click",()=>{
  const msg=document.getElementById("locMsg");
  if(!navigator.geolocation){msg.className="loc-msg err";msg.textContent="Tu dispositivo no permite GPS. Escribe tu zona arriba.";return;}
  msg.className="loc-msg";msg.textContent="Obteniendo tu ubicación…";
  navigator.geolocation.getCurrentPosition(
    p=>setUserLoc(p.coords.latitude,p.coords.longitude,"tu ubicación actual"),
    ()=>{msg.className="loc-msg err";msg.textContent="No pudimos obtener tu GPS. Escribe tu zona y pulsa Buscar.";}
  );
});
async function buscarDireccion(){
  const q=document.getElementById("addrInput").value.trim(); const msg=document.getElementById("locMsg");
  if(!q){msg.textContent="Escribe una zona, sector o ciudad.";return;}
  msg.className="loc-msg";msg.textContent="Buscando esa ubicación…";
  try{
    const r=await fetch(`https://nominatim.openstreetmap.org/search?format=jsonv2&limit=1&countrycodes=ve&q=${encodeURIComponent(q)}`,{headers:{'Accept-Language':'es'}});
    const j=await r.json();
    if(j&&j[0])setUserLoc(parseFloat(j[0].lat),parseFloat(j[0].lon),q);
    else{msg.className="loc-msg err";msg.textContent="No encontramos esa zona. Prueba con otra referencia o usa el GPS.";}
  }catch(e){msg.className="loc-msg err";msg.textContent="No se pudo buscar ahora. Intenta con el GPS.";}
}
document.getElementById("addrGo").addEventListener("click",buscarDireccion);
document.getElementById("addrInput").addEventListener("keydown",e=>{if(e.key==="Enter")buscarDireccion();});
document.getElementById("locClear").addEventListener("click",()=>{
  userLoc=null; if(youMarker){map.removeLayer(youMarker);youMarker=null;}
  document.getElementById("locSet").classList.add("hidden");
  document.getElementById("locInput").classList.remove("hidden");
  document.getElementById("addrInput").value="";
  document.getElementById("locMsg").className="loc-msg";
  document.getElementById("locMsg").textContent="Al indicar tu ubicación, te mostramos lo más cercano primero y la distancia a cada lugar.";
  render();
});

/* ===== Filtros y vistas ===== */
document.getElementById("filters").addEventListener("click",e=>{const b=e.target.closest("[data-f]");if(!b)return;filtro=b.dataset.f;document.querySelectorAll("#filters .chip-f").forEach(x=>x.classList.toggle("on",x===b));render();});
document.getElementById("viewSeg").addEventListener("click",e=>{
  const b=e.target.closest("[data-view]");if(!b)return;vista=b.dataset.view;
  document.querySelectorAll("#viewSeg button").forEach(x=>x.classList.toggle("on",x===b));
  document.getElementById("envivoView").classList.toggle("hidden",vista!=="envivo");
  document.getElementById("mapView").classList.toggle("hidden",vista!=="mapa");
  document.getElementById("listView").classList.toggle("hidden",vista!=="lista");
  if(vista==="mapa")setTimeout(()=>map.invalidateSize(),100);
});

/* ===== Marcar resuelto ===== */
async function marcarResuelto(id){if(!sb)return;const{error}=await sb.from("publicaciones").update({estado:"resuelto"}).eq("id",id);if(!error)cargar();}

/* ===== FAB ===== */
const fab=document.getElementById("fab");
document.getElementById("fabBtn").addEventListener("click",()=>fab.classList.toggle("open"));
document.addEventListener("click",e=>{if(!fab.contains(e.target))fab.classList.remove("open");});

/* ===== Formulario ===== */
const overlay=document.getElementById("overlay"); let pickMap=null,pickMarker=null;
function openForm(tipo){
  fab.classList.remove("open");
  tipoActual=tipo; catsSel.clear(); coords={lat:null,lng:null}; fotoFile=null;
  const m=META[tipo];
  document.getElementById("formTitle").textContent=m.titulo;
  document.getElementById("formSub").textContent=m.sub;
  document.getElementById("nameLabel").innerHTML=m.name;
  document.getElementById("descLabel").innerHTML=m.desc;
  document.getElementById("descripcion").placeholder=m.descPh;
  document.getElementById("catLabel").innerHTML=m.cat;
  document.getElementById("persLabel").innerHTML=m.pers;
  const sub=document.getElementById("submitBtn"); sub.className="submit "+tipo; sub.textContent=tipo==='punto'?"Registrar punto":"Publicar";
  document.getElementById("form").reset();
  document.getElementById("filebox").className="filebox"; document.getElementById("filebox").textContent="📷 Toca para añadir una foto";
  document.getElementById("locStatus").textContent=""; document.getElementById("locStatus").className="loc-status";
  document.getElementById("pickmap").style.display="none"; document.getElementById("formMsg").textContent="";
  document.getElementById("dupWarn").classList.remove("show"); document.getElementById("dupWarn").innerHTML=""; fotoHashCache=null; fotoHashFor=null;
  document.getElementById("cats").innerHTML=CATEGORIAS.map(c=>`<button type="button" data-c="${c}">${c}</button>`).join("");
  overlay.classList.add("show"); document.body.style.overflow="hidden";
}
function closeForm(){overlay.classList.remove("show");document.body.style.overflow="";}
overlay.addEventListener("click",e=>{if(e.target===overlay)closeForm();});
document.getElementById("cats").addEventListener("click",e=>{const b=e.target.closest("[data-c]");if(!b)return;const c=b.dataset.c;if(catsSel.has(c)){catsSel.delete(c);b.classList.remove("on");}else{catsSel.add(c);b.classList.add("on");}});

async function geocodeDireccion(){
  const q=document.getElementById("direccion").value.trim();
  const st=document.getElementById("locStatus");
  if(!q){st.className="loc-status err";st.textContent="Escribe primero tu dirección en el campo de arriba.";return false;}
  st.className="loc-status";st.textContent="Buscando esa dirección…";
  try{
    const r=await fetch(`https://nominatim.openstreetmap.org/search?format=jsonv2&limit=1&countrycodes=ve&q=${encodeURIComponent(q)}`,{headers:{'Accept-Language':'es'}});
    const j=await r.json();
    if(j&&j[0]){coords={lat:parseFloat(j[0].lat),lng:parseFloat(j[0].lon)};st.className="loc-status ok";st.textContent="✓ Dirección ubicada. Si el punto no es exacto, muévelo en el mapa.";setPickMarker();return true;}
    st.className="loc-status err";st.textContent="No encontramos esa dirección. Prueba a marcarla en el mapa.";return false;
  }catch(e){st.className="loc-status err";st.textContent="No se pudo buscar ahora. Marca la ubicación en el mapa.";return false;}
}
document.getElementById("addrBtn").addEventListener("click",geocodeDireccion);
document.getElementById("geoBtn").addEventListener("click",()=>{
  const st=document.getElementById("locStatus");
  if(!navigator.geolocation){st.className="loc-status err";st.textContent="Sin GPS. Usa “Marcar en el mapa”.";return;}
  st.className="loc-status";st.textContent="Obteniendo tu ubicación…";
  navigator.geolocation.getCurrentPosition(p=>{coords={lat:p.coords.latitude,lng:p.coords.longitude};st.className="loc-status ok";st.textContent="✓ Ubicación capturada.";setPickMarker();},()=>{st.className="loc-status err";st.textContent="No pudimos obtenerla. Usa “Marcar en el mapa”.";});
});
document.getElementById("pickBtn").addEventListener("click",()=>{
  const el=document.getElementById("pickmap");el.style.display="block";
  if(!pickMap){pickMap=L.map("pickmap").setView([coords.lat||8.0,coords.lng||-66.0],coords.lat?14:6);L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",{maxZoom:19,attribution:"© OSM"}).addTo(pickMap);pickMap.on("click",ev=>{coords={lat:ev.latlng.lat,lng:ev.latlng.lng};setPickMarker();const st=document.getElementById("locStatus");st.className="loc-status ok";st.textContent="✓ Ubicación marcada.";});}
  setTimeout(()=>pickMap.invalidateSize(),120);
});
function setPickMarker(){if(!pickMap||coords.lat==null)return;pickMap.setView([coords.lat,coords.lng],14);if(pickMarker)pickMarker.setLatLng([coords.lat,coords.lng]);else pickMarker=L.marker([coords.lat,coords.lng]).addTo(pickMap);document.getElementById("pickmap").style.display="block";setTimeout(()=>pickMap.invalidateSize(),100);}

document.getElementById("foto").addEventListener("change",e=>{fotoFile=e.target.files[0]||null;const fb=document.getElementById("filebox");if(fotoFile){fb.className="filebox has";fb.textContent="✓ "+fotoFile.name;}});
function comprimir(file){return new Promise(res=>{const img=new Image();const url=URL.createObjectURL(file);img.onload=()=>{const max=1280;let w=img.width,h=img.height;if(w>max||h>max){const r=Math.min(max/w,max/h);w=Math.round(w*r);h=Math.round(h*r);}const c=document.createElement("canvas");c.width=w;c.height=h;c.getContext("2d").drawImage(img,0,0,w,h);c.toBlob(b=>{URL.revokeObjectURL(url);res(b||file);},"image/jpeg",.8);};img.onerror=()=>res(file);img.src=url;});}

/* ===== Detección de duplicados ===== */
function aHash(file){return new Promise(res=>{const img=new Image();const url=URL.createObjectURL(file);img.onload=()=>{const s=8,c=document.createElement("canvas");c.width=s;c.height=s;const ctx=c.getContext("2d");ctx.drawImage(img,0,0,s,s);const d=ctx.getImageData(0,0,s,s).data;const g=[];let sum=0;for(let i=0;i<d.length;i+=4){const v=.299*d[i]+.587*d[i+1]+.114*d[i+2];g.push(v);sum+=v;}const avg=sum/g.length;let bits="";for(const v of g)bits+=(v>=avg?"1":"0");let hex="";for(let i=0;i<64;i+=4)hex+=parseInt(bits.substr(i,4),2).toString(16);URL.revokeObjectURL(url);res(hex);};img.onerror=()=>{URL.revokeObjectURL(url);res(null);};img.src=url;});}
function hamming(a,b){if(!a||!b||a.length!==b.length)return 99;let d=0;for(let i=0;i<a.length;i++){let x=parseInt(a[i],16)^parseInt(b[i],16);while(x){d+=x&1;x>>=1;}}return d;}
function normAddr(s){return (s||"").toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g,"").replace(/[^a-z0-9\s]/g," ").replace(/\s+/g," ").trim();}
let fotoHashCache=null, fotoHashFor=null;
async function getFotoHash(){if(!fotoFile)return null;if(fotoHashFor===fotoFile&&fotoHashCache!==null)return fotoHashCache;fotoHashCache=await aHash(fotoFile);fotoHashFor=fotoFile;return fotoHashCache;}
function buscarDuplicado(fhash){
  const dir=normAddr(document.getElementById("direccion").value);
  if(fhash){for(const p of publicaciones){if(p.foto_hash&&hamming(p.foto_hash,fhash)<=6)return{p,motivo:"una foto muy parecida"};}}
  if(dir&&dir.length>=5){for(const p of publicaciones){if(normAddr(p.direccion)===dir)return{p,motivo:"la misma dirección"};}}
  for(const p of publicaciones){if(p.estado==="resuelto"||p.latitud==null||p.tipo!==tipoActual)continue;if(distKm(coords.lat,coords.lng,p.latitud,p.longitud)<0.05)return{p,motivo:"un punto a pocos metros de aquí"};}
  return null;
}
function mostrarDup(dup){
  const p=dup.p,m=META[p.tipo]||META.solicitud,w=document.getElementById("dupWarn");
  w.innerHTML=`<div class="dw-h">⚠️ Esto ya parece estar señalado</div>
    <p>Encontramos ${dup.motivo}, publicado ${tiempo(p.created_at)}:</p>
    <div class="dw-card"><b>${m.emoji} ${esc(p.nombre||'Anónimo')}</b><br>${esc((p.descripcion||'').slice(0,100))}${p.direccion?`<br>📍 ${esc(p.direccion)}`:''}</div>
    <p class="dw-q">Si es el mismo caso, no hace falta publicarlo otra vez. Si es uno distinto, puedes continuar.</p>
    <div class="dw-acts">
      <button type="button" class="dw-cancel" onclick="closeForm()">Ya está señalado, cerrar</button>
      <button type="button" class="dw-force" onclick="enviar(true)">Es distinto, publicar igual</button>
    </div>`;
  w.classList.add("show"); w.scrollIntoView({behavior:"smooth",block:"center"});
  document.getElementById("formMsg").textContent="";
}

document.getElementById("submitBtn").addEventListener("click",()=>enviar(false));
async function enviar(forzar){
  const msg=document.getElementById("formMsg");
  const desc=document.getElementById("descripcion").value.trim();
  if(!desc){msg.className="form-msg err";msg.textContent="Escribe una descripción.";return;}
  if(coords.lat==null){msg.className="form-msg err";msg.textContent="Añade la ubicación con uno de los dos botones.";return;}
  if(!sb){msg.className="form-msg err";msg.textContent="La web aún no está conectada a la base de datos.";return;}
  if(coords.lat==null && document.getElementById("direccion").value.trim()){await geocodeDireccion();}
  if(coords.lat==null){msg.className="form-msg err";msg.textContent="Añade la ubicación: escribe tu dirección y pulsa “Usar esta dirección”, o usa el GPS o el mapa.";return;}
  const fhash=await getFotoHash();
  if(!forzar){const dup=buscarDuplicado(fhash);if(dup){mostrarDup(dup);return;}}
  document.getElementById("dupWarn").classList.remove("show");
  const btn=document.getElementById("submitBtn");btn.disabled=true;btn.innerHTML='<span class="spin"></span>Publicando…';msg.textContent="";
  try{
    let foto_url=null;
    if(fotoFile){const blob=await comprimir(fotoFile);const name=`${Date.now()}-${Math.random().toString(36).slice(2,8)}.jpg`;const up=await sb.storage.from("fotos").upload(name,blob,{contentType:"image/jpeg"});if(!up.error)foto_url=sb.storage.from("fotos").getPublicUrl(name).data.publicUrl;}
    const row={tipo:tipoActual,nombre:document.getElementById("nombre").value.trim()||null,telefono:document.getElementById("telefono").value.trim()||null,descripcion:desc,categorias:[...catsSel],personas:parseInt(document.getElementById("personas").value)||null,latitud:coords.lat,longitud:coords.lng,direccion:document.getElementById("direccion").value.trim()||null,foto_url,foto_hash:fhash,estado:"activo"};
    const {error}=await sb.from("publicaciones").insert(row); if(error)throw error;
    msg.className="form-msg ok";msg.textContent="✓ ¡Publicado! Gracias.";await cargar();setTimeout(closeForm,800);
  }catch(err){console.error(err);msg.className="form-msg err";msg.textContent="No se pudo publicar. Revisa tu conexión e inténtalo otra vez.";}
  finally{btn.disabled=false;btn.textContent=tipoActual==='punto'?"Registrar punto":"Publicar";}
}

/* ===== Compartir ===== */
document.getElementById("shareBtn").addEventListener("click",async()=>{const data={title:"Red de Ayuda · Terremoto Venezuela",text:"Pide o ofrece ayuda tras el terremoto.",url:location.href};if(navigator.share){try{await navigator.share(data);}catch(e){}}else{try{await navigator.clipboard.writeText(location.href);alert("Enlace copiado para compartir.");}catch(e){}}});

/* ===== Inicio ===== */
cargar();
setInterval(cargar,20000);
setInterval(tickAgo,1000);
</script>
</body>
</html>
