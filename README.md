# horizon-drift-adventure
My first car adventures game 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Horizon Drift: Adventure</title>
<style>
:root{--cyan:#56e5ff;--gold:#ffd166;--panel:rgba(7,15,29,.78)}
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#07111f;color:#fff;font-family:Inter,system-ui,Segoe UI,Arial,sans-serif}canvas{display:block;width:100%;height:100%;touch-action:none}
#hud{position:absolute;inset:0;pointer-events:none;display:none}.top{display:flex;justify-content:space-between;gap:10px;padding:14px;align-items:flex-start}.glass{background:var(--panel);border:1px solid #ffffff25;box-shadow:0 8px 30px #0005;backdrop-filter:blur(10px);border-radius:14px;padding:10px 13px}.brand{font-weight:900;letter-spacing:1px;color:var(--cyan);font-size:12px}.stat{font-weight:800;font-size:18px}.small{font-size:11px;color:#b8c7d9}.meters{width:min(260px,45vw)}.meter{height:8px;background:#ffffff20;border-radius:10px;overflow:hidden;margin:5px 0 8px}.fill{height:100%;width:100%;border-radius:10px;transition:width .15s}.fuel{background:linear-gradient(90deg,#ffb703,#ffe66d)}.health{background:linear-gradient(90deg,#ff4d6d,#ff9f9f)}.nitro{background:linear-gradient(90deg,#00c8ff,#9b8cff)}.right{text-align:right}.mission{position:absolute;top:100px;left:50%;transform:translateX(-50%);min-width:230px;text-align:center}.bottom{position:absolute;bottom:14px;left:14px;right:14px;display:flex;justify-content:space-between;align-items:end}.speedbox{min-width:110px}.speed{font-size:34px;font-weight:950;line-height:1}.touch{pointer-events:auto;display:flex;gap:9px;align-items:end}.touch button{width:54px;height:54px;border:1px solid #ffffff50;border-radius:16px;background:#071a2dcc;color:white;font-size:20px;font-weight:800;touch-action:none}.touch button:active{background:#1689a9}.touch .wide{width:65px;font-size:12px}.screen{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;padding:20px;background:linear-gradient(130deg,#07111fe8,#0c2748c9)}.panel{width:min(480px,94vw);padding:26px;border-radius:24px;background:rgba(5,13,27,.86);border:1px solid #ffffff2c;box-shadow:0 25px 80px #0009;text-align:center}.eyebrow{font-size:11px;letter-spacing:3px;color:var(--cyan);font-weight:900}.panel h1{font-size:clamp(30px,7vw,48px);line-height:1;margin:10px 0}.panel p{color:#b9c7d8;line-height:1.5}.btn{border:0;border-radius:12px;padding:13px 20px;margin:5px;background:linear-gradient(110deg,#00b8d9,#5865f2);color:#fff;font-weight:900;font-size:14px;cursor:pointer}.btn.secondary{background:#ffffff16;border:1px solid #ffffff2c}.colors{display:flex;justify-content:center;gap:10px;margin:15px}.swatch{width:29px;height:29px;border-radius:50%;border:3px solid #ffffff55;cursor:pointer}.swatch.selected{outline:2px solid white;outline-offset:3px}.keys{font-size:11px;color:#9eafc3;margin-top:12px}.hidden{display:none!important}
@media(max-width:600px){.top{padding:8px}.glass{padding:8px 10px}.mission{top:92px}.bottom{bottom:8px;left:8px;right:8px}.touch button{width:47px;height:49px}.speed{font-size:29px}.meters{width:135px}}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="hud">
 <div class="top">
  <div class="glass meters"><div class="brand">HORIZON DRIFT</div><div class="small">FUEL</div><div class="meter"><div id="fuelBar" class="fill fuel"></div></div><div class="small">DAMAGE / HEALTH</div><div class="meter"><div id="healthBar" class="fill health"></div></div><div class="small">NITRO</div><div class="meter"><div id="nitroBar" class="fill nitro"></div></div></div>
  <div class="glass right"><div class="small">DISTANCE</div><div class="stat" id="distance">0 m</div><div class="small">SCORE</div><div class="stat" id="score">0</div><button class="btn secondary" id="pauseBtn">Ⅱ</button></div>
 </div>
 <div class="glass mission"><div class="brand">CURRENT MISSION</div><div id="missionText">Collect 10 coins</div><div class="small" id="missionProgress">0 / 10</div></div>
 <div class="bottom"><div class="glass speedbox"><div class="small">SPEED</div><div class="speed"><span id="speed">0</span><small style="font-size:12px"> km/h</small></div><div class="small" id="zone">SUNNY DESERT</div></div>
  <div class="touch"><button data-key="ArrowLeft">◀</button><button data-key="ArrowRight">▶</button><button class="wide" data-key="ArrowDown">BRAKE</button><button class="wide" data-key="ArrowUp">GO</button><button class="wide" data-key="Space">NITRO</button></div>
 </div>
</div>
<div id="menu" class="screen"><div class="panel"><div class="eyebrow">AN ENDLESS ROAD TRIP</div><h1>HORIZON<br><span style="color:#56e5ff">DRIFT</span></h1><p>Adventure is waiting beyond the horizon. Dodge traffic, collect supplies and push your limits.</p><div class="small">CHOOSE YOUR RIDE</div><div class="colors" id="colors"></div><button class="btn" id="startBtn">START ADVENTURE ▶</button><div class="keys">WASD / ARROWS to drive · SPACE for nitro · P to pause</div></div></div>
<div id="pause" class="screen hidden"><div class="panel"><div class="eyebrow">TAKE A BREATHER</div><h1>PAUSED</h1><p>Your adventure is waiting.</p><button class="btn" id="resumeBtn">RESUME</button><button class="btn secondary" id="restartBtn">RESTART</button></div></div>
<div id="over" class="screen hidden"><div class="panel"><div class="eyebrow">RUN COMPLETE</div><h1>GAME OVER</h1><p id="result">You travelled 0 m.</p><div class="stat" id="finalScore">SCORE 0</div><p class="small" id="best">BEST 0</p><button class="btn" id="againBtn">DRIVE AGAIN</button></div></div>
<script>
(()=> {
'use strict';
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d');
const $=id=>document.getElementById(id);
let W=innerWidth,H=innerHeight,dpr=1;
function resize(){dpr=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;canvas.width=W*dpr;canvas.height=H*dpr;ctx.setTransform(dpr,0,0,dpr,0,0)}
addEventListener('resize',resize);resize();
const colors=['#ff4d6d','#35c9ff','#f7b801','#8ac926','#b388ff'];
let carColor=colors[0],keys={},state='menu',last=0,elapsed=0,spawn=0,roadOffset=0;
let car,objects,particles,skids,score,distance,fuel,health,nitro,speed,mission,zoneIndex,best=+(localStorage.horizonBest||0);
const zones=[{name:'SUNNY DESERT',sky:'#f5b96b',far:'#b96e4c',ground:'#d79b58',road:'#45434a',edge:'#fff0c2',rain:0},{name:'FOREST CANYON',sky:'#8bc6b0',far:'#376c59',ground:'#528b62',road:'#343f42',edge:'#c1e8b6',rain:0},{name:'SNOWY MOUNTAINS',sky:'#b7d9ef',far:'#7798b0',ground:'#d5e7ef',road:'#536574',edge:'#ffffff',rain:1},{name:'CYBERPUNK NIGHT',sky:'#171b46',far:'#553b83',ground:'#25274c',road:'#242638',edge:'#ff43dc',rain:0}];
const rand=(a,b)=>a+Math.random()*(b-a);
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v));
function reset(){car={x:0,tilt:0,bounce:0,vy:0};objects=[];particles=[];skids=[];score=0;distance=0;fuel=100;health=100;nitro=100;speed=0;elapsed=0;spawn=0;roadOffset=0;zoneIndex=0;mission={kind:'coin',goal:10,done:0};}
function audio(){if(!audio.ctx){try{let A=window.AudioContext||window.webkitAudioContext;audio.ctx=new A();audio.master=audio.ctx.createGain();audio.master.gain.value=.12;audio.master.connect(audio.ctx.destination);audio.osc=audio.ctx.createOscillator();audio.gain=audio.ctx.createGain();audio.osc.type='sawtooth';audio.gain.gain.value=0;audio.osc.connect(audio.gain);audio.gain.connect(audio.master);audio.osc.start()}catch(e){}}if(audio.ctx?.state==='suspended')audio.ctx.resume()}
function beep(freq=600,dur=.12,type='sine'){if(!audio.ctx)return;let o=audio.ctx.createOscillator(),g=audio.ctx.createGain();o.type=type;o.frequency.value=freq;g.gain.setValueAtTime(.16,audio.ctx.currentTime);g.gain.exponentialRampToValueAtTime(.001,audio.ctx.currentTime+dur);o.connect(g);g.connect(audio.master);o.start();o.stop(audio.ctx.currentTime+dur)}
function setState(s){state=s;$('menu').classList.toggle('hidden',s!=='menu');$('pause').classList.toggle('hidden',s!=='pause');$('over').classList.toggle('hidden',s!=='over');$('hud').style.display=s==='play'?'block':'none'}
function start(){audio();reset();setState('play');last=performance.now()}
$('startBtn').onclick=start;$('againBtn').onclick=start;$('resumeBtn').onclick=()=>{setState('play');last=performance.now()};$('restartBtn').onclick=start;$('pauseBtn').onclick=()=>setState('pause');
colors.forEach((c,i)=>{let b=document.createElement('button');b.className='swatch'+(!i?' selected':'');b.style.background=c;b.title='Car colour';b.onclick=()=>{carColor=c;document.querySelectorAll('.swatch').forEach(x=>x.classList.remove('selected'));b.classList.add('selected')};$('colors').append(b)});
addEventListener('keydown',e=>{if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code)||['ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.key))e.preventDefault();keys[e.code]=true;keys[e.key]=true;if((e.key==='p'||e.key==='Escape')&&state==='play')setState('pause');else if((e.key==='p'||e.key==='Escape')&&state==='pause'){setState('play');last=performance.now()}});
addEventListener('keyup',e=>{keys[e.code]=false;keys[e.key]=false});
document.querySelectorAll('[data-key]').forEach(b=>{let k=b.dataset.key;const on=e=>{e.preventDefault();keys[k]=true},off=e=>{e.preventDefault();keys[k]=false};b.addEventListener('pointerdown',on);['pointerup','pointercancel','pointerleave'].forEach(ev=>b.addEventListener(ev,off))});
function road(){let z=zones[zoneIndex];ctx.fillStyle=z.sky;ctx.fillRect(0,0,W,H);let horizon=H*.35;ctx.fillStyle=z.far;ctx.beginPath();ctx.moveTo(0,horizon+35);for(let x=0;x<=W+20;x+=30){let y=horizon+Math.sin(x*.009+zoneIndex)*25+Math.cos(x*.021)*13;ctx.lineTo(x,y)}ctx.lineTo(W,H);ctx.lineTo(0,H);ctx.fill();ctx.fillStyle=z.ground;ctx.fillRect(0,horizon+35,W,H);
 // roadside scenery
 for(let i=0;i<14;i++){let y=((i*83+roadOffset*.75)%(H-horizon))+horizon;let scale=(y-horizon)/(H-horizon);let x=(i%2?W*.08:W*.92)+(Math.sin(i*12)*20);drawTree(x,y,scale,z)}
 let roadW=Math.min(W*.72,650),cx=W/2;ctx.fillStyle=z.road;ctx.beginPath();ctx.moveTo(cx-roadW*.12,horizon);ctx.lineTo(cx+roadW*.12,horizon);ctx.lineTo(cx+roadW*.58,H);ctx.lineTo(cx-roadW*.58,H);ctx.closePath();ctx.fill();
 ctx.strokeStyle=z.edge;ctx.lineWidth=4;ctx.beginPath();ctx.moveTo(cx-roadW*.12,horizon);ctx.lineTo(cx-roadW*.58,H);ctx.moveTo(cx+roadW*.12,horizon);ctx.lineTo(cx+roadW*.58,H);ctx.stroke();
 // dashed lane dividers
 ctx.strokeStyle='#ffffffaa';ctx.lineWidth=3;for(let lane of [-1,0,1]){if(!lane)continue;let xTop=cx+lane*roadW*.04,xBot=cx+lane*roadW*.19;for(let j=0;j<9;j++){let y=((j*95+roadOffset*1.35)%(H-horizon))+horizon;let t=(y-horizon)/(H-horizon),x=xTop+(xBot-xTop)*t;ctx.beginPath();ctx.moveTo(x,y);ctx.lineTo(x+lane*2,y+18+35*t);ctx.stroke()}}
 // weather
 if(z.rain)for(let i=0;i<75;i++){let x=(i*97+elapsed*180)%(W+40),y=(i*53+elapsed*330)%(H);ctx.strokeStyle='#e8f7ff88';ctx.beginPath();ctx.moveTo(x,y);ctx.lineTo(x-5,y+13);ctx.stroke()}
}
function drawTree(x,y,s,z){if(s<.02)return;ctx.save();ctx.translate(x,y);ctx.scale(s,s);if(zoneIndex===0){ctx.fillStyle='#8a5636';ctx.fillRect(-5,-38,10,42);ctx.fillStyle='#3d7952';ctx.beginPath();ctx.arc(0,-44,25,0,7);ctx.fill()}else if(zoneIndex===2){ctx.fillStyle='#eff8ff';ctx.beginPath();ctx.moveTo(0,-90);ctx.lineTo(-30,0);ctx.lineTo(30,0);ctx.fill()}else{ctx.fillStyle='#65452f';ctx.fillRect(-5,-42,10,45);ctx.fillStyle=zoneIndex===3?'#e747c9':'#1d654d';ctx.beginPath();ctx.arc(0,-55,29,0,7);ctx.fill()}ctx.restore()}
function roadX(lane,y){let t=(y-H*.35)/(H*.65);return W/2+lane*Math.min(W*.72,650)*(.12+.46*t)}
function spawnObj(){let r=Math.random(),type=r<.32?'coin':r<.43?'fuel':r<.51?'repair':r<.63?'ramp':r<.70?'boost':'traffic';objects.push({type,lane:Math.floor(rand(-1.5,1.5)),y:H*.35+5,phase:rand(0,7),hit:false})}
function drawCar(x,y,scale,color,tilt=0){ctx.save();ctx.translate(x,y);ctx.rotate(tilt);ctx.scale(scale,scale);ctx.fillStyle='#090d15';ctx.fillRect(-27,-4,12,35);ctx.fillRect(15,-4,12,35);ctx.fillStyle=color;ctx.beginPath();ctx.moveTo(-25,28);ctx.lineTo(-29,-5);ctx.quadraticCurveTo(-25,-29,-15,-34);ctx.lineTo(15,-34);ctx.quadraticCurveTo(27,-25,29,-5);ctx.lineTo(25,28);ctx.quadraticCurveTo(0,37,-25,28);ctx.fill();ctx.fillStyle='#bdeeff';ctx.beginPath();ctx.moveTo(-17,-10);ctx.lineTo(-12,-27);ctx.lineTo(12,-27);ctx.lineTo(17,-10);ctx.fill();ctx.fillStyle='#172334';ctx.fillRect(-19,1,38,12);ctx.fillStyle='#fff3b0';ctx.fillRect(-22,22,8,4);ctx.fillRect(14,22,8,4);ctx.restore()}
function drawObject(o){let y=o.y,t=(y-H*.35)/(H*.65),x=roadX(o.lane,y),s=.25+t*1.1;ctx.save();ctx.translate(x,y);ctx.scale(s,s);if(o.type==='coin'){ctx.fillStyle='#ffd23f';ctx.beginPath();ctx.arc(0,0,13,0,7);ctx.fill();ctx.strokeStyle='#fff2a6';ctx.lineWidth=3;ctx.stroke();ctx.fillStyle='#a66a00';ctx.font='bold 15px Arial';ctx.textAlign='center';ctx.fillText('$',0,5)}else if(o.type==='fuel'){ctx.fillStyle='#ff5252';ctx.fillRect(-10,-16,20,31);ctx.fillStyle='#fff';ctx.fillRect(-4,-11,8,20);ctx.fillStyle='#333';ctx.fillRect(-5,-21,10,5)}else if(o.type==='repair'){ctx.strokeStyle='#eaffff';ctx.lineWidth=7;ctx.beginPath();ctx.arc(0,0,12,0,7);ctx.stroke();ctx.fillStyle='#42d6a4';ctx.fillRect(-4,-18,8,36)}else if(o.type==='ramp'){ctx.fillStyle='#f4a261';ctx.beginPath();ctx.moveTo(-25,12);ctx.lineTo(25,12);ctx.lineTo(15,-12);ctx.closePath();ctx.fill()}else if(o.type==='boost'){ctx.fillStyle='#00d9ff';ctx.fillRect(-22,-12,44,24);ctx.fillStyle='#fff';ctx.font='bold 18px Arial';ctx.textAlign='center';ctx.fillText('»',0,6)}else{ctx.fillStyle='#ff7043';ctx.fillRect(-22,-32,44,60);ctx.fillStyle='#b9f4ff';ctx.fillRect(-14,-22,28,17);ctx.fillStyle='#111';ctx.fillRect(-26,18,12,14);ctx.fillRect(14,18,12,14)}ctx.restore()}
function update(dt){elapsed+=dt;let accelerating=keys.ArrowUp||keys.KeyW||keys.w,braking=keys.ArrowDown||keys.KeyS||keys.s,left=keys.ArrowLeft||keys.KeyA||keys.a,right=keys.ArrowRight||keys.KeyD||keys.d,n=keys.Space;
 speed=clamp(speed+(accelerating?100:0)-(braking?180:25)*dt,0,250);if(n&&nitro>0&&speed>35){speed=clamp(speed+160*dt,0,310);nitro=Math.max(0,nitro-35*dt)}else nitro=Math.min(100,nitro+10*dt);
 let steer=(right?1:0)-(left?1:0);car.x=clamp(car.x+steer*(1.8+speed/90)*dt,-1.45,1.45);car.tilt+=(steer*.22-car.tilt)*Math.min(1,dt*7);if(Math.abs(car.x)>1.2)speed*=.985;
 fuel-=dt*(.75+speed/180);if(fuel<=0){fuel=0;speed*=.985}
 distance+=speed*dt/3.6;score+=Math.floor(speed*dt*.04);roadOffset+=speed*dt*.65;
 let newZone=Math.floor(distance/1500)%4;if(newZone!==zoneIndex){zoneIndex=newZone;beep(500,0.2)}
 spawn-=dt;if(spawn<=0){spawnObj();spawn=rand(.45,.9)*(250/Math.max(80,speed))}
 for(let o of objects){o.y+=(speed*.85+80)*dt;if(o.type==='traffic')o.phase+=dt;let x=roadX(o.lane,o.y),carScreenX=W/2+car.x*Math.min(W*.72,650)*.46,near=Math.abs(o.y-(H*.82))<35&&Math.abs(x-carScreenX)<(o.type==='traffic'?43:34);if(near&&!o.hit){o.hit=true;if(o.type==='coin'){score+=100;mission.done++;beep(880,.08)}else if(o.type==='fuel'){fuel=Math.min(100,fuel+38);beep(420,.18)}else if(o.type==='repair'){health=Math.min(100,health+30);beep(700,.15)}else if(o.type==='boost'){nitro=Math.min(100,nitro+45);speed=Math.min(310,speed+45);beep(1000,.2)}else if(o.type==='ramp'){car.bounce=1.2;score+=150;mission.kind='ramp';mission.goal=3;mission.done=Math.min(3,mission.done+1);beep(300,.2)}else{health-=22;speed*=.65;beep(110,.3,'sawtooth');for(let j=0;j<10;j++)particles.push({x:carScreenX,y:H*.82,vx:rand(-100,100),vy:rand(-140,40),life:.5})}}}
 objects=objects.filter(o=>o.y<H+70&&!o.hit||o.y<H+70&&o.type==='traffic'&&!o.hit);
 if(car.bounce>0)car.bounce=Math.max(0,car.bounce-dt*1.7);
 particles.forEach(p=>{p.x+=p.vx*dt;p.y+=p.vy*dt;p.life-=dt});particles=particles.filter(p=>p.life>0);
 if(mission.done>=mission.goal){score+=500;mission={kind:mission.kind==='coin'?'ramp':'coin',goal:mission.kind==='coin'?3:10,done:0};beep(1200,.3)}
 if(audio.osc){audio.osc.frequency.setTargetAtTime(60+speed*2,audio.ctx.currentTime,.08);audio.gain.gain.setTargetAtTime(state==='play'?.025:0,audio.ctx.currentTime,.1)}
 if(fuel<=0||health<=0){gameOver()}
}
function gameOver(){setState('over');best=Math.max(best,score);localStorage.horizonBest=best;$('result').textContent=`You travelled ${Math.floor(distance)} metres.`;$('finalScore').textContent='SCORE '+score;$('best').textContent='BEST '+best}
function render(){road();let y=H*.82,x=W/2+car.x*Math.min(W*.72,650)*.46; // skid marks while steering
 if(state==='play'&&Math.abs(car.tilt)>.1&&speed>90){skids.push({x:x-18,y:y+25,life:1});skids.push({x:x+18,y:y+25,life:1})}skids.forEach(s=>{ctx.fillStyle=`rgba(10,10,10,${s.life*.35})`;ctx.fillRect(s.x,s.y,4,18);s.life-=.012});skids=skids.filter(s=>s.life>0);
 objects.forEach(drawObject);particles.forEach(p=>{ctx.fillStyle='#ffd166';ctx.globalAlpha=clamp(p.life*2,0,1);ctx.fillRect(p.x,p.y,4,4)});ctx.globalAlpha=1;
 if(state!=='menu')drawCar(x,y-car.bounce*40,1.15,carColor,car.tilt);
 if(keys.Space&&state==='play'&&nitro>0){ctx.fillStyle='#42eaff';ctx.beginPath();ctx.moveTo(x-13,y+30);ctx.lineTo(x-5,y+70+rand(0,12));ctx.lineTo(x,y+30);ctx.fill();ctx.beginPath();ctx.moveTo(x+5,y+30);ctx.lineTo(x+14,y+68+rand(0,12));ctx.lineTo(x+17,y+30);ctx.fill()}
 if(state==='play'){ $('fuelBar').style.width=fuel+'%';$('healthBar').style.width=health+'%';$('nitroBar').style.width=nitro+'%';$('distance').textContent=Math.floor(distance)+' m';$('score').textContent=score;$('speed').textContent=Math.floor(speed);$('zone').textContent=zones[zoneIndex].name;$('missionText').textContent=mission.kind==='coin'?'Collect coins':'Jump over ramps';$('missionProgress').textContent=mission.done+' / '+mission.goal}
}
function loop(t){let dt=Math.min(.04,(t-last)/1000||0);last=t;if(state==='play')update(dt);render();requestAnimationFrame(loop)}
reset();requestAnimationFrame(loop);
})();
</script>
</body>
</html>
