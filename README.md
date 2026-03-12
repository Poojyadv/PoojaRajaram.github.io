# PoojaRajaram.github.io

[pooja_portfolio (3).html](https://github.com/user-attachments/files/25938346/pooja_portfolio.3.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pooja Yadav Rajaram &mdash; Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Serif+Display:ital@0;1&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --sun:#FFB347;--gold:#FF8C42;--pink:#FF6B9D;--blush:#FF9DC1;--violet:#C77DFF;
  --white:#fff8f0;--black:#0d0500;--muted:#8a6a52;
  --grad-hero:linear-gradient(135deg,#0d0500 0%,#3d1c00 30%,#7a2d00 55%,#c45e1a 75%,#FFB347 100%);
  --grad-sunset:linear-gradient(180deg,#FFB347 0%,#FF8C42 35%,#FF6B9D 70%,#C77DFF 100%);
  --fd:'Bebas Neue',sans-serif;--fs:'DM Serif Display',serif;--fb:'DM Sans',sans-serif;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{background:var(--black);color:var(--white);font-family:var(--fb);overflow-x:hidden;}
*,a{cursor:none!important;}
#cur{position:fixed;width:12px;height:12px;background:var(--pink);border-radius:50%;pointer-events:none;z-index:99999;mix-blend-mode:screen;transform:translate(-50%,-50%);}
#cur-r{position:fixed;width:36px;height:36px;border:1.5px solid var(--sun);border-radius:50%;pointer-events:none;z-index:99998;transform:translate(-50%,-50%);opacity:0.6;transition:width .2s,height .2s;}
.reveal{opacity:0;transform:translateY(40px);transition:opacity .8s cubic-bezier(.16,1,.3,1),transform .8s cubic-bezier(.16,1,.3,1);}
.reveal.visible{opacity:1;transform:translateY(0);}
.reveal-l{opacity:0;transform:translateX(-50px);transition:opacity .9s cubic-bezier(.16,1,.3,1),transform .9s cubic-bezier(.16,1,.3,1);}
.reveal-l.visible{opacity:1;transform:translateX(0);}
.reveal-r{opacity:0;transform:translateX(50px);transition:opacity .9s cubic-bezier(.16,1,.3,1),transform .9s cubic-bezier(.16,1,.3,1);}
.reveal-r.visible{opacity:1;transform:translateX(0);}
nav{position:fixed;top:0;left:0;right:0;z-index:1000;padding:20px 48px;display:flex;justify-content:space-between;align-items:center;background:linear-gradient(180deg,rgba(13,5,0,.92) 0%,transparent 100%);backdrop-filter:blur(2px);}
.nav-logo{font-family:var(--fd);font-size:20px;letter-spacing:4px;background:var(--grad-sunset);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.nav-links{display:flex;gap:28px;list-style:none;}
.nav-links a{font-size:10px;font-weight:600;letter-spacing:3px;text-transform:uppercase;color:rgba(255,248,240,.5);text-decoration:none;transition:color .3s;}
.nav-links a:hover{color:var(--sun);}
#hero{min-height:100vh;background:var(--grad-hero);position:relative;display:flex;align-items:center;overflow:hidden;}
.hero-sun{position:absolute;bottom:-180px;left:50%;transform:translateX(-50%);width:600px;height:600px;background:radial-gradient(circle,#FFB347 0%,#FF8C42 30%,#FF6B9D 60%,transparent 75%);opacity:.35;border-radius:50%;animation:psun 6s ease-in-out infinite;}
@keyframes psun{0%,100%{transform:translateX(-50%) scale(1);opacity:.35;}50%{transform:translateX(-50%) scale(1.08);opacity:.45;}}
.hero-hor{position:absolute;bottom:0;left:0;right:0;height:3px;background:linear-gradient(90deg,transparent,var(--sun),var(--pink),var(--violet),transparent);background-size:200%;animation:shim 3s linear infinite;}
@keyframes shim{0%{background-position:-200%;}100%{background-position:200%;}}
.orb{position:absolute;border-radius:50%;filter:blur(60px);pointer-events:none;animation:drift ease-in-out infinite;}
@keyframes drift{0%,100%{transform:translate(0,0);}33%{transform:translate(20px,-30px);}66%{transform:translate(-15px,20px);}}
.hero-content{position:relative;z-index:2;padding:140px 80px 100px;max-width:1100px;margin:0 auto;width:100%;}
.hero-ey{font-size:11px;font-weight:600;letter-spacing:5px;text-transform:uppercase;color:var(--sun);margin-bottom:24px;opacity:0;animation:fsu .8s .3s forwards;}
.hero-name{font-family:var(--fd);font-size:clamp(72px,10vw,130px);line-height:.9;letter-spacing:4px;color:var(--white);margin-bottom:8px;opacity:0;animation:fsu .9s .5s forwards;}
.hero-name span{display:block;background:var(--grad-sunset);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.hero-tag{font-family:var(--fs);font-style:italic;font-size:clamp(18px,3vw,28px);color:rgba(255,248,240,.7);margin-top:20px;margin-bottom:40px;max-width:560px;line-height:1.4;opacity:0;animation:fsu 1s .7s forwards;}
.hero-ctas{display:flex;gap:16px;flex-wrap:wrap;opacity:0;animation:fsu 1s .9s forwards;}
.btn{display:inline-block;padding:14px 32px;font-size:11px;font-weight:700;letter-spacing:3px;text-transform:uppercase;text-decoration:none;transition:all .3s;position:relative;overflow:hidden;}
.btn-p{background:var(--grad-sunset);color:var(--black);}
.btn-p:hover{transform:translateY(-2px);box-shadow:0 12px 40px rgba(255,107,157,.4);}
.btn-o{border:1.5px solid rgba(255,179,71,.5);color:var(--sun);}
.btn-o:hover{border-color:var(--sun);background:rgba(255,179,71,.08);transform:translateY(-2px);}
.hero-sc{position:absolute;bottom:40px;left:80px;display:flex;align-items:center;gap:12px;opacity:0;animation:fsu 1s 1.2s forwards;}
.sc-line{width:40px;height:1px;background:var(--sun);position:relative;overflow:hidden;}
.sc-line::after{content:'';position:absolute;top:0;width:100%;height:100%;background:white;animation:sl 1.5s ease-in-out infinite;}
@keyframes sl{0%{transform:translateX(-100%);}100%{transform:translateX(100%);}}
.sc-txt{font-size:9px;letter-spacing:4px;text-transform:uppercase;color:rgba(255,248,240,.35);}
.hero-stats{position:absolute;right:80px;bottom:80px;display:flex;flex-direction:column;gap:20px;opacity:0;animation:fsu 1s 1s forwards;text-align:right;}
.hs-num{font-family:var(--fd);font-size:42px;line-height:1;background:var(--grad-sunset);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.hs-lab{font-size:9px;letter-spacing:3px;text-transform:uppercase;color:rgba(255,248,240,.35);}
@keyframes fsu{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}
section{padding:100px 80px;max-width:1200px;margin:0 auto;}
.sec-lab{font-size:10px;font-weight:700;letter-spacing:5px;text-transform:uppercase;color:var(--gold);margin-bottom:16px;display:flex;align-items:center;gap:12px;}
.sec-lab::after{content:'';flex:1;max-width:60px;height:1px;background:var(--gold);opacity:.4;}
.sec-h{font-family:var(--fd);font-size:clamp(48px,6vw,80px);letter-spacing:2px;line-height:.95;color:var(--white);margin-bottom:60px;}
.sec-h em{font-style:normal;background:var(--grad-sunset);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
/* ABOUT */
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;padding:0 80px;max-width:1200px;margin:0 auto;}
.about-vis{position:relative;height:480px;}
.ab-big{position:absolute;top:0;left:0;width:75%;height:85%;background:linear-gradient(135deg,rgba(255,179,71,.15) 0%,rgba(199,125,255,.1) 100%);border:1px solid rgba(255,179,71,.2);display:flex;align-items:center;justify-content:center;font-size:100px;transition:transform .4s;}
.ab-big:hover{transform:scale(1.02);}
.ab-sm{position:absolute;bottom:0;right:0;width:55%;padding:28px;background:linear-gradient(135deg,rgba(255,107,157,.15) 0%,rgba(199,125,255,.12) 100%);border:1px solid rgba(255,107,157,.25);}
.ab-sm-lab{font-size:9px;letter-spacing:3px;text-transform:uppercase;color:var(--pink);margin-bottom:8px;}
.ab-sm-val{font-family:var(--fd);font-size:36px;color:var(--white);}
.ab-sm-sub{font-size:12px;color:rgba(255,248,240,.35);margin-top:4px;letter-spacing:1px;text-transform:uppercase;}
.ab-body{font-size:16px;line-height:1.75;color:rgba(255,248,240,.7);margin-bottom:32px;font-weight:300;}
.ab-vals{display:flex;flex-direction:column;gap:12px;}
.val-item{display:flex;align-items:center;gap:14px;font-size:13px;font-weight:600;letter-spacing:1px;text-transform:uppercase;color:var(--white);}
.vdot{width:8px;height:8px;border-radius:50%;flex-shrink:0;}
.ds{background:var(--sun);box-shadow:0 0 12px var(--sun);}
.dp{background:var(--pink);box-shadow:0 0 12px var(--pink);}
.dv{background:var(--violet);box-shadow:0 0 12px var(--violet);}
/* SKILLS */
.skills-split{display:grid;grid-template-columns:1fr 1fr;gap:3px;}
.sk-panel{padding:48px;background:rgba(255,179,71,.03);border:1px solid rgba(255,179,71,.08);transition:all .4s;position:relative;overflow:hidden;}
.sk-panel::before{content:'';position:absolute;top:0;left:0;width:3px;height:0;background:var(--grad-sunset);transition:height .6s;}
.sk-panel:hover::before{height:100%;}
.sk-panel:hover{background:rgba(255,179,71,.06);}
.sk-panel-t{font-family:var(--fd);font-size:28px;letter-spacing:3px;color:var(--sun);margin-bottom:28px;}
.sk-tags{display:flex;flex-wrap:wrap;gap:10px;}
.sk{display:inline-block;padding:8px 16px;border:1px solid rgba(255,179,71,.25);color:rgba(255,248,240,.75);font-size:12px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;transition:all .25s;background:rgba(255,179,71,.04);}
.sk:hover{border-color:var(--pink);color:var(--white);background:rgba(255,107,157,.1);transform:translateY(-2px);box-shadow:0 6px 20px rgba(255,107,157,.15);}
/* PROJECTS */
.proj-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:3px;}
.proj-card{padding:36px 32px;background:rgba(255,179,71,.03);border:1px solid rgba(255,179,71,.08);transition:all .4s;position:relative;overflow:hidden;}
.proj-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--grad-sunset);transform:scaleX(0);transform-origin:left;transition:transform .5s;}
.proj-card:hover::before{transform:scaleX(1);}
.proj-card:hover{background:rgba(255,179,71,.06);transform:translateY(-4px);border-color:rgba(255,179,71,.2);box-shadow:0 20px 60px rgba(255,107,157,.08);}
.proj-hd{display:flex;align-items:flex-start;gap:14px;margin-bottom:16px;}
.proj-ico{font-size:28px;flex-shrink:0;margin-top:2px;}
.proj-src{font-size:10px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--gold);margin-bottom:3px;}
.proj-yr{font-size:10px;letter-spacing:2px;color:rgba(255,248,240,.3);text-transform:uppercase;}
.proj-t{font-family:var(--fd);font-size:20px;letter-spacing:1px;color:var(--white);margin-bottom:12px;line-height:1.2;}
.proj-d{font-size:13px;line-height:1.8;color:rgba(255,248,240,.55);font-weight:300;margin-bottom:16px;}
/* TIMELINE */
.timeline{display:flex;flex-direction:column;gap:0;}
.tl-item{display:grid;grid-template-columns:180px 1px 1fr;gap:0 40px;opacity:0;transform:translateY(30px);transition:opacity .7s ease,transform .7s ease;}
.tl-item.visible{opacity:1;transform:translateY(0);}
.tl-dt{text-align:right;padding:40px 0;}
.tl-dm{font-family:var(--fd);font-size:14px;letter-spacing:2px;color:var(--sun);line-height:1.4;}
.tl-ds{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:rgba(255,248,240,.3);margin-top:4px;}
.tl-ln{display:flex;flex-direction:column;align-items:center;}
.tl-dot{width:12px;height:12px;border-radius:50%;border:2px solid var(--sun);background:var(--black);flex-shrink:0;margin-top:46px;position:relative;z-index:2;transition:all .3s;}
.tl-item:hover .tl-dot{background:var(--sun);box-shadow:0 0 16px var(--sun);}
.tl-vl{flex:1;width:1px;background:linear-gradient(180deg,rgba(255,179,71,.3) 0%,transparent 100%);}
.gap-item .tl-dot{border-color:rgba(255,248,240,.2);}
.tl-card{padding:32px 40px;background:rgba(255,179,71,.03);border:1px solid rgba(255,179,71,.08);margin:12px 0;transition:all .3s;}
.tl-item:hover .tl-card{border-color:rgba(255,179,71,.25);}
.tl-card.gap-card{border-style:dashed;border-color:rgba(255,248,240,.07);background:transparent;}
.tl-badge{display:inline-block;font-size:9px;font-weight:700;letter-spacing:3px;text-transform:uppercase;padding:4px 12px;margin-bottom:12px;}
.b-act{background:rgba(255,157,193,.2);color:var(--blush);border:1px solid rgba(255,157,193,.3);}
.b-done{background:rgba(255,179,71,.15);color:var(--sun);border:1px solid rgba(255,179,71,.25);}
.b-gap{background:rgba(255,248,240,.05);color:rgba(255,248,240,.3);border:1px solid rgba(255,248,240,.1);}
.tl-org{font-size:10px;font-weight:700;letter-spacing:3px;text-transform:uppercase;color:var(--gold);margin-bottom:6px;}
.tl-role{font-family:var(--fd);font-size:30px;letter-spacing:2px;color:var(--white);margin-bottom:14px;line-height:1;}
.tl-desc{font-size:14px;line-height:1.8;color:rgba(255,248,240,.6);font-weight:300;}
.tl-gap-note{font-family:var(--fs);font-style:italic;font-size:16px;color:rgba(255,248,240,.4);line-height:1.7;}
.tl-tags{display:flex;flex-wrap:wrap;gap:6px;margin-top:14px;}
.tag{font-size:9px;font-weight:700;letter-spacing:2px;text-transform:uppercase;padding:4px 10px;border:1px solid rgba(255,179,71,.2);color:rgba(255,248,240,.45);transition:all .2s;}
.tl-item:hover .tag,.proj-card:hover .tag{border-color:rgba(255,179,71,.4);color:var(--sun);}
/* EDUCATION */
.edu-split{display:grid;grid-template-columns:1fr 1fr;gap:3px;}
.edu-card{padding:52px;background:rgba(255,179,71,.03);border:1px solid rgba(255,179,71,.08);position:relative;overflow:hidden;transition:all .4s;}
.edu-card::before{content:'';position:absolute;bottom:0;left:0;right:0;height:3px;background:var(--grad-sunset);transform:scaleX(0);transform-origin:left;transition:transform .5s;}
.edu-card:hover::before{transform:scaleX(1);}
.edu-card:hover{background:rgba(255,179,71,.06);}
.edu-ico{font-size:40px;margin-bottom:24px;display:block;}
.edu-deg{font-family:var(--fd);font-size:24px;letter-spacing:2px;color:var(--white);line-height:1.2;margin-bottom:8px;}
.edu-sch{font-size:11px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--gold);margin-bottom:4px;}
.edu-yr{font-size:11px;color:rgba(255,248,240,.3);letter-spacing:2px;text-transform:uppercase;margin-bottom:18px;}
.edu-det{font-size:13px;line-height:1.8;color:rgba(255,248,240,.55);font-weight:300;margin-bottom:18px;}
.edu-pill{display:inline-flex;align-items:center;gap:8px;padding:8px 18px;background:linear-gradient(135deg,rgba(255,179,71,.15),rgba(255,107,157,.15));border:1px solid rgba(255,179,71,.25);font-size:10px;font-weight:700;letter-spacing:2px;text-transform:uppercase;color:var(--sun);}
/* ACHIEVEMENTS */
.ach-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:3px;}
.ach-card{padding:40px 28px;background:rgba(255,179,71,.03);border:1px solid rgba(255,179,71,.08);text-align:center;transition:all .4s;position:relative;overflow:hidden;}
.ach-card:hover{background:rgba(255,179,71,.07);transform:translateY(-6px);border-color:rgba(255,179,71,.25);box-shadow:0 20px 60px rgba(255,107,157,.1);}
.ach-card.locked{opacity:.45;}
.ach-card.locked:hover{opacity:.65;transform:none;}
.ach-glow{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:80px;height:80px;background:radial-gradient(circle,rgba(255,179,71,.15) 0%,transparent 70%);border-radius:50%;transition:all .4s;}
.ach-card:hover .ach-glow{width:160px;height:160px;}
.ach-em{font-size:34px;margin-bottom:14px;display:block;position:relative;z-index:1;}
.ach-n{font-family:var(--fd);font-size:17px;letter-spacing:2px;color:var(--white);margin-bottom:8px;line-height:1.2;position:relative;z-index:1;}
.ach-d{font-size:12px;color:rgba(255,248,240,.4);line-height:1.6;position:relative;z-index:1;}
.ach-lock{display:inline-block;margin-top:10px;font-size:9px;font-weight:700;letter-spacing:3px;text-transform:uppercase;color:var(--pink);border:1px solid rgba(255,107,157,.3);padding:3px 10px;}
/* LANGUAGES */
.lang-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:3px;}
.lang-card{padding:40px 20px;text-align:center;background:rgba(255,179,71,.03);border:1px solid rgba(255,179,71,.08);transition:all .4s;}
.lang-card:hover{background:rgba(255,179,71,.07);border-color:rgba(255,179,71,.2);transform:translateY(-4px);}
.lang-fl{font-size:36px;margin-bottom:12px;display:block;}
.lang-n{font-family:var(--fd);font-size:22px;letter-spacing:3px;color:var(--white);margin-bottom:6px;}
.lang-lv{font-size:9px;font-weight:700;letter-spacing:4px;text-transform:uppercase;color:var(--gold);}
/* CONTACT */
#contact{padding:120px 80px;background:linear-gradient(180deg,#1a0800 0%,#0d0500 100%);text-align:center;position:relative;overflow:hidden;max-width:100%;}
.ct-sun{position:absolute;bottom:-200px;left:50%;transform:translateX(-50%);width:700px;height:700px;background:radial-gradient(circle,rgba(255,140,66,.18) 0%,rgba(255,107,157,.08) 40%,transparent 65%);border-radius:50%;pointer-events:none;}
.ct-ey{font-size:10px;letter-spacing:5px;text-transform:uppercase;color:var(--gold);margin-bottom:20px;position:relative;z-index:1;}
.ct-h{font-family:var(--fd);font-size:clamp(60px,8vw,110px);letter-spacing:4px;line-height:.95;position:relative;z-index:1;margin-bottom:16px;}
.ct-h span{background:var(--grad-sunset);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.ct-sub{font-size:15px;color:rgba(255,248,240,.4);margin-bottom:48px;font-weight:300;position:relative;z-index:1;}
.ct-links{display:flex;justify-content:center;gap:20px;flex-wrap:wrap;position:relative;z-index:1;}
.footer-note{margin-top:80px;font-size:10px;letter-spacing:3px;color:rgba(255,248,240,.13);text-transform:uppercase;}
@media(max-width:900px){
  nav{padding:20px 24px;}.nav-links{display:none;}
  .hero-content{padding:140px 24px 100px;}.hero-stats{display:none;}.hero-sc{left:24px;}
  section{padding:80px 24px;}
  .about-grid,.skills-split,.edu-split{grid-template-columns:1fr;}.about-vis{height:260px;}
  .proj-grid,.ach-grid{grid-template-columns:repeat(2,1fr);}
  .lang-grid{grid-template-columns:repeat(2,1fr);}
  .tl-item{grid-template-columns:90px 1px 1fr;gap:0 16px;}.tl-role{font-size:22px;}
  #contact{padding:80px 24px;}.about-grid{padding:0 24px;}
}
</style>
</head>
<body>
<div id="cur"></div><div id="cur-r"></div>
<nav>
  <div class="nav-logo">PYR</div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#education">Education</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<div id="hero">
  <div class="orb" style="width:400px;height:400px;background:rgba(255,107,157,.12);top:-100px;right:-100px;animation-duration:8s;"></div>
  <div class="orb" style="width:300px;height:300px;background:rgba(255,179,71,.1);bottom:100px;left:-50px;animation-duration:10s;animation-delay:2s;"></div>
  <div class="hero-sun"></div><div class="hero-hor"></div>
  <div class="hero-content">
    <div class="hero-ey">Marketing &amp; Communications Professional &middot; London, UK</div>
    <div class="hero-name">Pooja<br><span>Yadav Rajaram</span></div>
    <div class="hero-tag">Engineer-turned-storyteller. I bring analytical rigour and creative conviction to every brief.</div>
    <div class="hero-ctas">
      <a href="mailto:r.poojayadav@hotmail.com" class="btn btn-p">Get In Touch</a>
      <a href="https://linkedin.com/in/poojyadv" target="_blank" class="btn btn-o">LinkedIn &rarr;</a>
    </div>
  </div>
  <div class="hero-sc"><div class="sc-line"></div><span class="sc-txt">Scroll to explore</span></div>
  <div class="hero-stats">
    <div><div class="hs-num">10+</div><div class="hs-lab">UK Publications<br>Secured</div></div>
    <div><div class="hs-num">300+</div><div class="hs-lab">Media Contacts<br>Reached</div></div>
    <div><div class="hs-num">4</div><div class="hs-lab">Languages<br>Spoken</div></div>
  </div>
</div>

<!-- ABOUT -->
<div id="about" style="background:linear-gradient(180deg,var(--black) 0%,#1a0800 100%);padding:100px 0;">
  <div class="about-grid">
    <div class="about-vis reveal-l">
      <div class="ab-big">&#127749;</div>
      <div class="ab-sm">
        <div class="ab-sm-lab">Right to Work</div>
        <div class="ab-sm-val">FLR-M</div>
        <div class="ab-sm-sub">Valid until Jul 2028 &middot; London NW6</div>
      </div>
    </div>
    <div class="reveal-r">
      <div class="sec-lab">// 001 &mdash; About Me</div>
      <p class="ab-body">I started as a mechanical engineer and discovered my true calling in marketing and communications &mdash; the place where data meets story. That combination is rare, and it is what I bring to every role.<br><br>I have worked across AI sustainability tech, B2B industrial PR, luxury lifestyle brands, and financial services. I am resilient by nature &mdash; I have built my career across two countries, adapted constantly, and always come back with more to give.</p>
      <div class="ab-vals">
        <div class="val-item"><div class="vdot ds"></div>Resilient &mdash; setbacks become springboards</div>
        <div class="val-item"><div class="vdot dp"></div>Dedicated &mdash; I give 100% to every brief</div>
        <div class="val-item"><div class="vdot dv"></div>Always improving &mdash; growth is non-negotiable</div>
      </div>
    </div>
  </div>
</div>

<!-- SKILLS -->
<section id="skills" style="background:var(--black);">
  <div class="reveal">
    <div class="sec-lab">// 002 &mdash; Skill Tree</div>
    <h2 class="sec-h">What I<br><em>Bring</em></h2>
  </div>
  <div class="skills-split reveal">
    <div class="sk-panel">
      <div class="sk-panel-t">Marketing &amp; PR</div>
      <div class="sk-tags">
        <span class="sk">Media Relations</span><span class="sk">Content Creation</span>
        <span class="sk">Social Media Strategy</span><span class="sk">Stakeholder Comms</span>
        <span class="sk">Campaign Analytics</span><span class="sk">B2B SaaS Marketing</span>
        <span class="sk">Thought Leadership</span><span class="sk">Press Release Writing</span>
        <span class="sk">Brand Communications</span><span class="sk">A/B Testing</span>
        <span class="sk">UX Research</span><span class="sk">Email Marketing</span>
      </div>
    </div>
    <div class="sk-panel">
      <div class="sk-panel-t">Tools &amp; Platforms</div>
      <div class="sk-tags">
        <span class="sk">HubSpot CRM</span><span class="sk">Canva</span>
        <span class="sk">Adobe Photoshop</span><span class="sk">Adobe Illustrator</span>
        <span class="sk">ASANA</span><span class="sk">Agility PR</span>
        <span class="sk">LinkedIn Campaign Manager</span><span class="sk">Instagram Insights</span>
        <span class="sk">TikTok Analytics</span><span class="sk">SPSS</span>
        <span class="sk">Google Workspace</span><span class="sk">Python (Beginner)</span>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects" style="background:linear-gradient(180deg,#0d0500 0%,#1a0800 100%);">
  <div class="reveal">
    <div class="sec-lab">// 003 &mdash; Project Showcase</div>
    <h2 class="sec-h">Work I've<br><em>Created</em></h2>
  </div>
  <div class="proj-grid reveal">
    <div class="proj-card">
      <div class="proj-hd"><span class="proj-ico">&#128202;</span><div><div class="proj-src">MSc Dissertation &middot; Univ. of Stirling</div><div class="proj-yr">2023</div></div></div>
      <h3 class="proj-t">SLB Rebranding: Stakeholder Reactions on Social Media</h3>
      <p class="proj-d">Analysed public social media reactions to SLB&apos;s (formerly Schlumberger) corporate rebranding. Uncovered the tension between stakeholder expectations of innovation versus brand heritage. Mapped digital engagement metrics and sentiment patterns to draw strategic communications insights.</p>
      <div class="tl-tags"><span class="tag">Brand Strategy</span><span class="tag">Social Listening</span><span class="tag">Sentiment Analysis</span><span class="tag">Stakeholder Research</span></div>
    </div>
    <div class="proj-card">
      <div class="proj-hd"><span class="proj-ico">&#128240;</span><div><div class="proj-src">MSc &middot; Media Relations &amp; Production</div><div class="proj-yr">2023</div></div></div>
      <h3 class="proj-t">Red Bull vs Mercedes: Crisis PR Framing After Silverstone 2021</h3>
      <p class="proj-d">Comparative analysis of how Red Bull and Mercedes framed their official statements following the controversial Silverstone collision. Examined how each brand managed narrative, audience perception, and reputation risk using advanced media framing techniques.</p>
      <div class="tl-tags"><span class="tag">Crisis PR</span><span class="tag">Media Framing</span><span class="tag">Narrative Analysis</span><span class="tag">Sports Comms</span></div>
    </div>
    <div class="proj-card">
      <div class="proj-hd"><span class="proj-ico">&#127908;</span><div><div class="proj-src">MSc Live Simulation &middot; Media Relations</div><div class="proj-yr">2023</div></div></div>
      <h3 class="proj-t">Live Press Conference Simulation &mdash; Student President</h3>
      <p class="proj-d">Acted as student president in a live press conference simulation. Praised for clear, confident handling of press Q&amp;A under pressure. Demonstrated ability to stay on-message, manage difficult questions, and maintain composure in a high-stakes scenario.</p>
      <div class="tl-tags"><span class="tag">Spokesperson Training</span><span class="tag">Media Relations</span><span class="tag">Live Comms</span></div>
    </div>
    <div class="proj-card">
      <div class="proj-hd"><span class="proj-ico">&#128187;</span><div><div class="proj-src">MSc &middot; Digital Media Strategy</div><div class="proj-yr">2022&ndash;23</div></div></div>
      <h3 class="proj-t">UX Research &amp; Email Marketing Campaign</h3>
      <p class="proj-d">Conducted user interviews and journey mapping to inform an email marketing campaign. Created audience-segmented newsletters and applied A/B testing to subject lines and calls to action, tracking open and click-through rates to optimise performance.</p>
      <div class="tl-tags"><span class="tag">UX Research</span><span class="tag">Email Marketing</span><span class="tag">A/B Testing</span><span class="tag">User Interviews</span></div>
    </div>
    <div class="proj-card">
      <div class="proj-hd"><span class="proj-ico">&#128203;</span><div><div class="proj-src">MSc &middot; Research Methods</div><div class="proj-yr">2022</div></div></div>
      <h3 class="proj-t">Public Criticism as a PR Tool: Research Paper</h3>
      <p class="proj-d">Authored a paper examining how public criticism functions as an unconventional form of public relations. Argued that strategically managed criticism can strengthen audience engagement and build authenticity. Proposed a mixed-methods research methodology.</p>
      <div class="tl-tags"><span class="tag">Academic Research</span><span class="tag">PR Theory</span><span class="tag">Audience Engagement</span></div>
    </div>
    <div class="proj-card">
      <div class="proj-hd"><span class="proj-ico">&#128295;</span><div><div class="proj-src">B.Tech Final Year &middot; Karunya Institute</div><div class="proj-yr">2021</div></div></div>
      <h3 class="proj-t">100K RPM Spindle Design &amp; Engineering</h3>
      <p class="proj-d">Designed and developed a high-speed 100K RPM spindle for precision manufacturing. Used CAD for modelling, logged dimensional errors meticulously, and produced comprehensive technical reports &mdash; demonstrating the analytical precision I bring to every project.</p>
      <div class="tl-tags"><span class="tag">CAD Design</span><span class="tag">Technical Reporting</span><span class="tag">Data Logging</span></div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience" style="background:linear-gradient(180deg,var(--black) 0%,#1a0800 100%);">
  <div class="reveal">
    <div class="sec-lab">// 004 &mdash; Quest Log</div>
    <h2 class="sec-h">The<br><em>Journey</em></h2>
  </div>
  <div class="timeline">
    <div class="tl-item">
      <div class="tl-dt"><div class="tl-dm">OCT 2025<br>&rarr; NOW</div><div class="tl-ds">London</div></div>
      <div class="tl-ln"><div class="tl-dot"></div><div class="tl-vl"></div></div>
      <div class="tl-card"><span class="tl-badge b-act">&#9654; Active</span><div class="tl-org">Urban Baristas</div><div class="tl-role">Barista &amp; Operations</div><div class="tl-desc">Maintaining financial independence while actively pursuing marketing roles. High-volume customer communication, team training, and workflow improvement &mdash; building the discipline and people skills that translate into fast-paced marketing teams.</div><div class="tl-tags"><span class="tag">Customer Comms</span><span class="tag">Team Training</span><span class="tag">Operations</span></div></div>
    </div>
    <div class="tl-item">
      <div class="tl-dt"><div class="tl-dm">APR&ndash;MAY<br>2025</div><div class="tl-ds">London &middot; Contract</div></div>
      <div class="tl-ln"><div class="tl-dot"></div><div class="tl-vl"></div></div>
      <div class="tl-card"><span class="tl-badge b-done">&#10003; Complete</span><div class="tl-org">Recycleye &mdash; AI Sustainability SaaS</div><div class="tl-role">SDR &amp; Marketing Support</div><div class="tl-desc">Supported lead generation for an AI-powered waste sorting platform using HubSpot CRM. Researched and qualified B2B prospects across sustainability tech. Planned and executed Open Day marketing communications &mdash; event promotion, stakeholder engagement, and campaign tracking for AI/robotics positioning.</div><div class="tl-tags"><span class="tag">HubSpot CRM</span><span class="tag">B2B SaaS</span><span class="tag">Lead Gen</span><span class="tag">AI Tech</span><span class="tag">Event Marketing</span></div></div>
    </div>
    <div class="tl-item">
      <div class="tl-dt"><div class="tl-dm">FEB&ndash;MAR<br>2025</div><div class="tl-ds">London</div></div>
      <div class="tl-ln"><div class="tl-dot"></div><div class="tl-vl"></div></div>
      <div class="tl-card"><span class="tl-badge b-done">&#10003; Complete</span><div class="tl-org">ThoughtSpark &mdash; Industrial B2B PR</div><div class="tl-role">PR Account Executive</div><div class="tl-desc">Managed B2B communications for industrial technology, consulting, and financial services clients. Developed thought leadership content securing coverage in 10+ leading UK industrial publications. Outreached 300+ media contacts for Hannover Messe campaign. Managed LinkedIn scheduling and reporting via ASANA.</div><div class="tl-tags"><span class="tag">Thought Leadership</span><span class="tag">Media Relations</span><span class="tag">ASANA</span><span class="tag">Industrial PR</span></div></div>
    </div>
    <div class="tl-item gap-item">
      <div class="tl-dt"><div class="tl-dm">AUG 2024<br>&rarr; JAN 2025</div><div class="tl-ds">Leeds</div></div>
      <div class="tl-ln"><div class="tl-dot"></div><div class="tl-vl"></div></div>
      <div class="tl-card gap-card"><span class="tl-badge b-gap">Side Quest</span><div class="tl-org">University of Leeds</div><div class="tl-role">Barista / Catering</div><div class="tl-gap-note">Relocated to Leeds for personal reasons while maintaining financial stability. Continued building my PR portfolio and applying for marketing roles throughout this period.</div></div>
    </div>
    <div class="tl-item">
      <div class="tl-dt"><div class="tl-dm">JUN&ndash;SEP<br>2024</div><div class="tl-ds">Leeds</div></div>
      <div class="tl-ln"><div class="tl-dot"></div><div class="tl-vl"></div></div>
      <div class="tl-card"><span class="tl-badge b-done">&#10003; Complete</span><div class="tl-org">CHIQIO &mdash; Luxury Lifestyle Brand</div><div class="tl-role">PR &amp; Marketing Intern</div><div class="tl-desc">Managed social media campaigns across Instagram, TikTok, and blog platforms. Conducted competitor analysis, built journalist databases, tracked campaign metrics, and prepared performance reports using analytics tools.</div><div class="tl-tags"><span class="tag">Instagram / TikTok</span><span class="tag">Market Research</span><span class="tag">Analytics</span><span class="tag">Media Outreach</span></div></div>
    </div>
    <div class="tl-item gap-item">
      <div class="tl-dt"><div class="tl-dm">JUL&ndash;SEP<br>2023</div><div class="tl-ds">Stirling</div></div>
      <div class="tl-ln"><div class="tl-dot"></div><div class="tl-vl"></div></div>
      <div class="tl-card gap-card"><span class="tl-badge b-gap">Side Quest</span><div class="tl-org">Homes for Students</div><div class="tl-role">Student Warden</div><div class="tl-gap-note">Immediately post-graduation, took a warden role to manage finances during relocation to London. Handled crisis communication and incident reporting &mdash; skills that feed directly into stakeholder management.</div></div>
    </div>
    <div class="tl-item">
      <div class="tl-dt"><div class="tl-dm">JAN&ndash;FEB<br>2022</div><div class="tl-ds">Bangalore</div></div>
      <div class="tl-ln"><div class="tl-dot"></div></div>
      <div class="tl-card"><span class="tl-badge b-done">&#10003; Complete</span><div class="tl-org">Pepper Interactive Communications</div><div class="tl-role">PR &amp; Marketing Assistant</div><div class="tl-desc">Supported marketing communications for major clients across healthcare, automotive, and entertainment tech. Drafted press releases, articles, and digital marketing content. Conducted media monitoring and industry research.</div><div class="tl-tags"><span class="tag">Press Releases</span><span class="tag">Multi-sector PR</span><span class="tag">Media Monitoring</span></div></div>
    </div>
  </div>
</section>

<!-- EDUCATION -->
<section id="education" style="background:var(--black);">
  <div class="reveal">
    <div class="sec-lab">// 005 &mdash; Skill Academies</div>
    <h2 class="sec-h">Where I<br><em>Learned</em></h2>
  </div>
  <div class="edu-split reveal">
    <div class="edu-card">
      <span class="edu-ico">&#127757;</span>
      <div class="edu-deg">MSC Strategic Communication &amp; Public Relations</div>
      <div class="edu-sch">University of Stirling &amp; Universitat Pompeu Fabra</div>
      <div class="edu-yr">Sep 2022 &rarr; Nov 2023 &middot; Scotland &amp; Barcelona</div>
      <div class="edu-det">Joint international degree. Thesis: stakeholder reactions to corporate rebranding in energy and financial sectors. Key modules: Strategic Marketing &middot; Digital Media Strategy &middot; Campaign Analytics &middot; Brand Management &middot; Public Affairs &middot; UX &amp; Email Marketing &middot; A/B Testing.</div>
      <div class="edu-pill">Research &amp; Evaluation: Merit (69%) &middot; Dissertation: Pass (57%)</div>
    </div>
    <div class="edu-card">
      <span class="edu-ico">&#9881;&#65039;</span>
      <div class="edu-deg">B.Tech Mechanical Engineering</div>
      <div class="edu-sch">Karunya Institute of Technology &amp; Sciences</div>
      <div class="edu-yr">Jun 2017 &rarr; May 2021 &middot; Coimbatore, India</div>
      <div class="edu-det">Technical foundation that sets me apart &mdash; engineering thinking applied to marketing problems. Strong analytical capabilities and natural fluency with SaaS platforms. Highlights: 100K RPM spindle design &middot; Python Programming &middot; ML &amp; Data Analytics &middot; 3rd place RCDC 2019 (20 teams nationally).</div>
      <div class="edu-pill">&#127942; First Class &middot; CGPA 7.04 / 10</div>
    </div>
  </div>
</section>

<!-- ACHIEVEMENTS -->
<section id="achievements" style="background:linear-gradient(180deg,var(--black) 0%,#1a0800 100%);">
  <div class="reveal">
    <div class="sec-lab">// 006 &mdash; Achievements</div>
    <h2 class="sec-h">Unlocked<br><em>&amp; Unlocking</em></h2>
  </div>
  <div class="ach-grid reveal">
    <div class="ach-card"><div class="ach-glow"></div><span class="ach-em">&#128225;</span><div class="ach-n">10+ UK Publications</div><div class="ach-d">Coverage across leading UK industrial publications during ThoughtSpark campaign</div></div>
    <div class="ach-card"><div class="ach-glow"></div><span class="ach-em">&#127950;</span><div class="ach-n">RCDC 2019 &mdash; 3rd Place</div><div class="ach-d">National rally car design challenge &middot; 3rd of 20 teams across India</div></div>
    <div class="ach-card"><div class="ach-glow"></div><span class="ach-em">&#128013;</span><div class="ach-n">Python Programming</div><div class="ach-d">Certified via UST &middot; Data manipulation &amp; basic automation</div></div>
    <div class="ach-card"><div class="ach-glow"></div><span class="ach-em">&#127757;</span><div class="ach-n">International MSc</div><div class="ach-d">Joint degree across Scotland &amp; Barcelona &middot; Research module: Merit (69%)</div></div>
    <div class="ach-card locked"><div class="ach-glow"></div><span class="ach-em">&#128295;</span><div class="ach-n">HubSpot Marketing Cert</div><div class="ach-d">CRM &amp; inbound marketing mastery</div><div class="ach-lock">&#8987; In Progress</div></div>
    <div class="ach-card locked"><div class="ach-glow"></div><span class="ach-em">&#128200;</span><div class="ach-n">Google Analytics Cert</div><div class="ach-d">Advanced marketing analytics</div><div class="ach-lock">&#8987; In Progress</div></div>
  </div>
</section>

<!-- LANGUAGES -->
<section style="background:var(--black);padding-top:40px;">
  <div class="reveal">
    <div class="sec-lab">// 007 &mdash; Languages</div>
    <h2 class="sec-h">How I<br><em>Connect</em></h2>
  </div>
  <div class="lang-grid reveal">
    <div class="lang-card"><span class="lang-fl">&#127468;&#127463;</span><div class="lang-n">English</div><div class="lang-lv">Fluent</div></div>
    <div class="lang-card"><span class="lang-fl">&#127470;&#127475;</span><div class="lang-n">Tamil</div><div class="lang-lv">Fluent</div></div>
    <div class="lang-card"><span class="lang-fl">&#127466;&#127480;</span><div class="lang-n">Spanish</div><div class="lang-lv">Beginner</div></div>
    <div class="lang-card"><span class="lang-fl">&#127472;&#127479;</span><div class="lang-n">Korean</div><div class="lang-lv">Beginner</div></div>
  </div>
</section>

<!-- CONTACT -->
<div id="contact">
  <div class="ct-sun"></div>
  <div class="reveal">
    <div class="ct-ey">// 008 &mdash; Let's Work Together</div>
    <h2 class="ct-h"><span>Let's<br>Talk.</span></h2>
    <p class="ct-sub">Based in London NW6 &middot; Available immediately &middot; Right to work until Jul 2028</p>
    <div class="ct-links">
      <a href="mailto:r.poojayadav@hotmail.com" class="btn btn-p">r.poojayadav@hotmail.com</a>
      <a href="https://linkedin.com/in/poojyadv" target="_blank" class="btn btn-o">LinkedIn &rarr;</a>
      <a href="tel:07867212270" class="btn btn-o">07867 212 270</a>
    </div>
    <p class="footer-note">Pooja Yadav Rajaram &middot; Portfolio 2025 &middot; Built with intention.</p>
  </div>
</div>

<script>
const cur=document.getElementById('cur'),curR=document.getElementById('cur-r');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;cur.style.left=mx+'px';cur.style.top=my+'px';});
(function loop(){rx+=(mx-rx)*0.12;ry+=(my-ry)*0.12;curR.style.left=rx+'px';curR.style.top=ry+'px';requestAnimationFrame(loop);})();
document.querySelectorAll('a,button').forEach(el=>{
  el.addEventListener('mouseenter',()=>{cur.style.transform='translate(-50%,-50%) scale(1.6)';cur.style.background='var(--sun)';curR.style.width='56px';curR.style.height='56px';});
  el.addEventListener('mouseleave',()=>{cur.style.transform='translate(-50%,-50%)';cur.style.background='var(--pink)';curR.style.width='36px';curR.style.height='36px';});
});
const obs=new IntersectionObserver(entries=>{entries.forEach(e=>{if(e.isIntersecting)e.target.classList.add('visible');});},{threshold:0.1});
document.querySelectorAll('.reveal,.reveal-l,.reveal-r,.tl-item').forEach(el=>obs.observe(el));
document.querySelectorAll('.tl-item').forEach((el,i)=>{el.style.transitionDelay=(i*0.06)+'s';});
window.addEventListener('scroll',()=>{const s=window.scrollY;const sun=document.querySelector('.hero-sun');if(sun)sun.style.transform='translateX(-50%) translateY('+(s*0.3)+'px)';});
</script>
</body>
</html>
