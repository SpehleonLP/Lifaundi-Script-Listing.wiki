### Factories
**GameObject(uint, [array](array "")<T>)**

**GameObject(uint = 0, uint = 0)**

### Methods
**bool hasCoroutine()**

**void kill()**

**bool subscribe([ScriptObject](ScriptObject "")@, int, int = - 1)**

**bool unsubscribe([ScriptObject](ScriptObject "")@, int)**

**bool publish(int, ? _P1_ = null, ? _P2 = null, float delay = 0.f)**

**bool hasCallback(int) const**

**bool send(int id, [ScriptObject](ScriptObject "")@ to, ? _P1_ = null, ? _P2 = null, float delay = 0.f)**

**void opCast(?&out)**

**bool get\_bad()**

**bool get\_IsPaused()**

**[ScriptObject](ScriptObject "")@ opImplCast()**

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

**void shout([string](string ""))**

**void shout([string](string ""), [GameObject](GameObject "")@)**

**void shout([string](string ""), [GameObjectRange](GameObjectRange "")@)**

**bool IsSomewhere() const**

**bool InVehicle() const**

**bool IsAttached() const**

**bool IsAutonomous() const**

**bool AttachTo([GameObject](GameObject "")@, [string](string "") = "") const**

**bool FloatRelative([GameObject](GameObject "")@) const**

**bool IsRelativeTo([GameObject](GameObject "")@) const**

**[GameObject](GameObject "")@ GetAttached() const**

**[GameObject](GameObject "")@ GetVehicle() const**

**[vec2](vec2 "") GetPosition() const**

**void SetPosition([vec2](vec2 ""))**

**[quat](quat "") GetRotation() const**

**void SetRotation([quat](quat ""))**

**float GetScaling() const**

**void SetScaling(float)**

**[vec2](vec2 "") GetVelocity() const**

**void SetVelocity([vec2](vec2 ""))**

**void SetForwardVelocity([vec2](vec2 ""))**

**[vec2](vec2 "") GetForwardVelocity()**

**[vec3](vec3 "") GetOmega() const**

**void SetOmega([vec3](vec3 ""))**

**bool SafePosition([vec2](vec2 ""))**

**bool SafeTransform([Location](Location ""))**

**uint noSmells() const**

**bool isEmitting() const**

**void clearSmell(int = - 1)**

### Properties
**float timerPeriod**

**float density**

**float drag**

**float friction**

**float elasticity**

**float angDrag**

**float timerPeriod**

**bool timerPolite**

**bool timerActive**

**bool timerOneShot**

**bool timerPolite**

**bool timerActive**

**bool timerOneShot**

**int typeId**

**[string](string "") typeName**

**[Category](Category "") category**

**bool creaturePermission**

**bool mousable**

**bool carryable**

**bool portable**

**bool sufferGravity**

**bool invisible**

**bool immobile**

**bool mousable**

**bool portable**

**bool carryable**

**bool sufferGravity**

**bool immobile**

**bool invisible**

**[GameObject](GameObject "")@ holding**

**[GameObject](GameObject "")@ heldBy**

**[GameObject](GameObject "")@ holding**

**[GameObject](GameObject "")@ heldBy**

**int voice**

**[Location](Location "") transform**

**bool lockRotation**

**float drawDistance**

**float top**

**float bottom**

**float left**

**float right**

**float top**

**float bottom**

**float left**

**float right**

**float smell**

