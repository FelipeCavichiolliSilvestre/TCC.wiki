# Concepção
As intâncias de Cell serão as células do autônomo celular. A classe foi projetada para ser utilizada em um array bidimensional.<br>
As principais funcionalidades da classe Cell são:
* Guardar um estado binário
* Alterar o estado binário com o passar das gerações
* Se desenhar no &lt;canvas&gt;<br>
<br><br><br><br>





# Diagrama da classe Cell

<p align="center"><img  width="50%" src="CellUML.svg"></p>
<br><br><br><br>






# Atributos
## x :int

Esta variável armazena a posição X da célula no canvas. Seu valor é definido por passagem de argumento através do construtor.<br>
Nota: (0,0) é a coordenada refernete ao topo esquerdo do canvas.<br>
<br><br>



## y :int

Esta variável armazena a posição Y da célula no canvas. Seu valor é definido por passagem de argumento através do construtor.<br>
Nota: (0,0) é a coordenada refernete ao topo esquerdo do canvas.<br>
<br><br>


	
## width :int

Define o tamanho de cada célula em pixels. Seu valor é definido por passagem de argumento através do construtor.<br>
<br><br>



## alive :bool

Define o estado atual da célula.<br>
<br><br>



## nextGen :bool

Define qual será o estado da célula na proxima geração. Se faz necessário ter 2 váriaveis diferentes para o estado atual e para o estado futuro da célula pois a cada geração o estado futuro de <b>TODAS</b> as células são definidas <b>SIMULTANEAMENTE</b><br>
<br><br>



## neighbours :Cell[ ]

Um array unidimensional de instâncias Cell, armazena os vizinhos da célula. Em um grid bidimensional quadrado uma célula só pode possuir 3,5 ou 8 vizinhos.<br>
O seu valor é definido a partir do método [setNeighbours](.)<br>
<br><br><br><br>





# Métodos
## Construtor
Argumentos:
* x :int
* y :int
* width :int
Retorno:
* void




<br><br><br><br>