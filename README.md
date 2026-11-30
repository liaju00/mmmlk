<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Ciência das Baterias: Do Cigarro Eletrônico aos Robôs Espaciais</title>
<style>
:root {
--primary: #0f172a;
--secondary: #1e293b;
--accent: #38bdf8;
--highlight: #f59e0b;
--danger: #ef4444;
--success: #10b981;
--text: #f8fafc;
--text-muted: #94a3b8;
}

* {
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
background-color: var(--primary);
color: var(--text);
line-height: 1.6;
}

header {
background: linear-gradient(135deg, #020617 0%, #1e3a8a 100%);
padding: 3rem 1.5rem;
text-align: center;
border-bottom: 3px solid var(--accent);
}

header h1 {
font-size: 2.5rem;
margin-bottom: 0.5rem;
color: var(--accent);
}

header p {
font-size: 1.2rem;
color: var(--text-muted);
max-width: 700px;
margin: 0 auto;
}

nav {
background-color: var(--secondary);
padding: 1rem;
position: sticky;
top: 0;
z-index: 100;
display: flex;
justify-content: center;
gap: 1.5rem;
flex-wrap: wrap;
box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
}

nav a {
color: var(--text);
text-decoration: none;
font-weight: bold;
padding: 0.5rem 1rem;
border-radius: 5px;
transition: background 0.3s;
}

nav a:hover {
background-color: var(--accent);
color: var(--primary);
}

main {
max-width: 1000px;
margin: 2rem auto;
padding: 0 1.5rem;
}

section {
background-color: var(--secondary);
border-radius: 10px;
padding: 2rem;
margin-bottom: 2rem;
box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

h2 {
color: var(--accent);
margin-bottom: 1rem;
border-bottom: 2px solid #334155;
padding-bottom: 0.5rem;
}

h3 {
color: var(--highlight);
margin: 1.2rem 0 0.5rem;
}

p {
margin-bottom: 1rem;
}

.grid-cards {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
gap: 1.5rem;
margin-top: 1.5rem;
}

.card {
background-color: var(--primary);
padding: 1.5rem;
border-radius: 8px;
border-left: 4px solid var(--accent);
}

.card.warning {
border-left-color: var(--danger);
}

.card.space {
border-left-color: var(--highlight);
}

/* Simulador Interativo */
.simulator {
background-color: #020617;
padding: 1.5rem;
border-radius: 8px;
text-align: center;
margin-top: 1.5rem;
}

.battery-container {
display: flex;
align-items: center;
justify-content: center;
margin: 1.5rem 0;
}

.battery-body {
width: 250px;
height: 100px;
border: 4px solid var(--text);
border-radius: 10px;
padding: 5px;
position: relative;
background-color: #1e293b;
}

.battery-tip {
width: 15px;
height: 40px;
background-color: var(--text);
border-radius: 0 5px 5px 0;
}

.battery-level {
height: 100%;
width: 100%;
background-color: var(--success);
border-radius: 5px;
transition: width 0.5s, background-color 0.5s;
display: flex;
align-items: center;
justify-content: center;
font-weight: bold;
color: #000;
}

.btn-group {
display: flex;
gap: 1rem;
justify-content: center;
flex-wrap: wrap;
}

button {
background-color: var(--accent);
color: var(--primary);
border: none;
padding: 0.7rem 1.2rem;
font-size: 1rem;
font-weight: bold;
border-radius: 5px;
cursor: pointer;
transition: transform 0.2s, opacity 0.2s;
}

button:hover {
transform: scale(1.05);
opacity: 0.9;
}

/* Quiz */
.quiz-option {
display: block;
width: 100%;
text-align: left;
background-color: var(--primary);
color: var(--text);
margin-bottom: 0.5rem;
border: 1px solid #334155;
}

.quiz-option:hover {
background-color: #334155;
transform: none;
}

#quiz-feedback {
margin-top: 1rem;
font-weight: bold;
}

footer {
text-align: center;
padding: 2rem;
color: var(--text-muted);
font-size: 0.9rem;
}
</style>
</head>
<body>

<header>
<h1>⚡ A Ciência das Baterias</h1>
<p>Da química no bolso (cigarros eletrônicos) até a exploração de outros planetas (robôs espaciais).</p>
</header>

<nav>
<a href="#como-funciona">Como Funciona</a>
<a href="#litio">O Poder do Lítio</a>
<a href="#aplicacoes">Do Vape a Marte</a>
<a href="#quiz">Teste seus Conhecimentos</a>
</nav>

<main>
<!-- Seção 1: Eletroquímica Básica -->
<section id="como-funciona">
<h2>1. Eletroquímica: O Motor Invisível</h2>
<p>Na Química do Ensino Médio, estudamos que uma bateria é um dispositivo que transforma <strong>energia química em energia elétrica</strong> por meio de reações de <strong>oxirredução (redox)</strong>.</p>

<div class="grid-cards">
<div class="card">
<h3>Ânodo (-)</h3>
<p>É o polo negativo onde ocorre a <strong>oxidação</strong> (perda de elétrons). Os elétrons saem daqui e viajam pelo circuito externo para alimentar o aparelho.</p>
</div>
<div class="card">
<h3>Cátodo (+)</h3>
<p>É o polo positivo onde ocorre a <strong>redução</strong> (ganho de elétrons). Ele recebe os elétrons que passaram pelo circuito.</p>
</div>
<div class="card">
<h3>Eletrólito</h3>
<p>Substância que permite a passagem de <strong>íons</strong> entre o ânodo e o cátodo, fechando o circuito interno sem deixar os elétrons passarem por dentro.</p>
</div>
</div>

<!-- Simulador Interativo -->
<div class="simulator">
<h3>🔋 Simulador de Carga e Descarga (Íons de Lítio)</h3>
<p id="sim-status">Estado: Bateria carregada. Pronta para fornecer energia!</p>
<div class="battery-container">
<div class="battery-body">
<div class="battery-level" id="battery-bar">100%</div>
</div>
<div class="battery-tip"></div>
</div>
<div class="btn-group">
<button onclick="usarBateria()">⚡ Usar Aparelho (Descarga)</button>
<button onclick="carregarBateria()">🔌 Recarregar (Eletrólise)</button>
</div>
</div>
</section>

<!-- Seção 2: Baterias de Íons de Lítio -->
<section id="litio">
<h2>2. Por que o Lítio mudou o mundo?</h2>
<p>O <strong>Lítio (Li)</strong> é o metal mais leve da tabela periódica e possui um altíssimo potencial de oxidação (perde elétrons com muita facilidade). Isso garante uma alta <strong>densidade energética</strong>: muita energia guardada em pouco peso e espaço.</p>
<p>Nas baterias recarregáveis de íons de lítio (Li-ion):</p>
<ul>
<li><strong>Na descarga (uso):</strong> Íons Li⁺ migram do ânodo (geralmente grafite) para o cátodo (óxidos metálicos).</li>
<li><strong>Na recarga:</strong> A energia da tomada força os íons Li⁺ a fazerem o caminho inverso, armazenando energia novamente.</li>
</ul>
</section>

<!-- Seção 3: Aplicações Extremas -->
<section id="aplicacoes">
<h2>3. Do Cigarro Eletrônico aos Robôs Espaciais</h2>
<p>A mesma família tecnológica — as baterias de íons de lítio — alimenta dispositivos completamente diferentes, exigindo engenharias específicas para cada desafio.</p>

<div class="grid-cards">
<div class="card warning">
<h3>💨 Cigarros Eletrônicos (Vapes)</h3>
<p><strong>O Desafio:</strong> Precisam liberar muita corrente elétrica em poucos segundos para aquecer uma resistência metálica e vaporizar o líquido.</p>
<p><strong>O Risco Químico:</strong> Como são baratos e compactos, muitas vezes não possuem bons sistemas de controle térmico. Se a bateria superaquecer ou sofrer curto-circuito, ocorre a <em>fuga térmica</em>, podendo causar explosões e incêndios.</p>
</div>
