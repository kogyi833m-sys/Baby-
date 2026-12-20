<!doctype html>
<html lang="my">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#f8d9f2">
<title>Our Little Universe — Koko & Khlay</title>
<style>
*{box-sizing:border-box}
:root{
  --pink:#f26caf;
  --hot:#e95ba9;
  --purple:#7b3b9c;
  --blue:#78baf1;
  --text:#5f466b;
}
body{
  margin:0;
  min-height:100vh;
  font-family:system-ui,"Noto Sans Myanmar",sans-serif;
  color:var(--text);
  background:linear-gradient(165deg,#fbe2f5 0%,#f8e9f6 46%,#d9efff 100%);
  overflow-x:hidden;
  perspective:1100px;
}
body:before,body:after{
  content:"";
  position:fixed;
  width:240px;
  height:240px;
  border-radius:50%;
  filter:blur(65px);
  opacity:.38;
  z-index:-1;
  animation:aurora 9s ease-in-out infinite alternate;
}
body:before{background:#f8a9d7;top:-80px;left:-70px}
body:after{background:#8ecbff;right:-90px;bottom:-80px}
@keyframes aurora{
  from{transform:translate3d(-12px,-8px,0) scale(.92)}
  to{transform:translate3d(24px,18px,0) scale(1.18)}
}
.app{
  width:min(100%,520px);
  min-height:100vh;
  margin:auto;
  padding:22px 20px 34px;
  display:flex;
  flex-direction:column;
  align-items:center;
  position:relative;
  transform-style:preserve-3d;
}
.floaties{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:-1}
.floaties i{
  position:absolute;
  display:block;
  font-style:normal;
  opacity:.55;
  filter:drop-shadow(0 7px 7px #d56bb566);
  animation:float3d 7s ease-in-out infinite;
}
.floaties i:nth-child(1){left:7%;top:16%;font-size:29px;animation-delay:-1s}
.floaties i:nth-child(2){right:8%;top:27%;font-size:34px;animation-delay:-3s}
.floaties i:nth-child(3){left:11%;bottom:18%;font-size:23px;animation-delay:-4s}
.floaties i:nth-child(4){right:12%;bottom:12%;font-size:27px;animation-delay:-2s}
.floaties i:nth-child(5){left:48%;top:7%;font-size:17px;animation-delay:-5s}
@keyframes float3d{
  0%,100%{transform:translate3d(0,0,0) rotateY(-18deg) rotateZ(-8deg)}
  50%{transform:translate3d(8px,-24px,35px) rotateY(22deg) rotateZ(12deg)}
}
.top{width:100%;display:flex;justify-content:space-between;align-items:center;font-weight:800;color:#c34c9b;font-size:14px}
.logo{
  background:linear-gradient(145deg,#fffefee8,#fce4f6c9);
  border:1px solid #fff;
  border-radius:30px;
  padding:9px 15px;
  box-shadow:0 8px 0 #e8b7dc,0 15px 28px #d9a8d855,inset 0 2px 5px #fff;
  transform:translateZ(24px);
}
.progress{width:100%;height:7px;background:#ffffff9c;border-radius:9px;margin:20px 0 8px;overflow:hidden}
.bar{height:100%;width:14%;border-radius:9px;background:linear-gradient(90deg,#ef75b6,#8b77df);transition:width .35s ease}
.stage{
  width:100%;
  flex:1;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  text-align:center;
  padding:8px 0 22px;
}
.stage.enter{animation:appear .35s ease}
@keyframes appear{
  from{opacity:0;transform:translateY(12px) rotateX(4deg)}
  to{opacity:1;transform:none}
}
@media(prefers-reduced-motion:reduce){
  *,*:before,*:after{animation:none!important;transition:none!important;scroll-behavior:auto!important}
}
.art{
  width:min(228px,66vw);
  height:194px;
  background:linear-gradient(145deg,#ffffffdf,#f4dafaad);
  border:1px solid #fff;
  border-radius:30px;
  display:grid;
  place-items:center;
  box-shadow:0 10px 0 #e6c5ec,0 22px 35px #9c6db344,inset 0 3px 10px #fff;
  margin:8px auto 18px;
  overflow:hidden;
  transform:perspective(700px) rotateX(5deg) rotateY(-5deg);
  animation:cardHover 5s ease-in-out infinite;
}
.art svg{width:100%;height:100%;filter:drop-shadow(0 12px 7px #885a9a33);transform:translateZ(30px)}
@keyframes cardHover{
  0%,100%{transform:perspective(700px) rotateX(5deg) rotateY(-5deg) translateY(0)}
  50%{transform:perspective(700px) rotateX(-2deg) rotateY(5deg) translateY(-7px)}
}
h1{font-size:clamp(25px,7vw,34px);line-height:1.55;margin:6px 0 8px;color:#a33f91}
p{font-size:15px;line-height:1.9;margin:4px 0 16px;color:#876d91}
.btn{
  border:0;
  border-radius:28px;
  padding:13px 28px;
  background:linear-gradient(100deg,#f48ac5,var(--hot));
  background-size:180% 180%;
  color:#fff;
  font:800 15.5px inherit;
  min-width:148px;
  cursor:pointer;
  box-shadow:0 7px 0 #d95a9e,0 14px 24px #e97bb65c,inset 0 2px 5px #ffffff88;
  animation:buttonGlow 4s ease infinite;
  transition:transform .2s,filter .2s;
}
.btn:hover{filter:saturate(1.15) brightness(1.04);transform:translateY(-3px)}
.btn:active,.choice:active{transform:scale(.98)}
@keyframes buttonGlow{
  0%,100%{background-position:0% 50%}
  50%{background-position:100% 50%}
}
.hold-wrap{
  display:flex;
  flex-direction:column;
  align-items:center;
  gap:10px;
  margin-top:4px;
}
.hold-btn{
  width:86px;
  height:86px;
  border-radius:50%;
  border:2px solid #fff;
  background:radial-gradient(circle at 30% 30%,#ff9ed2,#e95ba9);
  color:#fff;
  font-size:34px;
  cursor:pointer;
  box-shadow:0 10px 0 #d8579d,0 18px 30px #e97bb666;
  user-select:none;
  touch-action:none;
  transition:transform .18s ease;
}
.hold-btn:active{transform:scale(1.08)}
.hold-meter{
  width:180px;
  height:8px;
  border-radius:999px;
  background:#ffffffb8;
  overflow:hidden;
}
.hold-fill{
  height:100%;
  width:0%;
  background:linear-gradient(90deg,#ff66b3,#8b77df);
  transition:width .06s linear;
}
.choices{width:100%;display:grid;gap:11px;margin:10px 0 18px}
.choice{
  width:100%;
  border:1px solid #fff;
  border-radius:19px;
  background:linear-gradient(145deg,#ffffffdf,#f9e8f8c9);
  box-shadow:0 6px 0 #ead4ee,0 12px 20px #a68db52b,inset 0 2px 4px #fff;
  padding:13px 15px;
  display:flex;
  align-items:center;
  gap:13px;
  text-align:left;
  color:#67506f;
  font:inherit;
  cursor:pointer;
  transition:transform .22s,box-shadow .22s,outline-color .2s;
}
.choice .emoji{
  width:48px;
  height:48px;
  display:grid;
  place-items:center;
  border-radius:14px;
  background:#f8e4f5;
  font-size:25px;
  flex-shrink:0;
}
.choice strong{display:block;font-size:15px}
.choice small{display:block;color:#a38ca8;font-size:12px;margin-top:3px}
.choice:hover{transform:translateY(-4px) rotateX(3deg);box-shadow:0 9px 0 #e8c8eb,0 17px 24px #a68db544}
.choice.selected{outline:2px solid #e96eb4;background:#fff2fa;transform:translateY(-3px) scale(1.015)}
.elementrow{display:flex;gap:12px;justify-content:center;margin:16px 0}
.element{
  width:124px;
  height:134px;
  border-radius:18px;
  background:linear-gradient(145deg,#8b389e,#5e267e);
  color:#fff;
  text-align:left;
  padding:12px;
  box-shadow:0 10px 20px #723d8740;
  cursor:pointer;
  transition:transform .3s ease,box-shadow .3s ease;
}
.element:hover{transform:translateY(-5px) rotateY(10deg)}
.element.flipped{background:linear-gradient(145deg,#f26caf,#8b77df);transform:rotateY(180deg)}
.element.flipped .inner{transform:rotateY(180deg)}
.inner{display:flex;flex-direction:column;height:100%;justify-content:space-between}
.element b{display:block;font-size:32px;line-height:1.05}
.element strong{display:block;font-size:15px}
.element small{font-size:11px;opacity:.88}
.love-box{
  width:100%;
  background:#ffffffc7;
  border:1px solid #fff;
  border-radius:20px;
  padding:12px 16px;
  margin:4px 0 14px;
}
.love-top{display:flex;justify-content:space-between;font-size:13px;font-weight:800;color:#b84592;margin-bottom:6px}
.love-bar{height:9px;border-radius:999px;background:#f4d8ee;overflow:hidden}
.love-fill{height:100%;width:92%;background:linear-gradient(90deg,#f26caf,#8b77df);transition:width .35s ease}
.letter{
  width:100%;
  background:#ffffffcf;
  border:1px solid #fff;
  border-radius:22px;
  padding:16px 18px;
  margin:6px 0 14px;
  text-align:left;
  box-shadow:0 12px 24px #a68db529;
}
.letter p{margin:0;color:#6c4e79;font-size:14.5px;line-height:1.95}
.summary{
  width:100%;
  background:#ffffffb8;
  border:1px solid #fff;
  border-radius:20px;
  padding:12px 16px;
  margin:4px 0 16px;
  font-size:13.5px;
  color:#795886;
}
.finalheart{font-size:42px;letter-spacing:14px;margin:10px 0 4px}
.actions{display:flex;flex-wrap:wrap;gap:10px;justify-content:center}
.footer{font-size:11px;color:#a78eae;margin-top:auto;padding-top:12px}
.back{background:none;border:0;color:#9b77a6;font:inherit;margin-top:13px;cursor:pointer}
.status{min-height:20px;font-size:13px;color:#b84592;font-weight:700;margin-top:10px}
.burst{
  position:fixed;
  top:-24px;
  pointer-events:none;
  z-index:20;
  animation:fall 2.6s linear forwards;
}
@keyframes fall{
  to{transform:translateY(108vh) rotate(320deg);opacity:0}
}
</style>
</head>
<body>
<div class="floaties" aria-hidden="true"><i>💗</i><i>💖</i><i>✨</i><i>💕</i><i>✦</i></div>
<main class="app">
  <div class="top">
    <span class="logo">💗 Our Little Universe</span>
    <span id="stepLabel">01 / 07</span>
  </div>
  <div class="progress"><div class="bar" id="bar"></div></div>
  <section class="stage" id="stage" aria-live="polite"></section>
  <div class="footer">Made with love · Koko & Khlay 💞</div>
</main>
<script>
const stage = document.getElementById('stage');
const bar = document.getElementById('bar');
const stepLabel = document.getElementById('stepLabel');
const TOTAL = 7;
let step = 0;
const answers = {};
let holdTimer = null;
let holdProgress = 0;

const character = `<svg viewBox="0 0 220 190" xmlns="http://www.w3.org/2000/svg"><ellipse cx="110" cy="169" rx="65" ry="10" fill="#d8b8e7" opacity=".5"/><path d="M61 125Q70 85 110 88Q150 85 159 125L164 159H56Z" fill="#fff"/><path d="M75 115Q110 98 145 115L151 157H69Z" fill="#6daee9"/><circle cx="110" cy="72" r="43" fill="#f5c9bc"/><path d="M67 69Q62 22 109 23Q158 23 153 73L140 54Q113 65 81 53Z" fill="#34334b"/><path d="M82 76q7 10 14 0M124 76q7 10 14 0" fill="none" stroke="#4c3b56" stroke-width="4" stroke-linecap="round"/><path d="M101 91q9 8 18 0" fill="none" stroke="#d66b8c" stroke-width="3" stroke-linecap="round"/><circle cx="85" cy="88" r="7" fill="#ef8ca9" opacity=".6"/><circle cx="135" cy="88" r="7" fill="#ef8ca9" opacity=".6"/><path d="M89 129q21 22 42 0" fill="none" stroke="#f2c9bc" stroke-width="13" stroke-linecap="round"/><path d="M89 130q21 22 42 0" fill="none" stroke="#ef6aa9" stroke-width="8" stroke-linecap="round"/><path d="M72 40q38-27 76 0" fill="none" stroke="#fff" stroke-width="5" opacity=".8"/></svg>`;
const cool = `<svg viewBox="0 0 220 190" xmlns="http://www.w3.org/2000/svg"><ellipse cx="110" cy="169" rx="65" ry="10" fill="#d8b8e7" opacity=".5"/><path d="M55 145Q65 100 110 100Q155 100 165 145L160 166H60Z" fill="#25283e"/><circle cx="110" cy="77" r="44" fill="#e9bda9"/><path d="M67 69Q64 25 109 25Q155 25 153 69L140 56Q108 65 78 54Z" fill="#27283a"/><rect x="71" y="66" width="37" height="22" rx="9" fill="#26263a"/><rect x="112" y="66" width="37" height="22" rx="9" fill="#26263a"/><path d="M108 76h5" stroke="#26263a" stroke-width="5"/><path d="M99 100q12 8 24-1" fill="none" stroke="#a94f6c" stroke-width="3" stroke-linecap="round"/><path d="M68 47Q105 2 153 46" fill="none" stroke="#56b5ee" stroke-width="17" stroke-linecap="round"/><path d="M54 50Q110 28 166 50" fill="none" stroke="#328bc9" stroke-width="8" stroke-linecap="round"/></svg>`;

const SWEET_OPTIONS = [
  ['📘', 'Advantame', 'ချိုမြိန်တဲ့ အမှတ်တရလေး', 'adv'],
  ['🍯', 'Honey', 'နူးညံ့ချိုမြတဲ့ ခံစားချက်', 'honey'],
  ['🌾', 'Sugar Cane', 'သဘာဝဆန်တဲ့ ချစ်ခြင်း', 'sugar']
];

function button(label, fn) {
  return `<button class="btn" type="button" onclick="${fn}">${label}</button>`;
}

function next() {
  step = Math.min(step + 1, TOTAL - 1);
  render();
}

function back() {
  step = Math.max(0, step - 1);
  render();
}

function startHold() {
  clearInterval(holdTimer);
  holdTimer = setInterval(() => {
    holdProgress = Math.min(100, holdProgress + 6);
    const fill = document.getElementById('holdFill');
    if (fill) fill.style.width = holdProgress + '%';
    if (holdProgress >= 100) {
      clearInterval(holdTimer);
      holdProgress = 0;
      spawnHearts(14);
      next();
    }
  }, 30);
}

function stopHold() {
  clearInterval(holdTimer);
  if (holdProgress < 100) {
    holdProgress = 0;
    const fill = document.getElementById('holdFill');
    if (fill) fill.style.width = '0%';
  }
}

function chooseSweet(val) {
  answers[1] = val;
  document.querySelectorAll('.choice').forEach(el => {
    const active = el.dataset.v === val;
    el.classList.toggle('selected', active);
    el.setAttribute('aria-pressed', String(active));
  });
}

function chooseReason(label) {
  answers[3] = label;
  next();
}

function flipCard(el, sym, note) {
  el.classList.toggle('flipped');
  const inner = el.querySelector('.inner');
  if (el.classList.contains('flipped')) {
    inner.innerHTML = `<small>${sym} Unlocked</small><b>💗</b><strong>${note}</strong><small>Tap again</small>`;
  } else if (sym === 'Cu') {
    inner.innerHTML = `<small>29</small><b>Cu</b><strong>Copper</strong><small>63.546</small>`;
  } else {
    inner.innerHTML = `<small>52</small><b>Te</b><strong>Tellurium</strong><small>127.60</small>`;
  }
  const loveFill = document.getElementById('loveFill');
  const loveVal = document.getElementById('loveVal');
  if (loveFill && loveVal) {
    loveFill.style.width = '100%';
    loveVal.textContent = '100% ∞';
  }
  spawnHearts(8);
}

function spawnHearts(count = 16) {
  const icons = ['💗', '💖', '✨', '🤍', '💙'];
  for (let i = 0; i < count; i++) {
    const el = document.createElement('div');
    el.className = 'burst';
    el.textContent = icons[i % icons.length];
    el.style.left = Math.random() * 100 + 'vw';
    el.style.fontSize = (16 + Math.random() * 14) + 'px';
    el.style.animationDelay = (Math.random() * 0.5) + 's';
    document.body.appendChild(el);
    setTimeout(() => el.remove(), 3200);
  }
}

function typeLetter(text) {
  const target = document.getElementById('letterText');
  if (!target) return;
  let i = 0;
  target.textContent = '';
  const timer = setInterval(() => {
    target.textContent += text[i];
    i++;
    if (i >= text.length) clearInterval(timer);
  }, 34);
}

async function copyNote() {
  const sweet = answers[1] || 'Honey';
  const reason = answers[3] || 'Because you are special';
  const text = `Cu + Te = Cute 💕 | ကိုကိုရွေးတာ: ${sweet} · ${reason} — Koko & Khlay`;
  const status = document.getElementById('copyStatus');
  try {
    await navigator.clipboard.writeText(text);
    status.textContent = 'Copy ယူပြီးပါပြီ — ခလေးဆီ ပို့လိုက်လို့ရပြီ ✨';
  } catch {
    status.textContent = text;
  }
  spawnHearts(14);
}

function render() {
  stepLabel.textContent = String(step + 1).padStart(2, '0') + ' / 0' + TOTAL;
  bar.style.width = ((step + 1) / TOTAL * 100) + '%';
  let content = '';

  if (step === 0) {
    content = `
      <div class="art">${character}</div>
      <h1>ဟေး… ကိုကိုရေ 💗</h1>
      <p>နှလုံးပုံလေးကို ခဏဖိထားပြီး ကိုကိုနဲ့ ခလေးတို့ရဲ့<br>အမှတ်တရကမ္ဘာလေးထဲ ဝင်ကြည့်ပါဦး။</p>
      <div class="hold-wrap">
        <button class="hold-btn" type="button" onpointerdown="startHold()" onpointerup="stopHold()" onpointerleave="stopHold()" onclick="spawnHearts(6);next()" aria-label="နှလုံးပုံကို ဖိထားပါ">💗</button>
        <div class="hold-meter"><div class="hold-fill" id="holdFill"></div></div>
        <small style="color:#9a77a8">Hold or Tap to enter</small>
      </div>`;
  } else if (step === 1) {
    const items = SWEET_OPTIONS.map(([emoji, title, sub, v]) => {
      const sel = answers[1] === v ? ' selected' : '';
      const pressed = answers[1] === v ? 'true' : 'false';
      return `<button class="choice${sel}" type="button" data-v="${v}" aria-pressed="${pressed}" onclick="chooseSweet('${v}')"><span class="emoji">${emoji}</span><span><strong>${title}</strong><small>${sub}</small></span></button>`;
    }).join('');
    content = `<h1>ကိုကို့အတွက် ဘယ်ဟာလေးလဲ? 🌷</h1><p>စိတ်ကြိုက်တစ်ခု ရွေးပေးပါနော်</p><div class="choices">${items}</div>${button('Next →', 'next()')}<button class="back" type="button" onclick="back()">← Back</button>`;
  } else if (step === 2) {
    content = `<div class="art">${cool}</div><h1>အထာကျတဲ့ ကိုကို 😎</h1><p>အပြင်ပန်းက အေးဆေးနေပေမဲ့<br>စိတ်ထဲမှာတော့ ခလေးကို ချစ်နေတယ်မလား။</p>${button('Next →', 'next()')}<button class="back" type="button" onclick="back()">← Back</button>`;
  } else if (step === 3) {
    const r1 = answers[3] === 'Because you are special' ? ' selected' : '';
    const r2 = answers[3] === 'Because I care' ? ' selected' : '';
    content = `<h1>Why? 🤔</h1><p>ကိုကို့ရဲ့ အဖြေက ဘာကြောင့်လဲဆိုတာ<br>ခလေးကို ပြောပြပါဦး။</p><div class="choices"><button class="choice${r1}" type="button" onclick="chooseReason('Because you are special')"><span class="emoji">💖</span><span><strong>Because you are special</strong><small>ကိုယ့်အတွက် ထူးခြားလို့</small></span></button><button class="choice${r2}" type="button" onclick="chooseReason('Because I care')"><span class="emoji">🫶</span><span><strong>Because I care</strong><small>ဂရုစိုက်လို့</small></span></button></div><button class="back" type="button" onclick="back()">← Back</button>`;
  } else if (step === 4) {
    content = `
      <div class="elementrow">
        <div class="element" onclick="flipCard(this,'Cu','ကိုကို့အတွက်')"><div class="inner"><small>29</small><b>Cu</b><strong>Copper</strong><small>63.546</small></div></div>
        <div class="element" onclick="flipCard(this,'Te','ခလေးလေး')"><div class="inner"><small>52</small><b>Te</b><strong>Tellurium</strong><small>127.60</small></div></div>
      </div>
      <div class="love-box">
        <div class="love-top"><span>Sweetness Meter</span><span id="loveVal">92%</span></div>
        <div class="love-bar"><div class="love-fill" id="loveFill"></div></div>
      </div>
      <h1>Cu + Te = Cute 💕</h1>
      <p>Card နှစ်ခုကို နှိပ်ကြည့်ပါဦး — အတူရှိရင်<br>အမြဲတမ်း ချစ်စရာအကောင်းဆုံးပဲ။</p>
      ${button('Next →', 'next()')}<button class="back" type="button" onclick="back()">← Back</button>`;
  } else if (step === 5) {
    content = `
      <div class="art">${character}</div>
      <h1>RIZZ MODE ON ✨</h1>
      <div class="letter"><p id="letterText"></p></div>
      ${button('Next →', 'next()')}<button class="back" type="button" onclick="back()">← Back</button>`;
  } else {
    const sweet = answers[1] || 'Honey';
    const reason = answers[3] || 'Because you are special';
    content = `
      <div class="finalheart">💗 🤍 💙</div>
      <h1>အမြဲတမ်း ချစ်နေမယ်</h1>
      <p>ကိုကိုနဲ့ ခလေးတို့ရဲ့ little universe လေးမှာ<br>အမှတ်တရအသစ်တွေ အများကြီး ဖန်တီးကြမယ်နော်။</p>
      <div class="summary">ရွေးချယ်မှု — <strong>${sweet}</strong> · <strong>${reason}</strong></div>
      <div class="actions">${button('Copy Note ✨', 'copyNote()')}${button('↻ Start Again', 'restart()')}</div>
      <div class="status" id="copyStatus"></div>`;
    spawnHearts(22);
  }

  stage.innerHTML = content;
  stage.classList.remove('enter');
  void stage.offsetWidth;
  stage.classList.add('enter');
  window.scrollTo({top: 0, behavior: 'smooth'});

  if (step === 5) {
    typeLetter('စကားလုံးလှလှလေးတွေထက် စိတ်ရင်းနဲ့ ပြောတဲ့စကားက ပိုတန်ဖိုးရှိတယ်။ ကိုကို ပြုံးလိုက်တဲ့အချိန်တိုင်း ခလေးရဲ့ ကမ္ဘာလေးက ပိုလင်းသွားတာပဲ။');
  }
}

function restart() {
  step = 0;
  Object.keys(answers).forEach(k => delete answers[k]);
  render();
}

render();
</script>
</body>
</html>
