
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ANT EMPIRE</title>
<style>
body {
  background: #17251a;
  color: white;
  font-family: sans-serif;
  text-align: center;
  padding: 15px;
}
h1 { color: #a5e878; }
.resources {
  display: flex;
  justify-content: center;
  gap: 15px;
  flex-wrap: wrap;
  margin: 20px;
}
#map {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 5px;
  max-width: 350px;
  margin: 20px auto;
}
.tile {
  aspect-ratio: 1;
  background: #426b38;
  border: 2px solid #789b55;
  border-radius: 8px;
  display: grid;
  place-items: center;
  font-size: 25px;
}
.base { background: #b07836; }
.enemy { background: #783b35; }
button {
  background: #83bd52;
  border: none;
  border-radius: 8px;
  padding: 12px;
  margin: 5px;
  font-size: 16px;
}
</style>
</head>
<body>

<h1>🐜 ANT EMPIRE</h1>
<p>巨大昆虫の帝国を築こう！</p>

<div class="resources">
  <span>🍖 食料：<b id="food">100</b></span>
  <span>🪵 木材：<b id="wood">100</b></span>
  <span>🪨 石材：<b id="stone">100</b></span>
</div>

<h2>🌍 ワールドマップ</h2>
<div id="map"></div>

<p id="message">自分のアリの巣を守ろう！</p>

<button onclick="gather()">資源を集める</button>
<button onclick="train()">アリを訓練する</button>

<p>🐜 アリの兵士：<b id="ants">5</b></p>

<script>
let food = 100;
let wood = 100;
let stone = 100;
let ants = 5;

const tiles = [
"🌲","🌲","🌿","🪨","🌲",
"🌿","🌲","🌿","🌲","🌿",
"🪨","🌿","🏰","🌿","🌲",
"🌲","🌿","🌲","🌿","🌿",
"🌿","🪨","🌲","🌿","👹"
];

const map = document.getElementById("map");

tiles.forEach((item, i) => {
  const tile = document.createElement("div");
  tile.className = "tile";
  if (i === 12) tile.classList.add("base");
  if (i === 24) tile.classList.add("enemy");
  tile.textContent = item;
  map.appendChild(tile);
});

function update() {
  document.getElementById("food").textContent = food;
  document.getElementById("wood").textContent = wood;
  document.getElementById("stone").textContent = stone;
  document.getElementById("ants").textContent = ants;
}

function gather() {
  food += 20;
  wood += 20;
  stone += 10;
  update();
  document.getElementById("message").textContent =
    "資源を集めた！";
}

function train() {
  if (food >= 20 && wood >= 10) {
    food -= 20;
    wood -= 10;
    ants++;
    update();
    document.getElementById("message").textContent =
      "新しいアリの兵士が誕生した！";
  } else {
    document.getElementById("message").textContent =
      "資源が足りない！";
  }
}
</script>

</body>
</html>
