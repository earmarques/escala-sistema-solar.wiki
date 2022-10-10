<hr>

## BEM methodology

A VIEW está no arquivo html e os css.

A estruturação de componentes e a estilização foi concebida na metodologia do [BEM](https://en.bem.info/methodology/):

- B - Bloco
- E - Elemento
- M - Modificador

Há conjuntos de elementos associados que interagem entre si com a finalidade de realizar tarefas com um fim específico. Menus, abas, grupo de botões, são exemplos de elementos que trabalham em conjunto. A esse conjunto denominamos de BLOCK. Os elementos de um menu, p. ex., disparadores de ações, são elementos do BLOCK menu e os botões são os ELEMENT's.

##### _Recomendações_

:izakaya_lantern: Cada block é independente e se ajusta responsivamente por serem todos os
eus elementos internos com dimensões relativas ao seu container: block.

:izakaya_lantern: Todo bloco é ligado aos seus elementos por '__' - BLOCK__ELEMENT

:izakaya_lantern: Todo modificador é um alterador do default, ligados por '--' - BLOCK__ELEMENT--MODIFIER.

:izakaya_lantern: Separação de palavras semânticas para variáveis e objetos é por hífen '-' .
