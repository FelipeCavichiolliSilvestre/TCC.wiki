<details>
    <summary>Classe GenerationControl</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-generationcontrol">Diagrama de Classe</a>
        <br>
        <details>
            <summary>Atributos</summary>
            <ul>
                <li><a href="#boardobj-board">boardObj</a></li>
                <li><a href="#interval-int">interval</a></li>
                <li><a href="#simulationspeed-int--500">simulationSpeed</a></li>
                <li><a href="#ishided-bool--false">isHided</a></li>
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
                <li><a href="#construtor">Construtor</a></li>
                <li><a href="#userclickedplay">userClickedPlay</a></li>
                <li><a href="#userclickedpause">userClickedPause</a></li>
                <li><a href="#userclickedstep">userClickedStep</a></li>
                <li><a href="#userclickedreset">userClickedReset</a></li>
                <li><a href="#userchangedsimulationspeed">userChangedSimulationSpeed</a></li>
                <li><a href="#userclickedhide">userClickedHide</a></li>
            </ul>
        </details>
    </ul>
</details>
<br><br><br><br>




# Concepção

A classe GenerationControl deve ser capaz de realizar 5 funções:
* Avançar apenas uma geração
* Iniciar a simulação
* Pausar a simulação
* Modificar a velocidade da simulação
* Resetar o tabuleiro
* Minimizar a interface gráfica

Todas essas funcionalidades se conectam com a interface do usuário por meio de _event listeners_. <br>
<br><br><br><br>





# Diagrama da classe GenerationControl

<p align="center"><img  width="50%" src="GenerationControlUML.svg"></p>
<br><br><br><br>





# Atributos
## boardObj :Board

Este atributo armazena o objeto [Board](board) que efetivamente será controlado pela classe GenerationControl. <br>
<br><br>



## interval :int

Este atributo é o que receberá o ID do intervalo retornado pela função Javascript:
```javascript
window.setInterval()

```
<br><br>



## simulationSpeed :int = 500

Atributo que define qual a velocidade com que as gerações se passam quando a simulação está ativa. Seu valor é dado em milisegundos. <br>
<br><br>



## isHided :bool = false

Atributo que representa se a interface gráfica de GenerationControl está ou não vísivel.<br>
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* boardObject :Board

O objeto Board passado por argumento é atribuido ao atributo [boardObj](#boardobj-board). <br>
Adiciona 6 _event listeners_:
* Quando o usuário clicar em [PLAY_BTN]() chama a função [userClickedPlay](#userClickedPlay)
* Quando o usuário clicar em [PAUSE_BTN]() chama a função [userClickedPause](#userClickedPause)
* Quando o usuário clicar em [STEP_BTN]() chama a função [userClickedStep](#userClickedStep)
* Quando o usuário clicar em [RESET_BTN]() chama a função [userClickedReset](#userClickedReset)
* Quando o usuário clicar em [GEN_HIDE_BTN]() chama a função [userClickedHide](#userClickedHide)
* Quando o usuário modificar o valor de [SPEED_SLIDE]() chama a função [userChangedSimulationSpeed](#userChangedSimulationSpeed)
```javascript
PLAY_BTN.addEventListener("click", this.userClickedPlay.bind(this), false);
PAUSE_BTN.addEventListener("click", this.userClickedPause.bind(this), false);
STEP_BTN.addEventListener("click", this.userClickedStep.bind(this), false);
RESET_BTN.addEventListener("click", this.userClickedReset.bind(this), false);
GEN_HIDE_BTN.addEventListener("click", this.userClickedHide.bind(this), false);
SPEED_SLIDE.addEventListener("input", this.userChangedSimulationSpeed.bind(this), false);
```
<br><br>



## userClickedPlay
Parâmetros:
* void

Retorno:
* void

Limpa o intervalo contido em [interval](#interval-int) e define um novo intervalo chamando a função [userClickedStep](#userClickedStep) a cada [simulationSpeed](#simulationspeed-int--500) milisegundos. <br>
<br><br>



## userClickedPause
Parâmetros:
* void

Retorno:
* void

Limpa o intervalo contido em [interval](#interval-int). <br>
<br><br>



## userClickedStep
Parâmetros: 
* void

Retorno:
* void

Chama a função [Board.stepForward](board#stepForward) do objeto Board [boardObj](#boardObj-board). <br>
<br><br>



## userClickedReset
Parâmetros: 
* void

Retorno:
* void

Chama a função [Board.createGrid](board#createGrid) do objeto Board [boardObj](#boardObj-board). <br>
<br><br>



## userChangedSimulationSpeed
Parâmetros: 
* void

Retorno:
* void

Coleta o valor de [SPEED_SLIDE]() e o armazena em [simulationSpeed](#simulationspeed-int--500).<br> 
Chama a função [userClickedPlay](#userClickedPlay). <br>
<br><br>



## userClickedHide
Parâmetro:
* void

Retorno:
* void

Alterna a visibilidade de [GENERATION_DRAWER]() entre "flex" e "none". <br>
Alterna o conteúdo de [GEN_HIDE_BTN]() entre "<<" e ">>". <br>
<br><br><br><br>