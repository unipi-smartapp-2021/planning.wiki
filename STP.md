The **S**hort **T**erm **P**lanning is a core module of the planning component. Its aim is to compute and minimize the error between the current car position and the planned one. In order to do this, it compares the information retrieved from the Knowledge Base and the Sensors, generating a sequence of commands that will be fed to the Execution module in order to follow the optimal path.

## Module Description
The stp module is composed of the main class STP that aims to correct the current car position based on the incoming plan from the LTP. 
The aim of the module should be to create an auto stabilizing function that has no memory of the different calls but can create a trajectory to follow in order to optimize the trajectory modification so that the trajectory correction can be smoother.

### Inputs
#### KB_info
Gets information from the KB about the current state of the car. The module exploits this information in order to position the car in space and compute the correction.
#### LTP_info
Get information from the LTP module


### Methods
#### compute
Given the information from LTP and KB, adjust the one coming from the second in order to follow the instructions from the latter. Produce commands to feed to the Execution module. These will have a time decay and an interval of the pos, speed, angle to respect.
For now, the instructions to be fed to the execution module are just based on the euclidean distance and don't take into account the direction of the car.  
TODO: don't just modify the y direction based on the next closest point of the planning but compute the direction of the car and adjust it to the planned pointed direction. Also, compute a trajectory modification that is auto stabilizing and computes a trajectory to smoothly merge with the one proposed by the LTP.


### Outputs
For now, nothing is fed to the execution because we are in the testing phase. A chat with the execution team will be needed in order to define a communication protocol. A way of avoiding overshooting with dumping must be found and also a way to define speed and steering angles.