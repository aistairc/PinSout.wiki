Example
```python
import PointCloud_To_CityGML as gml
make_gml_file = gml.PointCloudToCityGML(ceiling_point, floor_point, wall_point, door_point, window_point)
```
|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| ceiling_point, floor_point, wall_point, door_point, window_point | List |  | each surface's points |
#### Methods
* getCityObjectID: To get the cityobject id from cityobject table
* getSurfaceGeometryID: To get the surface_geometry id from surface_geometry table
* getBuildingID: To get the building id from building table
* getOpeningID: To get the opening id from opening table
* getThematicSurfaceID: To get the thematic_surface id from thematic_surface table
* getSurfaceGmlID: To get the surface_geometry gmlID from surface_geometry table
* getRoomID: To get the room id from room table
* getSurfaceGeometry
* updateBuildingEnvelop: To update the building envelop
* makeSurfaceGeometry: To make a room's ceiling, floor and wall surface
* makeRoom: To make a room object on the room table
* make_room_ceiling: To make a room's ceiling surface
* make_room_floor: To make a room's floor surface
* make_room_wall: To make a room's wall surface with door and window surface
* MakeRoomObject: To make all room's element
* makePolygonz

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| sideinfo | List |  | point list of exterior surface |
* makePolygonz2

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| sideinfo | List |  | point list of interior surface |
* insertString

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| myString | String |  | Existing string |
| position | Int |  | Location to be added |
| insertStr | String |  | Additional string |
* deleteString

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| myString | String |  | Existing string |
| position | Int |  | Location to be deleted |

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| surface_id, | String |  | surface_geometry id |
| surface | String |  | interior surface_geometry |
* makeOpening

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| id | Int |  | opening id |
| objectClassID | Int |  | objectclass_id |
| rootSurfaceID | Int |  | root surface_geometry id |
* makeOpeningToThemSurface

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| id | Int |  | opening id |
| openingID | Int |  | opening_id |
| thematicID | Int |  | thematic_surface id |
* makeThematicSurfaceRoom

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| id | Int |  | opening id |
| objectClassID | Int |  | objectclass_id |
| CityObjectRoom | Int |  | room_id |
| rootSurfaceID | Int |  | root surface_geometry id |
* makeThematicSurface

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| id | Int |  | id of table |
| objectClassID | Int |  | objectclass_id |
| CityObjectRoom | Int |  | building_id |
| rootSurfaceID | Int |  | root surface_geometry id |

* makeCityObject

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| objectClassID | Int |  | objectclass_id |

* makeRoomObject

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| objectClassID | Int |  | objectclass_id |
* getEnvelopEachSurface

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| array | Array |  | point array |
| components | Int |  | count of range |

* updateEnvelop

|  <center>Name</center> |  <center>Type</center> |  <center>Default</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|:--------:|
| surfaceData | Array |  | surface envelop |
| objectID | Int |  | cityobject_id |