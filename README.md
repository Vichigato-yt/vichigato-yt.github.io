<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Una cosita para ti</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;overflow:hidden}
body{background:#17245b;color:#fff;font-family:"Comic Sans MS","Comic Neue","Chalkboard SE",cursive;text-align:center}
canvas{position:fixed;inset:0;width:100%;height:100%;touch-action:manipulation}
header{position:fixed;left:0;right:0;top:calc(18px + env(safe-area-inset-top));padding:0 14px;pointer-events:none}
h1{font-size:clamp(26px,7.5vw,48px);color:#ffe45c;text-shadow:2px 3px 0 #d74662;transform:rotate(-2deg)}
footer{position:fixed;left:0;right:0;bottom:calc(16px + env(safe-area-inset-bottom));padding:0 16px;pointer-events:none}
#msg{font-size:clamp(16px,4.6vw,21px);line-height:1.45;max-width:520px;margin:0 auto 12px;min-height:4.4em;text-shadow:0 2px 6px #000}
button{pointer-events:auto;font:bold 19px "Comic Sans MS","Comic Neue",cursive;background:#e0335a;color:#fff;border:3px dashed #fff;border-radius:18px;padding:11px 22px;cursor:pointer;transform:rotate(1.5deg);box-shadow:4px 5px 0 #0007}
button:focus-visible{outline:4px solid #ffe45c}
</style>
</head>
<body>
<canvas id="c" aria-label="Luces que forman un árbol y un corazón"></canvas>
<header><h1 id="titulo"></h1></header>
<footer>
  <p id="msg" aria-live="polite"></p>
  <button id="btn">Ábreme</button>
</footer>
<script>
const NOMBRE = "Ari";  
const FIRMA  = "Vichigato";   
const PASOS = [
  "Hola :) hice esto para ti. Me quedó medio chueco, pero lo hice con cariño.",
  "Mira, un arbolito. No es el más parejo, pero cada lucecita va con un buen deseo.",
  "Ojalá tengas una Navidad tranquila, comas rico y te rías un montón.",
  "Y ya... me gustas. Me daba un poco de vergüenza decirlo, así que hice esta página."
];
// =======================

const $=id=>document.getElementById(id);
const cv=$("c"),x=cv.getContext("2d");
$("titulo").textContent="Feliz Navidad"+(NOMBRE?", "+NOMBRE:"")+"!";
let W,H,paso=0,timer,ac;
const N=520, col=["#ffe45c","#ff5c7a","#5cffb0","#6fd3ff","#fff"];
const luces=[],nieve=[],chispas=[];

function forma(i){
  const s=Math.min(W,H*.62), cx=W/2, cy=H*.45;
  if(paso===0) return [Math.random()*W,Math.random()*H];
  if(paso<3){ // árbol
    if(i<30) return [cx+(Math.random()-.5)*s*.11, cy+s*.34+Math.random()*s*.11];
    if(i<60) return [cx+(Math.random()-.5)*s*.07, cy-s*.45+(Math.random()-.5)*s*.07];
    const h=Math.sqrt(Math.random()), piso=(h*3)%1;
    const ancho=s*.36*h*(.65+.35*piso);
    return [cx+(Math.random()*2-1)*ancho, cy-s*.42+h*s*.76];
  }
  const t=Math.random()*Math.PI*2, r=(i%3?1:Math.sqrt(Math.random()))*s/42;
  return [cx+16*Math.sin(t)**3*r,
          cy-(13*Math.cos(t)-5*Math.cos(2*t)-2*Math.cos(3*t)-Math.cos(4*t))*r];
}
function acomodar(){
  luces.forEach((l,i)=>{[l.tx,l.ty]=forma(i);
    l.c=paso>=3?(i%5?"#ff5c7a":"#fff"):paso&&i<30?"#c98a4b":paso&&i<60?"#ffe45c":paso?(i%7?"#3ee08f":col[i%5]):col[i%5];});
}
function medir(){
  const d=devicePixelRatio||1;W=innerWidth;H=innerHeight;
  cv.width=W*d;cv.height=H*d;x.setTransform(d,0,0,d,0,0);acomodar();
}
for(let i=0;i<N;i++)luces.push({x:Math.random()*innerWidth,y:Math.random()*innerHeight});
for(let i=0;i<110;i++)nieve.push({x:Math.random(),y:Math.random(),r:Math.random()*2.5+.8});
medir();addEventListener("resize",medir);

function punto(px,py,r,c,a){x.globalAlpha=a;x.fillStyle=c;x.beginPath();x.arc(px,py,r,0,7);x.fill();}
function dibujar(t){
  x.clearRect(0,0,W,H);
  nieve.forEach(n=>{n.y=(n.y+n.r*.0005)%1;punto(n.x*W+Math.sin(t/900+n.r*9)*8,n.y*H,n.r,"#fff",.7);});
  luces.forEach((l,i)=>{
    l.x+=(l.tx-l.x)*.045;l.y+=(l.ty-l.y)*.045;
    const b=.65+.35*Math.sin(t/260+i);
    punto(l.x,l.y,6,l.c,.12*b);punto(l.x,l.y,2.3,l.c,b);
  });
  for(let i=chispas.length-1;i>=0;i--){
    const p=chispas[i];p.x+=p.vx;p.y+=p.vy;p.vy+=.04;p.a-=.012;
    x.globalAlpha=Math.max(p.a,0);x.fillStyle=p.c;
    x.save();x.translate(p.x,p.y);x.rotate(p.a*2);
    x.fillRect(-2,-2,4,4);x.restore();
    if(p.a<=0)chispas.splice(i,1);
  }
  x.globalAlpha=1;requestAnimationFrame(dibujar);
}
requestAnimationFrame(dibujar);

function explotar(px,py,n){
  for(let i=0;i<n;i++){const a=Math.random()*7,v=Math.random()*4+1;
    chispas.push({x:px,y:py,vx:Math.cos(a)*v,vy:Math.sin(a)*v-2,a:1,c:i%3?"#ffe45c":"#fff"});}
}
cv.addEventListener("pointerdown",e=>explotar(e.clientX,e.clientY,8));

function escribir(txt){
  clearInterval(timer);const ch=[...txt];let i=0;$("msg").textContent="";
  timer=setInterval(()=>{$("msg").textContent+=ch[i++];if(i>=ch.length)clearInterval(timer);},35);
}
function musica(){ // Jingle Bells hecho con pitidos
  try{
    ac=new (window.AudioContext||window.webkitAudioContext)();
    const E=659,G=784,C=523,D=587,F=698;
    const m=[[E,1],[E,1],[E,2],[E,1],[E,1],[E,2],[E,1],[G,1],[C,1.5],[D,.5],[E,4],
      [F,1],[F,1],[F,1.5],[F,.5],[F,1],[E,1],[E,1],[E,.5],[E,.5],[E,1],[D,1],[D,1],[E,1],[D,2],[G,2]];
    let t=ac.currentTime+.1;
    m.forEach(([f,d])=>{const o=ac.createOscillator(),g=ac.createGain();
      o.type="triangle";o.frequency.value=f;
      g.gain.setValueAtTime(.18,t);g.gain.exponentialRampToValueAtTime(.001,t+d*.22);
      o.connect(g).connect(ac.destination);o.start(t);o.stop(t+d*.22);t+=d*.23;});
  }catch(e){}
}
escribir("Te hice algo. Si quieres, sube un poquito el volumen.");
$("btn").onclick=()=>{
  paso=paso>=PASOS.length?1:paso+1;
  if(paso===1&&(!ac||ac.state!=="closed")){if(ac)ac.close();musica();}
  acomodar();explotar(W/2,H*.45,paso===4?90:30);
  escribir(PASOS[paso-1]+(paso===4&&FIRMA?" — "+FIRMA:""));
  $("btn").textContent=["Sigue","Otra","Falta una","Ver otra vez"][paso-1];
};
</script>
</body>
</html>
