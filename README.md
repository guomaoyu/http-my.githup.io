<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Merry Christmas · 发光圣诞树</title>
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24'%3E%3Cpath fill='%23fff3b0' d='M12 1l2.4 7.6L22 11l-7.6 2.4L12 21l-2.4-7.6L2 11l7.6-2.4z'/%3E%3C/svg%3E">
<link rel="preconnect" href="https://miaoda.feishu.cn" crossorigin>
<link href="https://miaoda.feishu.cn/fonts/css2?family=Great+Vibes&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#eef3ff;
    --muted:#9db4e0;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html,body{height:100%;overflow:hidden;background:#05081a}
  body{
    font-family:"Great Vibes", "Brush Script MT", cursive;
    color:var(--ink);
  }
  #scene{
    position:fixed;inset:0;
    width:100%;height:100%;
    display:block;
  }
  .caption{
    position:fixed;
    left:0;right:0;
    bottom:6vh;
    text-align:center;
    pointer-events:none;
    z-index:2;
  }
  .caption h1{
    font-weight:400;
    font-size:clamp(2.4rem, 7vw, 4.2rem);
    letter-spacing:.04em;
    color:#f7faff;
    text-shadow:0 0 18px rgba(150,190,255,.55), 0 0 42px rgba(120,160,255,.3);
  }
  .caption p{
    margin-top:.4rem;
    font-family:system-ui,-apple-system,"Segoe UI",sans-serif;
    font-size:clamp(.7rem,1.8vw,.9rem);
    letter-spacing:.35em;
    text-transform:uppercase;
    color:var(--muted);
    opacity:.8;
  }
  @media (prefers-reduced-motion: reduce){
    .caption h1{text-shadow:0 0 10px rgba(150,190,255,.4)}
  }
</style>
</head>
<body>
<canvas id="scene" aria-label="夜空中极光下的发光圣诞树，水面倒映灯光"></canvas>
<div class="caption">
  <h1>Merry Christmas</h1>
  <p>Warmest wishes for the season</p>
</div>

