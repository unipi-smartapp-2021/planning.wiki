This is the core file of the Stp module, it contains two classes:
- `Car` contains all the relevant information of the vehicle such as the position, the orientation, and the speed.
- `STP` contains the algorithm on how to follow the path given by the LTP module.

The main method of STP is `compute`, that given the plan and the actual car position elaborates the next instructions for the execution module.

How does it work?
Given the plan received from LTP the module compares the positions of the plan with the current car position, computes the angle wrt to that point, and selects the closest point in front of the car based on distance and angulation. 

The module then computes the angle between the original car speed and the axis origin as `theta`.
Then it computes the angle `alpha` that is based on the car direction (extracted from the speed's module sign) and that represents the offset from the canonical orientation to the one of the car [Insert image].

Then it transforms the speed's components wrt to the new reference system and does the same with the plan's speed and with the distance vector. 
The `optimal` variable is the point at which we desirably will be once we apply the plan to the position.
The `real` variable instead is the vector used to try and reach the optimal position. From this vector are derived the car speed module and the car angle in order to reach it. 
`delta_theta` is the angle between the current car orientation and the vector that we want to allineate with. This angle is scaled in order to smooth the direction change in order to limit eventual pumping. Then `delta_v` is computed by subtracting the plan desired speed and the current car speed, and smoothed for the same reason as for `delta_theta`.

Ultimately the `car orientation`, `delta_theta`, `delta_v` are returned to the `ROS_Stp` module in order to be published on the `stp_data` topic and then sent to the actuators module.
 
