Example
```python
ply_to_CityGML_Grid(args)
or
ply_to_CityGML(args)
```
* ply_to_CityGML_Grid: To execute pointNet by dividing pointcloud data into a certain size.
* ply_to_CityGML: To execute pointNet using pointcloud data.
    |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
    |:--------:|:--------:|:--------:|:--------:|
    | path | String | | Path of PointCloud data |
    | distance_threshold | Float | 0.05 | Value of distance threshold for Plane RANSAC |
    | epsilon_value | Float | 0.1 | Value of Epsilon for Intersection Function |

