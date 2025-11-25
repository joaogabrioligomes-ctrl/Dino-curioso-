<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Curiosidades dos Dinossauros</title>
<style>
:root{
  --bg:#0f1724;
  --card:#0b1220;
  --accent:#8bd5ff;
  --muted:#9aa7b2;
  --glass:rgba(255,255,255,0.03);
  font-family:Inter,system-ui;
}
[data-theme="light"]{
  --bg:#f5f7fa;
  --card:#ffffff;
  --accent:#0077cc;
  --muted:#445;
  --glass:rgba(0,0,0,0.05);
  color:#222;
}
body{margin:0;background:var(--bg);color:#e6f3ff;display:flex;min-height:100vh;transition:.3s}
[data-theme="light"] body{color:#222}

/* MENU */
.sidebar{width:250px;background:var(--card);padding:20px;border-right:1px solid rgba(255,255,255,0.06);display:flex;flex-direction:column;gap:12px;position:sticky;top:0;height:100vh;overflow-y:auto;animation:slideIn .6s ease}
.sidebar h2{margin:0;font-size:20px;color:var(--accent)}
.sidebar button{padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.1);background:var(--glass);color:inherit;cursor:pointer;transition:.2s}
.sidebar button:hover{transform:scale(1.03)}

@keyframes slideIn{from{transform:translateX(-40px);opacity:0}to{transform:translateX(0);opacity:1}}

main{flex:1;padding:24px}
header{display:flex;justify-content:space-between;align-items:center}

.toggle{padding:10px 14px;background:var(--card);border:1px solid rgba(255,255,255,0.08);border-radius:10px;cursor:pointer}

/* CARTAS */
.dino{background:var(--glass);padding:16px;border-radius:14px;display:grid;grid-template-columns:200px 1fr 260px;gap:12px;margin-bottom:12px;border:1px solid rgba(255,255,255,0.04);animation:fadeUp .5s ease}
@keyframes fadeUp{from{transform:translateY(20px);opacity:0}to{transform:translateY(0);opacity:1}}

.name{font-size:18px;font-weight:700;color:var(--accent)}
.meta{color:var(--muted)}
.dino img{width:100%;height:160px;object-fit:cover;border-radius:10px}

/* GALERIA */
.gallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:14px;margin-top:30px}
.gallery img{width:100%;height:160px;object-fit:cover;border-radius:12px;transition:.2s}
.gallery img:hover{transform:scale(1.05)}

/* BUSCA */
.search{margin:20px 0}
.search input{width:100%;padding:12px;border-radius:10px;border:none;background:var(--card);color:inherit;font-size:16px;border:1px solid rgba(255,255,255,0.1)}

@media(max-width:900px){.dino{grid-template-columns:1fr}.sidebar{position:fixed;z-index:99;height:auto;width:100%;flex-direction:row;overflow-x:auto}}
</style>
</head>
<body data-theme="dark">

<aside class="sidebar">
  <h2>Menu</h2>
  <button onclick="scrollToSection('cards')">Curiosidades</button>
  <button onclick="scrollToSection('galeria')">Galeria</button>
  <button onclick="scrollToSection('categorias')">Categorias</button>
  <button class="toggle" onclick="toggleTheme()">Tema Claro/Escuro</button>
</aside>

<main>
<header>
  <h1>Enciclopédia dos Dinossauros</h1>
</header>

<div class="search"><input id="search" placeholder="Buscar dinossauro..."></div>

<section id="cards"></section>

<h2 id="categorias" style="margin-top:40px;color:var(--accent)">Categorias</h2>
<div id="cats"></div>

<h2 style="margin-top:40px;color:var(--accent)">Galeria</h2>
<section class="gallery" id="galeria"></section>
</main>

<script>
const dinosaurs=[
{name:'Tiranossauro Rex',type:'Carnívoro',desc:'Predador gigante do Cretáceo.',img:'https://upload.wikimedia.org/wikipedia/commons/6/6f/Tyrannosaurus_Rex_Holotype.jpg'},
{name:'Tricerátops',type:'Herbívoro',desc:'Possui três chifres e gola óssea.',img:'https://upload.wikimedia.org/wikipedia/commons/1/1b/Triceratops_BW.jpg'},
{name:'Velociraptor',type:'Carnívoro',desc:'Pequeno, rápido e com penas.',img:'https://upload.wikimedia.org/wikipedia/commons/5/5b/Velociraptor_model.jpg'},
{name:'Brachiosaurus',type:'Herbívoro',desc:'Sauropode gigante.',img:'https://upload.wikimedia.org/wikipedia/commons/3/39/Brachiosaurus_db.jpg'}
];

