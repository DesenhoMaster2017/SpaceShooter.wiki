## 1. Criador
O padrão do Criador delega a responsabilidade de se criar instâncias de classes. Aplicar esse padrão corretamente pode reduzir o número de linhas de código escritas e deixar o código mais limpo e fácil de utilizar.
Esse padrão é aplicado uniformemente pelo código, segundo o bom senso e experiência do grupo.

## 2. Alta coesão
Dupla dinâmica do Baixo Acoplamento, um código com Alta Coesão garante que cada classe execute apenas ações intimamente relacionadas, deixando ações menos relacionadas para outras classes se especializarem. Mais comentários em Alta Coesão a seguir...

## 3. Baixo acoplamento
O Baixo Acoplamento facilita a reusabilidade de código, modularizando devidamente a lógica envolvida.

A dupla de Baixo Acoplamento e Alta Coesão é aplicada sempre que possível pelo código inteiro, mas pode-se destacar a classe [Command](https://github.com/DesenhoMaster2017/SpaceShooter/blob/master/DoubleWings/src/commands/Command.java) , que, naturalmente, aplica o GOF Command, especializando e desacoplando intensamente a criação e execução de ações por Sprites do jogo.

Também é aplicado nas classes [GameEntity](https://github.com/DesenhoMaster2017/SpaceShooter/blob/master/DoubleWings/src/entity/GameEntity.java) e [GameScene](https://github.com/DesenhoMaster2017/SpaceShooter/blob/master/DoubleWings/src/scenes/GameScene.java), desacoplando e modularizando suas respectivas subclasses.