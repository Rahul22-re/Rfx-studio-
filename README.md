# Rfx-studio-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RFX Studio — Rahul | Video Editor & Motion Graphics</title>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;600;700;800;900&family=Barlow:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --purple: #9b30ff;
    --purple-bright: #b86aff;
    --purple-dim: #5c1a99;
    --purple-glow: rgba(155,48,255,0.18);
    --bg: #07040f;
    --bg2: #0e0820;
    --card: #110c1e;
    --card2: #19102e;
    --card-border: #2a1850;
    --text: #ede8f7;
    --muted: #6a5a88;
    --muted2: #9a85c0;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{background:var(--bg);color:var(--text);font-family:"Barlow",sans-serif;overflow-x:hidden;}

  /* noise grain overlay */
  body::after{
    content:"";position:fixed;inset:0;
    background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.035'/%3E%3C/svg%3E");
    pointer-events:none;z-index:9998;
  }

  /* ── NAV ── */
  nav{
    position:fixed;top:0;left:0;right:0;z-index:200;
    display:flex;justify-content:space-between;align-items:center;
    padding:18px 32px;
    background:linear-gradient(to bottom,rgba(7,4,15,0.96) 0%,rgba(7,4,15,0) 100%);
    backdrop-filter:blur(4px);
  }
  .logo{font-family:"Barlow Condensed",sans-serif;font-weight:900;font-size:26px;letter-spacing:-1px;color:var(--text);}
  .logo span{color:var(--purple);}
  .nav-links{display:flex;gap:32px;list-style:none;}
  .nav-links a{color:var(--muted);text-decoration:none;font-size:11px;font-weight:700;letter-spacing:2.5px;text-transform:uppercase;transition:color .25s;}
  .nav-links a:hover{color:var(--text);}

  /* ── HERO ── */
  #hero{
    min-height:100vh;display:flex;flex-direction:column;
    justify-content:center;align-items:center;text-align:center;
    padding:120px 24px 80px;position:relative;overflow:hidden;
  }
  .hero-bg-glow{
    position:absolute;width:800px;height:800px;
    background:radial-gradient(circle,rgba(155,48,255,0.13) 0%,rgba(120,20,220,0.05) 40%,transparent 70%);
    top:50%;left:50%;transform:translate(-50%,-50%);pointer-events:none;
    animation:glowPulse 4s ease-in-out infinite;
  }
  .hero-grid-lines{
    position:absolute;inset:0;
    background-image:
      linear-gradient(rgba(155,48,255,0.04) 1px,transparent 1px),
      linear-gradient(90deg,rgba(155,48,255,0.04) 1px,transparent 1px);
    background-size:60px 60px;
    mask-image:radial-gradient(ellipse 70% 70% at 50% 50%,black 0%,transparent 100%);
    pointer-events:none;
  }
  .hero-label{
    font-size:11px;font-weight:700;letter-spacing:5px;text-transform:uppercase;
    color:var(--purple);margin-bottom:22px;display:flex;align-items:center;gap:14px;
    animation:fadeUp .7s ease both;position:relative;z-index:1;
  }
  .hero-label::before,.hero-label::after{content:"";width:40px;height:1px;background:linear-gradient(to right,transparent,var(--purple));}
  .hero-label::after{background:linear-gradient(to left,transparent,var(--purple));}
  .hero-name{
    font-family:"Barlow Condensed",sans-serif;font-weight:900;
    font-size:clamp(88px,22vw,168px);line-height:.88;letter-spacing:-4px;
    text-transform:uppercase;
    background:linear-gradient(135deg,#fff 0%,#d8c8ff 50%,#9b30ff 100%);
    -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
    animation:fadeUp .7s .12s ease both;position:relative;z-index:1;
  }
  .hero-sub{
    font-size:clamp(15px,2.5vw,20px);color:var(--muted2);margin-top:22px;
    font-weight:300;letter-spacing:1px;animation:fadeUp .7s .25s ease both;position:relative;z-index:1;
  }
  .hero-location{font-size:12px;color:var(--muted);margin-top:8px;letter-spacing:2px;animation:fadeUp .7s .35s ease both;position:relative;z-index:1;}
  .hero-location span{color:var(--purple);margin-right:4px;}
  .hero-btns{display:flex;gap:14px;margin-top:40px;flex-wrap:wrap;justify-content:center;animation:fadeUp .7s .45s ease both;position:relative;z-index:1;}
  .btn-primary{
    background:linear-gradient(135deg,var(--purple-dim),var(--purple));
    color:#fff;padding:14px 32px;border-radius:100px;text-decoration:none;
    font-weight:700;font-size:12px;letter-spacing:2px;text-transform:uppercase;
    transition:all .3s;border:2px solid var(--purple);
    box-shadow:0 0 24px rgba(155,48,255,0.35);
  }
  .btn-primary:hover{background:transparent;color:var(--purple);box-shadow:0 0 32px rgba(155,48,255,0.5);}
  .btn-outline{
    background:rgba(155,48,255,0.08);color:var(--text);padding:14px 32px;border-radius:100px;
    text-decoration:none;font-weight:700;font-size:12px;letter-spacing:2px;
    text-transform:uppercase;border:2px solid var(--card-border);transition:all .3s;
    display:flex;align-items:center;gap:8px;
  }
  .btn-outline:hover{border-color:var(--purple);background:rgba(155,48,255,0.15);}
  .scroll-hint{
    position:absolute;bottom:36px;left:50%;transform:translateX(-50%);
    display:flex;flex-direction:column;align-items:center;gap:8px;
    color:var(--muted);font-size:10px;letter-spacing:3px;text-transform:uppercase;
    animation:fadeUp 1s .9s ease both;z-index:1;
  }
  .scroll-line{width:1px;height:36px;background:linear-gradient(to bottom,var(--purple),transparent);animation:scrollPulse 2s infinite;}

  /* ── SECTION WRAPPER ── */
  .section-wrap{padding:50px 24px;max-width:720px;margin:0 auto;}

  /* ── STATS CARD ── */
  .stats-card{
    background:linear-gradient(135deg,var(--card) 0%,var(--card2) 100%);
    border:1px solid var(--card-border);border-radius:22px;padding:36px;
    display:grid;grid-template-columns:1fr 1fr;gap:28px;
    box-shadow:0 0 60px rgba(155,48,255,0.06);
  }
  .stat-item{text-align:center;}
  .stat-label{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--muted);margin-bottom:6px;}
  .stat-value{font-family:"Barlow Condensed",sans-serif;font-weight:800;font-size:42px;color:var(--text);line-height:1;}
  .stat-value.sm{font-size:24px;}
  .stat-item.full{grid-column:1/-1;}

  /* ── ABOUT CARD ── */
  .about-card{
    background:linear-gradient(135deg,var(--card) 0%,var(--card2) 100%);
    border:1px solid var(--card-border);border-radius:22px;padding:36px;
    box-shadow:0 0 60px rgba(155,48,255,0.06);
  }
  .about-header{display:flex;align-items:center;gap:20px;margin-bottom:26px;}
  .profile-img{
    width:84px;height:84px;border-radius:50%;flex-shrink:0;overflow:hidden;
    border:3px solid var(--purple-dim);
    box-shadow:0 0 20px rgba(155,48,255,0.4);
  }
  .profile-img img{width:100%;height:100%;object-fit:cover;}
  .about-name{font-family:"Barlow Condensed",sans-serif;font-weight:900;font-size:36px;text-transform:uppercase;color:var(--text);}
  .available-badge{
    display:inline-flex;align-items:center;gap:7px;margin-top:7px;
    background:rgba(155,48,255,0.15);border:1px solid rgba(155,48,255,0.4);
    border-radius:100px;padding:5px 14px;font-size:10px;font-weight:700;
    letter-spacing:2px;text-transform:uppercase;color:var(--purple-bright);
  }
  .available-badge::before{content:"";width:6px;height:6px;background:var(--purple-bright);border-radius:50%;box-shadow:0 0 6px var(--purple);animation:pulse 2s infinite;}
  .about-bio{color:var(--muted2);line-height:1.85;font-size:14.5px;margin-bottom:18px;}
  .divider{height:1px;background:linear-gradient(to right,transparent,var(--card-border),transparent);margin:22px 0;}
  .social-row{display:flex;gap:10px;}
  .soc-btn{
    display:flex;align-items:center;gap:8px;padding:9px 16px;border-radius:100px;
    text-decoration:none;font-size:12px;font-weight:600;letter-spacing:1px;
    background:rgba(155,48,255,0.1);border:1px solid var(--card-border);
    color:var(--muted2);transition:all .3s;
  }
  .soc-btn:hover{border-color:var(--purple);color:var(--purple-bright);background:rgba(155,48,255,0.18);}

  /* ── SECTION HEADER ── */
  .sec-hdr{display:flex;align-items:center;gap:14px;margin-bottom:20px;}
  .sec-icon{
    width:36px;height:36px;border-radius:9px;display:flex;align-items:center;justify-content:center;font-size:16px;
    background:linear-gradient(135deg,rgba(155,48,255,0.25),rgba(120,20,220,0.15));
    border:1px solid rgba(155,48,255,0.3);
  }
  .sec-title{font-family:"Barlow Condensed",sans-serif;font-weight:800;font-size:28px;text-transform:uppercase;
    background:linear-gradient(90deg,#fff,#c9a8ff);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}

  /* ── SKILL CARDS ── */
  .skill-card{
    background:linear-gradient(135deg,var(--card),var(--card2));
    border:1px solid var(--card-border);border-radius:16px;
    padding:18px 22px;margin-bottom:10px;display:flex;align-items:center;gap:16px;
    transition:border-color .3s,box-shadow .3s;
  }
  .skill-card:hover{border-color:var(--purple-dim);box-shadow:0 0 24px rgba(155,48,255,0.1);}
  .sk-icon{
    width:46px;height:46px;background:linear-gradient(135deg,rgba(155,48,255,0.2),rgba(100,10,180,0.15));
    border:1px solid rgba(155,48,255,0.25);border-radius:11px;
    display:flex;align-items:center;justify-content:center;font-size:20px;flex-shrink:0;
  }
  .sk-info{flex:1;}
  .sk-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:4px;}
  .sk-name{font-weight:700;font-size:15px;color:var(--text);}
  .sk-pct{color:var(--purple-bright);font-weight:700;font-size:13px;}
  .sk-sub{font-size:12px;color:var(--muted);margin-bottom:10px;}
  .sk-bar{height:3px;background:rgba(155,48,255,0.12);border-radius:10px;overflow:hidden;}
  .sk-fill{height:100%;background:linear-gradient(to right,var(--purple-dim),var(--purple-bright));border-radius:10px;}

  /* ── PROJECT CARDS ── */
  .proj-card{
    background:linear-gradient(135deg,var(--card),var(--card2));
    border:1px solid var(--card-border);border-radius:16px;
    padding:20px 22px;margin-bottom:10px;display:flex;align-items:center;gap:16px;
    transition:border-color .3s,box-shadow .3s;
  }
  .proj-card:hover{border-color:var(--purple-dim);box-shadow:0 0 24px rgba(155,48,255,0.1);}
  .proj-icon{
    width:48px;height:48px;background:linear-gradient(135deg,rgba(155,48,255,0.2),rgba(100,10,180,0.12));
    border:1px solid rgba(155,48,255,0.25);border-radius:12px;
    display:flex;align-items:center;justify-content:center;font-size:22px;flex-shrink:0;
  }
  .proj-name{font-weight:700;font-size:16px;margin-bottom:4px;color:var(--text);}
  .proj-desc{font-size:12.5px;color:var(--muted);}
  .proj-tag{
    display:inline-block;margin-top:8px;padding:3px 10px;border-radius:100px;
    font-size:10px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;
    background:rgba(155,48,255,0.15);border:1px solid rgba(155,48,255,0.3);color:var(--purple-bright);
  }

  /* ── CONTACT ── */
  #contact{padding:50px 24px 100px;max-width:720px;margin:0 auto;}
  .contact-top{text-align:center;margin-bottom:36px;}
  .contact-badge{
    display:inline-flex;align-items:center;gap:8px;margin-bottom:16px;
    background:rgba(155,48,255,0.12);border:1px solid rgba(155,48,255,0.35);
    border-radius:100px;padding:6px 16px;font-size:11px;font-weight:700;
    letter-spacing:2px;text-transform:uppercase;color:var(--purple-bright);
  }
  .contact-heading{
    font-family:"Barlow Condensed",sans-serif;font-weight:900;
    font-size:clamp(52px,13vw,84px);line-height:.95;text-transform:uppercase;
    background:linear-gradient(135deg,#fff 0%,#d0b0ff 60%,#9b30ff 100%);
    -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;
  }
  .contact-sub{color:var(--muted);margin-top:14px;font-size:14px;line-height:1.7;}
  .c-card{
    background:linear-gradient(135deg,var(--card),var(--card2));
    border:1px solid var(--card-border);border-radius:16px;
    padding:18px 22px;margin-bottom:10px;display:flex;align-items:center;gap:16px;
    text-decoration:none;color:var(--text);transition:all .3s;
  }
  .c-card:hover{border-color:var(--purple-dim);background:var(--card2);transform:translateX(5px);box-shadow:0 0 24px rgba(155,48,255,0.12);}
  .c-icon{
    width:48px;height:48px;border-radius:12px;flex-shrink:0;
    background:linear-gradient(135deg,rgba(155,48,255,0.2),rgba(100,10,180,0.12));
    border:1px solid rgba(155,48,255,0.3);
    display:flex;align-items:center;justify-content:center;font-size:20px;
  }
  .c-label{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);margin-bottom:3px;}
  .c-val{font-weight:600;font-size:15px;color:var(--text);}
  .cta-big{
    display:block;width:100%;text-align:center;margin-top:22px;padding:17px;
    border-radius:14px;text-decoration:none;font-weight:800;font-size:13px;
    letter-spacing:3px;text-transform:uppercase;transition:all .3s;
    background:linear-gradient(135deg,var(--purple-dim),var(--purple));
    color:#fff;border:2px solid var(--purple);
    box-shadow:0 0 32px rgba(155,48,255,0.35);
  }
  .cta-big:hover{background:transparent;color:var(--purple);box-shadow:0 0 44px rgba(155,48,255,0.5);}

  footer{border-top:1px solid var(--card-border);padding:24px;text-align:center;color:var(--muted);font-size:11px;letter-spacing:1px;}
  footer span{color:var(--purple);}

  /* ── ANIMATIONS ── */
  @keyframes fadeUp{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}
  @keyframes scrollPulse{0%,100%{opacity:.35}50%{opacity:1}}
  @keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.4;transform:scale(.65)}}
  @keyframes glowPulse{0%,100%{opacity:.8;transform:translate(-50%,-50%) scale(1)}50%{opacity:1;transform:translate(-50%,-50%) scale(1.08)}}
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">RFX<span>.</span></div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg-glow"></div>
  <div class="hero-grid-lines"></div>
  <div class="hero-label">RFX Studio</div>
  <div class="hero-name">RAHUL</div>
  <div class="hero-sub">Video Editing &amp; Motion Graphics</div>
  <div class="hero-location"><span>📍</span>Bengaluru, India</div>
  <div class="hero-btns">
    <a href="#contact" class="btn-primary">Hire Me</a>
    <a href="#about" class="btn-outline">About Me →</a>
  </div>
  <div class="scroll-hint">
    <div class="scroll-line"></div>
    Scroll
  </div>
</section>

<!-- STATS -->
<div class="section-wrap" style="padding-top:20px;">
  <div class="stats-card">
    <div class="stat-item">
      <div class="stat-label">Experience</div>
      <div class="stat-value">2+</div>
      <div class="stat-label" style="margin-top:4px;">Years</div>
    </div>
    <div class="stat-item">
      <div class="stat-label">Projects</div>
      <div class="stat-value">20+</div>
      <div class="stat-label" style="margin-top:4px;">Completed</div>
    </div>
    <div class="stat-item">
      <div class="stat-label">Primary Tool</div>
      <div class="stat-value sm">Alight Motion</div>
    </div>
    <div class="stat-item">
      <div class="stat-label">Secondary</div>
      <div class="stat-value sm">Node Video</div>
    </div>
    <div class="stat-item full">
      <div class="stat-label">Specialty</div>
      <div class="stat-value sm">Motion Graphics &amp; Short-Form Reels</div>
    </div>
  </div>
</div>

<!-- ABOUT -->
<div class="section-wrap" id="about">
  <div class="about-card">
    <div class="about-header">
      <div class="profile-img">
        <img src="data:image/webp;base64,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
