## 1. Introdução

Devido ao foco do repositório oficial do [analizo] em melhorar a estabilidade e a confiabilidade do software, a aplicação de técnicas de clean code e solid se torna de baixa prioridade. Por este motivo, a equipe resolveu obter apoio em artigos que relacionam [métricas de código e a implementação de clean code][clean-code], com o objetivo de mostrar quais os benefícios e quais métricas podem ser melhoradas com a aplicação destas técnicas.

## 2. Abordagem 

A equipe optou por escolher seis arquivos do código fonte do analizo para poder aplicar as técnicas e coletar possíveis métricas. Os arquivos foram escolhidos, inicialmente, com base em seu tamanho e número de métodos.

| Integrante | Arquivo escolhido |
|:--:|:--:|
|Roger Lenke|[Doxyparse.pm]|
||[AfferentConnections.pm]|
|Mateus Andrade|[doxyparse.cpp](https://github.com/analizo/doxyparse/blob/master/addon/doxyparse/doxyparse.cpp)|
||[Metrics.pm]|
|Igor Gabriel|[ChangeCost.pm]|
|Henrique Dutra|[Client.pm]|
|Allan Nobre|[Analizo::Model.pm]|

Em cada arquivo, o integrante especificado deve utilizar uma das duas possíveis soluções para decidir em qual trecho do código serão aplicadas técnicas de clean code. É importante dizer que isso **não** impede o desenvolvedor de alterar outros trechos que não se encaixem nas perspectivas abaixo, caso julgue necessário.

### 2.1 Abordagem 1

Os desenvolvedores que utilizarem da primeira abordagem devem aplicar mudanças em trechos de código os quais correspondem aos cenários indicados [neste artigo][clean-code]. É importante fazer uso do [template para primeira abordagem] para indicar como o trecho escolhido se qualifica no cenário descrito no artigo, quais são as modificações que são indicadas, quais foram aplicadas, e quais métricas devem melhorar com a refatoração.

### 2.2 Abordagem 2

Os desenvolvedores que utilizarem da segunda abordagem devem fazer uso de algum módulo ou ferramenta para calcular métricas de código relativas ao arquivo ao qual foram alocados. Com base nisso, devem fazer quaisquer refatorações que tenham como benefício a melhoria de alguma métrica, de maneira que no [template para segunda abordagem] seja descrito quais são as métricas escolhidas, quais são os cenários que influenciam nesta métrica, qual o valor da métrica antes da refatoração, e qual o valor da métrica depois da refatoração.

[analizo]:https://github.com/analizo/analizo
[clean-code]:https://aprender.ead.unb.br/pluginfile.php/292615/mod_resource/content/2/CodigoLimpo-Monografia.pdf
[template para primeira abordagem]:https://github.com/analizo-mes20181/analizo/wiki/Template-para-primeira-abordagem
[template para segunda abordagem]:https://github.com/analizo-mes20181/analizo/wiki/Template-para-segunda-abordagem
[Doxyparse.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Extractor/Doxyparse.pm
[AfferentConnections.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Metric/AfferentConnections.pm
[Extractor.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Extractor.pm
[Metrics.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Metrics.pm
[CouplingBetweenObjects.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Metric/CouplingBetweenObjects.pm
[EvolutionMatrix.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/EvolutionMatrix.pm
[Client.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Filter/Client.pm
[Analizo::Model.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Model.pm
[ChangeCost.pm]:https://github.com/analizo-mes20181/analizo/blob/933b0d44d34d8e571787f67393c5901ba42d79d8/lib/Analizo/GlobalMetric/ChangeCost.pm