### Overview
Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)
### Global Functions
**float length(const [quat](quat ""))**

**float length2(const [quat](quat ""))**

**[quat](quat "") conjugate(const [quat](quat ""))**

**[quat](quat "") inverse(const [quat](quat ""))**

**[quat](quat "") normalize(const [quat](quat ""))**

**[quat](quat "") cross(const [quat](quat ""), const [quat](quat ""))**

**float dot(const [quat](quat ""), const [quat](quat ""))**

**[quat](quat "") mix(const [quat](quat ""), const [quat](quat ""), float)**

### Constructors
**quat()**

**quat(float, float, float, float)**

**quat(float, const [vec3](vec3 ""))**

**quat(const [vec3](vec3 ""), float)**

**quat([quat](quat ""))**

### Operators
**[quat](quat "") = const [quat](quat "") *+* const [quat](quat "")**

**[quat](quat "") = const [quat](quat "") *\** const [quat](quat "")**

**[vec3](vec3 "") = const [quat](quat "") *\** const [vec3](vec3 "")**

**[vec4](vec4 "") = const [quat](quat "") *\** const [vec4](vec4 "")**

**[quat](quat "")&inout = const [quat](quat "") *+=* const [quat](quat "")**

**[quat](quat "")&inout = const [quat](quat "") *\*=* const [quat](quat "")**

**[quat](quat "") = const [quat](quat "") *\** float**

**[quat](quat "") = const [quat](quat "") */* float**

**[quat](quat "")&inout = const [quat](quat "") *\*=* float**

**[quat](quat "")&inout = const [quat](quat "") */=* float**

**[quat](quat "") = float *\** const [quat](quat "")**

### Properties
**const float x**

**const float y**

**const float z**

**const float w**

