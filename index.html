<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Digital Portfolio | กรวิชญ์ ขำระหงษ์</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; }
  html, body { height: 100%; }
  body {
    margin: 0;
    min-height: 100vh;
    background: linear-gradient(to bottom, #0b1220 0%, #1b2a41 55%, #2c3e55 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
    overflow: hidden;
    font-family: 'Noto Sans Thai', sans-serif;
  }

  /* ผืนผ้าใบสำหรับฝน */
  #rain { position: fixed; inset: 0; width: 100%; height: 100%; z-index: 0; pointer-events: none; }

  /* แสงฟ้าแลบ */
  #flash { position: fixed; inset: 0; background: #cfe3ff; opacity: 0; z-index: 1; pointer-events: none; transition: opacity .25s ease-out; }

  .scene { position: relative; z-index: 2; width: 100%; max-width: 36rem; perspective: 900px; }

  .card {
    --rx: 0deg; --ry: 0deg; --sx: 0px; --sy: 25px;
    background: #fff;
    width: 100%;
    border-radius: 1.5rem;
    overflow: hidden;
    border: 1px solid rgba(255,255,255,.4);
    transform: rotateX(var(--rx)) rotateY(var(--ry));
    box-shadow: var(--sx) var(--sy) 50px rgba(0,0,0,.55);   /* เงาขยับตามเมาส์/นิ้ว */
    transition: transform .15s ease-out, box-shadow .15s ease-out;
    will-change: transform;
  }
  .banner { height: 8rem; background: linear-gradient(to right, #2563eb, #4f46e5); }
  .content { padding: 0 1.5rem 2rem; text-align: center; }
  .avatar-box { height: 7rem; margin-top: -3.5rem; margin-bottom: 1rem; display: flex; justify-content: center; }
  .avatar {
    width: 7rem; height: 7rem; border-radius: 50%; object-fit: cover;
    border: 4px solid #fff; box-shadow: 0 4px 8px rgba(0,0,0,.25); background: #fff;
  }
  h1 { font-size: 1.5rem; font-weight: 700; color: #1e293b; margin: 0; }
  .role { color: #2563eb; font-weight: 500; font-size: .875rem; margin: .25rem 0 0; }
  .class { color: #94a3b8; font-size: .75rem; margin: .125rem 0 0; }
  hr { margin: 1.5rem 0 0; border: 0; border-top: 1px solid #f1f5f9; }
</style>
</head>
<body>

  <canvas id="rain"></canvas>
  <div id="flash"></div>

  <div class="scene">
    <div class="card" id="card">
      <div class="banner"></div>
      <div class="content">
        <div class="avatar-box">
          <img class="avatar" src="works/profile.jpg" alt="รูปโปรไฟล์" width="112" height="112">
        </div>
        <h1>กรวิชญ์ ขำระหงษ์ (ตัง)</h1>
        <p class="role">นักศึกษา แผนกวิชาเทคโนโลยีสารสนเทศ</p>
        <p class="class">ระดับชั้น ปวช.2/1 | วิทยาลัยอาชีวศึกษาพิษณุโลก</p>
        <hr>
      </div>
    </div>
  </div>

<script>
/* ===== ฝนตก ===== */
const canvas = document.getElementById('rain');
const ctx = canvas.getContext('2d');
let W, H, drops = [], wind = 0, targetWind = 0;

function resize() {
  W = canvas.width = innerWidth;
  H = canvas.height = innerHeight;
  const count = Math.min(450, Math.floor(W * H / 4500));
  drops = Array.from({ length: count }, () => newDrop(true));
}
function newDrop(randomY) {
  const z = Math.random();                      // ความลึก: ไกล(0) - ใกล้(1)
  return {
    x: Math.random() * (W + 200) - 100,
    y: randomY ? Math.random() * H : -20,
    len: 10 + z * 22,
    speed: 9 + z * 16,
    alpha: 0.15 + z * 0.4,
    w: 0.6 + z * 1.0
  };
}
function loop() {
  ctx.clearRect(0, 0, W, H);
  wind += (targetWind - wind) * 0.05;
  ctx.lineCap = 'round';
  for (const d of drops) {
    ctx.strokeStyle = 'rgba(190,215,255,' + d.alpha + ')';
    ctx.lineWidth = d.w;
    ctx.beginPath();
    ctx.moveTo(d.x, d.y);
    ctx.lineTo(d.x + wind * d.len * 0.6, d.y + d.len);
    ctx.stroke();
    d.y += d.speed;
    d.x += wind * d.speed * 0.5;
    if (d.y > H) Object.assign(d, newDrop(false), { x: Math.random() * (W + 200) - 100 });
  }
  requestAnimationFrame(loop);
}
addEventListener('resize', resize);
resize();
if (!matchMedia('(prefers-reduced-motion: reduce)').matches) loop();

/* ===== ฟ้าแลบ (สุ่มเป็นช่วงๆ) ===== */
const flash = document.getElementById('flash');
function lightning() {
  flash.style.opacity = 0.35;
  setTimeout(() => flash.style.opacity = 0, 90);
  setTimeout(() => { flash.style.opacity = 0.2; setTimeout(() => flash.style.opacity = 0, 80); }, 220);
  setTimeout(lightning, 6000 + Math.random() * 9000);
}
setTimeout(lightning, 4000);

/* ===== การ์ดเอียง + เงาขยับตามเมาส์/นิ้ว ===== */
const card = document.getElementById('card');
function move(x, y) {
  const nx = (x / innerWidth - 0.5) * 2;        // -1 ถึง 1
  const ny = (y / innerHeight - 0.5) * 2;
  card.style.setProperty('--ry', (nx * 8) + 'deg');
  card.style.setProperty('--rx', (-ny * 8) + 'deg');
  card.style.setProperty('--sx', (-nx * 30) + 'px');   // เงาไปทางตรงข้ามกับเมาส์
  card.style.setProperty('--sy', (25 - ny * 20) + 'px');
  targetWind = nx * 2.5;                         // ฝนเอียงตามเมาส์
}
addEventListener('mousemove', e => move(e.clientX, e.clientY));
addEventListener('touchmove', e => move(e.touches[0].clientX, e.touches[0].clientY), { passive: true });
addEventListener('mouseleave', () => { move(innerWidth / 2, innerHeight / 2); targetWind = 0; });
</script>
</body>
</html>
