<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chanuka Wasundara — UI/UX Designer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Syne:wght@400;500;600;700;800&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,300&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #060810;
  --bg2: #0a0d17;
  --surface: #0f1525;
  --surface2: #141b2e;
  --accent: #00e5c0;
  --accent2: #7b5fff;
  --accent3: #ff6b6b;
  --gold: #ffd166;
  --text: #eef2ff;
  --muted: #5a6480;
  --muted2: #8892b0;
  --border: rgba(255,255,255,0.06);
  --border2: rgba(255,255,255,0.1);
  --glow: rgba(0,229,192,0.15);
  --radius: 14px;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;-webkit-font-smoothing:antialiased}
body{background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;overflow-x:hidden;cursor:none}

/* ─── NOISE TEXTURE ─────────────────────────── */
body::before{
  content:'';position:fixed;inset:0;z-index:0;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events:none;opacity:0.5;
}

/* ─── CURSOR ──────────────────────────────────  */
.cursor{width:10px;height:10px;background:var(--accent);border-radius:50%;position:fixed;top:0;left:0;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);transition:transform 0.08s ease,width 0.2s ease,height 0.2s ease,background 0.2s ease;mix-blend-mode:difference}
.cursor-ring{width:38px;height:38px;border:1.5px solid rgba(0,229,192,0.5);border-radius:50%;position:fixed;top:0;left:0;pointer-events:none;z-index:9998;transform:translate(-50%,-50%);transition:all 0.18s cubic-bezier(0.16,1,0.3,1)}
.cursor.hovered{width:18px;height:18px;background:rgba(0,229,192,0.6)}
.cursor-ring.hovered{width:52px;height:52px;border-color:var(--accent);background:rgba(0,229,192,0.05)}

/* ─── NAV ──────────────────────────────────── */
nav{position:fixed;top:0;left:0;right:0;z-index:200;display:flex;align-items:center;justify-content:space-between;padding:1.4rem 3rem;transition:all 0.4s ease}
nav.scrolled{background:rgba(6,8,16,0.85);backdrop-filter:blur(20px);-webkit-backdrop-filter:blur(20px);border-bottom:1px solid var(--border);padding:1rem 3rem}
.nav-logo{font-family:'Bebas Neue',sans-serif;font-size:1.5rem;letter-spacing:0.12em;color:var(--accent);cursor:none;text-decoration:none;position:relative;z-index:2}
.nav-links{display:flex;gap:2.5rem;list-style:none;align-items:center}
.nav-links a{font-family:'Syne',sans-serif;font-size:0.73rem;font-weight:600;letter-spacing:0.18em;text-transform:uppercase;text-decoration:none;color:var(--muted2);transition:color 0.3s;cursor:none;position:relative}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;width:0;height:1.5px;background:var(--accent);transition:width 0.3s ease}
.nav-links a:hover,.nav-links a.active{color:var(--accent)}
.nav-links a:hover::after,.nav-links a.active::after{width:100%}
.nav-cta{font-family:'Syne',sans-serif;font-size:0.73rem;font-weight:700;letter-spacing:0.12em;text-transform:uppercase;text-decoration:none;color:#060810;background:var(--accent);padding:0.55rem 1.4rem;border-radius:6px;cursor:none;transition:all 0.3s;white-space:nowrap}
.nav-cta:hover{background:#00ffd5;transform:translateY(-2px);box-shadow:0 6px 24px rgba(0,229,192,0.4)}

/* Hamburger */
.hamburger{display:none;flex-direction:column;gap:5px;cursor:none;z-index:201;padding:4px}
.hamburger span{width:24px;height:2px;background:var(--text);border-radius:2px;transition:all 0.3s}
.hamburger.open span:nth-child(1){transform:translateY(7px) rotate(45deg)}
.hamburger.open span:nth-child(2){opacity:0;transform:scaleX(0)}
.hamburger.open span:nth-child(3){transform:translateY(-7px) rotate(-45deg)}
.mobile-menu{display:none;position:fixed;inset:0;background:rgba(6,8,16,0.97);backdrop-filter:blur(20px);z-index:200;flex-direction:column;align-items:center;justify-content:center;gap:2.5rem}
.mobile-menu.open{display:flex}
.mobile-menu a{font-family:'Bebas Neue',sans-serif;font-size:2.5rem;letter-spacing:0.1em;color:var(--text);text-decoration:none;cursor:none;transition:color 0.3s;opacity:0;transform:translateY(20px);animation:mobileIn 0.4s ease forwards}
.mobile-menu a:hover{color:var(--accent)}
@keyframes mobileIn{to{opacity:1;transform:translateY(0)}}

/* ─── HERO ──────────────────────────────────── */
.hero{min-height:100vh;display:flex;flex-direction:column;justify-content:center;padding:7rem 3rem 4rem;position:relative;overflow:hidden}
.hero-bg{position:absolute;inset:0;z-index:0}
.orb{position:absolute;border-radius:50%;filter:blur(80px);pointer-events:none;animation:orbFloat 12s ease-in-out infinite}
.orb1{width:700px;height:700px;background:radial-gradient(circle,rgba(0,229,192,0.1),transparent 70%);top:-200px;right:-100px;animation-delay:0s}
.orb2{width:500px;height:500px;background:radial-gradient(circle,rgba(123,95,255,0.12),transparent 70%);bottom:-100px;left:-100px;animation-delay:-4s}
.orb3{width:350px;height:350px;background:radial-gradient(circle,rgba(255,107,107,0.07),transparent 70%);top:40%;left:40%;animation-delay:-8s}
@keyframes orbFloat{0%,100%{transform:translate(0,0) scale(1)}33%{transform:translate(30px,-20px) scale(1.05)}66%{transform:translate(-20px,30px) scale(0.95)}}

.grid-dots{position:absolute;inset:0;background-image:radial-gradient(rgba(255,255,255,0.07) 1px,transparent 1px);background-size:40px 40px;mask-image:radial-gradient(ellipse 80% 80% at 50% 50%,black 20%,transparent 100%)}

.hero-inner{position:relative;z-index:2;max-width:900px}
.hero-badge{display:inline-flex;align-items:center;gap:0.6rem;background:rgba(0,229,192,0.07);border:1px solid rgba(0,229,192,0.18);color:var(--accent);font-family:'Syne',sans-serif;font-size:0.7rem;font-weight:700;letter-spacing:0.22em;text-transform:uppercase;padding:0.45rem 1.1rem;border-radius:100px;margin-bottom:2.2rem;animation:fadeUp 0.7s ease both}
.hero-badge::before{content:'';width:6px;height:6px;background:var(--accent);border-radius:50%;box-shadow:0 0 8px var(--accent);animation:blink 1.5s ease infinite}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0.2}}

.hero-name{font-family:'Bebas Neue',sans-serif;font-size:clamp(4.5rem,10vw,8.5rem);line-height:0.88;letter-spacing:0.02em;animation:fadeUp 0.7s 0.1s ease both}
.hero-name .line2{color:transparent;-webkit-text-stroke:1.5px rgba(238,242,255,0.25)}
.hero-name .accent-word{color:var(--accent)}

.hero-role-wrap{display:flex;align-items:center;gap:1rem;margin-top:1.8rem;animation:fadeUp 0.7s 0.2s ease both}
.hero-role-divider{width:40px;height:1px;background:var(--accent);opacity:0.5}
.hero-role{font-family:'Syne',sans-serif;font-size:0.9rem;font-weight:500;color:var(--muted2);letter-spacing:0.05em}
#typewriter{color:var(--accent);font-weight:700}
.cursor-blink{display:inline-block;width:2px;height:1em;background:var(--accent);margin-left:2px;animation:blink 0.8s ease infinite;vertical-align:middle}

