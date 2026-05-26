<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Riccardo's B2B — Sites Web · Paris</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,600&family=DM+Mono:wght@300;400;500&family=Outfit:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#04030a; --bg2:#07060f; --bg3:#0d0c1a;
  --gold:#c8a84b; --gold2:#e8c97a; --gold3:#f5e0a0;
  --gold-dim:rgba(200,168,75,0.07); --gold-border:rgba(200,168,75,0.18);
  --white:#f0ece4; --gray:#9994b0; --gray2:#2a2838;
  --mono:'DM Mono',monospace; --serif:'Cormorant Garamond',Georgia,serif; --sans:'Outfit',sans-serif;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{font-family:var(--sans);background:var(--bg);color:var(--white);overflow-x:hidden;cursor:none}

/* CURSOR */
.cur-dot{position:fixed;width:6px;height:6px;background:var(--gold);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%)}
.cur-ring{position:fixed;width:32px;height:32px;border:1px solid rgba(200,168,75,.4);border-radius:50%;pointer-events:none;z-index:9998;transform:translate(-50%,-50%)}

/* LOADER */
#loader{position:fixed;inset:0;background:var(--bg);z-index:9000;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:16px;transition:opacity 1s,visibility 1s}
#loader.gone{opacity:0;visibility:hidden;pointer-events:none}
.ld-word{font-family:var(--serif);font-size:clamp(2rem,5vw,4rem);font-weight:300;letter-spacing:.15em;color:var(--white)}
.ld-word em{color:var(--gold);font-style:italic}
.ld-bar{width:200px;height:1px;background:var(--gray2);overflow:hidden}
.ld-fill{height:100%;background:linear-gradient(90deg,var(--gold),var(--gold3));width:0;animation:ldfill 1.5s ease .4s forwards}
@keyframes ldfill{to{width:100%}}
.ld-pct{font-family:var(--mono);font-size:.7rem;color:var(--gold);letter-spacing:.1em}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:800;padding:0 64px;height:76px;display:flex;align-items:center;justify-content:space-between;transition:all .5s}
nav.solid{background:rgba(4,3,10,.92);backdrop-filter:blur(24px);border-bottom:1px solid var(--gold-border)}
.n-logo{font-family:var(--serif);font-weight:300;font-size:1.2rem;letter-spacing:.1em;text-decoration:none;color:var(--white);display:flex;align-items:baseline;gap:3px}
.n-logo-r{color:var(--gold);font-style:italic;font-size:1.5rem;line-height:1}
.n-center{display:flex;gap:40px;list-style:none;position:absolute;left:50%;transform:translateX(-50%)}
.n-center a{font-family:var(--mono);font-size:.62rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gray);text-decoration:none;position:relative;transition:color .3s}
.n-center a::after{content:'';position:absolute;bottom:-2px;left:0;width:0;height:1px;background:var(--gold);transition:width .3s}
.n-center a:hover{color:var(--gold)}
.n-center a:hover::after{width:100%}
.n-cta{font-family:var(--mono);font-size:.6rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);text-decoration:none;border:1px solid var(--gold-border);padding:10px 20px;position:relative;overflow:hidden;transition:color .3s}
.n-cta::before{content:'';position:absolute;inset:0;background:var(--gold);transform:scaleX(0);transform-origin:left;transition:transform .4s cubic-bezier(.4,0,.2,1)}
.n-cta:hover{color:var(--bg)}
.n-cta:hover::before{transform:scaleX(1)}
.n-cta span{position:relative;z-index:1}
.hbg{background:none;border:none;cursor:none;padding:6px;display:flex;flex-direction:column;gap:5px}
.hbg span{display:block;width:24px;height:1px;background:var(--white);transition:all .4s cubic-bezier(.4,0,.2,1);transform-origin:center}
.hbg.open span:nth-child(1){transform:translateY(6px) rotate(45deg)}
.hbg.open span:nth-child(2){opacity:0;transform:scaleX(0)}
.hbg.open span:nth-child(3){transform:translateY(-6px) rotate(-45deg)}

/* MENU OVERLAY */
.moverlay{position:fixed;inset:0;background:var(--bg);z-index:700;display:flex;align-items:center;justify-content:center;opacity:0;visibility:hidden;transition:opacity .5s,visibility .5s}
.moverlay.open{opacity:1;visibility:visible}
.mov-links{display:flex;flex-direction:column;gap:8px;text-align:center}
.mov-links a{font-family:var(--serif);font-style:italic;font-size:clamp(2.5rem,5vw,4.5rem);font-weight:300;color:var(--white);text-decoration:none;transition:color .3s}
.mov-links a:hover{color:var(--gold)}
.mov-sub{margin-top:40px;text-align:center;font-family:var(--mono);font-size:.6rem;color:var(--gray);letter-spacing:.15em;text-transform:uppercase}

/* HERO */
.hero{min-height:100vh;position:relative;display:flex;align-items:center;overflow:hidden}
#hcanvas{position:absolute;inset:0;width:100%;height:100%;z-index:0;opacity:.5}
.hero-grid{position:absolute;inset:0;z-index:1;background-image:linear-gradient(rgba(200,168,75,.025) 1px,transparent 1px),linear-gradient(90deg,rgba(200,168,75,.025) 1px,transparent 1px);background-size:80px 80px;mask-image:radial-gradient(ellipse at 40% 50%,black 20%,transparent 70%)}
.hero-vignette{position:absolute;inset:0;z-index:2;background:radial-gradient(ellipse at 25% 50%,transparent 25%,rgba(4,3,10,.75) 65%)}

.hero-content{position:relative;z-index:3;padding:0 64px;width:100%;display:grid;grid-template-columns:1fr 420px;gap:60px;align-items:center;padding-top:76px}

.hc-left{display:flex;flex-direction:column;align-items:flex-start}
.h-tag{display:flex;align-items:center;gap:10px;font-family:var(--mono);font-size:.6rem;letter-spacing:.2em;text-transform:uppercase;color:var(--gold2);margin-bottom:28px;opacity:0;animation:hup .8s ease .4s forwards}
.h-tag-dot{width:4px;height:4px;background:var(--gold2);border-radius:50%;animation:blink 2s infinite;flex-shrink:0}
@keyframes blink{0%,100%{opacity:1}50%{opacity:.2}}
.h-tag-line{width:32px;height:1px;background:var(--gold);opacity:.5;flex-shrink:0}

.h-h1{font-family:var(--serif);font-size:clamp(3rem,5.5vw,6.5rem);font-weight:300;line-height:.97;letter-spacing:-.01em;margin-bottom:28px;opacity:0;animation:hup .9s ease .6s forwards}
.h-h1 .it{font-style:italic;color:var(--gold)}
.h-h1 .out{-webkit-text-stroke:1px rgba(200,168,75,.45);color:transparent;font-style:italic}

.h-desc{font-size:.95rem;font-weight:300;color:var(--gray);line-height:1.85;max-width:460px;margin-bottom:44px;opacity:0;animation:hup .9s ease .8s forwards}
.h-desc strong{color:var(--white);font-weight:500}

.h-actions{display:flex;align-items:center;gap:24px;opacity:0;animation:hup .9s ease 1s forwards}
.btn-gold{display:inline-flex;align-items:center;gap:10px;background:var(--gold);color:var(--bg);font-family:var(--mono);font-size:.62rem;letter-spacing:.15em;text-transform:uppercase;padding:16px 34px;text-decoration:none;position:relative;overflow:hidden;transition:transform .3s}
.btn-gold::before{content:'';position:absolute;inset:0;background:var(--gold3);transform:scaleX(0);transform-origin:left;transition:transform .4s cubic-bezier(.4,0,.2,1)}
.btn-gold:hover{transform:translateY(-3px)}
.btn-gold:hover::before{transform:scaleX(1)}
.btn-gold span{position:relative;z-index:1}
.btn-txt{font-family:var(--mono);font-size:.6rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gray);text-decoration:none;display:flex;align-items:center;gap:6px;transition:color .3s}
.btn-txt:hover{color:var(--gold)}
.btn-txt .a{transition:transform .3s}
.btn-txt:hover .a{transform:translateX(4px)}

