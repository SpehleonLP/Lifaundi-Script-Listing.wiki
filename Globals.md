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

**bool hasCoroutine()**

Objects may run two scripts at once, but only one can be in a suspended state.  This is true if the suspended slot is already occupied. i.e. if we suspend that script will abort.

**bool isCoroutine()**

Objects may run two scripts at once, but only one can be in a suspended state.  This is true if we occupy the suspended slot. i.e. if another script suspends we will abort.

**void Lock()**

Prevent the object running the script from starting any new scripts.

**void Unlock()**

Allow the object running the script to start new scripts.

**bool CompileDelegate(?&out delegate, const [string](string ""))**



**void wait(float)**



**bool Broadcast(int id, ? _P1_ = null, ? _P2_ = null, float delay = 0.f)**

Send a message to anyone with a subscription to null for the given message Id.

**void throw(? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

Throw an error.

**void assert(bool, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

Throw an error if the condition is true.

**[string](string "") GetExceptionString()**

Retrieve an error thrown by another function, if used outside a try/catch block this will always be an empty string.

**void LOG(int level, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

Write to the log file.

**void LOG\_IF(int level, bool, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**

Write to the log file if the condition is true.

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



**[string](string "") get\_OwnerName()**



**[string](string "") get\_OwnerContact()**



**[string](string "") get\_OwnerHomepage()**



**void set\_OwnerName(const [string](string ""))**



**void set\_OwnerContact(const [string](string ""))**



**void set\_OwnerHomePage(const [string](string ""))**



**[Creature](Creature "")@ Creature::First()**



**[Creature](Creature "")@ Creature::Last()**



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


