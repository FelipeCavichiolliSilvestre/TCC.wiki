<details>
    <summary>Classe RulesControl</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-rulescontrol">Diagrama de Classe</a>
        <br>
        <details>
            <summary>Atributos</summary>
            <ul>
                <li><a href="#boardobj-board">boardObj</a></li>
                <li><a href="#dragbar-dragbar">dragBar</a></li>
                <li><a href="#ishided-bool--false">isHided</a></li>
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
                <li><a href="#construtor">Construtor</a></li>
                <li><a href="#userChangedBornRules">userChangedBornRules</a></li>
                <li><a href="#userChangedSurviveRules">userChangedSurviveRules</a></li>
                <li><a href="#userClickedHide">userClickedHide</a></li>
            </ul>
        </details>
    </ul>
</details>
<br><br><br><br>




# Concepção

A classe RulesControl é responsável por modificar as regras do autônomo celular. <br>
Suas principais funcionalidade/responsabilidades são:
* Modificar as regras de sobrevivência
* Modificar as regras de nascimento
* Minimizar a interface gráfica
* Permitir que o usuário ajuste a posição da interface gráfica na tela

Todas essas funcionalidades se conectam com a interface do usuário por meio de _event listeners_. <br>
<br><br><br><br>





# Diagrama da classe RulesControl

<p align="center"><img  width="50%" src="RulesControlUML.svg"></p>
<br><br><br><br>





# Atributos
## boardObj :Board

Este atributo armazena o objeto [Board](board) que terá as regras controladas pela RulesControl <br>
<br><br>



## dragBar :DragBar

Este atributo armazena o objeto [DragBar](dragbar), responsável pela movimentação da interface gráfica pelo usuário. <br>
<br><br>



## isHided :bool = false

Atributo que representa se a interface gráfica de RulesControl está ou não vísivel.<br>
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* boardObject :Board

O objeto Board passado por argumento é atribuido ao atributo [boardObj](#boardobj-board). <br>
Cria o objeto DragBar passando como argumento [RULES_DRAG_BAR]() e [RULES_MENU]().<br>
```javascript
this.dragBar = new DragBar(RULES_DRAG_BAR, RULES_MENU)
```
Adiciona 19 _event listeners_:
* Quando o usuário modificar uma das 9 checkboxs contidas em [BORN_CHECKBOX]() chama a função [userChangedBornRules](#userChangedBornRules)
* Quando o usuário modificar uma das 9 checkboxs contidas em [SURVIVE_CHECKBOX]() chama a função [userChangedSurviveRules](#userChangedSurviveRules)
* Quando o usuário clicar em [RULES_HIDE_BTN]() chama a função [userClickedHide](#userClickedHide)
```javascript
for (var i = 0; i < BORN_CHECKBOX.length; i++) {
    BORN_CHECKBOX[i].addEventListener("input", this.userChangedBornRules.bind(this))
}

for (var i = 0; i < SURVIVE_CHECKBOX.length; i++) {
    SURVIVE_CHECKBOX[i].addEventListener("input", this.userChangedSurviveRules.bind(this))
}

RULES_HIDE_BTN.addEventListener("click", this.userClickedHide.bind(this))
```
<br><br>


## userChangedBornRules
Parâmetros:
* void

Retorno:
* void


Cria um array de boleano baseado nas checkboxs presentes em [BORN_CHECKBOX]() e o passa como argumento da função [Board.updateBornRules]() do objeto Board contido em [boardObj](#boardObj-Board). <br>
<br><br>



## userChangedSurviveRules
Parâmetros:
* void

Retorno:
* void


Cria um array de boleano baseado nas checkboxs presentes em [SURVIVE_CHECKBOX]() e o passa como argumento da função [Board.updateSurviveRules]() do objeto Board contido em [boardObj](#boardObj-Board). <br>
<br><br>



## userClickedHide
Parâmetro:
* void

Retorno:
* void

Alterna a visibilidade de [RULES_DRAWER]() entre "flex" e "none". <br>
Rotaciona [RULES_HIDE_BTN]() 180°. <br>
<br><br><br><br>
