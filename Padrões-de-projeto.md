## Observer
Diagrama:
[[images/Observer.png]]  
Código:

    public interface GameEntityObserver {
		public void notifyObserver(Object entity);
	}
---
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

		

Grasp:
* tipo

## Command
Diagrama:
Código:
Grasp:
