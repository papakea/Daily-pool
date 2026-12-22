# Daily-pool
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Daily Pool</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:#fff;font-family:Arial,sans-serif}
header{background:#080808;padding:18px;border-bottom:2px solid #d6a63a;display:flex;justify-content:space-between;align-items:center}
.logo{color:#e6bd5b;font-size:24px;font-weight:bold}
nav a{color:white;text-decoration:none;margin-left:12px;font-size:13px}
main{max-width:850px;margin:auto;padding:20px}
.hero{text-align:center;padding:35px 15px;background:#211c13;border-radius:15px}
h1{color:#f0c765}
h2{color:#e6bd5b}
p{color:#ccc;line-height:1.5}
.panel{background:#202020;border:1px solid #393939;padding:20px;border-radius:13px;margin-top:22px}
.cards{display:grid;grid-template-columns:repeat(5,1fr);gap:9px;margin-top:18px}
.card{background:#303030;border:1px solid #555;color:white;padding:15px 3px;border-radius:8px;font-weight:bold;cursor:pointer}
.card.selected{background:#d6a63a;color:#111;border-color:#f5d47b}
button.action{background:#d6a63a;color:#111;border:0;padding:13px 18px;border-radius:8px;font-weight:bold;cursor:pointer}
button:disabled{opacity:.4;cursor:not-allowed}
.small{font-size:12px;color:#999}
.gold{color:#e6bd5b}
footer{text-align:center;padding:30px;color:#888;font-size:12px}
@media(max-width:480px){.cards{grid-template-columns:repeat(4,1fr)}nav a{margin-left:7px;font-size:11px}.logo{font-size:19px}}
</style>
</head>
<body>

<header>
 <div class="logo">♛ DAILY POOL</div>
 <nav>
  <a href="#home">Home</a>
  <a href="#cards">Cards</a>
  <a href="#mycards">My Cards</a>
 </nav>
</header>

<main>
 <div class="hero" id="home">
  <p class="gold">ONE DRAW • EVERY DAY</p>
  <h1>YOUR CHANCE STARTS HERE</h1>
  <p>Welcome to Daily Pool.</p>
  <h2>12:00 PM DAILY DRAW</h2>
  <p>South African time (SAST)</p>
  <p class="small">DEMONSTRATION ONLY — no paid entries or actual prizes.</p>
 </div>

 <section class="panel" id="cards">
  <h2>Choose your virtual cards</h2>
  <p>Select as many demonstration cards as you like.</p>
  <div class="cards" id="cardGrid"></div>
  <hr style="border-color:#444;margin:22px 0">
  <p>Selected cards: <strong id="count" class="gold">0</strong></p>
  <button class="action" id="save" disabled>Save demo selections</button>
  <p class="small">Selections are stored only in this browser. They are not purchases or entries into a real draw.</p>
 </section>

 <section class="panel" id="mycards">
  <h2>My demonstration cards</h2>
  <div id="owned">No cards saved yet.</div>
  <br>
  <button class="action" id="clear">Clear my demo cards</button>
 </section>

 <section class="panel">
  <h2>Daily draw information</h2>
  <p>Draw schedule: Every day at 12:00 PM SAST.</p>
  <p class="small">No actual draw is conducted by this demonstration website.</p>
 </section>
</main>

<footer>
 DAILY POOL © 2026<br>
 Demonstration platform only.
</footer>

<script>
const grid=document.getElementById("cardGrid");
const count=document.getElementById("count");
const save=document.getElementById("save");
const owned=document.getElementById("owned");
const selected=new Set();

let saved=[];
try {
 saved=JSON.parse(localStorage.getItem("dailyPoolDemoCards")||"[]");
 if(!Array.isArray(saved)) saved=[];
} catch(e) { saved=[]; }

function displaySaved(){
 owned.textContent=saved.length
 ? saved.map(n=>String(n).padStart(3,"0")).join(" • ")
 : "No cards saved yet.";
}
function update(){
 count.textContent=selected.size;
 save.disabled=selected.size===0;
}
for(let n=1;n<=100;n++){
 const b=document.createElement("button");
 b.className="card";
 b.textContent=String(n).padStart(3,"0");
 b.onclick=()=>{
  if(selected.has(n)){
   selected.delete(n);
   b.classList.remove("selected");
  }else{
   selected.add(n);
   b.classList.add("selected");
  }
  update();
 };
 grid.appendChild(b);
}
save.onclick=()=>{
 saved=[...new Set([...saved,...selected])].sort((a,b)=>a-b);
 localStorage.setItem("dailyPoolDemoCards",JSON.stringify(saved));
 selected.clear();
 document.querySelectorAll(".card").forEach(b=>b.classList.remove("selected"));
 update();
 displaySaved();
 alert("Your demonstration selections have been saved.");
};
document.getElementById("clear").onclick=()=>{
 if(confirm("Clear your demonstration cards?")){
  saved=[];
  localStorage.removeItem("dailyPoolDemoCards");
  displaySaved();
 }
};
displaySaved();
update();
</script>
</body>
</html>
