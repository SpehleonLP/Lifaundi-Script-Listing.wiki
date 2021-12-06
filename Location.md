### Overview
Locations represent metaroom/position pairs.
### Constructors
**Location()**

**Location(const [Location](Location ""))**

**Location(const [Location](Location ""), const [vec2](vec2 "") offset)**

**Location(const [GameObject](GameObject "")@)**

### Methods
**bool opEquals(const [Location](Location "")) const**

**[Location](Location "")&inout opAssign(const [Location](Location ""))**

**[Location](Location "")&inout opAddAssign(const [Location](Location ""))**

**[Location](Location "")&inout opSubAssign(const [Location](Location ""))**

**[Location](Location "") opAdd(const [Location](Location "")) const**

**[Location](Location "") opSub(const [Location](Location "")) const**

**[Location](Location "")&inout opAddAssign(const [vec2](vec2 ""))**

**[Location](Location "")&inout opSubAssign(const [vec2](vec2 ""))**

**[Location](Location "") opAdd(const [vec2](vec2 "")) const**

**[Location](Location "") opSub(const [vec2](vec2 "")) const**

**[Location](Location "") opSub\_r(const [vec2](vec2 "")) const**

**[Location](Location "") opCall(float a, float b) const**

**[Location](Location "") opCall([vec2](vec2 "")) const**

### Properties
**[vec2](vec2 "") position**

