### Overview
The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.
### Constructors
**weakref()**

**weakref(T@)**

### Methods
**T@ get() const**

### Operators
**T@ @= [weakref](weakref "")<T><T>**

**[weakref](weakref "")<T><T>&inout = [weakref](weakref "")<T><T> *@=* const [weakref](weakref "")<T><T>**

**[weakref](weakref "")<T><T>&inout = [weakref](weakref "")<T><T> *=* const [weakref](weakref "")<T><T>**

**bool opEquals(const [weakref](weakref "")<T><T>) const**

**[weakref](weakref "")<T><T>&inout = [weakref](weakref "")<T><T> *@=* T@**

**bool opEquals(const T@) const**

# const_weakref
### Constructors
**const_weakref()**

**const_weakref(const T@)**

### Methods
**const T@ get() const**

### Operators
**const T@ @= const [const_weakref](const_weakref "")<T><T>**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *@=* const [const_weakref](const_weakref "")<T><T>**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *=* const [const_weakref](const_weakref "")<T><T>**

**bool opEquals(const [const_weakref](const_weakref "")<T><T>) const**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *@=* const T@**

**bool opEquals(const T@) const**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *@=* const [weakref](weakref "")<T><T>**

**bool opEquals(const [weakref](weakref "")<T><T>) const**

# const_weakref
### Constructors
**const_weakref()**

**const_weakref(const T@)**

### Methods
**const T@ get() const**

### Operators
**const T@ @= const [const_weakref](const_weakref "")<T><T>**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *@=* const [const_weakref](const_weakref "")<T><T>**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *=* const [const_weakref](const_weakref "")<T><T>**

**bool opEquals(const [const_weakref](const_weakref "")<T><T>) const**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *@=* const T@**

**bool opEquals(const T@) const**

**[const_weakref](const_weakref "")<T><T>&inout = [const_weakref](const_weakref "")<T><T> *@=* const [weakref](weakref "")<T><T>**

**bool opEquals(const [weakref](weakref "")<T><T>) const**