const cards=document.getElementById('cards');
const galeria=document.getElementById('galeria');
const cats=document.getElementById('cats');

function render(list){
  cards.innerHTML=''; galeria.innerHTML=''; cats.innerHTML='';

  list.forEach(d=>{
    const card=document.createElement('div');
    card.className='dino';
    card.innerHTML=`<div class='name'>${d.name}</div><div class='meta'>${d.desc}<br><b>${d.type}</b></div><img src='${d.img}'>`;
    cards.appendChild(card);
    const g=document.createElement('img');g.src=d.img;galeria.appendChild(g);
  });

  const groups={};
  list.forEach(d=>{groups[d.type]=groups[d.type]||[];groups[d.type].push(d.name);});
  for(const type in groups){
    const box=document.createElement('div');
    box.style.margin='10px 0';
    box.innerHTML=`<h3>${type}</h3><p>${groups[type].join(', ')}</p>`;
    cats.appendChild(box);
  }
}

render(dinosaurs);

document.getElementById('search').addEventListener('input',e=>{
  const q=e.target.value.toLowerCase();
  render(dinosaurs.filter(d=>d.name.toLowerCase().includes(q)));
});

function scrollToSection(id){document.getElementById(id).scrollIntoView({behavior:'smooth'});}

function toggleTheme(){
  const body=document.body;
  body.dataset.theme=body.dataset.theme==='dark'?'light':'dark';
}
</script>

    <!-- Sons ao clicar -->
    <audio id="clickSound" src="click.mp3"></audio>
    <script>
      document.querySelectorAll('.dino-card, .gallery-item').forEach(el => {
        el.addEventListener('click', () => {
          document.getElementById('clickSound').play();
        });
      });
    </script>

    <!-- Mapa dos dinossauros -->
    <section id="mapa" class="map-section">
      <h2>Onde cada dinossauro viveu</h2>
      <iframe src="https://www.google.com/maps/d/embed?mid=1P7gGeoDinoExemploMapa" width="100%" height="480"></iframe>
    </section>

    <!-- Linha do tempo dos períodos -->
    <section id="timeline" class="timeline">
      <h2>Linha do Tempo dos Períodos</h2>
      <div class="timeline-bar">
        <div class="period triassico">Triássico</div>
        <div class="period jurassico">Jurássico</div>
        <div class="period cretaceo">Cretáceo</div>
      </div>
    </section>

    <!-- Páginas individuais dos dinossauros -->
    <section id="dino-pages" class="dino-pages">
      <h2>Fichas Individuais</h2>
      <p>Clique em um dinossauro para abrir sua página completa.</p>
      <div id="dinoPageContainer"></div>
    </section>

    <script>
      const dinoData = {
        "Tiranossauro Rex": {
          desc: "O rei dos dinossauros, conhecido por sua força e mandíbula poderosa.",
          img: "img/trex.jpg",
          periodo: "Cretáceo",
          local: "América do Norte"
        },
        "Triceratops": {
          desc: "Dinossauro herbívoro com três chifres e um grande escudo ósseo.",
          img: "img/triceratops.jpg",
          periodo: "Cretáceo",
          local: "América do Norte"
        },
        "Velociraptor": {
          desc: "Rápido, inteligente e caçador em bando.",
          img: "img/velociraptor.jpg",
          periodo: "Cretáceo",
          local: "Mongólia"
        }
      };

      // Cria páginas individuais
      const cont = document.getElementById("dinoPageContainer");
      Object.keys(dinoData).forEach(nome => {
        const d = dinoData[nome];
        cont.innerHTML += `
          <div class='dino-profile'>
            <h3>${nome}</h3>
            <img src='${d.img}' />
            <p>${d.desc}</p>
            <p><b>Período:</b> ${d.periodo}</p>
            <p><b>Local:</b> ${d.local}</p>
          </div>
        `;
      });
    </script>

  </body>
</html>

