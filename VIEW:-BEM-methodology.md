<hr>

## BEM methodology

A VIEW está escrita no arquivo index.html e os css, base.css e componentes.css.

A estruturação de componentes e a estilização foi concebida na metodologia do [BEM](https://en.bem.info/methodology/):

 1. **B** - Block

 2. **E** - Element

 3. **M** - Modifier

Há conjuntos de elementos associados que interagem entre si com a finalidade de realizar tarefas com um fim específico. Menus, abas, grupo de botões, são exemplos de elementos que trabalham em conjunto. A esse conjunto denominamos de BLOCK. Os elementos de um menu, p. ex., disparadores de ações, são elementos do BLOCK menu e os botões são os ELEMENT's.

O conjunto de práticas a seguir é um maneira de evitar a _guerra do css_. A componentização sugerida pelo BEM isola comportamento e viabiliza reaproveitamento de blocos de marcação html.

##### _Recomendações da metodologia BEM_

:izakaya_lantern: Cada block é independente e se ajusta responsivamente por serem todos os seus elementos internos com dimensões relativas ao seu container: block.

:izakaya_lantern: Todo bloco é ligado aos seus elementos por '__' - BLOCK__ELEMENT

:izakaya_lantern: Todo modificador é um alterador do default, ligados por '--' - BLOCK__ELEMENT--MODIFIER.

:izakaya_lantern: Separação de palavras semânticas para variáveis e objetos é por hífen '-' .

##### Exemplo: 
BOCK: .seletor-calculo 
<br>
BLOCK__ELEMENT: .seletor-calculo__moldura, .seletor-calculo__moldura-legenda

```css
/*--------------------------------*\
        SELETOR DE CALCULO
\*--------------------------------*/

.seletor-calculo {
	display: none;
	font-size:1.0rem;
	padding-top:1.7rem;
}
.seletor-calculo__moldura {
	font-size:1.4em;
	display: block;
	border: 2px groove white;
	margin:0;
	padding: 0 0.5rem 0.5rem;
}
.seletor-calculo__moldura-legenda {
	font-size:inherit;
	/* bootstrap põe pra 100% - a linha da moldura não fica perto da legenda */
	width: auto;
}


```

## Bibliotecas

* CSS: [Bootstrap v4.3.1](https://getbootstrap.com/)
  - Só foi usado as classes do layout para deixar **Responsivo**

* Javascript: [JQuery v3.4.1](https://jquery.com/), popper.min.js

<br>

[:arrow_up: Ir ao topo](https://github.com/earmarques/escala-sistema-solar/wiki/VIEW:-BEM-methodology#bem-methodology)


