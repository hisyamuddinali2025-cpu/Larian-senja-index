<title>Larian Senja</title>
<meta name="claude:search" content="Game 3D larian tanpa henti di jalan raya bandar ketika senja, dengan deretan rumah kedai, lampu jalan, pokok kelapa sawit dan langit matahari terbenam yang beransur gelap. Ada 10 level yang makin laju dan susah dengan garisan penamat, serta Mod Tanpa Henti. Pemain berlari, tukar lorong untuk elak van dan lori, lompat atas penghadang jalan dan kutip syiling emas sambil kelajuan meningkat. Ada muzik latar, kesan bunyi, dan Kedai Skin untuk tukar syiling dengan watak baru seperti Baju Melayu, Ninja, Robot Emas dan Raja Senja. Kawalan papan kekunci, leret skrin atau butang sentuh. Serupa game endless runner seperti Subway Surfers.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Lilita+One&family=Nunito:wght@600;800&display=swap">
<style>
/* Layout: full-screen WebGL canvas, HUD pinned to safe-area edges, centered modal cards */
:root{
  --bg:#2b1b4f; --ink:#fff6ea; --sun:#ffb347; --coral:#e2474b; --card:rgba(28,18,44,.82);
  --display:"Lilita One","Arial Rounded MT Bold",system-ui,sans-serif;
  --body:"Nunito",system-ui,-apple-system,"Segoe UI",sans-serif;
  color-scheme:dark;
}
html,body{height:100%}
body{background:var(--bg);color:var(--ink);font-family:var(--body);overflow:hidden;touch-action:none;user-select:none;-webkit-user-select:none}
#game{position:fixed;inset:0;display:block;width:100%;height:100%}
.hud{position:fixed;z-index:5;top:0;left:0;right:0;display:flex;justify-content:space-between;align-items:flex-start;gap:12px;
  padding-top:calc(env(safe-area-inset-top,0px) + 12px);padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));pointer-events:none}
.stat{background:var(--card);border-radius:14px;padding:8px 14px;min-width:92px;backdrop-filter:blur(6px);-webkit-backdrop-filter:blur(6px)}
.stat small{display:block;font-size:11px;letter-spacing:.12em;text-transform:uppercase;opacity:.7}
.stat b{font-family:var(--display);font-weight:400;font-size:26px;font-variant-numeric:tabular-nums;line-height:1.1}
.stat.coin b{color:var(--sun)}
.pause{pointer-events:auto;border:0;background:var(--card);color:var(--ink);width:44px;height:44px;border-radius:50%;font-size:18px;cursor:pointer}
.overlay{position:fixed;inset:0;display:grid;place-items:center;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));background:rgba(20,10,30,.3)}
.panel{background:var(--card);border-radius:24px;padding:28px 26px;max-width:380px;width:100%;text-align:center;display:grid;gap:14px;box-shadow:0 20px 60px rgba(0,0,0,.4);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px)}
.panel h1{font-family:var(--display);font-weight:400;font-size:clamp(40px,11vw,58px);line-height:.95;margin:0;color:var(--sun);text-wrap:balance;text-shadow:0 4px 0 var(--coral)}
.panel p{margin:0;line-height:1.5;opacity:.92}
.keys{display:grid;grid-template-columns:auto 1fr;gap:6px 12px;text-align:left;font-size:14px;margin:4px auto 0}
.keys kbd{font-family:var(--body);font-weight:800;background:rgba(255,255,255,.12);border-radius:6px;padding:2px 8px;white-space:nowrap}
.big{font-family:var(--display);font-size:24px;border:0;border-radius:16px;padding:14px 20px;background:var(--sun);color:#3a1d10;cursor:pointer;box-shadow:0 5px 0 #c26a1e}
.big:active{transform:translateY(3px);box-shadow:0 2px 0 #c26a1e}
.big:focus-visible,.pause:focus-visible,.pad button:focus-visible{outline:3px solid var(--ink);outline-offset:3px}
.result{display:flex;justify-content:center;gap:14px}
.result .stat{min-width:0;flex:1}
.pad{position:fixed;left:0;right:0;bottom:0;display:flex;justify-content:space-between;align-items:flex-end;
  padding-bottom:calc(env(safe-area-inset-bottom,0px) + 16px);padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));pointer-events:none}
