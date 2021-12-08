### Overview
Used to load a metaroom from a file.
### Global Functions
**[Metaroom](Metaroom "")@ Get([Location](Location "Locations represent metaroom/position pairs."))**



**[Metaroom](Metaroom "")@ Get([GameObject](GameObject "")@)**



**[Metaroom](Metaroom "")@ GetIfLoaded([string](string ""))**



**[Metaroom](Metaroom "")@ CreateIfNotLoaded([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**



**[Metaroom](Metaroom "")@ GetOrCreate([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**



**bool IsConnected(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**



**bool Connect([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@, [Direction](Metaroom#Direction "") direction, [Alignment](Metaroom#Alignment "") alignment = Alignment :: Center, int offset = 0)**



**bool Disconnect([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@)**



**bool DisconnectAll([Metaroom](Metaroom "")@)**



**[box2F](box2F "") GetConnectedAABB(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**



**bool CreateSmellLink([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int, float)**



**bool DestroySmellLink([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int)**



### Factories
**[Metaroom](Metaroom "")@ Get([Location](Location "Locations represent metaroom/position pairs."))**



**[Metaroom](Metaroom "")@ Get([GameObject](GameObject "")@)**



**[Metaroom](Metaroom "")@ GetIfLoaded([string](string ""))**



**[Metaroom](Metaroom "")@ CreateIfNotLoaded([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**



**[Metaroom](Metaroom "")@ GetOrCreate([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**



### Methods

**int size() const**



**int FindRoom([vec2](vec2 "Represents a 2D point/vector; an x,y pair.")) const**



**int FindClosestRoom([vec2](vec2 "Represents a 2D point/vector; an x,y pair.")) const**



**int get\_wallType(int, int) const**



**void set\_wallType(int, int, int)**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") get\_vertex(int, int) const**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") get\_ray(int, int) const**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") get\_normal(int, int) const**



**float get\_length(int, int) const**



**void set\_gravity(int, [vec2](vec2 "Represents a 2D point/vector; an x,y pair.")) const**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") ReloadGravity(int) const**



**float GetPermeability(int, int) const**



**void SetPermeability(int, int, float)**



**float AdjustSmellLevel(int, int, float)**



**void SetSmellLevel(int, int, float)**



**float GetSmellLevel(int, int) const**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") GetSmellGradient(int, int, float = 0.f) const**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") GetMostSmellyNeighbor(int, int, float = 0.f) const**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") GetLeastSmellylNeighbor(int, int, float = 0.f) const**



### Operators

**[Location](Location "Locations represent metaroom/position pairs.") = const [Metaroom](Metaroom "Used to load a metaroom from a file.")**



### Properties

**[box2F](box2F "") boundingBox**

The minimum (x) and maximum (y) intensity of the light during flashing.

**int roomType**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") center**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float area**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") gravity**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[Atmosphere](Atmosphere "")@ atmosphere**

The minimum (x) and maximum (y) intensity of the light during flashing.

# Direction
| Name | Value | Description |
| --- | --- | --- |
| Left | 0 |  |
| Right | 1 |  |
| Top | 2 |  |
| Bottom | 3 |  |
| West | 0 |  |
| East | 1 |  |
| North | 2 |  |
| South | 3 |  |
| Up | 2 |  |
| Down | 3 |  |

# Alignment
| Name | Value | Description |
| --- | --- | --- |
| Left | 0 |  |
| Top | 0 |  |
| Center | 1 |  |
| Right | 2 |  |
| Bottom | 2 |  |

