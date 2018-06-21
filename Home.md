Welcome to the modular-vehicle-control-system wiki!


Next steps:
* ~~create interface to unify SimulationEngine and real hardware interface to be easily swapped out~~
* Add independent build system (cmake or something)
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
  * See [[Algorithm Discussions]]
* Convert structs to arrays/vectors for xyz dimensions
* Continue cleaning and adjust architecture as necessary
  * get rid of magic numbers 
  * use smart pointers
  * use c++11 threads
  * Fix thread class to close correctly

Long Term:
* Consider implementing a neural net to create a control system for the vehicle.  This will provide interpolation capability that discrete memories don't provide.  Use the memories discovered from learning as inputs for training.