## Introdução

O planejamento do projeto [Analizo] para a disciplina de GCES é feito por milestones. Isto acontece por conta da facilidade de se gerar uma nova release a cada mês, além de facilitar para o trabalho dos desenvolvedores, já que a maior parte das issues exige um nível de _debug_ que vai além do período de uma sprint, o que torna muito difícil finalizar uma única issue em uma única sprint.

## Issues da Milestone

| Issue |
|:--:|
|[#91 - Wrong cyclomatic complexity return when C code has a ternary conditional operator][#91] |
|[#79 - New "doxyparse 1.8.10" (not released yet) detects invalid references to function][#79] |
|[#83 - doxyparse 1.8.11 doesn't report dependencies in same file][#83] | 
|[#127 ACC metric calculation taking too long][#127] |

## Resultados

### Sprint 1

| Issue | Membros Alocados | Resultado |
|:--:|:--:|:--:|
|[#91 - Wrong cyclomatic complexity return when C code has a ternary conditional operator][#91]| Roger Lenke  | Não foi possível terminar a issue na primeira sprint. Apesar disso, houveram avanços no debug do problema, de maneira que foi identificado que o bug relatado é, na realidade, uma limitação do [doxygen]|
|[#79 - New "doxyparse 1.8.10" (not released yet) detects invalid references to function][#79] | Matheus & Henrique | O problema foi corrigido e o [pull request][PR#8] aberto, porém o meta-coach pediu para que os responsáveis pela issue realizassem testes no lado do analizo para garantir que o problema não se repita em novas versões. |
|[#83 - doxyparse 1.8.11 doesn't report dependencies in same file][#83]| Igor Gabriel| Não foi possível terminar a issue na primeira sprint, devido a dificuldades em encontrar o problema que estava ocasionando o erro do doxyparse não conseguir reportar a dependência entre os arquivos. |
|[#127 ACC metric calculation taking too long][#127]| Allan & Lucas | Não foi possível terminar a issue na primeira sprint, devido a dificuldades em entender o código que está com performance debilitada. Contudo, instalamos a ferramenta para medir o tempo de execução do código e seguimos com os estudos a respeito da linguagem Perl e do código em questão. |

### Sprint 2

| Issue | Membros Alocados | Resultado |
|:--:|:--:|:--:|
|[#91 - Wrong cyclomatic complexity return when C code has a ternary conditional operator][#91]| Roger Lenke  | Não foi possível terminar a issue na segunda sprint. Foi aberta uma issue no [bugzilla] do doxygen de maneira a relatar os problemas para os desenvolvedores dele. Também foi sugerida uma solução paleativa, que resolve o problema para ternários únicos, na issue do bugzilla.|
|[#79 - New "doxyparse 1.8.10" (not released yet) detects invalid references to function][#79] | Matheus & Henrique | Issue fechada. |
|[#83 - doxyparse 1.8.11 doesn't report dependencies in same file][#83]| Igor Gabriel | Assim como na primeira sprint não foi possível terminar a issue nesta sprint. Porém com auxílio de outro membro do grupo, o Roger, conseguimos identificar que a utilização do namespace, no c++, fazia com que o teste falhasse. Para corrigir este problema fez-se o uso de _std::_ na declaração da string. Foi aberto um [bug][namespace] no bug tracker do doxygen relatando o problema com o uso da diretiva _using_. Porém no que se diz repeito a implementação do java não conseguimos mitigar tal problema, pois quando se usa o this para referenciar a string o teste falha. Foi feito um comentário no [bug][this] que relata que o problema foi resolvido, com o objetivo de explorar este caso em específico |
|[#127 ACC metric calculation taking too long][#127]| Allan & Lucas | Assim como na primeira Sprint não foi possível concluir a issue devido a falta de experiência com a linguagem e suas limitações. Contudo, com o resultado dos estudos em Perl e das análises do código, chegamos a algumas soluções de implementação que podem resolver o problema, são elas: uso de Threads nos métodos concorrentes e independentes e utilizar um hashmap para armazenar resultados que estavam sendo visitados mais de uma vez. |


---

[#91]:https://github.com/analizo/analizo/issues/91
[#79]:https://github.com/analizo/analizo/issues/79
[#83]:https://github.com/analizo/analizo/issues/83
[#127]:https://github.com/analizo/analizo/issues/127
[PR#8]:https://github.com/analizo/doxyparse/pull/8
[bugzilla]:https://bugzilla.gnome.org/show_bug.cgi?id=796422
[Analizo]:https://github.com/analizo/analizo/
[this]:https://bugzilla.gnome.org/show_bug.cgi?id=398942
[namespace]:https://bugzilla.gnome.org/show_bug.cgi?id=796535