### Overview
The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.
### Constructors
**weakref(int)**



**weakref(int, T@)**



### Methods

**T@ get() const**



### Operators

**T@ @= [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>**



**[weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>&inout = [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T> *@=* const [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>**



**[weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>&inout = [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T> *=* const [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>**



**bool opEquals(const [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>) const**



**[weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>&inout = [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T> *@=* T@**



**bool opEquals(const T@) const**



# const_weakref
### Constructors
**const_weakref(int)**



**const_weakref(int, const T@)**



### Methods

**const T@ get() const**



### Operators

**const T@ @= const [const_weakref](weakref#const_weakref "")<T><T>**



**[const_weakref](weakref#const_weakref "")<T><T>&inout = [const_weakref](weakref#const_weakref "")<T><T> *@=* const [const_weakref](weakref#const_weakref "")<T><T>**



**[const_weakref](weakref#const_weakref "")<T><T>&inout = [const_weakref](weakref#const_weakref "")<T><T> *=* const [const_weakref](weakref#const_weakref "")<T><T>**



**bool opEquals(const [const_weakref](weakref#const_weakref "")<T><T>) const**



**[const_weakref](weakref#const_weakref "")<T><T>&inout = [const_weakref](weakref#const_weakref "")<T><T> *@=* const T@**



**bool opEquals(const T@) const**



**[const_weakref](weakref#const_weakref "")<T><T>&inout = [const_weakref](weakref#const_weakref "")<T><T> *@=* const [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>**



**bool opEquals(const [weakref](weakref "The weakref type is a template type for holding weak references to objects, i.e. the references that will not keep the referred object alive.")<T><T>) const**