.hero-desc{font-size:1rem;line-height:1.8;color:rgba(238,242,255,0.55);margin-top:1.6rem;max-width:560px;animation:fadeUp 0.7s 0.3s ease both}

.hero-actions{display:flex;align-items:center;gap:1.25rem;margin-top:2.8rem;animation:fadeUp 0.7s 0.4s ease both}
.btn{display:inline-flex;align-items:center;gap:0.6rem;padding:0.85rem 2rem;border-radius:8px;font-family:'Syne',sans-serif;font-weight:700;font-size:0.8rem;letter-spacing:0.1em;text-transform:uppercase;text-decoration:none;transition:all 0.3s;cursor:none;position:relative;overflow:hidden}
.btn::before{content:'';position:absolute;inset:0;background:rgba(255,255,255,0.08);transform:translateX(-110%) skewX(-15deg);transition:transform 0.4s ease}
.btn:hover::before{transform:translateX(110%) skewX(-15deg)}
.btn-primary{background:var(--accent);color:#060810;box-shadow:0 0 0 rgba(0,229,192,0)}
.btn-primary:hover{background:#00ffd5;transform:translateY(-3px);box-shadow:0 10px 40px rgba(0,229,192,0.4)}
.btn-outline{border:1px solid rgba(255,255,255,0.12);color:var(--text)}
.btn-outline:hover{border-color:var(--accent);color:var(--accent);transform:translateY(-3px);background:rgba(0,229,192,0.05)}
.btn-icon{font-size:1rem;transition:transform 0.3s}
.btn:hover .btn-icon{transform:translateX(3px)}

.hero-stats{display:flex;gap:3rem;margin-top:3.5rem;animation:fadeUp 0.7s 0.5s ease both;padding-top:2rem;border-top:1px solid var(--border)}
.hero-stat-num{font-family:'Bebas Neue',sans-serif;font-size:2.4rem;color:var(--accent);line-height:1}
.hero-stat-label{font-family:'Syne',sans-serif;font-size:0.68rem;font-weight:600;color:var(--muted);letter-spacing:0.08em;text-transform:uppercase;margin-top:0.2rem}

.hero-socials{position:absolute;right:3rem;bottom:4rem;z-index:2;display:flex;flex-direction:column;align-items:center;gap:0.8rem;animation:fadeUp 0.7s 0.6s ease both}
.hero-socials::after{content:'';width:1px;height:60px;background:linear-gradient(to bottom,var(--border2),transparent);margin-top:0.4rem}
.social-pill{display:flex;align-items:center;justify-content:center;width:38px;height:38px;border:1px solid var(--border);border-radius:10px;text-decoration:none;color:var(--muted2);font-size:0.8rem;transition:all 0.3s;cursor:none;font-family:'Syne',sans-serif;font-weight:700;font-size:0.65rem;letter-spacing:0.05em}
.social-pill:hover{border-color:var(--accent);color:var(--accent);background:rgba(0,229,192,0.08);transform:translateX(-3px)}

.scroll-hint{position:absolute;bottom:2.5rem;left:50%;transform:translateX(-50%);z-index:2;display:flex;flex-direction:column;align-items:center;gap:0.6rem;font-family:'Syne',sans-serif;font-size:0.62rem;font-weight:600;letter-spacing:0.25em;text-transform:uppercase;color:var(--muted);animation:fadeUp 1s 1s ease both}
.scroll-mouse{width:22px;height:34px;border:1.5px solid var(--muted);border-radius:11px;display:flex;justify-content:center;padding-top:6px}
.scroll-dot{width:3px;height:8px;background:var(--accent);border-radius:2px;animation:scrollDot 2s ease infinite}
@keyframes scrollDot{0%{transform:translateY(0);opacity:1}80%{transform:translateY(10px);opacity:0}100%{transform:translateY(0);opacity:1}}

@keyframes fadeUp{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}

/* ─── MARQUEE ──────────────────────────────── */
.marquee-section{padding:2rem 0;border-top:1px solid var(--border);border-bottom:1px solid var(--border);background:var(--bg2);overflow:hidden;position:relative;z-index:1}
.marquee-track{display:flex;gap:0;animation:marqueeScroll 25s linear infinite}
.marquee-track:hover{animation-play-state:paused}
.marquee-item{display:flex;align-items:center;gap:1rem;padding:0 2rem;white-space:nowrap;font-family:'Syne',sans-serif;font-size:0.75rem;font-weight:600;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted)}
.marquee-dot{width:5px;height:5px;background:var(--accent);border-radius:50%;opacity:0.6;flex-shrink:0}
@keyframes marqueeScroll{0%{transform:translateX(0)}100%{transform:translateX(-50%)}}

/* ─── SECTIONS ─────────────────────────────── */
section{padding:7rem 3rem;position:relative}
.container{max-width:1200px;margin:0 auto}
.section-label{font-family:'Syne',sans-serif;font-size:0.68rem;font-weight:700;letter-spacing:0.3em;text-transform:uppercase;color:var(--accent);margin-bottom:0.75rem;display:block}
.section-title{font-family:'Bebas Neue',sans-serif;font-size:clamp(2.8rem,5vw,4.5rem);line-height:0.95;letter-spacing:0.02em}
.section-title .dim{color:transparent;-webkit-text-stroke:1px rgba(238,242,255,0.2)}
.section-desc{font-size:1rem;line-height:1.75;color:rgba(238,242,255,0.5);max-width:540px;margin-top:1rem}
.section-header{display:flex;flex-direction:column;margin-bottom:4rem}

/* ─── ABOUT / PROCESS ─────────────────────── */
#about{background:var(--bg2)}
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:center}
.about-photo-wrap{position:relative}
.about-photo{width:100%;max-width:420px;aspect-ratio:4/5;background:linear-gradient(135deg,var(--surface) 0%,var(--surface2) 100%);border-radius:24px;border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-family:'Bebas Neue',sans-serif;font-size:5rem;color:rgba(0,229,192,0.15);position:relative;overflow:hidden}
.about-photo::before{content:'CW';position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-family:'Bebas Neue',sans-serif;font-size:8rem;color:rgba(0,229,192,0.06);letter-spacing:0.05em}
.about-photo-badge{position:absolute;bottom:-1rem;right:-1rem;background:var(--surface);border:1px solid rgba(0,229,192,0.2);border-radius:14px;padding:1rem 1.4rem;backdrop-filter:blur(10px)}
.about-photo-badge .badge-num{font-family:'Bebas Neue',sans-serif;font-size:1.8rem;color:var(--accent);line-height:1}
.about-photo-badge .badge-text{font-family:'Syne',sans-serif;font-size:0.7rem;color:var(--muted);margin-top:0.1rem}
.about-photo-ring{position:absolute;top:-1rem;left:-1rem;width:80px;height:80px;border:1px solid rgba(0,229,192,0.15);border-radius:50%;animation:spin 20s linear infinite}
.about-photo-ring2{position:absolute;bottom:-2rem;right:2rem;width:50px;height:50px;border:1px solid rgba(123,95,255,0.2);border-radius:50%;animation:spin 15s linear infinite reverse}
@keyframes spin{to{transform:rotate(360deg)}}

.about-content{}
.about-text{font-size:1.05rem;line-height:1.85;color:rgba(238,242,255,0.65);margin-bottom:2.5rem}
.about-text strong{color:var(--text);font-weight:500}
.process-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:2rem}
.process-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.4rem;transition:border-color 0.3s,transform 0.3s}
.process-card:hover{border-color:rgba(0,229,192,0.2);transform:translateY(-3px)}
.process-num{font-family:'Bebas Neue',sans-serif;font-size:0.9rem;color:var(--accent);opacity:0.6;letter-spacing:0.15em}
.process-name{font-family:'Syne',sans-serif;font-size:0.88rem;font-weight:700;margin-top:0.4rem;margin-bottom:0.3rem}
.process-desc{font-size:0.78rem;color:var(--muted2);line-height:1.6}

