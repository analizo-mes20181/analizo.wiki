## 1. Resumo da Aplicação

As refatorações podem ser encontradas na branch: [IS_#12].

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [Doxyparse.pm] | Método Grande,  Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos, Métodos como Condicionais|
| [Reference.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos|
| [Definition.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos |
| [Module.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos |

## 2. Resultados da Aplicação do Clean Code/SOLID

### 2.1 Escolha do arquivo

O arquivo Doxyparse.pm é o arquivo responsável por utilizar a saída do componente [Doxyparse], que extrai informações do código, e modelar essa saída para o objeto **Model**, que é o objeto que contém todas as informações usadas pelo Analizo para calcular a métrica. Por conta de ser um dos primeiros arquivos que interage com as informações do Doxyparse, ele é crucial para o projeto, sendo que sua má implementação afeta diretamente na corretude das métricas que o analizo oferece.

A escolha do arquivo se deu pelo fato dele possuir boa parte de seu fluxo concentrada no método ```feed()```. O método feed recebia, para cada arquivo indicado como parâmetro da linha de comando do analizo, o nome do arquivo, e, a partir deste nome, derivava todos os outros elementos do arquivo: módulos (classes declaradas), funções, variáveis, referências a outras funções ou módulos, etc.

Além disso, possuia 101 linhas, com várias estruturas encadeadas e laços nela, o que tornava o método difícil de entender. Além disso, como cada laço extraia dados de um elemento diferente do arquivo, a classe acabava por realizar muitas operações de uma vez só.

### 2.2 Processo de Refatoração

Pelo fato do desenvolvedor possuir pouquíssimo conhecimento em relação a linguagem Perl, a primeira técnica utilizada no arquivo foi a técnica de **Métodos como condicionais**, que consiste em substituir as estruturas condicionais por um método que explica o objetivo da condição. Essa técnica foi de fácil aplicação e de pouco risco, já que a modificação no código é pequena. No entanto, a aplicação da técnica torna o entendimento do método muito maior, de maneira que as condições responsáveis por controlar os diferentes fluxos ficam muito evidentes.

A próxima técnica utilizada foi a composição dos diversos fluxos e laços no método ```feed()``` em outros métodos. A utilização desta técnica permitiu com que o método ```feed()``` em si ficasse com um número muito menor de linhas, além de facilitar o entendimento dos diversos passos da extração de dados de um arquivo. Os métodos foram criados utilizando a técnica de **Métodos Explicativos**, com o propósito de encapsular as operações do código, que estavam pouco claras e usavam comentários para a explicação.

## 3. Exemplos de Antes e Depois

### 3.1 Feed/Doxyparse.pm 

* Antes:

```perl

if (defined $definition->{$name}->{lines_of_code}) {
  $self->model->add_loc($self->current_member, $definition->{$name}->{lines_of_code});
}

if (defined $definition->{$name}->{parameters}) {
  $self->model->add_parameters($self->current_member, $definition->{$name}->{parameters});
}

if (defined $definition->{$name}->{conditional_paths}) {
  $self->model->add_conditional_paths($self->current_member, $definition->{$name}->{conditional_paths});
}
```

* Depois:

```perl

if ($self->_has_lines_of_code($definition_reference)) {
  $self->model->add_loc($self->current_member, $definition->{$name}->{lines_of_code});
}

if ($self->_has_parameters($definition_reference)) {
  $self->model->add_parameters($self->current_member, $definition->{$name}->{parameters});
}

if ($self->_has_conditional_paths($definition_reference)) {
  $self->model->add_conditional_paths($self->current_member, $definition->{$name}->{conditional_paths});
}
```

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