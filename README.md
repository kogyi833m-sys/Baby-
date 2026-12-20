<!DOCTYPE html>
<html lang="my">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#f9c8ec">
<title>Our Little Universe | Koko & Khlay</title>
<style>
:root{--pink:#f52b9b;--purple:#7928b7;--ink:#54206f;--muted:#9a79a8}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;font-family:system-ui,-apple-system,"Noto Sans Myanmar",sans-serif;color:var(--ink);background:radial-gradient(circle at 15% 10%,#fff 0 3%,transparent 25%),linear-gradient(145deg,#ffe5f6,#f7d8ff 55%,#e9dcff);padding:20px 12px 36px}
.wrap{width:min(760px,100%);margin:auto}
.brand{display:flex;align-items:center;justify-content:center;gap:12px;margin:8px auto 20px;padding:14px 20px;border-radius:28px;background:#ffffffc9;border:1px solid #fff;box-shadow:0 10px 28px #d96acb55;font-size:clamp(20px,5vw,30px);font-weight:850;color:#e51b91}
.brand span{font-size:30px}
h1{text-align:center;font-size:clamp(27px,7vw,42px);line-height:1.5;margin:12px 0 4px;background:linear-gradient(90deg,#ed2999,#8439d5,#6385ee);color:transparent;background-clip:text}
.sub{text-align:center;color:#95749d;font-size:15px;margin:0 auto 22px;line-height:1.8}
.panel{background:#ffffffc9;border:1px solid #fff;border-radius:30px;padding:clamp(17px,4vw,30px);box-shadow:0 16px 42px #d36acb38}
.label{font-weight:800;font-size:18px;margin:0 0 12px}
textarea{width:100%;min-height:130px;resize:vertical;border:2px solid #ecc8ef;border-radius:22px;background:#fffaff;padding:17px;font:inherit;font-size:16px;color:var(--ink);outline:none;box-shadow:inset 0 3px 10px #9c5a9b12}
textarea:focus{border-color:#d66bd2}
.count{text-align:right;color:var(--muted);font-size:13px;margin:5px 5px 18px}
.tones{display:grid;grid-template-columns:repeat(5,1fr);gap:8px;margin:12px 0 22px}
.tone{border:1px solid #f0d7f3;background:#fffaff;border-radius:17px;padding:12px 5px;color:var(--ink);font:inherit;font-size:13px;font-weight:700;min-height:82px;box-shadow:0 5px 12px #b87cc322;cursor:pointer}
.tone span{display:block;font-size:23px;margin-bottom:5px}
.tone.active{background:linear-gradient(145deg,#ff70c2,#e71991);color:white;border-color:#ef4ba9;box-shadow:0 7px 17px #ed3b9a55}
.primary,.secondary{width:100%;border:0;border-radius:28px;padding:17px 14px;font:inherit;font-size:19px;font-weight:850;cursor:pointer}
.primary{background:linear-gradient(100deg,#ff55b5,#ed168e);color:white;box-shadow:0 9px 22px #e83a9d55}
.primary:active,.secondary:active,.tone:active{transform:scale(.99)}
.result{margin-top:22px;border-radius:25px;padding:18px;background:linear-gradient(135deg,#f4d7ff,#fff0fb);border:1px solid #eac4f7;min-height:130px}
.result-head{font-weight:850;margin-bottom:10px}
.result-text{white-space:pre-wrap;line-height:1.9;font-size:16px}
.actions{display:flex;gap:10px;margin-top:15px}
.actions button{flex:1;border:1px solid #e7c8f1;background:#fff9ff;color:var(--purple);border-radius:15px;padding:11px;font:inherit;font-weight:750;cursor:pointer}
.secondary{margin-top:16px;background:linear-gradient(100deg,#a66be8,#6d20a6);color:white}
.note{font-size:12px;line-height:1.7;color:#92759d;text-align:center;margin:15px 5px 0}
@media(max-width:520px){.tones{grid-template-columns:repeat(3,1fr)}.tone{min-height:75px}.panel{border-radius:25px}.brand{border-radius:22px}}
</style>
</head>
<body>
<div class="wrap">
  <div class="brand"><span>💗</span> Our Little Universe <span>👑</span></div>
  <h1>ကိုကိုနဲ့ ခလေးတို့ရဲ့ ကမ္ဘာလေး</h1>
  <p class="sub">ကိုယ်ပြောချင်တာ ရေးလိုက်ပါနော်။ စာလေးတွေကို အတူဖန်တီးကြမယ် 💞</p>
  <main class="panel">
    <p class="label">💬 ကိုယ်ပြောချင်တာ ရေးလိုက်ပါ</p>
    <textarea id="message" maxlength="500" placeholder="ဥပမာ - သူမကို ချစ်ကြောင်း ဘယ်လိုပြောရမလဲ? 🥰"></textarea>
    <div class="count"><span id="count">0</span> / 500</div>
    <p class="label">✨ ဘယ်လိုပုံစံနဲ့ ပြန်ဖြေစေချင်လဲ?</p>
    <div class="tones" id="tones">
      <button class="tone active" data-tone="sweet"><span>🥰</span>ချစ်စရာ</button>
      <button class="tone" data-tone="cool"><span>😎</span>အထာကျ</button>
      <button class="tone" data-tone="funny"><span>😂</span>ဟာသ</button>
      <button class="tone" data-tone="romantic"><span>💗</span>ရိုမန်တစ်</button>
      <button class="tone" data-tone="gentle"><span>💌</span>နူးညံ့</button>
    </div>
    <button class="primary" id="generate">✨ Generate Reply ➜</button>
    <section class="result" aria-live="polite">
      <div class="result-head">🤖 AI စာပြန်လေး 💕</div>
      <div class="result-text" id="reply">ကိုယ်ပြောချင်တဲ့စာလေးကို အပေါ်မှာရေးပြီး Generate Reply ကိုနှိပ်လိုက်နော်။ 💖</div>
      <div class="actions">
        <button id="copy">📋 Copy စာ</button>
        <button id="again">🔄 ထပ်ထုတ်မယ်</button>
      </div>
    </section>
    <button class="secondary" id="save">💾 Download HTML</button>
    <p class="note">မှတ်ချက် — ဒီဖိုင်မှာ စာပြန်နမူနာစနစ် ပါဝင်ပါတယ်။ တကယ့် AI နဲ့ အွန်လိုင်းချိတ်ဆက်ဖို့ API/backend ချိတ်ဆက်မှု သီးခြားလိုအပ်ပါတယ်။</p>
  </main>
</div>
<script>
const msg=document.getElementById('message'),count=document.getElementById('count'),reply=document.getElementById('reply');
let tone='sweet',last='';
msg.addEventListener('input',()=>count.textContent=msg.value.length);
document.querySelectorAll('.tone').forEach(b=>b.addEventListener('click',()=>{
 document.querySelectorAll('.tone').forEach(x=>x.classList.remove('active'));b.classList.add('active');tone=b.dataset.tone;
}));
const templates={
 sweet:['အဲဒီလိုပြောတာလေးကြားရတော့ ပြုံးမိသွားပြီနော် 🥰 ကိုယ်လည်း မင်းကို အရမ်းတန်ဖိုးထားတယ်။','မင်းရဲ့စကားလေးတွေက တစ်နေ့တာလုံးကို ပိုလှပသွားစေတယ်။ ချစ်တယ်နော် 💗'],
 cool:['အေးဆေးပါကွာ 😎 ကိုယ်ရှိနေတယ်။ စိတ်မပူနဲ့၊ အတူတူ ဖြေရှင်းကြမယ်။','စကားလုံးအများကြီး မလိုပါဘူး။ ကိုယ့်စိတ်ရင်းကို လုပ်ရပ်နဲ့ပြမယ်။ 😉'],
 funny:['ဟာ… ဒီလိုဆိုတော့ နှလုံးသားကတောင် notification တက်လာပြီဟ 😂💓','အဲဒီစကားကြောင့် ပြုံးနေတာ မရပ်နိုင်တော့ဘူး။ ပြုံးခွန်တော့ ကောက်မနေနဲ့နော် 🤣'],
 romantic:['မင်းနဲ့စကားပြောရတဲ့ အချိန်တိုင်းက ကိုယ့်အတွက် အမှတ်တရလေးတစ်ခုပါပဲ။ အမြဲတမ်း အနားမှာရှိချင်တယ်။ 💞','ကမ္ဘာကြီး ဘယ်လောက်ရှုပ်ရှုပ် မင်းနဲ့ရှိတဲ့အချိန်လေးတွေက ကိုယ့်အတွက် အေးချမ်းတဲ့နေရာလေးပါ။ 💗'],
 gentle:['ကိုယ်ပြောတာလေးကို သေချာနားထောင်ပေးမယ်နော်။ မင်းခံစားချက်ကလည်း အရေးကြီးပါတယ်။ 💌','အဆင်မပြေတာရှိရင် ဖြည်းဖြည်းပြောပါ။ ကိုယ် နားထောင်ပေးဖို့ ဒီမှာရှိတယ်နော်။ 🤍']
};
function generate(){
 const text=msg.value.trim();
 if(!text){reply.textContent='အရင်ဆုံး ကိုယ်ပြောချင်တဲ့စာလေး ရေးပေးပါနော်။ 💗';msg.focus();return;}
 const choices=templates[tone];let answer=choices[Math.floor(Math.random()*choices.length)];
 last=answer+'\n\n(ကိုယ်ရေးထားတာ: '+text+')';
 reply.textContent=answer;
}
document.getElementById('generate').addEventListener('click',generate);
document.getElementById('again').addEventListener('click',generate);
document.getElementById('copy').addEventListener('click',async()=>{
 const value=reply.textContent;
 try{await navigator.clipboard.writeText(value);document.getElementById('copy').textContent='✅ ကူးပြီးပါပြီ';}
 catch(e){const t=document.createElement('textarea');t.value=value;document.body.appendChild(t);t.select();document.execCommand('copy');t.remove();document.getElementById('copy').textContent='✅ ကူးပြီးပါပြီ';}
 setTimeout(()=>document.getElementById('copy').textContent='📋 Copy စာ',1600);
});
document.getElementById('save').addEventListener('click',()=>{
 const blob=new Blob([ '<!DOCTYPE html>\n'+document.documentElement.outerHTML],{type:'text/html;charset=utf-8'});
 const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='our_little_universe_koko_khlay.html';a.click();URL.revokeObjectURL(a.href);
});
</script>
</body>
</html>
