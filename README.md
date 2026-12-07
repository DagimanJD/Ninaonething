<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>please show the envelope</title>
<style>
:root{--ink:#3b2a2a;--paper:#fff8ec;--rose:#d9667a;--deep:#2a1a3a}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
html{color-scheme:dark}
body{font-family:Georgia,"Times New Roman",serif;color:#fff;background:radial-gradient(circle at 50% 20%,#5b3a6e,var(--deep) 70%);overflow-x:hidden;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:28px;padding:max(20px,env(safe-area-inset-top)) 20px max(20px,env(safe-area-inset-bottom));text-align:center}
h1{margin:0;font-size:clamp(2.4rem,9vw,4.6rem);letter-spacing:.04em;font-weight:400}
h1 b{color:#ffb3c1;font-style:italic}
.sub{margin:0;opacity:.8;font-size:clamp(1rem,3.5vw,1.2rem)}
.env{position:relative;width:min(86vw,360px);aspect-ratio:3/2;margin-top:8px}
.env .body{position:absolute;inset:0;background:#e8c9a0;border-radius:6px;box-shadow:0 14px 30px #0007}
.env .pocket{position:absolute;inset:0;background:linear-gradient(135deg,#f1d8b4 50%,transparent 50%) left/50% 100% no-repeat,linear-gradient(225deg,#f1d8b4 50%,transparent 50%) right/50% 100% no-repeat;clip-path:polygon(0 0,50% 55%,100% 0,100% 100%,0 100%);border-radius:6px;background-color:#ecd0a8}
.env .flap{position:absolute;left:0;right:0;top:0;height:60%;background:#d9b684;clip-path:polygon(0 0,100% 0,50% 100%);transform-origin:top;transition:transform .6s ease;z-index:3}
.env.open .flap{transform:rotateX(180deg);z-index:0}
.seal{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);font-size:2rem;z-index:4;transition:opacity .3s}
.env.open .seal{opacity:0}
button{font:inherit;cursor:pointer}
.env{cursor:pointer;animation:bob 2.4s ease-in-out infinite}
.env.open{animation:none}
@keyframes bob{50%{transform:translateY(-8px)}}
.env:focus-visible{outline:3px solid #fff;outline-offset:6px}
#post{background:var(--rose);color:#fff;border:0;border-radius:999px;padding:14px 34px;font-size:1.15rem;letter-spacing:.05em;box-shadow:0 6px 18px #0006;transition:transform .2s,background .2s}
#post:hover{transform:translateY(-2px);background:#e57a8d}
#post:focus-visible,#close:focus-visible{outline:3px solid #fff;outline-offset:3px}
#post:disabled{opacity:.6;cursor:default;transform:none}
#overlay{position:fixed;inset:0;display:grid;place-items:center;padding:16px;background:#150c20cc;opacity:0;pointer-events:none;transition:opacity .4s;z-index:20;overflow:auto}
#overlay.show{opacity:1;pointer-events:auto}
.postcard{width:min(94vw,640px);background:var(--paper);color:var(--ink);border-radius:10px;padding:22px 24px 20px;box-shadow:0 20px 50px #000a;position:relative;display:grid;grid-template-columns:1fr;grid-template-areas:"top" "dear" "msg" "note" "sign" "close";gap:14px;transform:translateY(60vh) scale(.3) rotate(-8deg);transition:transform .9s cubic-bezier(.2,.9,.3,1.15);background-image:repeating-linear-gradient(transparent 0 31px,#0000000d 31px 32px)}
#overlay.show .postcard{transform:none}
.postcard::before{content:"";position:absolute;inset:8px;border:2px dashed #c9a98a;border-radius:6px;pointer-events:none}
.top{grid-area:top;display:flex;justify-content:space-between;align-items:flex-start;gap:10px}
.top h2{margin:0;font-size:1.3rem;color:#b5475c;letter-spacing:.08em;text-transform:uppercase}
.stamp{width:58px;height:70px;border:3px double #b5475c;color:#b5475c;display:grid;place-items:center;font-size:1.8rem;transform:rotate(4deg);background:#fff0f2}
.msg{grid-area:msg;margin:0;font-size:clamp(1rem,3.6vw,1.2rem);line-height:1.65;font-style:italic;padding:6px 4px}
.msg span{opacity:0;display:inline;animation:fade .6s forwards}
@keyframes fade{to{opacity:1}}
.note{grid-area:note;background:#ffe3e8;color:#7a2638;border:2px solid #d9667a;border-radius:10px;padding:12px 14px;font-weight:700;text-align:center;line-height:1.45;transform:rotate(-1deg);box-shadow:0 4px 10px #0002}
.dear{grid-area:dear;margin:0 0 -6px;font-size:clamp(1.3rem,5vw,1.7rem);color:#b5475c;font-style:italic;font-weight:700}
.sign{grid-area:sign;text-align:right;font-size:1.05rem;color:#b5475c;margin:0}
#close{grid-area:close;justify-self:center;background:transparent;border:2px solid #b5475c;color:#b5475c;border-radius:999px;padding:8px 22px}
#close:hover{background:#b5475c;color:#fff}
.fl{position:fixed;top:-40px;pointer-events:none;opacity:.6;animation:fall linear infinite;z-index:0}
@keyframes fall{to{transform:translateY(115vh) rotate(360deg)}}
body>*:not(.fl){position:relative;z-index:1}
#overlay{position:fixed}
@media(prefers-reduced-motion:reduce){.fl{display:none}.postcard,.env .flap{transition:none}.msg span{animation:none;opacity:1}}
</style>
</head>
<body>
<h1>I’m <b>Sorry</b></h1>
<p class="sub">Dear Nina, I wrote you something. Tap the envelope.</p>
<div class="env" id="env" role="button" tabindex="0" aria-label="Open the envelope">
  <div class="body"></div><div class="pocket"></div><div class="flap"></div><div class="seal">💌</div>
</div>

<div id="overlay" role="dialog" aria-modal="true" aria-labelledby="t">
  <div class="postcard">
    <div class="top"><h2 id="t">A postcard for you</h2><div class="stamp">♥</div></div>
    <p class="dear">Dear Nina,</p>
    <p class="msg" id="msg"></p>
    <div class="note" id="note">If you accept my apology, please tell me on Telegram that you forgive me. 💌</div>
    <p class="sign">With all my sincerity ♥</p>
    <button id="close">Close</button>
  </div>
</div>

<script>
(function(){
const QUOTE="This time, I messed up bad, and my actions did not match what I feel for you. I have let you down, and I am sorry for it. I've made mistakes before, but ruining our friendship would be the biggest one. Our friendship is one of the best things that has happened to me, and I do not want to see it end like that.";
const $=id=>document.getElementById(id),env=$('env'),ov=$('overlay'),msg=$('msg');
const still=matchMedia('(prefers-reduced-motion:reduce)').matches;
function write(){
  msg.textContent='';
  QUOTE.split(' ').forEach((w,i)=>{const s=document.createElement('span');s.textContent=w+' ';if(!still)s.style.animationDelay=(0.9+i*0.06)+'s';msg.appendChild(s)});
}
function openCard(){
  if(env.classList.contains('open'))return;env.classList.add('open');
  setTimeout(()=>{write();ov.classList.add('show');$('close').focus();},still?0:650);
}
env.onclick=openCard;
env.onkeydown=e=>{if(e.key==='Enter'||e.key===' '){e.preventDefault();openCard()}};
function close(){ov.classList.remove('show');env.classList.remove('open');env.focus()}
$('close').onclick=close;
ov.addEventListener('click',e=>{if(e.target===ov)close()});
document.addEventListener('keydown',e=>{if(e.key==='Escape'&&ov.classList.contains('show'))close()});
const syms=['♥','✿','❀','♡'];
for(let i=0;i<16;i++){const f=document.createElement('div');f.className='fl';f.textContent=syms[i%4];f.style.left=Math.random()*100+'vw';f.style.fontSize=(14+Math.random()*18)+'px';f.style.color=i%2?'#ffb3c1':'#f7d6e0';f.style.animationDuration=(9+Math.random()*10)+'s';f.style.animationDelay=(-Math.random()*15)+'s';document.body.appendChild(f)}
})();
</script>
</body>
</html>
