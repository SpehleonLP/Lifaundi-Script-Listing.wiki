### Factories
**ScriptObject()**



### Methods

**bool hasCoroutine()**



**void kill()**



**bool subscribe([ScriptObject](ScriptObject "")@, int, int = - 1)**



**bool unsubscribe([ScriptObject](ScriptObject "")@, int)**



**bool publish(int, ? _P1_ = null, ? _P2 = null, float delay = 0.f)**



**bool hasCallback(int) const**



**bool send(int id, [ScriptObject](ScriptObject "")@ to, ? _P1_ = null, ? _P2 = null, float delay = 0.f)**



**bool get\_bad()**



**bool get\_IsPaused()**



### Operators

**[GameObject](GameObject "")@ @= *cast< [GameObject](GameObject "")@>*([ScriptObject](ScriptObject ""))**



**void opCast(?&out)**



### Properties

**const float timerPeriod**



**bool timerPolite**



**bool timerActive**



**bool timerOneShot**



**int typeId**



**[string](string "") typeName**