/* ─── SKILLS ──────────────────────────────── */
.skills-tabs{display:flex;gap:0.5rem;margin-bottom:2.5rem;flex-wrap:wrap}
.skill-tab{font-family:'Syne',sans-serif;font-size:0.72rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;padding:0.5rem 1.2rem;border-radius:6px;border:1px solid var(--border);color:var(--muted2);background:transparent;cursor:none;transition:all 0.3s}
.skill-tab.active,.skill-tab:hover{border-color:var(--accent);color:var(--accent);background:rgba(0,229,192,0.07)}
.skills-panel{display:none}
.skills-panel.active{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:1.25rem;animation:fadeUp 0.4s ease}
.skill-card{background:var(--surface);border:1px solid var(--border);border-radius:18px;padding:1.75rem;transition:all 0.35s;position:relative;overflow:hidden}
.skill-card::after{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:var(--skill-color,var(--accent));transform:scaleX(0);transform-origin:left;transition:transform 0.4s ease}
.skill-card:hover{transform:translateY(-5px);border-color:rgba(255,255,255,0.12)}
.skill-card:hover::after{transform:scaleX(1)}
.skill-icon-wrap{width:44px;height:44px;border-radius:11px;display:flex;align-items:center;justify-content:center;font-size:1.4rem;margin-bottom:1.1rem;background:rgba(255,255,255,0.04);border:1px solid var(--border)}
.skill-cat{font-family:'Syne',sans-serif;font-size:0.9rem;font-weight:700;margin-bottom:1rem;color:var(--text)}
.skill-tags{display:flex;flex-wrap:wrap;gap:0.45rem}
.stag{background:rgba(255,255,255,0.04);border:1px solid var(--border);border-radius:5px;padding:0.28rem 0.65rem;font-size:0.7rem;font-family:'Syne',sans-serif;font-weight:600;color:var(--muted2);letter-spacing:0.03em;transition:all 0.25s}
.skill-card:hover .stag{border-color:rgba(255,255,255,0.1);color:var(--text)}

/* ─── EXPERIENCE ──────────────────────────── */
#experience{background:var(--bg2)}
.exp-layout{display:grid;grid-template-columns:1fr 1.4fr;gap:4rem;align-items:start}
.exp-list{display:flex;flex-direction:column;gap:0.75rem}
.exp-item{padding:1.5rem 1.75rem;background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);cursor:none;transition:all 0.3s;position:relative;overflow:hidden}
.exp-item::before{content:'';position:absolute;left:0;top:0;bottom:0;width:3px;background:var(--accent);transform:scaleY(0);transition:transform 0.3s;transform-origin:top}
.exp-item.active,.exp-item:hover{border-color:rgba(0,229,192,0.2);background:rgba(0,229,192,0.03)}
.exp-item.active::before{transform:scaleY(1)}
.exp-period{font-family:'Syne',sans-serif;font-size:0.68rem;font-weight:700;letter-spacing:0.15em;text-transform:uppercase;color:var(--accent);margin-bottom:0.45rem}
.exp-role{font-family:'Syne',sans-serif;font-size:0.95rem;font-weight:700;margin-bottom:0.2rem}
.exp-company{font-size:0.8rem;color:var(--muted2)}

.exp-detail-panel{background:var(--surface);border:1px solid rgba(0,229,192,0.12);border-radius:20px;padding:2.5rem;position:sticky;top:8rem;min-height:340px}
.exp-detail-panel h3{font-family:'Syne',sans-serif;font-size:1.15rem;font-weight:800;margin-bottom:0.5rem}
.exp-detail-panel .epd-period{font-family:'Syne',sans-serif;font-size:0.7rem;font-weight:700;letter-spacing:0.15em;text-transform:uppercase;color:var(--accent);margin-bottom:1.75rem}
.exp-detail-panel ul{list-style:none;display:flex;flex-direction:column;gap:0.85rem}
.exp-detail-panel li{font-size:0.88rem;line-height:1.7;color:rgba(238,242,255,0.7);padding-left:1.5rem;position:relative}
.exp-detail-panel li::before{content:'▸';position:absolute;left:0;color:var(--accent);font-size:0.75rem;top:0.15rem}

/* ─── PROJECTS ────────────────────────────── */
.proj-filters{display:flex;gap:0.5rem;margin-bottom:2.5rem;flex-wrap:wrap}
.proj-filter{font-family:'Syne',sans-serif;font-size:0.7rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;padding:0.45rem 1.1rem;border-radius:6px;border:1px solid var(--border);color:var(--muted2);background:transparent;cursor:none;transition:all 0.3s}
.proj-filter.active,.proj-filter:hover{border-color:var(--accent);color:var(--accent);background:rgba(0,229,192,0.07)}
.projects-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem}
.proj-card{background:var(--surface);border:1px solid var(--border);border-radius:18px;padding:1.75rem;transition:all 0.35s;position:relative;overflow:hidden;transform-style:preserve-3d;will-change:transform}
.proj-card:hover{border-color:rgba(255,255,255,0.12);transform:translateY(-8px);box-shadow:0 30px 60px rgba(0,0,0,0.4)}
.proj-card.featured{grid-column:span 2;background:linear-gradient(135deg,rgba(0,229,192,0.05),rgba(123,95,255,0.05));border-color:rgba(0,229,192,0.12)}
.proj-card.hidden{display:none}
.proj-card-glow{position:absolute;inset:0;opacity:0;background:radial-gradient(circle at var(--mx,50%) var(--my,50%),rgba(0,229,192,0.08),transparent 60%);transition:opacity 0.3s;pointer-events:none}
.proj-card:hover .proj-card-glow{opacity:1}
.proj-type{display:inline-flex;align-items:center;gap:0.45rem;font-family:'Syne',sans-serif;font-size:0.65rem;font-weight:700;letter-spacing:0.14em;text-transform:uppercase;padding:0.25rem 0.65rem;border-radius:4px;margin-bottom:1.1rem}
.type-ux{color:var(--accent);background:rgba(0,229,192,0.1);border:1px solid rgba(0,229,192,0.2)}
.type-dev{color:var(--gold);background:rgba(255,209,102,0.1);border:1px solid rgba(255,209,102,0.2)}
.type-qa{color:var(--accent2);background:rgba(123,95,255,0.1);border:1px solid rgba(123,95,255,0.2)}
.type-android{color:var(--accent3);background:rgba(255,107,107,0.1);border:1px solid rgba(255,107,107,0.2)}
.proj-title{font-family:'Syne',sans-serif;font-size:1rem;font-weight:800;margin-bottom:0.65rem}
.proj-desc{font-size:0.83rem;line-height:1.7;color:rgba(238,242,255,0.55)}
.proj-footer{display:flex;align-items:center;justify-content:space-between;margin-top:1.4rem;padding-top:1.2rem;border-top:1px solid var(--border)}
.proj-tools{display:flex;gap:0.4rem;flex-wrap:wrap}
.tool-pill{font-size:0.67rem;font-family:'Syne',sans-serif;font-weight:600;color:var(--muted);background:rgba(255,255,255,0.03);border:1px solid var(--border);padding:0.2rem 0.55rem;border-radius:4px}
.proj-arrow{width:32px;height:32px;border:1px solid var(--border);border-radius:9px;display:flex;align-items:center;justify-content:center;color:var(--muted);font-size:0.85rem;transition:all 0.3s;flex-shrink:0}
.proj-card:hover .proj-arrow{border-color:var(--accent);color:var(--accent);background:rgba(0,229,192,0.08)}

