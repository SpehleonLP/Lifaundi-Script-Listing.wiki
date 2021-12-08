### Global Functions
**void over([MeshComponent](MeshComponent "")@)**



### Factories
**[MeshComponent](MeshComponent "")@ GetMesh([GameObject](GameObject "")@, int = - 1)**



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



**bool paused**



**[string](string "") animation**



**const [regex](regex "")@ animation**



**bool isDecal**



**int index**



**[string](string "") name**



**uint count**



# BlendTree
### Overview
A blend tree provides a way to blend multiple animations; such as creating an animation half way between walk and run, smoothly interpolating between a walk and run animation; Up to 4 animations may be blended at once.

Parameters for the blend tree (e.g. what parameters you can set as referenced below, and what animations they affect) are set in the blend tree's JSON file.

The blend tree is allowed to run coroutines to keep track of animation state separately from object state. 


### Factories
**[BlendTree](BlendTree "")@ GetBlendTree([GameObject](GameObject "")@, int = - 1)**



**[BlendTree](BlendTree "")@ GetBlendTree([MeshComponent](MeshComponent "")@)**



### Methods

**void mixParameter([string](string ""), float, float)**



**void set\_parameter([string](string ""), float) const**



**void wakeUp()**



**void playAnimation(int layer, [string](string ""), float rate = 1.f, int loops = 0, float mixTime = 0)**

Animations may be played on multiple layers; such as playing a walk animation on layer 0, and a pickup animation on layer 1 will create a pickup-while-walking animation.

**bool stopAnimation(int layer)**



**void stopAllAnimations()**



**void set\_weight(int layer, float, float = 0)**



**void setDebugMode(bool)**



**bool getDebugMode() const**



### Properties

**bool sleepy**



**float parameter**



**[string](string "") treeName**



**[string](string "") meshName**



**[string](string "") mask**



**bool additive**



**float weight**



