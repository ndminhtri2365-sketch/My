<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Chúc mừng 20/10 — Dành cho cô</title>

<!-- Dancing Script từ Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&display=swap" rel="stylesheet">

<style>
  :root{
    --bg:#FFF4C6;        /* nền vàng hoa cúc */
    --text:#4a2f14;      /* nâu ấm cho chữ */
    --accent:#f0c753;    /* tone hoa cúc */
  }
  html,body{height:100%;margin:0;padding:0}
  body{
    background: var(--bg);
    font-family: "Dancing Script", "Segoe UI", serif;
    display:flex;
    align-items:center;
    justify-content:center;
    overflow:hidden;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
  }

  /* subtle repeating flower pattern using inline SVG as data URL */
  body::before{
    content:"";
    position:fixed;inset:0;
    background-image:
      radial-gradient(circle at 10% 20%, rgba(255,255,255,0.06), transparent 6%),
      radial-gradient(circle at 80% 80%, rgba(255,255,255,0.04), transparent 10%),
      url("data:image/svg+xml;utf8,\
        <svg xmlns='http://www.w3.org/2000/svg' width='80' height='80' viewBox='0 0 80 80'>\
        <g fill='none' fill-rule='evenodd'>\
         <circle cx='40' cy='40' r='12' fill='%23FFF7D6'/>\
         <g fill='%23F0C753' transform='translate(40,40)'>\
          <path d='M0 -26 C6 -18 14 -18 18 -10 C10 -8 8 2 0 6 C-8 2 -10 -8 -18 -10 C-14 -18 -6 -18 0 -26'/>\
         </g>\
        </g></svg>");
    background-repeat:repeat;
    opacity:0.35;
    pointer-events:none;
    z-index:0;
  }

  /* main card centered */
  .card {
    position:relative;
    z-index:2;
    width:92%;
    max-width:980px;
    padding:48px 34px;
    border-radius:18px;
    background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,250,235,0.85));
    box-shadow: 0 18px 50px rgba(70,40,10,0.12);
    text-align:center;
    min-height:260px;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
  }

  .title {
    font-size:18px;
    color:#8b5a2b;
    margin:0 0 8px 0;
    font-weight:700;
    letter-spacing:0.6px;
  }

  .display {
    position:relative;
    width:100%;
    max-width:860px;
    min-height:160px;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:12px 18px;
  }

  /* the text area */
  .msg {
    font-size:46px;            /* big, but responsive below */
    line-height:1.15;
    color:var(--text);
    max-width:900px;
    margin:0;
    opacity:0;
    transition: opacity 450ms ease;
    word-wrap:break-word;
    text-align:center;
    padding:6px 12px;
  }

  /* smaller screens */
  @media (max-width:700px){
    .msg { font-size:28px; padding:6px 10px; }
    .card { padding:28px 16px; }
  }

  /* visible / fade-out states */
  .visible { opacity:1; }
  .hidden { opacity:0; }

  /* blinking cursor */
  .cursor {
    display:inline-block;
    width:6px;
    height:1.08em;
    background:var(--text);
    margin-left:6px;
    vertical-align:middle;
    animation: blink 1s steps(2,start) infinite;
    border-radius:3px;
    opacity:0.95;
  }
  @keyframes blink { 50% { opacity:0 } }

  /* gentle footer note */
  .note { margin-top:14px;color:#7e5e3b;font-size:13px; }

  /* falling flowers (emoji) */
  .petal {
    position:fixed;
    top:-6vh;
    pointer-events:none;
    user-select:none;
    z-index:1;
    will-change: transform, opacity;
  }
</style>
</head>
<body>

  <div class="card" role="main" aria-live="polite" aria-atomic="true">
    <div class="title">Kính gửi cô — Nhân ngày 20/10</div>

    <div class="display" aria-hidden="false">
      <p id="msg" class="msg" aria-live="polite" aria-atomic="true"></p>
      <span id="cursor" class="cursor" aria-hidden="true"></span>
    </div>

    <div class="note">Mỗi câu gõ trong 7 giây → biến mất → nghỉ 2 giây → câu tiếp theo (vòng lặp)</div>
  </div>

<script>
/* ======= CÁC CÂU HIỂN THỊ (4 câu theo yêu cầu) ======= */
const messages = [
  "Nhân ngày 20/10, em xin chúc cô luôn mạnh khỏe, bình an và ngập tràn niềm vui trong cuộc sống.",
  "Cảm ơn cô vì sự tận tâm và tình yêu thương cô đã dành cho chúng em – không chỉ là kiến thức mà còn là cách sống, cách trưởng thành.",
  "Chúc cô luôn xinh đẹp, hạnh phúc và thành công trên con đường mình đã chọn. Em rất biết ơn vì được là học trò của cô.",
  "Chúc cô một ngày 20/10 thật rực rỡ và ngọt ngào! 🌷"
];

/* THAM SỐ (không cần đổi) */
const totalVisibleMs = 7000;   // tổng khoảng thời gian từ bắt đầu show -> bắt đầu fade out
const pauseMs = 2000;          // nghỉ giữa các câu (khoảng trống)
const typingSpeed = 28;        // ms / ký tự (typewriter speed)
const fadeOutMs = 480;         // thời gian fade-out (CSS transition sẽ match ~450ms)

/* DOM */
const el = document.getElementById('msg');
const cursor = document.getElementById('cursor');

/* helper */
function wait(ms){ return new Promise(res => setTimeout(res, ms)); }

/* Show one message with typewriter and ensure total time ~ totalVisibleMs */
async function showMessage(msg){
  // reset
  el.classList.remove('visible');
  el.classList.remove('hidden');
  el.textContent = "";
  cursor.style.visibility = "visible";

  // tiny delay to ensure CSS apply
  await wait(60);

  // make visible (opacity transition)
  el.classList.add('visible');

  // start typing
  const start = performance.now();
  for(let i=0;i<msg.length;i++){
    el.textContent = msg.substring(0, i+1);
    // small micro-yield to allow render
    await wait(typingSpeed);
  }
  const typingDuration = performance.now() - start;

  // compute remaining visible time so total from start of showMessage ~= totalVisibleMs
  const remaining = Math.max(0, totalVisibleMs - typingDuration);

  // wait remaining visible time (the text stays on)
  await wait(remaining);

  // begin fade out
  el.classList.remove('visible');
  el.classList.add('hidden');
  // hide cursor while fading
  cursor.style.visibility = "hidden";

  // wait fade out to finish
  await wait(fadeOutMs + 30);

  // clear content
  el.textContent = "";
}

/* main loop: infinite */
(async function loopForever(){
  let idx = 0;
  while(true){
    await showMessage(messages[idx]);
    // pause between messages
    await wait(pauseMs);
    idx = (idx + 1) % messages.length; // infinite loop
  }
})();

/* ======= Flower / petal generator (emoji-based) ======= */
function spawnPetal(){
  const p = document.createElement('div');
  p.className = 'petal';
  // choose emoji petal list focusing on cúc/hoa
  const petals = ['🌼','🌸','🌷','🌻','🌺'];
  p.textContent = petals[Math.floor(Math.random()*petals.length)];

  // size & start left
  const size = 18 + Math.random()*36; // px
  p.style.fontSize = size + 'px';
  const left = Math.random()*100; // vw
  p.style.left = left + 'vw';

  // duration & rotation
  const duration = 4800 + Math.random()*5200; // ms
  const rotateStart = Math.random()*360;
  const rotateDir = Math.random() > 0.5 ? 1 : -1;
  const drift = (Math.random()*80 - 40); // px horizontal drift

  document.body.appendChild(p);

  const start = performance.now();
  function frame(now){
    const t = (now - start) / duration;
    if(t >= 1){
      p.remove();
      return;
    }
    // ease-in-out movement
    const ease = 0.5 - Math.cos(Math.PI * t) / 2;
    const y = ease * (window.innerHeight + 160); // total drop
    const x = drift * ease; // horizontal drift
    const rot = rotateStart + rotateDir * (t*360);
    p.style.transform = `translate(${x}px, ${y}px) rotate(${rot}deg)`;
    p.style.opacity = `${1 - Math.min(0.7, ease)}`; // slight fade near bottom
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
}

/* spawn petals gently */
const petalTimer = setInterval(spawnPetal, 420);

/* ensure responsiveness on resize */
addEventListener('resize', ()=>{ /* no-op for now */ });

</script>
</body>
</html>
