# Welcome to the GestaoEmpresa wiki!

## Stylesheet and design document:

Programming Techniques
Group 4
Stylesheet and design document


1) Names
- Every variable must have their names in english;
- Every branch, commit and issue must be written in english;
- The variable names must be written on “mixedCase” rule, with significant names:
     
           float thisIsAVariable;    
- The function names must be written on “mixedCase” rule, with significant names:

             void methodOne;
- The class names must follow the CamelCase rule:

              class MyClass;
- The constant names must be written with capital letters, separating the words with ‘_’:

              const int NUMBER_PEOPLE;

***

2) Strings:
- It must be used double quotation mark ("") instead of single quotation mark ('') in all possible cases:

              askClientName = "Escreva o nome do cliente: ";

***

3) Parenthesis:
- It must be used on the following cases:
  1. Conditionals:   

       if (valueTotal == valueMonth && valueMonth == valueDay)
  2. Functions:   

        void rankingEnade(int value)

***

4) Braces:
- It must open the keys on the below line:
  1. Conditionals: 
  
    if (valueTotal == valueMonth and valueMonth == valueDay)   
    {   
      // Do Something   
    }
  2. In Functions:   

    type_of_function myFunction(type_of_argument argument)   
    {   
      // Do Something Else   
    }   
  3. In Classes:   
  class SchoolEnade   
  {   
    // To Do   
  }   

***

5) Spacing:
- It must be put a blank (' ') on the following cases:   
  1. Conditionals (after if and between the variables):   
if (schoolBase > schoolCompare)
  2. Functions (between the parameters):   
cleanFields (allFields, personEnterprise)
  3. When you use the character ‘&’ to indicate parameter passing by reference, it must be put ‘&’ along with the variable name:   
void schoolDepartmentRanking (int &referenceVariable)
   4. Comment:   
  1. // This method is responsible to calculate ENADE's grades
  2. /* This method is responsible to show ENADE's grades
with University's Name, University's City and University's State*/
   5. Math Operations:
  1. (value * amount) / (quantityPeople + quantityEmployees)
  2. (“The month value is” + valueMonth);
- It shouldn't put a blank character after Parenthesis or double quotation mark:   
  strWarning = (“Type Again:”);_

***

6) Line break
- There should not be an extra line break between a function declaration and the begining of the code:   
      _if(quantityProduct == quantityStorage)_
      _{_
        _// ToDo_
      _}_
- There should be an extra line break between programming blocks:   
      _for(estado = 0; estado < numeroEstadosPais; estado = estado + 1)_   
      _{_   
         _// ToDo_   
      _}_   

      _for(escola = 0; escola < numeroEscolaEstado; escola = escola + 1)_   
      _{_   
         _// ToDo_   
      _}_   
- There should be a line break between the parameters of the builders:   
      _public Client(String name,_    
                    _String cpf,_    
      	              _String telephone,_    
                    _String age,_     
                    _Address address)_     
      _{_    
          _// Constructor_   
      _}_      
- There should be a line break after the header of a class

          /**********************************************************     
           * File: GestaoEmpresa.java   
           * Purpose: Main menu of the program.    
           **********************************************************/      
           
          public class GestaoEmpresa
          {
             // Class declaration
          }


***

7) Comments:
- Every function must have an explanatory comment block in english starting with ‘/*’ and ending with ‘*/’:   
  1. _/* This function calculates the profit_
_of the month in the sales department */_

- Every block has an explanatory comment
  2. _// This sum calculates the amount of money_

***

8) Header:
- Every file must have a header containing one line with the name of the file and another with the purpose of the file:     
  1. _/************************************************_    
      _* File: JuridicalClient.java_    
      _* Purpose: JuridicalClient class implementation_   
      _*************************************************/_