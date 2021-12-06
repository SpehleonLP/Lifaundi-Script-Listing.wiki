### Global Functions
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

**void getTranslations([array](array "")<T><[vec3](vec3 "")>@&out) const**

**void getRotations([array](array "")<T><[quat](quat "")>@&out) const**

**void getScalings([array](array "")<T><[vec3](vec3 "")>@&out) const**

**void getColors([array](array "")<T><[vec4](vec4 "")>@&out) const**

**void setRoots([array](array "")<T><uint16>@)**

**void setTranslations([array](array "")<T><[vec3](vec3 "")>@)**

**void setRotations([array](array "")<T><[quat](quat "")>@)**

**void setScalings([array](array "")<T><[vec3](vec3 "")>@)**

**void setColors([array](array "")<T><[vec4](vec4 "")>@)**

**void animateTranslations([array](array "")<T><[vec3](vec3 "")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**

**void animateRotations([array](array "")<T><[quat](quat "")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**

**void animateScalings([array](array "")<T><[vec3](vec3 "")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**

**void animateColors([array](array "")<T><[vec4](vec4 "")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**

**void setFPS(float fps, bool stagger = true)**

**float getFPS() const**

**uint getChildren(uint) const**

**uint getChildren(uint, [array](array "")<T><uint16>&out) const**

**uint getDepth(uint) const**

**void forwardRotations([array](array "")<T><[quat](quat "")>&out) const**

**void forwardScalings([array](array "")<T><[vec3](vec3 "")>&out) const**

**void forwardColors([array](array "")<T><[vec4](vec4 "")>&out) const**

**void inverseRotations([array](array "")<T><[quat](quat "")>&inout) const**

**void inverseScalings([array](array "")<T><[vec3](vec3 "")>&inout) const**

**void inverseColors([array](array "")<T><[vec4](vec4 "")>&inout) const**

**void currentTranslations([array](array "")<T><[vec3](vec3 "")>&inout) const**

**void currentRotations([array](array "")<T><[quat](quat "")>&inout) const**

**void currentScalings([array](array "")<T><[vec3](vec3 "")>&inout) const**

**void currentColors([array](array "")<T><[vec4](vec4 "")>&inout) const**

**void getMeshes([array](array "")<T><uint16>@&out) const**

**void setMeshes([array](array "")<T><uint16>@)**

**int getNodeId([string](string "")) const**

**int getNodeId([regex](regex "")@, int begin, int root = - 1) const**

**const [string](string "")&inout getNodeName(int id) const**

**int getMeshId([string](string "")) const**

**int getMeshId([regex](regex "")@, int begin) const**

**const [string](string "")&inout getMeshName(int id) const**

**bool relativeNodeTransform(int, int, [vec3](vec3 "")&out translation, [quat](quat "")&out rotation, [vec3](vec3 "")&out scaling) const**

**void getMorphs([array](array "")<T><[vec4](vec4 "")>@&out) const**

**void setMorphs([array](array "")<T><[vec4](vec4 "")>@)**

**void animateMorphs([array](array "")<T><[vec4](vec4 "")>@, [array](array "")<T><float>@ times, [array](array "")<T><float>@ values, int loops = 0)**

**void forwardMorphs([array](array "")<T><[vec4](vec4 "")>&out) const**

**void inverseMorphs([array](array "")<T><[vec4](vec4 "")>&inout) const**

**void currentMorphs([array](array "")<T><[vec4](vec4 "")>&inout) const**

### Properties
**[vec4](vec4 "") tint**

**uint16 clickScript**

**bool hide**

**[vec3](vec3 "") translation**

**[vec3](vec3 "") scaling**

**[quat](quat "") rotation**

**[string](string "") file**

