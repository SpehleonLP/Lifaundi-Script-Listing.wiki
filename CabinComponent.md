### Overview
The cabin is the area in which agents inside the vehicle are kept. The rectangle is relative to the position of the vehicle.
### Global Functions
**[GameObject](GameObject "")@ GetVehicle([GameObject](GameObject "")@)**



### Factories
**[CabinComponent](CabinComponent "")@ GetCabin([GameObject](GameObject "")@)**



### Methods

**bool loadBackground([string](string ""))**



**uint getPassengers([CategoryFilter](Category#CategoryFilter "") = false)**



**uint dropPassengers([CategoryFilter](Category#CategoryFilter "") = true)**



**uint getPassengers(const [string](string ""))**



**uint dropPassengers(const [string](string ""))**



**bool getPassenger([GameObject](GameObject "")@)**



**bool dropPassenger([GameObject](GameObject "")@)**



### Properties

**bool leaky**



**bool greedy**



**bool canSeeWithin**



**bool canSeeIn**



**bool canSeeOut**



**[CategoryFilter](Category#CategoryFilter "") greedyFilter**



**int capacity**



**[box2F](box2F "") dimensions**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") offset**



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") size**



