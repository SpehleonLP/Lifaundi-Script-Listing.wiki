### Methods
**bool empty() const**

**uint size() const**

**void clearAll() const**

**void clearArrays() const**

**void clearAnimation() const**

**bool flushChanges() const**

**bool canRender() const**

**[string](string "") getError() const**

**void getRoots([array](array "")<T>@&out) const**

**void getTranslations([array](array "")<T>@&out) const**

**void getRotations([array](array "")<T>@&out) const**

**void getScalings([array](array "")<T>@&out) const**

**void getColors([array](array "")<T>@&out) const**

**void setRoots([array](array "")<T>@)**

**void setTranslations([array](array "")<T>@)**

**void setRotations([array](array "")<T>@)**

**void setScalings([array](array "")<T>@)**

**void setColors([array](array "")<T>@)**

**void animateTranslations([array](array "")<T>@, [array](array "")<T>@ times, [array](array "")<T>@ values, int loops = 0)**

**void animateRotations([array](array "")<T>@, [array](array "")<T>@ times, [array](array "")<T>@ values, int loops = 0)**

**void animateScalings([array](array "")<T>@, [array](array "")<T>@ times, [array](array "")<T>@ values, int loops = 0)**

**void animateColors([array](array "")<T>@, [array](array "")<T>@ times, [array](array "")<T>@ values, int loops = 0)**

**void setFPS(float fps, bool stagger = true)**

**float getFPS() const**

**uint getChildren(uint) const**

**uint getChildren(uint, [array](array "")<T>&out) const**

**uint getDepth(uint) const**

**void forwardRotations([array](array "")<T>&out) const**

**void forwardScalings([array](array "")<T>&out) const**

**void forwardColors([array](array "")<T>&out) const**

**void inverseRotations([array](array "")<T>&inout) const**

**void inverseScalings([array](array "")<T>&inout) const**

**void inverseColors([array](array "")<T>&inout) const**

**void currentTranslations([array](array "")<T>&inout) const**

**void currentRotations([array](array "")<T>&inout) const**

**void currentScalings([array](array "")<T>&inout) const**

**void currentColors([array](array "")<T>&inout) const**

**void getMeshes([array](array "")<T>@&out) const**

**void setMeshes([array](array "")<T>@)**

**int getNodeId([string](string "")) const**

**int getNodeId([Regex](Regex "")@, int begin, int root = - 1) const**

**const [string](string "")&inout getNodeName(int id) const**

**int getMeshId([string](string "")) const**

**int getMeshId([Regex](Regex "")@, int begin) const**

**const [string](string "")&inout getMeshName(int id) const**

**bool relativeNodeTransform(int, int, [vec3](vec3 "")&out translation, [quat](quat "")&out rotation, [vec3](vec3 "")&out scaling) const**

**void getMorphs([array](array "")<T>@&out) const**

**void setMorphs([array](array "")<T>@)**

**void animateMorphs([array](array "")<T>@, [array](array "")<T>@ times, [array](array "")<T>@ values, int loops = 0)**

**void forwardMorphs([array](array "")<T>&out) const**

**void inverseMorphs([array](array "")<T>&inout) const**

**void currentMorphs([array](array "")<T>&inout) const**

### Properties
**[vec4](vec4 "") tint**

**uint16 clickScript**

**bool hide**

**[vec3](vec3 "") translation**

**[vec3](vec3 "") scaling**

**[quat](quat "") rotation**

**[vec3](vec3 "") translation**

**[vec3](vec3 "") scaling**

**[quat](quat "") rotation**

**[string](string "") file**

