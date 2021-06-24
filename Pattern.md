<details>
    <summary>Classe Pattern</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-pattern">Diagrama de Classe</a>
        <br>
        <details>
            <summary>Atributos</summary>
            <ul>
                <li><a href="#patterndraw-bool--">patternDraw</a></li>
                <li><a href="#titletext-string">titleText</a></li>
                <li><a href="#descriptiontext-string">descriptionText</a></li>
                <li><a href="#plotbtn-button">plotBtn</a></li>
                <li><a href="#patterndiv-div">patternDiv</a></li>
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
                <li><a href="#construtor">Construtor</a></li>
                <li><a href="#creatediv">createDiv</a></li>
                <li><a href="#createleft">createLeft</a></li>
                <li><a href="#createimage">createImage</a></li>
                <li><a href="#patterntourl">patternToURL</a></li>
                <li><a href="#createright">createRight</a></li>
                <li><a href="#createbutton">createButton</a></li>
                <li><a href="#createdescription">createDescription</a></li>
                <li><a href="#createtitle">createTitle</a></li>
                <li><a href="#insertdiv">insertDiv</a></li>
            </ul>
        </details>
    </ul>
</details>
<br><br><br><br>




# Concepção

A classe Pattern representa os padrões pré-definidos que o usuário é capaz de plotar no autônomo celular. <br>
As principais funcionalidades/responsabilidades da classe Pattern são:
* Armazenar o padrão
* Criação do elemento HTML que será inserido na interface gráfica de [PatternControl](patterncontrol)
* Inserção do elemento HTML na interface gráfica de [PatternControl](patterncontrol)

O elemento HTML criado segue esse padrão:
```html
<div class="pattern">
    <div class="pattern-left">
        <img></img>
    </div>

    <div class="pattern-right">
        <h1>Lorem ipsum</h1>
        <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit</p>
        <button>Testar padrão</button>
    </div>
</div>
```

<br><br><br><br>





# Diagrama da classe Pattern

<p align="center"><img width="50%" src="PatternUML.svg"></p>
<br><br><br><br>





# Atributos
## patternDraw :bool[ ][ ]

Um vetor bidimensional de boleanos que representa o padrão de células vivas e mortas. <br>
<br><br>



## titleText :string

O nome do padrão. <br>
<br><br>



## descriptionText :string

A descrição do padrão, contém informações como: comportamento, curiosidades, recorrência etc. <br>
<br><br>



## plotBtn :&lt;button&gt;

Atributo que armazena a tag &lt;button&gt; que será utilizada para plotar o padrão. <br><br>


Nota: Este botão não recebe nenhum _event listener_ dentro da classe Pattern, esta é a resposabilidade da classe [PatternControl](patterncontrol), por essa razão é necessário armazená-lo em um atributo. <br>
<br><br>



## patternDiv :&lt;div&gt;

Elemento que conterá a &lt;div&gt; pronta para ser inserida na interface gráfica de [PatternControl](patterncontrol). <br>
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* pattern :bool[ ][ ]
* title :string
* description :string

Os valores de pattern, title e description são passado aos atributos [patternDraw](#patterndraw-bool--), [patternDiv](#patterndiv-div) e [descriptionText](#descriptiontext-string) respectivamente. <br>
Chama a função [createDiv](#creatediv) e [insertDiv](#insertdiv). <br>
<br><br>



## createDiv
Argumentos:
* void

Retorno:
* void

Cria uma &lt;div&gt; contendo a imagem do padrão, o título, a descrição e o botão para plotar. <br>
A &lt;div&gt; possui duas _crianças_:
* &lt;div&gt; retornada pela função [createLeft](#createleft)
* &lt;div&gt; retornada pela função [createRight](#createright)
<br><br>



## createLeft
Argumentos:
* void

Retorno:
* &lt;div&gt;

Cria e retorna uma &lt;div&gt; contendo a imagem do padrão. <br>
A &lt;div&gt; possui uma _criança_:
* &lt;img&gt; retornada pela função [createImage](#createimage)
<br><br>



## createImage
Argumentos:
* void

Retorno:
* &lt;img&gt;

Cria e retorna uma imagem cujo valor do atributo 'src' é retornado pela função [patternToURL](#patterntourl). <br>
<br><br>



## patternToURL
Argumentos:
* void

Retorno:
* string

Com base no atributo [patternDraw](#patterndraw-bool--) cria uma URL da imagem do padrão. <br>
Isso é realizado desenhando as células vivas definidas em [patternDraw](#patterndraw-bool--) em um &lt;canvas&gt; criado. <br>
Utiliza-se então a função padrão 'toDataURL' para criar a URL. <br>
```javascript
var canva = document.createElement("canvas");
// ..............
return canva.toDataURL()
```
<br><br>



## createRight
Argumentos:
* void

Retorno:
* &lt;div&gt;

Cria e retorna uma &lt;div&gt; contendo a imagem do padrão. <br>
A &lt;div&gt; possui três _crianças_:
* &lt;h1&gt; retornada pela função [createTitle](#createtitle)
* &lt;p&gt; retornada pela função [createDescription](#createdescription)
* &lt;button&gt; retornada pela função [createButton](#createbutton)
<br><br>




## createButton
Argumentos:
* void

Retorno:
* &lt;button&gt;

Cria e retorna um &lt;button&gt; cujo conteúdo é "Testar padrão", também o atribui ao atributo [plotBtn](#plotbtn-button). <br>
<br><br>




## createDescription
Argumentos:
* void

Retorno:
* &lt;p&gt;

Cria e retorna um &lt;p&gt; cujo conteúdo é o valor do atributo [descriptionText](#descriptiontext-string). <br>
<br><br>



## createTitle
Argumentos:
* void

Retorno:
* &lt;h1&gt;

Cria e retorna um &lt;h1&gt; cujo conteúdo é o valor do atributo [titleText](#titletext-string). <br>
<br><br><br><br>


## insertDiv
Argumentos:
* void

Retorno:
* void

Insere o atributo [patternDiv](#patterndiv-div) na interface gráfica de [PatternControl](patterncontrol) <br>
Faz isso ao adicionar o atributo atributo [patternDiv](#patterndiv-div) como _criança_ de [PATTERNS_AREA_DIV]().
```javascript
PATTERNS_AREA_DIV.appendChild(this.patternDiv)
```