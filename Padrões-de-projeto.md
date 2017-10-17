# 1. Observer
### 1.1 Contexto

O Observer é um padrão de projeto que permite que quando um objeto é modificado, todos os outros objetos interessados sejam notificados por essa mudança e tomem uma ação. No jogo desenvolvido, a interface que mostra informações para jogador está interessada em observar as mudanças que ocorrem com os atributos da nave do jogador e com o escudo da nave. Assim, a interface pode mostrar quais são os valores atualizados dos atributos dos objetos de maneira gráfica.

### 1.2 Diagrama da implementação
[[images/Observer.png]]
### 1.3 Código da implementação
```Java
    public interface GameEntityObserver {
		public void notifyObserver(Object entity);
	}
```
```Java
	public class HUD implements GameEntityObserver{

		private Sprite shieldLifeBar;
		private Sprite shieldLifeBarOrnament;
		private Sprite chancesSimbol;
		private Score scoreText;

		public HUD(){ }

		public void update(){ }

		public void draw(){ }

		public void updateShieldLifeBar(int shieldLife){ }

		//Update player chances on HUD
		public void updateChances(int playerChances){ }

		//Update player score on HUD
		public void updateScore(int score){ }

		//Take action depending of the game entity 
		@Override
		public void notifyObserver(Object entity) {
			if (entity instanceof Shield) {
				//System.out.println("HUD log: Shield class indentified.");
				Shield shield = (Shield) entity;
				updateShieldLifeBar(shield.getLife());
				
			} else if (entity instanceof Player){
				//System.out.println("HUD log: Player class indentified.");
				Player player = (Player) entity;
				updateChances(player.getChances());
				updateScore(player.getScore());
				
			} else {
				System.out.println("HUD log: No class identified.");
			}	
		}
	}
```
```Java
	public class GameEntity extends Sprite {

		public String name;
		protected int life = 1;
		private boolean isDead = false;
		public Double velx = 0.0;
		public Double vely = 0.0;
		private GameEntityObserver observer;
		
		private double entityLimit = 1000; // Kill entity after leaving bounds
		
		public GameEntity(String fileName) { }
		
		public GameEntity(String fileName, int life) { }

	  	//Life getter and setter
		public int getLife() { }
		
		public void setLife(int newLife){ }

		//Observer getter and setter
		public int getObserver() { }
		
		public void setObserver(int newObserver){ }
		
		@Override
		public void update(){ }
		
		//Trigger an event when contact happens
		public void didContact(GameEntity entity) { }
		
		public void receiveDamage(int damage){ }
		
		protected void die(){ }
		
		public void destroy(){ }

		public void reborn(){ }
	}
```

# 2. Command
### 2.1 Contexto
O padrão Command traz alta coesão e desacoplamento para a execução de ações específicas no código, modularizando e, portanto, desacoplando a invocação dessas ações. Este padrão é muito bem aproveitado para jogos, visto que diversos atores podem executar ações similares e scripts podem ser criados para predeterminar o comportamento desses atores.
### 2.2 Diagrama da implementação
[[/images/Command.png]]
### 2.3 Código da implementação

```Java
public interface Command {
	public boolean execute(Sprite actor);
}
```

```Java
public class MoveCommand implements Command {
	/**
	 * The distance yet to be traveled by the actor of this command.
	 * */
	private double distanceToGo = 50;
	private CommandDirection direction;
	
	/**
	 * 
	 * @param direction specifying the direction to move the actor.
	 */
	
	public MoveCommand(CommandDirection direction) {
		this.direction = type;
	}
	
	/**
	 * Move an actor by `distanceToGo` pixels in the command direction. Must be called inside the update() method to work properly.
	 * @param actor the actor to be moved by the command.
	 * @return true if movement is completed, false otherwise. 
	 * */
	public boolean execute(Sprite actor) {
		if (this.distanceToGo > 0) {
			moveActor(actor);
			this.distanceToGo -= 1;
			return false;
		} else {
			return true;
		}
	}
	
	
	/**
	 * Define how the actor will be moved in each call to this command.
	 * @param actor the actor to be moved by the command. 
	 * */
	private void moveActor(Sprite actor) {
		switch(this.direction) {
		case LEFT:
			actor.x -= 1;
			break;
		case DOWN:
			actor.y += 1;
			break;
		case RIGHT:
			actor.x += 1;
			break;
		case UP:
			actor.y -= 1;
			break;
		}
	}
}

```

```Java
public enum CommandDirection {
	LEFT, DOWN, RIGHT, UP;
}
```