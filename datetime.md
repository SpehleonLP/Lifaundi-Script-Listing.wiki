### Overview
The datetime object provides a way to get the (system) date and time.
### Constructors
**datetime()**



**datetime(const [datetime](datetime "The datetime object provides a way to get the (system) date and time."))**



**datetime(uint, uint, uint, uint = 0, uint = 0, uint = 0)**



### Methods

**bool setDate(uint year, uint month, uint day)**



**bool setTime(uint hour, uint minute, uint second)**



### Operators

**[datetime](datetime "The datetime object provides a way to get the (system) date and time.")&inout = [datetime](datetime "The datetime object provides a way to get the (system) date and time.") *=* const [datetime](datetime "The datetime object provides a way to get the (system) date and time.")**



**double = const [datetime](datetime "The datetime object provides a way to get the (system) date and time.") *-* const [datetime](datetime "The datetime object provides a way to get the (system) date and time.")**



**[datetime](datetime "The datetime object provides a way to get the (system) date and time.") = const [datetime](datetime "The datetime object provides a way to get the (system) date and time.") *+* int64**



**[datetime](datetime "The datetime object provides a way to get the (system) date and time.") = int64 *+* const [datetime](datetime "The datetime object provides a way to get the (system) date and time.")**



**[datetime](datetime "The datetime object provides a way to get the (system) date and time.")&inout = [datetime](datetime "The datetime object provides a way to get the (system) date and time.") *+=* int64**



**[datetime](datetime "The datetime object provides a way to get the (system) date and time.") = const [datetime](datetime "The datetime object provides a way to get the (system) date and time.") *-* int64**



**[datetime](datetime "The datetime object provides a way to get the (system) date and time.") = int64 *-* const [datetime](datetime "The datetime object provides a way to get the (system) date and time.")**



**[datetime](datetime "The datetime object provides a way to get the (system) date and time.")&inout = [datetime](datetime "The datetime object provides a way to get the (system) date and time.") *-=* int64**



**bool opEquals(const [datetime](datetime "The datetime object provides a way to get the (system) date and time.")) const**



**int opCmp(const [datetime](datetime "The datetime object provides a way to get the (system) date and time.")) const**



### Properties

**uint year**

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint month**

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint day**

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint hour**

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint minute**

The minimum (x) and maximum (y) intensity of the light during flashing.

**uint second**

The minimum (x) and maximum (y) intensity of the light during flashing.

