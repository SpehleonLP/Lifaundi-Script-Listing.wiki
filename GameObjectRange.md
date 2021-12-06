### Global Functions
**[GameObjectRange](GameObjectRange "")@ GetTouching([GameObject](GameObject "")@, [CategoryFilter](CategoryFilter "") = true)**

**[GameObjectRange](GameObjectRange "")@ GetTouching([GameObject](GameObject "")@, [string](string ""))**

**[GameObjectRange](GameObjectRange "")@ GetVisible([GameObject](GameObject "")@, [CategoryFilter](CategoryFilter "") = true)**

**[GameObjectRange](GameObjectRange "")@ GetVisible([GameObject](GameObject "")@, [string](string ""))**

**[GameObjectRange](GameObjectRange "")@ ObjectsAtLocation([Location](Location ""), [box2F](box2F "") box, [CategoryFilter](CategoryFilter "") = true)**

**[GameObjectRange](GameObjectRange "")@ ObjectsAtLocation([Location](Location ""), [box2F](box2F "") box, [string](string ""))**

**[GameObjectRange](GameObjectRange "")@ ObjectsInMetaroom([Location](Location ""), [CategoryFilter](CategoryFilter "") = true)**

**[GameObjectRange](GameObjectRange "")@ ObjectsInMetaroom([Location](Location ""), [string](string ""))**

**[GameObjectRange](GameObjectRange "")@ ObjectsAtPoint([Location](Location ""), [CategoryFilter](CategoryFilter "") = true)**

**[GameObjectRange](GameObjectRange "")@ ObjectsAtPoint([Location](Location ""), [string](string ""))**

**[GameObjectRange](GameObjectRange "")@ Objects([CategoryFilter](CategoryFilter "") category)**

**[GameObjectRange](GameObjectRange "")@ Objects([string](string ""))**

### Methods
**bool random([GameObject](GameObject "")@&out, [vec2](vec2 "")&out) const**

**bool front([GameObject](GameObject "")@&out, [vec2](vec2 "")&out) const**

**[GameObjectRange](GameObjectRange "")@ shuffle() const**

**void popFront()**

### Properties
**[GameObject](GameObject "")@ random**

**[GameObject](GameObject "")@ front**

**[vec2](vec2 "") offset**

