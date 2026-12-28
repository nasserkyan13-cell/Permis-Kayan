<!DOCTYPE html><html lang="ar"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>Permis Kayan</title><link rel="manifest" href="manifest.json"><style>
*{margin:0;box-sizing:border-box;user-select:none}body{overflow:hidden;background:#000;font-family:system-ui;touch-action:none;color:#fff}
canvas{display:block}#start{position:fixed;inset:0;z-index:50;display:flex;align-items:center;justify-content:center;background:#090d16}
.card{border:4px solid #fbbf24;border-radius:28px;background:#1e3a5f;padding:30px 50px;text-align:center;cursor:pointer}
.card h1{direction:ltr}.play{width:70px;height:70px;margin:16px auto 0;border-radius:50%;background:#fbbf24;color:#000;display:grid;place-items:center;font-size:32px}
#ui{position:fixed;inset:0;z-index:20;display:none;pointer-events:none}
button{pointer-events:auto;border:3px solid #fff;background:rgba(0,0,0,.55);color:#fff;border-radius:16px;font-size:24px;font-weight:900}
#dash{position:fixed;left:0;right:0;bottom:0;height:20vh;background:linear-gradient(#1f2937,#000);border-radius:50% 50% 0 0/24px 24px 0 0}
#wheel{position:fixed;bottom:-5vh;left:11vw;width:34vh;height:34vh;border:3.2vh solid #111;border-radius:50%;box-shadow:inset 0 0 0 4px #6b7280;z-index:5}
#wheel:before{content:"";position:absolute;left:6%;right:6%;top:46%;height:9%;background:#111;border-radius:20px}
#wheel:after{content:"⭐";position:absolute;inset:37%;background:#1f2937;border-radius:50%;display:grid;place-items:center}
#mirror{position:fixed;top:8px;left:50%;transform:translateX(-50%);width:34vw;height:14vh;border:5px solid #111;border-radius:18px;background:rgba(125,211,252,.3)}
.top{position:fixed;top:10px;left:12px;right:12px;display:flex;justify-content:space-between;direction:ltr}
.icon{width:50px;height:50px;border-radius:50%}#money{border:3px solid #fbbf24;border-radius:25px;padding:10px 14px;background:rgba(0,0,0,.6);color:#fde68a;font-weight:900}
.left{position:fixed;bottom:16px;left:14px;display:flex;gap:10px;direction:ltr;z-index:9}.pad{width:66px;height:62px}
.right{position:fixed;bottom:16px;right:14px;display:flex;align-items:flex-end;gap:10px;direction:ltr}
.gears{display:flex;flex-direction:column;gap:6px}.gear{width:54px;height:44px}.gear.on{border-color:#fbbf24;color:#fde68a}
#brake{width:64px;height:78px;border-color:#f97316}#gas{width:82px;height:150px;border:4px solid #22d3ee;font-size:34px}
#speed{position:fixed;bottom:21vh;left:50%;transform:translateX(-50%);border:3px solid #fff;border-radius:18px;padding:6px 18px;background:rgba(0,0,0,.8);font-size:24px;font-weight:900;direction:ltr}
#install{position:fixed;top:72px;left:50%;transform:translateX(-50%);z-index:60;display:none;background:#fbbf24;color:#000;border:none;border-radius:25px;padding:12px 22px}
#rotate{position:fixed;inset:0;z-index:55;display:none;align-items:center;justify-content:center;background:#000;font-size:70px}
@media(orientation:portrait){#rotate.on{display:flex}}</style></head><body>
<div id="start"><div class="card" id="card"><div style="font-size:70px">🧑‍✈️</div><h1>Permis Kayan</h1><div class="play">▶</div></div></div>
<div id="rotate">📱↔️</div><button id="install">⬇️ تنزيل اللعبة</button>
<div id="ui"><div id="dash"></div><div id="wheel"></div><div id="mirror"></div>
<div class="top"><div><button class="icon" id="day">☀️</button><button class="icon" id="night">🌙</button><button class="icon" id="pause">⏸️</button></div><div id="money">⭐ <span id="score">0</span></div></div>
<div class="left"><button class="pad" id="lB">◀</button><button class="pad" id="rB">▶</button></div>
<div class="right"><div class="gears"><button class="gear" data-g="3">C</button><button class="gear" data-g="2">B</button><button class="gear on" data-g="1">A</button></div>
<button id="brake">🛑</button><button id="gas">⛽</button></div><div id="speed">0 km/h</div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script><script>
let play=false,pause=false,speed=0,score=0,gear=1,steer=0,lane=0,gas=false,brk=false,L=false,R=false;
const sc=new THREE.Scene();sc.background=new THREE.Color(0x87ceeb);sc.fog=new THREE.Fog(0x87ceeb,70,240);
const cam=new THREE.PerspectiveCamera(66,innerWidth/innerHeight,.1,500);cam.position.set(-.55,2.75,0);cam.rotation.x=-.07;
const rn=new THREE.WebGLRenderer({antialias:true});rn.setSize(innerWidth,innerHeight);rn.shadowMap.enabled=true;document.body.prepend(rn.domElement);
const sun=new THREE.DirectionalLight(0xffffff,1.15);sun.position.set(30,60,20);sun.castShadow=true;sc.add(sun);sc.add(new THREE.AmbientLight(0xffffff,.6));
const M=(c,r=.8,m=0)=>new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m});
const ground=new THREE.Mesh(new THREE.PlaneGeometry(300,500),M(0x65a30d,1));ground.rotation.x=-Math.PI/2;ground.position.set(0,-.05,-240);sc.add(ground);
const road=new THREE.Mesh(new THREE.PlaneGeometry(12,500),M(0x2b2f36,.95));road.rotation.x=-Math.PI/2;road.position.z=-240;sc.add(road);
[-5.6,5.6].forEach(x=>{let l=new THREE.Mesh(new THREE.PlaneGeometry(.3,500),M(0xffffff));l.rotation.x=-Math.PI/2;l.position.set(x,.02,-240);sc.add(l)});
let dash=[];for(let i=0;i<70;i++){let d=new THREE.Mesh(new THREE.PlaneGeometry(.24,3),M(0xffffff));d.rotation.x=-Math.PI/2;d.position.set(0,.03,-i*7);sc.add(d);dash.push(d)}
let objs=[];function mount(x,z,s,c){let g=new THREE.Group(),k=new THREE.Mesh(new THREE.ConeGeometry(17*s,25*s,7),M(c,1));k.position.y=11*s;k.castShadow=true;g.add(k);
for(let i=0;i<6;i++){let t=new THREE.Mesh(new THREE.ConeGeometry(1.5,4.5,6),M(0x166534,1));t.position.set((Math.random()-.5)*18*s,4+Math.random()*8*s,(Math.random()-.5)*9);g.add(t)}
g.position.set(x,0,z);sc.add(g);objs.push(g)}
for(let i=0;i<26;i++){mount(-52-Math.random()*22,-i*24,1+Math.random()*.7,i%2?0x6b7280:0x4d7c0f);mount(52+Math.random()*22,-i*24-12,1+Math.random()*.7,i%2?0x78716c:0x3f6212)}
function suv(){let g=new THREE.Group(),b=new THREE.Mesh(new THREE.BoxGeometry(2.3,1.1,5.4),M(0x050505,.25,.65));b.position.y=1;b.castShadow=true;g.add(b);
let cab=new THREE.Mesh(new THREE.BoxGeometry(2.05,1,3.3),M(0x0f172a,.12,.4));cab.position.set(0,1.95,-.25);g.add(cab);
let gr=new THREE.Mesh(new THREE.BoxGeometry(1.9,.55,.12),M(0xd1d5db,.2,.9));gr.position.set(0,1,-2.73);g.add(gr);
[-.82,.82].forEach(x=>{let h=new THREE.Mesh(new THREE.BoxGeometry(.45,.2,.1),new THREE.MeshBasicMaterial({color:0xe0f2fe}));h.position.set(x,1.35,-2.75);g.add(h);
let t=new THREE.Mesh(new THREE.BoxGeometry(.5,.22,.1),new THREE.MeshBasicMaterial({color:0xef4444}));t.position.set(x,1.32,2.73);g.add(t)});
[[-1,-1.75],[1,-1.75],[-1,1.75],[1,1.75]].forEach(p=>{let w=new THREE.Mesh(new THREE.CylinderGeometry(.52,.52,.36,18),M(0x050505,.9));w.rotation.z=Math.PI/2;w.position.set(p[0]*1.08,.52,p[1]);g.add(w)});
return g}
let convoy=[];[-20,-42,-66,24].forEach(z=>{let c=suv();c.position.z=z;sc.add(c);convoy.push({c,z})});
card.onclick=()=>{start.style.display='none';ui.style.display='block';rotate.classList.add('on');play=true};
function hold(id,f){let e=document.getElementById(id);e.onpointerdown=ev=>{ev.preventDefault();f(true)};['pointerup','pointerleave','pointercancel'].forEach(t=>e.addEventListener(t,()=>f(false)))}
hold('gas',v=>gas=v);hold('brake',v=>brk=v);hold('lB',v=>L=v);hold('rB',v=>R=v);
document.querySelectorAll('.gear').forEach(b=>b.onclick=()=>{document.querySelectorAll('.gear').forEach(g=>g.classList.remove('on'));b.classList.add('on');gear=+b.dataset.g});
day.onclick=()=>{sc.background.set(0x87ceeb);sc.fog.color.set(0x87ceeb);sun.intensity=1.15};
night.onclick=()=>{sc.background.set(0x020617);sc.fog.color.set(0x020617);sun.intensity=.25};
pause.onclick=e=>{pause=!pause;e.target.textContent=pause?'▶️':'⏸️'};
onresize=()=>{cam.aspect=innerWidth/innerHeight;cam.updateProjectionMatrix();rn.setSize(innerWidth,innerHeight)};
let def;addEventListener('beforeinstallprompt',e=>{e.preventDefault();def=e;install.style.display='block'});
install.onclick=async()=>{if(def){def.prompt();await def.userChoice;install.style.display='none'}};
if('serviceWorker' in navigator)navigator.serviceWorker.register('sw.js');
function loop(){requestAnimationFrame(loop);
if(play&&!pause){let max=[0,45,85,135][gear];speed=gas?Math.min(max,speed+.55):Math.max(0,speed-.3);if(brk)speed=Math.max(0,speed-2);
steer+=(((L?-1:0)+(R?1:0))-steer)*.12;lane=Math.max(-3.6,Math.min(3.6,lane+steer*speed*.0016));score+=speed/140;
dash.forEach(d=>{d.position.z+=speed*.045;if(d.position.z>8)d.position.z-=490});
objs.forEach(o=>{o.position.z+=speed*.045;if(o.position.z>50)o.position.z-=620});
convoy.forEach(o=>{o.c.position.z+=speed*.012;o.c.position.z=Math.max(o.z-6,Math.min(o.z+6,o.c.position.z));o.c.position.x=lane*.2})}
cam.position.x=lane-.55;cam.rotation.z=-steer*.03;cam.rotation.y=-steer*.05;
wheel.style.transform='rotate('+(steer*95)+'deg)';
document.getElementById('speed').textContent=Math.round(speed)+' km/h';
document.getElementById('score').textContent=Math.floor(score);rn.render(sc,cam)}loop();
</script></body></html>
