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
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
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
<!-- Os argumentos passados no construtor de DragBar são [RULES_DRAG_BAR]() e [RULES_MENU](). <br> -->
<br><br>



## isHided :bool = false

Atributo que representa se a interface gráfica de RulesControl está ou não vísivel.<br>
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* boardObject :Board

O objeto Board passado por argumento é atribuido ao atributo [boardObj](#boardobj-board). <br>
Adiciona 19 _event listeners_:
* Quando o usuário modificar uma das 9 checkboxs contidas em [BORN_CHECKBOX]() chama a função [userChangedBornRules](#userChangedBornRules)
* 
*
<br><br><br><br>


