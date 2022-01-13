This file implements the Stp's ROS module that will be used in the system and will communicate with all the other modules. 

This module subscribes to the LTP ROS Topic `ltp_plan` in order to receive the plan to follow in order to complete the track.
It also subscribes to the SLAM ROS Topic `/pose_stamped` to get the current position of the car with respect to the outer world. 
Finally, it subscribes to one of the Simulators' topics, `/carla/ego_vehicle/vehicle_status`, in order to get the car's speed.

The module publishes the instructions for the execution module in its ROS Topic `stp_data`.

The publishing rate of the module is of 5Hz.

The computation step of the core module is compared with some possible outcomes:
- If it's None it means no plan is being published on the `ltp_plan` topic and the car will wait idly for a plan.
- If it's -1 the car has reached the end of the plan and does not what to do
- If it's -2 the car has encountered the end of the track and will proceed to stop
- Else it will pass the instructions to the execution module on how to reach the point in space as instructed by the LTP module
