### Factories
**dictionary()**

### Methods
**void set(const [string](string ""), const ?)**

**bool get(const [string](string ""), ?&out) const**

**void set(const [string](string ""), const int64)**

**bool get(const [string](string ""), int64&out) const**

**void set(const [string](string ""), const double)**

**bool get(const [string](string ""), double&out) const**

**bool exists(const [string](string "")) const**

**bool isEmpty() const**

**uint getSize() const**

**bool delete(const [string](string ""))**

**void deleteAll()**

**[array](array "")<T><[string](string "")>@ getKeys() const**

**bool empty() const**

**uint size() const**

**void erase(const [string](string ""))**

**void clear()**

### Operators
**[dictionary](dictionary "")&inout = [dictionary](dictionary "") *=* const [dictionary](dictionary "")**

**[dictionaryValue](dictionaryValue "")&inout = [dictionary](dictionary "")*[const [string](string "")]***

**const [dictionaryValue](dictionaryValue "")&inout = const [dictionary](dictionary "")*[const [string](string "")]***

# dictionaryValue
### Constructors
**dictionaryValue()**

### Operators
**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* const [dictionaryValue](dictionaryValue "")**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *@=* const ?**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *@=* const [dictionaryValue](dictionaryValue "")**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* const ?**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* double**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* int64**

**void opCast(?&out)**

**void opConv(?&out)**

**int64 = *int64*([dictionaryValue](dictionaryValue ""))**

**double = *double*([dictionaryValue](dictionaryValue ""))**

# dictionaryValue
### Constructors
**dictionaryValue()**

### Operators
**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* const [dictionaryValue](dictionaryValue "")**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *@=* const ?**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *@=* const [dictionaryValue](dictionaryValue "")**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* const ?**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* double**

**[dictionaryValue](dictionaryValue "")&inout = [dictionaryValue](dictionaryValue "") *=* int64**

**void opCast(?&out)**

**void opConv(?&out)**

**int64 = *int64*([dictionaryValue](dictionaryValue ""))**

**double = *double*([dictionaryValue](dictionaryValue ""))**

