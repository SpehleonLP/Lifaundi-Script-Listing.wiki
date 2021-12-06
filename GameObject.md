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

### Operators
**void opCast(?&out)**

### Properties
**const float timerPeriod**

**float density**

**float drag**

**float friction**

**float elasticity**

**float angDrag**

**bool timerPolite**

**bool timerActive**

**bool timerOneShot**

