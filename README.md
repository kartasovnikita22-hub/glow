<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>GLOW — Rap Posters</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Mono:wght@400;700&family=Manrope:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#ffffff;--s1:#f5f5f3;--s2:#eeede9;
  --bd:#e0ddd8;--tx:#0a0a0a;--mt:#888;
  --ac:#0a0a0a;--ac2:#e8ff47;--red:#ff3a1f;
  --ink:#0a0a0a;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{background:var(--bg);color:var(--tx);font-family:'Manrope',sans-serif;overflow-x:hidden;}

/* NAV */
nav{
  position:fixed;top:0;left:0;right:0;z-index:500;
  display:flex;align-items:center;justify-content:space-between;
  padding:0 48px;height:64px;
  background:rgba(255,255,255,.97);backdrop-filter:blur(20px);
  border-bottom:2px solid var(--ink);
}
.logo-img{height:28px;cursor:pointer;filter:invert(1);}
.nav-links{display:flex;gap:32px;list-style:none;}
.nav-links a{font-family:'Space Mono',monospace;font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--mt);text-decoration:none;transition:color .2s;cursor:pointer;}
.nav-links a:hover{color:var(--ink);}

/* Таймер в карточках */
.timer-countdown {
    font-family: 'Space Mono', monospace;
    font-size: 0.7rem;
    color: var(--red);
    font-weight: bold;
}

.page{display:none;padding-top:64px;min-height:100vh;}.page.on{display:block;}

/* HERO */
.hero{
  position:relative;display:grid;grid-template-columns:1fr 1fr;
  min-height:calc(100vh - 64px);overflow:hidden;
}
.hero-l{padding:80px 56px;display:flex;flex-direction:column;justify-content:center;gap:28px;}
.htitle{font-family:'Bebas Neue',sans-serif;font-size:clamp(4rem,8vw,7.5rem);line-height:.88;color:var(--ink);}
.htitle em{font-style:normal;color:var(--red);display:block;}

/* CATALOG */
.ab{padding:0 48px 56px;}
.ab-hdr{display:flex;align-items:center;justify-content:space-between;padding:36px 0 20px;border-top:2px solid var(--ink);}
.ab-name{font-family:'Bebas Neue',sans-serif;font-size:2.5rem;color:var(--ink);}

.pgrid{display:flex;overflow-x:auto;gap:0;border:2px solid var(--ink);}
.pc{flex:0 0 220px;background:var(--bg);cursor:pointer;border-right:2px solid var(--ink);position:relative;}
.piw{width:220px;height:293px;overflow:hidden;}
.piw img{width:100%;height:100%;object-fit:cover;}
.pinfo{padding:12px 14px 16px;border-top:1px solid var(--bd);}
.pname{font-size:.78rem;font-weight:600;margin-bottom:5px;color:var(--ink);}

/* MODAL */
.mo{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:900;display:none;align-items:center;justify-content:center;padding:24px;}
.mo.on{display:flex;}
.modal{background:white;border:2px solid var(--ink);width:100%;max-width:500px;padding:44px;position:relative;box-shadow:8px 8px 0 var(--ink);}

/* DETAIL */
.det{display:grid;grid-template-columns:1fr 1fr;min-height:calc(100vh - 64px);}
.det-img{background:var(--s1);display:flex;justify-content:center;align-items:center;padding:40px;border-right:2px solid var(--ink);}
.det-img img{max-width:300px;box-shadow:8px 8px 0 var(--ink);border:2px solid var(--ink);}
.det-info{padding:60px 52px;}

footer{border-top:2px solid var(--ink);padding:48px;background:var(--ink);color:white;text-align:center;}

@media(max-width:960px){
  .hero{grid-template-columns:1fr;}
  .det{grid-template-columns:1fr;}
}
</style>
</head>
<body>

<nav>
  <div onclick="showPage('home')"><strong style="font-family:'Bebas Neue';font-size:1.5rem;letter-spacing:2px;cursor:pointer;">GLOW</strong></div>
  <ul class="nav-links">
    <li onclick="showPage('catalog')"><a>Catalog</a></li>
    <li onclick="showPage('contact')"><a>Contact</a></li>
  </ul>
</nav>

<div id="home" class="page on">
  <section class="hero">
    <div class="hero-l">
      <div class="htitle">CURATED <em>RAP POSTERS</em></div>
      <p style="color:var(--mt);max-width:400px;">Премиальные постеры ваших любимых артистов. Доступны к заказу после завершения отсчета.</p>
      <div style="margin-top:20px;">
        <button onclick="showPage('catalog')" style="padding:15px 30px;background:var(--ink);color:white;border:none;font-family:'Space Mono';cursor:pointer;">ПЕРЕЙТИ В КАТАЛОГ</button>
      </div>
    </div>
    <div style="background:var(--s1);display:flex;align-items:center;justify-content:center;">
       <div style="font-family:'Bebas Neue';font-size:3rem;color:var(--bd);">GLOW ART</div>
    </div>
  </section>
</div>

<div id="catalog" class="page">
  <div style="padding:40px 48px;">
    <h1 style="font-family:'Bebas Neue';font-size:3.5rem;">КАТАЛОГ</h1>
  </div>
  <div id="catalog-list"></div>
</div>

<div id="artist-page" class="page">
  <div id="artist-content"></div>
</div>

<div id="detail" class="page">
  <div id="detail-content"></div>
</div>

<div id="contact" class="page">
  <div style="padding:80px 48px; text-align:center;">
    <h1 style="font-family:'Bebas Neue';font-size:3rem;">CONTACT US</h1>
    <p style="margin-top:20px;color:var(--mt);">По всем вопросам: support@glow.art</p>
  </div>
