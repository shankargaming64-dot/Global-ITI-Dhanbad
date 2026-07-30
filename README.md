# Global-ITI-Dhanbad
A Website of Global ITI College Dhanbad
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Global Pvt ITI — Hari Narayan Nagar, Barmasia, Dhanbad</title>
<meta name="description" content="Global Pvt ITI, Barmasia, Dhanbad — NCVT-affiliated Craftsman Training in Electrician &amp; Fitter, run under the aegis of Lok Vikas Trust.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@500;600;700&family=Inter:wght@400;500;600;700&family=Share+Tech+Mono&family=IBM+Plex+Mono:wght@500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --charcoal:#14161A;
    --steel:#242B32;
    --steel-line:#3A4450;
    --yellow:#F5B400;
    --yellow-dim:#C99000;
    --paper:#FAF6EC;
    --paper-dim:#EFE8D6;
    --ink:#1B1D21;
    --ink-soft:#54595F;
    --red:#D7263D;
    --purple:#5B2E90;
    --c-lg:16px;
    --c-md:12px;
    --c-sm:7px;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;background:var(--paper);color:var(--ink);
    font-family:'Inter',sans-serif;font-size:16px;line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3,h4{font-family:'Oswald',sans-serif;text-transform:uppercase;margin:0;color:var(--ink);letter-spacing:0.01em;}
  p{margin:0;}
  a{color:inherit;text-decoration:none;}
  img,svg{display:block;max-width:100%;}
  ul{margin:0;padding:0;list-style:none;}
  button{font-family:inherit;}
  .wrap{max-width:1180px;margin:0 auto;padding-inline:24px;}
  .eyebrow{font-family:'IBM Plex Mono',monospace;font-weight:600;font-size:12.5px;letter-spacing:0.14em;text-transform:uppercase;color:var(--yellow-dim);}
  section .eyebrow{color:var(--purple);}
  :focus-visible{outline:3px solid var(--purple);outline-offset:2px;}
  .plate{clip-path:polygon(var(--c-lg) 0,100% 0,100% calc(100% - var(--c-lg)),calc(100% - var(--c-lg)) 100%,0 100%,0 var(--c-lg));}
  .plate-sm{clip-path:polygon(var(--c-md) 0,100% 0,100% calc(100% - var(--c-md)),calc(100% - var(--c-md)) 100%,0 100%,0 var(--c-md));}
  .hazard{height:9px;background-image:repeating-linear-gradient(135deg,var(--charcoal) 0 14px,var(--yellow) 14px 28px);}

  /* ---------- NAV ---------- */
  .nav{position:sticky;top:0;z-index:80;background:var(--charcoal);border-bottom:1px solid #000;}
  .nav-row{display:flex;align-items:center;justify-content:space-between;height:76px;gap:16px;}
  .brand{display:flex;align-items:center;gap:12px;flex:0 0 auto;}
  .brand-mark{width:44px;height:44px;flex:0 0 auto;}
  .brand-text{display:flex;flex-direction:column;line-height:1.15;}
  .brand-text strong{font-family:'Oswald',sans-serif;font-weight:700;font-size:18px;color:var(--paper);letter-spacing:0.02em;}
  .brand-text span{font-family:'IBM Plex Mono',monospace;font-size:10px;color:var(--yellow-dim);letter-spacing:0.06em;text-transform:uppercase;}
  .nav-links{display:flex;align-items:center;gap:6px;flex:1 1 auto;justify-content:center;}
  .nav-links > a{font-family:'IBM Plex Mono',monospace;font-size:12.5px;letter-spacing:0.03em;color:#C9CDD3;text-transform:uppercase;padding:9px 10px;border-bottom:2px solid transparent;transition:color .15s ease,border-color .15s ease;}
  .nav-links > a:hover{color:var(--yellow);border-color:var(--yellow);}
  .dropdown{position:relative;}
  .dropdown-trigger{background:none;border:none;color:#C9CDD3;font-family:'IBM Plex Mono',monospace;font-size:12.5px;letter-spacing:0.03em;text-transform:uppercase;display:flex;align-items:center;gap:5px;cursor:pointer;padding:9px 10px;border-bottom:2px solid transparent;}
  .dropdown-trigger svg{width:9px;height:9px;transition:transform .15s ease;}
  .dropdown.open .dropdown-trigger{color:var(--yellow);border-color:var(--yellow);}
  .dropdown.open .dropdown-trigger svg{transform:rotate(180deg);}
  .dropdown-panel{display:none;position:absolute;top:calc(100% + 1px);left:0;background:var(--charcoal);border:1px solid var(--steel-line);min-width:236px;padding:8px;flex-direction:column;gap:1px;z-index:90;}
  .dropdown-panel-wide{min-width:270px;}
  .dropdown.open .dropdown-panel{display:flex;}
  .dropdown-panel a{padding:10px 12px;font-family:'IBM Plex Mono',monospace;font-size:12px;letter-spacing:0.02em;color:#C9CDD3;white-space:normal;}
  .dropdown-panel a:hover{background:#1D232B;color:var(--yellow);}
  .nav-cta{flex:0 0 auto;background:var(--yellow);color:var(--charcoal);font-family:'IBM Plex Mono',monospace;font-weight:600;font-size:12px;letter-spacing:0.05em;text-transform:uppercase;padding:11px 18px;}
  .nav-cta:hover{background:#fff;}
  .burger{display:none;background:none;border:1px solid var(--steel-line);padding:9px 11px;cursor:pointer;flex:0 0 auto;}
  .burger span{display:block;width:20px;height:2px;background:var(--paper);margin:4px 0;}

  /* ---------- HERO ---------- */
  .hero{position:relative;overflow:hidden;background:var(--charcoal);color:var(--paper);padding:80px 0 56px;}
  .hero::before{content:"";position:absolute;top:-40%;right:-14%;width:640px;height:640px;background-image:repeating-linear-gradient(135deg,var(--yellow) 0 16px,transparent 16px 32px);opacity:.14;transform:rotate(8deg);clip-path:circle(45% at 50% 50%);pointer-events:none;}
  .hero-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:56px;align-items:center;position:relative;}
  .hero h1{font-size:clamp(32px,5vw,54px);line-height:1.05;margin:14px 0 18px;color:var(--paper);}
  .hero h1 em{font-style:normal;color:var(--yellow);}
  .hero p.lead{font-size:16.5px;color:#C9CDD3;max-width:52ch;margin-bottom:28px;}
  .hero-ctas{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:36px;}
  .btn{display:inline-flex;align-items:center;gap:8px;font-family:'IBM Plex Mono',monospace;font-weight:600;font-size:13px;letter-spacing:0.05em;text-transform:uppercase;padding:15px 26px;border:2px solid transparent;cursor:pointer;transition:transform .12s ease,background .15s ease,color .15s ease,border-color .15s ease;}
  .btn:hover{transform:translateY(-2px);}
  .btn-primary{background:var(--yellow);color:var(--charcoal);}
  .btn-primary:hover{background:#fff;}
  .btn-outline{background:transparent;color:var(--paper);border-color:#4A5563;}
  .btn-outline:hover{border-color:var(--yellow);color:var(--yellow);}
  .btn-dark{background:var(--charcoal);color:var(--paper);}
  .btn-dark:hover{background:#000;}
  .trust-row{display:flex;gap:0;flex-wrap:wrap;border-top:1px solid #2A323C;padding-top:20px;}
  .trust-item{flex:1 1 150px;padding-right:16px;}
  .trust-item strong{display:block;font-family:'Oswald',sans-serif;font-size:14px;color:var(--paper);text-transform:none;letter-spacing:0;margin-bottom:3px;}
  .trust-item span{font-family:'IBM Plex Mono',monospace;font-size:10.5px;color:#8B93A0;letter-spacing:0.03em;}
  .hero-plate{background:var(--steel);border:1px solid var(--steel-line);padding:28px 26px;position:relative;}
  .hero-plate .eyebrow{color:var(--yellow-dim);}
  .hero-plate h3{color:var(--paper);font-size:19px;margin:10px 0 16px;line-height:1.32;}
  .hero-plate ul li{display:flex;justify-content:space-between;gap:10px;font-family:'IBM Plex Mono',monospace;font-size:12px;color:#B7BEC8;padding:10px 0;border-top:1px dashed #3C4653;}
  .hero-plate ul li:first-child{border-top:none;}
  .hero-plate ul li b{color:var(--paper);font-weight:600;text-align:right;}

  /* ---------- LED TICKER ---------- */
  .ticker{background:#0B0C0E;border-bottom:1px solid #000;overflow:hidden;position:relative;padding:13px 0;}
  .ticker::before,.ticker::after{content:"";position:absolute;top:0;bottom:0;width:60px;z-index:2;}
  .ticker::before{left:0;background:linear-gradient(90deg,#0B0C0E,transparent);}
  .ticker::after{right:0;background:linear-gradient(270deg,#0B0C0E,transparent);}
  .ticker-track{display:flex;gap:60px;white-space:nowrap;width:max-content;animation:scroll-left 34s linear infinite;}
  .ticker-track span{font-family:'Share Tech Mono',monospace;font-size:14.5px;letter-spacing:0.04em;color:#F5B400;text-shadow:0 0 6px rgba(245,180,0,.55);text-transform:uppercase;}
  .ticker-track span i{color:#5A4400;font-style:normal;margin-right:14px;}
  @keyframes scroll-left{from{transform:translateX(0);}to{transform:translateX(-50%);}}

  section{padding:80px 0;}
  .section-head{max-width:660px;margin-bottom:44px;}
  .section-head h2{font-size:clamp(25px,3.2vw,36px);margin-top:10px;}
  .section-head p{color:var(--ink-soft);margin-top:14px;font-size:15.5px;}

  /* ---------- ABOUT ---------- */
  .about{background:var(--paper);}
  .about-grid{display:grid;grid-template-columns:1.1fr .9fr;gap:48px;align-items:start;}
  .about-copy p{color:var(--ink-soft);margin-bottom:15px;font-size:15.5px;}
  .about-copy p:last-child{margin-bottom:0;}
  .about-photo{overflow:hidden;margin-top:22px;}
  .about-photo img{width:100%;height:220px;object-fit:cover;object-position:center 30%;}
  .about-photo-cap{font-family:'IBM Plex Mono',monospace;font-size:10.5px;color:var(--ink-soft);letter-spacing:0.03em;margin-top:8px;}
  .nameplate{background:var(--charcoal);color:var(--paper);padding:26px;}
  .nameplate h4{color:var(--yellow);font-size:13px;letter-spacing:0.08em;margin-bottom:16px;}
  .nameplate dl{display:grid;grid-template-columns:auto 1fr;gap:9px 14px;}
  .nameplate dt{font-family:'IBM Plex Mono',monospace;font-size:10px;color:#8B93A0;text-transform:uppercase;letter-spacing:0.05em;align-self:start;padding-top:2px;}
  .nameplate dd{margin:0;font-size:13.5px;color:#E7E9EC;}
  .aegis-strip{margin-top:2px;background:var(--yellow);color:var(--charcoal);padding:12px 16px;font-family:'IBM Plex Mono',monospace;font-size:11.5px;letter-spacing:0.04em;text-transform:uppercase;text-align:center;}

  /* ---------- LEADERSHIP ---------- */
  .leadership{background:var(--paper-dim);}
  .leadership-grid{display:grid;grid-template-columns:.72fr 1.28fr;gap:44px;align-items:start;}
  .leader-photo{overflow:hidden;border-top:4px solid var(--purple);}
  .leader-photo img{width:100%;height:auto;display:block;}
  .leader-photo-cap{background:var(--charcoal);color:#B7BEC8;font-family:'IBM Plex Mono',monospace;font-size:10.5px;padding:12px 14px;letter-spacing:0.02em;}
  .tabs{display:flex;gap:2px;margin-bottom:22px;}
  .tab-btn{background:var(--paper);color:var(--ink-soft);border:1px solid #DDD4BC;padding:12px 20px;font-family:'IBM Plex Mono',monospace;font-size:12px;letter-spacing:0.04em;text-transform:uppercase;cursor:pointer;}
  .tab-btn.active{background:var(--yellow);color:var(--charcoal);border-color:var(--yellow);font-weight:600;}
  .tab-panel{display:none;}
  .tab-panel.active{display:block;}
  .tab-panel p{color:var(--ink-soft);font-size:15.5px;margin-bottom:14px;}
  .tab-panel p:last-child{margin-bottom:0;}
  .tab-sign{font-family:'Oswald',sans-serif;text-transform:none;font-size:15px;color:var(--ink);margin-top:18px;}
  .tab-sign span{display:block;font-family:'IBM Plex Mono',monospace;font-size:10.5px;color:var(--ink-soft);text-transform:uppercase;letter-spacing:0.04em;margin-top:3px;}

  /* ---------- FEATURES / FACILITIES ---------- */
  .features{background:var(--paper);}
  .facilities{background:var(--paper-dim);}
  .feature-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:2px;background:var(--charcoal);}
  .feature-grid.cols-4{grid-template-columns:repeat(4,1fr);}
  .feature-card{background:var(--paper);padding:30px 24px;}
  .facilities .feature-card{background:var(--paper-dim);}
  .f-icon{width:36px;height:36px;color:var(--purple);margin-bottom:16px;}
  .feature-card h3{font-size:16px;margin-bottom:9px;text-transform:none;letter-spacing:0;}
  .feature-card p{color:var(--ink-soft);font-size:14px;}

  /* ---------- TRADES ---------- */
  .trades{background:var(--paper);}
  .trade-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:22px;}
  .trade-card{background:var(--charcoal);color:var(--paper);padding:30px 28px 26px;border-top:4px solid var(--yellow);display:flex;flex-direction:column;gap:16px;}
  .trade-top{display:flex;align-items:flex-start;justify-content:space-between;gap:10px;}
  .t-icon{width:32px;height:32px;color:var(--yellow);flex:0 0 auto;}
  .trade-code{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--charcoal);background:var(--yellow);padding:4px 9px;letter-spacing:0.04em;white-space:nowrap;}
  .trade-card h3{font-size:22px;text-transform:none;letter-spacing:0;color:var(--paper);}
  .trade-card p{color:#AEB4BC;font-size:14.5px;}
  .trade-tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:2px;}
  .trade-tags span{font-family:'IBM Plex Mono',monospace;font-size:10.5px;color:#9AA1AC;border:1px solid #3A4450;padding:5px 9px;letter-spacing:0.02em;}

  /* ---------- PLACEMENTS ---------- */
  .placements{background:var(--charcoal);color:var(--paper);}
  .placements .eyebrow{color:var(--yellow-dim);}
  .placements .section-head p{color:#9AA1AC;}
  .badge-row{display:flex;flex-wrap:wrap;gap:14px;margin-top:8px;}
  .badge-pill{font-family:'Oswald',sans-serif;font-size:15px;letter-spacing:0.02em;color:var(--paper);background:var(--steel);border:1px solid var(--steel-line);padding:14px 22px;}

  /* ---------- ADMISSION ---------- */
  .admission{background:var(--paper-dim);}
  .steps{display:grid;grid-template-columns:repeat(4,1fr);gap:2px;background:var(--charcoal);margin-bottom:40px;}
  .step{background:var(--paper);padding:28px 22px;position:relative;}
  .step-num{font-family:'IBM Plex Mono',monospace;font-size:32px;font-weight:600;color:#E4DCC5;line-height:1;margin-bottom:18px;}
  .step h4{font-size:15px;color:var(--ink);text-transform:none;letter-spacing:0;margin-bottom:8px;}
  .step p{font-size:13.5px;color:var(--ink-soft);}
  .admission-cta{display:flex;align-items:center;justify-content:space-between;gap:20px;flex-wrap:wrap;border-top:1px solid #DDD4BC;padding-top:28px;}
  .admission-cta p{font-family:'Oswald',sans-serif;font-size:17px;text-transform:uppercase;color:var(--ink);}

  /* ---------- STUDENT ZONE ---------- */
  .student-zone{background:var(--paper);}
  .resource-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:2px;background:var(--charcoal);}
  .resource-card{background:var(--paper);padding:26px 22px;display:flex;flex-direction:column;gap:10px;}
  .resource-card .r-icon{width:26px;height:26px;color:var(--yellow-dim);}
  .resource-card h4{font-size:15px;text-transform:none;letter-spacing:0;}
  .resource-card p{color:var(--ink-soft);font-size:13.5px;}
  .resource-card a{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:0.04em;text-transform:uppercase;color:var(--purple);margin-top:auto;padding-top:6px;}
  .resource-card a:hover{color:var(--red);}

  /* ---------- NOTICES ---------- */
  .notices{background:var(--paper-dim);}
  .notice-row{display:grid;grid-template-columns:120px 1fr auto;gap:20px;align-items:center;padding:18px 22px;background:var(--paper);margin-bottom:2px;}
  .notice-date{font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--purple);letter-spacing:0.03em;}
  .notice-row h4{font-size:15px;text-transform:none;letter-spacing:0;color:var(--ink);}
  .notice-tag{font-family:'IBM Plex Mono',monospace;font-size:10.5px;letter-spacing:0.06em;text-transform:uppercase;padding:5px 10px;white-space:nowrap;}
  .tag-new{background:var(--red);color:#fff;}
  .tag-open{background:var(--yellow);color:var(--charcoal);}
  .tag-info{background:var(--steel-line);color:var(--paper);}

  /* ---------- DISCLOSURE ---------- */
  .disclosure{background:var(--paper);}
  .disclosure-note{font-size:15px;color:var(--ink-soft);max-width:64ch;margin-bottom:30px;}
  .disc-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:#DDD4BC;border:1px solid #DDD4BC;}
  .disc-item{background:var(--paper);padding:16px 18px;display:flex;align-items:center;gap:10px;font-size:13.5px;color:var(--ink);}
  .disc-item svg{width:15px;height:15px;color:var(--purple);flex:0 0 auto;}

  /* ---------- GALLERY ---------- */
  .gallery{background:var(--paper-dim);}
  .gallery-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:14px;}
  .gallery-item{overflow:hidden;position:relative;}
  .gallery-item img{width:100%;height:100%;object-fit:cover;display:block;}
  .gallery-item:first-child{grid-row:span 2;}
  .gallery-cap{position:absolute;left:0;right:0;bottom:0;background:linear-gradient(0deg,rgba(20,22,26,.88),transparent);color:var(--paper);font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:0.03em;padding:26px 14px 12px;}

  /* ---------- CONTACT ---------- */
  .contact{background:var(--paper);}
  .contact-grid{display:grid;grid-template-columns:.62fr 1.38fr;gap:2px;background:var(--charcoal);}
  .contact-info{background:var(--charcoal);color:var(--paper);padding:36px 30px;}
  .contact-info h4{color:var(--yellow);font-size:12.5px;letter-spacing:0.08em;margin-bottom:20px;}
  .contact-item{margin-bottom:20px;}
  .contact-item:last-child{margin-bottom:0;}
  .contact-item span{display:block;font-family:'IBM Plex Mono',monospace;font-size:10px;color:#8B93A0;text-transform:uppercase;letter-spacing:0.05em;margin-bottom:5px;}
  .contact-item p, .contact-item a{font-size:14.5px;color:#E7E9EC;}
  .contact-right{display:grid;grid-template-rows:auto 1fr;background:var(--paper);}
  .map-holder{background:var(--steel);min-height:230px;}
  .map-holder iframe{width:100%;height:100%;min-height:230px;border:0;filter:grayscale(.25) contrast(1.05);}
  .contact-form{padding:28px 30px;display:flex;flex-direction:column;gap:14px;}
  .contact-form .form-row{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
  .contact-form label{display:block;font-family:'IBM Plex Mono',monospace;font-size:10.5px;text-transform:uppercase;letter-spacing:0.05em;color:var(--ink-soft);margin-bottom:6px;}
  .contact-form input,.contact-form textarea{width:100%;border:1px solid #DDD4BC;background:var(--paper-dim);padding:12px 13px;font-family:'Inter',sans-serif;font-size:14px;color:var(--ink);}
  .contact-form textarea{resize:vertical;min-height:90px;}
  .contact-form small{color:var(--ink-soft);font-size:12px;}

  /* ---------- FOOTER ---------- */
  footer{background:var(--charcoal);color:#9AA1AC;padding:56px 0 0;}
  .footer-grid{display:grid;grid-template-columns:1.3fr 1fr 1fr 1.15fr;gap:36px;padding-bottom:40px;}
  .footer-brand .brand{margin-bottom:14px;}
  .footer-brand p{font-size:13.5px;color:#9AA1AC;max-width:36ch;}
  footer h5{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:0.08em;text-transform:uppercase;color:var(--paper);margin-bottom:15px;}
  footer ul li{margin-bottom:10px;font-size:13.5px;}
  footer ul li a:hover{color:var(--yellow);}
  .counter-box{display:inline-flex;gap:2px;margin-top:6px;}
  .counter-box span{background:#0B0C0E;color:var(--yellow);font-family:'Share Tech Mono',monospace;font-size:15px;padding:5px 6px;border:1px solid #2A323C;}
  .counter-label{font-family:'IBM Plex Mono',monospace;font-size:10px;color:#6B7280;letter-spacing:0.04em;text-transform:uppercase;margin-top:8px;}
  .social-row{display:flex;gap:10px;margin-top:16px;}
  .social-row a{width:34px;height:34px;border:1px solid var(--steel-line);display:flex;align-items:center;justify-content:center;}
  .social-row a svg{width:15px;height:15px;color:#B7BEC8;}
  .social-row a:hover{border-color:var(--yellow);}
  .social-row a:hover svg{color:var(--yellow);}
  .footer-bottom{border-top:1px solid #2A323C;padding:18px 0;display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;font-family:'IBM Plex Mono',monospace;font-size:11px;color:#6B7280;}

  .reveal{opacity:0;transform:translateY(18px);transition:opacity .6s ease,transform .6s ease;}
  .reveal.in{opacity:1;transform:translateY(0);}

  @media (prefers-reduced-motion:reduce){
    html{scroll-behavior:auto;}
    .ticker-track{animation:none;}
    .reveal{opacity:1;transform:none;transition:none;}
  }

  @media (max-width:980px){
    .hero-grid{grid-template-columns:1fr;}
    .about-grid{grid-template-columns:1fr;}
    .leadership-grid{grid-temp