/* ─── EDUCATION ───────────────────────────── */
#education{background:var(--bg2)}
.edu-grid{display:grid;grid-template-columns:1.2fr 1fr;gap:2.5rem;align-items:start}
.edu-card{background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:2.25rem;position:relative;overflow:hidden;transition:border-color 0.3s}
.edu-card:hover{border-color:rgba(0,229,192,0.18)}
.edu-accent-bar{position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--accent),var(--accent2))}
.edu-icon{width:52px;height:52px;border-radius:13px;background:rgba(0,229,192,0.08);border:1px solid rgba(0,229,192,0.15);display:flex;align-items:center;justify-content:center;font-size:1.5rem;margin-bottom:1.25rem}
.edu-card h3{font-family:'Syne',sans-serif;font-size:1.1rem;font-weight:800;margin-bottom:0.5rem;line-height:1.3}
.edu-institution{font-size:0.83rem;color:var(--accent);font-family:'Syne',sans-serif;font-weight:600}
.edu-period{font-size:0.75rem;color:var(--muted);margin-top:0.3rem}

.cert-stack{display:flex;flex-direction:column;gap:1rem}
.cert-card{display:flex;align-items:center;gap:1.1rem;background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.25rem;transition:all 0.3s;cursor:default}
.cert-card:hover{border-color:rgba(0,229,192,0.18);transform:translateX(5px)}
.cert-icon-box{width:42px;height:42px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:1.2rem;flex-shrink:0;background:rgba(0,229,192,0.08);border:1px solid rgba(0,229,192,0.12)}
.cert-name{font-family:'Syne',sans-serif;font-size:0.85rem;font-weight:700;margin-bottom:0.2rem}
.cert-source{font-size:0.73rem;color:var(--muted)}
.lang-wrap{display:flex;gap:0.75rem;margin-top:0.5rem}
.lang-badge{display:inline-flex;align-items:center;gap:0.4rem;background:rgba(255,255,255,0.03);border:1px solid var(--border);border-radius:6px;padding:0.35rem 0.8rem;font-family:'Syne',sans-serif;font-size:0.75rem;font-weight:600;color:var(--muted2)}

/* ─── CONTACT ─────────────────────────────── */
#contact{overflow:hidden}
.contact-bg-text{position:absolute;bottom:-2rem;left:50%;transform:translateX(-50%);font-family:'Bebas Neue',sans-serif;font-size:clamp(8rem,20vw,18rem);color:transparent;-webkit-text-stroke:1px rgba(255,255,255,0.03);white-space:nowrap;pointer-events:none;letter-spacing:0.05em;user-select:none}
.contact-inner{max-width:720px;margin:0 auto;text-align:center;position:relative;z-index:2}
.contact-big{font-family:'Bebas Neue',sans-serif;font-size:clamp(3.5rem,9vw,7rem);line-height:0.92;letter-spacing:0.02em;margin-bottom:1.5rem}
.contact-big .ca{color:var(--accent)}
.contact-sub{font-size:1rem;line-height:1.75;color:rgba(238,242,255,0.55);margin-bottom:3rem}
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:2rem}
.contact-link{display:flex;align-items:center;gap:0.85rem;background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.15rem 1.5rem;text-decoration:none;color:var(--text);font-family:'Syne',sans-serif;font-size:0.82rem;font-weight:600;transition:all 0.35s;cursor:none;text-align:left}
.contact-link:hover{border-color:var(--accent);color:var(--accent);background:rgba(0,229,192,0.05);transform:translateY(-4px);box-shadow:0 15px 40px rgba(0,0,0,0.3)}
.contact-link-icon{width:36px;height:36px;border-radius:9px;background:rgba(255,255,255,0.04);display:flex;align-items:center;justify-content:center;font-size:1rem;flex-shrink:0;border:1px solid var(--border);transition:all 0.3s}
.contact-link:hover .contact-link-icon{background:rgba(0,229,192,0.1);border-color:rgba(0,229,192,0.2)}
.contact-link-text{font-size:0.78rem;color:var(--muted);margin-top:0.1rem;font-weight:400;font-family:'DM Sans',sans-serif}
.contact-social-row{display:flex;gap:0.75rem;justify-content:center;margin-top:2rem}
.csocial{display:flex;align-items:center;justify-content:center;width:44px;height:44px;border:1px solid var(--border);border-radius:11px;text-decoration:none;color:var(--muted2);font-family:'Syne',sans-serif;font-size:0.7rem;font-weight:700;cursor:none;transition:all 0.3s}
.csocial:hover{border-color:var(--accent);color:var(--accent);background:rgba(0,229,192,0.07);transform:translateY(-3px)}

