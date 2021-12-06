# Factories
### GameObject(uint  = 

### GameObject(uint  = 0, uint  = 0)

# Methods
### bool hasCoroutine()

### void kill()

### bool subscribe([ScriptObject](ScriptObject "")@  = 

### bool unsubscribe([ScriptObject](ScriptObject "")@  = 

### bool publish(int  = 

### bool hasCallback(int  = 

### bool send(int id = 

### void opCast(?&out  = 

### bool get\_bad()

### bool get\_IsPaused()

### [ScriptObject](ScriptObject "")@ opImplCast()

### [GameObject](GameObject "")@ clone()

### [CameraComponent](CameraComponent "")@ camera()

### const [CameraComponent](CameraComponent "")@ camera() const

### bool IsOnScreen() const

### bool isTouching([GameObject](GameObject "")@  = 

### bool isVisible([GameObject](GameObject "")@  = 

### bool playSound([string](string "")  = 

### bool loopSound([string](string "")  = 

### void stopSound()

### bool stimulate([GameObject](GameObject "")@  = 

### int stimulate([GameObjectRange](GameObjectRange "")@  = 

### bool vocalize([string](string "")  = 

### void shout([string](string "")  = 

### void shout([string](string "")  = 

### void shout([string](string "")  = 

### bool IsSomewhere() const

### bool InVehicle() const

### bool IsAttached() const

### bool IsAutonomous() const

### bool AttachTo([GameObject](GameObject "")@  = 

### bool FloatRelative([GameObject](GameObject "")@  = 

### bool IsRelativeTo([GameObject](GameObject "")@  = 

### [GameObject](GameObject "")@ GetAttached() const

### [GameObject](GameObject "")@ GetVehicle() const

### [vec2](vec2 "") GetPosition() const

### void SetPosition([vec2](vec2 "")  = 

### [quat](quat "") GetRotation() const

### void SetRotation([quat](quat "")  = 

### float GetScaling() const

### void SetScaling(float  = 

### [vec2](vec2 "") GetVelocity() const

### void SetVelocity([vec2](vec2 "")  = 

### void SetForwardVelocity([vec2](vec2 "")  = 

### [vec2](vec2 "") GetForwardVelocity()

### [vec3](vec3 "") GetOmega() const

### void SetOmega([vec3](vec3 "")  = 

### bool SafePosition([vec2](vec2 "")  = 

### bool SafeTransform([Location](Location "")  = 

### uint noSmells() const

### bool isEmitting() const

### void clearSmell(int  = - 1)

# Properties
### float angDrag

### float bottom

### bool carryable

### [Category](Category "") category

### bool creaturePermission

### float density

### float drag

### float drawDistance

### float elasticity

### float friction

### [GameObject](GameObject "")@ heldBy

### [GameObject](GameObject "")@ holding

### bool immobile

### bool invisible

### float left

### bool lockRotation

### bool mousable

### bool portable

### float right

### float smell

### bool sufferGravity

### bool timerActive

### bool timerOneShot

### float timerPeriod

### bool timerPolite

### float top

### [Location](Location "") transform

### int typeId

### [string](string "") typeName

### int voice

