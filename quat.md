### Overview
Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)
### Constructors
**quat()**

**quat(float, float, float, float)**

**quat(float, const [vec3](vec3 ""))**

**quat(const [vec3](vec3 ""), float)**

**quat([quat](quat ""))**

### Methods
**[quat](quat "") opAdd(const [quat](quat "")) const**

**[quat](quat "") opMul(const [quat](quat "")) const**

**[vec3](vec3 "") opMul(const [vec3](vec3 "")) const**

**[vec4](vec4 "") opMul(const [vec4](vec4 "")) const**

**[quat](quat "")&inout opAddAssign(const [quat](quat "")) const**

**[quat](quat "")&inout opMulAssign(const [quat](quat "")) const**

**[quat](quat "") opMul(float) const**

**[quat](quat "") opDiv(float) const**

**[quat](quat "")&inout opMulAssign(float) const**

**[quat](quat "")&inout opDivAssign(float) const**

**[quat](quat "") opMul\_r(float) const**

### Properties
**float x**

**float y**

**float z**

**float w**

