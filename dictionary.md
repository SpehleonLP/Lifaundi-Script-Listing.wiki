### Overview
The dictionary object maps string values to values or objects of other types.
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

**[dictionary](dictionary "The dictionary object maps string values to values or objects of other types.")&inout = [dictionary](dictionary "The dictionary object maps string values to values or objects of other types.") *=* const [dictionary](dictionary "The dictionary object maps string values to values or objects of other types.")**



**[dictionaryValue](dictionary#dictionaryValue "")&inout = [dictionary](dictionary "The dictionary object maps string values to values or objects of other types.")*[const [string](string "")]***



**const [dictionaryValue](dictionary#dictionaryValue "")&inout = const [dictionary](dictionary "The dictionary object maps string values to values or objects of other types.")*[const [string](string "")]***



# dictionaryValue
### Constructors
**dictionaryValue()**



### Operators

**[dictionaryValue](dictionary#dictionaryValue "")&inout = [dictionaryValue](dictionary#dictionaryValue "") *=* const [dictionaryValue](dictionary#dictionaryValue "")**



**[dictionaryValue](dictionary#dictionaryValue "")&inout = [dictionaryValue](dictionary#dictionaryValue "") *@=* const ?**



**[dictionaryValue](dictionary#dictionaryValue "")&inout = [dictionaryValue](dictionary#dictionaryValue "") *@=* const [dictionaryValue](dictionary#dictionaryValue "")**



**[dictionaryValue](dictionary#dictionaryValue "")&inout = [dictionaryValue](dictionary#dictionaryValue "") *=* const ?**



**[dictionaryValue](dictionary#dictionaryValue "")&inout = [dictionaryValue](dictionary#dictionaryValue "") *=* double**



**[dictionaryValue](dictionary#dictionaryValue "")&inout = [dictionaryValue](dictionary#dictionaryValue "") *=* int64**



**void opCast(?&out)**



**void opConv(?&out)**



**int64 = *int64*([dictionaryValue](dictionary#dictionaryValue ""))**



**double = *double*([dictionaryValue](dictionary#dictionaryValue ""))**



