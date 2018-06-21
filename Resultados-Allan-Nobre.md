## 1. Resumo da Aplicação

As refatorações podem ser encontradas na branch: [IS_#13].

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [Model.pm] | Nome de Método Não Explicativo | Mudar nome do método (Utilizar Verbo e ser Explicativo) |
| [Model.pm] | Nome de variáveis Não Explicativo | Mudar nome da variável para nome significativo |
| [Model.pm] | Muita Passagem de Parâmetros na Classe | Parâmetros como Variável de Instância |
| [Model.pm] | Método Grande | Composição de Métodos e Métodos Explicativos |
| [Model.pm] | Método com Muitos Fluxos Condicionais | Evitar Estruturas Encadeadas |

## 2. Resultados da Aplicação do Clean Code/SOLID

Como resultado da aplicação das técnicas para os cenários encontrados

## 3. Observações

Foi identificada a possibilidade de aplicação do primeiro princípio do **SOLID**: Single-responsiblity principle no método de criação do Grafo de Referências, de modo que seria criada uma classe _GraphHandler.pm_. Contudo, após uma conversa com o meta-coach Joênio Costa, optou-se por não aplicá-la agora no código por se tratar de uma mudança que poderia afetar muito o funcionamento do Analizo.

Outro fator que restringiu a aplicação deste princípio neste ponto foi o grande acoplamento que iria surgir entre a Classe _Model.pm_ e a possível _GraphHandler.pm_, de modo que demandaria uma alteração muito grande na estrutura de métricas do Analizo para tornar esse acoplamento justificável, possibilitando que outros módulos deste software se aproveitassem dessa mudança.

Dessa forma, a perspectiva futura para o Analizo é utilizar uma classe que tome conta da criação desse grafo, de modo que possa ser construído de forma mais completa para que outras métricas possam utilizar dados provindos da execução de concepção deste.


[Model.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Model.pm
[IS_#13]:https://github.com/analizo-mes20181/analizo/tree/IS_%2313