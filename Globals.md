### Properties
**const int8 ::CHAR_MIN**

**const int8 ::CHAR_MAX**

**const uint8 ::UCHAR_MAX**

**const int16 ::SHRT_MIN**

**const int16 ::SHRT_MAX**

**const uint16 ::USHRT_MAX**

**const int ::INT_MIN**

**const int ::INT_MAX**

**const uint ::UINT_MAX**

**const int64 ::LONG_MIN**

**const int64 ::LONG_MAX**

**const uint64 ::ULONG_MAX**

**const float PortComponent::SnapDistance**

**const float PortComponent::WarnDistance**

### Functions
**[string](string "") formatInt(int64 val, const [string](string "") options = "", uint width = 0)**

**[string](string "") formatUInt(uint64 val, const [string](string "") options = "", uint width = 0)**

**[string](string "") formatFloat(double val, const [string](string "") options = "", uint width = 0, uint precision = 0)**

**int64 parseInt(const [string](string ""), uint base = 10, uint&out byteCount = 0)**

**uint64 parseUInt(const [string](string ""), uint base = 10, uint&out byteCount = 0)**

**double parseFloat(const [string](string ""), uint&out byteCount = 0)**

**int64 clamp(int64, int64, int64)**

**int64 min(int64, int64)**

**int64 max(int64, int64)**

**[string](string "") normalize([string](string ""))**

**bool hasCoroutine()**

**bool isCoroutine()**

**void Lock()**

**void Unlock()**

**bool CompileDelegate(?&out delegate, const [string](string ""))**

**void wait(float)**

**bool Broadcast(int id, ? _P1_ = null, ? _P2_ = null, float delay = 0.f)**

**void throw(? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

**void assert(bool, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

**[string](string "") GetExceptionString()**

**void LOG(int level, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

**void LOG\_IF(int level, bool, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

**void Print(? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

**void Println(? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

**int no\_type([string](string ""))**

**int no\_type(const [ScriptObject](ScriptObject "")@)**

**[GameObjectPtr](GameObjectPtr "")@ GetAttention(const [GameObject](GameObject "")@ it)**

**bool Distance([GameObject](GameObject "")@, [GameObject](GameObject "")@, [vec2](vec2 "Represents a 2D point/vector; an x,y pair.")&out)**

**bool Inject([GameObject](GameObject "")@, int, float, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f)**

**int Inject([GameObjectRange](GameObjectRange "")@, int, float, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f)**

**bool Nudge([GameObject](GameObject "")@, int noun, int verb, float strength)**

**int Nudge([GameObjectRange](GameObjectRange "")@, int noun, int verb, float strength)**

**[Creature](Creature "")@ firstCreature()**

**[Creature](Creature "")@ lastCreature()**

**int typeinfo(const [string](string ""))**

**uint Catalogue::getIndex([string](string ""), [string](string ""))**

**[string](string "") Catalogue::getString([string](string ""), int)**

**uint Catalogue::getLength([string](string ""))**

**void PlayEvent([FMOD_GUID](FMOD_GUID ""))**

**bool PlayEvent([string](string ""))**

**bool RoomPlayEvent([string](string ""))**

**bool SoundEffect([Location](Location "Locations represent metaroom/position pairs."), [string](string ""), float volume = 1.f, float pitch = 0.f, float frequency = 0.f, float delay = 0.f)**

[Fluid::Nutrient](Fluid__Nutrient)

[Fluid::Unit](Fluid__Unit)

[UI::ModifierKeys](UI__ModifierKeys)

