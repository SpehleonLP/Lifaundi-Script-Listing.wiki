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

**int Debug::DebugBlit**

**bool Debug::DrawRooms**

**bool Debug::DrawRoomNodes**

**bool Debug::DrawRoomColoring**

**bool Debug::DrawCollision**

**bool Debug::DrawVisible**

**bool Debug::DrawObjectTree**

**bool Debug::DrawDepthBuffer**

**bool Debug::DrawLightFields**

**bool Debug::HideForeground**

**bool Debug::PrintCollision**

**bool Debug::InfiniteScroll**

**bool Debug::DrawBoundingBoxes**

**bool Debug::DrawPivots**

**bool Debug::PrintHoverInfo**

**bool Debug::PrintMouseCoordinates**

**bool Debug::PrintMouseRoomId**

**bool Debug::DisplayFontAtlas**

**bool Debug::DrawBlendTreeDetails**

**bool Debug::DrawBlendTreeWeights**

**bool Debug::DisableFluidFlow**

**int Debug::DrawCaLevels**

**int Debug::BreakpointRoom**

**const bool Settings::Graphics::haveVsync**

**const bool Settings::Graphics::haveAdaptiveSync**

**bool Settings::Graphics::preferAdaptiveSync**

**bool Settings::Graphics::allowVSync**

**bool Settings::Graphics::allowFrameLimit**

**int Settings::Graphics::FrameLimit**

**int Settings::Graphics::MaxLights**

**float Settings::Graphics::LightBoost**

**float Settings::Graphics::TextScale**

**float Settings::Graphics::MinTextScale**

**float Settings::Graphics::kerning**

**float Settings::Graphics::leading**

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

**[BlendTree](BlendTree "")@ GetBlendTree([GameObject](GameObject "")@, int = - 1)**

**[BlendTree](BlendTree "")@ GetBlendTree([MeshComponent](MeshComponent "")@)**

**[MeshComponent](MeshComponent "")@ GetMesh([GameObject](GameObject "")@, int = - 1)**

**[TextComponent](TextComponent "")@ GetText([GameObject](GameObject "")@, int = - 1)**

**[Metaroom](Metaroom "")@ Metaroom::Get([Location](Location ""))**

**[Metaroom](Metaroom "")@ Metaroom::Get([GameObject](GameObject "")@)**

**[Metaroom](Metaroom "")@ Metaroom::GetIfLoaded([string](string ""))**

