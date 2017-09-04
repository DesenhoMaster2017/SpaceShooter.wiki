## Objetos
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
