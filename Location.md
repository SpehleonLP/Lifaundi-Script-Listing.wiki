### Overview
Locations represent metaroom/position pairs.
### Global Functions
**bool GetDistance([Location](Location "Locations represent metaroom/position pairs."), [Location](Location "Locations represent metaroom/position pairs."), [vec2](vec2 "Represents a 2D point/vector; an x,y pair.")&out)**



**bool SameMetaroom([Location](Location "Locations represent metaroom/position pairs."), [Location](Location "Locations represent metaroom/position pairs."))**



**bool CastRay([CollisionData](CollisionData "")&out, [Location](Location "Locations represent metaroom/position pairs."), [vec2](vec2 "Represents a 2D point/vector; an x,y pair."), int = 0)**



**bool CastParticle([CollisionData](CollisionData "")&out, [Location](Location "Locations represent metaroom/position pairs."), [vec2](vec2 "Represents a 2D point/vector; an x,y pair."), int = 0)**



### Constructors
**Location()**



**Location(const [Location](Location "Locations represent metaroom/position pairs."))**



**Location(const [Location](Location "Locations represent metaroom/position pairs."), const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.") offset)**



**Location(const [GameObject](GameObject "")@)**



### Operators

**bool opEquals(const [Location](Location "Locations represent metaroom/position pairs.")) const**



**[Location](Location "Locations represent metaroom/position pairs.")&inout = [Location](Location "Locations represent metaroom/position pairs.") *=* const [Location](Location "Locations represent metaroom/position pairs.")**



**[Location](Location "Locations represent metaroom/position pairs.")&inout = [Location](Location "Locations represent metaroom/position pairs.") *+=* const [Location](Location "Locations represent metaroom/position pairs.")**



**[Location](Location "Locations represent metaroom/position pairs.")&inout = [Location](Location "Locations represent metaroom/position pairs.") *-=* const [Location](Location "Locations represent metaroom/position pairs.")**



**[Location](Location "Locations represent metaroom/position pairs.") = const [Location](Location "Locations represent metaroom/position pairs.") *+* const [Location](Location "Locations represent metaroom/position pairs.")**



**[Location](Location "Locations represent metaroom/position pairs.") = const [Location](Location "Locations represent metaroom/position pairs.") *-* const [Location](Location "Locations represent metaroom/position pairs.")**



**[Location](Location "Locations represent metaroom/position pairs.")&inout = [Location](Location "Locations represent metaroom/position pairs.") *+=* const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.")**



**[Location](Location "Locations represent metaroom/position pairs.")&inout = [Location](Location "Locations represent metaroom/position pairs.") *-=* const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.")**



**[Location](Location "Locations represent metaroom/position pairs.") = const [Location](Location "Locations represent metaroom/position pairs.") *+* const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.")**



**[Location](Location "Locations represent metaroom/position pairs.") = const [Location](Location "Locations represent metaroom/position pairs.") *-* const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.")**



**[Location](Location "Locations represent metaroom/position pairs.") = const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.") *-* const [Location](Location "Locations represent metaroom/position pairs.")**



**[Location](Location "Locations represent metaroom/position pairs.") = const [Location](Location "Locations represent metaroom/position pairs.")*(float a, float b)***



**[Location](Location "Locations represent metaroom/position pairs.") = const [Location](Location "Locations represent metaroom/position pairs.")*([vec2](vec2 "Represents a 2D point/vector; an x,y pair."))***



### Properties

**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") position**

The minimum (x) and maximum (y) intensity of the light during flashing.

