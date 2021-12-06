### Constructors
**weakref()**

**weakref(T@)**

### Methods
**T@ get() const**

**[weakref](weakref "")<T>&inout opHndlAssign(const [weakref](weakref "")<T>)**

**[weakref](weakref "")<T>&inout opHndlAssign(T@)**

### Operators
**T@ @= [weakref](weakref "")<T>**

**[weakref](weakref "")<T>&inout = [weakref](weakref "")<T> *=* const [weakref](weakref "")<T>**

**bool opEquals(const [weakref](weakref "")<T>) const**

**bool opEquals(const T@) const**

# const_weakref
### Constructors
**const_weakref()**

**const_weakref(const T@)**

### Methods
**const T@ get() const**

**[const_weakref](const_weakref "")<T>&inout opHndlAssign(const [const_weakref](const_weakref "")<T>)**

**[const_weakref](const_weakref "")<T>&inout opHndlAssign(const T@)**

**[const_weakref](const_weakref "")<T>&inout opHndlAssign(const [weakref](weakref "")<T>)**

### Operators
**const T@ @= const [const_weakref](const_weakref "")<T>**

**[const_weakref](const_weakref "")<T>&inout = [const_weakref](const_weakref "")<T> *=* const [const_weakref](const_weakref "")<T>**

**bool opEquals(const [const_weakref](const_weakref "")<T>) const**

**bool opEquals(const T@) const**

**bool opEquals(const [weakref](weakref "")<T>) const**

