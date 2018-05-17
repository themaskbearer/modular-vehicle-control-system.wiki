Welcome to the modular-vehicle-control-system wiki!


Next steps:
* DONE ~~create interface to unify SimulationEngine and real hardware interface to be easily swapped out~~
* Add command line args for configuration changes (or file, haven't decided yet)
* Improve AI algorithm
  * Change method used to compare memories
  * Change basis on which memories are selected
* Convert structs to arrays/vectors for xyz dimensions
* Continue cleaning and adjust architecture as necessary
  * get rid of magic numbers 
  * add more C++11, etc.
  * Fix thread class to close correctly