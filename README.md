
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Daily Pool</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:#fff;font-family:Arial,sans-serif}
header{background:#080808;padding:18px;border-bottom:2px solid #d6a63a;display:flex;justify-content:space-between;align-items:center;position:relative;z-index:5}
.logo{color:#e6bd5b;font-size:24px;font-weight:bold}
.header-actions{display:flex;align-items:center;gap:10px}
.menu-toggle{background:#d6a63a;color:#111;border:0;padding:10px 14px;border-radius:7px;font-weight:bold;cursor:pointer}
.wallet-control{position:relative}
.wallet-summary{background:#202020;color:#e6bd5b;border:1px solid #d6a63a;padding:10px 12px;border-radius:7px;font-weight:bold;cursor:pointer}
.wallet-actions{position:absolute;top:calc(100% + 8px);right:0;min-width:145px;padding:8px;background:#080808;border:1px solid #d6a63a;border-radius:8px;box-shadow:0 8px 18px #0008;z-index:6}
.wallet-actions[hidden]{display:none}
.wallet-actions a{display:block;color:white;text-decoration:none;padding:10px 12px;border-radius:5px}
.wallet-actions a:hover,.wallet-actions a:focus{background:#211c13;color:#e6bd5b}
nav{position:absolute;top:100%;right:18px;min-width:190px;max-height:80vh;overflow-y:auto;padding:8px;background:#080808;border:1px solid #d6a63a;border-radius:0 0 9px 9px;box-shadow:0 8px 18px #0008}
nav[hidden]{display:none}
nav a{display:block;color:white;text-decoration:none;padding:10px 12px;font-size:14px;border-radius:5px}
nav a:hover,nav a:focus{background:#211c13;color:#e6bd5b}
.menu-winners{border-top:1px solid #444;margin-top:8px;padding:10px 8px 4px;color:#e6bd5b;font-size:13px}
.menu-winners ul{max-height:180px;overflow-y:auto;list-style:none;padding:0;margin:6px 0 0}
.menu-winners li{padding:5px 0;color:#ccc;font-size:12px}
main{max-width:850px;margin:auto;padding:20px}
.hero{text-align:center;padding:35px 15px;background:#211c13;border-radius:15px}
.hero-stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;max-width:520px;margin:20px auto}
.hero-stat{display:flex;flex-direction:column;gap:6px;padding:14px;background:#121212;border:1px solid #d6a63a;border-radius:10px}
.hero-stat-label{color:#ccc;font-size:13px}
.hero-stat-value{color:#e6bd5b;font-size:26px}
h1{color:#f0c765}
h2{color:#e6bd5b}
p{color:#ccc;line-height:1.5}
.panel{background:#202020;border:1px solid #393939;padding:20px;border-radius:13px;margin-top:22px}
.cards{display:grid;grid-template-columns:repeat(10,minmax(0,1fr));gap:9px;margin-top:18px}
.card{background:#303030;border:1px solid #555;color:white;padding:15px 2px;border-radius:8px;font-weight:bold;cursor:pointer;font-size:12px}
.card.selected{background:#d6a63a;color:#111;border-color:#f5d47b}
.pager{display:flex;align-items:center;justify-content:center;gap:10px;margin-top:18px;flex-wrap:wrap}
.pager input{width:90px;padding:9px;border:1px solid #555;border-radius:6px;background:#111;color:#fff}
.registration-form{display:grid;grid-template-columns:repeat(3,minmax(0,1fr)) auto;gap:10px;align-items:end}
.field{display:flex;flex-direction:column;gap:6px}
.field label{color:#ddd;font-size:13px}
.field input{padding:12px;border:1px solid #555;border-radius:7px;background:#111;color:#fff;width:100%}
.registration-status{margin:12px 0 0;color:#d6a63a}
.purchase-form{display:flex;gap:10px;align-items:end;flex-wrap:wrap}
.purchase-form .field{width:180px}
.pool-stat{display:flex;gap:20px;flex-wrap:wrap}
.pool-stat strong{color:#e6bd5b}
.winner-status{font-size:18px;color:#e6bd5b}
.payment-methods{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0}
.payment-method{padding:8px 12px;border:1px solid #555;border-radius:20px;background:#303030;color:#ddd;font-size:13px}
.deposit-notice{padding:12px;border-left:3px solid #d6a63a;background:#181818}
.share-link{display:flex;gap:10px;align-items:center;max-width:620px}
.share-link input{flex:1;min-width:0;padding:12px;border:1px solid #555;border-radius:7px;background:#111;color:#fff}
.winner-ticker{overflow:hidden;white-space:nowrap;padding:12px;border:1px solid #555;border-radius:8px;background:#111}
.winner-ticker-track{display:inline-block;min-width:max-content;animation:winner-scroll 24s linear infinite}
@keyframes winner-scroll{from{transform:translateX(100%)}to{transform:translateX(-100%)}}
button.action{background:#d6a63a;color:#111;border:0;padding:13px 18px;border-radius:8px;font-weight:bold;cursor:pointer}
button:disabled{opacity:.4;cursor:not-allowed}
.small{font-size:12px;color:#999}
.gold{color:#e6bd5b}
footer{text-align:center;padding:30px;color:#888;font-size:12px}
@media(max-width:480px){header{padding:14px}.cards{grid-template-columns:repeat(5,1fr)}.logo{font-size:19px}.header-actions{gap:6px}.wallet-summary{padding:9px 10px}.menu-toggle{padding:10px}}
@media(max-width:600px){.registration-form{grid-template-columns:1fr}.registration-form button{width:100%}}
@media(max-width:480px){.share-link{align-items:stretch;flex-direction:column}.share-link button{width:100%}}
@media(prefers-reduced-motion:reduce){.winner-ticker-track{animation:none;white-space:normal}}
</style>
</head>
<body>

<header>
 <div class="logo">♛ DAILY POOL</div>
 <div class="header-actions">
  <div class="wallet-control" id="headerWallet" hidden>
   <button class="wallet-summary" id="walletSummary" type="button" aria-expanded="false" aria-controls="walletActions" aria-label="Demo wallet balance and actions">
    <span id="headerWalletAmount">R0.00</span> ▾
   </button>
   <div class="wallet-actions" id="walletActions" hidden>
    <a href="#deposit">Deposit</a>
    <a href="#withdraw">Withdraw</a>
   </div>
  </div>
  <button class="menu-toggle" id="menuToggle" type="button" aria-expanded="false" aria-controls="siteMenu">☰ Menu</button>
 </div>
 <nav id="siteMenu" aria-label="Main menu" hidden>
  <a href="#home">Home</a>
  <a href="#deposit">Deposit</a>
  <a href="#wallet">Wallet</a>
  <a href="#withdraw">Withdraw</a>
  <a href="#affiliate">Affiliate</a>
  <a href="#cards">Cards</a>
  <a href="#register">Register</a>
  <a href="#mycards">My Cards</a>
  <a href="#draw">Daily Draw</a>
  <a href="#recentWinners">Previous Winners</a>
  <div class="menu-winners">
   <strong>Recent winners</strong>
   <ul id="menuWinnerList"><li>No previous demo winners.</li></ul>
  </div>
 </nav>
</header>

<main>
 <div class="hero" id="home">
  <p class="gold">ONE DRAW • EVERY DAY</p>
  <h1>YOUR CHANCE STARTS HERE</h1>
  <p>Welcome to Daily Pool.</p>
  <h2>12:00 PM DAILY DRAW</h2>
  <p>South African time (SAST)</p>
  <div class="hero-stats" aria-label="Current demo pool">
   <div class="hero-stat">
    <span class="hero-stat-label">Demo pool</span>
    <strong class="hero-stat-value" id="poolAmount">R0.00</strong>
   </div>
   <div class="hero-stat">
    <span class="hero-stat-label">Players entered</span>
    <strong class="hero-stat-value" id="playerCount">0</strong>
   </div>
  </div>
  <p class="small">Each demo card is one entry. More cards give more chances in the simulated draw. These figures are stored in this browser only—not a shared pool or real money.</p>
  <p class="small">DEMONSTRATION ONLY — no paid entries or actual prizes.</p>
 </div>
 <section class="panel" id="deposit">
  <h2>Deposit funds</h2>
  <p>Minimum deposit: <strong class="gold">R10</strong></p>
  <p>Payment methods planned:</p>
  <div class="payment-methods" aria-label="Planned payment methods">
   <span class="payment-method">Capitec Pay</span>
   <span class="payment-method">Blue Voucher</span>
   <span class="payment-method">1Voucher</span>
   <span class="payment-method">EFT</span>
  </div>
  <p class="deposit-notice">Deposits are not enabled yet. No payments are accepted and no real-money balance is issued.</p>
  <button class="action" type="button" disabled>Deposits coming soon</button>
 </section>
 <section class="panel" id="wallet">
  <h2>Demo wallet</h2>
  <p>Balance: <strong class="gold" id="walletBalance">R0.00</strong></p>
  <p class="small">Register to receive a one-time R10 demo credit. This simulated balance has no cash value and cannot be withdrawn. It is stored only in this browser; clearing browser data may reset it.</p>
 </section>
 <section class="panel" id="withdraw">
  <h2>Withdraw</h2>
  <p>Withdrawals are not available on this demo site. Demo balances and pool prizes have no cash value.</p>
  <p>Planned bank transfer options:</p>
  <div class="payment-methods" aria-label="Planned bank transfer options">
   <span class="payment-method">ABSA</span>
   <span class="payment-method">Capitec</span>
   <span class="payment-method">FNB</span>
   <span class="payment-method">Nedbank</span>
   <span class="payment-method">Standard Bank</span>
  </div>
  <p>Planned cash-send options:</p>
  <div class="payment-methods" aria-label="Planned cash-send options">
   <span class="payment-method">ABSA CashSend</span>
   <span class="payment-method">Standard Bank Instant Money</span>
  </div>
  <p class="small">Payout methods are not connected. No bank or mobile-wallet details are collected.</p>
  <button class="action" type="button" disabled>Withdrawals coming soon</button>
 </section>
 <section class="panel" id="affiliate">
  <h2>Affiliate program</h2>
  <p>Planned reward: earn <strong class="gold">10%</strong> of a referred player's first deposit after they register and play.</p>
  <p>Minimum affiliate withdrawal: <strong class="gold">R100</strong>.</p>
  <label for="affiliateShareLink">Website link to share</label>
  <div class="share-link">
   <input id="affiliateShareLink" type="url" value="https://papakea.github.io/Daily-pool/" readonly>
   <button class="action" id="copyAffiliateLink" type="button">Copy link</button>
  </div>
  <p class="small" id="affiliateCopyStatus" role="status">This shares the website only; referral tracking is not active.</p>
  <p class="deposit-notice">Affiliate tracking, deposits, commissions, and payouts are not active on this demo site.</p>
 </section>

 <section class="panel" id="cards">
  <h2>Choose your virtual cards</h2>
  <p>Cards are assigned in sequence to registered buyers.</p>
  <p>Available cards: <strong id="availableCards">1,000,000</strong></p>
  <p class="small">Each demo card adds R2.00 to this simulated pool. Figures are stored in this browser only and are not shared across visitors or real money.</p>
  <form class="purchase-form" id="purchaseForm">
   <div class="field">
    <label for="cardQuantity">Number of demo cards</label>
    <input id="cardQuantity" type="number" min="1" max="100" value="1" required>
   </div>
   <button class="action" type="submit">Buy demo cards</button>
  </form>
  <p class="small" id="purchaseStatus"></p>
 </section>

 <section class="panel" id="register">
  <h2>Register for the demo</h2>
  <p><strong class="gold">R10 demo welcome credit</strong> is added to your demo wallet after registration. Real-money credit is not enabled.</p>
  <p class="small">Registration grants a simulated demo credit only; it is not real money.</p>
  <form class="registration-form" id="registrationForm">
   <div class="field">
    <label for="registerUsername">Username</label>
    <input id="registerUsername" name="username" autocomplete="nickname" minlength="3" maxlength="20" required>
   </div>
   <div class="field">
    <label for="registerName">Name</label>
    <input id="registerName" name="name" autocomplete="name" required>
   </div>
   <div class="field">
    <label for="registerEmail">Email</label>
    <input id="registerEmail" name="email" type="email" autocomplete="email" required>
   </div>
   <button class="action" type="submit">Register</button>
  </form>
  <p class="registration-status" id="registrationStatus"></p>
 </section>

 <section class="panel" id="mycards">
  <h2>My demonstration cards</h2>
  <div id="owned">No cards saved yet.</div>
  <br>
  <button class="action" id="clear">Clear my demo cards</button>
 </section>
 <section class="panel" id="draw">
  <h2>Daily draw</h2>
  <p>At 12:00 PM SAST, one purchased card is selected at random to win the full pool.</p>
  <p class="small">Use this button to manually simulate a demo draw. The scheduled draw does not run automatically on this site.</p>
  <button class="action" id="seedDemoPlayers" type="button">Add 20 demo players</button>
  <p class="small" id="demoPlayersStatus">Each test player gets a random 1–5 cards.</p>
  <h3>Chance by player</h3>
  <ul id="oddsList"><li>No players have entered yet.</li></ul>
  <button class="action" id="runDraw">Run demo draw</button>
  <p class="winner-status" id="winnerStatus"></p>
 </section>

 <section class="panel">
  <h2>Daily draw information</h2>
  <p>Draw schedule: Every day at 12:00 PM SAST.</p>
  <p class="small">No actual draw is conducted by this demonstration website.</p>
 </section>
 <section class="panel" id="recentWinners">
  <h2>Recent demo winners</h2>
  <div class="winner-ticker" id="winnerTicker" aria-live="polite">No demo winners yet.</div>
  <h3>Winner history</h3>
  <ul id="winnerHistoryList"><li>No previous demo winners.</li></ul>
  <p class="small">Winner history is stored only in this browser and is not a record of real prizes.</p>
 </section>
</main>

<footer>
 DAILY POOL © 2026<br>
 Demonstration platform only.
</footer>

<script>
const TOTAL_CARDS=1000000;
const owned=document.getElementById("owned");
const availableCards=document.getElementById("availableCards");
const poolAmount=document.getElementById("poolAmount");
const playerCount=document.getElementById("playerCount");
const oddsList=document.getElementById("oddsList");
const winnerTicker=document.getElementById("winnerTicker");
const menuWinnerList=document.getElementById("menuWinnerList");
const winnerHistoryList=document.getElementById("winnerHistoryList");
const purchaseStatus=document.getElementById("purchaseStatus");
const purchaseForm=document.getElementById("purchaseForm");
const seedDemoPlayersButton=document.getElementById("seedDemoPlayers");
const demoPlayersStatus=document.getElementById("demoPlayersStatus");
const DEMO_POOL_PER_CARD=2;
const affiliateShareLink=document.getElementById("affiliateShareLink");
const affiliateCopyStatus=document.getElementById("affiliateCopyStatus");
document.getElementById("copyAffiliateLink").onclick=async()=>{
 try{
  await navigator.clipboard.writeText(affiliateShareLink.value);
  affiliateCopyStatus.textContent="Website link copied.";
 }catch(error){
  affiliateShareLink.focus();
  affiliateShareLink.select();
  affiliateCopyStatus.textContent="Could not copy automatically. The link is selected; copy it manually.";
 }
};
const menuToggle=document.getElementById("menuToggle");
const siteMenu=document.getElementById("siteMenu");
const headerWallet=document.getElementById("headerWallet");
const walletSummary=document.getElementById("walletSummary");
const headerWalletAmount=document.getElementById("headerWalletAmount");
const walletActions=document.getElementById("walletActions");
function closeMenu(){
 siteMenu.hidden=true;
 menuToggle.setAttribute("aria-expanded","false");
}
function closeWalletActions(){
 walletActions.hidden=true;
 walletSummary.setAttribute("aria-expanded","false");
}
menuToggle.onclick=()=>{
 const isOpen=menuToggle.getAttribute("aria-expanded")==="true";
 siteMenu.hidden=isOpen;
 menuToggle.setAttribute("aria-expanded",String(!isOpen));
};
siteMenu.onclick=(event)=>{
 if(event.target.closest("a")) closeMenu();
};
walletSummary.onclick=()=>{
 const isOpen=walletSummary.getAttribute("aria-expanded")==="true";
 walletActions.hidden=isOpen;
 walletSummary.setAttribute("aria-expanded",String(!isOpen));
};
walletActions.onclick=(event)=>{
 if(event.target.closest("a")) closeWalletActions();
};
document.addEventListener("click",(event)=>{
 if(!headerWallet.contains(event.target)) closeWalletActions();
});
document.addEventListener("keydown",(event)=>{
 if(event.key==="Escape"){
  closeMenu();
  closeWalletActions();
 }
});
let purchases=[];
let demoWinners=[];
try{
 purchases=JSON.parse(localStorage.getItem("dailyPoolDemoPurchases")||"[]");
 if(!Array.isArray(purchases)) purchases=[];
}catch(e){purchases=[]}
try{
 demoWinners=JSON.parse(localStorage.getItem("dailyPoolDemoWinners")||"[]");
 if(!Array.isArray(demoWinners)) demoWinners=[];
}catch(e){demoWinners=[]}
function cardLabel(n){return String(n)}
function getSoldNumbers(){return purchases.flatMap(purchase=>purchase.cards)}
function renderOdds(totalCards){
 const players=new Map();
 for(const purchase of purchases){
  const email=purchase.email.trim().toLowerCase();
  const player=players.get(email)||{username:purchase.username||purchase.name||"Player",email,cards:0};
  player.cards+=purchase.cards.length;
  players.set(email,player);
 }
 oddsList.replaceChildren();
 if(!totalCards){
  const item=document.createElement("li");
  item.textContent="No players have entered yet.";
  oddsList.appendChild(item);
  return;
 }
 for(const player of players.values()){
  const item=document.createElement("li");
  const chance=player.cards/totalCards*100;
  item.textContent=`${player.username}: ${player.cards} card${player.cards===1?"":"s"} — ${chance.toFixed(2)}% chance`;
  oddsList.appendChild(item);
 }
}
function displayPurchases(){
 const sold=getSoldNumbers();
 availableCards.textContent=(TOTAL_CARDS-sold.length).toLocaleString();
 poolAmount.textContent=`R${(sold.length*DEMO_POOL_PER_CARD).toFixed(2)}`;
 playerCount.textContent=new Set(purchases.map(purchase=>purchase.email.trim().toLowerCase())).size;
 owned.textContent=sold.length?sold.map(cardLabel).join(" • "):"No cards saved yet.";
 renderOdds(sold.length);
}
function displayDemoWinners(){
 winnerTicker.replaceChildren();
 if(!demoWinners.length){
  winnerTicker.textContent="No demo winners yet.";
 }else{
  const track=document.createElement("span");
  track.className="winner-ticker-track";
  track.textContent=demoWinners.map(winner=>`${winner.username} won R${Number(winner.prizeAmount).toFixed(2)} with card ${cardLabel(winner.winningCard)} on ${formatWinnerDate(winner.time)}`).join("  •  ");
  winnerTicker.appendChild(track);
 }
 renderWinnerList(menuWinnerList,demoWinners,5);
 renderWinnerList(winnerHistoryList,demoWinners,20);
}
function formatWinnerDate(timestamp){
 const date=new Date(timestamp);
 if(Number.isNaN(date.getTime())) return "Date unavailable";
 return new Intl.DateTimeFormat("en-ZA",{day:"numeric",month:"short",year:"numeric",timeZone:"Africa/Johannesburg"}).format(date);
}
function renderWinnerList(list,winners,limit){
 list.replaceChildren();
 const recent=winners.slice(0,limit);
 if(!recent.length){
  const item=document.createElement("li");
  item.textContent="No previous demo winners.";
  list.appendChild(item);
  return;
 }
 for(const winner of recent){
  const item=document.createElement("li");
  item.textContent=`${winner.username||"Player"} — R${Number(winner.prizeAmount).toFixed(2)} — ${formatWinnerDate(winner.time)}`;
  list.appendChild(item);
 }
}
purchaseForm.onsubmit=(event)=>{
 event.preventDefault();
 let registration=null;
 try{registration=JSON.parse(localStorage.getItem("dailyPoolDemoRegistration")||"null")}catch(e){}
 if(!registration?.username||!registration?.name||!registration?.email){
  purchaseStatus.textContent="Create a username and register before buying demo cards.";
  document.getElementById("register").scrollIntoView();
  return;
 }
 const quantity=Number(document.getElementById("cardQuantity").value);
 if(!Number.isInteger(quantity)||quantity<1||quantity>100){
  purchaseStatus.textContent="Choose between 1 and 100 demo cards.";
  return;
 }
 const sold=getSoldNumbers();
 if(sold.length+quantity>TOTAL_CARDS){
  purchaseStatus.textContent="Not enough cards remain in this pool.";
  return;
 }
 let nextNumber=1;
 if(sold.length) nextNumber=Math.max(...sold)+1;
 const cards=[];
 for(let offset=0;offset<quantity;offset++) cards.push(nextNumber+offset);
 purchases.push({username:registration.username,name:registration.name,email:registration.email.trim().toLowerCase(),cards,time:new Date().toISOString()});
 localStorage.setItem("dailyPoolDemoPurchases",JSON.stringify(purchases));
 purchaseStatus.textContent=`Assigned cards ${cardLabel(cards[0])}${cards.length>1?` through ${cardLabel(cards[cards.length-1])}`:""}.`;
 displayPurchases();
};
document.getElementById("clear").onclick=()=>{
 if(confirm("Clear your demo cards and purchases?")){
  purchases=[];
  demoWinners=[];
  localStorage.removeItem("dailyPoolDemoPurchases");
  localStorage.removeItem("dailyPoolDemoWinners");
  localStorage.removeItem("dailyPoolDemoPlayersSeeded");
  seedDemoPlayersButton.disabled=false;
  demoPlayersStatus.textContent="Each test player gets a random 1–5 cards.";
  displayPurchases();
  displayDemoWinners();
  document.getElementById("winnerStatus").textContent="";
 }
};
seedDemoPlayersButton.onclick=()=>{
 if(localStorage.getItem("dailyPoolDemoPlayersSeeded")==="true"){
  demoPlayersStatus.textContent="The 20 demo players are already loaded. Clear demo cards to reset them.";
  return;
 }
 let nextNumber=1;
 const sold=getSoldNumbers();
 if(sold.length) nextNumber=Math.max(...sold)+1;
 const added=[];
 for(let playerNumber=1;playerNumber<=20;playerNumber++){
  const quantity=Math.floor(Math.random()*5)+1;
  if(nextNumber+quantity-1>TOTAL_CARDS){
   demoPlayersStatus.textContent="Not enough cards remain to add the test players.";
   return;
  }
  const cards=Array.from({length:quantity},(_,index)=>nextNumber+index);
  added.push({
   username:`demo_player_${String(playerNumber).padStart(2,"0")}`,
   name:`Demo Player ${String(playerNumber).padStart(2,"0")}`,
   email:`demo.player.${String(playerNumber).padStart(2,"0")}@example.test`,
   cards,
   time:new Date().toISOString()
  });
  nextNumber+=quantity;
 }
 purchases.push(...added);
 localStorage.setItem("dailyPoolDemoPurchases",JSON.stringify(purchases));
 localStorage.setItem("dailyPoolDemoPlayersSeeded","true");
 seedDemoPlayersButton.disabled=true;
 demoPlayersStatus.textContent="20 fictional demo players added with random card counts.";
 displayPurchases();
};
const registrationForm=document.getElementById("registrationForm");
const registrationStatus=document.getElementById("registrationStatus");
const walletBalance=document.getElementById("walletBalance");
function updateWalletBalance(){
 const balance=Number(localStorage.getItem("dailyPoolDemoBalance")||"0");
 walletBalance.textContent=`R${(Number.isFinite(balance)?balance:0).toFixed(2)}`;
 headerWalletAmount.textContent=walletBalance.textContent;
 headerWallet.hidden=!localStorage.getItem("dailyPoolDemoRegistration");
}
try{
 const registration=JSON.parse(localStorage.getItem("dailyPoolDemoRegistration")||"null");
 if(registration){
  document.getElementById("registerUsername").value=registration.username||"";
  document.getElementById("registerName").value=registration.name||"";
  document.getElementById("registerEmail").value=registration.email||"";
  registrationStatus.textContent="Demo registration saved.";
 }
}catch(e){}
registrationForm.onsubmit=(event)=>{
 event.preventDefault();
 const username=document.getElementById("registerUsername").value.trim();
 if(username.length<3){
  registrationStatus.textContent="Username must be at least 3 characters.";
  document.getElementById("registerUsername").focus();
  return;
 }
 const registration={
  username,
  name:document.getElementById("registerName").value.trim(),
  email:document.getElementById("registerEmail").value.trim()
 };
 localStorage.setItem("dailyPoolDemoRegistration",JSON.stringify(registration));
 if(localStorage.getItem("dailyPoolDemoWelcomeCredit")!=="granted"){
  const balance=Number(localStorage.getItem("dailyPoolDemoBalance")||"0");
  localStorage.setItem("dailyPoolDemoBalance",String((Number.isFinite(balance)?balance:0)+10));
  localStorage.setItem("dailyPoolDemoWelcomeCredit","granted");
  registrationStatus.textContent="Demo registration saved. R10.00 demo credit added to your wallet.";
 }else{
  registrationStatus.textContent="Demo registration saved. Your one-time demo credit was already granted in this browser.";
 }
 updateWalletBalance();
};
document.getElementById("runDraw").onclick=()=>{
 const sold=getSoldNumbers();
 if(!sold.length){
  document.getElementById("winnerStatus").textContent="No purchased cards are available for a draw.";
  return;
 }
 const winningCard=sold[Math.floor(Math.random()*sold.length)];
 const winner=purchases.find(purchase=>purchase.cards.includes(winningCard));
 const username=winner.username||winner.name||"Player";
 const prizeAmount=sold.length*DEMO_POOL_PER_CARD;
 demoWinners.unshift({username,winningCard,prizeAmount,time:new Date().toISOString()});
 demoWinners=demoWinners.slice(0,20);
 localStorage.setItem("dailyPoolDemoWinners",JSON.stringify(demoWinners));
 displayDemoWinners();
 document.getElementById("winnerStatus").textContent=`Winning card: ${cardLabel(winningCard)} — Winner: ${username} — Demo pool prize: R${prizeAmount.toFixed(2)}`;
};
displayPurchases();
displayDemoWinners();
updateWalletBalance();
if(localStorage.getItem("dailyPoolDemoPlayersSeeded")==="true"){
 seedDemoPlayersButton.disabled=true;
 demoPlayersStatus.textContent="20 demo players are loaded. Clear demo cards to reset them.";
}
</script>
</body>
</html>

