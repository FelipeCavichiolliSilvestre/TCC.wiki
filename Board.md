<details>
    <summary>Classe Board</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-board">Diagrama de Classe</a>
        <br>
        <details>
            <summary>Atributos</summary>
            <ul>
                <li><a href="#grid-cell--">grid</a></li>
                <li><a href="#cellwidth-int--15">cellWidth</a></li>
                <li><a href="#winwidth-int--0">winWidth</a></li>
                <li><a href="#winheight-int--0">winHeight</a></li>
                <li><a href="#bornrules-bool9--0-0-0-1-0-0-0-0-0">bornRules</a></li>
                <li><a href="#surviverules-bool9--0-0-1-1-0-0-0-0-0">surviveRules</a></li>
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
                <li><a href="#construtor">Construtor</a></li>
                <li><a href="#drawgrid">drawGrid</a></li>
                <li><a href="#creategrid">createGrid</a></li>
                <li><a href="#stepforward">stepForward</a></li>
                <li><a href="#userClickedCanvas">userClickedCanvas</a></li>
                <li><a href="#userResizedWindow">userResizedWindow</a></li>
                <li><a href="#updateBornRules">updateBornRules</a></li>
                <li><a href="#updateSurviveRules">updateSurviveRules</a></li>
                <li><a href="#setCellState">setCellState</a></li>
            </ul>
        </details>
    </ul>
</details>
<br><br><br><br>


 


# Concepção

A classe Board representa o tabuleiro como um todo, ele é responsável não só pelo armazenamento das várias células.
As principais funcionalidades/responsabilidades da classe Board são:
* Criar um vetor bidimensional de Cell baseado no tamanho da tela do usúario
* Guardar quais regras estão sendo usadas atualmente
* Ser capaz de modificar essas regras
* Desenhar as células do vetor
* Ser capaz de avançar uma geração
* Ser capaz de alterar o estado de uma célula
* Ser capaz de registrar o clique do mouse e desenhar nessa célula

<br><br><br><br>





# Diagrama da classe Board

<p align="center"><img  width="50%" src="BoardUML.svg"></p>
<br><br><br><br>





# Atributos
## grid :Cell[ ][ ]

Este atributo armazena todas as células do grid. Ele é criado pela função [createGrid](#creategrid). <br>
<br><br>



## cellWidth :int = 15

Define qual o tamanho de cada célula. É utilizado para criar o grid e as Cell. <br>
<br><br>



## winWidth :int = 0

A largura atual da janela do usuário. É utilizado para criar o grid. <br><br>

Nota: Seu valor é coletado usando o atributo 'innerWidth' do objeto 'window':
```javascript
window.innerWidth
```
<br><br>



## winHeight :int = 0

A altura atual da janela do usuário. É utilizado para criar o grid. <br><br>

Nota: Seu valor é coletado usando o atributo 'innerHeight' do objeto 'window':
```javascript
window.innerHeight
```
<br><br>




## bornRules :bool[9] = [0, 0, 0, 1, 0, 0, 0, 0, 0]

Define as condições para que um nascimento ocorra. <br>

O index 'i' nos diz se um nascimento ocorrerá ou não se determinada célula morta tiver 'i' vizinhos vivos. <br>
<br><br>



## surviveRules :bool[9] = [0, 0, 1, 1, 0, 0, 0, 0, 0]

Define as condições para que uma célula sobreviva ocorra. <br>

O index 'i' nos diz se determinada célula viva sobreviverá ou não caso tiver 'i' vizinhos vivos. <br>
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* void

Chama os métodos [userResizedWindow](#userResizedWindow) e [createGrid](#creategrid) como forma de setup inicial. <br>
Adiciona dois _event listerners_:
* Quando o [CANVAS]() for clicado chama a função [userClickedCanvas](#userClickedCanvas)
* Quando a janela for redimensionada chama a função [userResizedWindow](#userResizedWindow)
```javascript
CANVAS.addEventListener("click", this.userClickedCanvas.bind(this), false)
window.addEventListener("resize", this.userResizedWindow.bind(this), false)
```
<br><br>



## drawGrid
Parâmetros:
* void

Retorno:
* void

Desenha cada célula presente no atributo [grid](#grid-cell--) no &lt;canvas&gt;<br>
Faz isso ao chamar a função [Cell.drawSelf](cell#drawself) de cada célula presente no atributo [grid](#grid-cell--)
<br><br>



## createGrid
Parâmetros:
* void

Retorno:
* void

Com base no tamanho da célula e da janela, cria um vetor bidimensional de objetos Cell. <br>
Atribui esse vetor ao atributo [grid](#grid-cell--) e chama a função [drawGrid](#drawGrid). <br>
<br><br>



## stepForward
Parâmetros:
* void

Retorno:
* void

Avança uma geração do autônomo celular. <br>
Faz isso ao chamar a função [calculateNextGen](cell#calculateNextGen) e [Cell.update](cell#update) de cada célula presente no [grid](#grid-cell--). <br>
Ao final, chama a função [drawGrid](#drawGrid). <br>
<br><br>



##  userClickedCanvas
Parâmetros:
* void

Retorno:
* void

Captura a posição que o clique ocorreu no &lt;canvas&gt; e inverte o estado da célula naquela posição.<br>
<br><br>




## userResizedWindow
Parâmetros:
* void

Retorno:
* void

Captura a largura e a altura da janela do usuário e os insere nos atributos [winWidth](#winwidth-int--0) e [winHeight](#winheight-int--0) respectivamente. <br>
Também atualiza a altura e a largura do [CANVAS]() para então chamar a função [createGrid](#creategrid)<br>
<br><br>



## updateBornRules
Parâmetros:
* newRules :bool[9]

Atualiza o atributo [bornRules](#bornrules-bool9--0-0-0-1-0-0-0-0-0) com o valor passado por argumento<br>
<br><br>



## updateSurviveRules
Parâmetros:
* newRules :bool[9]

Atualiza o atributo [surviveRules](#surviverules-bool9--0-0-1-1-0-0-0-0-0) com o valor passado por argumento<br>
<br><br>



## setCellState
Parâmetros:
* i :int
* j :int
* state :bool

Define o estado da célula na posição "i", "j" do atributo [grid](#grid-cell--) para o valor boleano contido em "state". <br>
<br><br><br><br>


