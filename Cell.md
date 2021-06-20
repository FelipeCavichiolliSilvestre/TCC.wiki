<details>
    <summary>Classe Cell</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-cell">Diagrama de Classe</a>
        <br>
        <details>
            <summary><a href="#atributos">Atributos</a></summary>
            <ul>
               <li><a href="#x-int">x</a></li>
               <li><a href="#y-int">y</a></li>
               <li><a href="#width-int">width</a></li>
               <li><a href="#alive-bool--false">alive</a></li>
               <li><a href="#nextgen-bool--false">nextGen</a></li>
               <li><a href="#neighbours-cell-">neighbours</a></li>
            </ul>
        </details>
        <details>
            <summary><a href="#métodos">Métodos</a></summary>
            <ul>
               <li><a href="#construtor">Construtor</a></li>
               <li><a href="#drawself">drawself</a></li>
               <li><a href="#setneighbours">setneighbours</a></li>
               <li><a href="#countNeighboursAlive">countNeighboursAlive</a></li>
               <li><a href="#calculateNextGen">calculateNextGen</a></li>
               <li><a href="#update">update	</a></li>
            </ul>
        </details>
    </ul>
</details>

<br><br><br><br>




# Concepção
As intâncias de Cell serão as células do autônomo celular. A classe foi projetada para ser utilizada em um array bidimensional.<br>
As principais funcionalidades/responsabilidades da classe Cell são:
* Guardar um estado binário
* Alterar o estado binário com o passar das gerações
* Se desenhar no &lt;canvas&gt;<br>
<br><br><br><br>





# Diagrama da classe Cell

<p align="center"><img  width="50%" src="CellUML.svg"></p>
<br><br><br><br>





# Atributos
## x :int

Este atributo armazena a posição X da célula no canvas. Seu valor é definido por passagem de argumento através do construtor.<br><br>


Nota: (0,0) é a coordenada refernete ao topo esquerdo do canvas.<br>
<br><br>



## y :int

Este atributo armazena a posição Y da célula no canvas. Seu valor é definido por passagem de argumento através do construtor.<br><br>


Nota: (0,0) é a coordenada refernete ao topo esquerdo do canvas.<br>
<br><br>



## width :int

Define o tamanho de cada célula em pixels. Seu valor é definido por passagem de argumento através do construtor.<br>
<br><br>



## alive :bool = false

Define o estado atual da célula.<br>
<br><br>



## nextGen :bool = false

Define qual será o estado da célula na proxima geração. Se faz necessário ter 2 váriaveis diferentes para o estado atual e para o estado futuro da célula pois a cada geração o estado futuro de <b>TODAS</b> as células são definidas <b>SIMULTANEAMENTE</b><br>
<br><br>



## neighbours :Cell[ ]

Um array unidimensional de instâncias Cell, armazena os vizinhos da célula. Em um grid bidimensional quadrado uma célula só pode possuir 3,5 ou 8 vizinhos.<br>

O seu valor é definido pelo método [setNeighbours](#setneighbours)<br>
<br><br><br><br>





# Métodos
## Construtor
Parâmetros:
* x :int
* y :int
* width :int

Inicia o valor dos atributos [x](#x-int), [y](#y-int) e [width](#width-int) com base nos argumentos passados pelo construtor.<br>
<br><br>



## drawSelf
Parâmetros:
* void

Retorno:
* void

Caso a célula esteja viva a desenhará no &lt;canvas&gt;, há também uma diminuição nas dimensões da célula, de forma que entre duas células vivas exista um espaço vazio.<br><br>


Nota: Em escalas pequenas o espaço vazio é menor que um pixel, acarretando na junção visual das células<br>
<br><br>



## setNeighbours
Parâmetros:
* grid :Cell[ ][ ]

Retorno:
* void

A setNeighbours utilizará os atributos [x](#x-int), [y](#y-int) e [width](#width-int) para determinar em qual posição a célula se encontra no "grid" que foi passado por argumento.<br>
Utilizará então essa informação, juntamnete com o "grid", para popular o atributo 'neighbours' com as suas células vizinhas.<br><br>


Nota: Células nas bordas do "grid" não possuem 8 vizinhos, a implicação disso no autônomo celular é que essas células possuem um número fixo de células mortas.<br>
<br><br>



## countNeighboursAlive
Parâmetros:
* void

Retorno:
* int

Iterará sobre o atributo [neighbours](#neighbours-cell-) e contará quantas células vizinhas estão vivas. Retornará o número de células vivas.<br>
<br><br>



## calculateNextGen
Parâmetros:
* bornRules :bool[9]
* surviveRules :bool[9]

Retorno:
* void

Determina qual será o estado da célula na próxima geração com base nas regras passadas por argumento. <br>

Esse novo estado é então atríbuido ao atributo [nextGen](#nextgen-bool--false)<br>
<br><br>



## update
Parâmetros:
* void

Retorno:
* void

Atualiza o estado da célula ao atribuir o valor do atributo [nextGen](#nextgen-bool--false) ao atributo [alive](#alive-bool--false)<br>



<br><br><br><br>