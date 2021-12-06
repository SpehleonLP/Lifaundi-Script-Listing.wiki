### Overview
Represents a 3D point/vector; an x,y,z triple.
### Constructors
**vec3()**

**vec3()**

**vec3(float, float, float)**

**vec3(float)**

**vec3([vec2](vec2 ""), float)**

**vec3(float, [vec2](vec2 ""))**

**vec3([vec4](vec4 ""))**

### Operators
**[vec3](vec3 "")&inout = [vec3](vec3 "") *+=* const [vec3](vec3 "")**

### Properties
**float x**

**float y**

**float z**

**[vec2](vec2 "") xy**

**[vec2](vec2 "") xz**

**[vec2](vec2 "") yx**

**[vec2](vec2 "") yz**

**[vec2](vec2 "") zx**

**[vec2](vec2 "") zy**

### Global Functions
**vec3(const [vec3](vec3 ""), const [vec3](vec3 ""), float)**

**vec3(const [quat](quat ""))**

**vec3(const [quat](quat ""))**

**vec3(const [quat](quat ""))**

**vec3(const [quat](quat ""))**

**vec3(const [quat](quat ""))**

**vec3(const [quat](quat ""), const [quat](quat ""))**

**vec3(const [quat](quat ""), const [quat](quat ""))**

**vec3(const [quat](quat ""), const [quat](quat ""), float)**

**vec3([GameObject](GameObject "")@, int = - 1)**

**vec3([SpriteComponent](SpriteComponent "")@)**

**vec3([GameObject](GameObject "")@, int = - 1)**

**vec3([GameObject](GameObject "")@, int = - 1)**

**vec3([GameObject](GameObject "")@, int = - 1)**

**vec3([MeshComponent](MeshComponent "")@)**

**vec3([GameObject](GameObject "")@, int = - 1)**

**vec3([MeshComponent](MeshComponent "")@)**

**vec3([GameObject](GameObject "")@, int = - 1)**

**vec3([GameObject](GameObject "")@, int = - 1)**

**vec3([Box2F](Box2F ""), [Box2F](Box2F ""))**

**vec3(const [Box2F](Box2F ""), const [Box2F](Box2F ""))**

**vec3(const [Box2F](Box2F ""), const [Box2F](Box2F ""))**

**vec3([Box2F](Box2F ""), [vec2](vec2 ""))**

**vec3([Location](Location ""))**

**vec3([GameObject](GameObject "")@)**

**vec3([string](string ""))**

**vec3([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**

**vec3([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**

**vec3(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**

**vec3([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@, [Direction](Direction "") direction, [Alignment](Alignment "") alignment = Alignment :: Center, int offset = 0)**

**vec3([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@)**

**vec3([Metaroom](Metaroom "")@)**

**vec3(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**

**vec3([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int, float)**

**vec3([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int)**

**vec3([Location](Location ""), [Location](Location ""), [vec2](vec2 "")&out)**

**vec3([Location](Location ""), [Location](Location ""))**

**vec3([CollisionData](CollisionData "")&out, [Location](Location ""), [vec2](vec2 ""), int = 0)**

**vec3([CollisionData](CollisionData "")&out, [Location](Location ""), [vec2](vec2 ""), int = 0)**

**vec3([GameObject](GameObject "")@)**

**vec3([GameObject](GameObject "")@)**

**vec3(const [GameObject](GameObject "")@ it)**

**vec3([Genome::Type](Genome__Type ""), const [string](string ""), float chance)**

**vec3([Genome::Type](Genome__Type ""), const [string](string ""), const [string](string ""), float chance)**

**vec3([string](string "") genus, [Genome::GenomeBuilder](Genome__GenomeBuilder "")@)**

**vec3([GenomeSlot](GenomeSlot "")@)**

**vec3([GameObject](GameObject "")@)**

**vec3(const [Genome](Genome "")@, const [Genome](Genome "")@)**

**vec3(const [Genome](Genome "")@, const [Genome](Genome "")@)**

**vec3([Genome](Genome "")@, [Genome](Genome "")@, int = 1, float = .5)**

**vec3([Location](Location "") where, float amount, float temp = 20, float ph = 7, float salt = 0, float vitamin = 0, float mineral = 0)**

**vec3([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**vec3([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**vec3([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**vec3([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**vec3([Location](Location ""))**

**vec3([Location](Location ""))**

**vec3([GameObject](GameObject "")@, const [string](string ""), [GameObject](GameObject "")@, const [string](string ""))**

**vec3([GameObject](GameObject "")@)**

**vec3([GameObject](GameObject "")@)**

**vec3([GameObject](GameObject "")@, [CategoryFilter](CategoryFilter "") = true)**

**vec3([GameObject](GameObject "")@, [string](string ""))**

**vec3([GameObject](GameObject "")@, [CategoryFilter](CategoryFilter "") = true)**

**vec3([GameObject](GameObject "")@, [string](string ""))**

**vec3([Location](Location ""), [Box2F](Box2F "") box, [CategoryFilter](CategoryFilter "") = true)**

**vec3([Location](Location ""), [Box2F](Box2F "") box, [string](string ""))**

**vec3([Location](Location ""), [CategoryFilter](CategoryFilter "") = true)**

**vec3([Location](Location ""), [string](string ""))**

**vec3([Location](Location ""), [CategoryFilter](CategoryFilter "") = true)**

**vec3([Location](Location ""), [string](string ""))**

**vec3([CategoryFilter](CategoryFilter "") category)**

**vec3([string](string ""))**

**vec3([GameObject](GameObject "")@)**

**vec3()**

**vec3(const [GameObject](GameObject "")@ it)**

**vec3(const [GameObject](GameObject "")@ it)**

**vec3([GameObject](GameObject "")@, [GameObject](GameObject "")@, [vec2](vec2 "")&out)**

**vec3([GameObject](GameObject "")@, int, float, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f)**

**vec3([GameObjectRange](GameObjectRange "")@, int, float, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f)**

**vec3([GameObject](GameObject "")@, int noun, int verb, float strength)**

**vec3([GameObjectRange](GameObjectRange "")@, int noun, int verb, float strength)**

**vec3()**

**vec3()**

**vec3()**

**vec3(const [string](string ""))**

**vec3(const [string](string ""))**

**vec3(const [string](string ""))**

**vec3()**

**vec3()**

**vec3(const [string](string ""))**

**vec3([string](string ""), [string](string ""))**

**vec3([string](string ""), int)**

**vec3([string](string ""))**

**vec3()**

**vec3(const [GameObject](GameObject "")@)**

**vec3()**

**vec3([GameObject](GameObject "")@)**

**vec3([GameObject](GameObject "")@)**

**vec3([GameObject](GameObject "")@)**

**vec3([GridLayout](GridLayout "")@)**

**vec3([GameObject](GameObject "")@)**

**vec3()**

**vec3([GridLayout](GridLayout "")@)**

**vec3()**

**vec3([GameObject](GameObject "")@)**

**vec3()**

**vec3()**

**vec3()**

**vec3()**

**vec3()**

**vec3([FMOD_GUID](FMOD_GUID ""))**

**vec3([string](string ""))**

**vec3([string](string ""))**

**vec3([string](string "") path)**

**vec3(int id)**

**vec3([string](string "") author, [string](string "") agent, float minVersion = 0)**

**vec3([Location](Location ""), [string](string ""), float volume = 1.f, float pitch = 0.f, float frequency = 0.f, float delay = 0.f)**

**vec3(int)**

