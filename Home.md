# ProgrammingProject
###### Ferron Saan
###### 10386831

> A simple arcade jumper game created with [AndEngine](https://github.com/nicolasgramlich/AndEngine).

### Description
A simple arcade jumper game where the goal is to reach the other side while avoiding obstacles or the red floors. The player will allways move to the right, with only the option to jump. The score will be equal to the x position of the player object. There will be only one life each run. And for now, there will be no upgrades (like boosts, extra points etc). There will be no highscores, only some kind of reward when a level is completed (if possible, with Google Play Game Services). A counter for the number of tries for each level is a possibility when there is still time available.

### Minimum viable product
The minimum viable product should consist of a MenuScene, a GameScene with at least one level, an OptionsScene and a StatsScene. When possible a level selector could be included for more levels and integration with the Google Play Game Services. A counter for the number of tries for each level is another potential feature to be implemented.

### Preliminary sketch
_Switched from scenes and one activity (BaseGameActivity) to multiple Actvitities for the sake of simplicity.
Every Scene below is now a Activity._
##### Overview
![overview](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/overview.PNG)

##### Scenes
![MenuScene](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/MenuScene.PNG)

![GameScene](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/StatsScene.PNG)  
Stats will be saved in SharedPreferences.

![OptionsScene](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/OptionsScene.PNG)  
Settings will be saved in SharedPreferences.

![GameScene](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/GameScene.PNG)

![GameScene](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/GameScene_paused.PNG)  
A layer will appear when the pause button is pressed within the GameScene, pausing the engine and presenting two buttons.

![GameScene](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/GameScene_gameover.PNG)  
When the player dies a layer will appear showing the GameScene in the background and presenting the percentage of completion next to two buttons.

![GameScene](https://raw.githubusercontent.com/Shiqan/ProgrammingProject/master/doc/GameScene_completed.PNG)  
When the game is completed, a layer will appear showing 100% is reached.

### Decomposing the problem
The application can be decomposed into three main parts:
* ResourceManager (handling loading/unloading of the resources like images, sounds, fonts etc).
* ~~SceneManager (handling switching of scenes).~~
* ~~Scenes (MenuScene, OptionsScene, StatsScene and GameScene).~~
* Activities (MainActivity, OptionsActivity, StatsActivity and GameActivity).

The GameActivity can also be decomposed into three main parts:
* PhysicsWorld
* Player
* GameObjects

The player and the different GameObjects will be loaded into the physicsworld where the physics of this world will be applied (like gravity). 

### APIs
* AndEngine GLES 2 branch and the AndEnginePhysicsBox2DExtension.
* (Google Play Game Services)

### Potential problems
A potential issue is the limited documentation of AndEngine.

### Similar applications
* [The impossible game](http://flukedude.com/theimpossiblegame/)
* [Geometry Dash](https://play.google.com/store/apps/details?id=com.robtopx.geometryjump&hl=nl)