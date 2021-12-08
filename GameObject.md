### Factories
**GameObject(uint, [array](array "")<T><uint>)**



**GameObject(uint = 0, uint = 0)**



**[GameObject](GameObject "")@ GetVehicle([GameObject](GameObject "")@)**



**[GameObject](GameObject "")@ GetSelected()**



**[GameObject](GameObject "")@ GetMainCamera()**



**[GameObject](GameObject "")@ GetPointer()**



### Methods

**bool hasCoroutine()**



**void kill()**



**bool subscribe([ScriptObject](ScriptObject "")@, int, int = - 1)**

Tell an object that you want to receive any messages it publishes.

**bool unsubscribe([ScriptObject](ScriptObject "")@, int)**



**bool publish(int, ? _P1_ = null, ? _P2 = null, float delay = 0.f)**

Send a message number to any object that has subscribed to this object. E.g. a weather service object can publish updates to anyone interested.

**bool hasCallback(int) const**



**bool send(int id, [ScriptObject](ScriptObject "")@ to, ? _P1_ = null, ? _P2 = null, float delay = 0.f)**



**bool get\_bad()**

True of the object has allready been Kill()ed e.g. is trying to be deleted.

**bool get\_IsPaused()**



**[GameObject](GameObject "")@ clone()**



**[CameraComponent](CameraComponent "")@ camera()**



**const [CameraComponent](CameraComponent "")@ camera() const**



**bool IsOnScreen() const**



**bool isTouching([GameObject](GameObject "")@) const**



**bool isVisible([GameObject](GameObject "")@) const**



**bool playSound([string](string ""), float = 1.f)**



**bool loopSound([string](string ""), float = 1.f)**



**void stopSound()**



**bool stimulate([GameObject](GameObject "")@, int, float) const**



**int stimulate([GameObjectRange](GameObjectRange "")@, int, float) const**



**bool vocalize([string](string ""), float volume = 1.f, float pitch = .0f, float frequency = .0f, float delay = 0.f)**

Create creature babble for the string with the object's voice number.

**void shout([string](string ""))**

Sends a spoken command to anyone that can see it.

**void shout([string](string ""), [GameObject](GameObject "")@)**

Sends a spoken command to a specific object.

**void shout([string](string ""), [GameObjectRange](GameObjectRange "")@)**

Sends a spoken command to a group of objects.

**bool IsSomewhere() const**



**bool InVehicle() const**



**bool IsAttached() const**



**bool IsAutonomous() const**



**bool AttachTo([GameObject](GameObject "")@, [string](string "") = "") const**



**bool FloatRelative([GameObject](GameObject "")@) const**



**bool IsRelativeTo([GameObject](GameObject "")@) const**



**[GameObject](GameObject "")@ GetAttached() const**



**[GameObject](GameObject "")@ GetVehicle() const**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") GetPosition() const**



**void SetPosition([vec2](vec2 "Represents a 2D point/vector; an x,y pair."))**



**[quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)") GetRotation() const**



**void SetRotation([quat](quat "Represents a 3D rotation; can be thought of as an angle/axis pair. In specific: 
 x = axis.x * sin(angle/2) 
y = axis.y * sin(angle/2) 
z = axis.z * sin(angle/2) 
w = cos(angle/2)"))**



**float GetScaling() const**



**void SetScaling(float)**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") GetVelocity() const**



**void SetVelocity([vec2](vec2 "Represents a 2D point/vector; an x,y pair."))**



**void SetForwardVelocity([vec2](vec2 "Represents a 2D point/vector; an x,y pair."))**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") GetForwardVelocity()**



**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") GetOmega() const**



**void SetOmega([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple."))**



**bool SafePosition([vec2](vec2 "Represents a 2D point/vector; an x,y pair."))**



**bool SafeTransform([Location](Location "Locations represent metaroom/position pairs."))**



**uint noSmells() const**



**bool isEmitting() const**



**void clearSmell(int = - 1)**

stop emitting the given smell, -1 for all smells.

### Operators

**void opCast(?&out)**



**[ScriptObject](ScriptObject "")@ @= [GameObject](GameObject "")**



### Properties

**const float timerPeriod**



**float density**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float drag**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float friction**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float elasticity**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float angDrag**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool timerPolite**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool timerActive**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool timerOneShot**

The minimum (x) and maximum (y) intensity of the light during flashing.

**int typeId**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[string](string "") typeName**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[Category](Category "") category**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool creaturePermission**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool mousable**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool carryable**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool portable**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool sufferGravity**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool invisible**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool immobile**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[GameObject](GameObject "")@ holding**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[GameObject](GameObject "")@ heldBy**

The minimum (x) and maximum (y) intensity of the light during flashing.

**int voice**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[Location](Location "Locations represent metaroom/position pairs.") transform**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool lockRotation**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float drawDistance**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float top**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float bottom**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float left**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float right**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float smell**

The minimum (x) and maximum (y) intensity of the light during flashing.

