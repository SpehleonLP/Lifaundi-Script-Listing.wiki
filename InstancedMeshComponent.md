# Methods
### bool empty() const

### uint size() const

### void clearAll() const

### void clearArrays() const

### void clearAnimation() const

### bool flushChanges() const

### bool canRender() const

### [string](string "") getError() const

### void getRoots([array](array "")<T>@&out  = 

### void getTranslations([array](array "")<T>@&out  = 

### void getRotations([array](array "")<T>@&out  = 

### void getScalings([array](array "")<T>@&out  = 

### void getColors([array](array "")<T>@&out  = 

### void setRoots([array](array "")<T>@  = 

### void setTranslations([array](array "")<T>@  = 

### void setRotations([array](array "")<T>@  = 

### void setScalings([array](array "")<T>@  = 

### void setColors([array](array "")<T>@  = 

### void animateTranslations([array](array "")<T>@  = 

### void animateRotations([array](array "")<T>@  = 

### void animateScalings([array](array "")<T>@  = 

### void animateColors([array](array "")<T>@  = 

### void setFPS(float fps = 

### float getFPS() const

### uint getChildren(uint  = 

### uint getChildren(uint  = 

### uint getDepth(uint  = 

### void forwardRotations([array](array "")<T>&out  = 

### void forwardScalings([array](array "")<T>&out  = 

### void forwardColors([array](array "")<T>&out  = 

### void inverseRotations([array](array "")<T>&inout  = 

### void inverseScalings([array](array "")<T>&inout  = 

### void inverseColors([array](array "")<T>&inout  = 

### void currentTranslations([array](array "")<T>&inout  = 

### void currentRotations([array](array "")<T>&inout  = 

### void currentScalings([array](array "")<T>&inout  = 

### void currentColors([array](array "")<T>&inout  = 

### void getMeshes([array](array "")<T>@&out  = 

### void setMeshes([array](array "")<T>@  = 

### int getNodeId([string](string "")  = 

### int getNodeId([Regex](Regex "")@  = 

### const [string](string "")&inout getNodeName(int id = 

### int getMeshId([string](string "")  = 

### int getMeshId([Regex](Regex "")@  = 

### const [string](string "")&inout getMeshName(int id = 

### bool relativeNodeTransform(int  = 

### void getMorphs([array](array "")<T>@&out  = 

### void setMorphs([array](array "")<T>@  = 

### void animateMorphs([array](array "")<T>@  = 

### void forwardMorphs([array](array "")<T>&out  = 

### void inverseMorphs([array](array "")<T>&inout  = 

### void currentMorphs([array](array "")<T>&inout  = 

# Properties
### uint16 clickScript

### [string](string "") file

### bool hide

### [quat](quat "") rotation

### [vec3](vec3 "") scaling

### [vec4](vec4 "") tint

### [vec3](vec3 "") translation

