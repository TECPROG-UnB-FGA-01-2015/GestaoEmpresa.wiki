# Welcome to the GestaoEmpresa wiki!

## Documento de folha de estilo e design:   

Técnicas de Programação
Grupo 4
Documento de estilo e design

Nomes:
-Todas as variáveis devem ter seus nomes em inglês
-Todas as branches, commits e issues devem ser escritos em inglês
-Os nomes de variáveis e métodos devem ser escritos na regra “mixedCase”, com nomes significativos:
  1. float thisIsAVariable
  2. void methodOne
-Os nomes de classes devem seguir a regra CamelCase:
  1. class MyClass
-Os nomes de constantes devem ser com todas as letras maiúsculas, separando as palavras por um ‘_’:
  1. const int NUMBER_PEOPLE;


Strings:
-Deve-se usar aspas duplas("") em vez de ('') em todos os casos possíveis:
  private String teste = "My new string with double quotes"


Parênteses:
-Deve-se utilizar em todos os seguintes casos:
  1. Condicionais: if(valueTotal == valueMonth and valueMonth == valueDay)
  2. Utilização de funções definidas pela equipe: type myFunction(type argument)
  3. Funções da classe: Class.new(parameter) / Class.function(parameter)


Chaves:
-Deve-se abrir as chaves na linha abaixo:
  1. Condicionais:
  if(valueTotal == valueMonth and valueMonth == valueDay)
  {
    // Do Something
  }
  2. Em funções:
  type_of_function myFunction(type_of_argument argument)
  {
    // Do Something Else
  }
  3. Em classes:
  class MyClass
  {
    // To Do
  }


Espaçamento:
-Deve-se colocar um espaço em branco (' ') após cada variável, em chamadas de métodos
  1. if(t == a) #espaço entre o t e o igual e entre o igual e o a
  2. myFunction(argument1, argument2) #após a vírgula, nesse caso.
-Ao utilizar o caractere ‘&’ para indicar passagem de parâmetro por referência, deve ser colocar o ‘&’ junto com o nome da variável
  1. void someFunction(int &referenceVariable)
-Ao realizar um comentário
  1. // This is important
  2. /* Variables definition */
-Entre as variáveis envolvidas numa operação matemática:
  1. (value * amount) / (quantityPeople + quantityAnimals)
  2. (“O valor do mês é” + value);
-Não deve-se colocar um espaço em branco após um parênteses ou aspas duplas:
  1. (“Digite novamente!”);


-Não deve haver uma quebra de linha extra entre a declaração de uma função e o início do 'código', propriamente dito:
  1.  if(variable == anotherVariable)
      {
        // ToDo
      }

Comentários:
-Toda função deve ter um bloco de comentário em inglês explicativo iniciando com ‘/*’ e finalizando com ‘*/’:
  1. /* This function calculates the amount of money */
  2. // This sum calculates the amount of money
