Tutorial 1- Criando Olá Mundo! Crie uma pasta no Visual Studio Code, dentro desta pasta crie um novo arquivo "index.html" e cole o seguinte codigo:

"

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>tutorial JavaScript</title>

<H1> Tutorial JavaScript </H1> 

Exibindo Olá mundo
<button type="button" onclick="ola()">Aperte</button>

<p id="oi">...</p> 

<script src="script.js"></script>

"
Crie outro arquivo com o nome "script.js" e cole o seguinte codigo:

function ola(){

document.getElementById('oi').innerHTML = "Olá Mundo"; }
