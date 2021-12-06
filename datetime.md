### Constructors
**datetime()**

**datetime(const [datetime](datetime ""))**

**datetime(uint, uint, uint, uint = 0, uint = 0, uint = 0)**

### Methods
**[datetime](datetime "")&inout opAssign(const [datetime](datetime ""))**

**bool setDate(uint year, uint month, uint day)**

**bool setTime(uint hour, uint minute, uint second)**

**double opSub(const [datetime](datetime "")) const**

**[datetime](datetime "") opAdd(int64 seconds) const**

**[datetime](datetime "") opAdd\_r(int64 seconds) const**

**[datetime](datetime "")&inout opAddAssign(int64 seconds)**

**[datetime](datetime "") opSub(int64 seconds) const**

**[datetime](datetime "") opSub\_r(int64 seconds) const**

**[datetime](datetime "")&inout opSubAssign(int64 seconds)**

**bool opEquals(const [datetime](datetime "")) const**

**int opCmp(const [datetime](datetime "")) const**

### Properties
**uint year**

**uint month**

**uint day**

**uint hour**

**uint minute**

**uint second**

