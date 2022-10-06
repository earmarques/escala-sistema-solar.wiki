## Contexto

Este projeto foi apresentado ao Professor Dr. Lucimar Sasso como trabalho final da disciplina Programação em Microinformática no 1°período do curso Análise e Desenvolvimento de Sistema junto a Fatec de São José do Rio Preto/SP. O professor propós a confecção de um site que envolvesse tudo o que havíamos visto na disciplina: HTML, CSS, Bootstrap, JavaScript e JQuery. 

Ao invés de fazer um site com várias páginas de um consultório de dentista ou escritório de advocacia, resolvi criar uma única página, mas que fosse rica em JavaScipt na qual pudesse aplicar as tecnologias que vinha estudando. Sou professor de Física e estava na ocasião lecionando Astronomia para minhas turmas do 1°ano do Ensino Médio da escola José Felício Miziara de São José do Rio Preto/SP. A sequência didática que fiz junto aos alunos pode ser vista na seção Para Professores. Aqui trataremos da parte técnica do desenvolvimento. 

## Apresentação

Podemos identificar na figura abaixo quatro blocos de elementos principais.

***OBS.:*** Aqui não será falado sobre a semântica ou da finalidade. Isso está na seção [Para Professores](https://github.com/earmarques/escala-sistema-solar/wiki/Para-Professores#contexto).
<br>Aqui vamos falar só de elemento html e de seu comportamento.


<img src=https://github.com/earmarques/escala-sistema-solar/blob/main/images/devs/projeto.png width=60%><br>_Figura 1: Visão geral_


### _Bloco 1_: Imagem do sistema solar
O primeiro é estático e está na parte superior, onde temos o _album de família_ do sistema solar nas proporções relativas corretas. A imagem possui um mapeamento que escreve logo acima da imagem o nome do planeta em que o ponteiro do mouse estiver em cima. No caso da imagem, o mouse estava sobre o planeta Neturno.   

Os demais blocos são os dinâmicos, pois têm muito JavaScript em seu comportamento. 

### _Bloco 2_: Tabela de dados

Na tabela temos os dados dos planetas. A medida que o mouse passa por cima da linha ela é destacada. Isso foi feito com Javascript puro, não foi usada nenhuma biblioteca. Lembrando que estavamos estudando, queríamos entender como o JS manipula os elementos html por debaixo do capô. 

Clicando na tabela, a a linha selecionada é destacada e dispara um evento em que o campo _Planeta Selecionado_ é atualizado e através do _design pattern Observer_ o bloco 3 da seleção do tipo de cálculo e toda a conta do bloco 4 da regra de 3 é atualizado. A modelagem com os padrões MVM e _Observer_ será explicado na seção Desenvolvimento.

<img src=https://github.com/earmarques/escala-sistema-solar/blob/main/images/devs/astro-selecionadoverde.png width=50%><br>_Figura 2: Sincronismo entre tabela e elementos dos demais blocos_

### _Bloco 3_: Cálculo desejado  
Este bloco e o seguinte estão inicialmente ocultados na página. Após a primeira seleção de uma linha da tabela o bloco de _Escolha o cálculo que deseja realizar_ é revelado. Num primeiro momento apenas duas abas são mostradas, aguardando que o usuário escolha qual cálculo deseja realizar. As abas estão sem destaque e com fundo preto indicando que nehuma aba ainda fora selecionada. 

<img src=https://github.com/earmarques/escala-sistema-solar/blob/main/images/devs/bloco3a.png width=40%><br>_Figura 3: Abas de seleção da regra de 3_

Se o usuário clicar na aba _Diâmetro do Planeta_ um pequeno painel mostrando conversão de unidades para notação científica é mostrado e com um pequeno atraso a regra de 3 é exibida. A fonte do texto muda para negrito e na cor branca, com o fundo em vinho na mesma cor do panel da notação científica e com borda dando a noção de continuidade e evidenciando qual aba foi selecionada.

<img src=https://github.com/earmarques/escala-sistema-solar/blob/main/images/devs/bloco3b.png width=40%><br>_Figura 4: Aba diâmetro selecionada, painel de unidades regra de 3 exibida_

Se o usuário selecionar a aba _Distância do Planeta ao Sol_ o bloco da regra de 3 é ocultado e é oferecido ao usuário duas opções em _radio buttom_ para que possa escolher com qual base de referência deseja fazer a conta. Ao passar com o mouse em cima a opção é destacada. 

<img src=https://github.com/earmarques/escala-sistema-solar/blob/main/images/devs/bloco3c.png width=40%><br>_Figura 5: Painel de seleção da distância orbital_

Uma vez que o usuário tenha feito sua escolha o bloco de regra de 3 é exibido fazendo a conta com a escolha correspondente. 
<br>A exibição e ocultação apresenta uma animação com a biblioteca JQuery, mas tudo o mais foi feito com JavaScript puro manipulando css do elementos html.

### _Bloco 4_: Regra de 3
O único elemento ativo e que reflete alterações somente sobre o próprio bloco é a caixa de seleção que vai de 1 a 10. Ao selecionar um número todo o cálculo é atualizado.

<img src=https://github.com/earmarques/escala-sistema-solar/blob/main/images/devs/regra3.png width=40%><br>_Figura 7: Cálculo de proporções_

<br>

[:arrow_up: Ir ao topo](https://github.com/earmarques/escala-sistema-solar/wiki/Para-Desenvolvedores#contexto)




