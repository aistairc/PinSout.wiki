Example
```python
import Point_sort as ps
point_sort = ps.Point_sort()
sort_result = point_sort.SortPointsClockwise2(point_list, True)
```
#### Methods
* SortPointsClockwise

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| point_list | List | True | CounterClockWiseSort |

* GetIsLess

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| x | List |  | current point |
| y | List |  | next point |

* cmp_to_key

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| mycmp | List |  | result of GetIsLess |
