input.{c,h}pp contains the following functions. it's purpose is to get and process input from the user while the program is running. as soon as a match for the event is found in any of the command functions, no more commands will be checked. the sf::Event class is part of SFML.

* bool [[defaultCommands|defaultCommands-function]](sf::[[Event|http://www.sfml-dev.org/documentation/2.3/classsf_1_1Event.php]]* event) process all commands that should work at all times.
* void [[simulationCommands|simulationCommands-function]](sf::[[Event|http://www.sfml-dev.org/documentation/2.3/classsf_1_1Event.php]]* event) process all commands that should only work while the simulation is running.
* void [[interpreterCommands|interpreterCommands-function]](sf::[[Event|http://www.sfml-dev.org/documentation/2.3/classsf_1_1Event.php]]* event) process all commands that should only work while a user is typing a command (simulation is paused).
* void [[input|input-function]]() retrieve all the window events and process them in the order of default, simulation, interpreter.

