### Global Functions
**[InstancedMeshComponent](InstancedMeshComponent "")@ GetInstancedMesh([GameObject](GameObject "")@, int = - 1)**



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



**void getRoots([array](array "")<T><uint16>@&out) const**



**void getTranslations([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>@&out) const**



**void getRotations([array](array "")<T><[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")>@&out) const**



**void getScalings([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>@&out) const**



**void getColors([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>@&out) const**



**void setRoots([array](array "")<T><uint16>@)**



**void setTranslations([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>@)**



**void setRotations([array](array "")<T><[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")>@)**



**void setScalings([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>@)**



**void setColors([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>@)**



**void animateTranslations([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**



**void animateRotations([array](array "")<T><[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**



**void animateScalings([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**



**void animateColors([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**



**void setFPS(float fps, bool stagger = true)**



**float getFPS() const**



**uint getChildren(uint) const**



**uint getChildren(uint, [array](array "")<T><uint16>&out) const**



**uint getDepth(uint) const**



**void forwardRotations([array](array "")<T><[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")>&out) const**



**void forwardScalings([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>&out) const**



**void forwardColors([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>&out) const**



**void inverseRotations([array](array "")<T><[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")>&inout) const**



**void inverseScalings([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>&inout) const**



**void inverseColors([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>&inout) const**



**void currentTranslations([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>&inout) const**



**void currentRotations([array](array "")<T><[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)")>&inout) const**



**void currentScalings([array](array "")<T><[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.")>&inout) const**



**void currentColors([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>&inout) const**



**void getMeshes([array](array "")<T><uint16>@&out) const**



**void setMeshes([array](array "")<T><uint16>@)**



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



**void getMorphs([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>@&out) const**



**void setMorphs([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>@)**



**void animateMorphs([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**



**void forwardMorphs([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>&out) const**



**void inverseMorphs([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>&inout) const**



**void currentMorphs([array](array "")<T><[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.")>&inout) const**



### Properties

**[vec4](vec4 "Represents a 4D point/vector; an x,y,z,w set.") tint**

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint16 clickScript**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool hide**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") translation**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") scaling**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)") rotation**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[string](string "") file**

The minimum (x) and maximum (y) intensity of the light during flashing.

