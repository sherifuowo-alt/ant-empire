<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ANT EMPIRE</title>
<style>
body{margin:0;background:#17251b;color:white;font-family:sans-serif;text-align:center;padding:12px}
h1{color:#a9df8c} .panel{background:#293d2e;padding:14px;border-radius:14px;margin:12px auto;max-width:520px}
button{background:#a9df8c;color:#17251b;border:0;border-radius:9px;padding:10px;margin:4px;font-weight:bold}
#map{display:grid;grid-template-columns:repeat(5,1fr);gap:4px;max-width:440px;margin:auto}
.tile{aspect-ratio:1;background:#567b43;border-radius:8px;font-size:25px;padding:0}
.tile:active{outline:3px solid white}
.small{font-size:13px;color:#d7e5d2}
</style>
</head>
<body>
<h1>🐜 ANT EMPIRE</h1>
<p>巨大昆虫帝国を築き上げろ！</p>
<div class="panel">
<h3>📦 帝国の資源</h3>
🍖 食料 <span id="food">100</span>　
🪵 木材 <span id="wood">100</span>　
🪨 石材 <span id="stone">50</span>
</div>
<div class="panel">
<h3>🌍 ワールドマップ</h3>
<p class="small">自分の部隊を選び、移動先のマスを押そう！</p>
<div id="map"></div>
<p id="status">部隊を選択してください。</p>
</div>
<div class="panel">
<h3>🐜 軍隊</h3>
<p>兵隊アリ：<span id="ants">10</span>匹</p>
<button onclick="train()">兵隊アリを5匹育成（食料20・木材10）</button>
<button onclick="gather()">資源を採集する</button>
</div>
<div class="panel">
<h3>🏰 帝国情報</h3>
<p id="info">自分の巣を守り、領土を広げよう！</p>
</div>
<script>
let food=100,wood=100,stone=50,ants=10;
let unit={x:1,y:2},selected=false;
let tiles=[
['🌲','🌲','🌳','🪨','🌲'],
['🌳','🌿','🌿','🌿','🌲'],
['🌿','🐜','🌿','👾','🌿'],
['🪨','🌿','🌲','🌿','🪨'],
['🌲','🌳','🌿','🌲','🌳']
];
let enemyAlive=true;
function draw(){
let map=document.getElementById('map');map.innerHTML='';
for(let y=0;y<5;y++)for(let x=0;x<5;x++){
let b=document.createElement('button');b.className='tile';
let symbol=tiles[y][x];
if(x===unit.x&&y===unit.y)symbol='🐜';
if(x===1&&y===2)symbol='🏰';
if(enemyAlive&&x===3&&y===2)symbol='👾';
b.textContent=symbol;
b.onclick=()=>tap(x,y);
map.appendChild(b);
}
document.getElementById('food').textContent=food;
document.getElementById('wood').textContent=wood;
document.getElementById('stone').textContent=stone;
document.getElementById('ants').textContent=ants;
}
function tap(x,y){
if(!selected){selected=true;document.getElementById('status').textContent='移動先を選んでください！';return;}
if(Math.abs(x-unit.x)+Math.abs(y-unit.y)>1){document.getElementById('status').textContent='隣のマスに移動してね！';return;}
if(enemyAlive&&x===3&&y===2){
if(ants>=5){ants-=5;enemyAlive=false;food+=40;document.getElementById('status').textContent='勝利！敵の巣を攻略した！食料40を獲得！';}
else{document.getElementById('status').textContent='兵隊アリが足りない！5匹必要！';}
}else{unit={x,y};document.getElementById('status').textContent='部隊が移動した！';}
selected=false;draw();
}
function train(){
if(food>=20&&wood>=10){food-=20;wood-=10;ants+=5;document.getElementById('info').textContent='新しい兵隊アリが誕生！';}
else document.getElementById('info').textContent='資源が足りない！';
draw();
}
function gather(){food+=20;wood+=15;stone+=5;document.getElementById('info').textContent='資源を採集した！';draw();}
draw();
</script>
</body>
</html>
