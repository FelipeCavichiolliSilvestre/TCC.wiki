<details>
    <summary>Classe PatternControl</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-patterncontrol">Diagrama de Classe</a>
        <br>
        <details>
            <summary>Atributos</summary>
            <ul>
                <li><a href="#boardobj-board">boardObj</a></li>
                <li><a href="#patternlist-pattern-">patternList</a></li>
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
            <li><a href="#deployPattern">deployPattern</a></li>
            <li><a href="#insertPattern">insertPattern</a></li>
            <li><a href="#userClickedHide">userClickedHide</a></li>
            <li><a href="#userClickedShow">userClickedShow</a></li>
            </ul>
        </details>
    </ul>
</details>
<br><br><br><br>




# Concepção

A classe PatternControl é responsavél por fazer a listagem, exibição e plotagem dos padrões.
Suas principais funcionalidades são:
* Criação dos objetos [Pattern](pattern)
* Armazenamento dos objetos [Pattern](pattern)
* Plotagem dos objetos [Pattern](pattern) no grid.
* Listagem dos padrões em uma interface gráfica
* Exibir e minimizar a interface gráfica
<br><br><br><br>





# Diagrama da classe PatternControl

<p align="center"><img  width="50%" src="PatternControlUML.svg"></p>
<br><br><br><br>





# Atributos
## boardObj :Board

Este atributo armazena o objeto [Board](board) que sofrerá a plotagem dos padrões. <br>
<br><br>


## patternList :[Pattern](pattern)[ ]

Este atributo armazenará todos os objetos [Pattern](pattern).
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* boardObject :Board

O objeto Board passado por argumento é atribuido ao atributo [boardObj](#boardobj-board). <br>

Adiciona 2 _event listeners_:
* Quando o usuário clicar em [SHOW_PATTERNS_MENU]() chama a função [userClickedShow](#userClickedShow)
* Quando o usuário clicar em [COVER]() chama a função [userClickedHide](#userClickedHide)
```javascript
SHOW_PATTERNS_MENU.addEventListener("click", this.userClickedShow);
COVER.addEventListener("click", this.userClickedHide);
```
<br><br>



## deployPattern
Argumentos:
* patternDraw :bool[ ][ ]

Retorno:
* void

Com base no padrão fornecido por argumento, plotará o mesmo centralizado no grid, caso o grid seja menor que o padrão, o padrão não será plotado. <br>
<br><br>



## insertPattern
Argumentos:
* patternDraw :bool[ ][ ]
* title :string
* desc :string

Retorno:
* void

Cria um objeto [Pattern](pattern) com base nos argumentos passados. <br>
Adiciona um _event listerner_ ao atributo [btn](pattern#btn-button) desse novo objeto, o _event listerner_ chama a função [deployPattern](#deployPattern) passando como pârametro patternDraw. <br>
<br><br>



## userClickedHide
Parâmetro:
* void

Retorno:
* void

Modifica a visibilidade de [PATTERN_MENU]() para "none". <br>
Remove a CSS class "active" de [COVER](). <br>
<br><br>



## userClickedShow
Parâmetro:
* void

Retorno:
* void

Modifica a visibilidade de [PATTERN_MENU]() para "flex". <br>
Adiciona a CSS class "active" a [COVER](). <br>
<br><br><br><br>
