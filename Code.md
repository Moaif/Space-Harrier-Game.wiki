In this section I'm going to explain more details about code

The proyect  starts with a class Module.h which is used as interface for all the rest of modules in the proyect, beeing able with this structure to have a common Enable(),Disable(),Init(),Start(),Update() and CleanUp() function to call from each module in a row from the list of modules which is stored in the Application class. This class Application will serve as a global access to all modules. Finally we have the Main script,which is the responsable to keep all things working, it starts the application with all the modules, and mantains the code working flow, until it ends, or and unespected error happends.

Also I have some aditional classes/scripts for configuration(Global.h/cppcpp), and utlity as Animation.h, Point.h, Font.h/cpp, etc...

## List of Modules

### Module Audio
On this module we manage all audio from the game, leaving some public function to loadFX, playFx or play/stop Music.

### Module Collision
This module manage all collision on the game,thanks that all object in the game are child of the GameObject.h which contains a callback method which shall be notified when that object collides with another is an easy task. This module leaves  public just a method to add Collider.

### Module Enemy
This module stores prototypes of all enemies on the game, in order to instantiate them when requested. Also it manage all enemies calls behaviour, which means, the module  makes the calls from the Enemy.h interface over all the enemies actually  in the game(which are stored into a list in this module) with this call structure, the module manage all enemies, but each one of them do whatever the especific enemy should do from their especific script which inherits from Enemy.h interface. This module leaves public a method to get enemies by id, and a method to instantiate them.

### Module Fade to Black
This module is used to  transition from one scene to other, fading the screen to black, meanwhile the modules are switching. This module leaves public a method to fade from one module to another.

### Module Floor
This module manage the floor,interBackground and background painting and movement. For this tasks it leaves public 3 methods, one for each element.

### Module Font
This module manage all fonts in the game, and it has a message cache that stores temporaly textures with certain texte messages made with a specific font. This module leaves public a method to get a font reference by id, a method to release the font reference, and a method to get a message texture.

### Module Input
This module manage all inputs in the game, and leaves public methods to verify if a certain input has been detected.

### Module Particles
This module manage and store all particles in the game, as the Module Enemy it stores the prototypes of particles in order to instantiate them, in this case we have Particle.h as interface. This module leaves public just a method to instantiate particles.




