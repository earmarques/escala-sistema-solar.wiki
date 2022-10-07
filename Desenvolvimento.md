## Modelagem

### Dados dos planetas

Ao estudar JavaScript adorei descobrir recursos como closure e poder passar função como argumento, 
mas senti falta de outros, como suporte nativo a Enum, como tem minha linguagem mãe Java. Em Java
os enums são um tipo de singleto, podendo ter até métodos
 
```js
/**
 *   Classe base-mãe Enum que deverá ser extendida a fim de que os objetos da classe filha sejam
 * constantes imutáveis. Está classe, pretendida a ser uma classe abstrata, possui
 * o método de classe (static) #initEnum por onde um vetor de objetos deverá ser
 * passado com todos eles de uma vez.
 *
 *  Depois de pronto, teremos uma vetor imutável de objetos imutáveis.
 *  A ideia é torná-los como se fossem atributos membros de classe e não de objetos.
 *
 */
class Enum {

  /**
   * Recebe uma coleção de objetos, os transformam em objetos imutáveis e armazena em um
   * vetor também imutável.
   */
  static initEnum(objetos) {
    /**
     *   Primeiramente dexamos a nossa coleção de objetos fixa, ninguém entra, ninguém sai.
     * Fazemos isso definindo a propriedade 'valoresEnum' como um vetor imutável.
     *
     *   Devemos passar todos os objetos ao vetor(coleção) de uma só vez, porque depois de criado,
     * não será permitdo adicionar novos ou remover existentes (writable:false no []),
     * muito menos tentar alterar o atributo 'writable' da propriedade '[] - vetor', porque
     * estamos fazendo o atributo de propriedade 'configurable' igual a false.
     */
    Object.defineProperty(this, 'valoresEnum', {
      value: [],
      configurable: false,
      writable: false,
      enumerable: true,
    });
    this.extrairValoresDosObjetos(objetos);

    Object.freeze(this.valoresEnum);
  }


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

}
```
 





