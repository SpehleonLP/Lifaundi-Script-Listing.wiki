### Global Functions
**[LightComponent](LightComponent "")@ GetLight([GameObject](GameObject "")@)**



### Factories
**LightComponent([GameObject](GameObject "")@)**



### Methods

**[LightInfo](LightComponent#LightInfo "") getChannel(uint id) const**



**void setChannel(uint id, [LightInfo](LightComponent#LightInfo ""))**



### Properties

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") offset**



**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction**



**float spotlight**



**float directionConstant**



**float radius**



**float solidity**



**bool on**



**bool castShadows**



# LightInfo
### Constructors
**LightInfo()**



**LightInfo()**



**LightInfo([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") color, [vec2](vec2 "Represents a 2D point/vector; an x,y pair.") intensity, float hz = - 1, float offset = 0)**



### Methods

**float currentIntensity() const**



### Properties

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") color**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") intensity**



**float hz**



**float offset**



