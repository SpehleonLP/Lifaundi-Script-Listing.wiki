### Factories
**array(int)**



**array(int, uint length)**



**array(int, uint length, const T value)**



### Methods

**void insertAt(uint index, const T value)**



**void insertAt(uint index, const T[] arr)**



**void insertLast(const T value)**



**void removeAt(uint index)**



**void removeLast()**



**void removeRange(uint start, uint count)**



**uint length() const**



**void reserve(uint length)**



**void resize(uint length)**



**void sortAsc()**



**void sortAsc(uint startAt, uint count)**



**void sortDesc()**



**void sortDesc(uint startAt, uint count)**



**void reverse()**



**int find(const T value) const**



**int find(uint startAt, const T value) const**



**int findByRef(const T value) const**



**int findByRef(uint startAt, const T value) const**



**bool isEmpty() const**



**void sort([less](less ""), uint startAt = 0, uint count = uint ( - 1 ))**



**uint size() const**



**bool empty() const**



**void push\_back(const T)**



**void pop\_back()**



**void insert(uint index, const T value)**



**void insert(uint index, const T[] arr)**



**void erase(uint)**



### Operators

**T&inout = T[]*[uint index]***



**const T&inout = const T[]*[uint index]***



**T[] = T[] *=* const T[]**



**bool opEquals(const T[]) const**



