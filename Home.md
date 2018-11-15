Welcome to the modular-vehicle-control-system wiki!


Next steps:
* ~~create interface to unify SimulationEngine and real hardware interface to be easily swapped out~~
* Add independent build system (cmake or something)
* Clean shutdown
  * including shutting down all the loggers
* Add command line args for configuration changes
  * log file paths
  * Ability to save and load memories from file
  * Ncurses console (data like current position, current target, ability to break motors, stop and save, etc.)
* Add more increasingly complicated paths
* Add different simulation environments
* Improve AI algorithm
  * ~~Change method used to compare memories~~
  * Add confidence measuring to memories
  * Add re-learning behavior
  * See [[Algorithm Discussion]]
* Convert structs to arrays/vectors for xyz dimensions
* Continue cleaning and adjust architecture as necessary
  * get rid of magic numbers 
  * ~~use smart pointers~~
  * ~~use c++11 threads~~
  * ~~Fix thread class to close correctly~~
* Add unit tests
