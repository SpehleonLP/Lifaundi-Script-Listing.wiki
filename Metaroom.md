### Overview
Used to load a metaroom from a file.
### Methods
**int size() const**

**int FindRoom([vec2](vec2 "")) const**

**int FindClosestRoom([vec2](vec2 "")) const**

**int get\_wallType(int, int) const**

**void set\_wallType(int, int, int)**

**[vec2](vec2 "") get\_vertex(int, int) const**

**[vec2](vec2 "") get\_ray(int, int) const**

**[vec2](vec2 "") get\_normal(int, int) const**

**float get\_length(int, int) const**

**void set\_gravity(int, [vec2](vec2 "")) const**

**[vec2](vec2 "") ReloadGravity(int) const**

**float GetPermeability(int, int) const**

**void SetPermeability(int, int, float)**

**float AdjustSmellLevel(int, int, float)**

**void SetSmellLevel(int, int, float)**

**float GetSmellLevel(int, int) const**

**[vec2](vec2 "") GetSmellGradient(int, int, float = 0.f) const**

**[vec2](vec2 "") GetMostSmellyNeighbor(int, int, float = 0.f) const**

**[vec2](vec2 "") GetLeastSmellylNeighbor(int, int, float = 0.f) const**

### Operators
**[Location](Location "") = const [Metaroom](Metaroom "")**

### Properties
**[box2F](box2F "") boundingBox**

**int roomType**

**[vec2](vec2 "") center**

**float area**

**[vec2](vec2 "") gravity**

**[Atmosphere](Atmosphere "")@ atmosphere**

### Global Functions
**[Metaroom](Metaroom "")@ Get([Location](Location ""))**

**[Metaroom](Metaroom "")@ Get([GameObject](GameObject "")@)**

**[Metaroom](Metaroom "")@ GetIfLoaded([string](string ""))**

**[Metaroom](Metaroom "")@ CreateIfNotLoaded([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**

**[Metaroom](Metaroom "")@ GetOrCreate([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**

**bool IsConnected(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**

**bool Connect([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@, [Direction](Direction "") direction, [Alignment](Alignment "") alignment = Alignment :: Center, int offset = 0)**

**bool Disconnect([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@)**

**bool DisconnectAll([Metaroom](Metaroom "")@)**

**[box2F](box2F "") GetConnectedAABB(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**

**bool CreateSmellLink([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int, float)**

**bool DestroySmellLink([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int)**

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

