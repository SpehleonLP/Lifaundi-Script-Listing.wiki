### Global Functions
**bool Connect([GameObject](GameObject "")@, const [string](string ""), [GameObject](GameObject "")@, const [string](string ""))**



**[PortComponent](PortComponent "")@ GetPorts([GameObject](GameObject "")@)**



### Factories
**PortComponent([GameObject](GameObject "")@)**



### Methods

**void AddInput(const [string](string ""), bool value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**



**void AddInput(const [string](string ""), int value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**



**void AddInput(const [string](string ""), float value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**



**void AddInput(const [string](string ""), [Fluid::Reservoir](Fluid__Reservoir "")@ reservoir, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**



**void AddOutput(const [string](string ""), bool value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**void AddOutput(const [string](string ""), int value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**void AddOutput(const [string](string ""), float value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**void AddOutput(const [string](string ""), [Fluid::Reservoir](Fluid__Reservoir "")@ reservoir, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**bool AddTransferPort(const [string](string ""), [GameObject](GameObject "")@, const [string](string ""), [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**void RemovePort(const [string](string ""))**



**bool GetInputSource(const [string](string ""), [GameObject](GameObject "")@&out, [string](string "")&out)**



**bool IsConnected(const [string](string "")) const**



**bool Disconnect(const [string](string ""))**



**int Disconnect(float chance)**



**bool GetValue(const [string](string ""), bool&out) const**



**bool GetValue(const [string](string ""), ) const**



**bool GetValue(const [string](string ""), float&out) const**



**void SetValue(const [string](string ""), bool)**



**void SetValue(const [string](string ""), int)**



**void SetValue(const [string](string ""), float)**



**void SendPulse(const [string](string ""), bool)**



**void SendPulse(const [string](string ""), int)**



**void SendPulse(const [string](string ""), float)**



**bool HasInput(const [string](string "")) const**



**bool HasOutput(const [string](string "")) const**



**bool HasChannel(const [string](string "")) const**



**bool HasPort(const [string](string "")) const**



**[PortType](PortComponent#PortType "") GetPortInfo(const [string](string "")) const**



**bool IsPortInput(const [string](string "")) const**



**bool IsPortOutput(const [string](string "")) const**



### Properties

**const uint noConnections**



**uint noInputs**



**uint noOutputs**



**uint noPorts**



# PortType
| Name | Value | Description |
| --- | --- | --- |
| Boolean | 0 |  |
| Decimal | 1 |  |
| Integer | 2 |  |
| Fluid | 3 |  |
| ElectricConnector | 4 |  |
| FluidConnector | 5 |  |

