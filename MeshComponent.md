### Methods
**bool isAnimating()**

**[BlendTree](BlendTree "")@ loadBlendTree(const [string](string ""), [AnimationCallback](AnimationCallback "")@ cb = null, [string](string "") boneNames = string ( ))**

**[string](string "") blendTreeName() const**

**[BlendTree](BlendTree "")@ getBlendTree() const**

**bool playAnimation(const [string](string ""), float rate = 1.f, int loops = 0)**

**bool playAnimation([regex](regex "")@, float rate = 1.f, int loops = 0)**

**void clearAnimation()**

**bool clearBlendTree()**

### Properties
**[vec4](vec4 "") tint**

**uint16 clickScript**

**bool hide**

**[vec3](vec3 "") translation**

**[vec3](vec3 "") scaling**

**[quat](quat "") rotation**

**[string](string "") file**

**bool paused**

**[string](string "") animation**

**const [regex](regex "")@ animation**

**bool isDecal**

**int index**

**[string](string "") name**

**uint count**

### Global Functions
**[MeshComponent](MeshComponent "")@ GetMesh([GameObject](GameObject "")@, int = - 1)**

**void over([MeshComponent](MeshComponent "")@)**

# BlendTree
### Methods
**void mixParameter([string](string ""), float, float)**

**void set\_parameter([string](string ""), float) const**

**void wakeUp()**

**void clear()**

**void playAnimation(int layer, [string](string ""), float rate = 1.f, int loops = 0, float mixTime = 0)**

**bool clearAnimation(int layer)**

**void set\_weight(int layer, float, float = 0)**

**void setEditable()**

**bool getEditable() const**

**void clearEditable()**

### Properties
**bool sleepy**

**float parameter**

**[string](string "") treeName**

**[string](string "") meshName**

**[string](string "") mask**

**bool additive**

**float weight**

### Global Functions
**[BlendTree](BlendTree "")@ GetBlendTree([GameObject](GameObject "")@, int = - 1)**

**[BlendTree](BlendTree "")@ GetBlendTree([MeshComponent](MeshComponent "")@)**

# BlendTree
### Methods
**void mixParameter([string](string ""), float, float)**

**void set\_parameter([string](string ""), float) const**

**void wakeUp()**

**void clear()**

**void playAnimation(int layer, [string](string ""), float rate = 1.f, int loops = 0, float mixTime = 0)**

**bool clearAnimation(int layer)**

**void set\_weight(int layer, float, float = 0)**

**void setEditable()**

**bool getEditable() const**

**void clearEditable()**

### Properties
**bool sleepy**

**float parameter**

**[string](string "") treeName**

**[string](string "") meshName**

**[string](string "") mask**

**bool additive**

**float weight**

### Global Functions
**[BlendTree](BlendTree "")@ GetBlendTree([GameObject](GameObject "")@, int = - 1)**

**[BlendTree](BlendTree "")@ GetBlendTree([MeshComponent](MeshComponent "")@)**

