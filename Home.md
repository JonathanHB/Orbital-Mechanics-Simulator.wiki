Welcome to the Celestial-Mechanics-Simulator wiki!

The software uses numerical approximation to simulate the motion of objects in space under the influence of Newtonian gravity. The code is still under development, so to run it you will have to change the loadfile String to your file path from under user_interface/FileIO.

Planned features:

-Physics:

    -Simulation of space elevators and other types of orbiting cable

    -Simulation of tidal forces inducing rotation and ripping apart objects

    -fast spinning objects disintegrating

    -Better collision physics which check cancelled kinetic energy against gravitational binding energy so that objects can be split by high energy collisions

    -More efficient trajectory optimization which accounts for the possibility of multiple sets of paths and target intercept velocity (when dealing with bodies without atmospheres to aerobrake in)

    -Physics engine will handle mutual collisions of 3 or more objects in a single tick properly

    -Object materials? (this won't be too detailed even if it is implemented)

-Graphics:

    -Shadows in lighting engine?

    -Visual merging of colliding objects (this will be optional because unmerged objects serve to display collision history)

    -Nonzero trail thickness

    -Hill sphere visualization

    -More in-depth visualization of trajectory optimizer function

-Other:

    -Input file selection/loading/saving during runtime

    -more parameters will be controllable from input files (including for trajectory optimizer)

    -camera movement controls and behavior will be improved