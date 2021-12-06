### Overview
The datetime object provides a way to get the (system) date and time.
### Constructors
**datetime()**

**datetime(const [datetime](datetime ""))**

**datetime(uint, uint, uint, uint = 0, uint = 0, uint = 0)**

### Methods
**bool setDate(uint year, uint month, uint day)**

**bool setTime(uint hour, uint minute, uint second)**

### Operators
**[datetime](datetime "")&inout = [datetime](datetime "") *=* const [datetime](datetime "")**

**double = const [datetime](datetime "") *-* const [datetime](datetime "")**

**[datetime](datetime "") = const [datetime](datetime "") *+* int64**

**[datetime](datetime "") = int64 *+* const [datetime](datetime "")**

**[datetime](datetime "")&inout = [datetime](datetime "") *+=* int64**

**[datetime](datetime "") = const [datetime](datetime "") *-* int64**

**[datetime](datetime "") = int64 *-* const [datetime](datetime "")**

**[datetime](datetime "")&inout = [datetime](datetime "") *-=* int64**

**bool opEquals(const [datetime](datetime "")) const**

**int opCmp(const [datetime](datetime "")) const**

### Properties
**uint year**

**uint month**

**uint day**

**uint hour**

**uint minute**

**uint second**

