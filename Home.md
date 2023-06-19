Welcome to the CadernoJS__ wiki!
# **-1 Tutorial de como exibir  a horas em HTML**
Primeiramente iremos criar um arquivo em HTML, aonde colocaremos `HTML:5` ele vai ficar desse jeito 
###  `<!DOCTYPE html>`
###  `<html>`
###  `<head>`
###  `<meta charset="UTF-8">`
### ` <meta name="viewport" content="width=device-width, initial-scale=1.0">`
### `<title>Document</title>`
### `</head>`
### `<body>`
### `</body>`
### `</html>`
###  quando você usa "/" ele vai fechar uma parte do seu código 
# - Agora vamos colocar a tag `button` em seu código essa tag vai criar um botão em seu html vamos usar esse botão para exibir as horas! 
 `<body>`
### `<button type="button" onclick="document.getElementById('demo').innerHTML = Date()">`
###  `!</button>`
### `<p id="demo">`
### `</p>`
### `</body>`
### `<button type="button" onclick="document.getElementById('demo').innerHTML = Date()">  aperte aqui para ver as horas!</button>`
### desse jeito ele vai amostrar um nome dentro do botão

# -segundo modo
 ### Para começar a exibir a data em HTML, primeiro vamos fazer um novo arquivo HTML, como por exemplo "index.html". Logo após criar o arquivo, colocaremos as tags básicas do arquivo HTML,

# <title> , vamos monta-lá da seguinte forma :
     
 ### 
     ` <!DOCTYPE html> `
     ` <html> `
     ` <head> `
     ` <meta charset="UTF-8"> `
         ` <meta http-equiv="X-UA-Compatible" content="IE=edge"> `
         ` <meta name="viewport" content="width=device-width, initial-scale=1.0"> `
     ` <title></title> `
     ` </head> `
     ` <body> `
     ` </body> `
     ` </html> `
 ### quando você usa "/" ele vai fechar uma parte do seu código
 ### vamos colocar  dois botões no HTML
### use a tag `<button>` para criar um botão em seu HTML 

      `<body>`
        `<button type="button" onclick="datahora()"> O texto que irá dentro do botão</button>`
        `<p id="demo">texto que irá no paragrafo</p>`
      `</body>`

## Criar um arquivo JS (java script) e likar com o HTML 
 ###
     `<body>`
       `<script src="script.js"></script>`
     `</body>`

- Criar uma função JavaScript
Para podermos recriar o código dentro do JavaScript, precisaremos criar uma função vazia na que deve ter seu conteúdo explícito entre as chaves da função.

function datahora(){

}
- Criar a função que exiba a Data e Hora atuais ao clicar no botão programado
Feita a função datahora(), agora colocaremos o código que queremos que seja executado dentro dela, como no exemplo a seguir.

function datahora(){

     `document.getElementById('demo').innerHTML = Date()`

}

Esta função tem o mesmo efeito que a outra, a principal diferença é a facilidade do código por ser menor e mais prático, além de separá-lo do HTML e tendo um arquivo próprio, tendo mais organização.

- Linkar a função do JavaScript no botão criado no HTML
E por fim, faltou para nós só linkarmos a função criada no botão que esta dentro do HTML, algo simples de se fazer, pois pegaremos o nome da função, que no caso é  `datahora()` e colocaremos dentro do `onclick` que ficará da seguinte maneira
     `<button type="button" onclick="datahora()">`
