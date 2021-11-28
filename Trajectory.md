A Trajectory object represent the desired plan of the car

## Parameters of the constructor
- **distance_fun**: distance function used to compute the distance between car and cones (By default is the Euclidean distance)  
- **trajectory**: list of Planstep object used to represent the trajectory plan (During initialization is set to the empty list)
- ******parameters******: parameters object, which contains all car and track parameters.

All the coordinates in the trajectory positions should be based on the same coordinate system. Notice that all these parameters are optional and can be updated later.

## Methods
- `get_trajectory()`: returns the trajectory, which should contains the desired plan for the race.
- `set_trajectory(new_trajectory)`: returns **position** 
- `compute_middle_trajectory(track_map)`: compute the trajectory plan with the objective to stay always in the middle
- `compute_velocities()`: compute the velocities of all trajectory positions of the plan
- `compute_time()`: compute the theoretical time required by the car to follow the trajectory
- `force_inside_track(track_map)`: force all the points in the trajectory to be inside the 'track_map'. Also it will add intermediate points if it finds that the line connecting any two consecutive steps of the trajectory goes outside the 'track_map'
The methods explained here are only the public methods, for private methods, which helps public methods, look at the documentation comments in the source code 
