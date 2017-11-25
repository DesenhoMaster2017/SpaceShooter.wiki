## Stand-alone

O Framework atua como uma solução autossuficiente que não depende de terceiros uma vez que não é proposta uma comunicação com agentes externos. A vantgem desse estilo arquitetural é a simplicidade, o que torna o Framework mais acessível. Por outro lado, esse simplicidade limita a arquitetura que dificulta a produção de jogos que podem se comunicar com terceiros.

## Spots

### Frozen Spots
A parte da framework que não foi projetada para adaptação definido a arquitetura geral de um sistema e seus componentes básicos.

* GameController: Responsável por controlar a transição das cenas do jogo;

* GameWorld: Responsável por analizar as colisões que ocorrem na cena e gerenciar as pools de Game Entities;

* GameEvolver: Controla os eventos que ocorrem com a progreção do jogo;

* Behavior: Define o comportamento do inimigo a partir de um script;

* Observer: Responsável por observar alguma classe e toma ação se ocorrer alguma atualização dessa classe em específico.

* Scenes (Herança e implementação): Ranking, menus, etc. A framework possui um gerenciamento de cenas para organizar o andamento do jogo. As cenas são gerenciadas pela GameController. A GameScene, classe abstrata, é passível de herança para implementação;

### Hot Spots
Hot spots são partes do código que comunicam as funções internas da framework com aplicações externas. 

* Events (Composição + Interface): Eventos do jogo. A framework possui um gerenciamento de eventos do jogo, podem ser adicionados novos eventos dinamicamente. Mas a implementação do gerenciamento de eventos é encapsulada. É aberto uma interface para callback do disparo dos evento.

* Banco de dados: Persistência dos dados do jogo;

* Game Entity (Herança): Entidade básica do jogo;

* Player (Herança): Entidade que lida com inputs;

* HUD: Mostra as informações do jogo pro jogador;

* Pool (Herança e implementação): Gerência reciclagem dos objetos;

* Ilustração no diagrama: O diagrama de classe abaixo ilustra os Hot-Spots em vermelho e os Frozen-Spots em azul.