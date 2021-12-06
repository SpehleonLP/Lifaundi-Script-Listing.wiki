# Overview
Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)
# Constructors
### quat()

### quat(float  = 

### quat(float  = 

### quat(const [vec3](vec3 "")  = 

### quat([quat](quat "")  = 

# Methods
### [quat](quat "") opAdd(const [quat](quat "")  = 

### [quat](quat "") opMul(const [quat](quat "")  = 

### [vec3](vec3 "") opMul(const [vec3](vec3 "")  = 

### [vec4](vec4 "") opMul(const [vec4](vec4 "")  = 

### [quat](quat "")&inout opAddAssign(const [quat](quat "")  = 

### [quat](quat "")&inout opMulAssign(const [quat](quat "")  = 

### [quat](quat "") opMul(float  = 

### [quat](quat "") opDiv(float  = 

### [quat](quat "")&inout opMulAssign(float  = 

### [quat](quat "")&inout opDivAssign(float  = 

### [quat](quat "") opMul\_r(float  = 

# Properties
### float w

### float x

### float y

### float z

