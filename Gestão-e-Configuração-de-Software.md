| Data | Versão | Descrição | Autor(es) |
|:----:|:------:|:---------:|:-----:|
|01/09/2017|1.0|Criação do documento|Vinícius|
## Objetivo
Este documento tem como objetivo estabelecer diretivas para a gerência de configuração de software.
## GCS
* Nenhuma pessoa do grupo poderá commitar diretamente na master.
* Para cada história de usuário(US) deve-se abrir uma issue.
* Para cada US deve-se criar uma branch.
* Para cada US realizada deve-se abrir um pull request(PR), que será aceito após revisado por uma pessoa que não mexeu com o código da US em questão.
* Para abrir um pull request, deve-se anteriormente atualizar a master local com a master remota, dar merge da branch em desenvolvimento com a master local. Arrumar os conflitos se houver, assim podendo prosseguir com o PR.

