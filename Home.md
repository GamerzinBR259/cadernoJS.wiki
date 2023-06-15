# 1 Tutorial - Como Exibir a data em Documento HTML de duas formas diferentes

### - Introdução

Neste tutorial iremos aprender a como criar uma página HMTL básica com um botão, e ao clicar nesse botão, utiliza uma função JavaScript e exibe a data e hora atuais.

### - Criar o arquivo HTML

Para começar a exibir a data em HTML, primeiro vamos fazer um novo arquivo HTML, como por exemplo "index.html". Logo após criar o arquivo, colocaremos as tags básicas do arquivo HTML, <html> <head> <title> <body>, vamos monta-lá da seguinte forma : 


`<!DOCTYPE html>`

`<html>`

`<head>`

`<meta charset="UTF-8">`

`<meta http-equiv="X-UA-Compatible" content="IE=edge">`

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`

`<title>Document</title>`

`</head>`

`<body>`

`</body>`

`</html>`
 
sendo o "/" o caractér que fecha a tag, também pode se usar o comando html5 para agilizar o processo.

### - Colocar o botão

Utilizaremos a tag `<button>` para criar o botão e adicionaremos a função `"onclick"`(ao clicar) , e em baixo colocar um id no paragrafo para especificá-lo

`<body>`

`<button type="button" onclick="document.getElementById('demo').innerHTML = Date()">` O texto que irá dentro do botão`</button>`

`<p id="demo"`>texto que irá no paragrafo`</p>`

`</body>`


Deste modo, o JavaScript está dentro do HTML.

### - Outro método

Neste método, vamos criar praticamente tudo do mesmo modo, a diferença é que vamos separar o JavaScript do Html com a criação de um novo arquivo, como por exemplo o `script.js`.

### - Criar o arquivo HTML

`<!DOCTYPE html>`

`<html>`

`<head>`

`<title></title>`

`</head>`

`<body>`

`</body>`

`</html>`

pode se usar o comando html5 para agilizar o processo.

### - Colocar o botão

Utilizaremos a tag `<button>` para criar o botão e adicionaremos a função `"onclick"`(ao clicar) , e em baixo colocar um id no paragrafo para especificá-lo

`<body>`

`<button type="button" onclick="datahora()">` O texto que irá dentro do botão`</button>`

`<p id="demo"`>texto que irá no paragrafo`</p>`

`</body>`

### - Criar o arquivo JavaScript e linkar ao HTML

Para realizar a linkagem do JavaScript no HTML, podemos fazer do seguinte método


`<body>`

`<script src="script.js"></script>`

`</body>`

### - Criar uma função JavaScript

Para podermos recriar o código dentro do JavaScript, precisaremos criar uma função vazia na que deve ter seu conteúdo explícito entre as chaves da função. 

function datahora(){

}

### - Criar a função que exiba a Data e Hora atuais ao clicar no botão programado

Feita a função datahora(), agora colocaremos o código que queremos que seja executado dentro dela, como no exemplo a seguir.

function datahora(){

   `document.getElementById('demo').innerHTML = Date()`

}

Esta função tem o mesmo efeito que a outra, a principal diferença é a facilidade do código por ser menor e mais prático, além de separá-lo do HTML e tendo um arquivo próprio, tendo mais organização.

### - Linkar a função do JavaScript no botão criado no HTML

E por fim, faltou para nós só linkarmos a função criada no botão que esta dentro do HTML, algo simples de se fazer, pois pegaremos o nome da função, que no caso é `datahora()` e colocaremos dentro do `onclick`, que ficará da seguinte maneira

`<button type="button" onclick="datahora()">` O texto que irá dentro do botão`</button>`


Vale ressaltar que jamais se esqueça dos parênteses na hora que colocar a função dentro do onclick, pois é assim que o programa reconhecerá que aquilo se trata de uma Função JavaScript. 

# Tutorial 2 - Como fazer a transição de imagens no HTML com JavaScript de duas formas diferentes

### - Introdução

Neste tutorial iremos aprender a fazer transição de imagens no HTML utilizando o JavaScript, utilizando dois botões para realizar esse processo.

### - Criar o arquivo HTML

Para começar a exibir a data em HTML, primeiro vamos fazer um novo arquivo HTML, como por exemplo "index.html". Logo após criar o arquivo, colocaremos as tags básicas do arquivo HTML, <html> <head> <title> <body>, vamos monta-lá da seguinte forma : 


`<!DOCTYPE html>`

`<html>`

`<head>`

`<meta charset="UTF-8">`

`<meta http-equiv="X-UA-Compatible" content="IE=edge">`

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`

`<title></title>`

`</head>`

`<body>`

`</body>`

`</html>`
 
sendo o "/" o caractér que fecha a tag, também pode se usar o comando html5 para agilizar o processo.

