The RaceState class implements the interface between the LTP and the KB concerning the real-time data. In particular, the RaceState object currently handles the track-map of the race, the finished flag, which indicates whether the race is finished or not, and the current lap, which is used only in one kind of race.

## Parameters of the constructor
- **subscribe**: it is a boolean flag. If true, the object will autonomously subscribe to all the possible topics using default callbacks. If false, the programmer has to choose to which topics subscribe and which callback to call when a new message arrives.

 ## Methods
- `subscribe_track_map(callback)`: the object will subscribe to the topic whose name is defined by the constant TRACK_MAP_TOPIC. The callback parameter is a function with only one input, called when a new message arrives. 
- `update_track_map()`: updates the internal representation of the track map. It is the default callback for the track map topic.
- `unsubscribe_track_map()`: unsubscribes from the track map topic. 
- `get_track_map()`: returns the last trackmap read from the KB.

- `subscribe_finished_flag(callback)`: the object will subscribe to the topic whose name is defined by the constant FINISHED_FLAG_TOPIC. The callback parameter is a function with only one input, called when a new message arrives. 
- `update_finished()`: updates the internal representation of the track map. It is the default callback for the finished topic.
- `unsubscribe_finished_flag()`: unsubscribes from the finished topic. 
- `get_finished_status()`: returns the current status of the finished flag.

- `subscribe_current_lap(callback)`: the object will subscribe to the topic whose name is defined by the constant CURRENT_LAP_TOPIC. The callback parameter is a function with only one input, called when a new message arrives. 
- `update_current_lap()`: updates the internal representation of the track map. It is the default callback for the current lap topic.
- `unsubscribe_current_lap()`: unsubscribes from the current lap topic. 
- `update_current_lap()`: returns the current lap.

IMPORTANT NOTE: if you use your callback, you should eventually also update the internal representation of the Race State object so that the get methods work accurately. Otherwise, don't count on the getter methods.




