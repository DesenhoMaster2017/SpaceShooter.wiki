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
# 3. Template Method
### 3.1 Contexto

O Template Method é usado quando existe uma ordem de oprações bem defininas para serem executadas, mas o comportamento dessas operações variam dependendo da aboradagem utilizada. As cenas do jogo sempre têm uma configuração inicial que usa os mesmos métodos em uma ordem pré-determinada. Essa caracteristica se encaixa com a filosofia do Template Method.

### 3.2 Diagrama da implementação
#### 3.2.1 Padrão original

[[images/Template_Method_original.png]]

#### 3.2.2 Adaptação

Houve uma adapatação desse padrão de projeto, pois foram adicionados outros métodos nas classes além dos métodos que são chamados pelo Template Method. Isso se deve ao fato de cada cena do jogo precisar possuir métodos individuais para seu comportamento.
[[images/Template_Method.png]]

### 3.3 Código da implementação

	public abstract class GameScene {
		
		protected GameController game;
		protected Keyboard keyboard; 
		
		public abstract void update();
		
		public void configure(GameController game){
			this.game = game;
			this.keyboard = game.keyboard;
			
			System.out.println("keyboard: " + keyboard);
			
			initialSetup();
			viewSetup();
		}
			
		protected abstract void initialSetup();
		protected abstract void viewSetup();
		
		public void destroy(){
			this.game = null;
			this.keyboard = null;
		}
		
	}

---

	public class GameOver extends GameScene implements CountDownTimerEnds {
			
		// Sprite on scene
		private GameImage background;
		private Sprite gameOver;
		
		@Override
		public void initialSetup() { }

		@Override
		protected void viewSetup() { }
		
		//Time wait to transit between scene
		public void timeWait(){ }
		
		//Update image Sprite on Screen
		public void update() { }
		
		//Method to return to main Menu
		@Override
		public void terminate() { }
		
		@Override
		public void updateImageForIndex(int index) { }

	}

---

	public class MenuScene extends GameScene {
		//GameScene constants
		private static final int DISTANCE_TITLE_BUTTON = WindowConstants.HEIGHT/24;
		private static final int DISTANCE_BETWEEN_BUTTONS = WindowConstants.HEIGHT/48;
		private static GameScene firstLevel;
		
		private OptionMenu selectedMenuOption = OptionMenu.Start_Game;//Define initial menu option
		
		// Sprites on scene
		private GameImage background;
		private Sprite title;
		private Sprite arrow;
		private ArrayList<Sprite> buttons = new ArrayList<Sprite>();
		
		@Override
		protected void initialSetup(){ }
		
		@Override
		protected void viewSetup(){ }
		
		//Add buttons to array
		private void appendButtons() { }
		
		//Check keyboard and update Menu option
		private void checkMenuOption() { }
		
		private void moveArrow() { }
		
		//Draw scene elements
		private void draw() { }
		
		public GameScene firstStage(){ }
		
		//Check keyboard enter and dispatch new scene
		private void checkButtonSelection(){ }
		
		public void update(){ }
	}

# 4. State
### 4.1 Contexto

Esse padrão é utilizado para encapsular estados de um determinado sistema. No contexto do jogo existem os estados de Boss Fight, Bullet Hell e Game Obstacles.

### 4.2 Diagrama da implementação

[[images/State.png]]


