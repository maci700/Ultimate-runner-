# Ultimate-runner-
Kinda like subway surfers
<!DOCTYPE html>
<html>
<head>
  <title>Ultimate Runner</title>
  <style>
    body { margin: 0; overflow: hidden; }
    canvas { display: block; }
    #ui {
      position: absolute;
      top: 10px;
      left: 10px;
      color: white;
      font-family: Arial;
    }
    button {
      margin-top: 5px;
    }
  </style>
</head>
<body>
<canvas id="game"></canvas>

<div id="ui">
  <div id="coins">Coins: 0</div>
  <button onclick="buySkin('gold')">Buy Gold Skin (50)</button>
  <button onclick="toggleHorror()">Toggle Horror 😈</button>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

// LOAD SAVE
let save = JSON.parse(localStorage.getItem("runnerSave")) || {
  coins: 0,
  skin: "black"
};

function saveGame() {
  localStorage.setItem("runnerSave", JSON.stringify(save));
}

// LANES
const lanes = [
  canvas.width/2 - 100,
  canvas.width/2,
  canvas.width/2 + 100
];

let lane = 1;

// PLAYER
let player = {
  y: canvas.height - 150,
  dy: 0,
  jumping: false
};

let speed = 8;
let obstacles = [];
let coins = [];
let powerUps = [];
let score = 0;
let horror = false;

// CHASER
let chaserY = canvas.height;

// CONTROLS
document.addEventListener("keydown", e => {
  if (e.key === "ArrowLeft" && lane > 0) lane--;
  if (e.key === "ArrowRight" && lane < 2) lane++;
  if (e.key === "ArrowUp" && !player.jumping) {
    player.dy = -20;
    player.jumping = true;
  }
});

document.addEventListener("touchstart", e => {
  let x = e.touches[0].clientX;
  if (x < canvas.width/3 && lane > 0) lane--;
  else if (x > canvas.width*2/3 && lane < 2) lane++;
  else if (!player.jumping) {
    player.dy = -20;
    player.jumping = true;
  }
});

// SPAWN
setInterval(()=> obstacles.push({lane: Math.floor(Math.random()*3), y:-50}), 1200);
setInterval(()=> coins.push({lane: Math.floor(Math.random()*3), y:-50}), 800);
setInterval(()=> powerUps.push({lane: Math.floor(Math.random()*3), y:-50}), 5000);

// SHOP
function buySkin(name) {
  if (save.coins >= 50) {
    save.coins -= 50;
    save.skin = name;
    saveGame();
  }
}

function toggleHorror() {
  horror = !horror;
}

// UPDATE LOOP
function update() {
  ctx.fillStyle = horror ? "black" : "#87CEEB";
  ctx.fillRect(0,0,canvas.width,canvas.height);

  let x = lanes[lane];

  // GRAVITY
  player.dy += 1;
  player.y += player.dy;

  if (player.y >= canvas.height - 150) {
    player.y = canvas.height - 150;
    player.jumping = false;
  }

  // DRAW PLAYER
  ctx.fillStyle = save.skin === "gold" ? "gold" : "black";
  ctx.fillRect(x-25, player.y, 50, 50);

  // CHASER
  chaserY -= 0.2;
  ctx.fillStyle = horror ? "red" : "purple";
  ctx.fillRect(x-25, chaserY, 50, 50);

  if (chaserY <= player.y) {
    alert("Caught 👀 Score: " + score);
    location.reload();
  }

  // OBSTACLES
  ctx.fillStyle = "red";
  obstacles.forEach(o => {
    o.y += speed;
    let ox = lanes[o.lane] - 25;
    ctx.fillRect(ox, o.y, 50, 50);

    if (
      x-25 < ox+50 &&
      x+25 > ox &&
      player.y < o.y+50 &&
      player.y+50 > o.y
    ) {
      alert("Game Over 💀 Score: " + score);
      location.reload();
    }
  });

  // COINS
  ctx.fillStyle = "yellow";
  coins.forEach((c,i) => {
    c.y += speed;
    let cx = lanes[c.lane] - 15;
    ctx.fillRect(cx, c.y, 30, 30);

    if (
      x-25 < cx+30 &&
      x+25 > cx &&
      player.y < c.y+30 &&
      player.y+50 > c.y
    ) {
      save.coins++;
      coins.splice(i,1);
      saveGame();
    }
  });

  // POWER UPS
  ctx.fillStyle = "blue";
  powerUps.forEach((p,i) => {
    p.y += speed;
    let px = lanes[p.lane] - 15;
    ctx.fillRect(px, p.y, 30, 30);

    if (
      x-25 < px+30 &&
      x+25 > px &&
      player.y < p.y+30 &&
      player.y+50 > p.y
    ) {
      speed = 14;
      setTimeout(()=> speed = 8, 3000);
      powerUps.splice(i,1);
    }
  });

  // UI
  document.getElementById("coins").innerText = "Coins: " + save.coins;

  score++;
  ctx.fillStyle = "white";
  ctx.fillText("Score: " + score, 20, 40);

  requestAnimationFrame(update);
}

update();
</script>
</body>
</html>
