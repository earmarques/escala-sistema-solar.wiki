
# BO's

 Nós temos três objetos de domínio ou de negócio: `Astro`, `Calculo` e `BaseReferencia`.

<hr>

## POJO

```js
class Astro {
  constructor(nome = "Astro", diametro = 0, distancia = 0) {
    this.nome = nome;
    this.diametro = diametro;
    this.distancia = distancia;
  }
...ººº...
```

```js
class Calculo {
  constructor(tipo) {
    this.tipo = tipo;
  }
...ººº...
```

```js
class BaseReferencia {
  constructor(descricao, id) {
    this.descricao = descricao;
    this.id = id;
  }
...ººº...

```

<hr>

## Design Pattern Observer

  _Observer_ é um padrão muito elegante. Faz um acoplamento fraco entre objetos. Exemplo: Fazer um cadastro em algum **canal**, site, e receber notificações. O objeto **pessoa** que fez o cadastro está acoplado ao objeto canal, e canal notifica pessoa sobre atualizações.

  _Observer_ precisa de duas interfaces, a primeira representa o objeto que estamos observando, sobre cujas alterações queremos ser notificados - _Subject/Observable_. A segunda interface é o observador - _Observer_, aquele que está interessado em saber sobre _Subject/Observable_.

```js


// |=> Interfaces

// Subject/Observable Interface

class Observavel {
  constructor() {
    this.observadores = [];
  }

  adicionar(observador) {
    if (observador instanceof Observador) {
      this.observadores.push(observador);
    }
  }

  notificarTodosObservadores() {
    this.observadores.forEach(function (obs) {
      obs.update();
    });
  }
}

// Observer Interface

class Observador {
  constructor() {
    this.observaveis = [];
  }
  adicionar(observavel) {
    if (observavel instanceof Observavel) {
      observavel.adicionar(this);                   //.1
      this.observaveis.push(observavel);            //.2 
    }
  }
  update() {}                                       //.3
}

```
Note que `Observavel` possui um vetor (`[]`), uma coleção de observadores interessados, são os seguidores da celebridade. _Observavel_ concede permissão a observadores se cadastrarem em sua lista com o método `#adicionar(observador)`. Em contrapartida, o assinante `Observador` possui uma referencia ao objeto _Observable_ que está interessado. 
<br>
`#notificarTodosObservadores()` corre a coleção de observadores e invoca o método `#update()` dentro de _Observador_ para informar que houve alterações e este corrija seu estado.

O _Observador_ pode estar interessado em mais de um assunto (_subject_), portanto, os objetos de interesse estão numa coleção - `observaveis = []`. Quando adicionar algum objeto de interresse, ele se cadastra pedindo ao _Observavel_ para lhe cadastrar(#.1).
Na linha indicada #.2 insere o elemento ina pilha(stack). Mais tarde, na linha #.3 o objeto observado chamará o método `#update()` pra dizer que mudou de estado.


<hr>

## Concret Class Observable

Agora vamos as classes concretas de _Observavel_. A lousa da regra de 3 é o painel que preciso atualizar. Seu conteúdo é dependente de 3 objetos e um atributo interno: planeta selecionado(`AstroObservado`), o calculo desejado - se diâmetro  ou distância(`CalculoObservado`), e qual fator de conversão eu vou utilizar na regra de 3 (`BaseReferenciaObservada`).  
 
São todas classes filhas de _Observavel_ (`extends`). Muito parecidas, vamos expor apenas do _subject_ Astro.

```js

class CalculoObservado extends Observavel {          ...ººº...
class BaseReferenciaObservada extends Observavel {   ...ººº...

class AstroObservado extends Observavel {
  constructor() {
    super();
    this.astro = null;
  }
  get() {
    return this.astro;
  }
  set(astro) {
    this.astro = astro;
    super.notificarTodosObservadores();
  }
  getClass() {
    return AstroObservado.name;
  }
}

```

Notar seu `#set()`, toda vez que é alterado ele invoca o método herdado da classe mãe (`super`) para fazer o broadcast 
`super.notificarTodosObservadores();`.


<hr>

## Concret Class Observer

```js
class LousaRegra3 extends Observador {
  constructor() {
    super();
    this.planet = null;
    this.calc = null;
    this.bas = null;
    this.fator = 1;
```


  `LousaRegra3` - representa cada campo que deve ser atualizado na lousa
em que fica montada o cálculo de proporções da regra de três.

  Esta classe guarda uma cópia das variáveis de aplicação que guardam os estados
da máquina: {planeta, calculo, base-referencia}.
Suas referências estão sempre atualizada por estar monitorando cada alteração
na variáveis de negócio. 

Sua única porta de alteração no valor informa ao observador,
pela referência interna de acoplamento, invocando <code>Observador#update()</code>,
que fara em si um 'set' usando um 'get' nos valores recém atualizados. 

```js
/**
   *  Observer Pattern - Observer#update()
   *
   * 1. Atualiza todas as referências privadas Business Object's.,
   * 2. Apagar a lousa e variáveis de retorno de métodos chamados repetidas vezes.,
   * 3. Refaz o mapeamento dos campos com os valores dos BO's atualizados.,
   * 4. Escreve as contas novamente.
   *
   */
  update() {
    for (let i = 0; i < this.observaveis.length; i++) {   // 1.
                                           
      let obs = this.observaveis[i];       
                                           
      switch (obs.getClass()) {            
        case 'AstroObservado':             
          this.planeta = obs.get();        
          break;                                    
        case 'CalculoObservado':           
          this.calculo = obs.get();        
          break;                           
        case 'BaseReferenciaObservada':    
          this.base = obs.get();           
          break;                           
      }                                    
    }                                      
    this.apagarLousa();                   // 2.
    this.carregarMapaCampos()            // 3.
    this.canetaoEscreva();              // 4.
  }

...ººº...


```
É isso, qualquer objeto observado que mude de estado, o observado notifica o observador(update) LousaRegra3 que se repinta.

Possui um objeto `canetao` que escreve toda a regra de três na lousa nos eventos set's de atualizações dos objetos do domínio _Observavel_ que este observador monitora (ler código). 
<br>
Apaga tudo e reescreve a lousa.


<br>

[:arrow_up: Ir ao topo](https://github.com/earmarques/escala-sistema-solar/wiki/MODEL:-Business-Object#bos)
 

