## 1. Resumo da Aplicação

As refatorações podem ser encontradas na branch: [IS_#12].

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [Doxyparse.pm] | Método Grande,  Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos, Métodos como Condicionais|
| [Reference.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos|
| [Definition.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos |
| [Module.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos |

## 2. Resultados da Aplicação do Clean Code/SOLID

Blablablalba...

## 3. [Opcional] Exemplos de Antes e Depois

### 3.1 Método/Arquivo X

* Antes:

`Código`

* Depois:

`Código`

### 3.2 Método/Arquivo Y

* Antes:

`Código`

* Depois:

`Código`





[Doxyparse.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Extractor/Doxyparse.pm
[Reference.pm]:https://github.com/analizo-mes20181/analizo/blob/933b0d44d34d8e571787f67393c5901ba42d79d8/lib/Analizo/Extractor/Reference.pm
[Definition.pm]:https://github.com/analizo-mes20181/analizo/blob/9894e50ce7490d0cb1a27f5fc62d3e0a1bb798cc/lib/Analizo/Extractor/Definition.pm
[Module.pm]:https://github.com/analizo-mes20181/analizo/blob/dcd435064e5fe28af8118cf336cbcf758b1e9c82/lib/Analizo/Extractor/Module.pm
[IS_#12]:https://github.com/analizo-mes20181/analizo/tree/IS_%2312