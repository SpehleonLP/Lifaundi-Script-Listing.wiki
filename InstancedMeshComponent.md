### Factories
**[InstancedMeshComponent](InstancedMeshComponent "")@ GetInstancedMesh([GameObject](GameObject "")@, int = - 1)**



### Methods

**bool empty() const**



**uint size() const**



**void clearAll() const**



**void clearArrays() const**



**void clearAnimation() const**



**bool flushChanges() const**



**bool canRender() const**



**[string](string "") getError() const**



**void getRoots(uint16[]@) const**



**void getTranslations([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]@) const**



**void getRotations([quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")[]@) const**



**void getScalings([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]@) const**



**void getColors([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]@) const**



**void setRoots(uint16[]@)**



**void setTranslations([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]@)**



**void setRotations([quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")[]@)**



**void setScalings([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]@)**



**void setColors([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]@)**



**void animateTranslations([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]@, float[]@ times, float[]@ values, int loops = 0)**



**void animateRotations([quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")[]@, float[]@ times, float[]@ values, int loops = 0)**



**void animateScalings([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]@, float[]@ times, float[]@ values, int loops = 0)**



**void animateColors([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]@, float[]@ times, float[]@ values, int loops = 0)**



**void setFPS(float fps, bool stagger = true)**



**float getFPS() const**



**uint getChildren(uint) const**



**uint getChildren(uint, uint16[]) const**



**uint getDepth(uint) const**



**void forwardRotations([quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")[]) const**



**void forwardScalings([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]) const**



**void forwardColors([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]) const**



**void inverseRotations([quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")[]) const**



**void inverseScalings([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]) const**



**void inverseColors([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]) const**



**void currentTranslations([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]) const**



**void currentRotations([quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")[]) const**



**void currentScalings([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")[]) const**



**void currentColors([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]) const**



**void getMeshes(uint16[]@) const**



**void setMeshes(uint16[]@)**



**int getNodeId([string](string "")) const**



**int getNodeId([regex](regex "")@, int begin, int root = - 1) const**



**const [string](string "")&inout getNodeName(int id) const**



**int getMeshId([string](string "")) const**



**int getMeshId([regex](regex "")@, int begin) const**



**const [string](string "")&inout getMeshName(int id) const**



**bool relativeNodeTransform(int, int, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")&out translation, [quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")&out rotation, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")&out scaling) const**



**void getMorphs([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]@) const**



**void setMorphs([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]@)**



**void animateMorphs([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]@, float[]@ times, float[]@ values, int loops = 0)**



**void forwardMorphs([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]) const**



**void inverseMorphs([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]) const**



**void currentMorphs([vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")[]) const**



### Properties

**[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.") tint**



**uint16 clickScript**



**bool hide**



**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") translation**



**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") scaling**



**[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)") rotation**



**[string](string "") file**



