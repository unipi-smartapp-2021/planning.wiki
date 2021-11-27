Parameters object represent all car and track parameters constants

Attributes 
* **MASS**: mass of the car setted to 231.1kg 
* **CAR_WIDTH**: width of the car setted to 1.45m
* **CAR_LENGTH**: length of the car setted to 2.5m
* **MIN_VELOCITY**: minimum velocity that the car can assume, setted to 3m/s
* **MAX_VELOCITY**: maximum velocity that the car can achieve, setted to 20m/s
* **FRICTION**: friction in the track setted to 0.6.
* **GRAVITY**: gravity setted to 9.81m/s^2
* **GRIP_FORCE**: grip force of the car setted to 1360.2546N.
* **MAX_THEORETICAL_ACCELERATION_FORCE**
* **MAX_ACCELERATION_FORCE**: maximum accelleration force that the car can assume(it is the minimum between grip_force and    
                              max_theoretical_acc_force).
* **MAX_DECELERATION**: maximum deceleration force that the car can have.
* **MIN_RISK**: represent the minimum risk that we want to assume (it is a value between 0 and 1 and must be less than max_risK).
* **MAX_RISK**;: represent the maximum risk that we want to have (it is a value between 0 and 1 and must be greater than min_risk).
* **WETNESS**: represent the wetness in the track and is a value between 0 and 1.
* **FOGNESS**: represent the fogness in the track and is a value between 0 and 1.
* **RACE_TYPE**: type of the race setted by a string, by default is "acceleration"
* **TRACK_LENGTH**: length to the track setted to 75m
* **TRACK_WIDTH**: width of the track setted to 3m
* **INTRA_CONE_DISTANCE**: distance in meters between cones
* **NUM_LAPS**: number of laps of the race, setted by default to 10
* **risk**: the risk that we want to have and must be between min_risk and max_risk.

Methods available in Parameters:
The methods available are all getter except for the risk attribute that has also a set method