

## Dados dos planetas

Os dados dos planetas são constantes. Inicialmente queriamos modelar os planetas como objetos Enum's com 3 atributos contantes. 
<br>Descobrimos como congelar variáveis e torná-las imutáveis. Acabei modelando usando classe mesmo, com três `Business Logic Concept Object's - BO's` -. `Astro` / `Calculo` / `BaseReferencia`. Preciso abrir um patch :- fazer um fork-repo para Enun's lib in JavaScript JS e lincar AQUI. 
<br>
Escolhemos usar objetos de dominio ao invés de enum. 


<hr style="width:62.5%">

### Enum in JavaScript

_JavaScript_ possui recursos incríveis como `closure` e podermos passar função como argumento, 
mas senti falta de outros, como um suporte nativo a Enum, como tem minha linguagem mãe Java. 
<br>
Em Java os enums são um tipo de singleto, podendo ter até métodos de instância. Só pode haver um objeto do tipo definido na classe na RAM. 
<br>E são objetos imutáveis, em referência de memória e a seus atributos(properties) constantes em cascata nas dependências.

Despois de ler muito, desci um nível mais proximo da máquina.. ligeiramente. A classe `Object` é a classe base do Java e do JavaScript para definição de classe, no caso, chegamos num nível onde ajustamos o default da instanciação da classe `Object`. 

`Object.defineProperty` é um método de classe que atua sobre o umbigo do objeto passado como parâmetro - no código abaixo, a referência `this`. 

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

...ººº...

```

```js

  /**
   *   Recebe uma coleção de objetos, os transformam em objetos imutáveis e armazena em um
   * vetor também imutável.
   */

```

#### JS permite esse ajuste para três características:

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
 Classe base-mãe Enum que deverá ser extendida a fim de que os objetos da classe filha sejam
 constantes imutáveis. Está classe, pretendida a ser uma classe abstrata, possui
 o método de classe (static) #initEnum por onde um vetor de objetos deverá ser
 passado com todos eles de uma vez.
 Depois de pronto, teremos uma vetor imutável de objetos imutáveis.
 A ideia é torná-los como se fossem atributos membros de classe e não de objetos.



### Design Pattern Observer
 
```js
```
```js
```