/* ─── FOOTER ──────────────────────────────── */
footer{padding:2rem 3rem;border-top:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;background:var(--bg)}
.footer-logo{font-family:'Bebas Neue',sans-serif;font-size:1.4rem;color:var(--accent);letter-spacing:0.12em}
footer p{font-size:0.75rem;color:var(--muted);font-family:'Syne',sans-serif}
.footer-status{display:flex;align-items:center;gap:0.5rem;font-family:'Syne',sans-serif;font-size:0.72rem;color:var(--muted2)}
.status-dot{width:7px;height:7px;background:#00e676;border-radius:50%;box-shadow:0 0 8px #00e676;animation:blink 2s ease infinite}

/* ─── REVEAL ──────────────────────────────── */
.reveal{opacity:0;transform:translateY(32px);transition:opacity 0.7s ease,transform 0.7s ease}
.reveal.up{transform:translateY(32px)}
.reveal.left{transform:translateX(-32px)}
.reveal.right{transform:translateX(32px)}
.reveal.visible{opacity:1;transform:translate(0,0)}

/* ─── RESPONSIVE ──────────────────────────── */
@media(max-width:960px){
  nav{padding:1.25rem 1.5rem}
  nav.scrolled{padding:0.9rem 1.5rem}
  .nav-links,.nav-cta{display:none}
  .hamburger{display:flex}
  .hero{padding:6.5rem 1.5rem 4rem;text-align:center}
  .hero-inner{margin:0 auto}
  .hero-name .line2{-webkit-text-stroke:1px rgba(238,242,255,0.15)}
  .hero-role-wrap{justify-content:center}
  .hero-actions{justify-content:center;flex-wrap:wrap}
  .hero-stats{justify-content:center;gap:2rem}
  .hero-socials{display:none}
  .scroll-hint{display:none}
  section{padding:5rem 1.5rem}
  .about-grid,.exp-layout,.edu-grid{grid-template-columns:1fr}
  .about-photo-wrap{display:none}
  .exp-detail-panel{display:none}
  .projects-grid{grid-template-columns:1fr}
  .proj-card.featured{grid-column:span 1}
  .contact-grid{grid-template-columns:1fr}
  footer{flex-direction:column;gap:1rem;text-align:center}
  .process-grid{grid-template-columns:1fr}
}
@media(max-width:600px){
  .hero-stats{gap:1.5rem;flex-wrap:wrap}
  .skills-panel.active{grid-template-columns:1fr}
}
</style>
</head>
<body>

<!-- Cursor -->
<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- Nav -->
<nav id="navbar">
  <a href="#home" class="nav-logo">CW</a>
  <ul class="nav-links" id="navLinks">
    <li><a href="#about" data-nav="about">About</a></li>
    <li><a href="#skills" data-nav="skills">Skills</a></li>
    <li><a href="#experience" data-nav="experience">Experience</a></li>
    <li><a href="#projects" data-nav="projects">Projects</a></li>
    <li><a href="#education" data-nav="education">Education</a></li>
    <li><a href="#contact" class="nav-cta">Hire Me</a></li>
  </ul>
  <div class="hamburger" id="hamburger">
    <span></span><span></span><span></span>
  </div>
</nav>

<!-- Mobile Menu -->
<div class="mobile-menu" id="mobileMenu">
  <a href="#about" onclick="closeMobile()">About</a>
  <a href="#skills" onclick="closeMobile()">Skills</a>
  <a href="#experience" onclick="closeMobile()">Experience</a>
  <a href="#projects" onclick="closeMobile()">Projects</a>
  <a href="#education" onclick="closeMobile()">Education</a>
  <a href="#contact" onclick="closeMobile()">Contact</a>
</div>

<!-- ═══ HERO ════════════════════════════════ -->
<section class="hero" id="home">
  <div class="hero-bg">
    <div class="orb orb1"></div>
    <div class="orb orb2"></div>
    <div class="orb orb3"></div>
    <div class="grid-dots"></div>
  </div>

  <div class="hero-inner">
    <div class="hero-badge">Available for Opportunities</div>
    <h1 class="hero-name">
      CHANUKA<br>
      <span class="line2">WASUN<span class="accent-word">DARA</span></span>
    </h1>
    <div class="hero-role-wrap">
      <div class="hero-role-divider"></div>
      <p class="hero-role"><span id="typewriter"></span><span class="cursor-blink"></span></p>
    </div>
    <p class="hero-desc">
      Detail-oriented designer crafting <strong style="color:var(--text)">user-centered experiences</strong> for web and mobile.
      Expert in Figma, prototyping, and AI-assisted development workflows.
    </p>
    <div class="hero-actions">
      <a href="#projects" class="btn btn-primary">View Work <span class="btn-icon">↓</span></a>
      <a href="#contact" class="btn btn-outline">Get in Touch <span class="btn-icon">→</span></a>
    </div>
    <div class="hero-stats">
      <div>
        <div class="hero-stat-num" data-count="20">0</div>
        <div class="hero-stat-label">Case Studies</div>
      </div>
      <div>
        <div class="hero-stat-num" data-count="3">0</div>
        <div class="hero-stat-label">Years Exp.</div>
      </div>
      <div>
        <div class="hero-stat-num" data-count="10">0</div>
        <div class="hero-stat-label">Projects Done</div>
      </div>
      <div>
        <div class="hero-stat-num" data-count="2">0</div>
        <div class="hero-stat-label">Certifications</div>
      </div>
    </div>
  </div>

  <div class="hero-socials">
    <a href="mailto:chanukab2020@gmail.com" class="social-pill" title="Email">✉</a>
    <a href="https://linkedin.com" class="social-pill" title="LinkedIn">in</a>
    <a href="https://behance.net" class="social-pill" title="Behance">Be</a>
    <a href="https://dribbble.com" class="social-pill" title="Dribbble">Dr</a>
    <a href="https://github.com" class="social-pill" title="GitHub">GH</a>
  </div>

  <div class="scroll-hint">
    <div class="scroll-mouse"><div class="scroll-dot"></div></div>
    Scroll
  </div>
</section>

<!-- ═══ MARQUEE ══════════════════════════════ -->
<div class="marquee-section">
  <div class="marquee-track" id="marqueeTrack">
    <!-- duplicated for seamless loop -->
    <div class="marquee-item"><span class="marquee-dot"></span>Figma</div>
    <div class="marquee-item"><span class="marquee-dot"></span>UI/UX Design</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Wireframing</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Prototyping</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Usability Testing</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Android XML</div>
    <div class="marquee-item"><span class="marquee-dot"></span>React Native</div>
    <div class="marquee-item"><span class="marquee-dot"></span>HTML / CSS</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Bootstrap</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Java</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Manual QA</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Claude AI</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Firebase</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Design Systems</div>
    <div class="marquee-item"><span class="marquee-dot"></span>GitHub</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Figma</div>
    <div class="marquee-item"><span class="marquee-dot"></span>UI/UX Design</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Wireframing</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Prototyping</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Usability Testing</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Android XML</div>
    <div class="marquee-item"><span class="marquee-dot"></span>React Native</div>
    <div class="marquee-item"><span class="marquee-dot"></span>HTML / CSS</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Bootstrap</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Java</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Manual QA</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Claude AI</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Firebase</div>
    <div class="marquee-item"><span class="marquee-dot"></span>Design Systems</div>
    <div class="marquee-item"><span class="marquee-dot"></span>GitHub</div>
  </div>
</div>

<!-- ═══ ABOUT ════════════════════════════════ -->
<section id="about">
  <div class="container">
    <div class="about-grid">
      <div class="about-photo-wrap reveal left">
        <div class="about-photo"></div>
        <div class="about-photo-ring"></div>
        <div class="about-photo-ring2"></div>
        <div class="about-photo-badge">
          <div class="badge-num">3+</div>
          <div class="badge-text">Years Active</div>
        </div>
      </div>
      <div class="about-content">
        <div class="section-header">
          <span class="section-label reveal">01 — Who I am</span>
          <h2 class="section-title reveal">Creative <span class="dim">Designer</span><br>Problem Solver</h2>
        </div>
        <p class="about-text reveal">
          I'm <strong>Chanuka Wasundara</strong>, a UI/UX Designer based in <strong>Mawanella, Sri Lanka</strong>, 
          with hands-on experience across freelance projects, university group work, and self-initiated case studies. 
          I blend <strong>design thinking</strong> with real-world development knowledge to create interfaces that are 
          both beautiful and functional.
        </p>
        <p class="about-text reveal" style="margin-top:-1rem">
          From designing responsive travel websites for <strong>Dubai-based clients</strong> to building 
          Android apps and AI-assisted platforms, I thrive at the intersection of design and technology.
        </p>
        <div class="process-grid">
          <div class="process-card reveal">
            <div class="process-num">01</div>
            <div class="process-name">Discover</div>
            <div class="process-desc">User research, competitive analysis & problem framing</div>
          </div>
          <div class="process-card reveal">
            <div class="process-num">02</div>
            <div class="process-name">Define</div>
            <div class="process-desc">Personas, user flows & information architecture</div>
          </div>
          <div class="process-card reveal">
            <div class="process-num">03</div>
            <div class="process-name">Design</div>
            <div class="process-desc">Wireframes, high-fi mockups & design systems in Figma</div>
          </div>
          <div class="process-card reveal">
            <div class="process-num">04</div>
            <div class="process-name">Deliver</div>
            <div class="process-desc">Interactive prototypes, usability testing & handoff</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══ SKILLS ═══════════════════════════════ -->
<section id="skills" style="background:var(--bg2)">
  <div class="container">
    <div class="section-header">
      <span class="section-label reveal">02 — Capabilities</span>
      <h2 class="section-title reveal">Skills & <span class="dim">Tools</span></h2>
      <p class="section-desc reveal">A full toolkit spanning design, development, testing, and AI workflows.</p>
    </div>
    <div class="skills-tabs reveal">
      <button class="skill-tab active" data-tab="all">All</button>
      <button class="skill-tab" data-tab="design">Design</button>
      <button class="skill-tab" data-tab="dev">Development</button>
      <button class="skill-tab" data-tab="qa">QA & Testing</button>
      <button class="skill-tab" data-tab="tools">Tools & AI</button>
    </div>

    <div class="skills-panel active" id="tab-all">
      <div class="skill-card reveal" style="--skill-color:var(--accent)">
        <div class="skill-icon-wrap">🎨</div>
        <div class="skill-cat">UI/UX & Product Design</div>
        <div class="skill-tags">
          <span class="stag">Figma</span><span class="stag">User Research</span><span class="stag">Wireframing</span>
          <span class="stag">Prototyping</span><span class="stag">Usability Testing</span><span class="stag">Responsive Design</span>
          <span class="stag">Design Systems</span><span class="stag">Auto Layout</span><span class="stag">Typography</span>
          <span class="stag">Accessibility</span><span class="stag">Interactive Prototypes</span>
        </div>
      </div>
      <div class="skill-card reveal" style="--skill-color:var(--accent2)">
        <div class="skill-icon-wrap">💻</div>
        <div class="skill-cat">Programming & Development</div>
        <div class="skill-tags">
          <span class="stag">HTML</span><span class="stag">CSS</span><span class="stag">Java</span>
          <span class="stag">Java Swing</span><span class="stag">Android XML</span><span class="stag">OOP</span>
          <span class="stag">Bootstrap</span><span class="stag">React Native</span><span class="stag">WordPress</span>
        </div>
      </div>
      <div class="skill-card reveal" style="--skill-color:var(--accent3)">
        <div class="skill-icon-wrap">🔬</div>
        <div class="skill-cat">QA & Manual Testing</div>
        <div class="skill-tags">
          <span class="stag">Manual Testing</span><span class="stag">Test Case Design</span><span class="stag">Bug Reporting</span>
          <span class="stag">SDLC</span><span class="stag">STLC</span><span class="stag">Agile</span>
          <span class="stag">Defect Reporting</span><span class="stag">Test Documentation</span>
        </div>
      </div>
      <div class="skill-card reveal" style="--skill-color:var(--gold)">
        <div class="skill-icon-wrap">🤖</div>
        <div class="skill-cat">Tools & AI Workflows</div>
        <div class="skill-tags">
          <span class="stag">Claude Code</span><span class="stag">Cursor</span><span class="stag">Google AI Studio</span>
          <span class="stag">GitHub</span><span class="stag">Android Studio</span><span class="stag">Firebase</span>
          <span class="stag">Canva</span><span class="stag">MS Office</span>
        </div>
      </div>
    </div>

    <div class="skills-panel" id="tab-design">
      <div class="skill-card reveal" style="--skill-color:var(--accent)">
        <div class="skill-icon-wrap">🎨</div>
        <div class="skill-cat">UI/UX & Product Design</div>
        <div class="skill-tags">
          <span class="stag">Figma</span><span class="stag">User Research</span><span class="stag">Wireframing</span>
          <span class="stag">Prototyping</span><span class="stag">Usability Testing</span><span class="stag">Responsive Design</span>
          <span class="stag">Design Systems</span><span class="stag">Auto Layout</span><span class="stag">Typography</span>
          <span class="stag">Accessibility</span><span class="stag">Interactive Prototypes</span>
        </div>
      </div>
    </div>

    <div class="skills-panel" id="tab-dev">
      <div class="skill-card reveal" style="--skill-color:var(--accent2)">
        <div class="skill-icon-wrap">💻</div>
        <div class="skill-cat">Web Development</div>
        <div class="skill-tags">
          <span class="stag">HTML</span><span class="stag">CSS</span><span class="stag">Bootstrap</span>
          <span class="stag">React Native</span><span class="stag">WordPress</span>
        </div>
      </div>
      <div class="skill-card reveal" style="--skill-color:var(--accent3)">
        <div class="skill-icon-wrap">📱</div>
        <div class="skill-cat">Android & Desktop</div>
        <div class="skill-tags">
          <span class="stag">Android XML</span><span class="stag">Android Studio</span>
          <span class="stag">Java</span><span class="stag">Java Swing</span><span class="stag">OOP</span>
          <span class="stag">Firebase</span>
        </div>
      </div>
    </div>

    <div class="skills-panel" id="tab-qa">
      <div class="skill-card reveal" style="--skill-color:var(--accent3)">
        <div class="skill-icon-wrap">🔬</div>
        <div class="skill-cat">QA & Manual Testing</div>
        <div class="skill-tags">
          <span class="stag">Manual Testing</span><span class="stag">Test Case Design</span><span class="stag">Bug Reporting</span>
          <span class="stag">SDLC</span><span class="stag">STLC</span><span class="stag">Agile</span>
          <span class="stag">Defect Reporting</span><span class="stag">Test Documentation</span>
        </div>
      </div>
    </div>

    <div class="skills-panel" id="tab-tools">
      <div class="skill-card reveal" style="--skill-color:var(--gold)">
        <div class="skill-icon-wrap">🤖</div>
        <div class="skill-cat">AI & Productivity Tools</div>
        <div class="skill-tags">
          <span class="stag">Claude Code</span><span class="stag">Cursor</span><span class="stag">Google AI Studio</span>
          <span class="stag">GitHub</span><span class="stag">Canva</span><span class="stag">MS Office</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══ EXPERIENCE ════════════════════════════ -->
<section id="experience">
  <div class="container">
    <div class="section-header">
      <span class="section-label reveal">03 — Journey</span>
      <h2 class="section-title reveal">Work <span class="dim">Experience</span></h2>
    </div>
    <div class="exp-layout">
      <div class="exp-list" id="expList">
        <div class="exp-item active reveal" data-exp="0">
          <div class="exp-period">2022 – Present</div>
          <div class="exp-role">UI/UX Designer</div>
          <div class="exp-company">Freelance · Dubai Travel Website + 20+ Case Studies</div>
        </div>
        <div class="exp-item reveal" data-exp="1">
          <div class="exp-period">2022 – Present</div>
          <div class="exp-role">Web Developer</div>
          <div class="exp-company">Academic + Personal Projects</div>
        </div>
        <div class="exp-item reveal" data-exp="2">
          <div class="exp-period">2024 – Present</div>
          <div class="exp-role">Android UI Developer</div>
          <div class="exp-company">Android Studio · Stage Pass App</div>
        </div>
        <div class="exp-item reveal" data-exp="3">
          <div class="exp-period">2024 – Present</div>
          <div class="exp-role">QA & Manual Tester</div>
          <div class="exp-company">Academic Projects · Test Documentation</div>
        </div>
        <div class="exp-item reveal" data-exp="4">
          <div class="exp-period">2024 – Present</div>
          <div class="exp-role">AI-Powered Developer</div>
          <div class="exp-company">AboutMe.lk · Claude Code · Cursor</div>
        </div>
        <div class="exp-item reveal" data-exp="5">
          <div class="exp-period">2024 – Present</div>
          <div class="exp-role">Digital Marketing Designer</div>
          <div class="exp-company">Freelance · Canva Brand Design</div>
        </div>
      </div>

      <div class="exp-detail-panel reveal right" id="expDetail">
        <h3>UI/UX Designer</h3>
        <div class="epd-period">2022 – Present · Freelance</div>
        <ul>
          <li>Freelance UI/UX Designer for a Dubai-based travel website — designed responsive web & mobile interfaces using Figma</li>
          <li>Designed 20+ case study projects spanning mobile, web, and desktop platforms with complete design systems</li>
          <li>Led UI/UX design for university group and research project teams, focusing on user flows and interface consistency</li>
          <li>Created interactive Figma prototypes with animations for client presentations and usability sessions</li>
          <li>Applied accessibility principles and responsive design best practices across all deliverables</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ═══ PROJECTS ══════════════════════════════ -->
<section id="projects" style="background:var(--bg2)">
  <div class="container">
    <div class="section-header">
      <span class="section-label reveal">04 — Portfolio</span>
      <h2 class="section-title reveal">Selected <span class="dim">Projects</span></h2>
      <p class="section-desc reveal">A selection of design, development, and testing work across multiple domains.</p>
    </div>
    <div class="proj-filters reveal">
      <button class="proj-filter active" data-filter="all">All</button>
      <button class="proj-filter" data-filter="ux">UI/UX Design</button>
      <button class="proj-filter" data-filter="dev">Development</button>
      <button class="proj-filter" data-filter="android">Android</button>
      <button class="proj-filter" data-filter="qa">QA Testing</button>
    </div>
    <div class="projects-grid" id="projectsGrid">

      <div class="proj-card featured reveal" data-cat="ux">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-ux">✦ UI/UX Design</div>
        <div class="proj-title">Go Taxi — Ride-Hailing App</div>
        <div class="proj-desc">Mobile UI/UX design with a dark UI system, end-to-end booking flow, live tracking, payment integration, and animated Figma prototype. Complete user journey from onboarding to destination arrival.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Figma</span>
            <span class="tool-pill">Prototyping</span>
            <span class="tool-pill">Dark UI</span>
            <span class="tool-pill">Animation</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="ux">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-ux">✦ UI/UX Design</div>
        <div class="proj-title">HealthTrack Dashboard</div>
        <div class="proj-desc">Hospital management dashboard with analytics panel and integrated MedAI assistant for intelligent patient insights.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Figma</span>
            <span class="tool-pill">Dashboard</span>
            <span class="tool-pill">AI UI</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="ux">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-ux">✦ UI/UX Design</div>
        <div class="proj-title">GreenGrocer Marketplace</div>
        <div class="proj-desc">Responsive web & mobile UI/UX for an organic marketplace with sustainable branding and clean shopping experience.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Figma</span>
            <span class="tool-pill">Responsive</span>
            <span class="tool-pill">Branding</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="ux">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-ux">✦ UI/UX Design</div>
        <div class="proj-title">HavenEdge Real Estate</div>
        <div class="proj-desc">Modern real estate platform with smart property filters, verified listings UX, and property detail flows.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Figma</span>
            <span class="tool-pill">UX Flow</span>
            <span class="tool-pill">Filters</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="ux">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-ux">✦ UI/UX Design</div>
        <div class="proj-title">TeaZen — Organic Tea App</div>
        <div class="proj-desc">Organic tea shopping app featuring a calming UI aesthetic, full cart flow, and interactive Figma prototype.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Figma</span>
            <span class="tool-pill">Mobile</span>
            <span class="tool-pill">E-commerce</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="ux">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-ux">✦ UI/UX Design</div>
        <div class="proj-title">StyleBuddy Beauty App</div>
        <div class="proj-desc">Beauty & styling platform concept with animated Figma prototype and complete user flows for a mobile-first experience.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Figma</span>
            <span class="tool-pill">Animation</span>
            <span class="tool-pill">Mobile</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="android">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-android">◉ Android Dev</div>
        <div class="proj-title">Stage Pass — Theater Booking</div>
        <div class="proj-desc">Android app with real-time seat selection, smooth booking flow built with XML layouts and Firebase backend integration.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Android XML</span>
            <span class="tool-pill">Firebase</span>
            <span class="tool-pill">Android Studio</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="dev">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-dev">⚡ AI-Powered Dev</div>
        <div class="proj-title">AboutMe.lk Portfolio</div>
        <div class="proj-desc">Portfolio & selling platform built with HTML, CSS, Bootstrap, integrated with Claude AI for advanced interactivity and personalization.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">HTML/CSS</span>
            <span class="tool-pill">Bootstrap</span>
            <span class="tool-pill">Claude AI</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="dev">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-dev">⚡ Dev · Group Project</div>
        <div class="proj-title">Institute Management System</div>
        <div class="proj-desc">University group project with Java & MySQL. Responsibilities: GUI development using Java Swing, database setup, and manual testing.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Java</span>
            <span class="tool-pill">MySQL</span>
            <span class="tool-pill">Java Swing</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

      <div class="proj-card reveal" data-cat="qa">
        <div class="proj-card-glow"></div>
        <div class="proj-type type-qa">⬡ QA Testing</div>
        <div class="proj-title">QA Test Case Reports</div>
        <div class="proj-desc">Comprehensive manual testing docs covering Login, Booking, Payments, Notifications, and App Stability with step-by-step module-wise reporting.</div>
        <div class="proj-footer">
          <div class="proj-tools">
            <span class="tool-pill">Manual Testing</span>
            <span class="tool-pill">Test Cases</span>
            <span class="tool-pill">Bug Reports</span>
          </div>
          <div class="proj-arrow">→</div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- ═══ EDUCATION ════════════════════════════ -->
<section id="education">
  <div class="container">
    <div class="section-header">
      <span class="section-label reveal">05 — Background</span>
      <h2 class="section-title reveal">Education & <span class="dim">Certifications</span></h2>
    </div>
    <div class="edu-grid">
      <div>
        <div class="edu-card reveal">
          <div class="edu-accent-bar"></div>
          <div class="edu-icon">🎓</div>
          <h3>BSc (Hons) Full Stack Software Engineering</h3>
          <div class="edu-institution">Birmingham City University, UK</div>
          <div class="edu-period">2022 – 2025</div>
        </div>
      </div>
      <div>
        <div class="cert-stack">
          <div class="cert-card reveal">
            <div class="cert-icon-box">🏆</div>
            <div>
              <div class="cert-name">UI/UX Design Masterclass: Beginner to Pro</div>
              <div class="cert-source">Udemy · Certified</div>
            </div>
          </div>
          <div class="cert-card reveal">
            <div class="cert-icon-box">✦</div>
            <div>
              <div class="cert-name">Figma Essential for UI/UX Design</div>
              <div class="cert-source">Udemy · Certified</div>
            </div>
          </div>
          <div class="cert-card reveal">
            <div class="cert-icon-box">🌐</div>
            <div>
              <div class="cert-name">Languages</div>
              <div class="lang-wrap">
                <span class="lang-badge">🇬🇧 English</span>
                <span class="lang-badge">🇱🇰 Sinhala</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ═══ CONTACT ═══════════════════════════════ -->
<section id="contact">
  <div class="contact-bg-text">CONTACT</div>
  <div class="contact-inner">
    <div class="contact-big reveal">
      Let's <span class="ca">Work</span><br>Together
    </div>
    <p class="contact-sub reveal">
      Open to UI/UX design roles, entry-level QA positions, and exciting product collaborations.
      Based in Sri Lanka — available remotely worldwide.
    </p>
    <div class="contact-grid reveal">
      <a href="mailto:chanukab2020@gmail.com" class="contact-link">
        <div class="contact-link-icon">✉</div>
        <div>
          <div>chanukab2020@gmail.com</div>
          <div class="contact-link-text">Send me an email</div>
        </div>
      </a>
      <a href="tel:+94766894371" class="contact-link">
        <div class="contact-link-icon">📞</div>
        <div>
          <div>+94 766 894 371</div>
          <div class="contact-link-text">Call or WhatsApp</div>
        </div>
      </a>
    </div>
    <div class="contact-social-row reveal">
      <a href="https://linkedin.com" class="csocial" title="LinkedIn">in</a>
      <a href="https://behance.net" class="csocial" title="Behance">Be</a>
      <a href="https://dribbble.com" class="csocial" title="Dribbble">Dr</a>
      <a href="https://github.com" class="csocial" title="GitHub">GH</a>
    </div>
  </div>
</section>

<!-- ═══ FOOTER ════════════════════════════════ -->
<footer>
  <div class="footer-logo">CW</div>
  <p>© 2025 Chanuka Wasundara · UI/UX Designer · Sri Lanka</p>
  <div class="footer-status">
    <div class="status-dot"></div>
    Available for work
  </div>
</footer>

<script>
/* ── CURSOR ── */
const cur = document.getElementById('cursor');
const ring = document.getElementById('cursorRing');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{
  mx=e.clientX; my=e.clientY;
  cur.style.left=mx+'px'; cur.style.top=my+'px';
});
(function animRing(){
  rx+=(mx-rx)*0.1; ry+=(my-ry)*0.1;
  ring.style.left=rx+'px'; ring.style.top=ry+'px';
  requestAnimationFrame(animRing);
})();
document.querySelectorAll('a,button,.exp-item,.proj-card,.cert-card').forEach(el=>{
  el.addEventListener('mouseenter',()=>{cur.classList.add('hovered');ring.classList.add('hovered')});
  el.addEventListener('mouseleave',()=>{cur.classList.remove('hovered');ring.classList.remove('hovered')});
});