**[Metaroom](Metaroom "")@ Metaroom::CreateIfNotLoaded([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**

**[Metaroom](Metaroom "")@ Metaroom::GetOrCreate([string](string ""), [string](string "") RoomSystem = "", [string](string "") Background = "")**

**bool Metaroom::IsConnected(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**

**bool Metaroom::Connect([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@, [Direction](Direction "") direction, [Alignment](Alignment "") alignment = Alignment :: Center, int offset = 0)**

**bool Metaroom::Disconnect([Metaroom](Metaroom "")@, [Metaroom](Metaroom "")@)**

**bool Metaroom::DisconnectAll([Metaroom](Metaroom "")@)**

**[box2F](box2F "") Metaroom::GetConnectedAABB(const [Metaroom](Metaroom "")@, const [Metaroom](Metaroom "")@)**

**bool Metaroom::CreateSmellLink([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int, float)**

**bool Metaroom::DestroySmellLink([Metaroom](Metaroom "")@, int, [Metaroom](Metaroom "")@, int)**

**bool GetDistance([Location](Location ""), [Location](Location ""), [vec2](vec2 "")&out)**

**bool SameSection([Location](Location ""), [Location](Location ""))**

**bool CastRay([CollisionData](CollisionData "")&out, [Location](Location ""), [vec2](vec2 ""), int = 0)**

**bool CastParticle([CollisionData](CollisionData "")&out, [Location](Location ""), [vec2](vec2 ""), int = 0)**

**[GameObjectPtr](GameObjectPtr "")@ GetAttention(const [GameObject](GameObject "")@ it)**

**void Fluid::AddToRoom([Location](Location "") where, float amount, float temp = 20, float ph = 7, float salt = 0, float vitamin = 0, float mineral = 0)**

**float Fluid::NutrientLevel([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**float Fluid::AdjustNutrient([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**float Fluid::SoilNutrientLevel([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**float Fluid::AdjustSoilNutrient([Location](Location ""), [Fluid::Nutrient](Fluid__Nutrient ""), [Fluid::Unit](Fluid__Unit ""))**

**float Fluid::NoLiters([Location](Location ""))**

**float Fluid::WaterLevel([Location](Location ""))**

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

**void Debug::SetDebugBreak()**

**void Debug::SetBreakpointObject(const [GameObject](GameObject "")@)**

**[UI::ModifierKeys](UI__ModifierKeys "") UI::GetModState()**

**bool UI::IsUiObject([GameObject](GameObject "")@)**

**bool UI::IsMainCamera([GameObject](GameObject "")@)**

**bool UI::IsPointer([GameObject](GameObject "")@)**

**bool UI::IsScreenLayout([GridLayout](GridLayout "")@)**

**bool UI::SetMainCamera([GameObject](GameObject "")@)**

**[GameObject](GameObject "")@ UI::GetMainCamera()**

**void UI::SetScreenLayout([GridLayout](GridLayout "")@)**

**[GridLayout](GridLayout "")@ UI::GetScreenLayout()**

**bool UI::SetPointer([GameObject](GameObject "")@)**

**[GameObject](GameObject "")@ UI::GetPointer()**

**[UI::HoverObject](UI__HoverObject "")@ UI::GetUnderPointer()**

**void UI::ClickHoverObject()**

**[vec2](vec2 "") UI::GetWindowSize()**

**[Location](Location "") UI::GetMouseLocation()**

**void PlayEvent([FMOD_GUID](FMOD_GUID ""))**

**bool PlayEvent([string](string ""))**

**bool RoomPlayEvent([string](string ""))**

**[Agent](Agent "")@ GetAgent([string](string "") path)**

**[Agent](Agent "")@ GetAgent(int id)**

**[Agent](Agent "")@ GetAgent([string](string "") author, [string](string "") agent, float minVersion = 0)**

**bool SoundEffect([Location](Location ""), [string](string ""), float volume = 1.f, float pitch = 0.f, float frequency = 0.f, float delay = 0.f)**

**bool Debug::SoundTest(int)**

| Name | Value | Description |
| --- | --- | --- |
| Left | 0 |  |
| Right | 1 |  |
| Top | 2 |  |
| Bottom | 3 |  |
| West | 0 |  |
| East | 1 |  |
| North | 2 |  |
| South | 3 |  |
| Up | 2 |  |
| Down | 3 |  |

| Name | Value | Description |
| --- | --- | --- |
| Left | 0 |  |
| Top | 0 |  |
| Center | 1 |  |
| Right | 2 |  |
| Bottom | 2 |  |

| Name | Value | Description |
| --- | --- | --- |
| None | 0 |  |
| Player | 1 |  |
| Weather | 2 |  |
| Nest | 3 |  |
| Egg | 4 |  |
| Critter | 5 |  |
| Beast | 6 |  |
| Bug | 7 |  |
| Pest | 8 |  |
| Herb | 9 |  |
| Plant | 10 |  |
| Weed | 11 |  |
| Flower | 12 |  |
| Seed | 13 |  |
| Leaf | 14 |  |
| Fruit | 15 |  |
| Vegetable | 16 |  |
| Root | 17 |  |
| Food | 18 |  |
| Detritus | 19 |  |
| Drink | 20 |  |
| Potion | 21 |  |
| Toy | 22 |  |
| Music | 23 |  |
| Button | 24 |  |
| Incubator | 25 |  |
| Computer | 26 |  |
| Gadget | 27 |  |
| Machine | 28 |  |
| Vendor | 29 |  |
| Lift | 30 |  |
| Mover | 31 |  |
| Portal | 32 |  |
| Tool | 33 |  |
| Hot | 34 |  |
| Creature_Egg | 35 |  |
| Creature | 36 |  |
| Category_37 | 37 |  |
| Category_38 | 38 |  |
| Category_39 | 39 |  |
| Category_40 | 40 |  |
| Category_41 | 41 |  |
| Category_42 | 42 |  |
| Category_43 | 43 |  |
| Category_44 | 44 |  |
| Category_45 | 45 |  |
| Category_46 | 46 |  |
| Category_47 | 47 |  |
| Category_48 | 48 |  |
| Category_49 | 49 |  |
| Category_50 | 50 |  |
| Category_51 | 51 |  |
| Category_52 | 52 |  |
| Category_53 | 53 |  |
| Category_54 | 54 |  |
| Category_55 | 55 |  |
| Category_56 | 56 |  |
| Category_57 | 57 |  |
| Category_58 | 58 |  |
| Category_59 | 59 |  |
| Category_60 | 60 |  |
| Category_61 | 61 |  |
| Category_62 | 62 |  |
| Category_63 | 63 |  |

| Name | Value | Description |
| --- | --- | --- |
| Hydrogen | 1 |  |
| Hydroxide | 2 |  |
| Salt | 3 |  |
| Vitamin | 4 |  |
| Mineral | 5 |  |
| Temperature | 6 |  |

| Name | Value | Description |
| --- | --- | --- |
| Internal | 0 |  |
| Molarity | 3 |  |
| GramsPerLiter | 1 |  |
| Grams | 2 |  |
| Fahrenheit | 3 |  |
| Celcius | 4 |  |
| Kelvin | 5 |  |
| JoulesPerLiter | 1 |  |
| Joules | 2 |  |

| Name | Value | Description |
| --- | --- | --- |
| Channels | 4 |  |

| Name | Value | Description |
| --- | --- | --- |
| Nothing | 0 |  |
| Cabin | 1 |  |
| Camera | 2 |  |
| Creature | 8 |  |
| PlantGenome | 128 |  |
| Light | 32 |  |
| Collision | 4 |  |
| Physics | 16 |  |
| Ports | 64 |  |
| Sprite | 1 |  |
| ParticleEffect | 3 |  |
| Screen | 2 |  |
| Mesh | 6 |  |
| Text | 5 |  |
| Geometry | 4 |  |
| InstancedMesh | 7 |  |
| CreatureBody | 8 |  |

### Constructors
**ModifierKeys()**

| Name | Value | Description |
| --- | --- | --- |
| lShift | 1 |  |
| rShift | 2 |  |
| lCtrl | 64 |  |
| rCtrl | 128 |  |
| lAlt | 256 |  |
| rAlt | 512 |  |
| lGui | 1024 |  |
| rGui | 2048 |  |
| Numlock | 4096 |  |
| Capslock | 8192 |  |
| AltGr | 16384 |  |
| Ctrl | 192 |  |
| Shift | 3 |  |
| Alt | 768 |  |
| Gui | 3072 |  |

