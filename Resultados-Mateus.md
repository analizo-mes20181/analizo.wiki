## 1. Resumo da Aplicação

As refatorações podem ser encontradas na branch: [[clean_code_apply](https://github.com/analizo-mes20181/doxyparse/tree/clean_code_apply)].

| Arquivo | Cenário Encontrado | Técnica Aplicada |
|:--:|:--:|:--:|
| [doxyparse.cpp](https://github.com/analizo-mes20181/doxyparse/blob/clean_code_apply/addon/doxyparse/doxyparse.cpp) | Tratamento de erros com condicionais | Uso de tratamento de exceção |
| [doxyparse.cpp](https://github.com/analizo-mes20181/doxyparse/blob/clean_code_apply/addon/doxyparse/doxyparse.cpp) | Grande número de argumentos em uma condicional | Uso de métodos como condicionais |
| [doxyparse.cpp](https://github.com/analizo-mes20181/doxyparse/blob/clean_code_apply/addon/doxyparse/doxyparse.cpp) | Condicionais para o retorno da função e grande número de argumentos em uma condicional | Cláusulas Guarda e uso de métodos como condicionais |
| ... | ... | ... |

## 2. Resultados da Aplicação do Clean Code/SOLID

Com a aplicação das técnicas de clean code listadas acima alguns métodos do doxyparse, alguns métodos foram reduzidos de forma mais clara fazendo o mesmo que era esperado antes, ou seja, não alterando a funcionalidade e não introduzindo bugs no código. Além disso as condicionais alteradas estão mais claras, inclusive as que tinham verificações desnecessárias e o retorno que trata excessão proporciona clareza do fluxo normal sem tratamento de erros e estruturas encadeadas.

## 3. Exemplos de Antes e Depois

### 3.1 Método `sanitizeString(std::string data)`

* Antes:

```C++
std::string sanitizeString(std::string data) {
  QCString new_data = QCString(data.c_str());
  new_data.replace(QRegExp("\""), "");
  new_data.replace(QRegExp("\\"), ""); // https://github.com/analizo/analizo/issues/138
  return !new_data.isEmpty() ? new_data.data() : "";
}
```

* Depois:

```C++
std::string sanitizeString(std::string data) {
  QCString new_data = QCString(data.c_str());
  new_data.replace(QRegExp("\""), "");
  new_data.replace(QRegExp("\\"), ""); // https://github.com/analizo/analizo/issues/138

  try { // if the new data is empty it is not possible instantiate a std::string
    return new_data.data();
  } catch (std::exception& e){
    return "";
  }
}
```

### 3.2 Método `functionInformation`

* Antes:

```C++
void functionInformation(MemberDef* md) {
  int size = md->getEndBodyLine() - md->getStartBodyLine() + 1;
  printNumberOfLines(size);
  ArgumentList *argList = md->argumentList();
  if (argList) {
    printNumberOfArguments(argList->count());
  }
  printNumberOfConditionalPaths(md);
  MemberSDict *defDict = md->getReferencesMembers();
  if (defDict) {
    MemberSDict::Iterator msdi(*defDict);
    MemberDef *rmd;
    printUses();
    for (msdi.toFirst(); (rmd=msdi.current()); ++msdi) {
      if (rmd->definitionType() == Definition::TypeMember && !ignoreStaticExternalCall(md, rmd) && !checkOverrideArg(argList, rmd)) {
        referenceTo(rmd);
      }
    }
  }
}
```

* Depois:

```C++
static inline bool isMemberDefReferable(MemberDef *rmd, MemberDef *md, ArgumentList *argList) {
  return rmd->definitionType() == Definition::TypeMember &&
         !ignoreStaticExternalCall(md, rmd) && !checkOverrideArg(argList, rmd);
}

void functionInformation(MemberDef* md) {
  int size = md->getEndBodyLine() - md->getStartBodyLine() + 1;
  printNumberOfLines(size);
  ArgumentList *argList = md->argumentList();
  if (argList) {
    printNumberOfArguments(argList->count());
  }
  printNumberOfConditionalPaths(md);
  MemberSDict *defDict = md->getReferencesMembers();
  if (defDict) {
    MemberSDict::Iterator msdi(*defDict);
    MemberDef *rmd;
    printUses();
    for (msdi.toFirst(); (rmd=msdi.current()); ++msdi) {
      if (isMemberDefReferable(rmd, md, argList)) {
        referenceTo(rmd);
      }
    }
  }
}
```
### 3.2 Método `checkLanguage`

* Antes:

```C++
static bool checkLanguage(std::string& filename, std::string extension) {
  if (filename.find(extension, filename.size() - extension.size()) != std::string::npos) {
    return true;
  } else {
    return false;
  }
}

/* Detects the programming language of the project. Actually, we only care
 * about whether it is a C project or not. */
static void detectProgrammingLanguage(FileNameListIterator& fnli) {
  FileName* fn;
  for (fnli.toFirst(); (fn=fnli.current()); ++fnli) {
    std::string filename = fn->fileName();
    if (
        checkLanguage(filename, ".cc") ||
        checkLanguage(filename, ".cxx") ||
        checkLanguage(filename, ".cpp") ||
        checkLanguage(filename, ".java") ||
        checkLanguage(filename, ".py") ||
        checkLanguage(filename, ".pyw") ||
        checkLanguage(filename, ".cs")
       ) {
      is_c_code = false;
    }
  }
}
```

* Antes:

```C++
inline static bool checkLanguage(const std::string& filename, const std::string& extension) {
  return filename.find(extension, filename.size() - extension.size()) != std::string::npos;
}

/* Detects the programming language of the project. Actually, we only care
 * about whether it is a C project or not. */
static void detectProgrammingLanguage(FileNameListIterator& fnli) {
  FileName* fn;
  for (fnli.toFirst(); (fn=fnli.current()); ++fnli) {
    std::string filename = fn->fileName();
    is_c_code = checkLanguage(filename, ".c") or checkLanguage(filename, ".h");
  }
}
```

[Link para o Arquivo]:https://github.com/analizo-mes20181/doxyparse/blob/clean_code_apply/addon/doxyparse/doxyparse.cpp
[BRANCH_NAME]:https://github.com/analizo-mes20181/doxyparse/blob/clean_code_apply/addon/doxyparse/doxyparse.cpp