.pad button{pointer-events:auto;width:64px;height:64px;border-radius:50%;border:0;background:var(--card);color:var(--ink);font-size:26px;cursor:pointer;touch-action:none}
.pad .mid{width:76px;height:76px;background:var(--coral)}
@media (hover:hover) and (pointer:fine){.pad{display:none}}
.ghost{font-family:var(--display);font-size:20px;border:2px solid rgba(255,246,234,.35);border-radius:16px;padding:10px 20px;background:transparent;color:var(--ink);cursor:pointer}
.ghost:focus-visible,.skin button:focus-visible{outline:3px solid var(--ink);outline-offset:3px}
.gold{color:var(--sun)}
.shop{max-height:calc(100% - 32px);overflow:auto}
.skins{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.skin{background:rgba(255,255,255,.07);border-radius:16px;padding:12px 10px;display:grid;gap:8px;justify-items:center;border:2px solid transparent}
.skin.on{border-color:var(--sun)}
.skin b{font-size:14px}
.fig{position:relative;width:44px;height:72px}
.fig div{position:absolute}
.fig .h{left:12px;top:8px;width:20px;height:20px;border-radius:50%}
.fig .hat{left:10px;top:2px;width:24px;height:11px;border-radius:12px 12px 3px 3px;z-index:1}
.fig .b{left:8px;top:28px;width:28px;height:24px;border-radius:6px}
.fig .l{left:11px;top:52px;width:22px;height:20px;border-radius:0 0 4px 4px}
.skin button{font-family:var(--body);font-weight:800;font-size:13px;border:0;border-radius:10px;padding:8px 10px;width:100%;cursor:pointer;background:var(--sun);color:#3a1d10}
.skin button:disabled{background:rgba(255,255,255,.12);color:var(--ink);cursor:default}
.levels{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:8px}
.lvl{font-family:var(--display);font-size:22px;border:0;border-radius:12px;aspect-ratio:1;max-width:100%;background:rgba(255,255,255,.1);color:var(--ink);cursor:pointer;display:grid;place-items:center;line-height:1;padding:0}
.lvl small{display:block;font-family:var(--body);font-size:10px;font-weight:800;margin-top:3px;opacity:.8}
.lvl.done{background:var(--sun);color:#3a1d10}
.lvl.next{box-shadow:inset 0 0 0 2px var(--sun)}
.lvl:disabled{opacity:.4;cursor:default}
.lvl:focus-visible{outline:3px solid var(--ink);outline-offset:2px}
.lvname{font-size:14px;font-weight:800;min-height:1.5em}
.prog{height:5px;border-radius:3px;background:rgba(255,255,255,.18);margin-top:5px;overflow:hidden}
.prog i{display:block;height:100%;width:0;background:var(--sun)}
.flash{position:fixed;inset:0;background:var(--coral);opacity:0;pointer-events:none;transition:opacity .4s}
.vignette{position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at 50% 45%,transparent 55%,rgba(10,5,20,.45) 100%)}
#loading{position:fixed;inset:0;display:grid;place-items:center;font-family:var(--display);font-size:22px;background:var(--bg);color:var(--ink);z-index:20}
</style>

<div id="loading">Memuatkan bandar…</div>
<canvas id="game" aria-label="Game Larian Senja"></canvas>
<div class="vignette"></div>
<div class="flash" id="flash"></div>

<div class="hud">
  <div style="display:flex;gap:10px">
    <div class="stat"><small id="lvLabel">Level 1</small><b id="dist">0</b><div class="prog"><i id="progBar"></i></div></div>
    <div class="stat coin"><small>Syiling</small><b id="coins">0</b></div>
  </div>
  <div style="display:flex;gap:10px">
    <button class="pause" id="muteBtn" aria-label="Bunyi: hidup">🔊</button>
    <button class="pause" id="pauseBtn" aria-label="Jeda">❚❚</button>
  </div>
</div>

<div class="pad" id="pad">
  <button id="bL" aria-label="Ke kiri">◀</button>
  <button id="bJ" class="mid" aria-label="Lompat">▲</button>
  <button id="bR" aria-label="Ke kanan">▶</button>
</div>

<div class="overlay" id="startScreen">
  <div class="panel">
    <h1>Larian Senja</h1>
    <p>Lari di jalan bandar sebelum malam tiba. Elak van dan lori, awas van berlampu kecemasan yang menukar lorong, lompat atas penghadang jalan dan kutip syiling emas. Ada 10 level: setiap satu lebih laju, lebih padat dan lebih gelap. Sampai ke garisan penamat untuk buka level seterusnya.</p>
    <div class="keys">
      <kbd>← →</kbd><span>Tukar lorong (atau leret kiri/kanan)</span>
      <kbd>↑ / Space</kbd><span>Lompat (atau leret ke atas)</span>
      <kbd>P</kbd><span>Jeda</span>
      <kbd>M</kbd><span>Hidupkan / matikan bunyi</span>
    </div>
    <p style="font-size:13px;opacity:.8">Rekod Tanpa Henti: <b id="bestStart">0</b> · Dompet: <b class="gold" id="walletStart">0</b> syiling</p>
    <button class="big" id="startBtn">Pilih Level</button>
    <button class="ghost" id="shopBtn1">Kedai Skin</button>
  </div>
</div>

<div class="overlay" id="overScreen" hidden>
  <div class="panel">
    <h1 id="overTitle">Terlanggar!</h1>
    <div class="result">
      <div class="stat"><small id="fsLabel">Markah</small><b id="finalScore">0</b></div>
      <div class="stat coin"><small id="fbLabel">Terbaik</small><b id="finalBest">0</b></div>
    </div>
    <p id="overNote" style="font-size:14px"></p>
    <p style="font-size:14px">Dompet: <b class="gold" id="walletOver">0</b> syiling</p>
    <button class="big" id="againBtn">Cuba Lagi</button>
    <button class="ghost" id="lvBtn2">Pilih Level</button>
    <button class="ghost" id="shopBtn2">Kedai Skin</button>
  </div>
</div>

<div class="overlay" id="shopScreen" hidden>
  <div class="panel shop">
    <h1>Kedai Skin</h1>
    <p>Dompet: <b class="gold" id="walletShop">0</b> syiling</p>
    <div class="skins" id="skinList"></div>
    <button class="big" id="shopBack">Kembali</button>
  </div>
</div>

<div class="overlay" id="lvScreen" hidden>
  <div class="panel shop">
    <h1>Pilih Level</h1>
    <p style="font-size:14px">Setiap level lebih laju dan lebih padat. Tamatkan satu level untuk buka yang seterusnya dan dapat bonus syiling.</p>
    <div class="levels" id="levelGrid"></div>
    <p class="lvname" id="lvInfo"></p>
    <button class="ghost" id="endlessBtn">Mod Tanpa Henti</button>
    <button class="big" id="lvBack">Kembali</button>
  </div>
</div>

<div class="overlay" id="clearScreen" hidden>
  <div class="panel">
    <h1 id="clearTitle">Level Selesai!</h1>
    <p id="clearNote"></p>
    <p style="font-size:14px">Dompet: <b class="gold" id="walletClear">0</b> syiling</p>
    <button class="big" id="nextBtn">Level Seterusnya</button>
    <button class="ghost" id="lvBtn3">Pilih Level</button>
  </div>
</div>

<div class="overlay" id="pauseScreen" hidden>
  <div class="panel">
    <h1>Jeda</h1>
    <button class="big" id="resumeBtn">Sambung</button>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/objects/Sky.js"></script>
<script>
(function(){
const $=id=>document.getElementById(id);
const canvas=$('game');
const MOBILE=matchMedia('(pointer:coarse)').matches;
const renderer=new THREE.WebGLRenderer({canvas,antialias:true,powerPreference:'high-performance'});
renderer.setPixelRatio(Math.min(devicePixelRatio,MOBILE?1.5:2));
renderer.outputEncoding=THREE.sRGBEncoding;
renderer.toneMapping=THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure=.62;
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;

const col=h=>new THREE.Color(h).convertSRGBToLinear();
const rnd=(a,b)=>a+Math.random()*(b-a);
const pick=a=>a[Math.floor(Math.random()*a.length)];
const ANISO=renderer.capabilities.getMaxAnisotropy();
function canvasTex(w,h,draw){
  const c=document.createElement('canvas');c.width=w;c.height=h;draw(c.getContext('2d'),w,h);
  const t=new THREE.CanvasTexture(c);t.encoding=THREE.sRGBEncoding;t.anisotropy=ANISO;return t;
}
function speckle(g,w,h,n,lo,hi,a,s=2){for(let i=0;i<n;i++){const v=lo+Math.random()*(hi-lo)|0;g.fillStyle=`rgba(${v},${v},${v},${a})`;g.fillRect(Math.random()*w,Math.random()*h,s,s);}}

const scene=new THREE.Scene();
const FOGC=col(0xc98f78);
scene.fog=new THREE.FogExp2(FOGC.clone(),.011);

const camera=new THREE.PerspectiveCamera(62,1,.1,1000);
camera.position.set(0,2.6,6.2);

// ---------- Sky & sunlight ----------
let sky=null,skyU=null;
const sunDir=new THREE.Vector3();
if(THREE.Sky){
  sky=new THREE.Sky();sky.scale.setScalar(900);scene.add(sky);
  skyU=sky.material.uniforms;
  skyU.turbidity.value=9;skyU.rayleigh.value=2.2;skyU.mieCoefficient.value=.006;skyU.mieDirectionalG.value=.86;
}else{
  scene.background=canvasTex(2,256,(g)=>{const gr=g.createLinearGradient(0,0,0,256);
    gr.addColorStop(0,'#2b2a5a');gr.addColorStop(.55,'#c2667a');gr.addColorStop(.8,'#f29a6a');gr.addColorStop(1,'#ffcf8a');g.fillStyle=gr;g.fillRect(0,0,2,256);});
}
const hemi=new THREE.HemisphereLight(col(0xbfd0ff),col(0x5a4038),.55);scene.add(hemi);
const sun=new THREE.DirectionalLight(col(0xffb27a),3);
sun.castShadow=true;
const SM=MOBILE?1024:2048;sun.shadow.mapSize.set(SM,SM);
Object.assign(sun.shadow.camera,{left:-14,right:14,top:24,bottom:-24,near:1,far:90});
sun.shadow.bias=-.0004;sun.shadow.normalBias=.03;
sun.target.position.set(0,0,-10);scene.add(sun);scene.add(sun.target);

const facadeMats=[];
const lampMat=new THREE.MeshStandardMaterial({color:col(0xfff0d0),emissive:col(0xffd39a),emissiveIntensity:.6});
let elev=-99;
function setSun(e){
  if(Math.abs(e-elev)<.02)return;elev=e;
  const phi=THREE.MathUtils.degToRad(90-e),theta=Math.PI+.25;
  sunDir.setFromSphericalCoords(1,phi,theta);
  if(skyU)skyU.sunPosition.value.copy(sunDir);
  const lit=THREE.MathUtils.clamp((e+1.5)/7,0,1),night=1-lit;
  sun.intensity=.15+2.85*lit;
  sun.position.set(sunDir.x*40,Math.max(sunDir.y*40,6),sunDir.z*40-10);
  hemi.intensity=.3+.3*lit;
  renderer.toneMappingExposure=.62+night*.4;
  lampMat.emissiveIntensity=.6+night*3;
  facadeMats.forEach(m=>m.emissiveIntensity=.3+night*1.6);
  scene.fog.color.copy(FOGC).lerp(col(0x2a2840),night*.8);
}
// environment map rendered from the sky, for reflections on paint, glass and coins
function buildEnv(){
  if(!sky)return;
  const pm=new THREE.PMREMGenerator(renderer);
  const es=new THREE.Scene();const s2=new THREE.Sky();s2.scale.setScalar(900);
  for(const k in skyU)s2.material.uniforms[k].value=skyU[k].value;
  es.add(s2);
  scene.environment=pm.fromScene(es,0,.1,1000).texture;pm.dispose();
}

// ---------- Shared geometry cache (vehicles spawn constantly) ----------
const GEO={};
const boxGeo=(w,h,d)=>GEO['b'+w+'_'+h+'_'+d]||(GEO['b'+w+'_'+h+'_'+d]=new THREE.BoxGeometry(w,h,d));
const cylGeo=(r1,r2,h,s)=>GEO['c'+r1+'_'+r2+'_'+h+'_'+s]||(GEO['c'+r1+'_'+r2+'_'+h+'_'+s]=new THREE.CylinderGeometry(r1,r2,h,s));

// ---------- Road, curbs, sidewalks ----------
const ROAD_W=7.2,ROAD_L=240,TILE=8;
const roadTex=canvasTex(512,512,(g,w,h)=>{
  g.fillStyle='#45474b';g.fillRect(0,0,w,h);
  speckle(g,w,h,26000,30,110,.55,2);speckle(g,w,h,4000,120,170,.5,1);
  [-2,0,2].forEach(x=>{const u=(x+3.6)/7.2*w;[-.55,.55].forEach(o=>{const cx=u+o/7.2*w;const gr=g.createLinearGradient(cx-18,0,cx+18,0);gr.addColorStop(0,'rgba(20,20,22,0)');gr.addColorStop(.5,'rgba(20,20,22,.28)');gr.addColorStop(1,'rgba(20,20,22,0)');g.fillStyle=gr;g.fillRect(cx-18,0,36,h);});});
  for(let i=0;i<3;i++){g.fillStyle=`rgba(${pick([40,58,64])},60,66,.5)`;g.fillRect(rnd(40,420),rnd(0,440),rnd(30,80),rnd(30,70));}
  g.strokeStyle='rgba(15,15,15,.55)';g.lineWidth=1.2;
  for(let i=0;i<5;i++){g.beginPath();let x=rnd(0,w),y=rnd(0,h);g.moveTo(x,y);for(let k=0;k<8;k++){x+=rnd(-12,12);y+=rnd(4,14);g.lineTo(x,y);}g.stroke();}
  const line=(x0,y0,ww,hh)=>{g.fillStyle='rgba(235,232,222,.88)';g.fillRect(x0,y0,ww,hh);
    for(let i=0;i<ww*hh/18;i++){g.fillStyle='rgba(70,70,72,.6)';g.fillRect(x0+Math.random()*ww,y0+Math.random()*hh,1.5,1.5);}};
  [-1,1].forEach(x=>{const u=(x+3.6)/7.2*w;line(u-5,40,10,h*3/8);});
  [-3.35,3.35].forEach(x=>{const u=(x+3.6)/7.2*w;line(u-5,0,10,h);});
});
roadTex.wrapS=roadTex.wrapT=THREE.RepeatWrapping;roadTex.repeat.set(1,ROAD_L/TILE);
const road=new THREE.Mesh(new THREE.PlaneGeometry(ROAD_W,ROAD_L),new THREE.MeshStandardMaterial({map:roadTex,roughness:.88}));
road.rotation.x=-Math.PI/2;road.position.z=-ROAD_L/2+20;road.receiveShadow=true;scene.add(road);

const curbTex=canvasTex(64,256,(g,w,h)=>{for(let i=0;i<4;i++){g.fillStyle=i%2?'#1d1d1f':'#e9e6df';g.fillRect(0,i*64,w,64);}speckle(g,w,h,900,90,160,.35,2);});
curbTex.wrapS=curbTex.wrapT=THREE.RepeatWrapping;curbTex.repeat.set(1,ROAD_L/4);
const walkTex=canvasTex(256,256,(g,w,h)=>{g.fillStyle='#8f877c';g.fillRect(0,0,w,h);
  for(let y=0;y<4;y++)for(let x=0;x<4;x++){const v=150+Math.random()*25|0;g.fillStyle=`rgb(${v},${v-8},${v-18})`;g.fillRect(x*64+2,y*64+2,60,60);}
  speckle(g,w,h,5000,90,190,.35,2);});
walkTex.wrapS=walkTex.wrapT=THREE.RepeatWrapping;walkTex.repeat.set(1.6,ROAD_L/2);
const curbMat=new THREE.MeshStandardMaterial({map:curbTex,roughness:.8});
const curbFaceMat=new THREE.MeshStandardMaterial({color:col(0x8a8780),roughness:.9});
const walkMat=new THREE.MeshStandardMaterial({map:walkTex,roughness:.92});
[-1,1].forEach(s=>{
  const top=new THREE.Mesh(new THREE.PlaneGeometry(.3,ROAD_L),curbMat);top.rotation.x=-Math.PI/2;top.position.set(s*3.75,.16,road.position.z);top.receiveShadow=true;scene.add(top);
  const face=new THREE.Mesh(new THREE.PlaneGeometry(ROAD_L,.16),curbFaceMat);face.rotation.y=s>0?-Math.PI/2:Math.PI/2;face.position.set(s*3.6,.08,road.position.z);scene.add(face);
  const walk=new THREE.Mesh(new THREE.PlaneGeometry(3.3,ROAD_L),walkMat);walk.rotation.x=-Math.PI/2;walk.position.set(s*5.55,.16,road.position.z);walk.receiveShadow=true;scene.add(walk);
});
const scrollTex=[[roadTex,TILE],[curbTex,4],[walkTex,2]];

// ---------- Shophouses, lamps, palms ----------
const SIGNS=['KEDAI RUNCIT','NASI KANDAR','KEDAI KOPI','FARMASI','KEDAI GUNTING','BENGKEL MOTOR','KEDAI EMAS','KEDAI BUKU','ROTI CANAI 24 JAM','KEDAI TELEFON','DOBI','KLINIK','KEDAI KAIN','MAMAK CORNER'];
const SIGNBG=['#b8322c','#1f5f9e','#e2a020','#2c7a4b','#f2efe6','#6a2c8a','#0f6b6b'];
const WALLS=[0xe8d9b5,0xd9e6d6,0xf0c9b0,0xcfe0e8,0xf2e6c4,0xe6c8cf,0xd8d0e6,0xf5efe4];
function facadeTextures(){
  const lit=[];
  const map=canvasTex(256,384,(g,w,h)=>{
    g.fillStyle='#fff';g.fillRect(0,0,w,h);
    speckle(g,w,h,5000,180,250,.25,2);
    for(let i=0;i<6;i++){const x=rnd(0,w),y=rnd(0,200);const gr=g.createLinearGradient(0,y,0,y+80);gr.addColorStop(0,'rgba(90,85,80,.2)');gr.addColorStop(1,'rgba(90,85,80,0)');g.fillStyle=gr;g.fillRect(x,y,rnd(6,18),80);}
    for(let f=0;f<3;f++){
      const y0=f*88+8;
      g.fillStyle='#d6cfc2';g.fillRect(0,y0-6,w,6);
      for(let i=0;i<3;i++){
        const x=22+i*80,ww=50,hh=58;
        g.fillStyle='#ece6da';g.fillRect(x-5,y0+10,ww+10,hh+10);
        const on=Math.random()<.4;lit.push(on?[x,y0+15,ww,hh]:null);
        if(on){g.fillStyle='#f6d9a0';g.fillRect(x,y0+15,ww,hh);}
        else{const gr=g.createLinearGradient(x,y0+15,x+ww,y0+15+hh);gr.addColorStop(0,'#3b4656');gr.addColorStop(.5,'#5f6f82');gr.addColorStop(1,'#2a313c');g.fillStyle=gr;g.fillRect(x,y0+15,ww,hh);}
        g.fillStyle='#ece6da';g.fillRect(x+ww/2-2,y0+15,4,hh);
        if(Math.random()<.4){g.fillStyle='#bdb6aa';g.fillRect(x+ww+8,y0+50,18,14);}
      }
    }
    g.fillStyle='#e5ded1';g.fillRect(0,264,w,8);
    g.fillStyle='#2f2924';g.fillRect(14,272,w-28,h-272);
    const on=Math.random()<.75;
    if(on){g.fillStyle='#f3cf8e';g.fillRect(30,290,w-60,h-300);}
    else{for(let y=290;y<h;y+=6){g.fillStyle=y%12?'#8c8f94':'#a4a7ac';g.fillRect(30,y,w-60,6);}}
    g.fillStyle='#ddd6c9';g.fillRect(0,272,14,h-272);g.fillRect(w-14,272,14,h-272);
    lit.push(on?[30,290,w-60,h-300]:null);
  });
  const emissive=canvasTex(256,384,(g,w,h)=>{g.fillStyle='#000';g.fillRect(0,0,w,h);g.fillStyle='#ffc477';lit.forEach(r=>{if(r)g.fillRect(r[0],r[1],r[2],r[3]);});});
  return{map,emissive};
}
const FACADES=[facadeTextures(),facadeTextures(),facadeTextures(),facadeTextures()];
function signTex(text,bg){
  return canvasTex(512,64,(g,w,h)=>{g.fillStyle=bg;g.fillRect(0,0,w,h);g.strokeStyle='rgba(255,255,255,.6)';g.lineWidth=3;g.strokeRect(5,5,w-10,h-10);
    g.fillStyle=bg==='#f2efe6'?'#b8322c':'#fff';g.font='bold 34px "Arial Black",Arial,sans-serif';g.textAlign='center';g.textBaseline='middle';g.fillText(text,w/2,h/2+2);});
}
const darkMat=new THREE.MeshStandardMaterial({color:col(0x333333)});
const roofMat=new THREE.MeshStandardMaterial({color:col(0x7a4a3a),roughness:.8});
const scenery=[];
const SCN_LEN=144,BLD_D=8;
function building(side,z){
  const g=new THREE.Group();
  const h=pick([7,8.5,10,11.5]);
  const wall=col(pick(WALLS));
  const f=pick(FACADES);
  const map=f.map.clone();map.needsUpdate=true;map.repeat.set(1,h/12);
  const em=f.emissive.clone();em.needsUpdate=true;em.repeat.set(1,h/12);
  const fm=new THREE.MeshStandardMaterial({color:wall,map,emissive:col(0xffffff),emissiveMap:em,emissiveIntensity:.3,roughness:.85});
  facadeMats.push(fm);
  const plain=new THREE.MeshStandardMaterial({color:wall.clone().multiplyScalar(.8),roughness:.9});
  const mats=[plain,plain,roofMat,plain,plain,plain];mats[side<0?0:1]=fm;
  const b=new THREE.Mesh(new THREE.BoxGeometry(8,h,BLD_D-.2),mats);b.position.set(side*11.2,h/2,0);b.receiveShadow=true;g.add(b);
  const corn=new THREE.Mesh(boxGeo(.4,.35,BLD_D-.2),new THREE.MeshStandardMaterial({color:wall.clone().multiplyScalar(.92),roughness:.85}));
  corn.position.set(side*7.25,h-.2,0);g.add(corn);
  const st=signTex(pick(SIGNS),pick(SIGNBG));
  const sm=new THREE.MeshStandardMaterial({map:st,roughness:.5,emissive:col(0xffffff),emissiveMap:st,emissiveIntensity:.25});
  facadeMats.push(sm);
  const sArr=[darkMat,darkMat,darkMat,darkMat,darkMat,darkMat];sArr[side<0?0:1]=sm;
  const sign=new THREE.Mesh(boxGeo(.18,.75,BLD_D-.9),sArr);sign.position.set(side*7.12,3.75,0);g.add(sign);
  const aw=new THREE.Mesh(boxGeo(1.3,.06,BLD_D-.2),new THREE.MeshStandardMaterial({color:col(pick([0x8a3b2e,0x2f5d7a,0x6b6b6b,0x8a7a2e])),roughness:.7}));
  aw.position.set(side*6.6,3.25,0);aw.rotation.z=side*.18;aw.castShadow=true;g.add(aw);
  g.position.z=z;scene.add(g);scenery.push(g);
}
const poleMat=new THREE.MeshStandardMaterial({color:col(0x5d6266),metalness:.7,roughness:.45});
function streetLamp(side,z){
  const g=new THREE.Group();
  const p=new THREE.Mesh(cylGeo(.06,.09,6,10),poleMat);p.position.y=3;p.castShadow=true;g.add(p);
  const arm=new THREE.Mesh(cylGeo(.04,.04,1.6,8),poleMat);arm.rotation.z=Math.PI/2;arm.position.set(-side*.75,5.9,0);g.add(arm);
  const head=new THREE.Mesh(boxGeo(.6,.12,.28),poleMat);head.position.set(-side*1.5,5.85,0);g.add(head);
  const bulb=new THREE.Mesh(boxGeo(.5,.04,.2),lampMat);bulb.position.set(-side*1.5,5.78,0);g.add(bulb);
  g.position.set(side*4.1,.16,z);scene.add(g);scenery.push(g);
}
const trunkMat=new THREE.MeshStandardMaterial({color:col(0x6d5a48),roughness:1});
const frondMat=new THREE.MeshStandardMaterial({color:col(0x2f6a33),roughness:.8,side:THREE.DoubleSide});
const FROND=(()=>{
  const geo=new THREE.PlaneGeometry(.6,2.6,1,8);const p=geo.attributes.position;
  for(let i=0;i<p.count;i++){const y=p.getY(i)+1.3;const t=y/2.6;p.setZ(i,-t*t*1.1);p.setX(i,p.getX(i)*(1-t*.8));p.setY(i,y);}
  geo.computeVertexNormals();return geo;
})();
function palm(side,z){
  const g=new THREE.Group();const h=rnd(4.5,6.5);
  const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.12,.2,h,8,6),trunkMat);trunk.position.y=h/2;trunk.castShadow=true;g.add(trunk);
  for(let i=0;i<9;i++){const f=new THREE.Mesh(FROND,frondMat);f.rotation.order='YXZ';f.position.y=h;f.rotation.y=i/9*Math.PI*2+rnd(-.2,.2);f.rotation.x=rnd(.9,1.3);f.castShadow=true;g.add(f);}
  g.rotation.z=rnd(-.08,.08);g.position.set(side*5.3,.16,z);scene.add(g);scenery.push(g);
}
for(let i=0;i<SCN_LEN/BLD_D;i++){building(-1,-i*BLD_D+8);building(1,-i*BLD_D+8);}
for(let i=0;i<SCN_LEN/24;i++){streetLamp(-1,-i*24+4);streetLamp(1,-i*24-8);palm(-1,-i*24-8);palm(1,-i*24+4);}

// ---------- Player: articulated human figure ----------
const shirt=new THREE.MeshStandardMaterial({color:col(0x3d7bd9),roughness:.85});
const skin=new THREE.MeshStandardMaterial({color:col(0xc98d62),roughness:.55});
const pants=new THREE.MeshStandardMaterial({color:col(0x26324a),roughness:.9});
const shoeMat=new THREE.MeshStandardMaterial({color:col(0xf1f1f1),roughness:.6});
const hairMat=new THREE.MeshStandardMaterial({color:col(0x1d1612),roughness:.7});
const HIP=.98;
const player=new THREE.Group();
const rig=new THREE.Group();player.add(rig);
function seg(mat,r1,r2,len){const m=new THREE.Mesh(new THREE.CylinderGeometry(r1,r2,len,12),mat);m.position.y=-len/2;m.castShadow=true;return m;}
function joint(mat,r){const m=new THREE.Mesh(new THREE.SphereGeometry(r,12,10),mat);m.castShadow=true;return m;}
function leg(x){
  const hip=new THREE.Group();hip.position.set(x,HIP,0);
  hip.add(seg(pants,.085,.068,.46));
  const knee=new THREE.Group();knee.position.y=-.46;hip.add(knee);knee.add(joint(pants,.068));
  knee.add(seg(pants,.066,.05,.44));
  const shoe=new THREE.Mesh(new THREE.BoxGeometry(.11,.09,.28),shoeMat);shoe.position.set(0,-.47,-.06);shoe.castShadow=true;knee.add(shoe);
  rig.add(hip);return{hip,knee};
}
const LL=leg(-.1),LR=leg(.1);
const torso=new THREE.Group();torso.position.y=HIP;rig.add(torso);
const pelvis=new THREE.Mesh(new THREE.CylinderGeometry(.165,.15,.18,14),pants);pelvis.scale.z=.7;pelvis.position.y=.02;pelvis.castShadow=true;torso.add(pelvis);
const chest=new THREE.Mesh(new THREE.CylinderGeometry(.2,.15,.56,14),shirt);chest.scale.z=.62;chest.position.y=.36;chest.castShadow=true;torso.add(chest);
const shoulderBar=new THREE.Mesh(new THREE.CylinderGeometry(.075,.075,.44,10),shirt);shoulderBar.rotation.z=Math.PI/2;shoulderBar.position.y=.6;shoulderBar.castShadow=true;torso.add(shoulderBar);
const neck=new THREE.Mesh(new THREE.CylinderGeometry(.05,.055,.12,10),skin);neck.position.y=.7;torso.add(neck);
const headG=new THREE.Group();headG.position.y=.84;torso.add(headG);
const headM=new THREE.Mesh(new THREE.SphereGeometry(.12,20,16),skin);headM.scale.set(.95,1.15,1.05);headM.castShadow=true;headG.add(headM);
const hair=new THREE.Mesh(new THREE.SphereGeometry(.127,20,12,0,Math.PI*2,0,Math.PI*.55),hairMat);hair.scale.set(.96,1.12,1.08);hair.position.set(0,.01,.01);headG.add(hair);
function arm(x){
  const sh=new THREE.Group();sh.position.set(x,.6,0);torso.add(sh);
  sh.add(joint(shirt,.075));
  sh.add(seg(shirt,.06,.05,.3));
  const el=new THREE.Group();el.position.y=-.3;sh.add(el);
  el.add(seg(skin,.045,.038,.27));
  const hand=joint(skin,.05);hand.position.y=-.3;el.add(hand);
  return{sh,el};
}
const AL=arm(-.24),AR=arm(.24);
AL.sh.rotation.z=-.08;AR.sh.rotation.z=.08;
scene.add(player);

// ---------- Skins & wallet ----------
const SKINS=[
  {id:'biru',name:'Pelari Biru',price:0,shirt:0x3d7bd9,pants:0x26324a,skin:0xc98d62,hat:'cap',hatColor:0xe2474b},
  {id:'melayu',name:'Baju Melayu',price:50,shirt:0x1f8a5b,pants:0x1f8a5b,skin:0xc98d62,hat:'songkok',hatColor:0x1a1a22},
  {id:'harimau',name:'Atlet Harimau',price:120,shirt:0xf28c28,pants:0x1b1b1b,skin:0xa8714a,hat:'band',hatColor:0xfff6ea},
  {id:'ninja',name:'Ninja Malam',price:250,shirt:0x1c1c28,pants:0x1c1c28,skin:0x2a2a38,hat:'band',hatColor:0xe2474b},
  {id:'robot',name:'Robot Emas',price:400,shirt:0xd4a72c,pants:0x8a8f99,skin:0xb8bec8,hat:'helmet',hatColor:0x4fd1ff,metal:true},
  {id:'raja',name:'Raja Senja',price:700,shirt:0x7a2bb8,pants:0x2b1b4f,skin:0xc98d62,hat:'crown',hatColor:0xffcc33}
];
const save={wallet:0,owned:['biru'],skin:'biru',unlocked:1,done:[]};
try{
  save.wallet=+localStorage.getItem('larianSenjaWallet')||0;
  const o=JSON.parse(localStorage.getItem('larianSenjaSkins')||'null');if(Array.isArray(o))save.owned=o;
  save.skin=localStorage.getItem('larianSenjaSkin')||'biru';
  save.unlocked=Math.min(10,Math.max(1,+localStorage.getItem('larianSenjaUnlocked')||1));
  const dn=JSON.parse(localStorage.getItem('larianSenjaDone')||'[]');if(Array.isArray(dn))save.done=dn;
}catch(e){}
if(!save.owned.includes('biru'))save.owned.push('biru');
if(!save.owned.includes(save.skin)||!SKINS.some(s=>s.id===save.skin))save.skin='biru';
function persist(){try{localStorage.setItem('larianSenjaWallet',save.wallet);localStorage.setItem('larianSenjaSkins',JSON.stringify(save.owned));localStorage.setItem('larianSenjaSkin',save.skin);localStorage.setItem('larianSenjaUnlocked',save.unlocked);localStorage.setItem('larianSenjaDone',JSON.stringify(save.done))}catch(e){}}
let hatGroup=null;
function buildHat(s){
  if(hatGroup)headG.remove(hatGroup);
  // hat shapes are authored around a head of radius .28 centred at y 1.9, then scaled onto the real head
  const k=.47;
  hatGroup=new THREE.Group();hatGroup.scale.setScalar(k);hatGroup.position.y=-1.9*k+.02;
  const metal=s.hat==='crown';
  const mat=new THREE.MeshStandardMaterial({color:col(s.hatColor),side:THREE.DoubleSide,metalness:metal?1:0,roughness:metal?.25:(s.hat==='songkok'?.95:.6)});
  const add=(geo,x,y,z,m)=>{const me=new THREE.Mesh(geo,m||mat);me.position.set(x,y,z);me.castShadow=true;hatGroup.add(me);return me;};
  if(s.hat==='cap'){add(new THREE.SphereGeometry(.3,20,10,0,Math.PI*2,0,Math.PI/2),0,1.95,0);add(new THREE.BoxGeometry(.4,.04,.32),0,1.97,-.32);}
  else if(s.hat==='songkok'){add(new THREE.CylinderGeometry(.28,.3,.26,24),0,2.1,0);}
  else if(s.hat==='band'){add(new THREE.CylinderGeometry(.3,.3,.1,24,1,true),0,1.98,0);
    const t1=add(new THREE.BoxGeometry(.07,.03,.4),.06,1.94,.45);t1.rotation.x=-.5;t1.rotation.y=.2;
    const t2=add(new THREE.BoxGeometry(.07,.03,.34),-.06,1.92,.42);t2.rotation.x=-.7;t2.rotation.y=-.25;}
  else if(s.hat==='helmet'){const glass=new THREE.MeshPhysicalMaterial({color:col(s.hatColor),transparent:true,opacity:.4,roughness:.05,clearcoat:1,emissive:col(s.hatColor),emissiveIntensity:.25});
    add(new THREE.SphereGeometry(.38,24,16),0,1.92,0,glass);add(new THREE.CylinderGeometry(.02,.02,.3,6),0,2.42,0,poleMat);add(new THREE.SphereGeometry(.06,10,8),0,2.6,0,new THREE.MeshBasicMaterial({color:0xff3b3b}));}
  else if(s.hat==='crown'){add(new THREE.CylinderGeometry(.28,.26,.16,16,1,true),0,2.16,0);
    for(let i=0;i<6;i++){const a=i/6*Math.PI*2;add(new THREE.ConeGeometry(.06,.16,6),Math.sin(a)*.27,2.31,Math.cos(a)*.27);}
    const ruby=new THREE.MeshStandardMaterial({color:col(0xc8102e),roughness:.1});
    for(let i=0;i<6;i++){const a=(i+.5)/6*Math.PI*2;add(new THREE.SphereGeometry(.03,8,6),Math.sin(a)*.285,2.15,Math.cos(a)*.285,ruby);}}
  hair.visible=s.hat!=='helmet';
  headG.add(hatGroup);
}
function applySkin(id){
  const s=SKINS.find(k=>k.id===id)||SKINS[0];
  shirt.color.copy(col(s.shirt));pants.color.copy(col(s.pants));skin.color.copy(col(s.skin));
  shirt.metalness=s.metal?.9:0;shirt.roughness=s.metal?.28:.85;pants.metalness=s.metal?.8:0;pants.roughness=s.metal?.35:.9;
  buildHat(s);
}
applySkin(save.skin);
const hx=n=>'#'+n.toString(16).padStart(6,'0');
function syncWallet(){['walletStart','walletOver','walletShop','walletClear'].forEach(id=>$(id).textContent=save.wallet);}
function renderShop(){
  syncWallet();
  $('skinList').innerHTML=SKINS.map(s=>{
    const own=save.owned.includes(s.id),on=save.skin===s.id;
    const btn=on?'<button disabled>Sedang dipakai</button>'
      :own?`<button data-eq="${s.id}">Pakai</button>`
      :save.wallet>=s.price?`<button data-buy="${s.id}">Beli · ${s.price}</button>`
      :`<button disabled>🔒 ${s.price} syiling</button>`;
    return `<div class="skin${on?' on':''}"><div class="fig" aria-hidden="true"><div class="hat" style="background:${hx(s.hatColor)}"></div><div class="h" style="background:${hx(s.skin)}"></div><div class="b" style="background:${hx(s.shirt)}"></div><div class="l" style="background:${hx(s.pants)}"></div></div><b>${s.name}</b>${btn}</div>`;
  }).join('');
}
let shopFrom='startScreen';
function openShop(from){shopFrom=from;$(from).hidden=true;renderShop();$('shopScreen').hidden=false;$('shopBack').focus();}
function closeShop(){$('shopScreen').hidden=true;$(shopFrom).hidden=false;}
syncWallet();

// ---------- Vehicles, road barriers, coins ----------
const glassMat=new THREE.MeshStandardMaterial({color:col(0x1a2028),metalness:.9,roughness:.08});
const tyreMat=new THREE.MeshStandardMaterial({color:col(0x1a1a1a),roughness:.95});
const rimMat=new THREE.MeshStandardMaterial({color:col(0xb9bcc0),metalness:1,roughness:.3});
const plasticMat=new THREE.MeshStandardMaterial({color:col(0x222325),roughness:.7});
const tailMat=new THREE.MeshStandardMaterial({color:col(0x5a0000),emissive:col(0xff1a1a),emissiveIntensity:1.6,roughness:.3});
const blinkMat=new THREE.MeshStandardMaterial({color:col(0x6a3a00),emissive:col(0xff9a1a),emissiveIntensity:0,roughness:.3});
const PLATE_MATS=['WXY 1234','BKL 8821','JQT 507','VBA 3390','PKN 72','ABC 6114'].map(t=>new THREE.MeshStandardMaterial({roughness:.4,map:canvasTex(256,64,(g,w,h)=>{g.fillStyle='#0d0d0d';g.fillRect(0,0,w,h);g.fillStyle='#f4f4f4';g.font='bold 40px Arial,sans-serif';g.textAlign='center';g.textBaseline='middle';g.fillText(t,w/2,h/2+2);})}));
const PLATE_GEO=new THREE.PlaneGeometry(.52,.13);
const PAINTS=[0xf2f2f0,0xc9ccd0,0x2a2d33,0x8e1c1c,0x1f3f7a,0xe8e1cf,0x3f5f4a];
const paintCache={};
function paint(hex,matte){const k=hex+(matte?'m':'');return paintCache[k]||(paintCache[k]=new THREE.MeshPhysicalMaterial({color:col(hex),metalness:matte?0:.45,roughness:matte?.55:.32,clearcoat:matte?0:1,clearcoatRoughness:.08}));}
function box(g,w,h,d,mat,x,y,z,shadow=true){const m=new THREE.Mesh(boxGeo(w,h,d),mat);m.position.set(x,y,z);m.castShadow=shadow;m.receiveShadow=true;g.add(m);return m;}
function wheel(g,x,z,r){
  const t=new THREE.Mesh(cylGeo(r,r,.26,20),tyreMat);t.rotation.z=Math.PI/2;t.position.set(x,r,z);t.castShadow=true;g.add(t);
  const rim=new THREE.Mesh(cylGeo(r*.58,r*.58,.27,14),rimMat);rim.rotation.z=Math.PI/2;rim.position.set(x,r,z);g.add(rim);
}
function plate(g,y,z){const m=new THREE.Mesh(PLATE_GEO,pick(PLATE_MATS));m.position.set(0,y,z);g.add(m);}
function makeVan(hazard){
  const g=new THREE.Group();const pm=paint(pick(PAINTS));
  box(g,1.86,1.7,4.5,pm,0,1.2,0);
  box(g,1.88,.55,3.1,glassMat,0,1.68,-.15,false);
  box(g,1.5,.55,.03,glassMat,0,1.68,2.26,false);
  box(g,1.72,.6,.6,glassMat,0,1.62,-2.0,false).rotation.x=-.35;
  box(g,1.92,.24,.18,plasticMat,0,.45,2.27);
  box(g,1.92,.24,.18,plasticMat,0,.45,-2.27);
  [-.78,.78].forEach(x=>{box(g,.2,.36,.04,tailMat,x,1.0,2.26,false);if(hazard)box(g,.2,.12,.05,blinkMat,x,1.24,2.26,false);});
  if(hazard)[-.94,.94].forEach(x=>box(g,.04,.1,.2,blinkMat,x,.8,-1.9,false));
  plate(g,.72,2.37);
  [-.84,.84].forEach(x=>[1.5,-1.5].forEach(z=>wheel(g,x,z,.34)));
  return{g,half:2.25};
}
function makeLorry(){
  const g=new THREE.Group();
  const cargo=paint(pick([0xf2f2f0,0xe8e1cf,0x1f3f7a,0xc9ccd0]),true);
  box(g,1.8,.28,6.2,plasticMat,0,.62,-.25);
  box(g,2.15,2.5,4.3,cargo,0,2.05,.65);
  box(g,.03,2.3,.02,plasticMat,0,2.05,2.81,false);
  [-.5,.5].forEach(x=>box(g,.05,.3,.04,rimMat,x,1.8,2.82,false));
  const cab=paint(pick([0xf2f2f0,0x8e1c1c,0x1f3f7a,0x3f5f4a]));
  box(g,2.0,1.75,1.6,cab,0,1.5,-2.45);
  box(g,1.86,.65,.06,glassMat,0,1.95,-3.26,false);
  box(g,2.02,.55,1.0,glassMat,0,1.95,-2.55,false);
  box(g,2.1,.22,.2,plasticMat,0,.6,2.85);
  [-.85,.85].forEach(x=>box(g,.22,.3,.04,tailMat,x,.8,2.86,false));
  plate(g,.85,2.96);
  [-.9,.9].forEach(x=>{wheel(g,x,1.9,.45);wheel(g,x,-2.4,.45);});
  return{g,half:3.05};
}
const barTex=canvasTex(256,32,(g,w,h)=>{for(let i=-2;i<20;i++){g.fillStyle=i%2?'#f4f1ea':'#c8102e';g.beginPath();g.moveTo(i*20,h);g.lineTo(i*20+20,h);g.lineTo(i*20+36,0);g.lineTo(i*20+16,0);g.fill();}speckle(g,w,h,300,60,120,.3,2);});
const barMat=new THREE.MeshStandardMaterial({map:barTex,roughness:.5});
const legMat=new THREE.MeshStandardMaterial({color:col(0x3b3e42),metalness:.6,roughness:.5});
const BEACON=new THREE.SphereGeometry(.06,10,8);
const coinGeo=new THREE.CylinderGeometry(.3,.3,.05,28);
const coinMat=new THREE.MeshStandardMaterial({color:col(0xffc845),metalness:1,roughness:.22,emissive:col(0x4a3000),emissiveIntensity:.35});

const LANES=[-2,0,2];
let objects=[];
function addBlock(lane,z,kind){
  const k=kind||(Math.random()<.55?'van':'lorry');
  const v=k==='van'?makeVan(false):makeLorry();
  v.g.position.set(LANES[lane],0,z);scene.add(v.g);
  objects.push({type:'block',mesh:v.g,lane,half:v.half});
}
function addBar(lane,z){
  const g=new THREE.Group();
  [-.8,.8].forEach(x=>{
    box(g,.05,.85,.05,legMat,x,.43,0);
    const a=box(g,.05,.9,.05,legMat,x,.42,.18);a.rotation.x=.42;
    box(g,.08,.04,.55,legMat,x,.02,.1);
  });
  box(g,1.9,.24,.06,barMat,0,.8,0);
  const lamp=new THREE.Mesh(BEACON,blinkMat);lamp.position.set(.8,.98,0);g.add(lamp);
  g.position.set(LANES[lane],0,z);scene.add(g);
  objects.push({type:'bar',mesh:g,lane,half:.2});
}
function addCoin(lane,z,y){
  const m=new THREE.Mesh(coinGeo,coinMat);m.rotation.x=Math.PI/2;m.position.set(LANES[lane],y,z);m.castShadow=true;scene.add(m);
  objects.push({type:'coin',mesh:m,lane});
}
function addMover(z){
  // a van with hazard lights swerving between two adjacent lanes; the third lane stays open
  const pair=Math.random()<.5?0:1;
  const v=makeVan(true);scene.add(v.g);
  const o={type:'block',mesh:v.g,lane:-1,half:v.half,base:(LANES[pair]+LANES[pair+1])/2,ph:Math.random()*6.28,f:2.2+Math.random()*1.5+state.speed*.04};
  v.g.position.set(o.base+Math.sin(o.ph),0,z);objects.push(o);
}

// ---------- Levels ----------
// t = seconds of reaction time between rows; mover/follow/wall = how often each hazard appears
const LEVELS=[
  {n:'Jalan Kampung',d:400,s0:16,s1:22,t:.62,mover:.05,follow:.10,wall:.30},
  {n:'Pekan Kecil',d:600,s0:18,s1:25,t:.58,mover:.10,follow:.16,wall:.36},
  {n:'Simpang Empat',d:800,s0:20,s1:28,t:.54,mover:.15,follow:.24,wall:.42},
  {n:'Jalan Besar',d:1000,s0:22,s1:30,t:.50,mover:.19,follow:.30,wall:.47},
  {n:'Bandar Sibuk',d:1200,s0:24,s1:32,t:.47,mover:.23,follow:.37,wall:.52},
  {n:'Waktu Puncak',d:1400,s0:26,s1:35,t:.44,mover:.27,follow:.44,wall:.56},
  {n:'Lebuh Raya',d:1700,s0:28,s1:38,t:.41,mover:.31,follow:.51,wall:.60},
  {n:'Senja Merah',d:2000,s0:30,s1:40,t:.38,mover:.35,follow:.58,wall:.64},
  {n:'Malam Gelap',d:2300,s0:32,s1:42,t:.36,mover:.40,follow:.65,wall:.68},
  {n:'Raja Jalanan',d:2700,s0:34,s1:45,t:.34,mover:.45,follow:.72,wall:.72}
];
let curLv=save.unlocked; // 1..10, 0 = endless
function P(){
  if(curLv>0)return LEVELS[curLv-1];
  const k=Math.min(1,state.dist/3000),a=LEVELS[0],b=LEVELS[9],m=(x,y)=>x+(y-x)*k;
  return{t:m(a.t,b.t),mover:m(a.mover,b.mover),follow:m(a.follow,b.follow),wall:m(a.wall,b.wall)};
}
function targetSpeed(){
  if(curLv>0){const L=LEVELS[curLv-1];return L.s0+(L.s1-L.s0)*Math.min(1,state.dist/L.d);}
  return Math.min(46,18+state.dist/110);
}
function sunElev(){
  if(curLv>0){const L=LEVELS[curLv-1];return 6-(curLv-1)*.75-Math.min(1,state.dist/L.d)*.75;}
  return 6-Math.min(state.dist/260,7.5);
}
const finishTex=canvasTex(512,64,(g,w,h)=>{for(let x=0;x<w;x+=16)for(let y=0;y<h;y+=16){g.fillStyle=((x+y)/16)%2?'#111':'#f4f4f4';g.fillRect(x,y,16,16);}
  g.fillStyle='rgba(200,16,46,.95)';g.fillRect(150,6,212,52);g.fillStyle='#fff';g.font='bold 34px "Arial Black",Arial,sans-serif';g.textAlign='center';g.textBaseline='middle';g.fillText('PENAMAT',w/2,h/2+2);});
const finishMat=new THREE.MeshStandardMaterial({map:finishTex,roughness:.6,emissive:col(0xffffff),emissiveMap:finishTex,emissiveIntensity:.2});
let finishObj=null;
function addFinish(z){
  const g=new THREE.Group();
  [-3.9,3.9].forEach(x=>{const p=new THREE.Mesh(cylGeo(.12,.12,5.2,12),poleMat);p.position.set(x,2.6,0);p.castShadow=true;g.add(p);});
  const ban=new THREE.Mesh(boxGeo(8,.9,.08),finishMat);ban.position.y=4.7;ban.castShadow=true;g.add(ban);
  const line=new THREE.Mesh(new THREE.PlaneGeometry(7.2,.8),finishMat);line.rotation.x=-Math.PI/2;line.position.y=.02;g.add(line);
  g.position.z=z;scene.add(g);const o={type:'finish',mesh:g};objects.push(o);return o;
}

let nextRowZ;
function spawnRow(z){
  const p=P();
  if(curLv>0&&state.dist-z>LEVELS[curLv-1].d-25)return; // clear run-in to the finish line
  const r=Math.random();
  const lanes=[0,1,2].sort(()=>Math.random()-.5);
  const free=lanes[0];
  if(r<p.mover){ addMover(z); if(Math.random()<p.mover+.25) addMover(z-6.5); return; }
  const r2=Math.random();
  if(r2<p.wall){ addBlock(lanes[1],z); addBlock(lanes[2],z); if(Math.random()<p.wall*.6)addBar(free,z); }
  else if(r2<p.wall+.18){ addBar(0,z);addBar(1,z);addBar(2,z); }
  else { addBlock(lanes[1],z); addBar(lanes[2],z); if(Math.random()<.4+p.wall*.6)addBar(free,z); }
  if(Math.random()<p.follow){ const l2=[0,1,2].filter(l=>l!==free); addBlock(l2[Math.floor(Math.random()*2)],z-7.5,'van'); }
  if(Math.random()<.75){
    const cl=Math.random()<.5?free:lanes[Math.floor(Math.random()*3)];
    const overBar=objects.some(o=>o.type==='bar'&&o.lane===cl&&Math.abs(o.mesh.position.z-z)<.1);
    const overBlock=objects.some(o=>o.type==='block'&&o.lane===cl&&Math.abs(o.mesh.position.z-z)<3.5);
    if(!overBlock) for(let i=-2;i<=2;i++){
      const y=overBar?1.2+1.3*(1-(i*i)/5):.9;
      addCoin(cl,z+i*1.6,y);
    }
  }
}

// ---------- Sound (Web Audio synthesis) ----------
const Snd=(()=>{
  let ctx=null,master,music,sfx,noiseBuf,muted=false,timer=null,step=0,nextT=0,bpm=124,combo=0,lastCoin=0;
  try{muted=localStorage.getItem('larianSenjaMute')==='1'}catch(e){}
  const m2f=n=>440*Math.pow(2,(n-69)/12);
  function init(){
    if(ctx){if(ctx.state==='suspended')ctx.resume();return;}
    const AC=window.AudioContext||window.webkitAudioContext;if(!AC)return;
    ctx=new AC();
    master=ctx.createGain();master.gain.value=muted?0:.9;master.connect(ctx.destination);
    music=ctx.createGain();music.gain.value=.3;music.connect(master);
    sfx=ctx.createGain();sfx.gain.value=.7;sfx.connect(master);
    noiseBuf=ctx.createBuffer(1,ctx.sampleRate,ctx.sampleRate);
    const d=noiseBuf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
  }
  function tone(f,dur,type,vol,dest,t,slide){
    t=t||ctx.currentTime;const o=ctx.createOscillator(),g=ctx.createGain();
    o.type=type;o.frequency.setValueAtTime(f,t);if(slide)o.frequency.exponentialRampToValueAtTime(slide,t+dur);
    g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(vol,t+.008);g.gain.exponentialRampToValueAtTime(.0001,t+dur);
    o.connect(g);g.connect(dest);o.start(t);o.stop(t+dur+.03);
  }
  function noise(dur,vol,dest,t,ftype,freq,freqTo){
    t=t||ctx.currentTime;const s=ctx.createBufferSource(),f=ctx.createBiquadFilter(),g=ctx.createGain();
    s.buffer=noiseBuf;f.type=ftype;f.frequency.setValueAtTime(freq,t);if(freqTo)f.frequency.exponentialRampToValueAtTime(freqTo,t+dur);
    g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.0001,t+dur);
    s.connect(f);f.connect(g);g.connect(dest);s.start(t);s.stop(t+dur+.03);
  }
  const BASS=[45,41,48,43];
  const MEL=[
    [69,0,72,0,76,0,72,0,74,0,72,0,69,0,67,0],
    [65,0,69,0,72,0,69,0,72,74,72,0,69,0,0,0],
    [67,0,72,0,76,0,79,0,76,0,74,0,72,0,74,0],
    [71,0,74,0,79,0,74,0,76,0,74,0,71,0,0,0]];
  function playStep(s,t){
    const bar=Math.floor(s/16)%4,i=s%16,st=60/bpm/4;
    if(i%4===0){tone(140,.16,'sine',.7,music,t,45);tone(m2f(BASS[bar]),st*1.6,'triangle',.45,music,t);}
    if(i%4===2){noise(.05,.18,music,t,'highpass',7000);tone(m2f(BASS[bar]+12),st*1.2,'triangle',.25,music,t);}
    if(i===4||i===12)noise(.12,.3,music,t,'bandpass',1800);
    const n=MEL[bar][i];if(n)tone(m2f(n),st*1.8,'square',.07,music,t);
  }
  function schedule(){while(nextT<ctx.currentTime+.12){playStep(step,nextT);nextT+=60/bpm/4;step=(step+1)%64;}}
  return{
    init,
    musicStart(reset){if(!ctx)return;clearInterval(timer);if(reset)step=0;nextT=ctx.currentTime+.06;timer=setInterval(schedule,25);},
    musicStop(){clearInterval(timer);timer=null;},
    tempo(speed){bpm=124+(speed-18)*1.4;},
    jump(){if(ctx)tone(320,.2,'square',.25,sfx,0,780);},
    swoosh(){if(ctx)noise(.14,.35,sfx,0,'bandpass',600,2600);},
    step(){if(ctx)noise(.04,.1,sfx,0,'lowpass',900);},
    coin(){if(!ctx)return;const now=ctx.currentTime;combo=now-lastCoin<.5?Math.min(combo+1,10):0;lastCoin=now;
      const b=83+combo;tone(m2f(b),.08,'square',.18,sfx,now);tone(m2f(b+7),.18,'square',.18,sfx,now+.07);},
    crash(){if(!ctx)return;noise(.6,1,sfx,0,'lowpass',1400,120);tone(180,.55,'sawtooth',.4,sfx,0,40);},
    chime(){if(!ctx)return;const t=ctx.currentTime;[76,81,88].forEach((n,k)=>tone(m2f(n),.25,'triangle',.3,sfx,t+k*.08));},
    go(){if(!ctx)return;const t=ctx.currentTime;[57,64,69,76].forEach((n,k)=>tone(m2f(n),.18,'square',.15,sfx,t+k*.07));},
    fanfare(){if(!ctx)return;const t=ctx.currentTime;[[72,0],[76,.12],[79,.24],[84,.36],[79,.56],[84,.68]].forEach(([n,d])=>tone(m2f(n),d>.6?.6:.16,'square',.18,sfx,t+d));},
    toggle(){muted=!muted;try{localStorage.setItem('larianSenjaMute',muted?'1':'0')}catch(e){}
      if(master)master.gain.setTargetAtTime(muted?0:.9,ctx.currentTime,.02);return muted;},
    get muted(){return muted}
  };
})();
function syncMute(){const b=$('muteBtn');b.textContent=Snd.muted?'🔇':'🔊';b.setAttribute('aria-label',Snd.muted?'Bunyi: mati':'Bunyi: hidup');}
syncMute();
let mile=0;

// ---------- State ----------
const state={running:false,paused:false,speed:18,dist:0,coins:0,lane:1,y:0,vy:0,t:0,ph:0,best:0,shake:0};
try{state.best=+localStorage.getItem('larianSenjaBest')||0}catch(e){}
$('bestStart').textContent=state.best;

function reset(){
  objects.forEach(o=>scene.remove(o.mesh));objects=[];
  Object.assign(state,{dist:0,coins:0,lane:1,y:0,vy:0,t:0,shake:0});state.speed=targetSpeed();finishObj=null;
  player.position.set(0,0,0);player.rotation.z=0;
  nextRowZ=-34;
  while(nextRowZ>-130){spawnRow(nextRowZ);nextRowZ-=gap();}
  setSun(sunElev());updateHud();
}
function gap(){return state.speed*P().t+6+Math.random()*state.speed*.12}

function move(d){if(!state.running||state.paused)return;const l=Math.max(0,Math.min(2,state.lane+d));if(l!==state.lane){state.lane=l;Snd.swoosh();}}
function jump(){if(!state.running||state.paused)return;if(state.y<=.001){state.vy=9.5;Snd.jump();}}

function updateHud(){
  $('dist').textContent=Math.floor(state.dist)+' m';$('coins').textContent=state.coins;
  const bar=$('progBar');
  if(curLv>0){const L=LEVELS[curLv-1];$('lvLabel').textContent='Level '+curLv+' · '+L.d+' m';bar.style.width=Math.min(100,state.dist/L.d*100)+'%';bar.parentNode.hidden=false;}
  else{$('lvLabel').textContent='Tanpa Henti';bar.parentNode.hidden=true;}
}

function start(lv){
  if(lv!==undefined)curLv=lv;
  reset();['startScreen','overScreen','pauseScreen','shopScreen','lvScreen','clearScreen'].forEach(id=>$(id).hidden=true);
  state.running=true;state.paused=false;canvas.focus?.();
  mile=0;Snd.init();Snd.tempo(state.speed);Snd.go();Snd.musicStart(true);
}
function gameOver(){
  state.running=false;state.shake=.5;
  Snd.musicStop();Snd.crash();
  const score=Math.floor(state.dist)+state.coins*10;
  let isBest=false;
  if(curLv>0){
    const L=LEVELS[curLv-1];
    $('fsLabel').textContent='Kemajuan';$('finalScore').textContent=Math.min(99,Math.floor(state.dist/L.d*100))+'%';
    $('fbLabel').textContent='Syiling';$('finalBest').textContent=state.coins;
    $('overTitle').textContent='Gagal!';
    $('overNote').textContent='Level '+curLv+' · '+L.n+': '+Math.floor(state.dist)+' / '+L.d+' m · +'+state.coins+' syiling masuk dompet';
  }else{
    isBest=score>state.best;
    if(isBest){state.best=score;try{localStorage.setItem('larianSenjaBest',score)}catch(e){}}
    $('fsLabel').textContent='Markah';$('fbLabel').textContent='Terbaik';
    $('finalScore').textContent=score;$('finalBest').textContent=state.best;$('bestStart').textContent=state.best;
    $('overTitle').textContent=isBest?'Rekod Baru!':'Terlanggar!';
    $('overNote').textContent=Math.floor(state.dist)+' m + '+state.coins+' syiling × 10 · +'+state.coins+' syiling masuk dompet';
  }
  save.wallet+=state.coins;persist();syncWallet();
  const f=$('flash');f.style.transition='none';f.style.opacity=.55;requestAnimationFrame(()=>{f.style.transition='opacity .5s';f.style.opacity=0});
  setTimeout(()=>{$('overScreen').hidden=false;$('againBtn').focus();if(isBest)Snd.fanfare();},650);
}
function levelComplete(){
  state.running=false;
  Snd.musicStop();Snd.fanfare();
  const bonus=curLv*15;
  save.wallet+=state.coins+bonus;
  if(!save.done.includes(curLv))save.done.push(curLv);
  save.unlocked=Math.max(save.unlocked,Math.min(10,curLv+1));
  persist();syncWallet();
  $('clearTitle').textContent=curLv===10?'Raja Jalanan!':'Level '+curLv+' Selesai!';
  $('clearNote').textContent=(curLv===10?'Anda tamatkan semua 10 level. ':'')+state.coins+' syiling dikutip + '+bonus+' bonus level.';
  $('nextBtn').hidden=curLv===10;
  if(curLv<10)$('nextBtn').textContent='Level '+(curLv+1)+': '+LEVELS[curLv].n;
  setTimeout(()=>{$('clearScreen').hidden=false;(curLv<10?$('nextBtn'):$('lvBtn3')).focus();},500);
}
let lvFrom='startScreen';
function renderLevels(){
  $('levelGrid').innerHTML=LEVELS.map((L,i)=>{const n=i+1,lock=n>save.unlocked,done=save.done.includes(n);
    return `<button class="lvl${done?' done':''}${n===save.unlocked&&!done?' next':''}" data-lv="${n}" data-name="Level ${n} · ${L.n} · ${L.d} m${lock?' (berkunci)':''}" ${lock?'disabled':''} aria-label="Level ${n}: ${L.n}${lock?', berkunci':''}"><span>${lock?'🔒':n}<small>${L.d} m</small></span></button>`;}).join('');
  const L=LEVELS[save.unlocked-1];$('lvInfo').textContent='Level '+save.unlocked+' · '+L.n+' · '+L.d+' m';
}
function openLevels(from){lvFrom=from;['startScreen','overScreen','clearScreen'].forEach(id=>$(id).hidden=true);renderLevels();$('lvScreen').hidden=false;(document.querySelector('#levelGrid .next')||document.querySelector('#levelGrid button:not(:disabled)')).focus();}
function closeLevels(){$('lvScreen').hidden=true;$(lvFrom).hidden=false;}
function setPause(p){
  if(!state.running||state.paused===p)return;state.paused=p;$('pauseScreen').hidden=!p;
  if(p){Snd.musicStop();$('resumeBtn').focus();}else Snd.musicStart(false);
}

// ---------- Input ----------
addEventListener('keydown',e=>{
  const k=e.key;
  if(e.target.tagName==='BUTTON'&&(k==='Enter'||k===' '))return;
  if(!$('shopScreen').hidden){if(k==='Escape')closeShop();return;}
  if(!$('lvScreen').hidden){if(k==='Escape')closeLevels();return;}
  if(!state.running&&(k==='Enter'||k===' ')){
    e.preventDefault();
    if(!$('startScreen').hidden)openLevels('startScreen');
    else if(!$('overScreen').hidden)start(curLv);
    else if(!$('clearScreen').hidden){if(curLv<10)start(curLv+1);else openLevels('clearScreen');}
    return;}
  if(k==='ArrowLeft'||k==='a'||k==='A'){move(-1);e.preventDefault();}
  else if(k==='ArrowRight'||k==='d'||k==='D'){move(1);e.preventDefault();}
  else if(k==='ArrowUp'||k==='w'||k==='W'||k===' '){jump();e.preventDefault();}
  else if(k==='p'||k==='P'||k==='Escape'){setPause(!state.paused);}
  else if(k==='m'||k==='M'){Snd.toggle();syncMute();}
});
let ts=null;
canvas.addEventListener('touchstart',e=>{const t=e.changedTouches[0];ts={x:t.clientX,y:t.clientY};},{passive:true});
canvas.addEventListener('touchend',e=>{
  if(!ts)return;const t=e.changedTouches[0];const dx=t.clientX-ts.x,dy=t.clientY-ts.y;ts=null;
  if(Math.max(Math.abs(dx),Math.abs(dy))<25){jump();return;}
  if(Math.abs(dx)>Math.abs(dy))move(dx>0?1:-1);else if(dy<0)jump();
},{passive:true});
const press=(id,fn)=>$(id).addEventListener('pointerdown',e=>{e.preventDefault();fn();});
press('bL',()=>move(-1));press('bR',()=>move(1));press('bJ',jump);
$('startBtn').onclick=()=>openLevels('startScreen');$('againBtn').onclick=()=>start(curLv);
$('lvBtn2').onclick=()=>openLevels('overScreen');$('lvBtn3').onclick=()=>openLevels('clearScreen');
$('lvBack').onclick=closeLevels;$('endlessBtn').onclick=()=>start(0);
$('nextBtn').onclick=()=>start(Math.min(10,curLv+1));
$('levelGrid').addEventListener('click',e=>{const b=e.target.closest('button');if(b&&!b.disabled)start(+b.dataset.lv);});
['focusin','mouseover'].forEach(ev=>$('levelGrid').addEventListener(ev,e=>{const b=e.target.closest('button');if(b)$('lvInfo').textContent=b.dataset.name;}));
$('shopBtn1').onclick=()=>openShop('startScreen');$('shopBtn2').onclick=()=>openShop('overScreen');$('shopBack').onclick=closeShop;
$('skinList').addEventListener('click',e=>{
  const b=e.target.closest('button');if(!b||b.disabled)return;
  Snd.init();
  if(b.dataset.buy){const s=SKINS.find(k=>k.id===b.dataset.buy);if(save.wallet<s.price)return;
    save.wallet-=s.price;save.owned.push(s.id);save.skin=s.id;Snd.fanfare();}
  else if(b.dataset.eq){save.skin=b.dataset.eq;Snd.chime();}
  persist();applySkin(save.skin);renderShop();
  const nb=$('skinList').querySelector('.on button');if(nb)nb.focus();
});
$('pauseBtn').onclick=()=>setPause(!state.paused);
$('muteBtn').onclick=()=>{Snd.init();Snd.toggle();syncMute();};
$('resumeBtn').onclick=()=>setPause(false);
document.addEventListener('visibilitychange',()=>{if(document.hidden)setPause(true)});

function resize(){
  const w=innerWidth,h=innerHeight;renderer.setSize(w,h,false);camera.aspect=w/h;
  camera.fov=w<h?78:62;camera.updateProjectionMatrix();
}
addEventListener('resize',resize);resize();

// ---------- Loop ----------
reset();
try{buildEnv();}catch(e){}
$('loading').hidden=true;
let last=performance.now(),lastStepSide=0;
const camLook=new THREE.Vector3();
function tick(now){
  const dt=Math.min((now-last)/1000,.05);last=now;
  const active=state.running&&!state.paused;
  const sp=active?state.speed:0;
  state.t+=dt;

  for(const[t,len]of scrollTex)t.offset.y+=sp*dt/len;
  for(const o of scenery){o.position.z+=sp*dt;if(o.position.z>14)o.position.z-=SCN_LEN;}
  blinkMat.emissiveIntensity=(Math.sin(state.t*9)>0)?3:0;

  if(active){
    state.speed+=(targetSpeed()-state.speed)*Math.min(1,dt*2);
    state.dist+=sp*dt;
    Snd.tempo(state.speed);
    if(Math.floor(state.dist/250)>mile){mile=Math.floor(state.dist/250);Snd.chime();}
    setSun(sunElev());
    player.position.x+=(LANES[state.lane]-player.position.x)*Math.min(1,dt*16);
    state.vy-=26*dt;state.y+=state.vy*dt;if(state.y<0){state.y=0;state.vy=0;}

    for(let i=objects.length-1;i>=0;i--){
      const o=objects[i];o.mesh.position.z+=sp*dt;
      const z=o.mesh.position.z;
      if(o.base!==undefined){o.ph+=dt*o.f;o.mesh.position.x=o.base+Math.sin(o.ph);o.mesh.rotation.y=-Math.cos(o.ph)*.14;}
      if(o.type==='finish'){}
      else if(o.type==='coin'){
        o.mesh.rotation.z+=dt*4;
        if(Math.abs(z)<.8&&Math.abs(o.mesh.position.x-player.position.x)<.9&&Math.abs(o.mesh.position.y-(state.y+1.0))<1.1){
          scene.remove(o.mesh);objects.splice(i,1);state.coins++;Snd.coin();continue;
        }
      }else if(Math.abs(z)<o.half+.3&&Math.abs(o.mesh.position.x-player.position.x)<1.2){
        if(o.type==='block'||state.y<.85){gameOver();break;}
      }
      if(z>12){scene.remove(o.mesh);objects.splice(i,1);}
    }
    nextRowZ+=sp*dt;
    while(nextRowZ>-130){spawnRow(nextRowZ);nextRowZ-=gap();}
    if(curLv>0&&state.running){const L=LEVELS[curLv-1];
      if(!finishObj&&L.d-state.dist<135)finishObj=addFinish(-(L.d-state.dist));
      if(state.dist>=L.d)levelComplete();}
    updateHud();
  }else{
    for(const o of objects)if(o.type==='coin')o.mesh.rotation.z+=dt*1.5;
  }

  // run cycle
  const air=state.y>.01;
  if(sp>0)state.ph+=dt*(4+sp*.42);
  const s=Math.sin(state.ph),c=Math.cos(state.ph);
  if(air){
    LL.hip.rotation.x=1.0;LL.knee.rotation.x=-1.5;LR.hip.rotation.x=-.35;LR.knee.rotation.x=-.9;
    AL.sh.rotation.x=-.9;AR.sh.rotation.x=1.0;AL.el.rotation.x=1.2;AR.el.rotation.x=1.0;
    torso.rotation.set(-.12,0,0);rig.position.y=0;
  }else if(state.running){
    LL.hip.rotation.x=s*.85;LR.hip.rotation.x=-s*.85;
    LL.knee.rotation.x=-(.2+1.4*Math.max(0,c));LR.knee.rotation.x=-(.2+1.4*Math.max(0,-c));
    AL.sh.rotation.x=-s*.75;AR.sh.rotation.x=s*.75;AL.el.rotation.x=1.35;AR.el.rotation.x=1.35;
    torso.rotation.set(-.16,s*.12,0);
    rig.position.y=Math.abs(c)*.06;
    const side=s>0?1:-1;if(active&&side!==lastStepSide){lastStepSide=side;Snd.step();}
  }else{
    LL.hip.rotation.x=LR.hip.rotation.x=0;LL.knee.rotation.x=LR.knee.rotation.x=0;
    AL.sh.rotation.x=AR.sh.rotation.x=0;AL.el.rotation.x=AR.el.rotation.x=.15;torso.rotation.set(0,0,0);
    rig.position.y=Math.sin(state.t*2)*.006;
  }
  player.position.y=state.y;
  player.rotation.z=(player.position.x-LANES[state.lane])*.1;
  // face the camera on the start menu, face the road while running
  const faceY=(!state.running&&$('overScreen').hidden)?Math.PI:0;
  player.rotation.y+=(faceY-player.rotation.y)*Math.min(1,dt*(faceY?3:8));

  camera.position.x+=(player.position.x*.55-camera.position.x)*Math.min(1,dt*4);
  camera.position.y=2.6+state.y*.25;
  state.shake=Math.max(0,state.shake-dt);
  const sh=state.shake*.35;
  camLook.set(camera.position.x*.6+rnd(-sh,sh),1.25+rnd(-sh,sh),-8);
  camera.lookAt(camLook);

  renderer.render(scene,camera);
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
})();
</script>