<script>
(() => {
  const canvas = document.getElementById('scene');
  const ctx = canvas.getContext('2d');
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  const GROW_TIME = 4.5;                       // 圣诞树从下往上生长时长（秒）

  let W = 0, H = 0, DPR = 1;
  let stars = [], dust = [], baubles = [];

  // 场景几何（按比例计算，resize 时重建）
  let geo = {};

  function rand(a, b){ return a + Math.random() * (b - a); }

  function build(){
    DPR = Math.min(window.devicePixelRatio || 1, 2);
    W = window.innerWidth;
    H = window.innerHeight;
    canvas.width = Math.round(W * DPR);
    canvas.height = Math.round(H * DPR);
    ctx.setTransform(DPR, 0, 0, DPR, 0, 0);

    // 树几何
    geo.waterY = H * 0.74;
    geo.baseY  = H * 0.72;
    geo.topY   = H * 0.20;
    geo.treeH  = geo.baseY - geo.topY;
    geo.cx     = W / 2;
    geo.R      = Math.min(W * 0.30, 190, geo.treeH * 0.62);

    // 背景星星
    stars = [];
    const starCount = Math.round((W * H) / 5200);
    for (let i = 0; i < starCount; i++){
      stars.push({
        x: Math.random() * W,
        y: Math.random() * geo.waterY,
        r: rand(.4, 1.6),
        phase: Math.random() * Math.PI * 2,
        speed: rand(.6, 1.8)
      });
    }

    // 树体星尘（锥形内随机）
    dust = [];
    const dustCount = 260;
    for (let i = 0; i < dustCount; i++){
      const h = Math.random();                       // 0 底 → 1 顶
      const y = geo.baseY - h * geo.treeH;
      const maxR = geo.R * (1 - h);
      const x = geo.cx + rand(-maxR, maxR);
      dust.push({
        x, y,
        h,
        r: rand(.5, 1.5),
        phase: Math.random() * Math.PI * 2,
        speed: rand(1.2, 3.2)
      });
    }

    // 彩色装饰球
    baubles = [];
    const baubleColors = [
      ['#e63946', '#ff8a95'],   // 红
      ['#e9b949', '#ffe6a3'],   // 金
      ['#b5651d', '#e8a468'],   // 铜棕
      ['#f4a261', '#ffd0a1']    // 橙金
    ];
    const bCount = 20;
    for (let i = 0; i < bCount; i++){
      const h = rand(.12, .9);
      const y = geo.baseY - h * geo.treeH;
      const maxR = geo.R * (1 - h) * .8;
      const x = geo.cx + rand(-maxR, maxR);
      const c = baubleColors[Math.floor(Math.random() * baubleColors.length)];
      baubles.push({
        x, y, h,
        r: rand(3.5, 5.5),
        color: c[0], glow: c[1],
        phase: Math.random() * Math.PI * 2
      });
    }
  }

  // ---------- 绘制 ----------

  function drawBackground(t){
    const g = ctx.createLinearGradient(0, 0, 0, H);
    g.addColorStop(0, '#0a1030');
    g.addColorStop(.55, '#070c22');
    g.addColorStop(1, '#040614');
    ctx.fillStyle = g;
    ctx.fillRect(0, 0, W, H);

    // 星星
    for (const s of stars){
      const tw = reduceMotion ? .7 : .55 + .45 * Math.sin(t * s.speed + s.phase);
      ctx.globalAlpha = tw * .9;
      ctx.fillStyle = '#dbe7ff';
      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;
  }

  function drawAurora(t){
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    const bands = [
      { color: 'rgba(57,217,138,', y: H * .16, amp: 26, w: 70, sp: .5, off: 0 },
      { color: 'rgba(62,198,198,', y: H * .21, amp: 20, w: 55, sp: .35, off: 2 },
      { color: 'rgba(155,93,229,', y: H * .18, amp: 30, w: 64, sp: .42, off: 4 }
    ];
    for (const b of bands){
      ctx.beginPath();
      const steps = 60;
      for (let i = 0; i <= steps; i++){
        const x = (i / steps) * W;
        const wave = Math.sin(i * .18 + t * b.sp + b.off) * b.amp
                   + Math.sin(i * .07 - t * b.sp * .6) * b.amp * .5;
        const y = b.y + wave;
        i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
      }
      ctx.strokeStyle = b.color + '.28)';
      ctx.lineWidth = b.w;
      ctx.lineCap = 'round';
      ctx.filter = 'blur(18px)';
      ctx.stroke();

      // 亮芯
      ctx.beginPath();
      for (let i = 0; i <= steps; i++){
        const x = (i / steps) * W;
        const wave = Math.sin(i * .18 + t * b.sp + b.off) * b.amp
                   + Math.sin(i * .07 - t * b.sp * .6) * b.amp * .5;
        const y = b.y + wave;
        i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
      }
      ctx.strokeStyle = b.color + '.18)';
      ctx.lineWidth = b.w * .35;
      ctx.filter = 'blur(6px)';
      ctx.stroke();
    }
    ctx.restore();
    ctx.filter = 'none';
  }

  function drawMountains(){
    ctx.fillStyle = '#0b1430';
    ctx.beginPath();
    ctx.moveTo(0, geo.waterY);
    const peaks = [
      [W * .10, geo.waterY - H * .05],
      [W * .22, geo.waterY - H * .02],
      [W * .36, geo.waterY - H * .045],
      [W * .62, geo.waterY - H * .03],
      [W * .78, geo.waterY - H * .055],
      [W * .92, geo.waterY - H * .025]
    ];
    peaks.forEach(([x, y]) => ctx.lineTo(x, y));
    ctx.lineTo(W, geo.waterY);
    ctx.closePath();
    ctx.fill();
  }

  // 螺旋灯带：从下往上生长，长出来的部分固定不动；长完后缓慢旋转
  function drawGarland(t, grow){
    const turns = 9;                            // 总圈数
    const perTurn = 64;                         // 每圈采样点
    const N = turns * perTurn;
    const pts = [];
    // 生长期间线不转；生长完成后再缓慢打转
    const spin = (reduceMotion || grow < 1) ? 0 : (t - GROW_TIME) * 0.3;

    for (let i = 0; i <= N; i++){
      const h = i / N;                          // 0 底 → 1 顶
      const ang = h * turns * Math.PI * 2 + spin;
      const r = geo.R * (1 - h * .96);
      const x = geo.cx + Math.cos(ang) * r;
      const y = geo.baseY - h * geo.treeH + Math.sin(ang) * r * .16;
      pts.push([x, y]);
    }

    const cut = Math.min(N, Math.round(grow * N));
    const breathe = reduceMotion ? 1 : .82 + .18 * Math.sin(t * 1.6);

    ctx.save();
    ctx.globalCompositeOperation = 'lighter';

    // 光晕粗线
    ctx.beginPath();
    for (let i = 0; i <= cut; i++){
      const [x, y] = pts[i];
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    }
    ctx.strokeStyle = `rgba(180,210,255,${.16 * breathe})`;
    ctx.lineWidth = 7;
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';
    ctx.filter = 'blur(8px)';
    ctx.stroke();

    // 亮白主线
    ctx.beginPath();
    for (let i = 0; i <= cut; i++){
      const [x, y] = pts[i];
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    }
    ctx.strokeStyle = `rgba(245,250,255,${.88 * breathe})`;
    ctx.lineWidth = 1.6;
    ctx.filter = 'none';
    ctx.stroke();

    // 沿螺旋线撒小亮点（随线一起生长）
    const step = Math.max(1, Math.round(perTurn / 6));
    for (let i = 0; i <= cut; i += step){
      const p = pts[i];
      if (!p) continue;
      const [x, y] = p;
      ctx.fillStyle = 'rgba(255,255,255,.9)';
      ctx.beginPath();
      ctx.arc(x, y, 1.4, 0, Math.PI * 2);
      ctx.fill();
    }

    ctx.restore();
    ctx.filter = 'none';
  }

  function drawDust(t, grow){
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    for (const p of dust){
      if (p.h > grow) continue;
      const tw = reduceMotion ? .6 : .4 + .6 * Math.abs(Math.sin(t * p.speed + p.phase));
      ctx.globalAlpha = tw;
      ctx.fillStyle = '#e8f1ff';
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.restore();
    ctx.globalAlpha = 1;
  }

  function drawBaubles(t, grow){
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    for (const b of baubles){
      if (b.h > grow) continue;
      const pulse = reduceMotion ? 1 : .85 + .15 * Math.sin(t * 2 + b.phase);
      // 光晕
      const g = ctx.createRadialGradient(b.x, b.y, 0, b.x, b.y, b.r * 2.6);
      g.addColorStop(0, b.glow);
      g.addColorStop(1, 'rgba(0,0,0,0)');
      ctx.globalAlpha = pulse * .55;
      ctx.fillStyle = g;
      ctx.beginPath();
      ctx.arc(b.x, b.y, b.r * 2.6, 0, Math.PI * 2);
      ctx.fill();
      // 球体
      ctx.globalAlpha = pulse;
      ctx.fillStyle = b.color;
      ctx.beginPath();
      ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2);
      ctx.fill();
      // 高光
      ctx.fillStyle = 'rgba(255,255,255,.8)';
      ctx.beginPath();
      ctx.arc(b.x - b.r * .3, b.y - b.r * .3, b.r * .28, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.restore();
    ctx.globalAlpha = 1;
  }

  function drawStar(t, grow){
    // 树长完后星星才在最顶上出现
    if (grow < 0.97) return;
    const appear = Math.min((grow - 0.97) / 0.03, 1);
    const ease = 1 - Math.pow(1 - appear, 3);    // 缓出弹入
    const scale = 0.3 + 0.7 * ease;

    const sx = geo.cx;
    const sy = geo.topY - geo.treeH * .02;
    const pulse = reduceMotion ? 1 : .85 + .15 * Math.sin(t * 3);

    ctx.save();
    ctx.globalCompositeOperation = 'lighter';
    ctx.globalAlpha = appear;

    // 大光晕
    const g = ctx.createRadialGradient(sx, sy, 0, sx, sy, 55 * pulse * scale);
    g.addColorStop(0, 'rgba(255,255,255,.85)');
    g.addColorStop(.35, 'rgba(200,225,255,.3)');
    g.addColorStop(1, 'rgba(0,0,0,0)');
    ctx.fillStyle = g;
    ctx.beginPath();
    ctx.arc(sx, sy, 55 * pulse * scale, 0, Math.PI * 2);
    ctx.fill();

    // 放射光线
    ctx.strokeStyle = 'rgba(255,255,255,.5)';
    ctx.lineWidth = 1;
    for (let i = 0; i < 8; i++){
      const ang = (i / 8) * Math.PI * 2;
      ctx.beginPath();
      ctx.moveTo(sx, sy);
      ctx.lineTo(sx + Math.cos(ang) * 34 * pulse * scale, sy + Math.sin(ang) * 34 * pulse * scale);
      ctx.stroke();
    }

    // 五角星本体
    ctx.beginPath();
    const outer = 14 * scale, inner = 5.5 * scale;
    for (let i = 0; i < 10; i++){
      const r = i % 2 === 0 ? outer : inner;
      const ang = (i / 10) * Math.PI * 2 - Math.PI / 2;
      const x = sx + Math.cos(ang) * r;
      const y = sy + Math.sin(ang) * r;
      i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
    }
    ctx.closePath();
    ctx.fillStyle = '#ffffff';
    ctx.shadowColor = 'rgba(255,255,255,.9)';
    ctx.shadowBlur = 14;
    ctx.fill();

    ctx.restore();
  }

  function drawReflection(t, grow){
    ctx.save();
    ctx.globalCompositeOperation = 'lighter';

    // 树体光点镜像倒影（只倒映已长出的部分）
    for (const p of dust){
      if (p.h > grow) continue;
      const ry = geo.waterY + (geo.waterY - p.y) * .45;
      if (ry > H) continue;
      const tw = (reduceMotion ? .25 : .18 + .18 * Math.abs(Math.sin(t * p.speed + p.phase))) * grow;
      ctx.globalAlpha = tw;
      ctx.fillStyle = '#9fc4ff';
      ctx.beginPath();
      ctx.arc(p.x, ry, p.r * .8, 0, Math.PI * 2);
      ctx.fill();
    }

    ctx.restore();
    ctx.globalAlpha = 1;
  }

  function frame(t){
    const grow = reduceMotion ? 1 : Math.min(t / GROW_TIME, 1);
    drawBackground(t);
    drawAurora(t);
    drawMountains();
    drawReflection(t, grow);
    drawGarland(t, grow);
    drawDust(t, grow);
    drawBaubles(t, grow);
    drawStar(t, grow);
  }

  function resize(){ build(); if (reduceMotion) frame(0); }

  window.addEventListener('resize', resize);
  build();

  if (reduceMotion){
    frame(0);
  } else {
    let start = performance.now();
    function loop(now){
      const t = (now - start) / 1000;
      frame(t);
      requestAnimationFrame(loop);
    }
    requestAnimationFrame(loop);
  }
})();
</script>
</body>
</html>
