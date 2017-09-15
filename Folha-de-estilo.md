## Names - attributes, variables, methods, class and constants
Every variable must have their names in english;  
Every branch, commit and issue must be written in english;  
The variable names must be written on “camelCase” rule, with significant names.  
Example:

          float thisIsAVariable;
The function names must be written on “camelCase” rule, with significant names.  
Example:

          void methodOne();
The class names must follow the CamelCase rule.  
Example:

          class MyClass;
The constant names must be written with capital letters, separating the words with ‘_’.  
Example:

          const int NUMBER_PEOPLE;


##  Notation to strings:
It must be used double quotation mark ("") instead of single quotation mark ('') in all possible cases.  
Example:

          askClientName = "Writes client's name: ";


## Use of parentheses:
It must be used on the following cases.  
Examples:  
* Conditionals:

          if (valueTotal == valueMonth && valueMonth == valueDay)
* Functions:

          void rankingSchool(int value)


## Use of braces:
It must open the keys on the below line.  
Examples:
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

## Line​ ​length and identation:
Avoid lines longer than 120 characters;  
When a statement won't fill in a single line, it may be necessary to break it;  
Indent with 4 spaces — pick one and stick with it. Be consistent. Do not indent with the TAB key — your indents will generally be way too wide.  
Example:  


          if (personAge < 18 && // There is more than 80 characters here
              personVip == NULL )

## Spacing:
It must be put a blank (' ') on the following cases.  
Examples:
  * Conditionals (after if and between the variables):

          if (schoolBase > schoolCompare)
  * Functions (between the parameters):

          cleanFields(allFields, personEnterprise)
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

  * It must not exist a blank character after parenthesis or double quotation mark:

            strWarning = (“Type Again:”);


## Line break
There should not be an extra line break between a function declaration and the begining of the code.  
Examples:

            if(quantityProduct == quantityStorage) {
               // ToDo
            }
There should be an extra line break between programming blocks:

            for(state = 0; state < numberStateCountry; state = state + 1) {
                // ToDo
            }

            for(school = 0; school < numberSchoolState; school = school + 1) {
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

          public class ManagementEmpress {
             // Class declaration
          }



## Comments:
Every function must have an explanatory comment block in english starting with ‘/*’ and ending with ‘*/’.    
Examples:

            /* This function calculates the profit
             * of the month in the sales department */
Every block has an explanatory comment

            // This sum calculates the amount of money spent on a given time period


## Header:
Every file must have a header containing one line with the name of the file and another with the purpose of the file.    
Example:

             /************************************************
              * File: JuridicalClient.java
              * Purpose: JuridicalClient class implementation.
              *************************************************/

## Exception handling:
The exception handling follows the same pattern already presented here for conditional if.  
The catch will begin after a simple space in the same line to which the try key closes.  
Example:


          Try {
              newPhrase = phrase.toUpperCase();
          } catch(NullPointerException e) // CATCH OF THE POSSIBLE EXCEPTION. {
          // Exception handling
              System.out.println("The initial phrase is null, it was assigned a default value");
              phrase = "empty phrase";
              newPhrase = phrase.toUpperCase();
            }


