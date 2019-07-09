# Projeto Prático de computação gráfica:

## Tema:
O tema escolhido foi 'sistema solar'. Nos interessamos pelo tema pela possibilidade que ele nos dá para aplicar e explorar os conhecimentos adquiridos ao longo do curso, uma vez que é possível aplicar quase tudo nele, pela complexidade e quantidade de elementos possíveis de se inserir.

## Funcionalidades:
Todas as funcionalidades de movimentação estão descritas na tela do projeto.

Movimentação:

-Usamos as teclas 'W''A''S''D' como translação seguindo o que é comum nos jogos. 

-Comando para rotação, com as setas do teclado. 

-Usamos as teclas 'R'/'F' para subir e descer.

-Há também teclas para inclinar a nave 'Q' e 'E' 

Cameras:
teclas '1'  e '2'

## Desenvolvimento:

Escolhemos o Three.js como **biblioteca** para o projeto. O Three.js é implementado em java script e acaba sendo muito prático por ser possível executa-lo em um navegador (podendo o navegador como debugger). A biblioteca é bem robusta e apresenta diversas ferramentas que facilitaram em muito a implementação do projeto. Porém, a documentação é um pouco confusa e fragmentada, então tivemos dificuldades em saber como exatamente certas funções ou objetos funcionavam, mas essas dificuldades foram superadas com ajuda de outros colegas ou por pesquisa em em sites - a comunidade de Three.js costuma ser bem prestativa.

As principais **dificuldades** foram em maior parte com a própria documentação do Three.js, mas também tivemos alguma dificuldade de traduzir conhecimentos da parte teórica para a parte prática, como a movimentação da câmera.

Não houve uma **divisão** clara de **tarefas**, o grupo foi se organizando conforme os desafios ou idéias surgiram, com todos colaborando com tudo, com o decorrer do projeto.

## Como executar:
No Mac, abra o terminal na pasta do projeto e utilize os comandos:

```
$ npm install
$ npm run start
```

e então abra no navegador o endereço 'http://localhost:8080' para visualizar o projeto.

No linux recomenda-se usar o simple server do python:

-Abra o diretório com o index no terminal e crie um servidor para poder acessar os arquivos localmente

```
$python -m SimpleHTTPServer
```

Abra no navegador o endereço 'http://localhost:8000' para visualizar o projeto.

## Requisitos básicos:

- **Dois objetos carregados de arquivos**: As naves (3) são carregadas de arquivos encontrados na pasta `spaceships`.

- **Cinco objetos no total**: 10 Objetos no total (3 naves e 7 astros).

- **Dois movimentos distintos**: Todos os 10 objetos (naves e astros) tem movimentos distintos.

- **Uma curva de bézier**: Temos 6 curvas no projeto, utilizadas nas naves (cada nave utiliza 2 curvas para se mover).

- **Textura em algum modelo obj** : As 3 naves (que vem de arquivos `.obj`) tem textura.

- **Textura em algum objeto simples**: Todos os 7 astros são objetos simples e tem textura. 

- **Shader próprio com cálculo de iluminação phong (em shader próprio)**: Os shaders (`vertex` e `fragment`) estão em `atmosphereMaterial.js`, na pasta `planetas`. É utilizado em cada um dos astros.

- **Duas posições distintas de câmeras**: Posições distintas podem ser acessadas com as teclas `1` e `2`.

- **Alguma iteração do usuário (teclado ou mouse)**: O usuário pode interagir com o teclado. As movimentações são todas iterações.

- **Um objeto articulado (uso movimento relativo)**: A Lua translada a Terra, que translada o Sol. O movimento de todos os planetas é, também, em relação ao Sol.
