<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Sorteio Blox Fruits</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;color:#fff;background:#061522}
body:before{content:"";position:fixed;inset:0;z-index:-2;background:radial-gradient(circle at 50% 20%,#1675a5 0,#082b40 35%,#031019 80%)}
body:after{content:"";position:fixed;inset:0;z-index:-1;background:linear-gradient(transparent 55%,rgba(0,0,0,.65))}
header{padding:25px 16px;text-align:center;border-bottom:2px solid #c88b22;background:rgba(3,12,20,.9)}
h1{margin:0;color:#ffd23c;text-shadow:3px 3px #702000;font-size:clamp(30px,7vw,58px);cursor:pointer}
.subtitle{margin-top:8px;font-size:17px}
.container{width:min(1050px,92%);margin:25px auto}
.card{background:rgba(5,15,24,.9);border:2px solid #9a6a20;border-radius:16px;padding:22px;margin:18px 0;box-shadow:0 10px 30px #0008}
.hero{text-align:center;background:linear-gradient(135deg,#083c5a,#07151f)}
.hero .sword{font-size:58px}.hero h2{font-size:clamp(25px,6vw,44px);margin:5px;color:#fff}
.hero strong{color:#ffd23c}
.info{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.info div{background:#102b3c;padding:17px;border-radius:10px;text-align:center}
.info b{display:block;color:#ffd23c;font-size:25px;margin-bottom:5px}
h2{color:#ffd23c}
.grid{display:grid;grid-template-columns:repeat(10,1fr);gap:7px;margin-top:16px}
.num{border:1px solid #5687a0;background:#123247;color:white;border-radius:7px;padding:10px 2px;font-weight:bold;cursor:pointer;transition:.15s;font-size:13px;word-break:break-word}
.num:hover{transform:translateY(-2px);border-color:#ffd23c}
.num.selected{background:#c79218;color:#111;border-color:#ffe477}
.num.confirmed{background:#17752b;border-color:#6cff82}
.modal{display:none;position:fixed;inset:0;background:#000b;align-items:center;justify-content:center;padding:20px;z-index:5}
.modal.show{display:flex}.modalbox{width:min(430px,100%);background:#0c1d29;border:2px solid #d29a28;border-radius:18px;padding:25px;text-align:center}
.modalbox h2{margin-top:0}
input{width:100%;padding:12px;border-radius:8px;border:1px solid #66899a;margin:8px 0;background:#07131b;color:#fff}
button{border:0;border-radius:9px;padding:12px 16px;font-weight:bold;cursor:pointer;margin:5px}
.whats{background:#19b957;color:#fff}.confirm{background:#ffd23c;color:#111}.cancel{background:#555;color:#fff}
.notice{line-height:1.55;color:#ddd}
footer{text-align:center;color:#9caab2;padding:30px 10px}
.status-bar{text-align:center;font-size:14px;color:#88c0d0;margin-top:10px;}
@media(max-width:700px){.info{grid-template-columns:1fr}.grid{grid-template-columns:repeat(5,1fr)}.num{padding:12px 2px}}
</style>
</head>
<body>
<header>
<h1>⚔️ SORTEIO BLOX FRUITS ⚔️</h1>
<div class="subtitle">Concorra a uma conta de Blox Fruits de nível máximo</div>
</header>

<main class="container">
<section class="card hero">
<div class="sword">⚔️ 🌊 🏝️ ⚔️</div>
<h2>CONTA DE <strong>NÍVEL MÁXIMO</strong></h2>
<p>Selecione um número e entre em contato pelo WhatsApp para solicitar sua participação no sorteio gratuito.</p>
</section>

<section class="card">
<div class="info">
<div><b>300</b>Números</div>
<div><b>GRÁTIS</b>Participação</div>
<div><b>18 DIAS</b>Data do sorteio</div>
</div>
</section>

<section class="card">
<h2>🔢 Escolha um número</h2>
<p class="notice">Clique em um número para selecioná-lo. A seleção só vira confirmação depois da sua confirmação manual.</p>
<div class="status-bar" id="syncStatus">🔄 Carregando números...</div>
<div class="grid" id="grid"></div>
</section>

<section class="card">
<h2>📜 Regras</h2>
<p class="notice">
• Sorteio gratuito.<br>
• Um número pode ser confirmado somente após a verificação manual do organizador.<br>
• O vencedor será informado conforme as regras divulgadas pelo organizador.<br>
• Este site não é afiliado, patrocinado ou endossado pela Roblox Corporation.
</p>
</section>
</main>

<footer>Site demonstrativo • Sorteio gratuito • 2026<br><small>Área administrativa disponível somente ao organizador.</small></footer>

<div class="modal" id="modal">
<div class="modalbox">
<h2 id="modalTitle">Número selecionado</h2>
<p>Você selecionou o número <b id="chosen"></b>.</p>
<p>Entre em contato pelo WhatsApp do organizador para solicitar a confirmação.</p>
<a id="wa" target="_blank" rel="noopener"><button class="whats">💬 Abrir WhatsApp</button></a>
<br>
<button class="cancel" id="close">Fechar</button>
</div>
</div>

<div class="modal" id="adminLogin">
<div class="modalbox">
<h2>🔐 Área do ADM</h2>
<p>Digite a senha do administrador.</p>
<input id="adminPassword" type="password" placeholder="Senha">
<button class="confirm" id="loginBtn">Entrar</button>
<button class="cancel" id="loginClose">Fechar</button>
<p id="loginError" style="color:#ff7777;display:none">Senha incorreta.</p>
</div>
</div>

<div class="modal" id="adminPanel">
<div class="modalbox">
<h2>⚓ Painel do ADM</h2>
<p>Número: <b id="adminNumber"></b></p>
<input id="personName" maxlength="22" placeholder="Nome da pessoa">
<button class="confirm" id="saveName">✅ Colocar nome no número</button>
<button class="cancel" id="removeName">🗑️ Liberar número</button>
<button class="cancel" id="panelClose">Fechar</button>
</div>
</div>

<script>
const WHATSAPP = "5521996520086";
const ADMIN_PASSWORD = "Jurupinga";

// === BANCO DE DADOS EM NUVEM PARA TESTE DE SINCRONIZAÇÃO ===
const BIN_ID = "67bd23d4e41b4d34e499d638"; 
const MASTER_KEY = "$2a$10$8vvh0v4Ew/G7Qj4W5VqI.eK/UuS.a8Jc4FhI.p0u8/P2eR2/0o.2y"; 
const API_URL = `https://api.jsonbin.io/v3/b/${BIN_ID}`;

const grid = document.getElementById("grid");
const modal = document.getElementById("modal");
const chosen = document.getElementById("chosen");
const wa = document.getElementById("wa");
const syncStatus = document.getElementById("syncStatus");

const adminLogin = document.getElementById("adminLogin");
const adminPanel = document.getElementById("adminPanel");
const adminPassword = document.getElementById("adminPassword");
const loginError = document.getElementById("loginError");
const adminNumber = document.getElementById("adminNumber");
const personName = document.getElementById("personName");

let current = null;
let adminTarget = null;
let confirmed = {};

function render(){
  grid.innerHTML = "";
  for(let i=1; i<=300; i++){
    const n = String(i).padStart(3, "0");
    const b = document.createElement("button");
    b.className = "num" + (confirmed[n] ? " confirmed" : "");
    b.textContent = confirmed[n] ? confirmed[n] : n;
    b.title = confirmed[n] ? "Confirmado: " + confirmed[n] : "Selecionar número";
    b.onclick = () => openNumber(n);
    grid.appendChild(b);
  }
}

render();

async function loadData() {
  try {
    const res = await fetch(API_URL + "/latest", {
      headers: { "X-Master-Key": MASTER_KEY }
    });
    const data = await res.json();
    confirmed = data.record || {};
    syncStatus.textContent = "🟢 Dados sincronizados em tempo real";
    syncStatus.style.color = "#6cff82";
    render();
  } catch(e) {
    syncStatus.textContent = "⚠️ Erro ao conectar ao servidor";
    syncStatus.style.color = "#ff7777";
  }
}

async function saveData() {
  syncStatus.textContent = "⏳ Salvando alteração na nuvem...";
  syncStatus.style.color = "#ffd23c";
  try {
    await fetch(API_URL, {
      method: "PUT",
      headers: {
        "Content-Type": "application/json",
        "X-Master-Key": MASTER_KEY
      },
      body: JSON.stringify(confirmed)
    });
    syncStatus.textContent = "🟢 Dados salvos e sincronizados!";
    syncStatus.style.color = "#6cff82";
    render();
  } catch(e) {
    alert("Erro ao salvar no servidor online.");
  }
}

function openNumber(n){
  current = n;
  chosen.textContent = n;
  wa.href = `https://wa.me/${WHATSAPP}?text=${encodeURIComponent("Olá! Quero participar do sorteio e gostaria de solicitar o número "+n+".")}`;
  modal.classList.add("show");
}

document.getElementById("close").onclick = () => modal.classList.remove("show");
modal.onclick = e => { if(e.target === modal) modal.classList.remove("show"); };

/* Área ADM: clique no título do site 5 vezes para abrir o login. */
let adminClicks = 0;
let adminTimer = null;
document.querySelector("header h1").addEventListener("click", () => {
  adminClicks++;
  clearTimeout(adminTimer);
  adminTimer = setTimeout(() => adminClicks = 0, 1200);
  if(adminClicks >= 5){
    adminClicks = 0;
    adminPassword.value = "";
    loginError.style.display = "none";
    adminLogin.classList.add("show");
    adminPassword.focus();
  }
});

document.getElementById("loginBtn").onclick = () => {
  if(adminPassword.value === ADMIN_PASSWORD){
    adminLogin.classList.remove("show");
    if(current){
      adminTarget = current;
      adminNumber.textContent = current;
      personName.value = confirmed[current] || "";
      adminPanel.classList.add("show");
    }
  } else {
    loginError.style.display = "block";
  }
};

document.getElementById("loginClose").onclick = () => adminLogin.classList.remove("show");
document.getElementById("panelClose").onclick = () => adminPanel.classList.remove("show");

document.getElementById("saveName").onclick = async () => {
  const name = personName.value.trim();
  if(!adminTarget || !name) return;
  
  confirmed[adminTarget] = name.slice(0, 22);
  adminPanel.classList.remove("show");
  modal.classList.remove("show");
  await saveData();
};

document.getElementById("removeName").onclick = async () => {
  if(!adminTarget) return;
  
  delete confirmed[adminTarget];
  adminPanel.classList.remove("show");
  modal.classList.remove("show");
  await saveData();
};

adminLogin.addEventListener("click", e => { if(e.target === adminLogin) adminLogin.classList.remove("show"); });
adminPanel.addEventListener("click", e => { if(e.target === adminPanel) adminPanel.classList.remove("show"); });

loadData();
setInterval(loadData, 4000);
</script>
</body>
</html>
