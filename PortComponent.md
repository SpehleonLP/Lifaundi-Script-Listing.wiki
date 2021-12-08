### Overview
Ports may be used to transfer data from one agent to another, many functions are here multiple times because the ports may have different types of data they transfer: bool, int, float, or fluid.
### Global Functions
**bool Connect([GameObject](GameObject "")@, const [string](string ""), [GameObject](GameObject "")@, const [string](string ""))**



**[PortComponent](PortComponent "")@ GetPorts([GameObject](GameObject "")@)**



### Factories
**[PortComponent](PortComponent "")@ GetPorts([GameObject](GameObject "")@)**



### Methods

**void AddInput(const [string](string ""), bool value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**



**void AddInput(const [string](string ""), int value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**



**void AddInput(const [string](string ""), float value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**



**void AddInput(const [string](string ""), [Fluid::Reservoir](Fluid__Reservoir "")@ reservoir, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction, int message)**

Where DefaultValue may be a bool, int, float, or Fluid::Reservoir.

**void AddOutput(const [string](string ""), bool value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**void AddOutput(const [string](string ""), int value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**void AddOutput(const [string](string ""), float value, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**



**void AddOutput(const [string](string ""), [Fluid::Reservoir](Fluid__Reservoir "")@ reservoir, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**

Where DefaultValue may be a bool, int, float, or Fluid::Reservoir.

**bool AddTransferPort(const [string](string ""), [GameObject](GameObject "")@, const [string](string ""), [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") position, [vec3](vec3 "Represents a 3D point/vector; an x,y,z triple.") direction)**

Create a port that mirrors the given port on the agent, so it can be used as a temporary destination during wiring.

**void RemovePort(const [string](string ""))**



**bool GetInputSource(const [string](string ""), [GameObject](GameObject "")@&out, [string](string "")&out)**



**bool IsConnected(const [string](string "")) const**



**bool Disconnect(const [string](string ""))**



**int Disconnect(float chance)**

Cycle through each port and disconnect with this probability.

**bool GetValue(const [string](string ""), bool&out) const**



**bool GetValue(const [string](string ""), ) const**



**bool GetValue(const [string](string ""), float&out) const**

The value of the port will be written to the second argument. The out value may be a bool, int, or float. If it was able to get the current value of the port returns true, returns false if no such port exists or it is the incorrect type.

**void SetValue(const [string](string ""), bool)**



**void SetValue(const [string](string ""), int)**



**void SetValue(const [string](string ""), float)**

The value of the port will be set to the second argument. The in value may be a bool, int, or float. If it was able to set the current value of the port it returns true, returns false if no such port exists or it is the incorrect type.

**void SendPulse(const [string](string ""), bool)**



**void SendPulse(const [string](string ""), int)**



**void SendPulse(const [string](string ""), float)**

If it is an output port, the value will be sent to any connected ports without changing what they would get by querying GetValue; e.g. the data only can be read in the "got port message" script number.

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

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint noOutputs**

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint noPorts**

The minimum (x) and maximum (y) intensity of the light during flashing.

# PortType
| Name | Value | Description |
| --- | --- | --- |
| Boolean | 0 |  |
| Decimal | 1 |  |
| Integer | 2 |  |
| Fluid | 3 |  |
| ElectricConnector | 4 |  |
| FluidConnector | 5 |  |

