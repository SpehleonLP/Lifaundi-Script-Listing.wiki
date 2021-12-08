## HoverObject
### Factories
**[UI::HoverObject](UI__HoverObject "")@ GetUnderPointer()**



### Properties

**const uint8 partNo**



**const [string](string "") port**



**const bool isOutput**



**const [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position**



**[GameObject](GameObject "")@ object**

The minimum (x) and maximum (y) intensity of the light during flashing.

**[Components](Components "") partType**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool isInput**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool isPort**

The minimum (x) and maximum (y) intensity of the light during flashing.

## KeyEvent
### Properties

**const uint scancode**



**const int keycode**



**const uint16 modifiers**



**const uint8 repeat**



**bool isPressed**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool isPressEvent**

The minimum (x) and maximum (y) intensity of the light during flashing.

**bool isReleaseEvent**

The minimum (x) and maximum (y) intensity of the light during flashing.

## MouseEvent
### Properties

**const uint8 button**



**const uint8 clicks**



**const bool isPressed**



**const bool isScroll**



**const [vec2](vec2 "Represents a 2D point/vector; an x,y pair.") scrolled**



**const uint16 modifiers**



## Functions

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



**[vec2](vec2 "Represents a 2D point/vector; an x,y pair.") UI::GetWindowSize()**



**[Location](Location "Locations represent metaroom/position pairs.") UI::GetMouseLocation()**



# ModifierKeys
### Constructors
**[UI::ModifierKeys](UI__ModifierKeys "") GetModState()**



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

