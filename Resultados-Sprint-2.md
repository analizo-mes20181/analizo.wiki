### Planejado

No início da Sprint, foi realizada uma reunião com o Meta-Coach, no qual informou que gostaria de fechar uma release do Analizo ao final do mês. Dessa forma, foram planejadas issues de acordo com esta [milestone](https://github.com/analizo/analizo/milestone/4). Houveram também issues a respeito do Doxyparser, que também foram acordadas com o Joênio, nas quais foram identificadas a partir do bug solucionado na Sprint passada nesta aplicação.

### Resultados

As issues planejadas a respeito do Analizo foram e concluídas e enviadas para o repositório do Analizo através de Pull Requests:

* [analizo does not understand Java Enumerations](https://github.com/analizo/analizo/issues/5);
* [analyze code from classes that use generics with wildcards](https://github.com/analizo/analizo/issues/121);

Vale ressaltar que essas issues correspondiam a testes, necessários apara assegurar que o problema solucionado não retornasse a acontecer.

Com essas issues concluídas, ficam restando somente mais duas para que essa [milestone](https://github.com/analizo/analizo/milestone/4) seja concluída e o Analizo possa obter a nova Release:

* [Analizo-1.20.8: all tests pass but no success](https://github.com/analizo/analizo/issues/128);
  * O Joênio está cuidando dessa issue;
* [analizo reports modules that don't exist](https://github.com/analizo/analizo/issues/122);
  * O Joênio decidiu que essa ficaria para a próxima milestone/release do Analizo;

### Problemas

Na Sprint passada, um Pull Request foi enviado para o DoxyParser e foi aceito, de modo que foi lançada uma nova versão deste, contudo a imagem do Docker para o ambiente de desenvolvimento do Analizo utiliza sempre a mesma versão do DoxyParser após se utilizar o comando `docker build` nesta imagem.

Com isso, alguns testes estavam quebrando em ambientes diferentes da equipe durante muito tempo da Sprint, até que notamos esta peculiaridade e o problema de ambiente foi consertado.