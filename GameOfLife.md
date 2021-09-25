<details>
    <summary>Classe GameOfLife</summary>
    <ul>
        <a href="#concepção">Concepção</a>
        <br>
        <a href="#diagrama-da-classe-gameoflife">Diagrama de Classe</a>
        <br>
        <details>
            <summary>Atributos</summary>
            <ul>
                <li><a href="#rulescontrol-rulescontrol">rulesControl</a></li>
                <li><a href="#generationcontrol-generationcontrol">generationControl</a></li>
                <li><a href="#patterncontrol-patterncontrol">patternControl</a></li>
            </ul>
        </details>
        <details>
            <summary>Métodos</summary>
            <ul>
                <li><a href="#construtor">Construtor</a></li>
            </ul>
        </details>
    </ul>
</details>
<br><br><br><br>




# Concepção

A classe GameOfLife possui a função de garantir que as classes [RulesControl](rulescontrol), [GenerationControl](generationcontrol) e [PatternControl](patterncontrol) controlem o mesmo objeto [Board](board). <br>
Também deve possui a função de adicionar os padrões em [PatternControl](patterncontrol). <br>
<br><br><br><br>





# Diagrama da classe GameOfLife

<p align="center"><img  width="50%" src="GameOfLifeUML.svg"></p>
<br><br><br><br>





# Atributos
## rulesControl :[RulesControl](rulescontrol)

Objeto que controlará as regras do jogo.<br>
<br><br>



## generationControl :[GenerationControl](generationcontrol)

Objeto que controlará as gerações do jogo.<br>
<br><br>



## patternControl :[PatternControl](patterncontrol)

Objeto que plotará os padrões no grid.<br>
<br><br><br><br>





# Métodos
## Construtor

Cria um objeto [Board](board), este objeto é então passado como argumento na construção dos objetos [rulesControl](#rulescontrol-rulescontrol), [generationControl](generationcontrol-generationcontro) e [patternControl](#patterncontrol-patterncontrol). <br>

```javascript
let boardObject = new Board();

this.rulesControl = new RulesControl(boardObject);
this.generationControl = new GenerationControl(boardObject);
this.patternControl = new PatternControl(boardObject);
```

Em um _for loop_ adiciona os padrões no objeto [patternControl](#patterncontrol-patterncontrol). <br>
```javascript
for (var i = 0; i < patternList.length; i++) {
    var p = patternList[i];
    this.patternControl.insertPattern(p[0], p[1], p[2]);
}
```
<br><br><br><br>


