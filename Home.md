# Welcome to the GestaoEmpresa wiki!
## Group 4

### Class division during activities between group members

**Packages of classes:**

First:         
* _Cliente -> Client_    
* _ClienteFísico -> PhysicalClient_    
* _ClienteJurídico -> JuridicalClient_   
* _Endereco -> Address_    
* _Funcionario -> Employee_   
* _ControleCliente -> ClientController_    
* _ControleFuncionário -> EmployeeController_     
* _GestaoEmpresa -> EnterpriseManagement_     
* _TelaContatos -> ContactView_     
    
Second:    
* _Compra -> Purhcase_    
* _Venda -> Sale_    
* _Transacao -> Transaction_    
* _ControleTransacao -> TransactionController_    
* _TelaHistoricoVendaCompra -> SalePurchaseHistoricView_    
* _TelaVendaCompra -> SalePurchaseView_    
    
Third:    
* _Fornecedor -> Supplier_    
* _FornecedorFisico -> PhysicalSupplier_    
* _FornecedorJuridico -> JuridicalSupplier_        
* _ControleFornecedor -> SupplierController_    
* _TelaDadosContatos -> ContactDataView_    
* _TelaEstoque -> StockView_    

Forth:    
* _Produto -> Product_    
* _Despesa -> Expense_    
* _ControleEstoque -> StockController_    
* _ControleDespesa -> ExpenseController_    
* _TelaDadosDespesas -> ExpenseDataView_    
* _TelaDadosProdutos -> ProductDataView_    
* _TelaDespesas -> ExpenseView_    

**Activities:**    

First to Forth Activity:    
* Eduardo: First Package    
* Henrique: Second Package    
* Matheus: Third Package
* Omar: Forth Package

Fifth Activivy:
* Eduardo: Second Package
* Henrique: Forth Package
* Matheus: Forth Package
* Omar: Third Package


***


### Stylesheet and design document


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

          float calculatesProfit(int days)   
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

          cleanFields(allFields, personEnterprise)
  3. When you use the character ‘&’ to indicate parameter passing by reference, it must be put ‘&’ along with the variable name:   

          void schoolDepartmentRanking(int &referenceVariable)
   4. Comment:     
  
       1. One line comment:   

                // This method is responsible to calculate ENADE's grades   
       2. More than one line comment:   

                /* This method is responsible to show ENADE's grades   
                 * with University's Name, University's City and    
                 * University's State */   
   5. Math Operations:

            1. (valueMonth * amountMonth) / (quantityEmployees)
            2. (“The month value is” + valueMonth);

- It must not exist a blank character after parenthesis or double quotation mark:  
 
            strWarning = (“Type Again:”);

***

6) Line break
- There should not be an extra line break between a function declaration and the begining of the code:   

            if(quantityProduct == quantityStorage)
            {
               // ToDo
            }
- There should be an extra line break between programming blocks:   

            for(estado = 0; estado < numeroEstadosPais; estado = estado + 1)  
            {   
                // ToDo   
            }    

            for(escola = 0; escola < numeroEscolaEstado; escola = escola + 1)    
            {   
               // ToDo   
            }
- There should be a line break between the parameters of the builders:  
 
            public Client(String name,   
                          String cpf,
      	                  String telephone,    
                          String age,     
                          Address address)     
            { 
               // Constructor
            }      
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

            /* This function calculates the profit
             * of the month in the sales department */
- Every block has an explanatory comment

            // This sum calculates the amount of money spent on a given time period

***

8) Header:
- Every file must have a header containing one line with the name of the file and another with the purpose of the file:     

             /************************************************
              * File: JuridicalClient.java    
              * Purpose: JuridicalClient class implementation.   
              *************************************************/