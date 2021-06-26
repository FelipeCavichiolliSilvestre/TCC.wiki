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
                <li><a href=""></a></li>
                <li><a href=""></a></li>
                <li><a href=""></a></li>
                <li><a href=""></a></li>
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



## BAR :ElementoHTML
<br><br><br><br>





# Métodos
## Construtor

<br><br><br><br>