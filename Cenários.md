### Histórico de Revisões

| Data | Versão | Descrição | Autor(es) |
|:----:|:------:|:---------:|:-----:|
|02/09/2017|1.0|Versão inicial do documento|Lucas Pereira, Miguel Nery|

---

O objetivo dos cenários é descrever, utilizando uma linguagem natural semi-estruturada, situações específicas de uma aplicação de software levando em conta aspectos de usabilidade auxiliando na programação [1]. Os cenários a seguir descrevem situações do jogo [Double Wings: GammaDust](https://github.com/DesenhoMaster2017/SpaceShooter/wiki).

### Cenário 1

| | |
|----|------|
|**Título**|Início do jogo.|
|**Objetivo**|Permitir o jogador iniciar o jogo.|
|**Contexto**|Início do jogo.|
|**Ator**|Jogador.|
|**Recursos**|*Input* do jogador.|
|**Exceção**| - |
|**Episódios**|O sistema oferecerá a opção de começar a partida ao jogador.|

### Cenário 2

| | |
|----|------|
|**Título**|Jogar uma fase.|
|**Objetivo**|Enfrentar os desafios do jogo.|
|**Contexto**|Jogador iniciou uma partida.|
|**Ator**|Jogador, nave do jogador, naves inimigas.|
|**Recursos**|*Input* do jogador.|
|**Exceção**| - |
|**Episódios**|O jogador fornece inputs para controlar sua nave dentro do jogo, podendo movimentá-la e disparar suas armas. <br/>Naves inimigas, que se movem e disparam por si, tentarão destruir a nave do jogador. <br/>O jogador tenta sobreviver com sua nave ao ataque das naves inimigas, destruindo-as e/ou desviando de seus disparos. <br/>O jogador perde o jogo se sua nave for destruída.|

### Cenário 3

| | |
|----|------|
|**Título**|Perdendo o jogo.|
|**Objetivo**|Encerrar uma tentativa do jogador de jogar uma fase.|
|**Contexto**|O jogador iniciou uma partida e, durante a mesma, sua nave foi destruída.|
|**Ator**|Jogador, nave do jogador, naves inimigas.|
|**Recursos**|*Input* do jogador.|
|**Exceção**|Jogador possui um *continue*.|
|**Episódios**|A nave do jogador é atingida repetida e consecutivamente por disparos de naves inimigas. <br/>O campo de força da nave do jogador é reduzida a zero e então o jogador é atingido mais uma vez por qualquer disparo jogador. <br/>A nave do jogador é destruída. <br/>O jogador volta ao menu principal.|

### Cenário 4

| | |
|----|------|
|**Título**|Enfrentar o chefe da fase.|
|**Objetivo**|Derrotar o chefe da fase para iniciar outra fase.|
|**Contexto**|Ao chegar na parte final da partida.|
|**Ator**|Jogador, chefe da fase.|
|**Recursos**|*Input* do jogador.|
|**Exceção**| - |
|**Episódios**|O jogador, após enfrentar todos os desafios da fase, se encontra com o chefe da fase. <br/>O chefe da fase dispara um padrão de ataques para tentar destruir a nave do jogador. <br/>O jogador deve destruir o chefe. <br/>Ao derrotar o chefe, o jogador passa para a próxima fase.|

### Cenário 5

| | |
|----|------|
|**Título**|Desistir da fase.|
|**Objetivo**|Sair da partida em andamento.|
|**Contexto**|O jogador iniciou uma partida e parou o jogo.|
|**Ator**|Jogador.|
|**Recursos**|*Input* do jogador.|
|**Exceção**| - |
|**Episódios**|O jogador está no meio da partida e pressiona o botão de parar o jogo. <br/>Ao parar o jogo, o jogador é apresentado com as opções de desistir da partida ou continuar. <br/>Se o jogador escolher desistir da partida ele volta para a tela de início do jogo.|

### Cenário 6

| | |
|----|------|
|**Título**|Gravando a pontuação.|
|**Objetivo**|Perpetuar a pontuação obtida pelo jogador.|
|**Contexto**|O jogador perdeu o jogo ou passou de todas as fases.|
|**Ator**|Jogador.|
|**Recursos**|*Input* do jogador.|
|**Exceção**| - |
|**Episódios**|O jogador é solicitado a gravar sua pontuação. <br/>O jogador insere até 3 caracteres para representar sua pontuação. <br/>A pontuação fica gravada na memória do jogo.|

### Cenário 7

| | |
|----|------|
|**Título**|Ver pontuações passadas.|
|**Objetivo**|Verificar pontuações obtidas anteriormente.|
|**Contexto**|O jogador está no menu principal do jogo.|
|**Ator**|Jogador.|
|**Recursos**|*Input* do jogador.|
|**Exceção**| - |
|**Episódios**|O jogador seleciona a opção '*Leaderboard*' no Menu Principal do jogo. <br/>Na tela será mostrado um placar com todas as pontuações gravadas anteriormente.|

### Cenário 8

| | |
|----|------|
|**Título**|Parar a partida.|
|**Objetivo**|Suspender a partida em andamento.|
|**Contexto**|O jogador está jogando em uma fase.|
|**Ator**|Jogador.|
|**Recursos**|*Input* do jogador.|
|**Exceção**| - |
|**Episódios**|O jogador aperta o botão designado para o parar a partida. <br/>O jogo trava no estado em que estava quando o jogador apertou o botão. <br/>O jogador pode apertar o mesmo botão novamente para retornar ao jogo.|

***

### Referências

[1] FELICÍSSIMO, Carolina Howard et al. **C&L**: Um Ambiente para Edição e Visualização de Cenários e Léxicos. Disponível em: <http://pes.inf.puc-rio.br/cel/Artigos/C&L.pdf>. Acesso em: 02 set. 2017.