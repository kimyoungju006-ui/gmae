<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Snake Game — Starter Project</title>
  <style>
    :root {
      --bg: #0f1226;
      --panel: #15193a;
      --accent: #7c5cff;
      --accent-2: #22d3ee;
      --text: #e6e9ff;
      --muted: #9aa4ff;
      --danger: #ff4d67;
      --grid: #1e2355;
      --food: #22d3ee;
      --snake: #7c5cff;
      --snake-head: #b79cff;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Noto Sans, Ubuntu, Cantarell, Helvetica Neue, Arial, "Apple Color Emoji", "Segoe UI Emoji";
      background: radial-gradient(1200px 800px at 70% 10%, #1a1f4a 0%, var(--bg) 60%);
      color: var(--text);
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
    }
    .shell {
      width: 100%;
      max-width: 980px;
      display: grid;
      gap: 16px;
      grid-template-columns: 1fr;
    }
    header {
      background: linear-gradient(160deg, var(--panel), #10132b);
      border: 1px solid #232861;
      border-radius: 18px;
      padding: 16px 18px;
      box-shadow: 0 10px 30px rgb(0 0 0 / 40%);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }
    h1 {
      font-size: 18px;
      margin: 0;
      letter-spacing: 0.4px;
      color: #f3f4ff;
    }
    .row { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .badge { background: #1a1f4a; border: 1px solid #2b3174; color: var(--muted); padding: 6px 10px; border-radius: 999px; font-size: 12px; }

    .panel {
      background: linear-gradient(180deg, var(--panel), #10132b);
      border: 1px solid #232861;
      border-radius: 18px;
      padding: 16px;
      box-shadow: 0 20px 60px rgb(0 0 0 / 45%);
      display: grid;
      gap: 16px;
    }
    .grid-wrap { display: grid; grid-template-columns: 1fr; gap: 16px; }

    .hud {
      display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap;
      background: #121738; border: 1px solid #262c72; border-radius: 14px; padding: 10px 12px;
    }
    .stat { display: grid; gap: 2px; min-width: 120px; }
    .stat label { font-size: 11px; color: var(--muted); }
    .stat .value { font-variant-numeric: tabular-nums; font-size: 18px; }

    canvas {
      width: 100%;
      max-width: 560px;
      aspect-ratio: 1 / 1;
      image-rendering: pixelated;
      background: repeating-linear-gradient(90deg, var(--grid) 0 1px, #0f1231 1px 21px),
                  repeating-linear-gradient(0deg, var(--grid) 0 1px, #0f1231 1px 21px);
      border-radius: 16px;
      border: 1px solid #2b3174;
      box-shadow: inset 0 0 0 1px #0b0e24, 0 10px 30px rgb(0 0 0 / 40%);
      display: block;
      margin-inline: auto;
    }

    .controls { display: flex; flex-wrap: wrap; gap: 8px; }
    button, select {
      appearance: none;
      background: #171c44;
      border: 1px solid #2b3174;
      color: var(--text);
      border-radius: 12px;
      padding: 10px 14px;
      font-weight: 600;
      cursor: pointer;
      transition: transform .05s ease, background .2s ease, border-color .2s ease;
    }
    button:hover { background: #1d2356; }
    button:active { transform: translateY(1px); }
    .primary { background: linear-gradient(180deg, var(--accent), #5e3cff); border-color: #6a4cff; color: white; }
    .danger { background: linear-gradient(180deg, var(--danger), #ff2b4b); border-color: #ff2b4b; color: white; }

    .mobile-pad { display: grid; gap: 8px; grid-template-columns: repeat(3, 56px); justify-content: center; margin-top: 4px; }
    .mobile-pad .spacer { visibility: hidden; }

    footer { color: var(--muted); font-size: 12px; text-align: center; }
    a { color: var(--accent-2); text-decoration: none; }
  </style>
</head>
<body>
  <div class="shell">
    <header>
      <h1>🐍 Snake Game — Starter Project</h1>
      <div class="row">
        <span class="badge">Arrow keys / WASD</span>
        <span class="badge">Space: Pause</span>
        <span class="badge">P: Screenshot</span>
      </div>
    </header>

    <section class="panel">
      <div class="hud">
        <div class="stat"><label>Score</label><div class="value" id="score">0</div></div>
        <div class="stat"><label>Best</label><div class="value" id="best">0</div></div>
        <div class="stat"><label>Speed</label>
          <select id="speed">
            <option value="120">Easy</option>
            <option value="90" selected>Normal</option>
            <option value="70">Hard</option>
            <option value="50">Insane</option>
          </select>
        </div>
        <div class="controls">
          <button class="primary" id="startBtn">Start</button>
          <button id="pauseBtn">Pause</button>
          <button class="danger" id="resetBtn">Reset</button>
        </div>
      </div>

      <div class="grid-wrap">
        <canvas id="board" width="420" height="420" aria-label="Snake game board"></canvas>
        <div class="mobile-pad" aria-hidden="true">
          <button data-dir="up">▲</button>
          <span class="spacer"></span>
          <button data-dir="right">►</button>
          <button data-dir="left">◄</button>
          <span class="spacer"></span>
          <button data-dir="down">▼</button>
        </div>
      </div>

      <footer>
        Built for your project. Tweak grid size, colors, or rules inside <code>&lt;script&gt;</code> to learn!<br/>
        Tip: Press <b>P</b> to save a PNG snapshot of the board.
      </footer>
    </section>
  </div>

  <script>
    // ====== Config ======
    const GRID_CELLS = 20; // 20x20 logical grid
    const CELL_PX = 21;    // each cell's pixel size (for the grid texture + canvas set to 420px)
    const WRAP = false;    // hit the wall = game over; set true to wrap around

    // Colors (also mirrored in CSS):
    const COLORS = {
      bg: '#0f1231',
      snake: getComputedStyle(document.documentElement).getPropertyValue('--snake').trim() || '#7c5cff',
      head: getComputedStyle(document.documentElement).getPropertyValue('--snake-head').trim() || '#b79cff',
      food: getComputedStyle(document.documentElement).getPropertyValue('--food').trim() || '#22d3ee',
    };

    // ====== State ======
    const canvas = document.getElementById('board');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const bestEl = document.getElementById('best');
    const speedEl = document.getElementById('speed');
    const startBtn = document.getElementById('startBtn');
    const pauseBtn = document.getElementById('pauseBtn');
    const resetBtn = document.getElementById('resetBtn');

    const bestKey = 'snake.bestScore.v1';
    let best = Number(localStorage.getItem(bestKey) || 0);
    bestEl.textContent = best;

    let snake, dir, nextDir, food, score, tickMs, timer, running, lastTickAt;

    function init() {
      snake = [ {x: 10, y: 10}, {x: 9, y: 10}, {x: 8, y: 10} ];
      dir = {x: 1, y: 0};
      nextDir = {...dir};
      food = randomEmptyCell();
      score = 0;
      scoreEl.textContent = score;
      tickMs = Number(speedEl.value);
      running = false;
      lastTickAt = 0;
      draw();
    }

    function start() {
      if (running) return;
      running = true;
      clearInterval(timer);
      timer = setInterval(tick, tickMs);
    }

    function pause() {
      running = false;
      clearInterval(timer);
    }

    function reset() {
      pause();
      init();
    }

    // ====== Game Loop ======
    function tick() {
      // apply queued direction at the start of the tick
      dir = nextDir;

      const head = {...snake[0]};
      head.x += dir.x;
      head.y += dir.y;

      if (WRAP) {
        head.x = (head.x + GRID_CELLS) % GRID_CELLS;
        head.y = (head.y + GRID_CELLS) % GRID_CELLS;
      }

      // collisions: wall
      if (!WRAP && (head.x < 0 || head.x >= GRID_CELLS || head.y < 0 || head.y >= GRID_CELLS)) {
        gameOver();
        return;
      }

      // collisions: self
      if (snake.some(seg => seg.x === head.x && seg.y === head.y)) {
        gameOver();
        return;
      }

      snake.unshift(head); // move head

      // eat?
      if (head.x === food.x && head.y === food.y) {
        score += 10;
        scoreEl.textContent = score;
        // speed up slightly every 50 points (optional)
        if (score % 50 === 0 && tickMs > 40) {
          tickMs -= 5;
          clearInterval(timer);
          timer = setInterval(tick, tickMs);
        }
        food = randomEmptyCell();
      } else {
        snake.pop(); // move tail
      }

      draw();
    }

    function gameOver() {
      pause();
      best = Math.max(best, score);
      localStorage.setItem(bestKey, best);
      bestEl.textContent = best;
      draw(true);
    }

    // ====== Rendering ======
    function draw(isGameOver = false) {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Food
      drawCell(food.x, food.y, COLORS.food);

      // Snake body
      for (let i = snake.length - 1; i >= 1; i--) {
        drawCell(snake[i].x, snake[i].y, COLORS.snake);
      }
      // Head on top
      drawCell(snake[0].x, snake[0].y, COLORS.head);

      if (isGameOver) {
        overlayText('Game Over', 'Press Start to try again');
      } else if (!running) {
        overlayText('Paused', 'Press Start or Space');
      }
    }

    function drawCell(x, y, color) {
      const pad = 2; // rounded pixel art look
      const size = CELL_PX - pad * 2;
      ctx.fillStyle = color;
      ctx.beginPath();
      const px = x * CELL_PX + pad;
      const py = y * CELL_PX + pad;
      const r = 4; // radius
      roundRect(ctx, px, py, size, size, r);
      ctx.fill();
    }

    function roundRect(ctx, x, y, w, h, r) {
      ctx.moveTo(x + r, y);
      ctx.arcTo(x + w, y, x + w, y + h, r);
      ctx.arcTo(x + w, y + h, x, y + h, r);
      ctx.arcTo(x, y + h, x, y, r);
      ctx.arcTo(x, y, x + w, y, r);
    }

    function overlayText(title, subtitle) {
      ctx.save();
      ctx.fillStyle = 'rgba(0,0,0,0.45)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = '#ffffff';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.font = 'bold 36px system-ui, -apple-system, Segoe UI, Roboto';
      ctx.fillText(title, canvas.width / 2, canvas.height / 2 - 10);
      ctx.font = '16px system-ui, -apple-system, Segoe UI, Roboto';
      ctx.fillStyle = '#cbd5ff';
      ctx.fillText(subtitle, canvas.width / 2, canvas.height / 2 + 22);
      ctx.restore();
    }

    // ====== Utilities ======
    function randomEmptyCell() {
      const occupied = new Set(snake.map(s => `${s.x},${s.y}`));
      let x, y;
      do {
        x = Math.floor(Math.random() * GRID_CELLS);
        y = Math.floor(Math.random() * GRID_CELLS);
      } while (occupied.has(`${x},${y}`));
      return {x, y};
    }

    function queueDirection(nx, ny) {
      // prevent reversing into yourself (cannot go directly opposite of current dir)
      if (nx === -dir.x && ny === -dir.y) return;
      // also avoid double turns within one tick by queuing it
      nextDir = {x: nx, y: ny};
    }

    // ====== Input ======
    document.addEventListener('keydown', (e) => {
      switch (e.key.toLowerCase()) {
        case 'arrowup': case 'w': queueDirection(0,-1); break;
        case 'arrowdown': case 's': queueDirection(0, 1); break;
        case 'arrowleft': case 'a': queueDirection(-1,0); break;
        case 'arrowright': case 'd': queueDirection(1, 0); break;
        case ' ': // space to pause/resume
          e.preventDefault();
          if (running) pause(); else start();
          break;
        case 'p': // screenshot
          savePNG();
          break;
      }
    });

    document.querySelectorAll('[data-dir]').forEach(btn => {
      btn.addEventListener('click', () => {
        const d = btn.getAttribute('data-dir');
        if (d === 'up') queueDirection(0,-1);
        if (d === 'down') queueDirection(0, 1);
        if (d === 'left') queueDirection(-1,0);
        if (d === 'right') queueDirection(1, 0);
        start(); // tap also starts
      });
    });

    startBtn.addEventListener('click', () => start());
    pauseBtn.addEventListener('click', () => running ? pause() : start());
    resetBtn.addEventListener('click', () => reset());
    speedEl.addEventListener('change', () => {
      tickMs = Number(speedEl.value);
      if (running) {
        clearInterval(timer);
        timer = setInterval(tick, tickMs);
      }
    });

    function savePNG() {
      const link = document.createElement('a');
      link.download = `snake-${Date.now()}.png`;
      link.href = canvas.toDataURL('image/png');
      link.click();
    }

    // boot
    init();
  </script>
</body>
</html>
