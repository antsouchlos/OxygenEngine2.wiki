## Task manager and Base

Table of contents:
1. Reasoning
2. Caveats
3. Details
4. API docs
5. Examples

First of all, a picture is worth a thousand words:

![Oxygen Engine Task Management](https://github.com/antsouchlos/OxygenEngine2/blob/master/docs/images/game_engine_graph.png)

The above graph showcases the multi-threaded architecture of OE. Each row represents a thread and each color a specific function or functions that are executed by the ```OE_TaskManager``` class in ```OE_TaskManager.h/.cpp```.

### Reasoning

This design was chosen in order for the following preconditions to be satisfied.

- Each game object must be accessible in any game-logic synchronized task, completely thread-safe without having to use a global mutex and without possibilities of conflicts with other parts of the engine, hence why the physics engine is synchronized to start **after** the game logic code by the user has finished for the particular frame. This way the physics engine has full access to the game objects.
- Event creation and broadcasting should be completely thread-safe, so the loaders and networking can broadcast events at will.
- The renderer can run independently of the physics and game logic with its own copy of the game objects. The networking manager and interpreters run completely asynchronously to everything else, so loading files should be asynchronous.
- Each frame should be completely predictable and easy-to-deconstruct from start to finish. Firstly *events* from the previous frame are handled, then *game logic* runs, then *physics engine* and finally *renderer* and **always** in this specific order are executed.

### Caveats

- No object can be added or removed from asynchronized threads, unless special care is taken. (such as in the case of the CSL interpreter)
- At the end of a frame, the renderer copies the final game objects into its own containers and in the next frame renders them while game logic and physics process the next frame. This has the following implications:

1. Only the main thread can be potentially used at 100% core utilization
2. Event handling functions should be as light as possible, it is preferred to just add tasks to be executed in the next frame rather than do heavier calculations inside those functions, since they hold back the next frame.
3. There is a one-frame-delay between the handling and the presentation of objects on screen. This latency *might* be visible with very low fps (although i have not specifically tested for this).

### Details

Most things are pretty self-explanatory and looking at the code, they are pretty straightforward to understand, however there are a few things that need to be mentioned and some places require more explanation.

#### Run events, csl-engine and RENDERER->updateData() and synchronization

After a frame has been processed by game logic and physics the following things happen in this order.

1. Renderer copies game data to itself
2. World and  game objects are updated (from finished loaders)
3. Events are handled.

This way after new objects have been loaded asynchronously they are first seen in the event handler and THEN the game logic and everything else. Everything is **sane** and predictable this way.

### API docs

-*```oe::init ()```*,  
 *```oe::init (std::string title, bool fullscreen)```*,  
 *```oe::init (std::string title, int x, int y, bool fullscreen)```*:  
This initializes the engine using **title** as the window title, **x**, **y** as the horizontal and vertical pixel sizes and **fullscreen** or not. This should be run before any other command at the beginning. All arguments are optional.

-*```oe::step()```*:  
This runs the main thread as shown in the image. It should not be run in anything other than the main thread with access to OpenGL.

-*```oe::finish()```*:  
This gives the engine the signal that it should exit. Only after another run of ```step``` is the engine actually finishing

-*```oe::destroy()```*:  
This destroys everything. It is the final command that can be executed. It should not be run in anything other than the main thread with access to OpenGL.

-*```oe::is_done()```*:  
Checks if the signal to destroy the engine has been sent. It can be used if you want to handle the main loop yourself without using your own variable.

-*```oe::start()```*:  
This is a blocking call that handles the main loop and exits independently. This function should be preferred in place of handling the main loop yourself. It should not be run in anything other than the main thread with access to OpenGL.

### Examples

