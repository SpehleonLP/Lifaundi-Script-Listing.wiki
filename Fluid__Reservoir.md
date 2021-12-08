### Factories
**Fluid::Reservoir([vec2](vec2 "Represents a 2D point/vector; an x,y pair."))**



### Methods

**bool addPipe([Fluid::Reservoir](Fluid__Reservoir "")@, float myHeight = .5f, float itHeight = .5f, float radius = .2f, float length = 1.f)**



**bool getPipe([Fluid::Reservoir](Fluid__Reservoir "")@, float&out h1, float&out h2, float&out radius, float&out length)**



**bool cutPipe([Fluid::Reservoir](Fluid__Reservoir "")@)**



**bool isConnected([Fluid::Reservoir](Fluid__Reservoir "")@)**



**float getPipeHeight([Fluid::Reservoir](Fluid__Reservoir "")@)**



**float getPipeRadius([Fluid::Reservoir](Fluid__Reservoir "")@)**



**float getPipeLength([Fluid::Reservoir](Fluid__Reservoir "")@)**



**bool setPipeHeight([Fluid::Reservoir](Fluid__Reservoir "")@, float)**



**bool setPipeRadius([Fluid::Reservoir](Fluid__Reservoir "")@, float)**



**bool setPipeLength([Fluid::Reservoir](Fluid__Reservoir "")@, float)**



**float capacity() const**



**bool empty() const**



**void clear()**



**float set\_waterLevel() const**



**float set\_fluidLevel() const**



**float set\_waterVolume() const**



**float set\_fluidVolume() const**



**float adjustWater(float)**



**float adjustFluid(float)**



**void addFluid(float amount, float temp, float ph, float salt, float vitamin, float mineral)**



### Properties

**const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.") size**



**float height**



**float width**



**float ph**



**float salt**



**float vitamin**



**float mineral**



**float temperature**



**float waterArea**



**float waterLevel**



**float noLiters**



