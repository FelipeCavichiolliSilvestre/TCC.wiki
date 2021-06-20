<details>
    <summary>Classe Board</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-">Diagrama de Classe</a>
        <br>
        <details>
            <summary><a href="#atributos">Atributos</a></summary>
            <ul>
            </ul>
        </details>
        <details>
            <summary><a href="#métodos">Métodos</a></summary>
            <ul>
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

Este atributo armazena todas as células do grid. Ele é criado pela função createGrid()<br>
<br><br>



## cellWidth :int = 15

Define qual o tamanho de cada célula. É utilizado para criar o grid e as Cell.<br>
<br><br>



## winWidth :int

A largura atual da janela do usuário. É utilizado para criar o grid. <br><br>

Nota: Seu valor inicial é o atributo 'innerWidth' do objeto 'window':
```javascript
window.innerWidth
```
<br><br>



## winHeight :int

A altura atual da janela do usuário. É utilizado para criar o grid. <br><br>

Nota: Seu valor inicial é o atributo 'innerHeight' do objeto 'window':
```javascript
window.innerHeight
```
<br><br>




## bornRules :bool[9] = [0, 0, 0, 1, 0, 0, 0, 0, 0]

Define as condições para que um nascimento ocorra. <br>

O index 'i' nos diz se um nascimento ocorrerá ou não se determinada célula morta tiver 'i' vizinhos vivos.<br>
<br><br>



## surviveRules :bool[9] = [0, 0, 1, 1, 0, 0, 0, 0, 0]

Define as condições para que uma célula sobreviva ocorra. <br>

O index 'i' nos diz se determinada célula viva sobreviverá ou não caso tiver 'i' vizinhos vivos.<br>
<br><br><br><br>





# Métodos
## Construtor

<br><br><br><br>


