## 1. Resumo da Aplicação

As refatorações podem ser encontradas na [branch](branch).

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [AfferentConnections.pm] | Nome de função pouco explicativa | Refatorar para nome mais explicativo |
| [Model.pm] | Método Grande | Composição de Métodos e Métodos Explicativos |

## 2. Resultados da Aplicação do Clean Code/SOLID

Códigos com técnicas de qualidade aplicadas, são mais fáceis de compreender seu funcionamento e assim detectar possíveis falhas de lógica, além de otimizar o tempo de identificar um código específico que esta gerando o bug.

## 3. Observações

Durante a sprint escolhemos dar atenção a um débito técnico, sobre otimização do cálculo da métrica acc. Em pareamento trabalhando na branch [acc perfomance] reconhecemos alguns pontos onde seria aplicado conceitos de SOLID para que o software funcionasse corretamente.

O primeiro ponto foi como os testes da métrica acc, estavam organizados. Dois casos de teste, sendo um composto de 11 asserts e o segundo com 10 asserts. De acordo com o principio de responsabilidade unica, o teste estava verificando muitos pontos de uma vez. A ação foi de modularizar os asserts em semelhança criando mais casos de teste.

O segundo ponto foi de como a métrica acc estava sendo calculada. A métrica era calculada partindo apenas de uma lista de módulos e suas chamadas, enquanto existe um módulo graph do qual o calculate do acc tem acesso, que disponibiliza informações já calculadas sobre as relações entre módulos, que pode ser usar para calcular a métrica acc. O caso fere então o princípio de não se repetir. A solução foi utilizar do módulo graph para calcular o acc.


[AfferentConnections.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Metric/AfferentConnections.pm

[Model.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Model.pm

[branch]:https://github.com/analizo-mes20181/analizo/tree/refact_clean_solid

[acc perfomance]:
https://github.com/analizo-mes20181/analizo/tree/acc_performance