
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>AARAV KI DUNIYA</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#111;font-family:Arial;touch-action:none}
canvas{display:block;width:100%;height:100%}
#hud{position:absolute;top:12px;left:15px;color:white;text-shadow:2px 2px 5px black;pointer-events:none}
#title{font-size:25px;font-weight:900}
#stats{background:#101b;padding:9px;border-radius:9px;margin-top:7px;font-size:13px}
#controls{position:absolute;bottom:12px;left:0;width:100%;padding:12px 22px;display:flex;justify-content:space-between;align-items:end}
#stick{width:115px;height:115px;border:3px solid #ffffffaa;background:#ffffff30;border-radius:50%;position:relative;touch-action:none}
#knob{width:45px;height:45px;background:#fff;border-radius:50%;position:absolute;left:32px;top:32px}
#buttons{display:grid;grid-template-columns:repeat(3,68px);gap:7px}
button{background:#152438eF;color:white;border:2px solid #ffffffaa;border-radius:12px;padding:12px 3px;font-size:11px;font-weight:bold;min-height:43px}
#notice{position:absolute;top:100px;left:50%;transform:translateX(-50%);background:#101d;padding:12px;border-radius:10px;color:white;display:none}
#menu{display:none;position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);background:#172333f5;padding:20px;border-radius:15px;color:white;text-align:center}
#rotate{display:none}
@media(orientation:portrait){
#rotate{display:flex;position:fixed;inset:0;background:#101827;z-index:99999;color:white;align-items:center;justify-content:center;text-align:center;font-size:24px;font-weight:bold;padding:25px}
}
</style>
</head>
<body>

<div id="rotate">↻<br>ROTATE YOUR PHONE<br>TO LANDSCAPE MODE</div>

<div id="hud">
<div id="title">AARAV KI DUNIYA</div>
<div id="stats">GORAKHPUR | ₹<span id="cash">5000</span> | WANTED ⭐<span id="wanted">0</span></div>
</div>

<div id="notice"></div>

<div id="menu">
<h2>FASHION STORE</h2>
<button onclick="outfit(0x222222)">BLACK</button>
<button onclick="outfit(0x263d75)">BLUE</button>
<button onclick="outfit(0x853333)">RED</button>
<button onclick="outfit(0xeeeeee)">WHITE</button>
<br><br><button onclick="closeMenu()">CLOSE</button>
</div>

<div id="controls">
<div id="stick"><div id="knob"></div></div>
<div id="buttons">
<button onclick="vehicle()">🚘 ENTER / EXIT</button>
<button onclick="accelerate()">ACCELERATE</button>
<button onclick="brake()">BRAKE</button>
<button onclick="openShop()">👕 CLOTHES</button>
<button onclick="mission()">MISSIONS</button>
<button onclick="cameraChange()">CAMERA</button>
</div>
</div>

<script type="importmap">
{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"}}
</script>

<script type="module">
import * as THREE from 'three';

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x8ebbd5);
scene.fog=new THREE.Fog(0x8ebbd5,80,260);

const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,800);

const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;
renderer.outputColorSpace=THREE.SRGBColorSpace;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xe6f4ff,0x5d6248,2));

const sun=new THREE.DirectionalLight(0xffffff,3);
sun.position.set(60,100,40);
sun.castShadow=true;
scene.add(sun);

function material(color,roughness=.8){
return new THREE.MeshStandardMaterial({color,roughness});
}

function addBox(parent,w,h,d,color,x,y,z,rough=.8){
const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),material(color,rough));
m.position.set(x,y,z);
m.castShadow=true;
m.receiveShadow=true;
parent.add(m);
return m;
}

function sphere(parent,r,color,x,y,z,sx=1,sy=1,sz=1){
const m=new THREE.Mesh(new THREE.SphereGeometry(r,20,16),material(color));
m.position.set(x,y,z);
m.scale.set(sx,sy,sz);
m.castShadow=true;
parent.add(m);
return m;
}

// WORLD
addBox(scene,500,.2,500,0x66884c,0,-.2,0);

// Roads
addBox(scene,500,.12,16,0x303438,0,.01,0);
addBox(scene,16,.12,500,0x303438,0,.01,0);
addBox(scene,500,.12,10,0x303438,0,.01,65);
addBox(scene,10,.12,500,0x303438,65,.01,0);

// Road markings
for(let i=-230;i<230;i+=15){
addBox(scene,6,.025,.25,0xffffff,i,.09,0);
addBox(scene,.25,.025,6,0xffffff,0,.09,i);
}

