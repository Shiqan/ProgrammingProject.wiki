# ProgrammingProject
###### Ferron Saan
###### 10386831

> A simple arcade jumper game created with [AndEngine](https://github.com/nicolasgramlich/AndEngine).

### Description
A simple arcade jumper game where the goal is to reach the other side while avoiding obstacles or the red floors. The player will allways move to the right, with only the option to jump. The score will be equal to the x position of the player object. There will be only one life each run. And for now, there will be no upgrades (like boosts, extra points etc). There will be no highscores, only some kind of reward when a level is completed (if possible, with Google Play Game Services). A counter for the number of tries for each level is a possibility when there is still time available.

### Key decisions
* Switching from one AndEngine activity and Scenes to only activities  
 This way is was easier to implement simple buttons and toggles. Also, a levelselector was much easier to create. However, I did regret this decision when implementing Google Services because these services could not be passed to another activity (achievement unlocks would show up in main activity and thus invisible in game activity). It is much easier to use the Google Services with only one activity.

* Removing OptionsScene/OptionsActivity  
I decided to remove the Options and add these to the home screen instead. This way, not everything is tucked away within other activities.

* Minimal API from 8 to 11  
When testing my app on an older device I discoverd an Out of Memory Error. After some investigation I suspect it had something to do with the heap size of my app. I succeeded in reducing the heap with 10 mb by rearranging the atlasses used in ResourceManager. Still, this error occured and I found an option for the manifest: largeHeap="true". This solved the issue but I was forced to switch to 11. Due to time constraints I was not able to test another possible solution, namely changing to a SpriteBatch for my boxes. This should reduce the heap size as well.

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
*** REMOVED *** Settings will be saved in SharedPreferences.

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