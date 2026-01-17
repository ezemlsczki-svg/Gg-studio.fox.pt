<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>GG Studio • Futuro da Programação</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:black;
    color:#00ffff;
    text-align:center;
}

header{
    padding:40px;
    text-shadow:0 0 20px cyan;
}

nav button{
    margin:5px;
    padding:12px 18px;
    background:black;
    color:cyan;
    border:2px solid cyan;
    box-shadow:0 0 15px cyan;
    cursor:pointer;
}

nav button:hover{
    background:cyan;
    color:black;
}

.container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    margin-top:30px;
}

.card{
    width:300px;
    margin:15px;
    padding:20px;
    border:2px solid cyan;
    box-shadow:0 0 20px cyan;
    display:none;
}

.neon{
    box-shadow:0 0 25px cyan, 0 0 60px cyan;
}

footer{
    margin-top:40px;
    padding:20px;
    color:#0ff;
}
</style>
</head>

<body>

<header>
    <h1>GG STUDIO</h1>
    <p>Programador do Futuro • Ano 49392839</p>
</header>

<nav>
    <button onclick="mostrar('logica')">Lógica</button>
    <button onclick="mostrar('roblox')">Roblox</button>
    <button onclick="mostrar('discord')">Discord</button>
    <button onclick="mostrar('whatsapp')">WhatsApp</button>
    <button onclick="mostrar('sites')">Sites</button>
    <button onclick="mostrar('github')">GitHub</button>
    <button onclick="mostrar('apps')">Apps</button>
</nav>

<div class="container">

<div id="logica" class="card neon">
<h2>🧠 Lógica de Programação</h2>
<p>
Lógica é pensar antes de codar.<br><br>
➡ Entrada → Processamento → Saída<br><br>
Exemplo:<br>
Se clicar → ação acontece<br>
Se errar → mostra erro<br><br>
SEM lógica, nenhum código funciona.
</p>
</div>

<div id="roblox" class="card">
<h2>🎮 Roblox Script (Lua)</h2>
<p>
Roblox usa Lua.<br><br>
Você cria jogos, sistemas e animações.<br><br>
Exemplo:<br>
<code>print("Olá Roblox")</code>
</p>
</div>

<div id="discord" class="card">
<h2>🤖 Bot de Discord</h2>
<p>
Usa JavaScript + Node.js.<br><br>
Bots fazem:<br>
✔ Comandos<br>
✔ Música<br>
✔ Moderação
</p>
</div>

<div id="whatsapp" class="card">
<h2>📱 Bot de WhatsApp</h2>
<p>
Usa JavaScript ou Python.<br><br>
Automatiza mensagens, grupos e respostas.
</p>
</div>

<div id="sites" class="card">
<h2>🌐 Criar Sites</h2>
<p>
HTML → estrutura<br>
CSS → visual<br>
JavaScript → interação<br><br>
Todo site do Google usa isso.
</p>
</div>

<div id="github" class="card">
<h2>🐙 GitHub</h2>
<p>
GitHub serve para:<br>
✔ Guardar código<br>
✔ Criar link do site<br>
✔ Publicar projetos
</p>
</div>

<div id="apps" class="card">
<h2>💻 Apps para Programar</h2>
<p>
VS Code<br>
Replit<br>
Spck Editor<br>
GitHub Desktop<br>
Notepad++
</p>
</div>

</div>

<footer>
© GG Studio • Hacker Futurista
</footer>

<script>
function mostrar(id){
    let cards=document.querySelectorAll('.card');
    cards.forEach(c=>c.style.display="none");
    document.getElementById(id).style.display="block";
}
</script>

</body>
</html><!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>GG Studio • Futuro da Programação</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:black;
    color:#00ffff;
    text-align:center;
}

header{
    padding:40px;
    text-shadow:0 0 20px cyan;
}

nav button{
    margin:5px;
    padding:12px 18px;
    background:black;
    color:cyan;
    border:2px solid cyan;
    box-shadow:0 0 15px cyan;
    cursor:pointer;
}

nav button:hover{
    background:cyan;
    color:black;
}

.container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    margin-top:30px;
}

.card{
    width:300px;
    margin:15px;
    padding:20px;
    border:2px solid cyan;
    box-shadow:0 0 20px cyan;
    display:none;
}

.neon{
    box-shadow:0 0 25px cyan, 0 0 60px cyan;
}

footer{
    margin-top:40px;
    padding:20px;
    color:#0ff;
}
</style>
</head>

<body>

<header>
    <h1>GG STUDIO</h1>
    <p>Programador do Futuro • Ano 49392839</p>
</header>

<nav>
    <button onclick="mostrar('logica')">Lógica</button>
    <button onclick="mostrar('roblox')">Roblox</button>
    <button onclick="mostrar('discord')">Discord</button>
    <button onclick="mostrar('whatsapp')">WhatsApp</button>
    <button onclick="mostrar('sites')">Sites</button>
    <button onclick="mostrar('github')">GitHub</button>
    <button onclick="mostrar('apps')">Apps</button>
</nav>

<div class="container">

<div id="logica" class="card neon">
<h2>🧠 Lógica de Programação</h2>
<p>
Lógica é pensar antes de codar.<br><br>
➡ Entrada → Processamento → Saída<br><br>
Exemplo:<br>
Se clicar → ação acontece<br>
Se errar → mostra erro<br><br>
SEM lógica, nenhum código funciona.
</p>
</div>

<div id="roblox" class="card">
<h2>🎮 Roblox Script (Lua)</h2>
<p>
Roblox usa Lua.<br><br>
Você cria jogos, sistemas e animações.<br><br>
Exemplo:<br>
<code>print("Olá Roblox")</code>
</p>
</div>

<div id="discord" class="card">
<h2>🤖 Bot de Discord</h2>
<p>
Usa JavaScript + Node.js.<br><br>
Bots fazem:<br>
✔ Comandos<br>
✔ Música<br>
✔ Moderação
</p>
</div>

<div id="whatsapp" class="card">
<h2>📱 Bot de WhatsApp</h2>
<p>
Usa JavaScript ou Python.<br><br>
Automatiza mensagens, grupos e respostas.
</p>
</div>

<div id="sites" class="card">
<h2>🌐 Criar Sites</h2>
<p>
HTML → estrutura<br>
CSS → visual<br>
JavaScript → interação<br><br>
Todo site do Google usa isso.
</p>
</div>

<div id="github" class="card">
<h2>🐙 GitHub</h2>
<p>
GitHub serve para:<br>
✔ Guardar código<br>
✔ Criar link do site<br>
✔ Publicar projetos
</p>
</div>

<div id="apps" class="card">
<h2>💻 Apps para Programar</h2>
<p>
VS Code<br>
Replit<br>
Spck Editor<br>
GitHub Desktop<br>
Notepad++
</p>
</div>

</div>

<footer>
© GG Studio • Hacker Futurista
</footer>

<script>
function mostrar(id){
    let cards=document.querySelectorAll('.card');
    cards.forEach(c=>c.style.display="none");
    document.getElementById(id).style.display="block";
}
</script>

</body>
</html>
