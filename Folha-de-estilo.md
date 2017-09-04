## Names - attributes, variables, methods, class and constants
Every variable must have their names in english;  
Every branch, commit and issue must be written in english;  
The variable names must be written on “mixedCase” rule, with significant names:

          float thisIsAVariable;
The function names must be written on “mixedCase” rule, with significant names:

          void methodOne();
The class names must follow the CamelCase rule:

          class MyClass;
The constant names must be written with capital letters, separating the words with ‘_’:

          const int NUMBER_PEOPLE;


##  Notation to strings::
It must be used double quotation mark ("") instead of single quotation mark ('') in all possible cases:

          askClientName = "Writes client's name: ";


## Use of parentheses:
It must be used on the following cases:  
* Conditionals:

          if (valueTotal == valueMonth && valueMonth == valueDay)
* Functions:

          void rankingEnade(int value)


## Use of braces:
It must open the keys on the below line:
* Conditionals:

          if (valueTotal == valueMonth and valueMonth == valueDay) {
            // Do Something
          }
* Functions:

          float calculatesProfit(int days) {
            // Do Something Else
          }
* Classes:

          class SchoolEnade {
            // To Do
          }

## Line​ ​Length and identation:
Avoid lines longer than 120 characters;  
When a statement won't fill in a single line, it may be necessary to break it;  
Indent with 4 spaces — pick one and stick with it. Be consistent. Do not indent with the TAB key — your indents will generally be way too wide.  
Example:


          if (personAge < 18 && // There is more than 80 characters here
              personVip == NULL )

## Spacing:
It must be put a blank (' ') on the following cases:
  * Conditionals (after if and between the variables):

          if (schoolBase > schoolCompare)
  * Functions (between the parameters):

          cleanFields(allFields, personEnterprise)
  * When you use the character ‘&’ to indicate parameter passing by reference, it must be put ‘&’ along with the variable name:

          void schoolDepartmentRanking(int &referenceVariable)
  * Comment:

       One line comment:

                // This method is responsible to calculate ENADE's grades

       More than one line comment:

                /* This method is responsible to show ENADE's grades
                 * with University's Name, University's City and
                 * University's State */

  * Math Operations:

         (valueMonth * amountMonth) / (quantityEmployees)
         (“The month value is” + valueMonth);

It must not exist a blank character after parenthesis or double quotation mark:

            strWarning = (“Type Again:”);


### Line break
There should not be an extra line break between a function declaration and the begining of the code:

            if(quantityProduct == quantityStorage) {
               // ToDo
            }
There should be an extra line break between programming blocks:

            for(estado = 0; estado < numeroEstadosPais; estado = estado + 1) {
                // ToDo
            }

            for(escola = 0; escola < numeroEscolaEstado; escola = escola + 1) {
               // ToDo
            }
There should be a line break between the parameters of the builders:

            public Client(String name,
                          String cpf,
                          String telephone,
                          String age,
                          Address address) {
               // Constructor
            }
There should be a line break after the header of a class

          /**********************************************************
           * File: GestaoEmpresa.java
           * Purpose: Main menu of the program.
           **********************************************************/

          public class GestaoEmpresa {
             // Class declaration
          }



### Comments:
Every function must have an explanatory comment block in english starting with ‘/*’ and ending with ‘*/’:

            /* This function calculates the profit
             * of the month in the sales department */
Every block has an explanatory comment

            // This sum calculates the amount of money spent on a given time period


### Header:
Every file must have a header containing one line with the name of the file and another with the purpose of the file:

             /************************************************
              * File: JuridicalClient.java
              * Purpose: JuridicalClient class implementation.
              *************************************************/

### Exception handling:
The exception handling follows the same pattern already presented here for conditional if:.
The catch will begin after a simple space in the same line to which the try key closes.

Example:


          Try {
              newPhrase = phrase.toUpperCase();
          } catch(NullPointerException e) // CATCH OF THE POSSIBLE EXCEPTION. {
          // Exception handling
              System.out.println("The initial phrase is null, so as to solve the problem, it was assigned a            default value. ");
              phrase = "empty phrase";
              newPhrase = phrase.toUpperCase();
            }
