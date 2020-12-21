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
    |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
    |:--------:|:--------:|:--------:|:--------:|
    | pointcloud | pcl.PointCloud() | |  PointCloud data of wall, door or window |

* get_plane_list: To get the plane list information using do_plane_ransac function
    |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
    |:--------:|:--------:|:--------:|:--------:|
    | pointcloud | pcl.PointCloud() | |  PointCloud data of wall, door or window |

* do_plane_ransac: To find the plane from the point cloud using RANSAC function
    - Parameter  
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | pointcloud | pcl.PointCloud() | |  PointCloud data of wall, door or window |
        | distance_threshold | Float | 0.05 | The max distance from the fitted model a point can be for it to be an inlier |

    * Returns  
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | pointclou_list | List | | The list of PointCloud data extracted to the plane |
        | coeff_list | List |  | The coefficient of the equation for each plane |
        | bbox_list | List |  | A range of each PointCloud data |

* get_intersection_line: To make the intersection point between each wall plane
    |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
    |:--------:|:--------:|:--------:|:--------:|




