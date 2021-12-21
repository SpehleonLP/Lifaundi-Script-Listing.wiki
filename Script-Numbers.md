### Overview

Script numbers are used in the send command and in the publish command; they can be used to communicate between modules and define which scripts are called, to associate a script number with a function put it in [] brackets. 

```// This function is a timer function because it has a [9], not because it is called OnTimer
[9]
void OnTimer() { Println("timer!"); }

//this function will be called when a creature uses decision 0,1, or 2 on it. 
//So multiple script numbers can associate one function.
[20, 21, 22]
void OnActivity() {} 
```

### Notes

All functions with script numbers must be object methods and their arguments must follow the pattern:

`funcdef void pattern(int, ?@ from, ? p1, ? p2);`

where the int is the specific script number called from, the @from may be a GameObject@, ScriptObject@ or WebSocket@; and represents who sent this message, and p1 and p2 may be any non-user defined datatype.  Some functions require specific types for p1 or p2.  These arguments must be in this order but they are optional, so it will match with no arguments, or only with p1 and p2, so long as it is unambiguous that they are not the first two. 

### Script numbers

| Number | Name | Description |
| --- | --- | --- |
|	Collision	|	1	|		|
|	Impact	|	2	|	unused	|
|	Bump	|	3	|	for creatures walked into a wall	|
|		|		|		|
|	ObjectPickedUp	|	4	|	*this* got picked up by @from	|
|	ObjectDropped	|	5	|	*this* got dropped by @from	|
|	PickUpObject	|	6	|	*this* picked up @from 	|
|	DroppedObject	|	7	|	*this* dropped up @from 	|
|	Teleported	|	8	|	script changed our location directly	|
|	Timer 	|	9	|		|
|		|		|		|
|	PickedUpByVehicle 	|	10	|	*this* got picked up by @from	|
|	DroppedByVehicle	|	11	|	*this* got dropped by @from	|
|	VehiclePickedUp	|	12	|	*this* picked up @from 	|
|	VehicleDropped	|	13	|	*this* dropped up @from 	|
|		|		|		|
|	DistanceExceeded = 14	|	14	|	Distance of connection between ports exceeded (cable broke)	|
|	PortConnected	|	15	|	new port connection	|
|	PortDisconnected	|	16	|	port disconnected	|
|		|		|		|
|	ACTIVATION_SCRIPTS	|	20	|	Script 20+N is called when a creature wants to perform decision N on this object	|
|	AGENT_DECISIONS	|	40	|	When a creature makes decision N and the target is not a creature script 40+N is called	|
|	CREATURE_DECISIONS	|	60	|	When a creature makes decision N and the target *is* a creature script 60+N is called	|
|	INVOLUNTARY	|	80	|	Script 80+N is called on involuntary action N 	|
|		|		|		|
|	Loaded	|	100	|	Called when genome is loaded into a game object	|
|	Born	|	101	|	Called when game object with genome moves into a valid metaroom	|
|	Died	|	102	|	Called when creature died	|
|	Aged	|	103	|	Called when creature aged	|
|	BecamePregnant	|	104	|		|
|	Impregnanted	|	105	|		|
|	ChildBorn	|	106	|		|
|	Cloned	|	107	|	Unused	|
|	Exported	|	108	|	published to world when a creature (@from) is saved to file	|
|	Imported	|	109	|	published to world when a creature (@from) is loaded from file	|
|	WarpedIn	|	110	|		|
|	WarpedOut	|	111	|		|
|	LaidEgg	|	112	|		|
|	LaidByMother	|	113	|		|
|	Photographed	|	114	|		|
|		|		|		|
|	MouseButtonDown	|	120	|	sent to the object registered as the UI pointer object when mouse is pressed	|
|	MouseButtonUp	|	121	|	sent to the object registered as the UI pointer object when mouse is released	|
|	MouseWheel	|	122	|	sent to the object registered as the UI pointer object when scroll wheel is used	|
|	HoverObjectChanged	|	123	|	sent to the object registered as the UI pointer object when the object under the mouse changed	|
|		|		|		|
|	KeyDown	|	130	|	published to the world 	|
|	KeyUp	|	131	|	published to the world 	|
|	OnEditingFinished	|	132	|	text part callback	|
|	OnEditingCanceled	|	133	|	text part callback	|
|	OnDeleteFailed	|	134	|	text part callback	|
|	GlobalSpeech	|	135	|	published to world when shout() is called p1 is the message	|
|	LocalSpeech	|	136	|	called on any objects near enough to receive shout() command, p1 is message	|
|		|		|		|
|	JOYPAD_INTERFACE	|	140	|	to be defined	|
|		|		|		|
|	ClickedBackground = POINTER_INTERFACE	|	180	|	sent to the object registered as the UI pointer object when background is clicked	|
|	ClickedObject	|	181	|	sent to the object registered as the UI pointer object when object is clicked	|
|	HoverBegin	|	182	|	called on *this* when the mouse starts hovering over it p1 is the part number	|
|	HoverEnd	|	183	|	called on *this* when the mouse stops hovering over it p1 is the part number	|
|		|		|		|
|	Shaken	|	184	|	called on *this* when the mouse shakes it	|
|	ShakenOver	|	185	|	called on *this* when the mouse shakes near it	|
|		|		|		|
|		|		|		|
|	WebSocketOpened	|	190	|		|
|	WebSocketClosed	|	191	|		|
|	WebSocketError	|	192	|		|
|	WebSocketMessage	|	193	|		|
|	WebSocketBadMessage	|	194	|	Failed to convert received message to script dictionary	|
|		|		|		|
|	WorldCreated	|	200	|		|
|	WorldLoaded	|	201	|		|
|	WindowResized	|	202	|		|
|		|	203	|		|
|		|	204	|		|
|		|		|		|
|	EnteredTheNowhere = NAVIGATION_START	|	220	|	Called on *this* when teleported to an invalid metaroom or metaroom got deleted.	|
|		|		|		|
|		|		|		|
|	ChemicalsInjected	|	240	|		|
|	Stimulus	|	241	|		|
|		|		|		|
|		|		|		|
|	GridChanged	|	260	|		|
|	GridResized	|	261	|		|
|	AddedToGrid	|	262	|		|
|	RemovedFromGrid	|	263	|		|








