<details>
    <summary>Classe DragBar</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-dragbar">Diagrama de Classe</a>
        <br>
        <details>
            <summary>Atributos</summary>
            <ul>
                <li><a href="#bar-html-tag">BAR</a></li>
                <li><a href="#div-div">DIV</a></li>
                <li><a href="#xoffset-int">xOffset</a></li>
                <li><a href="#yoffset-int">yOffset</a></li>
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
                <li><a href="#construtor">Construtor</a></li>
                <li><a href="#userstartdrag">userStartDrag</a></li>
                <li><a href="#userisdragging">userIsDragging</a></li>
            </ul>
        </details>
    </ul>
</details>
<br><br><br><br>




# Concepção

A classe DragBar deve ser capaz de fazer com que um elemento _filho_ de uma &lt;div&gt; seja capaz de controlar a posição dessa &lt;div&gt; na tela ao ser arrastada. <br>
Existe 1 restrições:
* A &lt;div&gt; necessita estar posicionada absolutamente em relação à janela
* O elemento _filho_ que controlará a &lt;div&gt; não poderá estar aninhado dentro de um outro elemento com posicionamento relativo.
<br><br><br><br>





# Diagrama da classe DragBar

<p align="center"><img  width="50%" src="DragBarUML.svg"></p>
<br><br><br><br>





# Atributos
## BAR :HTML tag

Atributo que contém o elemento HTML que permitirá controlar a posição da &lt;div&gt; contida em [DIV](#div-div). <br>
<br><br>



## DIV :&lt;div&gt;

Atributo que contém a &lt;div&gt; que terá a posição controlada. <br>
<br><br>



## xOffset :int

Armazena a distância (no eixo X) entre o clique que iniciou o _drag_ e o topo esquerdo da [DIV](#div-div). <br>
Utilizado para calcular com precisão como a [DIV](#div-div) deve se movimentar. <br>
<br><br>



## yOffset :int

Armazena a distância (no eixo Y) entre o clique que iniciou o _drag_ e o topo esquerdo da [DIV](#div-div). <br>
Utilizado para calcular com precisão como a [DIV](#div-div) deve se movimentar. <br>
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* bar :HTML tag
* div :&lt;div&gt;

Retorno:
* void

Inicia os atributos [BAR](#bar-html-tag) e [DIV](#div-div) com os valores passados pelos argumentos "bar" e "div" respectivamente. <br>
Define o atributo "draggable" de [BAR](#bar-html-tag) para verdadeiro. <br>
```javascript
this.BAR.draggable = true
```
Adiciona 6 _event listeners_:
* Quando o usuário começar a arrastar [BAR](#bar-html-tag) chama a função [userStartDrag](#userstartdrag)
* Enquanto o usuário estiver arrastando [BAR](#bar-html-tag) chama a função [userIsDragging](#userisdragging)

```javascript
this.BAR.addEventListener("dragstart", this.userStartDrag.bind(this))
this.BAR.addEventListener("drag", this.userIsDragging.bind(this))
```
<br><br>



## userStartDrag
Parâmetros:
* void

Retorno:
* void

Captura a distância entre o clique que iniciou o _drag_ e o topo esquerdo da [DIV](#div-div). <br>
Armazena então a diferença do eixo X no atributo [xOffset](xoffset-int) e a diferença do eixo Y no atributo [yOffset](yoffset-int) <br>
<br><br>



## userIsDragging
Parâmetros:
* void

Retorno:
* void

Atualiza os atributos "top" e "left" de [DIV](#div-div) com base na posição atual do _drag_. <br>
<br><br><br><br>