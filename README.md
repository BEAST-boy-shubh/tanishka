<html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tanishka's Lily Garden 🤍</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=Great+Vibes&family=Playfair+Display:ital,wght@0,500;0,600;1,500&display=swap');

*{margin:0;padding:0;box-sizing:border-box}

html{scroll-behavior:smooth}

body{
  font-family:'DM Sans',sans-serif;
  background:#f5f5e9;
  color:#405a43;
  overflow-x:hidden;
}

.hero{
  min-height:100vh;
  padding:45px 18px;
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  position:relative;
  overflow:hidden;
  background:
    linear-gradient(180deg,rgba(24,55,34,.1),rgba(24,55,34,.62)),
    radial-gradient(ellipse at 50% 0%,#dce9c9,#89a77c 65%,#496b4d);
}

.hero::before,.hero::after{
  content:"";
  position:absolute;
  width:190px;
  height:270px;
  background:rgba(30,73,40,.35);
  border-radius:100% 0 100% 0;
}

.hero::before{left:-115px;top:12%}
.hero::after{right:-115px;bottom:5%;transform:rotate(90deg)}

.hero-content{
  position:relative;
  z-index:2;
  width:min(100%,600px);
}

.eyebrow{
  letter-spacing:4px;
  font-size:10px;
  color:#f7f4df;
  margin-bottom:25px;
}

h1{
  font-family:'Great Vibes',cursive;
  font-size:clamp(65px,14vw,100px);
  color:#fffbed;
  font-weight:400;
  line-height:1.12;
  text-shadow:0 4px 20px #284b35;
}

.hero p{
  color:#fffbed;
  font-size:14px;
  line-height:1.9;
  margin:18px auto;
}

.lily-art{
  display:block;
  width:160px;
  height:160px;
  margin:15px auto;
  filter:drop-shadow(0 8px 12px #355a3d55);
  animation:sway 4s ease-in-out infinite;
}

@keyframes sway{
  50%{transform:rotate(4deg) translateY(-5px)}
}

button{
  padding:13px 24px;
  border:1px solid #e8e5ce;
  border-radius:30px;
  background:#f8f5e9;
  color:#48634b;
  font-size:13px;
  font-weight:600;
  margin:10px 5px;
  cursor:pointer;
  transition:.3s;
}

button:hover{
  transform:translateY(-3px);
  background:white;
  box-shadow:0 8px 20px #284b3540;
}

.section{
  padding:70px 18px;
  text-align:center;
  background:#f6f5e9;
}

.section:nth-of-type(even){background:#e9eee2}

.inner{
  width:min(100%,650px);
  margin:auto;
}

h2{
  font-family:'Playfair Display',serif;
  font-size:28px;
  font-weight:500;
  color:#49664c;
  margin-bottom:15px;
}

.description{
  font-size:14px;
  line-height:1.9;
  color:#71816c;
  max-width:460px;
  margin:0 auto 20px;
}

.flower-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
  margin-top:30px;
}

.flower-card{
  border:1px solid #d8dfcd;
  background:#fffdf4;
  border-radius:20px;
  padding:20px 5px;
  cursor:pointer;
  transition:.3s;
}

.flower-card:hover{
  transform:translateY(-5px);
  box-shadow:0 10px 20px #536e4820;
}

.flower-card span{
  display:block;
  width:70px;
  height:70px;
  margin:auto;
}

.flower-card small{
  display:block;
  color:#72836d;
  font-size:11px;
  margin-top:10px;
}

#wish{
  min-height:65px;
  padding:20px 5px;
  color:#627d5e;
  font-family:'Playfair Display',serif;
  font-size:17px;
  line-height:1.7;
}

.letter{
  background:#fffdf4;
  border:1px solid #e1dfca;
  border-radius:20px;
  padding:30px 22px;
  text-align:left;
  line-height:2;
  font-size:14px;
  color:#687962;
  box-shadow:0 12px 35px #526a4520;
}

.letter h2{
  font-family:'Great Vibes',cursive;
  text-align:center;
  font-size:43px;
  margin-bottom:18px;
}

.letter p{margin:12px 0}

.signature{
  font-family:'Great Vibes',cursive;
  font-size:30px;
  color:#a87982;
  text-align:right;
}

.hidden{display:none!important}

.cake{
  font-size:75px;
  animation:bounce 1.5s infinite;
}

@keyframes bounce{
  50%{transform:translateY(-10px)}
}

.footer{
  padding:25px;
  text-align:center;
  font-size:11px;
  letter-spacing:2px;
  color:#8b9a7f;
}

.falling{
  position:fixed;
  top:-35px;
  z-index:5;
  pointer-events:none;
  animation:fall linear forwards;
}

@keyframes fall{
  to{
    transform:translateY(110vh) rotate(360deg);
    opacity:0;
  }
}

@media(max-width:420px){
  .flower-grid{gap:7px}
  .flower-card{padding:15px 3px}
  .flower-card span{width:60px;height:60px}
  .section{padding:55px 14px}
}
/* DREAMY DARK FOREST THEME */

body {
  background: #10291f;
  color: #f8f3e5;
}

.hero {
  background:
    radial-gradient(ellipse at 50% 10%, #456b4b, transparent 65%),
    linear-gradient(145deg, #10291f, #193b2c 55%, #0b2119);
}

.hero::before,
.hero::after {
  background: rgba(130, 166, 112, .17);
}

.eyebrow {
  color: #e4d5a8;
}

h1 {
  color: #fff9ec;
  text-shadow: 0 4px 25px #0008;
}

.hero p {
  color: #eee9d8;
}

.section {
  background: #142e23;
}

.section:nth-of-type(even) {
  background: #1b392b;
}

h2 {
  color: #e9d9ad;
}

.description {
  color: #c1ceb9;
}

.flower-card {
  background: #203e2e;
  border: 1px solid #617b59;
}

.flower-card small {
  color: #e2d8bb;
}

#wish {
  color: #e9d9ad;
}

.letter {
  background: #203b2c;
  border: 1px solid #687d59;
  color: #eee9d8;
}

.letter h2 {
  color: #f0d9ad;
}

.signature {
  color: #e1b8a9;
}

button {
  background: #e9dfc4;
  color: #203b2c;
  border-color: #e9dfc4;
}

button:hover {
  background: #fff9ec;
}

.footer {
  background: #10291f;
  color: #b9c7a9;
}

#finalSection h1 {
  color: #e8c99b !important;
}
</style>
</head>

<body>

<!-- ORIGINAL LILY ILLUSTRATION -->
<svg width="0" height="0" style="position:absolute">
<defs>
<g id="lily">
  <path d="M50 70 Q12 47 29 9 Q49 17 50 70" fill="#fffdf5" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q25 20 50 4 Q75 20 50 70" fill="#fffdf8" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q88 47 71 9 Q51 17 50 70" fill="#fffdf5" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q5 65 17 39 Q40 40 50 70" fill="#f8f4e8" stroke="#d9d4bd" stroke-width="1"/>
  <path d="M50 70 Q95 65 83 39 Q60 40 50 70" fill="#f8f4e8" stroke="#d9d4bd" stroke-width="1"/>
  <circle cx="50" cy="48" r="4" fill="#d5a34e"/>
  <path d="M50 48 L42 25 M50 48 L58 25 M50 48 L34 39 M50 48 L66 39" stroke="#b48a4c" stroke-width="1.5" stroke-linecap="round"/>
</g>
</defs>
</svg>

<!-- HERO -->
<header class="hero">
  <div class="hero-content">
    <div class="eyebrow">A GARDEN CREATED WITH GOOD WISHES</div>

    <svg class="lily-art" viewBox="0 0 100 100">
      <use href="#lily"/>
    </svg>

    <h1>For Tanishka</h1>

    <p>
      A little garden, a little happiness,<br>
      and a special birthday wish just for you.
    </p>

    <button onclick="goToGarden()">Enter the Garden 🌿</button>
  </div>
</header>

<!-- GARDEN -->
<section class="section" id="garden">
  <div class="inner">
    <h2>A Garden of Little Wishes</h2>

    <p class="description">
      Every flower has a little wish hidden inside.
      Tap the lilies and discover yours.
    </p>

    <div class="flower-grid">

      <button class="flower-card" onclick="revealWish(0)">
        <svg viewBox="0 0 100 100"><use href="#lily"/></svg>
        <small>First Lily</small>
      </button>

      <button class="flower-card" onclick="revealWish(1)">
        <svg viewBox="0 0 100 100"><use href="#lily"/></svg>
        <small>Second Lily</small>
      </button>

      <button class="flower-card" onclick="revealWish(2)">
        <svg viewBox="0 0 100 100"><use href="#lily"/></svg>
        <small>Third Lily</small>
      </button>

    </div>

    <div id="wish">Choose a lily to reveal a wish 🤍</div>

    <button onclick="goToLetter()">Continue Your Journey →</button>
  </div>
</section>

<!-- LETTER -->
<section class="section" id="letterSection">
  <div class="inner">
    <h2>A Little Birthday Note</h2>

    <div class="letter">
      <h2>Dear Tanishka,</h2>

      <p>Happiest Birthday! 🤍</p>

      <p>
        I hope your special day is filled with laughter,
        happiness and moments that make you smile.
      </p>

      <p>
        May you always have beautiful dreams to follow,
        wonderful people around you and countless reasons
        to enjoy every little moment.
      </p>

      <p>
        Just like your favourite lilies, may you keep
        blooming in your own beautiful way.
      </p>

      <p>
        Thank you for being a wonderful friend.
        Wishing you an amazing year ahead!
      </p>

      <p class="signature">
        Your friend,<br>Hridyansh
      </p>
    </div>

    <button onclick="goToFinal()">One Last Surprise 🎁</button>
  </div>
</section>

<!-- FINALE -->
<section class="section" id="finalSection">
  <div class="inner">
    <div class="cake">🎂</div>

    <h1 style="color:#a87982;font-size:65px">
      Happy Birthday!
    </h1>

    <h2>Tanishka 🤍</h2>

    <p class="description" id="finalWish">
      May your life always bloom with happiness,
      laughter and beautiful memories.
    </p>

    <svg class="lily-art" viewBox="0 0 100 100">
      <use href="#lily"/>
    </svg>

    <button onclick="celebrate()">Celebrate! 🎉</button>
    <button onclick="restart()">Visit Again ↻</button>
  </div>
</section>

<footer class="footer">
  MADE WITH FRIENDSHIP & GOOD WISHES · HRIDYANSH
</footer>

<script>

function goToGarden(){
  document.getElementById("garden").scrollIntoView({behavior:"smooth"});
}

function goToLetter(){
  document.getElementById("letterSection").scrollIntoView({behavior:"smooth"});
}

function goToFinal(){
  document.getElementById("finalSection").scrollIntoView({behavior:"smooth"});
}

const wishes=[
  "May your days be filled with sunshine, laughter and happiness. ☀️",
  "May all your beautiful dreams find their way to you. 🤍",
  "Keep blooming, keep smiling and always be yourself. 🌷"
];

function revealWish(index){
  document.getElementById("wish").textContent=wishes[index];
  makePetals(8);
}

function makePetals(amount){
  for(let i=0;i<amount;i++){
    const petal=document.createElement("div");
    petal.className="falling";
    petal.textContent=["✿","❀","🤍"][Math.floor(Math.random()*3)];
    petal.style.left=Math.random()*100+"vw";
    petal.style.fontSize=(15+Math.random()*17)+"px";
    petal.style.animationDuration=(3+Math.random()*4)+"s";
    document.body.appendChild(petal);
    setTimeout(()=>petal.remove(),7500);
  }
}

function celebrate(){
  makePetals(45);
  document.getElementById("finalWish").textContent=
    "HAPPY BIRTHDAY, TANISHKA! May your life always be as beautiful as a garden in full bloom! 🤍";
}

function restart(){
  document.getElementById("wish").textContent=
    "Choose a lily to reveal a wish 🤍";

  document.getElementById("finalWish").textContent=
    "May your life always bloom with happiness, laughter and beautiful memories.";

  document.querySelector(".hero").scrollIntoView({behavior:"smooth"});
}

</script>

</body>
</html>
