### Overview
Locations represent metaroom/position pairs.
### Global Functions
**bool GetDistance([Location](Location ""), [Location](Location ""), [vec2](vec2 "")&out)**

**bool SameSection([Location](Location ""), [Location](Location ""))**

**bool CastRay([CollisionData](CollisionData "")&out, [Location](Location ""), [vec2](vec2 ""), int = 0)**

**bool CastParticle([CollisionData](CollisionData "")&out, [Location](Location ""), [vec2](vec2 ""), int = 0)**

### Constructors
**Location()**

**Location(const [Location](Location ""))**

**Location(const [Location](Location ""), const [vec2](vec2 "") offset)**

**Location(const [GameObject](GameObject "")@)**

### Operators
**bool opEquals(const [Location](Location "")) const**

**[Location](Location "")&inout = [Location](Location "") *=* const [Location](Location "")**

**[Location](Location "")&inout = [Location](Location "") *+=* const [Location](Location "")**

**[Location](Location "")&inout = [Location](Location "") *-=* const [Location](Location "")**

**[Location](Location "") = const [Location](Location "") *+* const [Location](Location "")**

**[Location](Location "") = const [Location](Location "") *-* const [Location](Location "")**

**[Location](Location "")&inout = [Location](Location "") *+=* const [vec2](vec2 "")**

**[Location](Location "")&inout = [Location](Location "") *-=* const [vec2](vec2 "")**

**[Location](Location "") = const [Location](Location "") *+* const [vec2](vec2 "")**

**[Location](Location "") = const [Location](Location "") *-* const [vec2](vec2 "")**

**[Location](Location "") = const [vec2](vec2 "") *-* const [Location](Location "")**

**[Location](Location "") = const [Location](Location "")*(float a, float b)***

**[Location](Location "") = const [Location](Location "")*([vec2](vec2 ""))***

### Properties
**[vec2](vec2 "") position**

