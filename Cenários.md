| Data | Versão | Descrição | Autor(es) |
|:----:|:------:|:---------:|:-----:|
|03/09/2017|1.0|Versão inicial do documento|Miguel, Lucas Pereira|
|04/09/2017|1.0|Fazendo Hyperlinks nos Cenários|Miguel, Lucas Pereira|

---

# Cenários

O objetivo dos cenários é descrever, utilizando uma linguagem natural semi-estruturada, situações específicas de uma aplicação de software levando em conta aspectos de usabilidade auxiliando na programação [1]. Os cenários a seguir descrevem situações do jogo [Double Wings: GammaDust](https://github.com/DesenhoMaster2017/SpaceShooter/wiki).

### Cenário 1

| | |
|----|------|
|**Título**|Início do [jogo](#jogo).|
|**Objetivo**|Permitir o [jogador](#jogador) iniciar o [jogo](#jogo).|
|**Contexto**|Início do [jogo](#jogo).|
|**Ator**|[Jogador](#jogador).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**| - |
|**Episódios**|O sistema oferecerá a opção de começar a partida ao [jogador](#jogador).|

### Cenário 2

| | |
|----|------|
|**Título**|Jogar uma [fase](#fase).|
|**Objetivo**|Enfrentar os desafios do [jogo](#jogo).|
|**Contexto**|[Jogador](#jogador) iniciou uma partida.|
|**Ator**|[Jogador](#jogador), [nave do jogador](#nave-do-jogador), [naves inimigas](#nave-inimiga).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**| - |
|**Episódios**|O [jogador](#jogador) fornece inputs para controlar sua [nave](#nave) dentro do [jogo](#jogo), podendo movimentá-la e disparar suas armas. <br/>[Naves inimigas](#nave-inimiga), que se movem e disparam por si, tentarão destruir a [nave do jogador](#nave-do-jogador). <br/>O [jogador](#jogador) tenta sobreviver com sua [nave](#nave) ao ataque das [naves inimigas](#nave-inimiga), destruindo-as e/ou desviando de seus disparos. <br/>O [jogador](#jogador) perde o [jogo](#jogo) se sua [nave](#nave) for destruída.|

### Cenário 3

| | |
|----|------|
|**Título**|Perdendo o [jogo](#jogo).|
|**Objetivo**|Encerrar uma tentativa do [jogador](#jogador) de jogar uma [fase](#fase).|
|**Contexto**|O [jogador](#jogador) iniciou uma partida e, durante a mesma, sua [nave](#nave) foi destruída.|
|**Ator**|[jogador](#jogador), [nave do jogador](#nave-do-jogador), [naves inimigas](#nave-inimiga).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**|[Jogador](#jogador) possui um [continue](#continue).|
|**Episódios**|A [nave do jogador](#nave-do-jogador) é atingida repetida e consecutivamente por disparos de [naves inimigas](#nave-inimiga). <br/>O [campo de força](#campo-de-forca) da [nave do jogador](#nave-do-jogador) é reduzida a zero e então o [jogador](#jogador) é atingido mais uma vez por qualquer disparo [jogador](#jogador). <br/>A [nave do jogador](#nave-do-jogador) é destruída. <br/>O [jogador](#jogador) volta ao menu principal.|

### Cenário 4

| | |
|----|------|
|**Título**|Enfrentar o [chefe](#chefe) da [fase](#fase).|
|**Objetivo**|Derrotar o [chefe](#chefe) da [fase](#fase) para iniciar outra [fase](#fase).|
|**Contexto**|Ao chegar na parte final da partida.|
|**Ator**|[Jogador](#jogador), [chefe](#chefe) da [fase](#fase).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**| - |
|**Episódios**|O [jogador](#jogador), após enfrentar todos os desafios da [fase](#fase), se encontra com o [chefe](#chefe) da [fase](#fase). <br/>O [chefe](#chefe) da [fase](#fase) dispara um padrão de ataques para tentar destruir a [nave do jogador](#nave-do-jogador). <br/>O [jogador](#jogador) deve destruir o [chefe](#chefe). <br/>Ao derrotar o [chefe](#chefe), o [jogador](#jogador) passa para a próxima [fase](#fase).|

### Cenário 5

| | |
|----|------|
|**Título**|Desistir da [fase](#fase).|
|**Objetivo**|Sair da partida em andamento.|
|**Contexto**|O [jogador](#jogador) iniciou uma partida e parou o [jogo](#jogo).|
|**Ator**|[Jogador](#jogador).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**| - |
|**Episódios**|O [jogador](#jogador) está no meio da partida e pressiona o botão de parar o [jogo](#jogo). <br/>Ao parar o [jogo](#jogo), o [jogador](#jogador) é apresentado com as opções de desistir da partida ou continuar. <br/>Se o [jogador](#jogador) escolher desistir da partida ele volta para a tela de início do [jogo](#jogo).|

### Cenário 6

| | |
|----|------|
|**Título**|Gravando a [pontuação](#pontuar).|
|**Objetivo**|Perpetuar a [pontuação](#pontuar) obtida pelo [jogador](#jogador).|
|**Contexto**|O [jogador](#jogador) perdeu o [jogo](#jogo) ou passou de todas as [fases](#fase).|
|**Ator**|[Jogador](#jogador).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**| - |
|**Episódios**|O [jogador](#jogador) é solicitado a gravar sua [pontuação](#pontuar). <br/>O [jogador](#jogador) insere até 3 caracteres para representar sua [pontuação](#pontuar). <br/>A [pontuação](#pontuar) fica gravada na memória do [jogo](#jogo).|

### Cenário 7

| | |
|----|------|
|**Título**|Ver pontuações passadas.|
|**Objetivo**|Verificar pontuações obtidas anteriormente.|
|**Contexto**|O [jogador](#jogador) está no [Menu Principal](#menu-principal) do [jogo](#jogo).|
|**Ator**|[Jogador](#jogador).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**| - |
|**Episódios**|O [jogador](#jogador) seleciona a opção '*Leaderboard*' no [Menu Principal](#menu-principal) do [jogo](#jogo). <br/>Na tela será mostrado um [placar](#placar) com todas as pontuações gravadas anteriormente.|

### Cenário 8

| | |
|----|------|
|**Título**|Parar a partida.|
|**Objetivo**|Suspender a partida em andamento.|
|**Contexto**|O [jogador](#jogador) está jogando em uma [fase](#fase).|
|**Ator**|[Jogador](#jogador).|
|**Recursos**|*Input* do [jogador](#jogador).|
|**Exceção**| - |
|**Episódios**|O [jogador](#jogador) aperta o botão designado para o parar a partida. <br/>O [jogo](#jogo) trava no estado em que estava quando o [jogador](#jogador) apertou o botão. <br/>O [jogador](#jogador) pode apertar o mesmo botão novamente para retornar ao [jogo](#jogo).|

***

# Léxico

### Objetos
1. [Jogo](#jogo)
2. [Jogador](#jogador)
3. [Menu Principal](#menu-principal)
4. [Fase](#fase)
5. [Nave](#nave)
6. [Nave do Jogador](#nave-do-jogador)
7. [Nave Inimiga](#nave-inimiga)
8. [Chefe](#chefe)
9. [Projetil](#projetil)
10. [Campo de Forca](#campo-de-forca)
11. [Pontuacao](#pontuacao)
12. [Placar](#placar)
13. [Vida](#vida)
14. [Continue](#continue)

### Jogo
##### Noção:
* O programa de computador 'Double Wings: GammaDust'
##### Impacto:
* Disponibiliza ações  desafios para o Jogador.


### Jogador
##### Noção:
* Qualquer um que esteja operando o Jogo.
##### Impacto:
* Pode executar todas as ações oferecidas pelo Jogo.

### Menu Principal
##### Noção:
* Tela inicial do Jogo.
##### Impacto:
*  Disponibiliza ao Jogador as opções de Começar Partida, mudar as Configurações ou ver o Placar.

### Partida
##### Noção:
* Uma tentativa do Jogador de Vencer o Jogo.
* Uma Partida começa quando o Jogador Começa uma Partida.
* Uma Partida acaba quando o Jogador Vence o Jogo, Perde o Jogo ou Abandona a Partida.
##### Impacto:
* Quando Começa uma Partida, o Jogador começa a acumular Score.
* Os Aprimoramentos que o Jogador conquistar numa Partida perduram somente durante esta mesma Partida.

### Fase
##### Noção:
* Sucessão de desafios, na forma de Inimigos, a serem enfrentados pelo Jogador durante uma Partida.
* Cada fase é distinta entre si e possui um Chefe no final de seu percurso.
* Uma fase só termina quando o Jogador Derrotar o Chefe.
##### Impacto:
* O Jogador Ganha o Jogo quando derrotar todas as Fases do Jogo.

### Nave
##### Noção:
* Possui uma quantidade limitada de resistência
* Pode ou não possuir um Campo de Força
* Pode ser do Jogador ou Inimiga
##### Impacto:
* Pode se mover nos eixos vertical e horizontal
* Pode disparar projéteis.
* Pode destruir outras Naves e Meteoros.



### Nave do Jogador
##### Noção:
* É controlada pelo Jogador
* Possui Campo de Força
##### Impacto:
* Pode destruir Naves Inimigas
* Pode receber Aprimoramentos

### Nave Inimiga
##### Noção:
* É controlada pelo Jogo.
* Possui vários tipos distintos. Cada tipo de Nave Inimiga possui resistência e padrão de disparo de Projéteis diferentes.
##### Impacto:
* Pode destruir a Nave do Jogador

### Chefe
##### Noção:
* É controlada pelo Jogo.
* Possui mais resistência e causa mais dano que as outras naves.
* Surge no final de cada Fase.
##### Impacto:
* Pode destruir a Nave do Jogador
* Destruir o Chefe encerrará uma Fase.

### Projetil
##### Noção:
* Toda nave dispara um ou mais tipos de Projétil.
##### Impacto:
* Pode causar diferentes quantidades de dano à resistência ou ao Campo de Força das Naves.

### Campo de Forca
##### Noção:
* Possui uma quantidade limitada de resistêcia.
* Regenera resistência lentamente ao longo do tempo, algum tempo após ser atingido.
##### Impacto:
* Protege a resistência da Nave a qual pertence.
* Mesmo após destruído, volta a se regenerar após um certo tempo.

### Pontuacao
##### Noção:
* Contagem numérica baseada nas ações de um Jogador durante uma Partida.
* É atribuída a uma combinação de 3 caracteres, a escolha do Jogador.
##### Impacto:
* Uma Pontuação varia com base no desempenho do Jogador em uma Partida.

### Placar
##### Noção:
* Tabela com todas as dez Pontuações mais altas já alcançadas pelo Jogador.
##### Impacto:
* Uma Pontuação só é gravada no Placar se ultrapassar em valor alguma das Pontuações já gravadas.

### Vida
##### Noção:
* Garante ao Jogador continuar numa Partida.
* Perde-se uma toda vez que a Nave do Jogador for destruída.
* O Jogador Inicia a Partida com 3 Vidas.
##### Impacto:
* Um Jogador sem Vidas Perde o Jogo

### Continue
##### Noção:
* Uma chance que o jogador tem de continuar uma Partida após perder todas as Vidas.
* O Jogador possui 1 Continue em todas as Partidas.
##### Impacto:
* Após usar seu Continue, o Jogador restaura suas 3 vidas.
* Se perder todas as suas vidas sem possuir um Continue, o Jogador automaticamente Perde o Jogo.

## Ações

1. [Comecar Partida](#comecar-partida)
2. [Perder o Jogo](#perder-o-jogo)
3. [Vencer o Jogo](#vencer-o-jogo)
4. [Vencer uma Fase](#vencer-uma-fase)
5. [Derrotar Inimigo](#-derrotar-inimigo)
6. [Derrotar o Chefe](#derrotara-o-chefe)
7. [Restaurar Campo de Forca](#restaurar-campo-de-forca)
8. [Disparar](#disparar)
9. [Levar e Causar Dano](#levar-e-causar-dano)
10. [Perder Vida](#perder-vida)
11. [Usar Continue](#usar-continue)
12. [Pontuar](#pontuar)
13. [Pausar Partida](#pausar-partida)
14. [Retomar Partida](#retomar-partida)
15. [Abandonar Partida](#abandonar-partida)
16. [Gravar pontuacao](#gravar-pontuacao)
17. [Ver Creditos](#ver-creditos)

### Comecar Partida
##### Noção:
* Acontece quando o Jogador escolhe a opção de Começar Partida no Menu Principal.
##### Impacto:
* O Jogador está no começo da primeira Fase.
* O Jogador tem 3 Vidas e o Campo de Força intacto.
* A Nave do Jogador está sem qualquer Aprimoramento

### Perder o Jogo
##### Noção:
* Acontece quando o Jogador perde todas as suas Vidas e não dispõe de nenhum Continue.
##### Impacto:
* O Jogador está na tela de Gravar Pontuação, se tiver superado alguma Pontuação anteriormente gravada.
* Caso já tenha Gravado sua Pontuação, ou não tenha superado nenhuma Pontuação anterior, o Jogador é levado para a tela de Placar
* Após a tela de Placar, o Jogador é levado para o Menu Principal

### Vencer o Jogo
##### Noção:
* Acontece quando o Jogador vence todas as Fases
##### Impacto:
* O Jogador está na tela de Ver Créditos
* Após terminarem os créditos, o Jogador é levado para a tela de Gravar Pontuação, se tiver superado alguma Pontuação anteriormente gravada.
* Caso já tenha Gravado sua Pontuação, ou não tenha superado nenhuma Pontuação anterior, o Jogador é levado para a tela de Placar
* Após a tela de Placar, o Jogador é levado para o Menu Principal

### Vencer uma Fase
##### Noção:
* Acontece quando o Jogador derrota o Chefe de uma Fase.
##### Impacto:
* Se a Fase vencida não for a última Fase, o Jogador está na tela de transição de Fases e então é levado para a próxima fase com seu Campo de Força intacto.
* Se a Fase vencida for a última Fase, o Jogador Vence o Jogo.

### Derrotar Inimigo
##### Noção:
* Acontece quando o Jogador zera a resistência de uma Nave Inimiga, seja por acertar Projéteis ou por se chocar contra o mesmo.
##### Impacto:
* O Jogador Pontua.
* A Nave Inimiga é destruída.

### Derrotar Chefe
##### Noção:
* Acontece quando o Jogador derrota o Chefe no final de uma Fase.
##### Impacto:
* O Jogador Vence a Fase

### Restaurar Campo de Forca
##### Noção:
* O Campo de Força da Nave do Jogador, quando danificado, se recupera lenta e continuamente após um intervalo, até voltar a ficar completamente saudável.
* Qualquer dano recebido pára a restauração do campo de força, resetando o intervalo necessário para começar a se regenerar.
##### Impacto:
* O Jogador deve se tornar mais cauteloso quando seu Campo de Força estiver fraco.
* O Jogador deve evitar levar dano quando o Campo de Força estiver se restaurando.

### Disparar
##### Noção:
* Acontece quando o Jogador ativa as armas da Nave do Jogador, disparando Projéteis.
##### Impacto:
* O Jogador pode Derrotar Inimigos e o Chefe se Disparar contra eles.





### Levar e Causar Dano
##### Noção:
* Acontece quando um Projétil atinge uma Nave, ou a Nave do Jogador se choca contra uma Nave Inimiga, ou um Meteoro atinge a Nave do Jogador.
##### Impacto:
* Naves que receberem dano terão sua Resistência ou Campo de Força reduzidos.
* Uma Nave com a Resistência reduzida a zero ou menos é destruída e Perde uma Vida, se for a Nave do Jogador.

### Perder Vida
##### Noção:
* Acontece quando a Nave do Jogador tem sua resistência reduzida a zero.
##### Impacto:
* Se perder todas as Vidas, o Jogador é solicitado a usar seu Continue, se possuir um. Caso contráro, o Jogador Perde o Jogo.

### Usar Continue
##### Noção:
* Uma chance para o Jogador de continuar a Partida, caso perca todas as suas vidas.
##### Impacto:
* O Jogador volta para o começo da fase com três novas vidas e Campo de Força intacto.
* O Jogador fica sem Continue.
* Se perder as três vidas novamente, irá Perder o Jogo.

### Pontuar
##### Noção:
* Acontece quando o Jogador Derrota um Inimigo ou coleta um Item de Aprimoramento.
##### Impacto:
* O Jogador acumula pontos equivalentes ao feito.

### Pausar Partida
##### Noção:
* Acontece quando o Jogador ativa o comando de Pausar Partida.
* Suspensão da Partida.
##### Impacto:
* A Partida fica suspensa.
* Nenhuma Nave ou qualquer objeto na tela pode se mover ou interagir enquanto o jogo estiver pausado.

### Retomar Partida
##### Noção:
* Pode acontecer quando a Partida está Pausada.
* Retorno ao estado normal da Partida.
##### Impacto:
* A Partida sai de suspensão e todas as interações voltam ao normal.

### Abandona Partida
##### Noção:
* Acontece quando o Jogador fecha o Jogo durante uma Partida.
##### Impacto:
* O progresso da Partida é perdido.

### Gravar Pontuacao
##### Noção:
* Registro para a posteridade da Pontuação obtida pelo Jogador durante uma Partida.
* Caso hajam dez Pontuações na memória do Jogo, apenas uma Pontuação que superer uma das dez já existentes pode ser gravada.
##### Impacto:
* A Pontuação do Jogador fica gravada na memória do Jogo.

### Ver Creditos
##### Noção:
* Exibição dos créditos pelo desenvolvimeno do Jogo.
##### Impacto:
* O Jogador vê quem desenvolveu o Jogo.

***

## Referências

[1] FELICÍSSIMO, Carolina Howard et al. **C&L**: Um Ambiente para Edição e Visualização de Cenários e Léxicos. Disponível em: <http://pes.inf.puc-rio.br/cel/Artigos/C&L.pdf>. Acesso em: 02 set. 2017.