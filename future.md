### Overview
A [future](future) or [promise](promise) can be thought of as a value that will eventually become available.
* A [future](future) is a read-only reference to a yet-to-be-computed value.
* A [promise](promise) is a single-assignment variable which the [future](future) refers to.
### Methods

**bool getValue(T&out)**



**bool valid() const**



**bool ready() const**



**void wait()**



**void waitFor(float)**



