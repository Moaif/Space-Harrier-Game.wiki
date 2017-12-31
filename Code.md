In this section I'm going to explain more details about code

The proyect  starts with a class Module.h which is used as interface for all the rest of modules in the proyect, beeing able with this structure to have a common:
* Enable()
* Disable()
* Init()
* Start()
* Restart()
* PreUpdate()
* Update()
* PostUpdate()
* CleanUp() 

Functions to call from each module in a row from the list of modules which is stored in the Application class. This class Application will serve as a global access to all modules. Finally we have the Main script,which is the responsable to keep all things working, it starts the application with all the modules, and mantains the code flow working, until it ends, or and unespected error happends.

Also I have some aditional classes/scripts for configuration(Global.h/cpp), and utility as Animation.h, Point.h, Font.h/cpp, etc...

## List of Modules

### Module Audio
On this module we manage all audio from the game, leaving some public function to loadFX, playFx or play/stop Music.

### Module Collision
This module manage all collision on the game. Thanks that all object in the game are child of the GameObject.h which contains a callback method which shall be notified when that object collides with another is an easy task. This module leaves public just a method to add Collider.

### Module Enemy
This module stores prototypes of all enemies on the game, in order to instantiate them when requested. Also it manage all enemies calls behaviour, which means, the module  makes the calls from the Enemy.h interface over all the enemies that are actually in the game(which are stored into a list in this module). With this call structure, the module manage all enemies, but each one of them do whatever the specific enemy should do from their own script which inherits from Enemy.h interface. This module leaves a public method to get enemies by id, and a method to instantiate them.

### Module Fade to Black
This module is used to transition from one scene to other, fading the screen to black, meanwhile the modules are switching. This module leaves a public method to fade from one module to another.

### Module Floor
This module manage the floor, interBackground and background painting and movement. For this tasks it leaves public 3 methods, one for each element.

### Module Font
This module manage all fonts in the game, and it has a message cache that stores temporaly textures with certain text messages made with a specific font. This module leaves a public method to get a font reference by id, a method to release the font reference, and a method to get a message texture.

### Module Input
This module manage all inputs in the game, and leaves public methods to verify if a certain input has been detected.

### Module Particles
This module manage and store all particles in the game, as the [Module Enemy](https://github.com/Moaif/Space-Harrier-Game/wiki/Code#module-enemy) it stores the prototypes of particles in order to instantiate them, in this case we have Particle.h as interface. This module leaves a public just method to instantiate particles.

### Module Render
This module is in charge of printing all the graphics, it contains all methods that allows other modules to print into the screen. It contains a deep bufer in order to print based on z deep and don't overlap in the wrong way. This module leaves some methods to print, like one that prints directly a text message, or another that adds the message graphic into the bufffer to be printed in order. The same happends with sprites.

### Module Shadow
This module just offer a method to set a shadow in a certain position.

### Module Textures
This module allow us to load textures from images, and unload them.

### Module Time
This module manage the delta time, in order not to be frame-dependent, we use this delta time to made the game run in the same way in a computer than in a toaster. The module manages 2 times, one scaled and another not scaled, this is used for some features where all is freezed but some elements have to still do something. This module offer some public method to retrieve both times and some other values like the current time scale.

### Module UI
This module set all the UI in the game, and final Scoreboard. It also manages the in game score and write/read to json the Scoreboard. This module offer some public methods which are only triggers to switch between the module UI features.

### Module Window
This module starts the SDL functionality

### Module Scene
This module is in charge of loading from json by path a full stage, also it leaves 2 public methods to trigger the game End, and Win.

### Module Menu
This module manage the game menu, which just plays all menu animations while waiting for "ENTER" input to start the game.

### Module SceneSega
This module just starts the game with the sega logo.