/* Hero right — card stack */
.hc-right{opacity:0;animation:hup .9s ease 1.1s forwards}
.h-cards{display:flex;flex-direction:column;gap:3px}
.h-card{background:rgba(13,12,26,.88);border:1px solid var(--gold-border);padding:20px 24px;backdrop-filter:blur(16px);position:relative;overflow:hidden}
.h-card::before{content:'';position:absolute;left:0;top:0;bottom:0;width:2px;background:linear-gradient(180deg,var(--gold),transparent)}
.hc-lbl{font-family:var(--mono);font-size:.56rem;color:var(--gray);letter-spacing:.14em;text-transform:uppercase;margin-bottom:5px}
.hc-val{font-family:var(--serif);font-size:1.4rem;font-weight:600;color:var(--gold);line-height:1}
.hc-sub{font-size:.7rem;color:var(--gray);margin-top:2px;font-weight:300}

@keyframes hup{from{opacity:0;transform:translateY(22px)}to{opacity:1;transform:translateY(0)}}

/* MARQUEE */
.marquee-wrap{border-top:1px solid var(--gold-border);border-bottom:1px solid var(--gold-border);padding:15px 0;overflow:hidden;white-space:nowrap;position:relative}
.marquee-wrap::before,.marquee-wrap::after{content:'';position:absolute;top:0;bottom:0;width:100px;z-index:2}
.marquee-wrap::before{left:0;background:linear-gradient(90deg,var(--bg),transparent)}
.marquee-wrap::after{right:0;background:linear-gradient(-90deg,var(--bg),transparent)}
.marquee-inner{display:inline-flex;animation:marq 26s linear infinite}
.m-item{font-family:var(--serif);font-style:italic;font-size:1rem;font-weight:300;color:var(--gray);padding:0 44px;display:flex;align-items:center;gap:44px}
.m-item::after{content:'◆';font-style:normal;font-size:.4rem;color:var(--gold)}
@keyframes marq{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* ABOUT */
.about{padding:130px 64px;display:grid;grid-template-columns:1fr 1fr;gap:90px;align-items:center}
.s-tag{font-family:var(--mono);font-size:.58rem;letter-spacing:.2em;text-transform:uppercase;color:var(--gold);margin-bottom:14px;display:flex;align-items:center;gap:14px}
.s-tag::after{content:'';flex:1;height:1px;background:var(--gold-border)}
.s-h2{font-family:var(--serif);font-size:clamp(2rem,3.5vw,3.5rem);font-weight:300;line-height:1.1;letter-spacing:-.01em;margin-bottom:24px}
.s-h2 em{font-style:italic;color:var(--gold);display:block}
.s-p{font-size:.9rem;font-weight:300;color:var(--gray);line-height:1.9;margin-bottom:14px}
.s-p strong{color:var(--white);font-weight:500}
.honest-card{margin-top:32px;padding:26px;background:var(--gold-dim);border:1px solid var(--gold-border);position:relative}
.honest-card::before{content:'"';font-family:var(--serif);font-size:5rem;font-weight:300;position:absolute;top:-12px;left:16px;color:var(--gold);opacity:.15;line-height:1}
.hc-text{font-family:var(--serif);font-style:italic;font-size:1rem;font-weight:300;color:var(--white);line-height:1.7}
.hc-sig{margin-top:12px;font-family:var(--mono);font-size:.58rem;letter-spacing:.12em;text-transform:uppercase;color:var(--gold)}
.a-feats{display:flex;flex-direction:column;gap:3px}
.a-feat{padding:22px 28px;background:var(--bg3);border:1px solid var(--gold-border);display:flex;gap:18px;align-items:flex-start;transition:border-color .3s,background .3s;position:relative;overflow:hidden}
.a-feat::before{content:'';position:absolute;left:0;top:0;bottom:0;width:2px;background:var(--gold);transform:scaleY(0);transform-origin:top;transition:transform .4s}
.a-feat:hover{border-color:var(--gold);background:rgba(200,168,75,.04)}
.a-feat:hover::before{transform:scaleY(1)}
.af-n{font-family:var(--serif);font-size:2rem;font-weight:300;color:var(--gold);opacity:.3;flex-shrink:0;line-height:1}
.af-title{font-size:.88rem;font-weight:600;margin-bottom:4px}
.af-desc{font-size:.8rem;color:var(--gray);font-weight:300;line-height:1.6}

/* PORTFOLIO */
.portfolio{padding:130px 64px;background:var(--bg2)}
.port-head{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:60px}
.port-h2{font-family:var(--serif);font-size:clamp(2rem,3.5vw,3.5rem);font-weight:300;letter-spacing:-.01em}
.port-h2 em{font-style:italic;color:var(--gold)}
.port-filters{display:flex;gap:3px}
.pf-btn{font-family:var(--mono);font-size:.58rem;letter-spacing:.13em;text-transform:uppercase;color:var(--gray);background:none;border:1px solid var(--gray2);padding:8px 16px;cursor:none;transition:all .3s}
.pf-btn.on,.pf-btn:hover{color:var(--gold);border-color:var(--gold-border)}

/* Portfolio grid — masonry asymétrique */
.port-grid{display:grid;grid-template-columns:repeat(12,1fr);grid-auto-rows:56px;gap:3px}
.pi{position:relative;overflow:hidden;background:var(--bg3);border:1px solid var(--gold-border);cursor:none}
.pi:nth-child(1){grid-column:1/8;grid-row:1/7}
.pi:nth-child(2){grid-column:8/13;grid-row:1/4}
.pi:nth-child(3){grid-column:8/11;grid-row:4/7}
.pi:nth-child(4){grid-column:11/13;grid-row:4/7}
.pi:nth-child(5){grid-column:1/5;grid-row:7/11}
.pi:nth-child(6){grid-column:5/13;grid-row:7/11}

.pi-vis{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;transition:transform .6s cubic-bezier(.4,0,.2,1)}
.pi:hover .pi-vis{transform:scale(1.04)}

/* Visuals uniques */
.pv1{background:linear-gradient(135deg,#020210,#050818)}
.pv2{background:linear-gradient(135deg,#020608,#040c14)}
.pv3{background:linear-gradient(135deg,#080204,#140408)}
.pv4{background:linear-gradient(135deg,#050505,#0c0c0e)}
.pv5{background:linear-gradient(135deg,#070502,#100c04)}
.pv6{background:linear-gradient(135deg,#040604,#080e06)}

.pi-mock{width:65%;opacity:.25;display:flex;flex-direction:column;gap:6px}
.pm-bar{height:3px;background:var(--gold);border-radius:2px}
.pm-bar.s{width:60%}.pm-bar.xs{width:35%}
.pm-row{display:flex;gap:5px}
.pm-block{flex:1;height:32px;background:rgba(200,168,75,.12);border:1px solid rgba(200,168,75,.08)}

/* Lien vers site démo */
.pi-demo-link{position:absolute;top:16px;left:16px;z-index:5;font-family:var(--mono);font-size:.55rem;letter-spacing:.1em;text-transform:uppercase;color:var(--gold);background:rgba(4,3,10,.8);border:1px solid var(--gold-border);padding:5px 10px;text-decoration:none;opacity:0;transition:opacity .3s;backdrop-filter:blur(8px)}
.pi:hover .pi-demo-link{opacity:1}

.pi-info{position:absolute;inset:0;padding:28px;display:flex;flex-direction:column;justify-content:flex-end;background:linear-gradient(to top,rgba(4,3,10,.95) 0%,rgba(4,3,10,.15) 55%,transparent 100%);transform:translateY(55px);opacity:0;transition:transform .5s cubic-bezier(.4,0,.2,1),opacity .5s}
.pi:hover .pi-info{transform:translateY(0);opacity:1}
.pi-cat{font-family:var(--mono);font-size:.55rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);margin-bottom:6px}
.pi-title{font-family:var(--serif);font-size:1.4rem;font-weight:300;margin-bottom:4px}
.pi-sub{font-size:.75rem;color:var(--gray);font-weight:300}
.pi-arr{position:absolute;top:20px;right:20px;width:36px;height:36px;border:1px solid var(--gold-border);display:flex;align-items:center;justify-content:center;color:var(--gold);font-size:.85rem;transform:translate(8px,-8px);opacity:0;transition:transform .4s,opacity .4s}
.pi:hover .pi-arr{transform:translate(0,0);opacity:1}

/* PROCESS */
.process{padding:130px 64px}
.proc-header{text-align:center;margin-bottom:90px}
.sh2{font-family:var(--serif);font-size:clamp(2rem,3.5vw,3.8rem);font-weight:300;letter-spacing:-.01em}
.sh2 em{font-style:italic;color:var(--gold)}
.proc-steps{display:grid;grid-template-columns:repeat(4,1fr);position:relative}
.proc-steps::before{content:'';position:absolute;top:35px;left:calc(12.5% + 18px);right:calc(12.5% + 18px);height:1px;background:linear-gradient(90deg,transparent,var(--gold-border),var(--gold),var(--gold-border),transparent);animation:glow 3s ease-in-out infinite}
@keyframes glow{0%,100%{opacity:.4}50%{opacity:1}}
.ps{padding:0 24px;text-align:center;position:relative;z-index:1}
.ps-circle{width:70px;height:70px;margin:0 auto 24px;border:1px solid var(--gold-border);border-radius:50%;display:flex;align-items:center;justify-content:center;background:var(--bg);transition:border-color .4s,background .4s}
.ps:hover .ps-circle{border-color:var(--gold);background:var(--gold-dim)}
.ps-n{font-family:var(--serif);font-size:1.2rem;font-weight:300;color:var(--gold)}
.ps-title{font-size:.9rem;font-weight:600;margin-bottom:8px}
.ps-desc{font-size:.8rem;color:var(--gray);font-weight:300;line-height:1.7}

/* PRICING — 4 offres */
.pricing{padding:130px 64px;background:var(--bg2)}
.price-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:3px;margin-top:70px}
.pc{padding:40px 28px;background:var(--bg3);border:1px solid var(--gold-border);position:relative;overflow:hidden;transition:transform .4s cubic-bezier(.4,0,.2,1),border-color .4s;display:flex;flex-direction:column}
.pc:hover{transform:translateY(-7px);border-color:var(--gold)}
.pc.star{background:linear-gradient(145deg,#0d0c1a,#14111f);border-color:var(--gold)}
.pc.star::before{content:'Populaire';position:absolute;top:0;left:50%;transform:translateX(-50%);background:var(--gold);color:var(--bg);font-family:var(--mono);font-size:.52rem;letter-spacing:.13em;text-transform:uppercase;padding:5px 18px}
.pc::after{content:'';position:absolute;bottom:0;right:0;width:50px;height:50px;background:linear-gradient(135deg,transparent 50%,var(--gold-dim) 50%)}
.pc-tier{font-family:var(--mono);font-size:.56rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gray);margin-bottom:12px}
.pc-name{font-family:var(--serif);font-size:1.5rem;font-weight:300;margin-bottom:20px}
.pc-name em{color:var(--gold);font-style:italic}
.pc-div{height:1px;background:linear-gradient(90deg,var(--gold),transparent);margin-bottom:20px}
.pc-badge{display:inline-flex;align-items:center;gap:5px;background:var(--gold);color:var(--bg);font-family:var(--mono);font-size:.5rem;letter-spacing:.1em;text-transform:uppercase;padding:3px 10px;margin-bottom:7px}
.pc-badge::before{content:'◆';font-size:.4rem}
.pc-orig{font-family:var(--serif);font-size:1.4rem;font-weight:300;color:var(--gray);text-decoration:line-through;opacity:.45;line-height:1;margin-bottom:3px}
.pc-orig sup{font-size:.8rem}
.pc-price{font-family:var(--serif);font-size:2.8rem;font-weight:300;line-height:1;margin-bottom:3px}
.pc-price sup{font-size:1.2rem;color:var(--gold);vertical-align:top;margin-top:6px}
.pc-spots{font-family:var(--mono);font-size:.54rem;letter-spacing:.1em;text-transform:uppercase;color:var(--gold);margin-bottom:6px;display:flex;align-items:center;gap:5px}
.pc-spots::before{content:'';width:4px;height:4px;background:var(--gold);border-radius:50%;animation:blink 2s infinite}
.pc-note{font-family:var(--mono);font-size:.54rem;letter-spacing:.08em;text-transform:uppercase;color:var(--gray);margin-bottom:24px}
.pc-feats{list-style:none;display:flex;flex-direction:column;gap:10px;margin-bottom:28px;flex:1}
.pc-feats li{font-size:.8rem;color:var(--gray);font-weight:300;display:flex;align-items:flex-start;gap:8px;line-height:1.5}
.pc-feats li.on{color:var(--white)}
.pc-feats li .ck{color:var(--gold);flex-shrink:0;font-size:.65rem;margin-top:2px}
.btn-pc{display:block;text-align:center;text-decoration:none;font-family:var(--mono);font-size:.58rem;letter-spacing:.14em;text-transform:uppercase;padding:14px;position:relative;overflow:hidden;transition:color .3s;margin-top:auto}
.btn-out{border:1px solid var(--gold-border);color:var(--gold)}
.btn-out::before{content:'';position:absolute;inset:0;background:var(--gold-dim);transform:scaleX(0);transform-origin:left;transition:transform .4s}
.btn-out:hover::before{transform:scaleX(1)}
.btn-fill{background:var(--gold);color:var(--bg)}
.btn-fill::before{content:'';position:absolute;inset:0;background:var(--gold3);transform:scaleX(0);transform-origin:left;transition:transform .4s}
.btn-fill:hover{color:var(--bg)}
.btn-fill:hover::before{transform:scaleX(1)}
.btn-pc span{position:relative;z-index:1}

/* SERVICES ADDITIONNELS */
.addons{padding:80px 64px;background:var(--bg)}
.addons-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:3px;margin-top:48px}
.addon{padding:28px 32px;background:var(--bg3);border:1px solid var(--gold-border);position:relative;overflow:hidden;transition:border-color .3s}
.addon:hover{border-color:var(--gold)}
.addon::before{content:'';position:absolute;top:0;left:0;right:0;height:1px;background:linear-gradient(90deg,var(--gold),transparent)}
.addon-ico{font-size:1.6rem;margin-bottom:14px;display:block}
.addon-title{font-family:var(--serif);font-size:1.1rem;font-weight:300;margin-bottom:6px}
.addon-title em{color:var(--gold);font-style:italic}
.addon-desc{font-size:.82rem;color:var(--gray);font-weight:300;line-height:1.7;margin-bottom:12px}
.addon-price{font-family:var(--mono);font-size:.7rem;letter-spacing:.1em;text-transform:uppercase;color:var(--gold)}

/* REFONTE */
.refonte{padding:60px 64px;background:var(--bg2)}
.refonte-inner{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;padding:40px;border:1px solid var(--gold-border);background:var(--bg3);position:relative;overflow:hidden}
.refonte-inner::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--gold),var(--gold3),transparent)}
.ref-tag{font-family:var(--mono);font-size:.58rem;letter-spacing:.16em;text-transform:uppercase;color:var(--gold);margin-bottom:12px}
.ref-h{font-family:var(--serif);font-size:clamp(1.5rem,2.5vw,2.2rem);font-weight:300;line-height:1.2;margin-bottom:16px}
.ref-h em{color:var(--gold);font-style:italic}
.ref-p{font-size:.88rem;color:var(--gray);font-weight:300;line-height:1.8}
.ref-p strong{color:var(--white);font-weight:500}
.ref-offer{display:flex;align-items:center;gap:16px;padding:20px 24px;background:var(--gold-dim);border:1px solid var(--gold-border)}
.ref-pct{font-family:var(--serif);font-size:3rem;font-weight:300;color:var(--gold);line-height:1}
.ref-detail{font-size:.85rem;color:var(--gray);font-weight:300;line-height:1.6}
.ref-detail strong{color:var(--white);font-weight:500;display:block;margin-bottom:3px}

/* TESTIMONIALS */
.testi{padding:130px 64px}
.testi-intro{display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:end;margin-bottom:60px}
.testi-h2{font-family:var(--serif);font-size:clamp(2rem,3.5vw,3.5rem);font-weight:300;letter-spacing:-.01em}
.testi-h2 em{font-style:italic;color:var(--gold)}
.testi-honest{font-size:.86rem;color:var(--gray);font-weight:300;line-height:1.85}
.testi-honest strong{color:var(--white);font-weight:500}
.testi-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:3px}
.tc{padding:40px;background:var(--bg3);border:1px solid var(--gold-border);position:relative;overflow:hidden;transition:border-color .4s}
.tc:hover{border-color:var(--gold)}
.tc-q{font-family:var(--serif);font-size:5rem;font-weight:300;position:absolute;top:-5px;right:20px;color:var(--gold);opacity:.06;line-height:1}
.tc-stars{color:var(--gold);letter-spacing:3px;font-size:.7rem;margin-bottom:14px}
.tc-text{font-family:var(--serif);font-style:italic;font-size:1rem;font-weight:300;color:var(--gray);line-height:1.8;margin-bottom:22px}
.tc-auth{display:flex;align-items:center;gap:14px}
.tc-av{width:40px;height:40px;background:var(--gold-dim);border:1px solid var(--gold-border);display:flex;align-items:center;justify-content:center;font-family:var(--serif);font-style:italic;font-size:.95rem;color:var(--gold)}
.tc-name{font-weight:600;font-size:.85rem;margin-bottom:2px}
.tc-role{font-family:var(--mono);font-size:.56rem;color:var(--gray);letter-spacing:.08em;text-transform:uppercase}
.tc-badge{margin-top:16px;padding:9px 14px;background:var(--gold-dim);border-left:2px solid var(--gold);font-family:var(--mono);font-size:.56rem;letter-spacing:.1em;text-transform:uppercase;color:var(--gold)}

/* FAQ */
.faq{padding:130px 64px;background:var(--bg2)}
.faq-inner{display:grid;grid-template-columns:1fr 2fr;gap:90px}
.faq-h2{font-family:var(--serif);font-size:clamp(2rem,3vw,3rem);font-weight:300;line-height:1.1;letter-spacing:-.01em}
.faq-h2 em{font-style:italic;color:var(--gold);display:block}
.faq-note{margin-top:20px;font-size:.82rem;color:var(--gray);font-weight:300;line-height:1.7}
.faq-list{display:flex;flex-direction:column}
.fi{border-bottom:1px solid var(--gold-border)}
.fi:first-child{border-top:1px solid var(--gold-border)}
.fq{width:100%;padding:20px 0;display:flex;align-items:center;justify-content:space-between;background:none;border:none;cursor:none;font-family:var(--sans);font-size:.88rem;font-weight:500;color:var(--white);text-align:left;gap:16px;transition:color .3s}
.fq:hover{color:var(--gold)}
.fi-ico{width:18px;height:18px;flex-shrink:0;position:relative}
.fi-ico::before,.fi-ico::after{content:'';position:absolute;background:var(--gold);top:50%;left:50%;transform:translate(-50%,-50%);transition:transform .4s,opacity .4s}
.fi-ico::before{width:10px;height:1px}
.fi-ico::after{width:1px;height:10px}
.fi.open .fi-ico::after{transform:translate(-50%,-50%) rotate(90deg);opacity:0}
.fa{max-height:0;overflow:hidden;font-size:.83rem;color:var(--gray);font-weight:300;line-height:1.8;transition:max-height .5s cubic-bezier(.4,0,.2,1),padding .5s}
.fi.open .fa{max-height:200px;padding-bottom:20px}

/* CTA */
.cta{padding:150px 64px;position:relative;overflow:hidden;text-align:center}
.cta::before{content:'';position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:600px;height:600px;background:radial-gradient(circle,rgba(200,168,75,.07) 0%,transparent 65%);animation:cpulse 4s ease-in-out infinite}
@keyframes cpulse{0%,100%{transform:translate(-50%,-50%) scale(1)}50%{transform:translate(-50%,-50%) scale(1.12)}}
.cta-in{position:relative;z-index:1}
.cta-tag{font-family:var(--mono);font-size:.58rem;letter-spacing:.2em;text-transform:uppercase;color:var(--gold);margin-bottom:20px;display:flex;align-items:center;justify-content:center;gap:14px}
.cta-tag::before,.cta-tag::after{content:'';width:50px;height:1px;background:var(--gold-border)}
.cta-h2{font-family:var(--serif);font-size:clamp(2.5rem,5vw,5.5rem);font-weight:300;letter-spacing:-.02em;line-height:1.0;margin-bottom:18px}
.cta-h2 em{font-style:italic;color:var(--gold);display:block}
.cta-sub{font-size:.92rem;color:var(--gray);font-weight:300;line-height:1.8;max-width:420px;margin:0 auto 44px}
.cta-form{display:flex;max-width:440px;margin:0 auto 14px;background:var(--bg3);border:1px solid var(--gold-border)}
.cta-input{flex:1;background:none;border:none;outline:none;padding:16px 20px;font-family:var(--sans);font-size:.88rem;color:var(--white);font-weight:300}
.cta-input::placeholder{color:var(--gray)}
.cta-submit{background:var(--gold);color:var(--bg);border:none;cursor:none;padding:16px 26px;font-family:var(--mono);font-size:.58rem;letter-spacing:.13em;text-transform:uppercase;white-space:nowrap;position:relative;overflow:hidden;transition:background .3s}
.cta-submit::before{content:'';position:absolute;inset:0;background:var(--gold3);transform:scaleX(0);transform-origin:left;transition:transform .4s}
.cta-submit:hover::before{transform:scaleX(1)}
.cta-submit span{position:relative;z-index:1}
.cta-note{font-family:var(--mono);font-size:.55rem;color:var(--gray2);letter-spacing:.1em;text-transform:uppercase}

/* FOOTER */
footer{border-top:1px solid var(--gold-border);padding:70px 64px 36px;display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:56px}
.ft-logo{font-family:var(--serif);font-size:1.7rem;font-weight:300;letter-spacing:.05em;margin-bottom:10px;display:block}
.ft-logo em{font-style:italic;color:var(--gold)}
.ft-tag-line{font-family:var(--mono);font-size:.55rem;color:var(--gray);letter-spacing:.15em;text-transform:uppercase;margin-bottom:18px}
.ft-desc{font-size:.8rem;color:var(--gray);font-weight:300;line-height:1.8;max-width:260px}
.ft-col h5{font-family:var(--mono);font-size:.55rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);margin-bottom:18px;padding-bottom:10px;border-bottom:1px solid var(--gold-border)}
.ft-col ul{list-style:none;display:flex;flex-direction:column;gap:10px}
.ft-col li{font-size:.8rem;color:var(--gray);font-weight:300;transition:color .3s;cursor:none}
.ft-col li:hover{color:var(--gold)}
.foot-bot{border-top:1px solid var(--gold-border);padding:18px 64px;display:flex;justify-content:space-between;align-items:center}
.fb-copy{font-family:var(--mono);font-size:.55rem;color:var(--gray2);letter-spacing:.08em;text-transform:uppercase}
.fb-right{font-family:var(--serif);font-style:italic;font-size:.82rem;color:var(--gray)}
.fb-right em{color:var(--gold)}

/* REVEAL */
.r{opacity:0;transform:translateY(30px);transition:opacity .8s cubic-bezier(.4,0,.2,1),transform .8s cubic-bezier(.4,0,.2,1)}
.r.v{opacity:1;transform:translateY(0)}
.d1{transition-delay:.1s}.d2{transition-delay:.2s}.d3{transition-delay:.3s}.d4{transition-delay:.4s}

/* RESPONSIVE */
@media(max-width:1100px){
  nav{padding:0 28px}
  .n-center{display:none}
  .hero-content{grid-template-columns:1fr;padding:76px 28px 0;gap:0}
  .hc-right{display:none}
  .about{grid-template-columns:1fr;padding:80px 28px;gap:48px}
  .portfolio{padding:80px 28px}
  .port-grid{grid-template-columns:1fr 1fr}
  .pi{grid-column:span 1 !important;grid-row:span 1 !important;min-height:200px}
  .process{padding:80px 28px}
  .proc-steps{grid-template-columns:1fr 1fr;gap:36px}
  .proc-steps::before{display:none}
  .pricing{padding:80px 28px}
  .price-grid{grid-template-columns:1fr 1fr}
  .addons{padding:60px 28px}
  .addons-grid{grid-template-columns:1fr}
  .refonte{padding:40px 28px}
  .refonte-inner{grid-template-columns:1fr;gap:32px}
  .testi{padding:80px 28px}
  .testi-intro{grid-template-columns:1fr;gap:28px}
  .testi-grid{grid-template-columns:1fr}
  .faq{padding:80px 28px}
  .faq-inner{grid-template-columns:1fr;gap:40px}
  .cta{padding:100px 28px}
  footer{grid-template-columns:1fr 1fr;padding:60px 28px 36px}
  .foot-bot{padding:16px 28px;flex-direction:column;gap:8px;text-align:center}
}
@media(max-width:600px){
  .price-grid{grid-template-columns:1fr}
  .port-grid{grid-template-columns:1fr}
}
</style>
</head>
<body>
<div class="cur-dot" id="curDot"></div>
<div class="cur-ring" id="curRing"></div>

<div id="loader">
  <div class="ld-word">Riccardo's <em>B2B</em></div>
  <div class="ld-bar"><div class="ld-fill"></div></div>
  <div class="ld-pct" id="ldpct">0%</div>
</div>

<div class="moverlay" id="moverlay">
  <div>
    <div class="mov-links">
      <a href="#about" onclick="closeM()">À propos</a>
      <a href="#portfolio" onclick="closeM()">Réalisations</a>
      <a href="#pricing" onclick="closeM()">Tarifs</a>
      <a href="#contact" onclick="closeM()">Contact</a>
    </div>
    <div class="mov-sub">hello@riccardob2b.fr · Paris</div>
  </div>
</div>

<nav id="nav">
  <a href="#" class="n-logo"><span class="n-logo-r">R</span><span>iccardo's B2B</span></a>
  <ul class="n-center">
    <li><a href="#about">À propos</a></li>
    <li><a href="#portfolio">Réalisations</a></li>
    <li><a href="#pricing">Tarifs</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
  <div style="display:flex;align-items:center;gap:16px">
    <a href="#contact" class="n-cta"><span>Devis gratuit →</span></a>
    <button class="hbg" id="hbg" onclick="toggleM()"><span></span><span></span><span></span></button>
  </div>
</nav>

<section class="hero" id="hero">
  <canvas id="hcanvas"></canvas>
  <div class="hero-grid"></div>
  <div class="hero-vignette"></div>
  <div class="hero-content">
    <div class="hc-left">
      <div class="h-tag"><span class="h-tag-dot"></span><span class="h-tag-line"></span>Freelance Web · Paris · Disponible<span class="h-tag-line"></span></div>
      <h1 class="h-h1">Sites web qui<br><span class="it">parlent à vos</span><br><span class="out">clients.</span></h1>
      <p class="h-desc">Je conçois des sites web <strong>sur mesure</strong> pour artisans et entrepreneurs parisiens. Pensés pour <strong>être trouvés</strong> et <strong>convertir.</strong></p>
      <div class="h-actions">
        <a href="#contact" class="btn-gold"><span>Devis gratuit →</span></a>
        <a href="#portfolio" class="btn-txt">Réalisations <span class="a">→</span></a>
      </div>
    </div>
    <div class="hc-right">
      <div class="h-cards">
        <div class="h-card"><div class="hc-lbl">Livraison garantie</div><div class="hc-val">7 jours</div><div class="hc-sub">Du brief au site en ligne</div></div>
        <div class="h-card"><div class="hc-lbl">Approche</div><div class="hc-val">100%</div><div class="hc-sub">Sur mesure · Zéro template</div></div>
        <div class="h-card"><div class="hc-lbl">Basé à</div><div class="hc-val">Paris</div><div class="hc-sub">Rencontre possible en personne</div></div>
      </div>
    </div>
  </div>
</section>

<div class="marquee-wrap">
  <div class="marquee-inner">
    <span class="m-item">Sites vitrine</span><span class="m-item">Design sur mesure</span><span class="m-item">Référencement local</span><span class="m-item">Mobile first</span><span class="m-item">Livraison 7 jours</span><span class="m-item">Prix transparent</span><span class="m-item">Zéro template</span><span class="m-item">Paris & IDF</span>
    <span class="m-item">Sites vitrine</span><span class="m-item">Design sur mesure</span><span class="m-item">Référencement local</span><span class="m-item">Mobile first</span><span class="m-item">Livraison 7 jours</span><span class="m-item">Prix transparent</span><span class="m-item">Zéro template</span><span class="m-item">Paris & IDF</span>
  </div>
</div>

<section class="about" id="about">
  <div>
    <div class="s-tag r">À propos</div>
    <h2 class="s-h2 r d1">Je ne vends pas<br>des sites.<br><em>Je règle des problèmes.</em></h2>
    <p class="s-p r d2">La plupart des freelances vous livrent un template modifié. <strong>Moi non.</strong> Chaque projet commence par comprendre votre activité, vos clients, ce qui vous différencie.</p>
    <p class="s-p r d2">Je suis basé à Paris, je prospecte en personne, et je construis chaque site de zéro.</p>
    <div class="honest-card r d3">
      <p class="hc-text">Je démarre. Pas de portfolio de 50 projets — mais une rigueur totale et la garantie que votre site sera retravaillé jusqu'à ce qu'il soit exactement ce que vous voulez.</p>
      <div class="hc-sig">— Riccardo, fondateur</div>
    </div>
  </div>
  <div class="a-feats">
    <div class="a-feat r d1"><div class="af-n">01</div><div><div class="af-title">Zéro template</div><div class="af-desc">Votre site est unique — construit de zéro pour votre activité.</div></div></div>
    <div class="a-feat r d2"><div class="af-n">02</div><div><div class="af-title">Prix fixe · Délai fixe</div><div class="af-desc">Le devis ne change pas. La date de livraison non plus.</div></div></div>
    <div class="a-feat r d3"><div class="af-n">03</div><div><div class="af-title">Modifications illimitées</div><div class="af-desc">Je retravaille jusqu'à satisfaction complète. Sans compter.</div></div></div>
    <div class="a-feat r d4"><div class="af-n">04</div><div><div class="af-title">Vous restez propriétaire</div><div class="af-desc">Domaine, hébergement, code — tout est à vous. Formation incluse.</div></div></div>
  </div>
</section>

<section class="portfolio" id="portfolio">
  <div class="port-head r">
    <h2 class="port-h2">Exemples de<br><em>réalisations.</em></h2>
    <div class="port-filters">
      <button class="pf-btn on" onclick="filterPort(this,'tous')">Tous</button>
      <button class="pf-btn" onclick="filterPort(this,'artisan')">Artisans</button>
      <button class="pf-btn" onclick="filterPort(this,'service')">Services</button>
      <button class="pf-btn" onclick="filterPort(this,'coach')">Coaches</button>
    </div>
  </div>
  <div class="port-grid" id="portGrid">
    <div class="pi r" data-cat="artisan">
      <div class="pi-vis pv1">
        <div class="pi-mock"><div class="pm-bar"></div><div class="pm-bar s"></div><div class="pm-bar xs"></div><div class="pm-row"><div class="pm-block"></div><div class="pm-block"></div><div class="pm-block"></div></div></div>
      </div>
      <a href="electricien-demo.html" target="_blank" class="pi-demo-link">Voir le site →</a>
      <div class="pi-arr">→</div>
      <div class="pi-info"><div class="pi-cat">Artisan · Électricité</div><div class="pi-title">Voltex Électricité</div><div class="pi-sub">Site vitrine + SEO local · Paris</div></div>
    </div>
    <div class="pi r d1" data-cat="artisan">
      <div class="pi-vis pv2">
        <div class="pi-mock"><div class="pm-bar s"></div><div class="pm-bar"></div><div class="pm-row"><div class="pm-block"></div><div class="pm-block"></div></div></div>
      </div>
      <div class="pi-arr">→</div>
      <div class="pi-info"><div class="pi-cat">Artisan · Plomberie</div><div class="pi-title">AquaFix Paris</div><div class="pi-sub">Landing page conversion</div></div>
    </div>
    <div class="pi r d2" data-cat="coach">
      <div class="pi-vis pv3">
        <div class="pi-mock"><div class="pm-bar xs"></div><div class="pm-bar s"></div><div class="pm-row"><div class="pm-block"></div><div class="pm-block"></div></div></div>
      </div>
      <a href="coach-sportif-demo.html" target="_blank" class="pi-demo-link">Voir le site →</a>
      <div class="pi-arr">→</div>
      <div class="pi-info"><div class="pi-cat">Coach · Sport & Lifestyle</div><div class="pi-title">APEX Coaching</div><div class="pi-sub">Site premium + prise de RDV</div></div>
    </div>
    <div class="pi r d1" data-cat="service">
      <div class="pi-vis pv4">
        <div class="pi-mock"><div class="pm-bar"></div><div class="pm-row"><div class="pm-block"></div><div class="pm-block"></div></div></div>
      </div>
      <div class="pi-arr">→</div>
      <div class="pi-info"><div class="pi-cat">Photographe</div><div class="pi-title">Studio Lumière</div><div class="pi-sub">Portfolio galerie · Paris</div></div>
    </div>
    <div class="pi r d2" data-cat="service">
      <div class="pi-vis pv5">
        <div class="pi-mock"><div class="pm-bar s"></div><div class="pm-bar xs"></div><div class="pm-row"><div class="pm-block"></div><div class="pm-block"></div><div class="pm-block"></div></div></div>
      </div>
      <div class="pi-arr">→</div>
      <div class="pi-info"><div class="pi-cat">Restauration</div><div class="pi-title">Saveurs du Marais</div><div class="pi-sub">Site + réservation en ligne</div></div>
    </div>
    <div class="pi r d3" data-cat="artisan">
      <div class="pi-vis pv6">
        <div class="pi-mock"><div class="pm-bar"></div><div class="pm-bar s"></div><div class="pm-row"><div class="pm-block"></div><div class="pm-block"></div></div></div>
      </div>
      <div class="pi-arr">→</div>
      <div class="pi-info"><div class="pi-cat">Artisan · Menuiserie</div><div class="pi-title">Bois & Savoir-faire</div><div class="pi-sub">Portfolio artisan · Vincennes</div></div>
    </div>
  </div>
</section>

<section class="process" id="process">
  <div class="proc-header">
    <div class="s-tag r" style="justify-content:center">Comment ça marche</div>
    <h2 class="sh2 r d1">Simple.<br><em>Rapide. Efficace.</em></h2>
  </div>
  <div class="proc-steps">
    <div class="ps r d1"><div class="ps-circle"><div class="ps-n">I</div></div><div class="ps-title">On se parle</div><div class="ps-desc">30 min pour comprendre votre activité, vos clients, et ce que vous voulez que le site fasse.</div></div>
    <div class="ps r d2"><div class="ps-circle"><div class="ps-n">II</div></div><div class="ps-title">Devis en 2h</div><div class="ps-desc">Prix fixe, délai fixe, liste de ce qu'il faut préparer. Tout est clair avant de commencer.</div></div>
    <div class="ps r d3"><div class="ps-circle"><div class="ps-n">III</div></div><div class="ps-title">Je construis</div><div class="ps-desc">Design, code, textes, SEO. Vous validez à chaque étape. Je m'adapte à vos retours.</div></div>
    <div class="ps r d4"><div class="ps-circle"><div class="ps-n">IV</div></div><div class="ps-title">En ligne</div><div class="ps-desc">Votre site est en ligne. Je vous forme pour le gérer seul. Je reste disponible.</div></div>
  </div>
</section>

<section class="pricing" id="pricing">
  <div class="proc-header">
    <div class="s-tag r" style="justify-content:center">Investissement</div>
    <h2 class="sh2 r d1">Tarifs clairs.<br><em>Zéro surprise.</em></h2>
  </div>
  <div class="price-grid">
    <div class="pc r d1">
      <div class="pc-tier">Formule</div>
      <div class="pc-name">Le <em>Starter</em></div>
      <div class="pc-div"></div>
      <div class="pc-badge">Early adopter</div>
      <div class="pc-orig"><sup>€</sup>390</div>
      <div class="pc-price"><sup>€</sup>273</div>
      <div class="pc-spots">5 places · 4 restantes</div>
      <div class="pc-note">1 page · Livraison 5 jours</div>
      <ul class="pc-feats">
        <li class="on"><span class="ck">◆</span>Design 100% sur mesure</li>
        <li class="on"><span class="ck">◆</span>Mobile optimisé</li>
        <li class="on"><span class="ck">◆</span>Formulaire de contact</li>
        <li class="on"><span class="ck">◆</span>Google Maps intégré</li>
        <li class="on"><span class="ck">◆</span>SEO de base</li>
        <li class="on"><span class="ck">◆</span>Formation 30 min</li>
        <li class="on"><span class="ck">◆</span>Modifications illimitées</li>
      </ul>
      <a href="#contact" class="btn-pc btn-out"><span>Commencer →</span></a>
    </div>
    <div class="pc star r d2">
      <div class="pc-tier">Formule</div>
      <div class="pc-name">Le <em>Pro</em></div>
      <div class="pc-div"></div>
      <div class="pc-badge">Early adopter</div>
      <div class="pc-orig"><sup>€</sup>790</div>
      <div class="pc-price"><sup>€</sup>553</div>
      <div class="pc-spots">5 places · 4 restantes</div>
      <div class="pc-note">3 pages · Livraison 7 jours</div>
      <ul class="pc-feats">
        <li class="on"><span class="ck">◆</span>Tout le Starter inclus</li>
        <li class="on"><span class="ck">◆</span>Jusqu'à 3 pages</li>
        <li class="on"><span class="ck">◆</span>SEO local avancé</li>
        <li class="on"><span class="ck">◆</span>Google Business optimisé</li>
        <li class="on"><span class="ck">◆</span>Galerie photos</li>
        <li class="on"><span class="ck">◆</span>Prise de RDV en ligne</li>
        <li class="on"><span class="ck">◆</span>Avis clients intégrés</li>
      </ul>
      <a href="#contact" class="btn-pc btn-fill"><span>Commencer →</span></a>
    </div>
    <div class="pc r d3">
      <div class="pc-tier">Formule</div>
      <div class="pc-name">L'<em>Expert</em></div>
      <div class="pc-div"></div>
      <div class="pc-badge">Early adopter</div>
      <div class="pc-orig"><sup>€</sup>1290</div>
      <div class="pc-price"><sup>€</sup>903</div>
      <div class="pc-spots">5 places · 4 restantes</div>
      <div class="pc-note">5 pages · Livraison 10 jours</div>
      <ul class="pc-feats">
        <li class="on"><span class="ck">◆</span>Tout le Pro inclus</li>
        <li class="on"><span class="ck">◆</span>Jusqu'à 5 pages</li>
        <li class="on"><span class="ck">◆</span>Devis en ligne intégré</li>
        <li class="on"><span class="ck">◆</span>Analytics configuré</li>
        <li class="on"><span class="ck">◆</span>Support 1 mois inclus</li>
        <li class="on"><span class="ck">◆</span>Formation complète 1h</li>
        <li class="on"><span class="ck">◆</span>Blog / actualités</li>
      </ul>
      <a href="#contact" class="btn-pc btn-out"><span>Commencer →</span></a>
    </div>
    <div class="pc r d4">
      <div class="pc-tier">Formule</div>
      <div class="pc-name">Le <em>Premium</em></div>
      <div class="pc-div"></div>
      <div class="pc-badge">Early adopter</div>
      <div class="pc-orig"><sup>€</sup>1890</div>
      <div class="pc-price"><sup>€</sup>1323</div>
      <div class="pc-spots">5 places · 4 restantes</div>
      <div class="pc-note">Sur mesure · Livraison 14 jours</div>
      <ul class="pc-feats">
        <li class="on"><span class="ck">◆</span>Tout l'Expert inclus</li>
        <li class="on"><span class="ck">◆</span>Jusqu'à 8 pages</li>
        <li class="on"><span class="ck">◆</span>Tunnel de conversion</li>
        <li class="on"><span class="ck">◆</span>Support 3 mois inclus</li>
        <li class="on"><span class="ck">◆</span>Formation complète 1h</li>
        <li class="on"><span class="ck">◆</span>Stratégie SEO complète</li>
        <li class="on"><span class="ck">◆</span>Accompagnement lancement</li>
      </ul>
      <a href="#contact" class="btn-pc btn-out"><span>Commencer →</span></a>
    </div>
  </div>
</section>

<section class="addons">
  <div class="s-tag r" style="justify-content:center">Services additionnels</div>
  <h2 class="sh2 r d1" style="text-align:center">Pour aller<br><em>plus loin.</em></h2>
  <div class="addons-grid">
    <div class="addon r d1">
      <span class="addon-ico">🔧</span>
      <div class="addon-title">Maintenance <em>mensuelle</em></div>
      <div class="addon-desc">Mises à jour, sécurité, sauvegardes. Votre site reste rapide et protégé sans que vous ayez à vous en occuper.</div>
      <div class="addon-price">49€/mois · 69€/mois pour Premium</div>
    </div>
    <div class="addon r d2">
      <span class="addon-ico">✍️</span>
      <div class="addon-title">Rédaction <em>des textes</em></div>
      <div class="addon-desc">Vous ne savez pas quoi écrire ? Je rédige tous les textes de votre site — optimisés pour le SEO et adaptés à vos clients.</div>
      <div class="addon-price">79€ · inclus dans Expert & Premium</div>
    </div>
    <div class="addon r d3">
      <span class="addon-ico">📊</span>
      <div class="addon-title">Rapport <em>mensuel</em></div>
      <div class="addon-desc">Chaque mois, un rapport simple : combien de visiteurs, d'où ils viennent, quelles pages fonctionnent. Pour piloter, pas juste avoir un site.</div>
      <div class="addon-price">29€/mois</div>
    </div>
  </div>
</section>

<section class="refonte">
  <div class="refonte-inner r">
    <div>
      <div class="ref-tag">Vous avez déjà un site ?</div>
      <h3 class="ref-h">Votre travail mérite<br><em>mieux que ça.</em></h3>
      <p class="ref-p">Vous avez déjà investi du temps et de l'énergie dans votre activité. <strong>C'est exactement pour ça</strong> que je vous propose une offre spéciale refonte — parce que votre business mérite un site à sa hauteur, pas un site qui vous freine.</p>
    </div>
    <div>
      <div class="ref-offer">
        <div class="ref-pct">-15%</div>
        <div class="ref-detail"><strong>Sur n'importe quelle formule</strong>Pour toute refonte d'un site existant. Applicable sur les 5 premières places early adopter.</div>
      </div>
    </div>
  </div>
</section>

<section class="testi" id="avis">
  <div class="testi-intro">
    <h2 class="testi-h2 r">Ce que disent<br><em>mes clients.</em></h2>
    <p class="testi-honest r d1">Je démarre — ces témoignages viennent de premiers clients et de personnes de mon entourage. <strong>Si vous n'êtes pas satisfait, je rembourse.</strong> Le risque est pour moi.</p>
  </div>
  <div class="testi-grid">
    <div class="tc r d1"><div class="tc-q">"</div><div class="tc-stars">★★★★★</div><p class="tc-text">Il a vraiment pris le temps de comprendre mon activité. Le résultat est sobre, professionnel, et mes clients me disent que le site les rassure.</p><div class="tc-auth"><div class="tc-av">J</div><div><div class="tc-name">Jean-Marc T.</div><div class="tc-role">Électricien · Paris 15e</div></div></div><div class="tc-badge">◆ Site livré en 6 jours</div></div>
    <div class="tc r d2"><div class="tc-q">"</div><div class="tc-stars">★★★★★</div><p class="tc-text">Sérieux, réactif, honnête. Mes premières demandes via le site sont arrivées dès la première semaine. Je le recommande sans hésiter.</p><div class="tc-auth"><div class="tc-av">S</div><div><div class="tc-name">Sophie R.</div><div class="tc-role">Coach sportive · Paris</div></div></div><div class="tc-badge">◆ Premières demandes en 1 semaine</div></div>
    <div class="tc r d3"><div class="tc-q">"</div><div class="tc-stars">★★★★★</div><p class="tc-text">Il est venu me voir en personne, a posé les bonnes questions, et a su traduire mon métier en quelque chose de visuel. Le site, c'est vraiment moi.</p><div class="tc-auth"><div class="tc-av">K</div><div><div class="tc-name">Karim B.</div><div class="tc-role">Plombier · Boulogne</div></div></div><div class="tc-badge">◆ Démarche en personne appréciée</div></div>
    <div class="tc r d4"><div class="tc-q">"</div><div class="tc-stars">★★★★★</div><p class="tc-text">Prix clair, délai tenu, modifications sans compter. Rare de trouver quelqu'un d'aussi rigoureux.</p><div class="tc-auth"><div class="tc-av">A</div><div><div class="tc-name">Amira L.</div><div class="tc-role">Photographe · Paris</div></div></div><div class="tc-badge">◆ Prix et délai respectés</div></div>
  </div>
</section>

<section class="faq">
  <div class="faq-inner">
    <div>
      <h2 class="faq-h2 r">Questions<br><em>fréquentes.</em></h2>
      <p class="faq-note r d1">Autre question ? Écrivez-moi — réponse dans l'heure.</p>
    </div>
    <div class="faq-list r d2">
      <div class="fi"><button class="fq" onclick="tfaq(this)">Combien de temps pour avoir mon site ?<span class="fi-ico"></span></button><div class="fa">Entre 5 et 14 jours selon la formule. Le délai commence dès que vous m'avez fourni vos contenus. Je m'engage sur une date et je la tiens.</div></div>
      <div class="fi"><button class="fq" onclick="tfaq(this)">Vous démarrez — comment vous faire confiance ?<span class="fi-ico"></span></button><div class="fa">Je ne peux pas promettre 10 ans d'expérience. Mais je promets : modifications illimitées jusqu'à satisfaction complète, et remboursement si vous n'êtes pas content. Le risque est pour moi, pas pour vous.</div></div>
      <div class="fi"><button class="fq" onclick="tfaq(this)">Je peux modifier le site moi-même après ?<span class="fi-ico"></span></button><div class="fa">Oui. Je livre chaque site avec une formation pour que vous puissiez mettre à jour textes et photos vous-même, sans avoir besoin de moi.</div></div>
      <div class="fi"><button class="fq" onclick="tfaq(this)">Quels sont les coûts après la création ?<span class="fi-ico"></span></button><div class="fa">Nom de domaine (~15€/an) et hébergement (~5–10€/mois). C'est tout. Je vous guide pour les mettre en place — vous restez propriétaire de tout.</div></div>
      <div class="fi"><button class="fq" onclick="tfaq(this)">Le SEO est vraiment inclus ?<span class="fi-ico"></span></button><div class="fa">Oui — balises, vitesse, mobile, Google Business. Ce qu'il faut pour apparaître sur les recherches locales de votre métier à Paris.</div></div>
    </div>
  </div>
</section>

<section class="cta" id="contact">
  <div class="cta-in">
    <div class="cta-tag">Commençons</div>
    <h2 class="cta-h2 r">Votre site.<br><em>En 7 jours.</em></h2>
    <p class="cta-sub r d1">Laissez votre email — je vous réponds dans l'heure avec un devis gratuit et sans engagement.</p>
    <div class="cta-form r d2">
      <input type="email" class="cta-input" placeholder="votre@email.com" id="ctaemail">
      <button class="cta-submit" onclick="subForm()"><span>Devis gratuit →</span></button>
    </div>
    <div class="cta-note r d3">Réponse sous 1h · Gratuit · Sans engagement</div>
  </div>
</section>

<footer>
  <div>
    <span class="ft-logo">Riccardo's <em>B2B</em></span>
    <div class="ft-tag-line">Sites Web d'Exception · Paris</div>
    <p class="ft-desc">Sites web sur mesure pour artisans et entrepreneurs parisiens. Livraison rapide, prix transparent, qualité sans compromis.</p>
  </div>
  <div class="ft-col"><h5>Formules</h5><ul><li>Starter — 273€</li><li>Pro — 553€</li><li>Expert — 903€</li><li>Premium — 1323€</li></ul></div>
  <div class="ft-col"><h5>Secteurs</h5><ul><li>Artisans bâtiment</li><li>Coaches & thérapeutes</li><li>Auto-entrepreneurs</li><li>Photographes</li></ul></div>
  <div class="ft-col"><h5>Contact</h5><ul><li>📍 Paris, IDF</li><li>✉️ hello@riccardob2b.fr</li><li>⏰ Réponse sous 1h</li><li>💬 Rencontre possible</li></ul></div>
</footer>
<div class="foot-bot">
  <span class="fb-copy">© 2025 Riccardo's B2B · Paris</span>
  <span class="fb-right">Fait avec <em>soin</em> — chaque pixel compte.</span>
</div>

<script>
// Loader
let n=0;const lp=document.getElementById('ldpct');
const li=setInterval(()=>{n+=Math.floor(Math.random()*7)+3;if(n>=100){n=100;clearInterval(li);}lp.textContent=n+'%';},55);
window.addEventListener('load',()=>setTimeout(()=>document.getElementById('loader').classList.add('gone'),1900));

// Cursor
const dot=document.getElementById('curDot'),ring=document.getElementById('curRing');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;dot.style.left=mx+'px';dot.style.top=my+'px';});
(function loop(){rx+=(mx-rx)*.12;ry+=(my-ry)*.12;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(loop);})();

// Nav
window.addEventListener('scroll',()=>document.getElementById('nav').classList.toggle('solid',window.scrollY>30));

// Menu
let mo=false;
function toggleM(){mo=!mo;document.getElementById('moverlay').classList.toggle('open',mo);document.getElementById('hbg').classList.toggle('open',mo);document.body.style.overflow=mo?'hidden':'';}
function closeM(){mo=false;document.getElementById('moverlay').classList.remove('open');document.getElementById('hbg').classList.remove('open');document.body.style.overflow='';}

// Canvas particles
const cv=document.getElementById('hcanvas'),cx=cv.getContext('2d');
function rsz(){cv.width=cv.offsetWidth;cv.height=cv.offsetHeight;}rsz();
window.addEventListener('resize',rsz);
let hm={x:0,y:0};
document.addEventListener('mousemove',e=>{const r=cv.getBoundingClientRect();hm.x=e.clientX-r.left;hm.y=e.clientY-r.top;});
class P{constructor(){this.init();}init(){this.x=Math.random()*(cv.width||1200);this.y=Math.random()*(cv.height||800);this.vx=(Math.random()-.5)*.35;this.vy=(Math.random()-.5)*.35;this.r=Math.random()*1.2+.3;this.life=0;this.maxL=Math.random()*400+200;this.a=0;}tick(){this.life++;this.a=this.life<80?this.life/80:this.life>this.maxL-80?(this.maxL-this.life)/80:1;this.a*=.55;this.x+=this.vx;this.y+=this.vy;const dx=hm.x-this.x,dy=hm.y-this.y,d=Math.sqrt(dx*dx+dy*dy);if(d<140){this.x-=dx*.013;this.y-=dy*.013;}if(this.life>this.maxL)this.init();}draw(){cx.beginPath();cx.arc(this.x,this.y,this.r,0,Math.PI*2);cx.fillStyle=`rgba(200,168,75,${this.a})`;cx.fill();}}
const pts=[];for(let i=0;i<110;i++)pts.push(new P());
function drawLines(){pts.forEach((p,i)=>{for(let j=i+1;j<pts.length;j++){const p2=pts[j],dx=p.x-p2.x,dy=p.y-p2.y,d=Math.sqrt(dx*dx+dy*dy);if(d<110){cx.beginPath();cx.moveTo(p.x,p.y);cx.lineTo(p2.x,p2.y);cx.strokeStyle=`rgba(200,168,75,${.1*(1-d/110)*Math.min(p.a,p2.a)*2})`;cx.lineWidth=.4;cx.stroke();}}});}
function anim(){cx.clearRect(0,0,cv.width,cv.height);drawLines();pts.forEach(p=>{p.tick();p.draw();});requestAnimationFrame(anim);}
anim();

// Portfolio filter
function filterPort(btn, cat){
  document.querySelectorAll('.pf-btn').forEach(b=>b.classList.remove('on'));
  btn.classList.add('on');
  document.querySelectorAll('.pi').forEach(item=>{
    if(cat==='tous'||item.dataset.cat===cat){
      item.style.opacity='1';item.style.transform='scale(1)';
    } else {
      item.style.opacity='.2';item.style.transform='scale(.97)';
    }
    item.style.transition='opacity .4s, transform .4s';
  });
}

// Reveal
const obs=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('v');obs.unobserve(e.target);}}),{threshold:.1});
document.querySelectorAll('.r').forEach(el=>obs.observe(el));

// FAQ
function tfaq(btn){const fi=btn.closest('.fi'),op=fi.classList.contains('open');document.querySelectorAll('.fi.open').forEach(e=>e.classList.remove('open'));if(!op)fi.classList.add('open');}

// Form
function subForm(){const i=document.getElementById('ctaemail');if(i.value&&i.value.includes('@')){i.value='';i.placeholder='✓ Reçu — réponse dans l\'heure.';i.style.color='var(--gold)';}else{i.placeholder='Email invalide.';}}
</script>
</body>
</html>
