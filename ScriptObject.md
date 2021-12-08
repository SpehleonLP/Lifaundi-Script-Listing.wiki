### Factories
**ScriptObject()**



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