/* ── NAVBAR SCROLL ── */
const navbar=document.getElementById('navbar');
window.addEventListener('scroll',()=>{
  navbar.classList.toggle('scrolled',window.scrollY>60);
  // active link
  document.querySelectorAll('section[id]').forEach(sec=>{
    const top=sec.getBoundingClientRect().top;
    if(top<=120&&top>-sec.offsetHeight/2){
      document.querySelectorAll('.nav-links a').forEach(a=>{
        a.classList.toggle('active',a.dataset.nav===sec.id);
      });
    }
  });
});

/* ── HAMBURGER ── */
const ham=document.getElementById('hamburger');
const mob=document.getElementById('mobileMenu');
ham.addEventListener('click',()=>{
  ham.classList.toggle('open');
  mob.classList.toggle('open');
  // stagger
  mob.querySelectorAll('a').forEach((a,i)=>{
    a.style.animationDelay=`${i*0.07}s`;
  });
});
function closeMobile(){ham.classList.remove('open');mob.classList.remove('open')}

/* ── TYPEWRITER ── */
const roles=['UI/UX Designer','Product Designer','Frontend Developer','Android UI Dev','QA Tester'];
let rIdx=0,cIdx=0,deleting=false;
const tw=document.getElementById('typewriter');
function type(){
  const role=roles[rIdx];
  if(!deleting){
    tw.textContent=role.slice(0,++cIdx);
    if(cIdx===role.length){deleting=true;setTimeout(type,1600);return}
  }else{
    tw.textContent=role.slice(0,--cIdx);
    if(cIdx===0){deleting=false;rIdx=(rIdx+1)%roles.length;setTimeout(type,300);return}
  }
  setTimeout(type,deleting?45:80);
}
type();

