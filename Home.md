# Welcome to the GestaoEmpresa wiki!

## Documento de folha de estilo e design:   

Técnicas de Programação
Grupo 4
Documento de estilo e design

1) Nomes:
- Todas as variáveis devem ter seus nomes em inglês;
- Todas as branches, commits e issues devem ser escritos em inglês;
- Os nomes de variáveis devem ser escritos na regra “mixedCase”, com nomes significativos:
  1. _float thisIsAVariable;_
- Os nomes de funções devem ser escritos na regra “mixedCase”, com nomes significativos:
  1. _void methodOne;_
- Os nomes de classes devem seguir a regra CamelCase:
  1. _class MyClass;_
- Os nomes de constantes devem ser com letras maiúsculas, separando as palavras por um ‘_’:
  1. _const int NUMBER_PEOPLE;_


2) Strings:
- Deve-se usar aspas duplas("") em vez de ('') em todos os casos possíveis:
  1. _observationDespense = "Essa compra foi realizada mês passado."_


3) Parênteses:
- Deve-se utilizar em todos os seguintes casos:   
 •Condicionais:   
  1.   if (valueTotal == valueMonth && valueMonth == valueDay)   
 •Funções:   
  2.   void rankingEnade(int value) 


4) Chaves:
- Deve-se abrir as chaves na linha abaixo:
  1. Condicionais:
  _if (valueTotal == valueMonth and valueMonth == valueDay)_   
  _{_   
    _// Do Something_  
  _}_   
  2. Em funções:
  _type_of_function myFunction(type_of_argument argument)_   
  _{_   
    _// Do Something Else_   
  _}_   
  3. Em classes:
  _class SchoolEnade_   
  _{_    
    _// To Do_   
  _}_    


5) Espaçamento:
- Deve-se colocar um espaço em branco (' ') nos seguintes casos:
  1. Condicionais (após o if e entre as variáveis):
_if (schoolBase > schoolCompare)_
  2. Funções (entre os parâmetros):
_cleanFields (allFields, personEnterprise)_
  3. Ao utilizar o caractere ‘&’ para indicar passagem de parâmetro por referência, deve ser colocar o ‘&’ junto com o nome da variável:
_void schoolDepartmentRanking (int &referenceVariable)_
  4. Comentário:
     1. _// This is important_
     2. _/* This is a two-line_
block of comment*/
  5. Operação matemática:
     1. _(value * amount) / (quantityPeople + quantityEmployees)_
     2. _(“O valor do mês é” + valueMonth);_
- Não deve-se colocar um espaço em branco após um parênteses ou aspas duplas:
  _strWarning = (“Digite novamente!”);_

6) Quebra de linha:
- Não deve haver uma quebra de linha extra entre a declaração de uma função e o início do código:
  1.  _if(quantityProduct == quantityStorage)_
      _{_
        _// ToDo_
      _}_
- Deve haver uma quebra de linha extra entre blocos de programação:
  2.  _for(estado = 0; estado < numeroEstadosPais; estado = estado + 1)_   
      _{   _   
         _// ToDo   _   
      _}   _   

      _for(escola = 0; escola < numeroEscolaEstado; escola = escola + 1)_   
      _{_   
         _// ToDo_   
      _}_   

 - Deve haver uma quebra de linha entre os parâmetros dos construtores:
  3.  _public Client(String name,_    
      _              String cpf,_    
                    _String telephone,_    
                    _String age,_     
                    _Address address)_     
      _{_    
          _// Constructor_   
      _}_   

7) Comentários:
- Toda função deve ter um bloco de comentário em inglês explicativo iniciando com ‘/*’ e finalizando com ‘*/’:
  1. _/* This function calculates the profit_
_of the month in the sales department */_
- Todo bloco possui um comentário explicativo
  2. _// This sum calculates the amount of money_
