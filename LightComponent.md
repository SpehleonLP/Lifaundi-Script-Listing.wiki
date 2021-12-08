### Global Functions
**[LightComponent](LightComponent "")@ GetLight([GameObject](GameObject "")@)**



### Factories
**[LightComponent](LightComponent "")@ GetLight([GameObject](GameObject "")@)**



### Methods

**[LightInfo](LightComponent#LightInfo "") getChannel(uint id) const**



**void setChannel(uint id, [LightInfo](LightComponent#LightInfo ""))**

Lights may have up to 4 channels for color information.

### Properties

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") offset**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float spotlight**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float falloff**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float radius**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float solidity**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool on**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool containedInRooms**

The minimum (x) and maximum (y) intensity of the light during flashing.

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

The minimum (x) and maximum (y) intensity of the light during flashing.

**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") intensity**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float hz**

The minimum (x) and maximum (y) intensity of the light during flashing.

**float offset**

The minimum (x) and maximum (y) intensity of the light during flashing.

