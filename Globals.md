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

**float math::fpFromIEEE(uint)**

**uint math::fpToIEEE(float)**

**double math::fpFromIEEE(uint64)**

**uint64 math::fpToIEEE(double)**

**bool math::closeTo(float, float, float = 0.00001f)**

**bool math::closeTo(double, double, double = 0.0000000001)**

**float math::cos(float)**

**float math::sin(float)**

**float math::tan(float)**

**float math::acos(float)**

**float math::asin(float)**

**float math::atan(float)**

**float math::atan2(float, float)**

**float math::cosh(float)**

**float math::sinh(float)**

**float math::tanh(float)**

**float math::log(float)**

**float math::log10(float)**

**float math::pow(float, float)**

**float math::sqrt(float)**

**float math::ceil(float)**

**float math::abs(float)**

**float math::floor(float)**

**float math::fraction(float)**

**int math::random()**

**int math::random(int, int)**

**int math::randomSign()**

**double math::nan()**

**double math::randomF()**

**double math::randomF(double, double)**

**double math::clamp(double, double, double)**

**double math::min(double, double)**

**double math::max(double, double)**

**double math::mix(double, double, double)**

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

**[dictionary](dictionary "")@ dictionary::LoadFromText([string](string ""))**

**[dictionary](dictionary "")@ dictionary::LoadFromBinary([string](string ""))**

**void dictionary::SaveToText(const [dictionary](dictionary "")@, [string](string ""))**

**void dictionary::SaveToBinary(const [dictionary](dictionary "")@, [string](string ""))**

**int no\_type([string](string ""))**

**int no\_type(const [ScriptObject](ScriptObject "")@)**

**[GameObjectPtr](GameObjectPtr "")@ GetAttention(const [GameObject](GameObject "")@ it)**

**[TextComponent](TextComponent "")@ GetText([GameObject](GameObject "")@, int = - 1)**

**[GameObject](GameObject "")@ Genome::GetSelected()**

**bool Genome::SetSelected(const [GameObject](GameObject "")@ it)**

**bool Genome::IsSelected(const [GameObject](GameObject "")@ it)**

**bool Distance([GameObject](GameObject "")@, [GameObject](GameObject "")@, [vec2](vec2 "")&out)**

**bool Inject([GameObject](GameObject "")@, int, float, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f)**

**int Inject([GameObjectRange](GameObjectRange "")@, int, float, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f, uint8 = 0, float = 0.f)**

**bool Nudge([GameObject](GameObject "")@, int noun, int verb, float strength)**

**int Nudge([GameObjectRange](GameObjectRange "")@, int noun, int verb, float strength)**

**[string](string "") get\_OwnerName()**

**[string](string "") get\_OwnerContact()**

**[string](string "") get\_OwnerHomepage()**

**void set\_OwnerName(const [string](string ""))**

**void set\_OwnerContact(const [string](string ""))**

**void set\_OwnerHomePage(const [string](string ""))**

**[Creature](Creature "")@ firstCreature()**

**[Creature](Creature "")@ lastCreature()**

**int typeinfo(const [string](string ""))**

**uint Catalogue::getIndex([string](string ""), [string](string ""))**

**[string](string "") Catalogue::getString([string](string ""), int)**

**uint Catalogue::getLength([string](string ""))**

**void PlayEvent([FMOD_GUID](FMOD_GUID ""))**

**bool PlayEvent([string](string ""))**

**bool RoomPlayEvent([string](string ""))**

**[Agent](Agent "")@ GetAgent([string](string "") path)**

**[Agent](Agent "")@ GetAgent(int id)**

**[Agent](Agent "")@ GetAgent([string](string "") author, [string](string "") agent, float minVersion = 0)**

**bool SoundEffect([Location](Location ""), [string](string ""), float volume = 1.f, float pitch = 0.f, float frequency = 0.f, float delay = 0.f)**

[Fluid::Nutrient](Fluid__Nutrient)

[Fluid::Unit](Fluid__Unit)

[UI::ModifierKeys](UI__ModifierKeys)