</div>

<footer>
  <p>&copy; 2024-2026 GLOW. All rights reserved.</p>
</footer>

<script>
// БАЗА ДАННЫХ (БЕЗ THE WEEKND)
const ARTISTS = [
  { id:1, name:'Travis Scott', count:3, posters:[
    {id:101, name:'ASTROWORLD', year:2018, img:'https://i.pinimg.com/564x/41/4a/1b/414a1b0683053723707c24388836066d.jpg'},
    {id:102, name:'UTOPIA', year:2023, img:'https://i.pinimg.com/564x/87/44/2c/87442c86d8a7051f6e2e505085d34204.jpg'},
    {id:103, name:'RODEO', year:2015, img:'https://i.pinimg.com/564x/31/65/52/316552e4634f1950e7a83f982d61973b.jpg'}
  ]},
  { id:2, name:'Kendrick Lamar', count:2, posters:[
    {id:201, name:'DAMN.', year:2017, img:'https://i.pinimg.com/564x/0f/52/0f/0f520f8395679549f69741e97e882a1a.jpg'},
    {id:202, name:'GKMC', year:2012, img:'https://i.pinimg.com/564x/85/3e/26/853e26458536123c8a329d799486c76e.jpg'}
  ]},
  { id:3, name:'Kanye West', count:2, posters:[
    {id:301, name:'GRADUATION', year:2007, img:'https://i.pinimg.com/564x/16/06/f0/1606f0e7552089201732e652a201b131.jpg'},
    {id:302, name:'DONDA', year:2021, img:'https://i.pinimg.com/564x/5a/66/91/5a66919280d9099859f716616421008d.jpg'}
  ]},
  { id:4, name:'ASAP Rocky', count:1, posters:[
    {id:401, name:'TESTING', year:2018, img:'https://i.pinimg.com/564x/f1/a0/03/f1a003f345849806354b387e68407481.jpg'}
  ]},
  { id:6, name:'Playboi Carti', count:1, posters:[
    {id:601, name:'WHOLE LOTTA RED', year:2020, img:'https://i.pinimg.com/564x/9e/85/07/9e850774a89634e0046b0a1d4b6a8a3a.jpg'}
  ]}
];

// ТАЙМЕР
function getCountdown() {
    const target = new Date('April 1, 2026 00:00:00').getTime();
    const now = new Date().getTime();
    const diff = target - now;
    if (diff <= 0) return "00:00:00:00";
    
    const d = Math.floor(diff / (1000 * 60 * 60 * 24));
    const h = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    const m = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
    const s = Math.floor((diff % (1000 * 60)) / 1000);
    
    return `${d}d ${h}h ${m}m ${s}s`;
}

function updateAllTimers() {
    const displays = document.querySelectorAll('.timer-display');
    const timeStr = getCountdown();
    displays.forEach(el => el.innerText = timeStr);
}
setInterval(updateAllTimers, 1000);

// РОУТИНГ
function showPage(pid) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('on'));
  document.getElementById(pid).classList.add('on');
  window.scrollTo(0,0);
  if(pid === 'catalog') drawCatalog();
}

// ОТРИСОВКА КАТАЛОГА
function drawCatalog() {
  const container = document.getElementById('catalog-list');
  container.innerHTML = '';
  ARTISTS.forEach(art => {
    let html = `
      <div class="ab">
        <div class="ab-hdr">
          <div class="ab-name" onclick="openArtist(${art.id})">${art.name}</div>
          <div style="font-family:'Space Mono';font-size:0.6rem;">${art.count} POSTERS</div>
        </div>
        <div class="pgrid">`;
    art.posters.forEach(p => {
      html += `
        <div class="pc" onclick="openPoster(${art.id}, ${p.id})">
          <div class="piw"><img src="${p.img}"></div>
          <div class="pinfo">
            <div class="pname">${p.name}</div>
            <div class="timer-countdown timer-display">${getCountdown()}</div>
          </div>
        </div>`;
    });
    html += `</div></div>`;
    container.innerHTML += html;
  });
}

function openPoster(artId, posId) {
  const art = ARTISTS.find(a => a.id === artId);
  const p = art.posters.find(x => x.id === posId);
  const cont = document.getElementById('detail-content');
  cont.innerHTML = `
    <div class="det">
      <div class="det-img"><img src="${p.img}"></div>
      <div class="det-info">
        <div style="font-family:'Space Mono'; font-size:0.6rem; color:var(--mt); cursor:pointer;" onclick="showPage('catalog')">← BACK TO CATALOG</div>
        <h1 style="font-family:'Bebas Neue'; font-size:4rem; margin-top:20px;">${p.name}</h1>
        <p style="font-family:'Space Mono'; color:var(--red); font-weight:bold; margin-bottom:30px;">
            AVAILABILITY IN: <span class="timer-display">${getCountdown()}</span>
        </p>
        <p style="color:var(--mt); line-height:1.6; border-top:1px solid var(--bd); padding-top:20px;">
          High-quality giclee print on 250gsm matte paper. Limited edition artwork from GLOW studio.
        </p>
        <button disabled style="margin-top:40px; width:100%; padding:20px; background:var(--bd); color:white; border:none; font-family:'Space Mono'; cursor:not-allowed;">
          COMING SOON
        </button>
      </div>
    </div>
  `;
  showPage('detail');
}

function openArtist(id) {
    // В данном примере просто скроллим к артисту в каталоге
    showPage('catalog');
}

// Инициализация
window.onload = () => {
    updateAllTimers();
};
</script>
</body>
</html>