/* ── STATS COUNTER ── */
function animCount(el){
  const target=+el.dataset.count;
  const suffix=target>=10?'+':'';
  let cur=0;
  const step=target/40;
  const t=setInterval(()=>{
    cur=Math.min(cur+step,target);
    el.textContent=Math.floor(cur)+suffix;
    if(cur>=target)clearInterval(t);
  },30);
}
const statsObs=new IntersectionObserver(entries=>{
  entries.forEach(e=>{
    if(e.isIntersecting){animCount(e.target);statsObs.unobserve(e.target)}
  });
},{threshold:0.5});
document.querySelectorAll('[data-count]').forEach(el=>statsObs.observe(el));

/* ── SCROLL REVEAL ── */
const revObs=new IntersectionObserver(entries=>{
  entries.forEach((e,i)=>{
    if(e.isIntersecting){
      setTimeout(()=>e.target.classList.add('visible'),60);
      revObs.unobserve(e.target);
    }
  });
},{threshold:0.08});
document.querySelectorAll('.reveal').forEach((el,i)=>{
  // stagger siblings in grids
  const parent=el.parentElement;
  const siblings=[...parent.children].filter(c=>c.classList.contains('reveal'));
  const idx=siblings.indexOf(el);
  el.style.transitionDelay=(idx*0.07)+'s';
  revObs.observe(el);
});

