Example
```python
import batch_Inference
seg_result = batch_Inference.evaluate(model_path, out_filename, npy_list, min_list)
```
- Parameter 
    |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
    |:--------:|:--------:|:--------:|:--------:|
    | model_path | String | | The path of trained model |
    | filepath | String | | The path to stored the result of the PointNet |
    | pointcloud_data | List |  | PointCloud data with label information|
    | min_list | List |  | The mininum value of x, y and z of PointCloud data (or list)|
- Returns
    |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
    |:--------:|:--------:|:--------:|:--------:|
    | wall_cloud | pcl.PointCloud() | | The result of wall data from PointNet |
    | ceiling_cloud |  pcl.PointCloud() | | The result of ceiling data from PointNet |
    | floor_cloud |  pcl.PointCloud() | | The result of floor data from PointNet|
    | door_cloud |  pcl.PointCloud() | | The result of door data from PointNet|
    | window_cloud |  pcl.PointCloud() | | The result of window data from PointNet |

* eval_one_epoch: To evaluate the PointCloud data using trained model (5class: ceiling, floor, wall, door, window)
    - Parameter 
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | pointcloud | List |  | PointCloud data |

    - Returns
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | wall_list | List| | The result of wall data from PointNet |
        | ceiling_list |  List | | The result of ceiling data from PointNet |
        | floor_list | List | | The result of floor data from PointNet|
        | door_list |  List | | The result of door data from PointNet|
        | window_list |  List| | The result of window data from PointNet |