### - Colocar os dois botões no HTML, um para mudar a imagem e outro para voltar a imagem original

Utilizaremos a tag `<button>` para criar o botão e em sequência colocaremos um id no botão para especificá-lo.

`<body>`

`<button type="button" id="mudar">Texto que irá no botão</button>` 

`<button type="button" id="voltar">Texto que irá no botão</button>` 

Logo em seguida, adicionaremos a função "onclick"(ao clicar) no botão, e dentro do onclick, colocaremos a função JavaScript.

`<body>`

`<button type="button" id="mudar" onclick="document.getElementById('myImage').src='Lampada_on.gif'">Texto que irá no botão</button>` 

`<button type="button" id="voltar" onclick="document.getElementById('myImage').src='Lampada_off.gif'">Texto que irá no botão</button>`

</body>

Também adicionaremos uma imagem para que fique ativada caso ainda nenhum botão seja clicado.

`<body>`

`<button type="button" id="mudar" onclick="document.getElementById('myImage').src='Lampada_on.gif'">Texto que irá no botão</button>` 

`<img id="myImage" src="Lampada_off.gif" style="width:100px">`

`<button type="button" id="voltar" onclick="document.getElementById('myImage').src='Lampada_off.gif'">Texto que irá no botão</button>`

### - Outro método

Neste método, vamos criar praticamente tudo do mesmo modo, a diferença é que vamos separar o JavaScript do Html com a criação de um novo arquivo, como por exemplo o `script.js`.

### - Criar o arquivo HTML

Para começar a exibir a data em HTML, primeiro vamos fazer um novo arquivo HTML, como por exemplo "index.html". Logo após criar o arquivo, colocaremos as tags básicas do arquivo HTML, <html> <head> <title> <body>, vamos monta-lá da seguinte forma : 


`<!DOCTYPE html>`

`<html>`

`<head>`

`<meta charset="UTF-8">`

`<meta http-equiv="X-UA-Compatible" content="IE=edge">`

`<meta name="viewport" content="width=device-width, initial-scale=1.0">`

`<title></title>`

`</head>`

`<body>`

`</body>`

`</html>`
 
sendo o "/" o caractér que fecha a tag, também pode se usar o comando html5 para agilizar o processo.

### - Colocar os dois botões no HTML, um para mudar a imagem e outro para voltar a imagem original

Utilizaremos a tag `<button>` para criar o botão e em sequência colocaremos a função "onclick"(ao clicar) no botão, e dentro do onclick, colocaremos o nome da função juntamente com seus parênteses. 

`<body>`

`<button type="button" onclick="on()">Texto que irá no botão</button>`

`<button type="button" onclick="off()">Texto que irá no botão</button>`

`</body>`

Também adicionaremos uma imagem para que fique ativada caso ainda nenhum botão seja clicado.

`<body>`

`<button type="button" onclick="on()">Texto que irá no botão</button>` 

`<img id="myImage" src="Lampada_off.gif" style="width:100px">`

`<button type="button" onclick="off()">Texto que irá no botão</button>`

`</body>`

### - Criar o arquivo JavaScript e linkar ao HTML

Para realizar a linkagem do JavaScript no HTML, podemos fazer do seguinte método


`<body>`

`<script src="script.js"></script>`

`</body>`

### - Criar as funções  JavaScript

Para podermos recriar o código dentro do JavaScript, precisaremos criar uma função vazia na que deve ter seu conteúdo explícito dentre as chaves da função.

function on(){

}

function off(){

}

### - Criar uma função que a imagem muda ao clicar no botão desejado

Criadas as funções on() e off(), agora colocaremos o código que queremos que seja executado dentro delas, como no exemplo a seguir.

function on(){
    
    document.getElementById('myImage').src='Lampada_on.gif'
}

function off(){

    document.getElementById('myImage').src='Lampada_off.gif'
}

Esta função tem o mesmo efeito que a outra, a principal diferença é a facilidade do código por ser menor e mais prático, além de separá-lo do HTML e tendo um arquivo próprio, tendo mais organização.

### - Linkar a função do JavaScript nos botões criados no HTML

E por fim, faltou para nós só linkarmos a função criada no botão que esta dentro do HTML, algo simples de se fazer, pois pegaremos os nomes das funções, que no caso são `on()` e `off()` e colocaremos dentro do `onclick`, que ficará da seguinte maneira

`<body>`

`<button type="button" onclick="on()">Texto que irá no botão</button>`

`<img id="myImage" src="Lampada_off.gif" style="width:100px">`

`<button type="button" onclick="off()">Texto que irá no botão</button>`

`</body>`

Vale ressaltar que jamais se esqueça dos parênteses na hora que colocar a função dentro do onclick, pois é assim que o programa reconhecerá que aquilo se trata de uma Função JavaScript.