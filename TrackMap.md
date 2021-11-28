A TrackMap object represents a track employing a list of left and right cones. 

## Parameters of the constructor
- **left_cones**: list of left cones. The left is with respect to the car perspective. Thus left cones may be either yellow or blue cones.  
- **right_cones**: list of right cones. The right is with respect to the car perspective. Thus right cones may be either yellow or blue cones.
- ******car_position******: position of the car inside the track. 

All the coordinates of all the attributes should be based on the same coordinate system. Notice that all these parameters are optional and can be updated later.

## Methods
- `is_line_inside_track(curr_pos, next_pos)`: returns whether the line connecting the two positions is inside the track map
- `is_point_in_path(x, y, poly)`: returns whether the point (x,y) is inside the polygon 'poly' defined as a list of vertices
- `is_point_inside_track(point)`: returns whether the point is inside the track map
- `force_point_inside_track(point, project_line)` returns a new point that is certainly inside the track. If the input is already on track, the method doesn't do anything. Otherwise, it will try to find a new point that is inside the track and returns it.
- `get_nearest_left_cone(position)`: returns the index of the closest element to **position** among the left cones.
- `get_nearest_right_cone(position)`: returns the index of the closest element to **position** among the right cones.
- `get_track_width()`: returns the track width.
- `get_left_cones()`: returns the list of left cones in the track map.
- `get_right_cones()`: returns the list of right cones in the track map.
- `load_track(file_path)`: loads the track serialized as a JSON file. Used to load a track created using the graphical tool.
- `set_car_position(position)`: sets the position of the car in the track map.
- `get_car_position(position)`: returns the position of the car in the track map.
- `show()`: shows the track map using a scatter plot.
- `_compute_nearest_cone(position, cones)`: the method returns the index of the closest element to **position** in cones. 

