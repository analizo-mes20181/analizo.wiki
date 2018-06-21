## 1. Resumo da Aplicação

As refatorações podem ser encontradas na branch: [CleanCode].

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [ChangeCost.pm] | Nome de variáveis não explicativo | Mudar nome da variável para nome significativo |
| [ChangeCost.pm] | Nome de funções não explicativo | Mudar nome da função para nome significativo |

## 2. Resultados da Aplicação do Clean Code/SOLID

A primeira técnica utilizada no arquivo foi a alteração dos nomes de algumas variáveis, que consiste em substituir nomes de pouco entendimento para nomes que revelam o significado das operações em que constam. Essa técnica foi de fácil aplicação e de pouco risco, já que a modificação no código é pequena. 

## 3. Observações
Encontrou-se uma certa dificuldade para encontrar aquivos para aplicação de técnicas de clean code/solid, pois a maioria dos arquivos do analizo possuem uma estrutura pequena com poucas linhas, além do fato de que a maioria destes arquivos já possuem algumas técnicas de clean code, anteriormente aplicada. Desta forma, combinado ao pouco conhecimento na linguagem Perl, do desenvolvedor, não foi possível aplicar mais técnicas em tempo hábil.  

[ChangeCost.pm]:https://github.com/analizo-mes20181/analizo/blob/933b0d44d34d8e571787f67393c5901ba42d79d8/lib/Analizo/GlobalMetric/ChangeCost.pm
[CleanCode]:https://github.com/analizo-mes20181/analizo/tree/IS_CleanCode