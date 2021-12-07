### Global Functions
**[string](string "") formatInt(int64 val, const [string](string "") options = "", uint width = 0)**



**[string](string "") formatUInt(uint64 val, const [string](string "") options = "", uint width = 0)**



**[string](string "") formatFloat(double val, const [string](string "") options = "", uint width = 0, uint precision = 0)**



**int64 parseInt(const [string](string ""), uint base = 10, uint&out byteCount = 0)**



**uint64 parseUInt(const [string](string ""), uint base = 10, uint&out byteCount = 0)**



**double parseFloat(const [string](string ""), uint&out byteCount = 0)**



**[string](string "") normalize([string](string ""))**

Normalize unicode string, (compatibility decomposition followed by cannonical composition)

### Constructors
**string()**



**string(const [string](string ""))**



**string(?, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null, ? = null)**



### Methods

**uint length() const**



**void resize(uint)**



**bool isEmpty() const**



**[string](string "") substr(uint start = 0, int count = - 1) const**



**int findFirst(const [string](string ""), uint start = 0) const**



**int findFirstOf(const [string](string ""), uint start = 0) const**



**int findFirstNotOf(const [string](string ""), uint start = 0) const**



**int findLast(const [string](string ""), int start = - 1) const**



**int findLastOf(const [string](string ""), int start = - 1) const**



**int findLastNotOf(const [string](string ""), int start = - 1) const**



**void insert(uint pos, const [string](string "") other)**



**void erase(uint pos, int count = - 1)**



**uint size() const**



**bool empty() const**



**int find(const [string](string ""), uint start = 0) const**



**int rfind(const [string](string ""), int start = - 1) const**



### Operators

**[string](string "")&inout = [string](string "") *=* const [string](string "")**



**[string](string "")&inout = [string](string "") *+=* const [string](string "")**



**bool opEquals(const [string](string "")) const**



**int opCmp(const [string](string "")) const**



**[string](string "") = const [string](string "") *+* const [string](string "")**



**uint8&inout = [string](string "")*[uint]***



**const uint8&inout = const [string](string "")*[uint]***



**[string](string "")&inout = [string](string "") *=* double**



**[string](string "")&inout = [string](string "") *+=* double**



**[string](string "") = const [string](string "") *+* double**



**[string](string "") = double *+* const [string](string "")**



**[string](string "")&inout = [string](string "") *=* float**



**[string](string "")&inout = [string](string "") *+=* float**



**[string](string "") = const [string](string "") *+* float**



**[string](string "") = float *+* const [string](string "")**



**[string](string "")&inout = [string](string "") *=* int64**



**[string](string "")&inout = [string](string "") *+=* int64**



**[string](string "") = const [string](string "") *+* int64**



**[string](string "") = int64 *+* const [string](string "")**



**[string](string "")&inout = [string](string "") *=* uint64**



**[string](string "")&inout = [string](string "") *+=* uint64**



**[string](string "") = const [string](string "") *+* uint64**



**[string](string "") = uint64 *+* const [string](string "")**



**[string](string "")&inout = [string](string "") *=* bool**



**[string](string "")&inout = [string](string "") *+=* bool**



**[string](string "") = const [string](string "") *+* bool**



**[string](string "") = bool *+* const [string](string "")**



