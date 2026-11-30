
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Junior's Kitchen</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#050805;color:white;
 font-family:Arial,sans-serif;
 text-align:center;
}
header{padding:25px 12px}
.logo{
 color:#39ff14;font-family:monospace;
 font-size:clamp(25px,6vw,55px);
 text-shadow:0 0 15px #39ff14;
 border:3px solid #39ff14;
 border-radius:20px;padding:25px 10px;
 background:repeating-linear-gradient(0deg,#071207,#071207 3px,#0b1c0b 4px);
}
h1,h2{color:#39ff14;text-shadow:0 0 10px #39ff14}
main{max-width:850px;margin:auto;padding:15px}
.panel{
 background:#101810;border:1px solid #39ff14;
 border-radius:18px;padding:25px;margin:15px 0;
}
input,textarea{
 width:100%;padding:14px;margin:10px 0;
 background:#050805;color:white;
 border:1px solid #39ff14;border-radius:8px;
 font-size:16px;
}
button{
 background:#39ff14;color:#031003;
 border:0;border-radius:9px;
 padding:13px 20px;margin:6px;
 font-weight:bold;cursor:pointer;
}
button:hover{background:#a0ff91}
.secondary{background:#263626;color:white}
.hidden{display:none!important}
.grid{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:15px;
}
.tile{
 background:#172217;border:1px solid #438b43;
 border-radius:14px;padding:18px;
}
.egg{font-size:45px}
.small{color:#b7cbb5;font-size:13px}
.status{color:#39ff14;min-height:24px}
footer{padding:20px;color:#8caa8c}
</style>
</head>
<body>

<header>
 <div class="logo">
  &lt;!DOCTYPE HTML&gt;<br>
  &lt;title&gt;GOHAN311&lt;/title&gt;
 </div>
 <h1>🥚 JUNIOR'S KITCHEN 🥚</h1>
 <p>A chaotic HowToBasic-inspired fan site</p>
</header>

<main>

<!-- GATE -->
<section id="gate" class="panel">
 <h2>🔐 KITCHEN GATE</h2>
 <p>Enter the gate password.</p>
 <input id="password" type="password"
 placeholder="Gate password" autocomplete="off">
 <button onclick="enter()">ENTER</button>
 <p id="message" class="status"></p>
</section>

<!-- WELCOME -->
<section id="welcome" class="panel hidden">
 <h2>WELCOME TO THE KITCHEN!</h2>
 <div class="egg">🥚🍳🥚</div>
 <p>Prepare yourself for some extremely questionable tutorials.</p>
 <button onclick="page('tutorials')">START COOKING</button>
</section>

<!-- TUTORIALS -->
<section id="tutorials" class="panel hidden">
 <h2>📚 CHOOSE A TUTORIAL</h2>
 <div class="grid">
  <div class="tile">
   <div class="egg">🚽🥚</div>
   <h3>Fix a toilet</h3>
   <button onclick="lesson('toilet')">START</button>
  </div>
  <div class="tile">
   <div class="egg">🍍🍕</div>
   <h3>Pineapple pizza</h3>
   <button onclick="lesson('pizza')">START</button>
  </div>
  <div class="tile">
   <div class="egg">🥚</div>
   <h3>Egg basics</h3>
   <button onclick="lesson('egg')">START</button>
  </div>
 </div>
 <button class="secondary" onclick="page('welcome')">BACK</button>
</section>

<!-- LESSON -->
<section id="lesson" class="panel hidden">
 <h2 id="lessonTitle">Tutorial</h2>
 <p id="lessonIntro"></p>
 <ol id="lessonSteps" style="text-align:left;line-height:2"></ol>
 <div class="egg" id="eggDisplay">🥚</div>
 <p>Eggs thrown: <b id="eggCount">0</b></p>
 <button onclick="throwEgg()">🥚 THROW EGG!</button>
 <button class="secondary" onclick="resetEggs()">RESET</button>
 <br>
 <button class="secondary" onclick="page('tutorials')">BACK</button>
</section>

<!-- ADMIN WELCOME -->
<section id="adminWelcome" class="panel hidden">
 <h2>🛠️ WELCOME TO ADMIN MODE</h2>
 <p>Admin access detected.</p>
 <button onclick="page('confirmation')">CONTINUE</button>
</section>

<!-- ADMIN CONFIRMATION -->
<section id="confirmation" class="panel hidden">
 <h2>ADMIN CONFIRMATION</h2>
 <p>Are you authorized to manage this website?</p>
 <button onclick="page('admin')">YES</button>
 <button class="secondary" onclick="restart()">NO - RESTART</button>
</section>

<!-- ADMIN PANEL -->
<section id="admin" class="panel hidden">
 <h2>⚙️ ADMIN CONTROL PANEL</h2>
 <h3>CREATE A NEW TUTORIAL</h3>
 <input id="newTitle" placeholder="Tutorial title">
 <textarea id="newDescription" rows="4"
 placeholder="Describe your tutorial idea"></textarea>
 <button onclick="generate()">GENERATE TUTORIAL</button>
 <button class="secondary" onclick="search()">SEARCH HOWTOBASIC</button>
 <div id="result" class="tile hidden"></div>
 <button class="secondary" onclick="page('welcome')">EXIT ADMIN</button>
 <p class="small">
 Demo generator only. A real ChatGPT AI connection requires a secure backend.
 </p>
</section>

</main>

<footer>
 🥚 Junior's Kitchen · Unofficial fan-made website
</footer>

<script>
const pages=[
"gate","welcome","tutorials","lesson",
"adminWelcome","confirmation","admin"
];

function page(id){
 pages.forEach(p=>{
  document.getElementById(p).classList.toggle("hidden",p!==id);
 });
}

function enter(){
 const p=document.getElementById("password").value;
 if(p==="JUNIOREATCOOKIES"){
  page("welcome");
 }else if(p==="Godofsharp#123"){
  page("adminWelcome");
 }else{
  document.getElementById("message").textContent="WRONG PASSWORD!";
 }
}

document.getElementById("password").addEventListener("keydown",e=>{
 if(e.key==="Enter")enter();
});

function restart(){
 document.getElementById("password").value="";
 document.getElementById("message").textContent="";
 page("gate");
}

const tutorials={
 toilet:{
  title:"HOW TO FIX A TOILET 🚽",
  intro:"A ridiculous comedy tutorial! For real repairs, get help from a qualified adult or plumber.",
  steps:[
   "Inspect the imaginary toilet.",
   "Find your imaginary toolbox.",
   "Throw a virtual egg!",
   "Declare the toilet fixed."
  ]
 },
 pizza:{
  title:"HOW TO MAKE PINEAPPLE PIZZA 🍍",
  intro:"Welcome to the pineapple pizza laboratory!",
  steps:[
   "Get a pizza base.",
   "Add tomato sauce.",
   "Add cheese.",
   "Add pineapple pieces.",
   "Bake with adult supervision and follow oven safety instructions.",
   "Enjoy your pizza!"
  ]
 },
 egg:{
  title:"EGG BASICS 🥚",
  intro:"Welcome to Egg School.",
  steps:[
   "Observe the egg.",
   "Give the egg a name.",
   "Respect the egg.",
   "Congratulations. You graduated!"
  ]
 }
};

let count=0;

function lesson(type){
 const t=tutorials[type];
 document.getElementById("lessonTitle").textContent=t.title;
 document.getElementById("lessonIntro").textContent=t.intro;
 const list=document.getElementById("lessonSteps");
 list.innerHTML="";
 t.steps.forEach(s=>{
  const li=document.createElement("li");
  li.textContent=s;
  list.appendChild(li);
 });
 resetEggs();
 page("lesson");
}

function throwEgg(){
 count++;
 document.getElementById("eggCount").textContent=count;
 document.getElementById("eggDisplay").textContent=
  "🥚 ".repeat(Math.min(count,15));
}

function resetEggs(){
 count=0;
 document.getElementById("eggCount").textContent=0;
 document.getElementById("eggDisplay").textContent="🥚";
}

function generate(){
 const title=document.getElementById("newTitle").value.trim();
 const description=document.getElementById("newDescription").value.trim();
 if(!title){
  alert("Enter a tutorial title!");
  return;
 }

 const result=document.getElementById("result");
 result.innerHTML="";

 const heading=document.createElement("h3");
 heading.textContent=title;
 const desc=document.createElement("p");
 desc.textContent=description||"A mystery tutorial!";
 const list=document.createElement("ol");

 [
  "Introduce the tutorial.",
  "Gather safe materials.",
  "Explain the steps clearly.",
  "Add a virtual egg-throwing comedy moment.",
  "Finish with a kitchen celebration!"
 ].forEach(s=>{
  const li=document.createElement("li");
  li.textContent=s;
  list.appendChild(li);
 });

 result.append(heading,desc,list);
 result.classList.remove("hidden");
}

function search(){
 const title=document.getElementById("newTitle").value.trim()
  ||"HowToBasic";
 const url="https://www.youtube.com/results?search_query="
  +encodeURIComponent("HowToBasic "+title);
 window.open(url,"_blank","noopener");
}
</script>
</body>
</html>