// Buildings
for(let x=-220;x<220;x+=25){
for(let z=-220;z<220;z+=25){
if(Math.abs(x)<17||Math.abs(z)<17||
Math.abs(x-65)<12||Math.abs(z-65)<12)continue;
let h=12+Math.random()*24;
let colors=[0xd5c4a4,0xb5b8ba,0xb77d63,0xe4d9bd,0xaaaeb5];
let color=colors[Math.floor(Math.random()*colors.length)];
addBox(scene,13,h,13,color,x,h/2,z);
for(let y=3;y<h-1;y+=4){
for(let xx of [-4,0,4]){
addBox(scene,1.4,1.8,.12,0x6599b1,x+xx,y,z+6.58);
}
}
}
}

// Trees
function tree(x,z){
const g=new THREE.Group();
const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.25,.35,3,8),material(0x765035));
trunk.position.y=1.5;g.add(trunk);
sphere(g,1.7,0x286c37,0,3.5,0,1,1.2,1);
g.position.set(x,0,z);scene.add(g);
}
for(let i=-180;i<180;i+=20){
tree(i,18);tree(i,-18);tree(18,i);tree(-18,i);
}

// PLAYER - detailed human character
const player=new THREE.Group();
const body=new THREE.Group();
player.add(body);

const skin=material(0xb9805e);
const dark=material(0x17191d);
const jeans=material(0x252c39);
const shoes=material(0x171717);
const hair=material(0x171310);

function capsule(parent,r,length,mat,x,y,z){
const mesh=new THREE.Mesh(new THREE.CapsuleGeometry(r,length,5,12),mat);
mesh.position.set(x,y,z);
mesh.castShadow=true;
parent.add(mesh);
return mesh;
}

// Legs
const legL=capsule(body,.16,.48,jeans,-.19,.55,0);
const legR=capsule(body,.16,.48,jeans,.19,.55,0);

sphere(body,.18,shoes,-.19,.16,.1,1,.55,1.5);
sphere(body,.18,shoes,.19,.16,.1,1,.55,1.5);

// Torso
capsule(body,.30,.55,dark,0,1.35,0);
sphere(body,.30,dark,0,1.5,0,1,.9,.65);

// Neck and head
capsule(body,.10,.12,skin,0,1.85,0);
sphere(body,.235,skin,0,2.13,0,.9,1.15,.9);

// Hair
sphere(body,.24,hair,0,2.29,-.015,1, .5,1);
sphere(body,.17,hair,0,2.37,.1,1,.35,1);

// Face details
sphere(body,.025,0x171717,-.09,2.15,.207);
sphere(body,.025,0x171717,.09,2.15,.207);
sphere(body,.018,0xffffff,-.095,2.16,.228);
sphere(body,.018,0xffffff,.085,2.16,.228);

// Arms
const armL=capsule(body,.105,.5,skin,-.40,1.36,0);
const armR=capsule(body,.105,.5,skin,.40,1.36,0);
sphere(body,.11,skin,-.40,1.05,0);
sphere(body,.11,skin,.40,1.05,0);

// Jacket details
addBox(body,.62,.08,.04,0x383b42,0,1.58,.27);
addBox(body,.035,.5,.03,0x777777,0,1.34,.3);

player.position.set(0,0,4);
scene.add(player);

// REALISTIC CAR
function makeCar(x,z,color){
const car=new THREE.Group();

addBox(car,2.1,.62,4.4,color,0,.85,0,.35);
addBox(car,1.75,.75,2.25,0x283c4b,0,1.48,-.25,.25);

// Front and rear bumpers
addBox(car,2.05,.17,.15,0x333333,0,.58,2.23);
addBox(car,2.05,.17,.15,0x333333,0,.58,-2.23);

// Headlights
addBox(car,.48,.22,.08,0xffe8ae,-.65,.9,2.24);
addBox(car,.48,.22,.08,0xffe8ae,.65,.9,2.24);

// Rear lights
addBox(car,.4,.2,.08,0xff2222,-.65,.9,-2.24);
addBox(car,.4,.2,.08,0xff2222,.65,.9,-2.24);

// Windows
addBox(car,.75,.55,.06,0x85b7d0,-.42,1.5,.91);
addBox(car,.75,.55,.06,0x85b7d0,.42,1.5,.91);
addBox(car,.08,.65,.08,0x17191d,0,1.5,.95);

// Wheels
const wheels=[];
for(let a of [-1,1]){
for(let b of [-1.4,1.4]){
const wheel=new THREE.Mesh(
new THREE.CylinderGeometry(.43,.43,.27,24),
material(0x151515,.95)
);
wheel.rotation.z=Math.PI/2;
wheel.position.set(a,.43,b);
wheel.castShadow=true;
car.add(wheel);
wheels.push(wheel);
}}
car.position.set(x,0,z);
scene.add(car);
return {group:car,wheels,speed:0};
}

