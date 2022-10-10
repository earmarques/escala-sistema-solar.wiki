## CONTROLER: Oriented by Function

O controle foi feito com funções. Funções para registrar eventos, exibir e ocultar painel, algums atributos de estado; funções e variáveis globais.

 ```js
// ============================================
//       >>>      CONTROLLER      <<<
// ============================================

// Variáveis Globais  -------------------------------------------------------------------------------------

//Logic Object's
const astroSelecionado = new AstroObservado();
const calculoSelecionado = new CalculoObservado();
const baseSelecionada = new BaseReferenciaObservada();
const regra3 = new LousaRegra3();    // Observer

//Constantes Enum's
const ASTROS = class extends Enum {};
const CALCULO = class extends Enum {};
const BASE = class extends Enum {};

//DOM Object's
let linhaSelecionada = null;    // planeta
let abaSelecionada = null;      // calculo

...ººº...

// Adicionar os objetos vigiados ao observador
  regra3.adicionar(astroSelecionado);
  regra3.adicionar(calculoSelecionado);
  regra3.adicionar(baseSelecionada);

  adicionarEventos();
  adicionarEscutaLinhaTabela();

```
Depois o que segue é gestão de estado de objetos baseada em eventos. Algumas funções do controller são listadas a seguir.

**Functions of Controller**

* adicionarEscutaLinhaTabela
* processarSelecaoPlaneta(event)
* tratarLinhaSelecionada
* processarSelecaoAbaCalculo(event) 
* destacarLinha
* destacarAba
* ...

E uma classe auxiliar, class `Util`.

[:arrow_up: Ir ao topo](https://github.com/earmarques/escala-sistema-solar/wiki/CONTROLER:-Oriented-by-Function#controler-oriented-by-function)

