Example
```python
import Graph_Cycle
make_graph_info = MakingGraph(surface_list)
```
|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| surface_list | List | | A list of line information that is included in each plane |

#### Methods
* make_edge_info: To make the edge information using bottom point from each line
    - Redundant line information is removed, and unique index values ​​are added for each
    - Parameter 
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | surface_list | List | | The list of PointCloud data extracted to the plane |

    - Returns
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | self.atomic_list | List | | A list containing the line information that does not overlap |
        | self.index_value | List | | A list containing the unique value for line information |

* make_graph: To make the graph information using edge and edge's index value ( __Node__ )
    - To generates a graph structure using unique line information ( __Edge__ ) and index values ( __Node__ )
    - To find the minimum cycle structure in the generated graph
    - To remove overlapping edges in each cycle
    - To find the minimum cycles in a graph with overlapping edges removed
    - Parameter 
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | self.atomic_list | List | | A list containing the line information that does not overlap |
        | self.index_value | List | | A list containing the unique value for line information |

    - Returns
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | G | nx.Graph() |  | Original graph information |
        | cycles_list | List | | The minimum cycles list from the graph with overlapping edges removed |
   
* get_room_graph: To find the cycle form the graph and make the CityGML data
    - To search for line information matching in self.atomic_list using the node information included in cycles_list
    - To make Wall, floor, and ceiling information using the bottom and top information of each line information
    - To make CityGML Room data using the room ( wall, floor, ceiling ) information ( __PointCloud_To_CityGML.MakeRoomObject()__)
    - Parameter 
        |  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
        |:--------:|:--------:|:--------:|:--------:|
        | G | nx.Graph() |  | Original graph information |
        | cycles_list | List | | The minimum cycles list from the graph with overlapping edges removed |