const cars=[
makeCar(6,6,0xb52128),
makeCar(24,25,0x234eaa),
makeCar(-25,12,0xd8d8d8),
makeCar(35,-25,0x191919),
makeCar(-25,-25,0x226b43),
makeCar(75,35,0xc39b32)
];

let currentCar=null;
let dx=0,dz=0;
let cameraMode=0;
let cash=5000;
let throttle=false;
let braking=false;

const stick=document.getElementById('stick');
const knob=document.getElementById('knob');

stick.addEventListener('pointerdown',e=>{
stick.setPointerCapture(e.pointerId);
moveStick(e);
});
stick.addEventListener('pointermove',e=>{
if(e.buttons)moveStick(e);
});
stick.addEventListener('pointerup',resetStick);
stick.addEventListener('pointercancel',resetStick);

function moveStick(e){
const r=stick.getBoundingClientRect();
let x=e.clientX-r.left-57.5;
let y=e.clientY-r.top-57.5;
const l=Math.hypot(x,y);
if(l>40){x*=40/l;y*=40/l}
dx=x/40;dz=y/40;
knob.style.left=(32+x)+'px';
knob.style.top=(32+y)+'px';
}
function resetStick(){
dx=0;dz=0;
knob.style.left='32px';knob.style.top='32px';
}

function notify(text){
const n=document.getElementById('notice');
n.innerText=text;
n.style.display='block';
setTimeout(()=>n.style.display='none',1800);
}

window.vehicle=()=>{
if(currentCar){
player.position.copy(currentCar.group.position);
currentCar=null;
notify('You exited the car');
return;
}
let closest=null,distance=9;
for(const c of cars){
let d=player.position.distanceTo(c.group.position);
if(d<distance){distance=d;closest=c}
}
if(closest){
currentCar=closest;
notify('Vehicle entered!');
}else notify('Get closer to a vehicle');
};

window.accelerate=()=>{
if(currentCar){currentCar.speed=Math.min(currentCar.speed+.12,.9)}
else notify('Enter a car first');
};
window.brake=()=>{
if(currentCar)currentCar.speed*=.4;
else notify('No vehicle nearby');
};
window.openShop=()=>{
document.getElementById('menu').style.display='block';
};
window.closeMenu=()=>{
document.getElementById('menu').style.display='none';
};
window.outfit=c=>{
dark.color.setHex(c);
notify('New outfit equipped');
};
window.mission=()=>{
cash+=500;
document.getElementById('cash').innerText=cash;
notify('Vehicle delivery mission complete +₹500');
};
window.cameraChange=()=>{
cameraMode=(cameraMode+1)%3;
notify('Camera view changed');
};

window.garage=()=>{
notify('Welcome to the vehicle garage');
};

function animate(){
requestAnimationFrame(animate);

const target=currentCar?currentCar.group:player;

if(currentCar){
if(Math.abs(dz)>.05){
currentCar.speed=Math.max(-.45,Math.min(.9,currentCar.speed-dz*.015));
}
currentCar.speed*=.985;
currentCar.group.rotation.y-=dx*currentCar.speed*.055;
currentCar.group.translateZ(currentCar.speed);
for(const w of currentCar.wheels)w.rotation.x+=currentCar.speed*.12;
player.position.copy(currentCar.group.position);
}else{
if(Math.hypot(dx,dz)>.05){
player.rotation.y=Math.atan2(dx,dz)+Math.PI;
player.position.x+=dx*.095;
player.position.z+=dz*.095;
}
}

// Camera
let dist=cameraMode===0?8:cameraMode===1?14:23;
const angle=target.rotation.y;
const desired=new THREE.Vector3(
target.position.x+Math.sin(angle)*dist,
target.position.y+4.5,
target.position.z+Math.cos(angle)*dist
);
camera.position.lerp(desired,.08);
camera.lookAt(target.position.x,target.position.y+1,target.position.z);

renderer.render(scene,camera);
}
animate();

addEventListener('resize',()=>{
camera.aspect=innerWidth/innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
