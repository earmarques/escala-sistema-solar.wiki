# Modelagem dos dados da tabela

  Os atributos nome, diametro e distância são constantes, então devemos encapsular em uma classe singleto de tipo enum, só há um planeta com propriedades constantes. Mas não há build-in's para enum em Javascript. Foi preciso configurar uma classe para que tivesse a imutabilidade(Enum in JavaScript) e como foi aplicado.

<hr style="width:62.5%">

## Enum in JavaScript

  _JavaScript_ possui recursos incríveis como `closure` e a possibilidade de passar função como argumento, 
mas senti falta de outros, como um suporte nativo a Enum, como tem minha linguagem mãe Java. 
<br>
  Em Java os enums são um tipo de singleto, podendo ter até métodos de instância. Só pode haver um objeto do tipo definido na classe na RAM. 
<br>E são objetos imutáveis, em referência de memória e a seus atributos(properties) constantes em cascata nas dependências.

  A classe `Object` é a classe base do Java e do JavaScript para definição de classe, no caso, chegamos num nível onde ajustamos o default da instanciação da classe `Object`. `Object.defineProperty` é um método de classe que atua sobre o umbigo do objeto passado como parâmetro - no código abaixo, a referência `this`. `initEnum` bloqueia os elementos da coleção de objetos e ao `#extrairValoresDosObjetos()`, cada propriedade de cada objeto é também bloqueada no método `#adicionarValorEnum()`. 

  

```js

class Enum {
  static initEnum(objetos) {
    Object.defineProperty(this, 'valoresEnum', {
      value: [],
      configurable: false,
      writable: false,
      enumerable: true,
    });
    this.extrairValoresDosObjetos(objetos);

    Object.freeze(this.valoresEnum);
  }

ººº

```

Por fim congelamos a própria coleção com `Object.freeze()`, não permitindo que novos objetos ou propriedades sejam adicionados a coleção, e previne que algum objetos seja removido ou alterado.  

A classe mãe (abstract_inJS?) `Enum` deverá ser extendida a fim de que os objetos da classe filha sejam constantes imutáveis. Está classe, pretendida a ser uma classe abstrata, possui o método de classe (static) `#initEnum()` por onde um vetor de objetos deverá ser passado com todos de uma vez - não é permitido adicionar ou remover objetos depois(imutable).
Depois de pronto, teremos uma vetor imutável de objetos imutáveis. A ideia é torná-los como se fossem atributos membros de classe e não de objetos.

```js

  /**
   *   Recebe uma coleção de objetos, os transformam em objetos imutáveis e armazena em um
   * vetor também imutável.
   */

```

#### JS trava propriedades de objetos ajustando três características(_config properties_):

```js

  /**
   *   Primeiramente dexamos a nossa coleção de objetos fixa, ninguém entra, ninguém sai.
   * Fazemos isso definindo a propriedade 'valoresEnum' como um vetor imutável.
   *
   *   Devemos passar todos os objetos ao vetor(coleção) de uma só vez, porque depois de criado,
   * não será permitdo adicionar novos ou remover existentes (writable:false no []),
   * muito menos tentar alterar o atributo 'writable' da propriedade '[] - vetor', porque
   * estamos fazendo o atributo de propriedade 'configurable' igual a false.
   */

```
```js

ººº

  static extrairValoresDosObjetos(objetos) {
    for (let chave of Object.keys(objetos)) {
      let valor = objetos[chave];
      this.adicionarValorEnum(valor, chave);
    }
  }

  static adicionarValorEnum(valorEnum, nome) {
    Object.defineProperty(this, nome, {
      value: valorEnum,
      configurable: false,
      writable: false,
      enumerable: true,
    });
    this.valoresEnum.push(valorEnum);
  }

```
<hr style="width:62.5%">

## Aplicando enum no código

`Astro`, `Calculo` e `BaseReferencia` são os objetos que vamos trancar no método <kbd>#adicionarValorEnum</kbd>. São eles que entrarão no vetor ('[]') do enum.

```js
class Astro {
  constructor(nome = "Astro", diametro = 0, distancia = 0) {
    this.nome = nome;
    this.diametro = diametro;
    this.distancia = distancia;
  }
ººº

class Calculo {
  constructor(tipo) {
    this.tipo = tipo;
  }
ººº

class BaseReferencia {
  constructor(descricao, id) {
    this.descricao = descricao;
    this.id = id;
  }

```

  Declara e inicializa a coleção interna de Astro, de Calculo e BaseReferencia. `ASTROS`, `CALCULO` `BASE` são os enum com um conjunto fixos (<kbd>Object.freeze</kbd>) de objetos imutáveis (<kbd>Object.defineProperty</kbd>). 

```js
// Inicialização do Controller  -------------------------------------------------------------------------------

function init() {

  // Inicializandos os Enum's

  ASTROS.initEnum({
    SOL:      new Astro('Sol',      1.39e6,    0),
    MERCURIO: new Astro('Mercúrio', 4.879e3,   5.79e7),
    VENUS:    new Astro('Vênus',    1.2104e4,  1.082e8),
    TERRA:    new Astro('Terra',    1.2756e4,  1.496e8),
    LUA:      new Astro('Lua',      3.475e3,   3.84e5),
    MARTE:    new Astro('Marte',    6.792e3,   2.279e8),
    JUPITER:  new Astro('Júpiter',  1.42984e5, 7.786e8),
    SATURNO:  new Astro('Saturno',  1.20536e5, 1.4335e9),
    URANO:    new Astro('Urano',    5.1118e4,  2.8725e9),
    NETUNO:   new Astro('Netuno',   4.9528e4,  4.4951e9),
    PLUTAO:   new Astro('Plutão',   2.39e3,    5.87e9)
  });
  CALCULO.initEnum({
    DIAMETRO:  new Calculo("Diâmetro"),
    DISTANCIA: new Calculo("Distância")
  });
  BASE.initEnum({
    DIAMETRO_SOL: new BaseReferencia('Diâmetro do Sol', 'base__diametro-sol-label'),
    DISTANCIA_TERRA_SOL: {descricao: "Distância da Terra ao Sol", id: "base__distancia-terra-sol-label"}
  });

...ººº...

}

```

#### Consumindo

```js
ASTROS.SOL.getDiametroKm()
ASTROS.TERRA.getDistanciaKm()
BASE.DISTANCIA_TERRA_SOL
CALCULO.DISTANCIA
CALCULO.DIAMETRO

```

<br>

[:arrow_up: Ir ao topo](https://github.com/earmarques/escala-sistema-solar/wiki/MODEL:-Domain-as-Enum#modelagem-dos-dados-da-tabela)
