### Factories
**[LightComponent](LightComponent "")@ GetLight([GameObject](GameObject "")@)**



### Methods

**[LightInfo](LightComponent#LightInfo "") getChannel(uint id) const**



**void setChannel(uint id, [LightInfo](LightComponent#LightInfo ""))**

Lights may have up to 4 channels for color information.

### Properties

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") offset**



**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction**



**float spotlight**



**float falloff**



**float radius**



**float solidity**



**bool on**



**bool containedInRooms**



# Light
| Name | Value | Description |
| --- | --- | --- |
| Channels | 4 |  |

# LightInfo
### Constructors
**LightInfo()**



**LightInfo([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") color, [vec2](vec2 "Represents a 2D point/vector; an x,y pair.") intensity, float hz = - 1, float offset = 0)**



### Methods

**float currentIntensity() const**

Calculate current intensity, accounting for Hz.

### Properties

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") color**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") intensity**



**float hz**



**float offset**



