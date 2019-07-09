# Projeto Prático de computação gráfica:

## Tema:
O tema escolhido foi sistema solar, nos interessamos pelo tema por causa das possibilidades que ele da para a aplicação e exploração dos conhecimentos adquiridos ao longo do curso.

## Funcionalidades:
Todas as funcionalidades de movimentação estão descritas na tela do projeto.

Movimentação:

-Usamos as teclas 'W''A''S''D' como translação seguindo o que é comum nos jogos. 

-Comando para rotação, com as setas do teclado. 

-Usamos as teclas 'R'/'F' para subir e descer.

-Há também teclas para inclinar a nave 'Q' e 'E' 

Cameras:
tecla '1'  e 'space'

## Desenvolvimento:

Escolhemos o Three.js como **biblioteca** para o projeto, Three.js é implementado em java script e acaba sendo muito prático por ser possível executalo em um navegador, assim podemos usar o navegador como debugger.A biblioteca é bem robusta e apresenta diversas ferramentas que facilitaram em muito a implementação do projeto, porém a documentação é um pouco confusa e fragmentada, então tivemos dificuldades em saber como exatamente certas funções ou objetos funcionavam, mas essas dificuldades foram superadas com ajuda de outros colegas ou por pesquisa em em sites, a comunidade de Three.js costuma ser bem prestativa.

As principais **dificuldades**, foram com a própria documentação do Three.js, mas também tivemos alguma dificuldade de traduzir conhecimentos da parte teórica para a parte prática, como por exemplo a movimentação da câmera.

Não houve uma **divisão** clara de **tarefas**, o grupo foi se organizando corforme os desafios ou idéias surgiram.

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

- **Dois objetos carregados de arquivos**: Todos os nosso planetas e naves são carregados de arquivos encontrados na pasta planetas e spaceships.

- **Cinco objetos no total**: 6 astros e 3 naves. 

- **Dois movimentos distintos** Naves, planesta e lua tem movimentos distintos.

- **Uma curva de bézier** Movimentação das navez é uma curva de bézier.

- **Textura em algum modelo obj**  Planetas tem textura

- **Textura em algum objeto simples** Planetas tem textura

- **Shader próprio com cálculo de iluminação phong (em shader próprio)** Feito

- **Duas posições distintas de câmeras** Posições distintas na tecla space ou tecla 1.

- **Alguma iteração do usuário (teclado ou mouse)** Movimentações são todas iterações.

- **Um objeto articulado (uso movimento relativo)** Lua translada a terra que translada o sol.
