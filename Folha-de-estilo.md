## Nomes - atributos, variáveis, métodos, classes e constantes
Cada variável deve ter o seu nome em inglês;  
Cada branch, commit e issue deve ser escrito em inglês;  
O nome da variável deve ser escrito seguindo o padrão “camelCase”, com nomes significativos.  
Exemplo:

          float thisIsAVariable;
O nome dos métodos deve ser escrito seguindo o padrão “camelCase”, com nomes significativos.  
Exemplo:

          void methodOne();
O nome da classe deve seguir o padrão "camelCase".  
Exemplo:

          class MyClass;
O nome de constantes deve ser escrito com letras maiúsculas, separando as palavras com ‘_’.  
Exemplo:

          const int NUMBER_PEOPLE;


##  Notação para strings:
Deve ser usada com aspas duplas ("") ao invés de aspas simples ('') em todos os casos possíveis.  
Exemplo:

          askClientName = "Writes client's name: ";


## Uso de parênteses:
Deve ser utilizado seguindo esses casos.  
Exemplos:  
* Condicionais:

          if (valueTotal == valueMonth && valueMonth == valueDay)
* Métodos:

          void rankingSchool(int value)


## Uso de chaves:
Deve abrir a chave na mesma linha, com um espaço simples.  
Exemplos:
* Condicionais:

          if (valueTotal == valueMonth and valueMonth == valueDay) {
            // Do Something
          }
* Métodos:

          float calculatesProfit(int days) {
            // Do Something Else
          }
* Classes:

          class SchoolEnade {
            // To Do
          }

## Tamanho da linha e indentação:
Evite linhas maiores do que 120 caracteres;  
Quando uma declaração não preencher em uma única linha, pode ser necessário quebrá-la;  
Indentar com 4 espaços simples. Seja consistente. Não indente com a tecla TAB — sua indentação pode ficar muito larga e fora dos padrões.  
Exemplo:  


          if (personAge < 18 && // There is more than 80 characters here
              personVip == NULL )

## Espaçamento:
Deve ser colocado um espaço em branco (' ') nos seguintes casos.  
Exemplos:
  * Condicionais (depois do if e entre as variáveis):

          if (schoolBase > schoolCompare)
  * Métodos (entre os parâmetros):

          cleanFields(allFields, personEnterprise)
  * Comentários:  
  
       Comentário com 1 linha:

                // This method is responsible to calculate ENADE's grades

       Comentário com mais de 1 linha:

                /* This method is responsible to show ENADE's grades
                 * with University's Name, University's City and
                 * University's State */

  * Operações matemáticas:

         (valueMonth * amountMonth) / (quantityEmployees)
         (“The month value is” + valueMonth);

  * Não deve existir um espaço em branco depois de parênteses ou aspas duplas:

            strWarning = (“Type Again:”);


## Quebra de linha
Não deve haver uma linha extra entre uma declaração de função e o início do código..  
Exemplos:

            if(quantityProduct == quantityStorage) {
               // ToDo
            }
Deve haver uma quebra de linha entre blocos de programação:

            for(state = 0; state < numberStateCountry; state = state + 1) {
                // ToDo
            }

            for(school = 0; school < numberSchoolState; school = school + 1) {
               // ToDo
            }
Deve haver uma quebra de linha entre os parâmetros dos construtores:

            public Client(String name,
                          String cpf,
                          String telephone,
                          String age,
                          Address address) {
               // Constructor
            }
Deve haver uma quebra de linha após o cabeçalho de uma classe

          /**********************************************************
           * File: GestaoEmpresa.java
           * Purpose: Main menu of the program.
           **********************************************************/

          public class ManagementEmpress {
             // Class declaration
          }



## Comentários:
Cada função deve ter um bloco de comentários explicativo em inglês começando com /* e terminando com */.    
Exemplos:

            /* This function calculates the profit
             * of the month in the sales department */
Cada bloco tem um comentário explicativo

            // This sum calculates the amount of money spent on a given time period


## Cabeçalho:
Cada arquivo deve ter um cabeçalho contendo uma linha com o nome do arquivo e outro com a finalidade do arquivo.    
Exemplo:

             /************************************************
              * File: JuridicalClient.java
              * Purpose: JuridicalClient class implementation.
              *************************************************/

## Manipulação de exceções:
O tratamento de exceção segue o mesmo padrão já apresentado aqui para a condicional if.  
O catch começará após um espaço simples na mesma linha ao qual a chave do try fecha.  
Exemplo:


          Try {
              newPhrase = phrase.toUpperCase();
          } catch(NullPointerException e) // CATCH OF THE POSSIBLE EXCEPTION. {
          // Exception handling
              System.out.println("The initial phrase is null, it was assigned a default value");
              phrase = "empty phrase";
              newPhrase = phrase.toUpperCase();
            }
