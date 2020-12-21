Example
```python
import GeneratePointCloud
make_gml_data = GeneratePointCloud(distance_threshold, epsilon_value, wall_cloud, door_cloud, window_cloud)
```
|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| distance_threshold | Float | 0.05 | The max distance from the fitted model a point can be for it to be an inlier |
| epsilon_value | Float | 0.1 | Epsilon value to extend the boundary of area |
| wall_cloud, door_cloud, window_cloud | pcl.PointCloud() |  | pcl.PointCloud() of pcl library |
#### Methods
* make_room_info: To make the information of the room using Wall PointCloud
* make_door_info: To make the door list with points and plane info
* make_window_info: To make the window list with points and plane info
* clustering: To find and segment clustered areas from PointCloud
* get_plane_list: To get the plane list information using do_plane_ransac function
* do_plane_ransac: To find the plane from the point cloud using RANSAC function
* get_intersection_line: To make the intersection point between each wall plane


|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|

