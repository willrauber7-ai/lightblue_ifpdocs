> I really wanted to promote this before; I think it's fun. / Eu queria muito divulgar isto antes; acho divertido.

## Colorful chat text / Texto colorido no chat

Use `! + number + space` to specify the color of your message, using numbers `0-15`.
<br/>Use `! + número + espaço` para especificar a cor da sua mensagem, utilizando números de `0-15`.

> [!NOTE|style:flat|label:Note / Nota]
> Pay attention to full-width versus half-width exclamation marks; use the ASCII character `!`, not one from the input method.
>
> Atenção à diferença entre pontos de exclamação de largura integral e meia largura; use o caractere ASCII `!`, não o do método de entrada.

### Examples / Exemplos


`!0 I am black / Sou preto`

It appears in-game as / Aparece no jogo como

<font color="#000000">I am black / Sou preto</font>

<br/>

`!1 I am red / Sou vermelho`

It appears in-game as / Aparece no jogo como

<font color="#aa0000">I am red / Sou vermelho</font>

<br/>

`!0 I am black / Sou preto!1 I am red / Sou vermelho!2 What color am I? / Qual é minha cor?`

It appears in-game as / Aparece no jogo como

<font color="#000000">I am black / Sou preto</font><font color="#aa0000">I am red / Sou vermelho</font><font color="#00aa00">What color am I? / Qual é minha cor?</font>

## Special commands / Comandos especiais

`!a ` randomly selects one color applied to all text segments using this command.
<br/>`!a ` seleciona aleatoriamente uma cor aplicada a todos os trechos que usam esse comando.

`!r ` randomly selects a color independently for every text segment using this command.
<br/>`!r ` seleciona uma cor aleatória, independentemente, para cada trecho que usa esse comando.

### Examples / Exemplos

`!a I am random / Sou aleatório!0 I am black / Sou preto!a I share the first random color! / Tenho a mesma cor aleatória do primeiro trecho!`

<div class="random-color" id="text">I am random / Sou aleatório</div><font color="#000000">I am black / Sou preto</font><div class="random-color" id="text2">I share the first random color! / Tenho a mesma cor aleatória do primeiro trecho!</div>

<button onclick="applyRandomColor()">Click to change color / Clique para mudar a cor</button>

`!r I am random / Sou aleatório!0 I am black / Sou preto!r I am another random color! / Sou outra cor aleatória!`

<div class="random-color" id="text3">I am random / Sou aleatório</div><font color="#000000">I am black / Sou preto</font><div class="random-color" id="text4">I am another random color! / Sou outra cor aleatória!</div>

<button onclick="applyRandomColor2()">Click to change color / Clique para mudar a cor</button>
