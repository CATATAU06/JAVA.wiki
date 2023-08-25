Tutorial 1- Criando Olá Mundo!
Crie uma pasta no Visual Studio Code, dentro desta pasta crie um novo arquivo "index.html" e cole o seguinte codigo:

"<!DOCTYPE html>

<html lang="pt-br">

<head>

`<meta charset="UTF-8">`

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`

`<title>tutorial JavaScript</title>`
</head>

<body>

`<H1> Tutorial JavaScript </H1> `
 <h2> Exibindo Olá mundo </h2>

`<button type="button" onclick="ola()">Aperte</button>`


`<p id="oi">...</p> `

`<script src="script.js"></script>`
</body>

</html>"

Crie outro arquivo com o nome "script.js" e cole o seguinte codigo:

function ola(){

`document.getElementById('oi').innerHTML = "Olá Mundo";`
}