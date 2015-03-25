# Welcome to the GestaoEmpresa wiki!

## Documento de folha de estilo e design:   

Técnicas de Programação
Grupo 4
Documento de estilo e design

1) Nomes:
- Todas as variáveis devem ter seus nomes em inglês;
- Todas as branches, commits e issues devem ser escritos em inglês;
- Os nomes de variáveis devem ser escritos na regra “mixedCase”, com nomes significativos:
  1. float thisIsAVariable;
- Os nomes de funções devem ser escritos na regra “mixedCase”, com nomes significativos:
  1. void methodOne;
- Os nomes de classes devem seguir a regra CamelCase:
  1. class MyClass;
- Os nomes de constantes devem ser com letras maiúsculas, separando as palavras por um ‘_’:
  1. const int NUMBER_PEOPLE;


2) Strings:
- Deve-se usar aspas duplas("") em vez de ('') em todos os casos possíveis:
  1. str = "My new string with double quotes"


3) Parênteses:
- Deve-se utilizar em todos os seguintes casos:
•	Condicionais:
1.	if (valueTotal == valueMonth && valueMonth == valueDay)
•	Funções:
  2.   void rankingEnade(int value) 


4) Chaves:
- Deve-se abrir as chaves na linha abaixo:
  1. Condicionais:
  if (valueTotal == valueMonth and valueMonth == valueDay)
  {
    // Do Something
  }
  2. Em funções:
  type_of_function myFunction(type_of_argument argument)
  {
    // Do Something Else
  }
  3. Em classes:
  class SchoolEnade
  {
    // To Do
  }


5) Espaçamento:
- Deve-se colocar um espaço em branco (' ') nos seguintes casos:
  1. Condicionais (após o if e entre as variáveis):
if (schoolBase > schoolCompare)
  2. Funções (entre os parâmetros):
cleanFields (allFields, personEnterprise)
  3. Ao utilizar o caractere ‘&’ para indicar passagem de parâmetro por referência, deve ser colocar o ‘&’ junto com o nome da variável:
void schoolDepartmentRanking (int &referenceVariable)
   4. Comentário:
  1. // This is important
  2. /* This is a two-line
block of comment*/
   5. Operação matemática:
  1. (value * amount) / (quantityPeople + quantityEmployees)
  2. (“O valor do mês é” + valueMonth);
- Não deve-se colocar um espaço em branco após um parênteses ou aspas duplas:
  strAviso = (“Digite novamente!”);

6) Quebra de linha:
- Não deve haver uma quebra de linha extra entre a declaração de uma função e o início do código:
  1.  if(quantityProduct == quantityStorage)
      {
        // ToDo
      }

7) Comentários:
- Toda função deve ter um bloco de comentário em inglês explicativo iniciando com ‘/*’ e finalizando com ‘*/’:
  1. /* This function calculates the profit
of the month in the sales department */
- Todo bloco possui um comentário explicativo
  2. // This sum calculates the amount of money
