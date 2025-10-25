<!doctype html>

<html lang="tr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Catch Oyunu — Elma Yakala!</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#ffcc00;--text:#e6eef8}
    *{box-sizing:border-box}
    body{margin:0;display:flex;align-items:center;justify-content:center;height:100vh;background:linear-gradient(180deg,#071022,#0f1724);font-family:Inter,system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial}
    .wrap{width:760px;max-width:95%;background:rgba(255,255,255,0.03);padding:18px;border-radius:12px;box-shadow:0 8px 30px rgba(2,6,23,0.6);color:var(--text)}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px}
    h1{font-size:20px;margin:0}
    .controls{display:flex;gap:8px;align-items:center}
    button{background:var(--accent);border:none;padding:8px 12px;border-radius:8px;cursor:pointer;font-weight:600}
    canvas{display:block;margin:10px auto;border-radius:8px;background:linear-gradient(180deg,#062033,#09324b);box-shadow:inset 0 1px rgba(255,255,255,0.02)}
    .info{display:flex;gap:12px;align-items:center;font-size:14px}
    .hint{opacity:0.8;font-size:13px}
    @media (max-width:420px){.wrap{padding:12px}h1{font-size:16px}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>Elma Yakala! — Basit Oyun</h1>
      <div class="controls">
        <div class="info"><strong>Skor:</strong> <span id="score">0</span></div>
        <button id="restart">Yeniden Başlat</button>
      </div>
    </header><canvas id="game" width="720" height="420"></canvas>
<p class="hint">Klavye: ← ve → ile hareket et. Dokunmatik: ekranın sol/sağ tarafına dokun.</p>

  </div>  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const restartBtn = document.getElementById('restart');

    const W = canvas.width;
    const H = canvas.height;

    // Oyuncu
    const player = {
      x: W/2 - 40,
      y: H - 60,
      w: 80,
      h: 20,
      speed: 6,
      vx: 0
n    };

    let drops = []; // düşen elmalar
    let lastSpawn = 0;
    let spawnInterval = 1200; // ms
    let lastTime = 0;
    let score = 0;
    let gameOver = false;
    let difficultyTimer = 0;

    function spawnDrop(){
      const size = 18 + Math.random()*16;
      drops.push({
        x: Math.random()*(W-size-10)+5,
        y: -size,
        r: size/2,
        vy: 1.2 + Math.random()*1.8
      });
    }

    function reset(){
      drops = [];
      lastSpawn = 0;
      spawnInterval = 1200;
      score = 0;
      gameOver = false;
      difficultyTimer = 0;
      player.x = W/2 - player.w/2;
      scoreEl.textContent = score;
      requestAnimationFrame(loop);
    }

    function update(dt){
      if(gameOver) return;

      // hareket
      player.x += player.vx * player.speed;
      if(player.x < 0) player.x = 0;
      if(player.x + player.w > W) player.x = W - player.w;

      // düşenleri güncelle
      for(let i = drops.length-1; i>=0; i--){
        const d = drops[i];
        d.y += d.vy * (1 + difficultyTimer/15000);
        // çarpışma kontrolü (dikdörtgen - daire)
        const closestX = Math.max(player.x, Math.min(d.x + d.r, player.x + player.w));
        const closestY = Math.max(player.y, Math.min(d.y + d.r, player.y + player.h));
        const dx = (d.x + d.r) - closestX;
        const dy = (d.y + d.r) - closestY;
        if(dx*dx + dy*dy < d.r*d.r){
          // yakalandı
          drops.splice(i,1);
          score += 1;
          scoreEl.textContent = score;
        } else if(d.y - d.r > H){
          // yere düştü -> oyun biter
          gameOver = true;
        }
      }

      // yeni drop spawn
      lastSpawn += dt;
      difficultyTimer += dt;
      if(lastSpawn > spawnInterval){
        spawnDrop();
        lastSpawn = 0;
        // zamanla daha sık
        if(spawnInterval > 420) spawnInterval -= 20;
      }
    }

    function draw(){
      // arka plan
      ctx.clearRect(0,0,W,H);

      // zeminin çizgisi
      ctx.fillStyle = '#062b44';
      ctx.fillRect(0, player.y + player.h, W, 6);

      // oyuncu
      ctx.fillStyle = '#ffcc00';
      ctx.fillRect(player.x, player.y, player.w, player.h);
      // oyuncu gölgesi
      ctx.globalAlpha = 0.12;
      ctx.fillRect(player.x+6, player.y+player.h+2, player.w-12, 6);
      ctx.globalAlpha = 1;

      // düşenler (elmalar)
      for(const d of drops){
        // elma gövdesi
        ctx.beginPath();
        ctx.arc(d.x + d.r, d.y + d.r, d.r, 0, Math.PI*2);
        ctx.fillStyle = '#ff4d4d';
        ctx.fill();
        // elma sapı
        ctx.beginPath();
        ctx.fillStyle = '#7a4f2c';
        ctx.fillRect(d.x + d.r - 2, d.y - 6, 4, 6);
        // yaprak
        ctx.beginPath();
        ctx.ellipse(d.x + d.r + 6, d.y - 2, 6, 3, -0.8, 0, Math.PI*2);
        ctx.fillStyle = '#3aa05a';
        ctx.fill();
      }

      if(gameOver){
        ctx.fillStyle = 'rgba(2,6,23,0.6)';
        ctx.fillRect(0,0,W,H);
        ctx.fillStyle = '#fff';
        ctx.textAlign = 'center';
        ctx.font = '28px system-ui,Arial';
        ctx.fillText('Oyun Bitti', W/2, H/2 - 12);
        ctx.font = '16px system-ui,Arial';
        ctx.fillText('Toplam skor: ' + score, W/2, H/2 + 18);
        ctx.fillText('Yeniden başlatmak için "Yeniden Başlat" tuşuna bas.', W/2, H/2 + 48);
      }
    }

    function loop(ts){
      if(!lastTime) lastTime = ts;
      const dt = ts - lastTime;
      lastTime = ts;
      update(dt);
      draw();
      if(!gameOver) requestAnimationFrame(loop);
    }

    // kontroller
    window.addEventListener('keydown', e => {
      if(e.key === 'ArrowLeft' || e.key === 'a') player.vx = -1;
      if(e.key === 'ArrowRight' || e.key === 'd') player.vx = 1;
    });
    window.addEventListener('keyup', e => {
      if(e.key === 'ArrowLeft' || e.key === 'a') { if(player.vx === -1) player.vx = 0 }
      if(e.key === 'ArrowRight' || e.key === 'd') { if(player.vx === 1) player.vx = 0 }
    });

    // dokunmatik kontroller (mobil)
    canvas.addEventListener('touchstart', e => {
      e.preventDefault();
      const t = e.touches[0];
      const rect = canvas.getBoundingClientRect();
      const x = t.clientX - rect.left;
      player.vx = x < W/2 ? -1 : 1;
    }, {passive:false});
    canvas.addEventListener('touchend', e => { player.vx = 0 });

    restartBtn.addEventListener('click', () => {
      reset();
    });

    // başlangıç
    reset();
  </script></body>
</html>