/* ── SKILLS TABS ── */
document.querySelectorAll('.skill-tab').forEach(tab=>{
  tab.addEventListener('click',()=>{
    document.querySelectorAll('.skill-tab').forEach(t=>t.classList.remove('active'));
    document.querySelectorAll('.skills-panel').forEach(p=>p.classList.remove('active'));
    tab.classList.add('active');
    document.getElementById('tab-'+tab.dataset.tab).classList.add('active');
  });
});

/* ── EXPERIENCE TABS ── */
const expData=[
  {role:'UI/UX Designer',period:'2022 – Present · Freelance',points:[
    'Freelance UI/UX Designer for a Dubai-based travel website — designed responsive web & mobile interfaces using Figma',
    'Designed 20+ case study projects spanning mobile, web, and desktop platforms with complete design systems',
    'Led UI/UX design for university group and research project teams, focusing on user flows and interface consistency',
    'Created interactive Figma prototypes with animations for client presentations and usability sessions',
    'Applied accessibility principles and responsive design best practices across all deliverables'
  ]},
  {role:'Web Developer',period:'2022 – Present · Academic & Personal',points:[
    'Developed individual and team-based web projects using HTML, CSS, Bootstrap, React Native, Java, and Java Swing',
    'Built the AboutMe.lk portfolio selling platform with HTML, CSS, Bootstrap, and Claude AI integration',
    'Collaborated on university group web development projects, contributing to frontend architecture and UI',
    'Implemented responsive layouts ensuring cross-device compatibility'
  ]},
  {role:'Android UI Developer',period:'2024 – Present · Android Studio',points:[
    'Developed Stage Pass — an online theater booking app with real-time seat selection',
    'Built Android UI using XML layouts in Android Studio with Firebase backend integration',
    'Designed smooth booking flow from seat selection through to payment confirmation',
    'Completed additional Android UI case study projects exploring different design patterns'
  ]},
  {role:'QA & Manual Tester',period:'2024 – Present · Academic Projects',points:[
    'Participated in SDLC/STLC projects performing manual testing, test case design, and defect reporting',
    'Completed QA case studies with detailed test case documents and test report deliverables',
    'Tested Login, Booking, Payments, Notifications, and App Stability modules',
    'Documented bugs with step-by-step reproduction paths and severity classifications'
  ]},
  {role:'AI-Powered Developer',period:'2024 – Present · Freelance',points:[
    'Developed web and desktop application projects using Claude Code, Cursor, and Google AI Studio',
    'Built the AboutMe.lk portfolio selling website with AI-assisted interactivity and personalization',
    'Explored prompt-driven UI generation workflows to accelerate design-to-code pipelines',
    'Integrated AI tools into existing development workflows for rapid prototyping'
  ]},
  {role:'Digital Marketing Designer',period:'2024 – Present · Freelance',points:[
    'Completed freelance projects creating Canva-based brand design assets for multiple organizations',
    'Designed social media posts, banners, and brand promotion materials',
    'Maintained brand consistency across all deliverables for client identity guidelines',
    'Delivered time-bound marketing campaigns with visual cohesion'
  ]}
];
const detH3=document.querySelector('#expDetail h3');
const detPeriod=document.querySelector('#expDetail .epd-period');
const detUl=document.querySelector('#expDetail ul');
function setExp(idx){
  const d=expData[idx];
  detH3.textContent=d.role;
  detPeriod.textContent=d.period;
  detUl.innerHTML=d.points.map(p=>`<li>${p}</li>`).join('');
  document.querySelectorAll('.exp-item').forEach((el,i)=>{
    el.classList.toggle('active',i===idx);
  });
}
document.querySelectorAll('.exp-item').forEach((el,i)=>{
  el.addEventListener('click',()=>setExp(i));
});

/* ── PROJECT FILTER ── */
document.querySelectorAll('.proj-filter').forEach(btn=>{
  btn.addEventListener('click',()=>{
    document.querySelectorAll('.proj-filter').forEach(b=>b.classList.remove('active'));
    btn.classList.add('active');
    const f=btn.dataset.filter;
    document.querySelectorAll('.proj-card').forEach(card=>{
      const match=f==='all'||card.dataset.cat===f;
      card.classList.toggle('hidden',!match);
      if(match&&card.classList.contains('hidden'))card.classList.remove('hidden');
    });
    // re-evaluate featured span on mobile
    document.querySelectorAll('.proj-card.featured').forEach(c=>{
      if(c.classList.contains('hidden')){}
    });
  });
});

/* ── PROJECT CARD GLOW (mouse tracking) ── */
document.querySelectorAll('.proj-card').forEach(card=>{
  card.addEventListener('mousemove',e=>{
    const r=card.getBoundingClientRect();
    const x=((e.clientX-r.left)/r.width*100).toFixed(1);
    const y=((e.clientY-r.top)/r.height*100).toFixed(1);
    card.style.setProperty('--mx',x+'%');
    card.style.setProperty('--my',y+'%');
  });
});
</script>
</body>
</html>
