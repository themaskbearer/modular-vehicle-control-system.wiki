Welcome to the modular-vehicle-control-system wiki!


Next steps:
* ~~create interface to unify SimulationEngine and real hardware interface to be easily swapped out~~
* Add independent build system (cmake or something)
* Add command line args for configuration changes 
* Add more increasingly complicated paths
* Add different simulation environments
* Improve AI algorithm
  * ~~Change method used to compare memories~~
  * Add confidence measuring to memories
  * Add re-learning behavior
  * Explore current memory selection behavior limitations.  Potentially could adjust memory selection to consider multi-step memories (i.e. rotation, then translation) or some combination of path planner and controller.  This will require more complicated paths and orientations to determine how limited the current algorithm is.  The issue is discrete memories only work if you have one that matches.  There is no interpolation capability (maybe add that to make more human-like?).  The other issue is that if you have a location that requires both a change in position and orientation, the algorithm doesn't prioritize one over the other; it is purely based on which value is larger.  For instance, if the vehicle needs to move first linearly before rotating, but the rotation aspect has a larger numerical value, it will be prioritized as it will reduce the error to the target the most.  The vehicle will then execute this memory and then be unable to move to the target as its orientation is now incorrect and there aren't any memories that will produce the correct movement based on the new orientation.  This leads to the necessity of breaking up linear moves vs rotational moves (at least with the current simulator and learning pattern, which is extremely simplistic)
* Convert structs to arrays/vectors for xyz dimensions
* Continue cleaning and adjust architecture as necessary
  * get rid of magic numbers 
  * use smart pointers
  * use c++11 threads
  * Fix thread class to close correctly

Long Term:
* Consider implementing a neural net to create a control system for the vehicle.  This will provide interpolation capability that discrete memories don't provide.  Use the memories discovered from learning as inputs for training.