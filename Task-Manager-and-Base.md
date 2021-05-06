## Task manager and Base

First of all, a picture is worth a thousand words:

![Oxygen Engine Task Management](https://github.com/antsouchlos/OxygenEngine2/blob/master/docs/images/game_engine_graph.png)

The above graph showcases the multi-threaded architecture of OE. Each row represents a thread and each color a specific function or functions that are executed by the ```OE_TaskManager``` class in ```OE_TaskManager.h/.cpp```.

Most things are pretty self-explanatory and looking at the code is pretty straightforward, however there are a few points needing special attention.



