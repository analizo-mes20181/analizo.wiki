## Introdução

O planejamento do projeto [Analizo] para a disciplina de GCES é feito por milestones. Isto acontece por conta da facilidade de se gerar uma nova release a cada mês, além de facilitar para o trabalho dos desenvolvedores, já que a maior parte das issues exige um nível de _debug_ que vai além do período de uma sprint, o que torna muito difícil finalizar uma única issue em uma única sprint.

## Issues da Milestone

| Issue |
|:--:|
|[#5 - Analizo does not understand Java Enumerations][#5] |
|[#120 - doxyparse fails analyzing mlpack source-code][#120] |
|[#121 - analyze code from classes that use generics with wildcards][#121] | 
|[#124 - missing module on analizo metrics tool output][#124] |
|[#122 - analizo reports modules that don't exist][#122] |
|[#123 - equal module names to files that are not in the same folder][#123] | 

## Resultados

### Sprint 1

| Issue | Membros Alocados | Resultado |
|:--:|:--:|:--:|
|[#120 - doxyparse fails analyzing mlpack source-code][#120] | Mateus Andrade & Henrique Dutra  | [Pull Request Aberto e Aceito][PR#7]|
|[#124 - missing module on analizo metrics tool output][#124] | Allan Nobre & Igor Marciano  | Durante o _debug_ do problema relatado na issue, foi notado que o problema não podia ser reproduzido. Portanto, a issue foi fechada.|
|[#122 - analizo reports modules that don't exist][#122] | Allan Nobre & Roger Lenke  | Inicialmente, não foi possível _debugar_ a issue porque o repositório citado não existia. Posteriormente, foi descoberto que o problema relatado não era de fato um problema. Portanto, a issue foi fechada.|
|[#123 - equal module names to files that are not in the same folder][#123] | Roger Lenke & Gabriela  | Durante o _debug_ do problema relatado na issue, foi notado que o problema não podia ser reproduzido. Portanto, a issue foi fechada.|

---

### Sprint 2

| Issue | Membros Alocados | Resultado |
|:--:|:--:|:--:|
|[#5 - Analizo does not understand Java Enumerations][#5]| Roger Lenke & Gabriela | [Pull Request Aberto e Aceito][PR#133]
|[#121 - analyze code from classes that use generics with wildcards][#121]| Allan Nobre & Igor Marciano &  Lucas | [Pull request Aberto e Aceito][PR#132]|

---

[#5]:https://github.com/analizo/analizo/issues/5
[#120]:https://github.com/analizo/analizo/issues/120
[#121]:https://github.com/analizo/analizo/issues/121
[#122]:https://github.com/analizo/analizo/issues/122
[#123]:https://github.com/analizo/analizo/issues/123
[#124]:https://github.com/analizo/analizo/issues/124
[PR#7]:https://github.com/analizo/doxyparse/pull/7
[PR#132]:https://github.com/analizo/analizo/pull/132
[PR#133]:https://github.com/analizo/analizo/pull/133
[Analizo]:https://github.com/analizo/analizo/