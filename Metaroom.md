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

