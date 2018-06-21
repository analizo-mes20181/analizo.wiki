## 1. Resumo da Aplicação

As refatorações podem ser encontradas na branch: [IS_#12].

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [Doxyparse.pm] | Método Grande,  Método com Muitos Fluxos Condicionais, Classe pouco coesa | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos, Métodos como Condicionais, Parâmetros como variáveis de instância|
| [Reference.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa, Muita passagem de parâmetros na classe | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos, Parâmetros como variáveis de instância|
| [Definition.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa, Muita passagem de parâmetros na classe | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos, Parâmetros como variáveis de instância |
| [Module.pm] | Método Grande, Método com Muitos Fluxos Condicionais, Classe pouco coesa, Muita passagem de parâmetros na classe | **Composição de métodos**, **Evitar estruturas encadeadas**, **Princípio da Responsabilidade Única**, Métodos Explicativos, Parâmetros como variáveis de instância |

## 2. Resultados da Aplicação do Clean Code/SOLID

### 2.1 Escolha do arquivo

O arquivo Doxyparse.pm é o arquivo responsável por utilizar a saída do componente [Doxyparse], que extrai informações do código, e modelar essa saída para o objeto **Model**, que é o objeto que contém todas as informações usadas pelo Analizo para calcular a métrica. Por conta de ser um dos primeiros arquivos que interage com as informações do Doxyparse, ele é crucial para o projeto, sendo que sua má implementação afeta diretamente na corretude das métricas que o analizo oferece.

A escolha do arquivo se deu pelo fato dele possuir boa parte de seu fluxo concentrada no método ```feed()```. O método feed recebia, para cada arquivo indicado como parâmetro da linha de comando do analizo, o nome do arquivo, e, a partir deste nome, derivava todos os outros elementos do arquivo: módulos (classes declaradas), funções, variáveis, referências a outras funções ou módulos, etc.

Além disso, possuia 101 linhas, com várias estruturas encadeadas e laços nela, o que tornava o método difícil de entender. Além disso, como cada laço extraia dados de um elemento diferente do arquivo, a classe acabava por realizar muitas operações de uma vez só.

### 2.2 Processo de Refatoração

Pelo fato do desenvolvedor possuir pouquíssimo conhecimento em relação a linguagem Perl, a primeira técnica utilizada no arquivo foi a técnica de **Métodos como condicionais**, que consiste em substituir as estruturas condicionais por um método que explica o objetivo da condição. Essa técnica foi de fácil aplicação e de pouco risco, já que a modificação no código é pequena. No entanto, a aplicação da técnica torna o entendimento do método muito maior, de maneira que as condições responsáveis por controlar os diferentes fluxos ficam muito evidentes.

A próxima técnica utilizada foi a composição dos diversos fluxos e laços no método ```feed()``` em outros métodos. A utilização desta técnica permitiu com que o método ```feed()``` em si ficasse com um número muito menor de linhas, além de facilitar o entendimento dos diversos passos da extração de dados de um arquivo. Os métodos foram criados utilizando a técnica de **Métodos Explicativos**, com o propósito de encapsular as operações do código, que estavam pouco claras e usavam comentários para a explicação.

Após a composição, ficou fácil observar quais métodos poderiam ser separados em classes para alcançar o **Single Responsability Principle**. Assim, o desenvolvedor, numa abordagem botton-up, criou classes para realizar cada um dos passos da extração de dados do output do doxyparse. 

Cada classe criada foi então refatorada com as mesmas técnicas do arquivo [Doxyparse.pm], gerando novas classes. 
Essas classes foram os demais arquivos citados na refatoração, [References.pm], [Definition.pm], [Module.pm]. Um problema que aconteceu nessa nova refatoração foi o fato de que existiam muitos parâmetros recebidos no construtor das novas classes que precisavam ser passados para os métodos criados pela composição de métodos. Desta maneira, foi utilizada a técnica de **parâmetros como variável de instância**, de maneira a deixar os métodos mais limpos e sem parâmetros.

Por fim, cada um desses arquivos foi refatorado, utilizando a **composição de métodos** com **métodos explicativos**. Dessa forma, cada passo da extração de dados passou a estar contido numa pequena classe, com poucos passos e uma estrutura de funcionamento mais clara.

Durante toda a refatoração, também foram utilizadas as técnicas de **nomes que revelam a intenção**, com o objetivo de deixar mais clara cada operação dentro da extração de dados.

Uma dificuldade encontrada foi o fato de que cada passo precisa de algumas informações de outros passos para realizar suas operações. Isso poderia ser resolvido com alguma técnica como o **Objeto Centralizador**. No entanto, a falta de conhecimento sobre a estrutura do analizo, assim como a tentativa de manter todas as interfaces da classe Doxyparse, fez com que essa técnica não fosse utilizada.

### 2.3 Resultados da aplicação

Ao fim da aplicação das técnicas, o número de classes subiu, já que uma única classe gerou outras três classes. O número de métodos também aumentou muito, por conta da composição de métodos utilizada no método ```feed```. O LOC do método ```feed``` diminuiu muito, assim como sua complexidade ciclomática. Porém, esta não diminuiu no código como um todo, sendo, na verdade, extraída para outros pontos do código.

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

### 3.2 Feed/Doxyparse.pm

* Antes:

```perl
sub feed {
  my ($self, $doxyparse_output, $line) = @_;
  my $yaml = undef;
  eval { $yaml = Load($doxyparse_output) };
  if ($@) {
    die $!;
  }
  foreach my $full_filename (sort keys %$yaml) {

    # current file declaration
    my $file = _strip_current_directory($full_filename);
    $self->current_file($file);
    $self->_add_file($file);

    # [...]

    # line 142
}
```

* Depois:

```perl
sub feed {
  my ($self, $doxyparse_output, $line) = @_;
  my $yaml = undef;
  eval { $yaml = Load($doxyparse_output) };
  if ($@) {
    die $!;
  }
  foreach my $full_filename (sort keys %$yaml) {

    # current file declaration
    my $file = _strip_current_directory($full_filename);
    $self->current_file($file);
    $self->_add_file($file);

    $self->_extract_file_data($yaml, $full_filename);
  }
}

sub _extract_file_data {
  my ($self, $yaml, $full_filename) = @_;
    
  # current module declaration
  foreach my $module (keys %{$yaml->{$full_filename}}) {
    $self->_extract_module_data($yaml, $full_filename, $module);
  }
}

sub _extract_module_data {
  my ($self, $yaml, $full_filename, $module) = @_;

  my $modulename = _file_to_module($module);

  my $module_reference = $yaml->{$full_filename}->{$module};

  next if $self->_is_module_defined($module_reference) && 
    not $self->_is_module_mapped_as_hash($module_reference);
  $self->current_module($modulename);
  $self->_cpp_hack($modulename);
  # [...]
}
```

A versão final de cada arquivo,  pode ser encontrada na [branch][IS_#12].





[Doxyparse.pm]:https://github.com/analizo-mes20181/analizo/blob/master/lib/Analizo/Extractor/Doxyparse.pm
[Reference.pm]:https://github.com/analizo-mes20181/analizo/blob/933b0d44d34d8e571787f67393c5901ba42d79d8/lib/Analizo/Extractor/Reference.pm
[Definition.pm]:https://github.com/analizo-mes20181/analizo/blob/9894e50ce7490d0cb1a27f5fc62d3e0a1bb798cc/lib/Analizo/Extractor/Definition.pm
[Module.pm]:https://github.com/analizo-mes20181/analizo/blob/dcd435064e5fe28af8118cf336cbcf758b1e9c82/lib/Analizo/Extractor/Module.pm
[IS_#12]:https://github.com/analizo-mes20181/analizo/tree/IS_%2312