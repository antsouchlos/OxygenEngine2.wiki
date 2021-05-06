## Task manager and Base

First of all, a picture is worth a thousand words:

![Oxygen Engine Task Management](https://github.com/antsouchlos/OxygenEngine2/blob/master/docs/images/game_engine_graph.png)

The above graph showcases the multi-threaded architecture of OE. Each row represents a thread and each color a specific function or functions that are executed by the ```OE_TaskManager``` class in ```OE_TaskManager.h/.cpp```.

### Reasoning

This design was chosen in order for the following conditions to be satisfied.

- Each game object must be accessible in any game-logic synchronized task, completely thread-safe without having to use a global mutex and without possibilities of conflicts with other parts of the engine, hence why the physics engine is synchronized to start **after** the game logic code by the user has finished for the particular frame. This way the physics engine has full access to the game objects.
- Event creation and broadcasting should be completely thread-safe, so the loaders and networking can broadcast events at will.
- The renderer can run independently of the physics and game logic with its own copy of the game objects. The networking manager and interpreters run completely asynchronously to everything else, so loading files should be asynchronous.
- Each frame should be completely predictable and easy-to-deconstruct from start to finish. First *events* from the previous frame are handled, then *game logic* runs, then *physics engine* and finally *renderer* and **always** in this specific order are executed.

Some caveats are:

- No object can be added from asynchronized threads, unless special care is taken. (such as in the case of the CSL interpreter)
- At the end of a frame, the renderer copies the final game objects into its own containers and in the next frame renders them while game logic and physics process the next frame. This has the following implications:

1. No 

###

Most things are pretty self-explanatory and looking at the code, they are pretty straightforward to understand, however there are a few things that need to be mentioned and some places require more explanation.

1. The 





