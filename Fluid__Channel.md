### Factories
**Fluid::Channel()**

### Methods
**bool attach([GameObject](GameObject "")@, const [string](string "")) const**

**void toggle()**

**float getFlowRate()**

**bool setFlowCallback([ScriptObject](ScriptObject "")@, int id, float minFlowRate, float maxFlowRate, int enterMessageNo, int exitMessageNo = - 1) const**

**bool setPressureCallback([ScriptObject](ScriptObject "")@, int id, float minFlowRate, float maxFlowRate, int enterMessageNo, int exitMessageNo = - 1) const**

### Properties
**[vec3](vec3 "") direction**

**float radius**

**float cosine**

**float length**

**float height**

**float strength**

**float inletRadius**

**float outletRadius**

**[Location](Location "") transform**

**bool open**

**[Fluid::Reservoir](Fluid__Reservoir "")@ reservoir**

