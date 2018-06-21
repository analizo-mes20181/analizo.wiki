## 1. Resumo da Aplicação

As refatorações podem ser encontradas na branch: [IS_#13].

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [Model.pm] | Nome de Método Não Explicativo | Mudar nome do método (Utilizar Verbo e ser Explicativo) |
| [Model.pm] | Nome de variáveis Não Explicativo | Mudar nome da variável para nome significativo |
| [Model.pm] | Muita Passagem de Parâmetros na Classe | Parâmetros como Variável de Instância |
| [Model.pm] | Método Grande | Composição de Métodos e Métodos Explicativos |
| [Model.pm] | Método com Muitos Fluxos Condicionais | Evitar Estruturas Encadeadas |
| [AfferentConnections.t] | Classe Pouco Coesa | Princípio da Responsabilidade Única |

## 2. Resultados da Aplicação do Clean Code/SOLID

Como resultado da aplicação das técnicas para os cenários encontrados na classe _Model.pm_, obteve-se a melhoria dos nomes dos antigo método "graph" se tornando melhores de serem lidos, entendidos e auto-explicativos, possibilitando uma melhor leitura do código.

Obteve-se também um número maior de métodos na classe, contudo, essa composição em métodos possibilitou o melhor entendimento do fluxo de criação do grafo como um todo, pois o método estava muito grande, o que dificultava a leitura deste pela falta de informações a respeito dos procedimentos contidos em sua execução. Além disso, a quebra em métodos menores - com nomes extremamente explicativos - removeu as estruturas encadeadas que existiam no método, facilitando a compreensão de como o grafo é construído.

Já sabendo que seria aplicada a composição de métodos, para evitar muita passagem de parâmetros na classe - "graph" seria passado em todos os métodos decompostos -, foi utilizada a instância de um grafo como atributo da classe dentro da construção dele no método refatorado, de modo que evitou a passagem desnecessária do grafo como parâmetro em vários casos.

## 3. Observações

Durante a sprint escolhemos dar atenção a um débito técnico, sobre otimização do cálculo da métrica acc. Em pareamento reconhecemos alguns pontos onde seria aplicado conceitos de SOLID para que o software funcionasse corretamente.

O primeiro ponto foi como os testes da métrica acc, estavam organizados. Dois casos de teste, sendo um composto de 11 asserts e o segundo com 10 asserts. De acordo com o principio de responsabilidade unica, o teste estava verificando muitos pontos de uma vez. A ação foi de modularizar os asserts em semelhança criando mais casos de teste.

O segundo ponto foi de como a métrica acc estava sendo calculada. A métrica era calculada partindo apenas de uma lista de módulos e suas chamadas, enquanto existe um módulo graph do qual o calculate do acc tem acesso, que disponibiliza informações já calculadas sobre as relações entre módulos, que pode ser usar para calcular a métrica acc. O caso fere então o princípio de não se repetir. A solução foi utilizar do módulo graph para calcular o acc.

Foi identificada, também, a possibilidade de aplicação do primeiro princípio do **SOLID**: Single-responsiblity principle no método de criação do Grafo de Referências, de modo que seria criada uma classe _GraphHandler.pm_. Contudo, após uma conversa com o meta-coach Joênio Costa, optou-se por não aplicá-la agora no código por se tratar de uma mudança que poderia afetar muito o funcionamento do Analizo.

Outro fator que restringiu a aplicação deste princípio neste ponto foi o grande acoplamento que iria surgir entre a Classe _Model.pm_ e a possível _GraphHandler.pm_, de modo que demandaria uma alteração muito grande na estrutura de métricas do Analizo para tornar esse acoplamento justificável, possibilitando que outros módulos deste software se aproveitassem dessa mudança.

Dessa forma, a perspectiva futura para o Analizo é utilizar uma classe que tome conta da criação desse grafo, de modo que possa ser construído de forma mais completa para que outras métricas possam utilizar dados provindos da execução de concepção deste.


[AfferentConnections.t]:https://github.com/analizo-mes20181/analizo/blob/master/t/Analizo/Metric/AfferentConnections.t
[Model.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Model.pm
[IS_#13]:https://github.com/analizo-mes20181/analizo/tree/IS_%2313