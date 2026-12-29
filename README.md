# nengyuanmofang
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#e3f1fc">
<title>能源魔方 · 面向模块化能源场站的智慧规划系统</title>
<style>
  :root{
    --bg-top:#f3faff;
    --bg-mid:#e4f1fc;
    --bg-bottom:#d5e8f8;
    --ink:#123a60;
    --ink-soft:#52759a;
    --accent:#2f80d0;
    --accent-deep:#1a5da6;
    --deco:#9dc2e2;
    --deco-fill:rgba(160,199,231,.13);
    --card-bg:rgba(255,255,255,.62);
    --card-line:rgba(120,169,211,.34);
    --font:"PingFang SC","Microsoft YaHei","Hiragino Sans GB",-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
    --mono:"SFMono-Regular",Consolas,"Liberation Mono",monospace;
  }

  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{
    font-family:var(--font);
    color:var(--ink);
    background:linear-gradient(180deg,var(--bg-top) 0%,var(--bg-mid) 52%,var(--bg-bottom) 100%);
    -webkit-font-smoothing:antialiased;
    overflow-x:hidden;
  }
  button{font-family:inherit;cursor:pointer;border:0;background:none;color:inherit}
  ::selection{background:rgba(47,128,208,.22)}

  .page{
    position:relative;
    min-height:100vh;
    min-height:100svh;
    display:flex;
    flex-direction:column;
    overflow:hidden;
    isolation:isolate;
  }

  /* ---------- 背景层：淡蓝网格 + 柔光 ---------- */
  .grid-overlay{
    position:absolute;inset:0;z-index:0;pointer-events:none;
    background-image:
      linear-gradient(rgba(140,185,220,.13) 1px,transparent 1px),
      linear-gradient(90deg,rgba(140,185,220,.13) 1px,transparent 1px);
    background-size:64px 64px;
    -webkit-mask-image:linear-gradient(180deg,rgba(0,0,0,.9),rgba(0,0,0,.35) 60%,rgba(0,0,0,.7));
    mask-image:linear-gradient(180deg,rgba(0,0,0,.9),rgba(0,0,0,.35) 60%,rgba(0,0,0,.7));
  }
  .glow{
    position:absolute;inset:0;z-index:0;pointer-events:none;
    background:
      radial-gradient(760px 460px at 50% 42%,rgba(255,255,255,.82),rgba(255,255,255,0) 72%),
      radial-gradient(520px 380px at 12% 12%,rgba(255,255,255,.42),rgba(255,255,255,0) 70%);
  }

  /* ---------- 装饰层：变压器 / 充电桩 / 储能柜 ---------- */
  .deco-layer{
    position:absolute;inset:0;z-index:1;pointer-events:none;
    opacity:.62;
    -webkit-mask-image:radial-gradient(ellipse 58% 56% at 50% 46%,rgba(0,0,0,0) 0%,rgba(0,0,0,.22) 46%,#000 100%);
    mask-image:radial-gradient(ellipse 58% 56% at 50% 46%,rgba(0,0,0,0) 0%,rgba(0,0,0,.22) 46%,#000 100%);
  }
  .deco{position:absolute;display:block;overflow:visible}
  .deco .wire{fill:none;stroke:var(--deco);stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
  .deco .fine{fill:none;stroke:var(--deco);stroke-width:1.2;stroke-linecap:round;opacity:.75}
  .deco .soft{fill:var(--deco-fill)}
  .deco .node{fill:var(--deco);stroke:none}
  .deco text{fill:var(--deco);font-family:var(--mono);font-size:10px;letter-spacing:.18em}

  .d-transformer{width:clamp(170px,17vw,250px);left:2.5%;bottom:12%;transform:rotate(-2deg)}
  .d-pile{width:clamp(130px,13vw,190px);right:8%;top:15%}
  .d-cabinet{width:clamp(135px,14vw,200px);right:2%;bottom:6%}
  .d-ring{width:clamp(200px,24vw,340px);left:-4%;top:8%}
  .d-trace{width:clamp(220px,26vw,380px);left:24%;bottom:-3%}
  .d-cross{width:74px;right:24%;top:9%}
  .d-dots{width:150px;right:2%;top:46%}

  /* ---------- 顶栏 / 页脚 ---------- */
  .topbar,.footer{position:relative;z-index:3;display:flex;align-items:center;justify-content:space-between}
  .topbar{padding:26px clamp(22px,4.2vw,64px) 0;gap:16px}
  .brand{display:flex;align-items:center;gap:11px;font-size:15px;font-weight:700;letter-spacing:.14em}
  .brand svg{width:26px;height:26px;flex:none}
  .brand em{font-style:normal;font-family:var(--mono);font-size:10px;font-weight:500;letter-spacing:.22em;color:var(--ink-soft);margin-left:6px}
  .status{display:flex;align-items:center;gap:9px;font-family:var(--mono);font-size:10px;letter-spacing:.2em;color:var(--ink-soft)}
  .status .dot{width:7px;height:7px;border-radius:50%;background:#4bb28a;box-shadow:0 0 0 4px rgba(75,178,138,.15)}
  .status .ver{padding-left:11px;border-left:1px solid rgba(82,117,154,.28)}

  .footer{padding:0 clamp(22px,4.2vw,64px) 24px;font-family:var(--mono);font-size:9.5px;letter-spacing:.2em;color:rgba(82,117,154,.72)}
  .footer .bar{display:flex;align-items:center;gap:10px}
  .footer .bar::before{content:"";width:34px;height:1px;background:rgba(82,117,154,.4)}

  /* ---------- 主视觉 ---------- */
  .hero{
    position:relative;z-index:2;flex:1;
    display:flex;flex-direction:column;align-items:center;justify-content:center;
    gap:clamp(46px,8vh,88px);
    padding:clamp(48px,8vh,90px) clamp(20px,5vw,60px) clamp(40px,6vh,70px);
    text-align:center;
  }
  .hero-head{display:flex;flex-direction:column;align-items:center;max-width:980px}
  .eyebrow{
    display:flex;align-items:center;gap:14px;
    font-family:var(--mono);font-size:clamp(9px,1.05vw,11px);letter-spacing:.3em;
    color:var(--accent);text-transform:uppercase;
    animation:rise .8s both;
  }
  .eyebrow::before,.eyebrow::after{content:"";width:clamp(24px,4vw,52px);height:1px;background:linear-gradient(90deg,transparent,rgba(47,128,208,.6))}
  .eyebrow::after{transform:rotate(180deg)}

  h1{
    margin:clamp(20px,3vh,30px) 0 clamp(18px,2.6vh,26px);
    font-size:clamp(3rem,8.2vw,6.1rem);
    font-weight:700;line-height:1.12;letter-spacing:.15em;
    margin-right:-.15em;
    background:linear-gradient(160deg,#103a63 0%,#17497c 42%,#3284cf 100%);
    -webkit-background-clip:text;background-clip:text;
    -webkit-text-fill-color:transparent;color:#123a60;
    filter:drop-shadow(0 8px 26px rgba(35,95,155,.13));
    animation:rise .85s .08s both;
  }
  .subtitle{
    font-size:clamp(.94rem,1.9vw,1.32rem);
    font-weight:400;letter-spacing:.17em;margin-right:-.17em;
    color:var(--ink-soft);line-height:1.9;
    animation:rise .85s .16s both;
  }
  .rule{
    display:flex;align-items:center;gap:10px;margin-top:clamp(24px,3.4vh,36px);
    animation:rise .85s .24s both;
  }
  .rule i{display:block;width:clamp(50px,7vw,86px);height:1px;background:linear-gradient(90deg,transparent,rgba(47,128,208,.55))}
  .rule i:last-child{transform:rotate(180deg)}
  .rule b{width:6px;height:6px;transform:rotate(45deg);border:1px solid rgba(47,128,208,.7)}

  /* ---------- 三个入口 ---------- */
  .entries{
    width:100%;max-width:980px;
    display:grid;grid-template-columns:repeat(3,minmax(0,1fr));
    gap:clamp(14px,1.7vw,20px);
  }
  .entry{
    position:relative;overflow:hidden;
    display:flex;flex-direction:column;align-items:flex-start;text-align:left;
    min-height:194px;padding:clamp(22px,2.4vw,28px);
    border:1px solid var(--card-line);border-radius:16px;
    background:var(--card-bg);
    -webkit-backdrop-filter:blur(12px);backdrop-filter:blur(12px);
    box-shadow:0 12px 34px rgba(38,95,150,.07),inset 0 1px 0 rgba(255,255,255,.75);
    transition:transform .35s cubic-bezier(.2,.8,.2,1),box-shadow .35s,border-color .35s;
    animation:rise .9s both;
  }
  .entry:nth-child(1){animation-delay:.3s}
  .entry:nth-child(2){animation-delay:.38s}
  .entry:nth-child(3){animation-delay:.46s}
  .entry::after{
    content:"";position:absolute;inset:auto -30% -70% -30%;height:120px;
    background:radial-gradient(ellipse,rgba(47,128,208,.1),transparent 70%);
    opacity:0;transition:opacity .35s;pointer-events:none;
  }
  .entry:hover,.entry:focus-visible{
    transform:translateY(-6px);
    border-color:rgba(47,128,208,.6);
    box-shadow:0 22px 46px rgba(38,95,150,.16),inset 0 1px 0 rgba(255,255,255,.85);
    outline:none;
  }
  .entry:hover::after,.entry:focus-visible::after{opacity:1}
  .entry .ico{
    width:38px;height:38px;display:grid;place-items:center;border-radius:10px;
    border:1px solid rgba(47,128,208,.28);background:rgba(255,255,255,.55);margin-bottom:16px;
  }
  .entry .ico svg{width:20px;height:20px;fill:none;stroke:var(--accent);stroke-width:1.6;stroke-linecap:round;stroke-linejoin:round}
  .entry h2{font-size:clamp(1.02rem,1.35vw,1.16rem);font-weight:650;letter-spacing:.06em;margin-bottom:9px}
  .entry p{font-size:clamp(.78rem,.95vw,.86rem);line-height:1.75;letter-spacing:.03em;color:var(--ink-soft);flex:1}
  .entry .go{
    display:flex;align-items:center;gap:8px;margin-top:16px;
    font-family:var(--mono);font-size:10px;letter-spacing:.17em;color:var(--accent);
  }
  .entry .go span{transition:transform .3s}
  .entry:hover .go span,.entry:focus-visible .go span{transform:translateX(5px)}

  .entry.primary{
    color:#fff;
    border-color:transparent;
    background:linear-gradient(145deg,#3a8cdd 0%,#266fbe 55%,#1a58a0 100%);
    box-shadow:0 18px 40px rgba(26,88,160,.28),inset 0 1px 0 rgba(255,255,255,.28);
  }
  .entry.primary::before{
    content:"";position:absolute;right:-60px;top:-70px;width:210px;height:210px;border-radius:50%;
    border:1px solid rgba(255,255,255,.18);box-shadow:0 0 0 26px rgba(255,255,255,.045),0 0 0 54px rgba(255,255,255,.03);
    pointer-events:none;
  }
  .entry.primary:hover,.entry.primary:focus-visible{
    box-shadow:0 26px 54px rgba(26,88,160,.38),inset 0 1px 0 rgba(255,255,255,.32);
    border-color:transparent;
  }
  .entry.primary .ico{background:rgba(255,255,255,.16);border-color:rgba(255,255,255,.35)}
  .entry.primary .ico svg{stroke:#fff}
  .entry.primary h2{color:#fff}
  .entry.primary p{color:rgba(255,255,255,.82)}
  .entry.primary .go{color:rgba(255,255,255,.95)}
  .entry.primary::after{background:radial-gradient(ellipse,rgba(255,255,255,.18),transparent 70%)}

  /* ---------- 信息浮层 ---------- */
  .overlay{
    position:fixed;inset:0;z-index:20;display:grid;place-items:center;padding:22px;
    background:rgba(14,45,78,.38);-webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px);
    opacity:0;visibility:hidden;transition:opacity .28s,visibility .28s;
  }
  .overlay.open{opacity:1;visibility:visible}
  .panel{
    width:min(470px,100%);padding:32px;
    border:1px solid rgba(255,255,255,.8);border-radius:18px;
    background:linear-gradient(160deg,#ffffff,#eef7ff);
    box-shadow:0 30px 80px rgba(12,48,86,.28);
    transform:translateY(14px) scale(.98);transition:transform .3s;
  }
  .overlay.open .panel{transform:translateY(0) scale(1)}
  .panel .kicker{font-family:var(--mono);font-size:10px;letter-spacing:.24em;color:var(--accent);margin-bottom:12px}
  .panel h3{font-size:1.4rem;letter-spacing:.08em;margin-bottom:18px}
  .panel ul{list-style:none;display:grid;gap:12px}
  .panel li{display:flex;gap:11px;font-size:.9rem;line-height:1.7;color:var(--ink-soft)}
  .panel li::before{content:"";flex:none;width:5px;height:5px;margin-top:9px;transform:rotate(45deg);background:var(--accent);opacity:.7}
  .panel .close{
    display:block;margin:26px 0 0 auto;padding:10px 22px;border-radius:9px;
    background:linear-gradient(135deg,#3a8cdd,#1a58a0);color:#fff;font-size:.82rem;letter-spacing:.1em;
  }
  .toast{
    position:fixed;z-index:25;left:50%;bottom:38px;transform:translate(-50%,16px);
    padding:12px 24px;border-radius:999px;font-size:.84rem;letter-spacing:.06em;
    background:rgba(18,58,96,.92);color:#fff;box-shadow:0 14px 34px rgba(18,58,96,.28);
    opacity:0;visibility:hidden;transition:opacity .28s,transform .28s,visibility .28s;
  }
  .toast.show{opacity:1;visibility:visible;transform:translate(-50%,0)}

  @keyframes rise{from{opacity:0;transform:translateY(22px)}to{opacity:1;transform:translateY(0)}}

  /* ---------- 响应式 ---------- */
  @media (max-width:900px){
    .deco-layer{opacity:.42}
    .d-transformer{left:-3%;bottom:6%;width:170px}
    .d-pile{right:1%;top:11%;width:120px}
    .d-cabinet{right:-3%;bottom:2%;width:130px}
    .d-trace{left:6%;width:230px}
    .d-dots,.d-cross{display:none}
    .entries{max-width:560px;grid-template-columns:1fr;gap:12px}
    .entry{min-height:0;padding:19px 22px;flex-direction:row;align-items:center;flex-wrap:wrap;gap:0 16px}
    .entry .ico{margin:0;width:36px;height:36px;flex:none}
    .entry h2{margin:0;flex:1;font-size:1rem}
    .entry p{flex:1 0 100%;order:3;margin-top:8px;font-size:.79rem}
    .entry .go{order:4;margin-top:10px}
    .hero{gap:clamp(38px,6vh,58px)}
  }
  @media (max-width:560px){
    .topbar{padding:20px 20px 0}
    .brand em,.status .ver{display:none}
    .status{font-size:9px}
    .footer{padding:0 20px 18px;font-size:8.5px;letter-spacing:.12em}
    .footer .bar{display:none}
    .hero{padding:52px 20px 44px;gap:38px}
    h1{letter-spacing:.1em;margin-right:-.1em}
    .subtitle{letter-spacing:.09em;margin-right:-.09em;font-size:.92rem;padding:0 6px}
    .eyebrow{font-size:9px;letter-spacing:.18em;gap:9px}
    .deco-layer{opacity:.3}
    .d-transformer{width:130px;left:-8%;bottom:3%}
    .d-pile{width:95px;right:-4%;top:8%}
    .d-cabinet{width:100px;right:-6%;bottom:1%}
    .d-ring{width:190px;left:-14%;top:4%}
    .d-trace{width:190px;left:10%;bottom:-2%}
    .entry{padding:17px 18px}
    .panel{padding:26px}
  }
  @media (prefers-reduced-motion:reduce){
    *,*::before,*::after{animation-duration:.01ms!important;transition-duration:.01ms!important}
  }
</style>
</head>
<body>
<div class="page">

  <div class="grid-overlay"></div>
  <div class="glow"></div>

  <!-- 低饱和度淡蓝色科技装饰：变压器 / 充电桩 / 储能柜 -->
  <div class="deco-layer" aria-hidden="true">

    <svg class="deco d-transformer" viewBox="0 0 240 224" xmlns="http://www.w3.org/2000/svg">
      <g class="wire">
        <path d="M26 194H214M48 194v-10M192 194v-10"/>
        <rect class="soft" x="48" y="72" width="144" height="112" rx="8"/>
        <path d="M48 96h144"/>
        <path d="M48 110H30M48 126H30M48 142H30M48 158H30M48 174H30M30 104v76"/>
        <path d="M192 110h18M192 126h18M192 142h18M192 158h18M192 174h18M210 104v76"/>
        <rect x="70" y="40" width="14" height="32" rx="3"/>
        <rect x="113" y="40" width="14" height="32" rx="3"/>
        <rect x="156" y="40" width="14" height="32" rx="3"/>
        <path d="M66 40h22M109 40h22M152 40h22M77 32v8M120 32v8M163 32v8"/>
      </g>
      <g class="fine">
        <circle cx="102" cy="141" r="21"/><circle cx="138" cy="141" r="21"/>
        <path d="M94 130v22M102 127v28M110 130v22M130 130v22M138 127v28M146 130v22"/>
        <path d="M66 50h22M66 58h22M109 50h22M109 58h22M152 50h22M152 58h22"/>
        <path d="M60 178h120"/>
      </g>
      <text x="26" y="216">TRANSFORMER / T-01</text>
    </svg>

    <svg class="deco d-pile" viewBox="0 0 200 264" xmlns="http://www.w3.org/2000/svg">
      <g class="wire">
        <path d="M38 236h124M52 236v-10M148 236v-10"/>
        <rect class="soft" x="56" y="28" width="88" height="198" rx="10"/>
        <path d="M50 28h100"/>
        <rect x="70" y="46" width="60" height="54" rx="6"/>
        <circle cx="100" cy="120" r="4"/>
        <path d="M76 144h48M76 158h48"/>
        <path d="M76 176h48M76 188h48M76 200h48"/>
        <path d="M144 118c30 0 34 42 34 60s-12 24-20 18"/>
        <path d="M152 188l16 7-5 22-16-7z"/>
      </g>
      <g class="fine">
        <path d="M78 86l10-13 9 9 11-19 12 17"/>
        <path d="M84 46v54M116 46v54" opacity=".5"/>
        <rect class="node" x="92" y="212" width="16" height="2" rx="1"/>
      </g>
      <text x="38" y="256">CHARGING PILE / C-02</text>
    </svg>

    <svg class="deco d-cabinet" viewBox="0 0 200 264" xmlns="http://www.w3.org/2000/svg">
      <g class="wire">
        <path d="M30 238h140M44 238v-10M156 238v-10"/>
        <rect class="soft" x="44" y="24" width="112" height="204" rx="8"/>
        <path d="M44 48h112"/>
        <rect x="56" y="60" width="88" height="48" rx="4"/>
        <rect x="56" y="116" width="88" height="48" rx="4"/>
        <rect x="56" y="172" width="88" height="44" rx="4"/>
        <path d="M92 36h16M100 28v16"/>
      </g>
      <g class="fine">
        <circle class="node" cx="68" cy="84" r="3"/><path d="M82 84h52M82 74h30"/>
        <circle class="node" cx="68" cy="140" r="3"/><path d="M82 140h52M82 130h30"/>
        <circle class="node" cx="68" cy="194" r="3"/><path d="M82 194h52M82 184h30"/>
        <path d="M56 108h88M56 164h88"/>
      </g>
      <text x="30" y="258">ESS CABINET / S-03</text>
    </svg>

    <svg class="deco d-ring" viewBox="0 0 320 320" xmlns="http://www.w3.org/2000/svg">
      <circle class="fine" cx="160" cy="160" r="148" stroke-dasharray="3 11"/>
      <circle class="fine" cx="160" cy="160" r="116" stroke-dasharray="2 8" opacity=".55"/>
      <circle class="fine" cx="160" cy="160" r="84"/>
      <path class="fine" d="M160 4v26M160 290v26M4 160h26M290 160h26"/>
      <path class="fine" d="M160 60v200M60 160h200" opacity=".35"/>
      <circle class="node" cx="160" cy="12" r="3"/><circle class="node" cx="308" cy="160" r="3"/>
    </svg>

    <svg class="deco d-trace" viewBox="0 0 380 150" xmlns="http://www.w3.org/2000/svg">
      <g class="fine">
        <path d="M0 118h86l24-24h78l26 26h74l22-22h70"/>
        <path d="M0 138h60l30-30h96l22 22h172"/>
        <path d="M188 94V40h120l20-20"/>
      </g>
      <g class="node">
        <rect x="83" y="115" width="6" height="6" rx="1"/><rect x="185" y="91" width="6" height="6" rx="1"/>
        <rect x="211" y="117" width="6" height="6" rx="1"/><rect x="305" y="95" width="6" height="6" rx="1"/>
        <rect x="305" y="37" width="6" height="6" rx="1"/><rect x="146" y="105" width="6" height="6" rx="1"/>
      </g>
    </svg>

    <svg class="deco d-cross" viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
      <g class="fine"><path d="M40 4v72M4 40h72"/><circle cx="40" cy="40" r="17"/><path d="M28 28l24 24M52 28L28 52" opacity=".5"/></g>
    </svg>

    <svg class="deco d-dots" viewBox="0 0 150 90" xmlns="http://www.w3.org/2000/svg">
      <g class="node" opacity=".65">
        <circle cx="5" cy="5" r="1.7"/><circle cx="25" cy="5" r="1.7"/><circle cx="45" cy="5" r="1.7"/><circle cx="65" cy="5" r="1.7"/><circle cx="85" cy="5" r="1.7"/><circle cx="105" cy="5" r="1.7"/><circle cx="125" cy="5" r="1.7"/>
        <circle cx="5" cy="25" r="1.7"/><circle cx="25" cy="25" r="1.7"/><circle cx="45" cy="25" r="1.7"/><circle cx="65" cy="25" r="1.7"/><circle cx="85" cy="25" r="1.7"/><circle cx="105" cy="25" r="1.7"/><circle cx="125" cy="25" r="1.7"/>
        <circle cx="5" cy="45" r="1.7"/><circle cx="25" cy="45" r="1.7"/><circle cx="45" cy="45" r="1.7"/><circle cx="65" cy="45" r="1.7"/><circle cx="85" cy="45" r="1.7"/><circle cx="105" cy="45" r="1.7"/><circle cx="125" cy="45" r="1.7"/>
        <circle cx="5" cy="65" r="1.7"/><circle cx="25" cy="65" r="1.7"/><circle cx="45" cy="65" r="1.7"/><circle cx="65" cy="65" r="1.7"/><circle cx="85" cy="65" r="1.7"/><circle cx="105" cy="65" r="1.7"/><circle cx="125" cy="65" r="1.7"/>
      </g>
    </svg>
  </div>

  <header class="topbar">
    <div class="brand">
      <svg viewBox="0 0 32 32" fill="none" stroke="#2f80d0" stroke-width="1.6" stroke-linejoin="round" aria-hidden="true">
        <path d="M16 3l11 6.4v13.2L16 29 5 22.6V9.4L16 3z"/>
        <path d="M5 9.4l11 6.5 11-6.5M16 15.9V29M10.5 6.2l11 6.4M21.5 6.2l-11 6.4"/>
      </svg>
      <span>能源魔方 <em>ENERGY CUBE</em></span>
    </div>
    <div class="status"><span class="dot"></span>SYSTEM ONLINE<span class="ver">V 2.0</span></div>
  </header>

  <main class="hero">
    <div class="hero-head">
      <div class="eyebrow">Modular Energy Station</div>
      <h1>能源魔方</h1>
      <p class="subtitle">面向模块化能源场站的智慧规划系统</p>
      <div class="rule"><i></i><b></b><i></i></div>
    </div>

    <nav class="entries" aria-label="主要入口">
      <button class="entry" type="button" data-panel="project">
        <span class="ico"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 6.5L12 3l8 3.5v11L12 21l-8-3.5v-11z"/><path d="M4 6.5l8 3.6 8-3.6M12 10.1V21"/></svg></span>
        <h2>了解项目</h2>
        <p>项目背景、建设目标与模块化场站的设计理念</p>
        <span class="go">VIEW PROJECT <span>&#8599;</span></span>
      </button>

      <button class="entry primary" type="button" data-action="enter">
        <span class="ico"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="3" width="7" height="7" rx="1.4"/><rect x="14" y="3" width="7" height="7" rx="1.4"/><rect x="3" y="14" width="7" height="7" rx="1.4"/><rect x="14" y="14" width="7" height="7" rx="1.4"/><path d="M10 6.5h4M6.5 10v4M17.5 10v4M10 17.5h4"/></svg></span>
        <h2>进入智慧规划系统</h2>
        <p>开启场站配置、容量推演与方案智能比选</p>
        <span class="go">ENTER SYSTEM <span>&#8594;</span></span>
      </button>

      <button class="entry" type="button" data-panel="package">
        <span class="ico"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 8.5L12 4l9 4.5v8L12 21l-9-4.5v-8z"/><path d="M3 8.5l9 4.4 9-4.4M12 12.9V21M7.5 6.2l9 4.4"/></svg></span>
        <h2>了解关键信息包</h2>
        <p>数据口径、核心指标说明与成果交付清单</p>
        <span class="go">OPEN PACKAGE <span>&#8599;</span></span>
      </button>
    </nav>
  </main>

  <footer class="footer">
    <span class="bar">MODULAR ENERGY STATION PLANNING SYSTEM</span>
    <span>&copy; 2026 能源魔方</span>
  </footer>
</div>

<div class="overlay" id="overlay" role="dialog" aria-modal="true" aria-labelledby="panelTitle">
  <div class="panel">
    <div class="kicker" id="panelKicker">ENERGY CUBE</div>
    <h3 id="panelTitle"></h3>
    <ul id="panelList"></ul>
    <button class="close" type="button" id="panelClose">知道了</button>
  </div>
</div>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
(function () {
  'use strict';

  var panels = {
    project: {
      kicker: 'PROJECT OVERVIEW',
      title: '了解项目',
      items: [
        '以标准化能源模块为单元，重构场站的空间组织与容量配置方式。',
        '覆盖变压器、充电桩、储能柜等典型设备，支持按需组合与弹性扩展。',
        '面向规划前期，把方案比选从经验判断转为可计算、可复用的流程。'
      ]
    },
    package: {
      kicker: 'KEY INFORMATION PACKAGE',
      title: '了解关键信息包',
      items: [
        '基础数据：场站用地条件、负荷特征、设备参数与接入约束。',
        '指标体系：容量利用率、峰谷调节能力、投资与运行成本口径。',
        '交付清单：配置方案、推演结果、指标看板与说明文档。'
      ]
    }
  };

  var overlay = document.getElementById('overlay');
  var kicker = document.getElementById('panelKicker');
  var title = document.getElementById('panelTitle');
  var list = document.getElementById('panelList');
  var toast = document.getElementById('toast');
  var toastTimer = null;
  var lastFocus = null;

  function openPanel(key) {
    var data = panels[key];
    if (!data) return;
    kicker.textContent = data.kicker;
    title.textContent = data.title;
    list.innerHTML = '';
    data.items.forEach(function (text) {
      var li = document.createElement('li');
      li.textContent = text;
      list.appendChild(li);
    });
    lastFocus = document.activeElement;
    overlay.classList.add('open');
    document.getElementById('panelClose').focus();
  }

  function closePanel() {
    overlay.classList.remove('open');
    if (lastFocus && typeof lastFocus.focus === 'function') lastFocus.focus();
  }

  function showToast(text) {
    toast.textContent = text;
    toast.classList.add('show');
    if (toastTimer) clearTimeout(toastTimer);
    toastTimer = setTimeout(function () { toast.classList.remove('show'); }, 2600);
  }

  document.querySelectorAll('.entry').forEach(function (btn) {
    btn.addEventListener('click', function () {
      var key = btn.getAttribute('data-panel');
      if (key) { openPanel(key); return; }
      if (btn.getAttribute('data-action') === 'enter') {
        showToast('正在进入智慧规划系统…');
      }
    });
  });

  document.getElementById('panelClose').addEventListener('click', closePanel);
  overlay.addEventListener('click', function (e) { if (e.target === overlay) closePanel(); });
  document.addEventListener('keydown', function (e) { if (e.key === 'Escape') closePanel(); });
})();
</script>
</body>
</html>
<script async src="https://cdn.jsdelivr.net/npm/@tencent-ai/workbuddy-analytics@latest/lib/analytics.global.js"></script>

```
