### Overview
Represents the render information of the sky for the background, affects the lighting of the room.

Properties are the current state used, to change these either change directly or with the "mix" functions.

The mix functions change the current state to the desired state over time seconds, and wait delay seconds before starting.

Based on an implementation by [algts](https://githubmemory.com/repo/algts/opengl_sky).


### Factories
**Atmosphere(float Br = .0025, float Bm = .0003, float g = .9800, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") nitrogen = vec3 ( .650 , .570 , .475 ), float turbidity = 0)**



### Methods

**void mixNitrogen([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") factor, float time, float delay = 0)**



**void mixSunColor([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") factor, float time, float delay = 0)**



**void mixSunDir([vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") factor, float time, float delay = 0)**



**void mixG(float factor, float time, float delay = 0)**



**void mixBr(float factor, float time, float delay = 0)**



**void mixBm(float factor, float time, float delay = 0)**



**void mixTurbidity(float factor, float time, float delay = 0)**



**void stop()**



### Properties

**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") nitrogen**



**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") sunColor**



**[vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") sunDir**



**float g**



**float Br**



**float Bm**



**float turbidity**



