## MVC in Observer Design Pattern

 Nós temos três objetos de domínio ou de negócio: `Astro`, `Calculo` e `BaseReferencia`.


### POJO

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

### Design Pattern Observer

  _Observer_ é um padrão muito elegante. Faz um acoplamento fraco entre objetos. Exemplo: Fazer um cadastro em algum **canal**, site, e receber notificações. O objeto **pessoa** que fez o cadastro está acoplado ao objeto canal, e canal notifica pessoa sobre atualizações.

  Observer precisa de duas interfaces, a primeira representa o objeto que estamos observando, sobre cujas alterações queremos ser notificados - _Subject/Observable_. A segunda interface é o observador - _Observer_, aquele que está interessado em saber sobre sobre _Subject/Observable_.


