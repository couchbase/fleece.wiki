It would help make LiteCore safer if Fleece supported weak references to RefCounted objects, i.e. a `WeakRetained<>` / `WeakRef<>` type. The difference is that

- The existence of a WeakRef to an object does not prevent that object from being destructed when all strong references are gone.
- Dereferencing a WeakRef whose object has been destructed returns `nullptr`, not a dangling pointer.

Weak references are notoriously hard to implement in a multithreaded environment. Here's how I plan to do it.

## API

The only visible API changes are the addition of a `WeakRetained<>` template, and an accessor that returns a RefCounted object's weak ref-count (for debugging purposes.)

`WeakRetained<>` has almost the same API as `Retained` except that it's missing `get()`, `operator *` and `operator ->`. That's because dereferencing one has to be done with caution since the value can unpredictably change to `nullptr`. Instead there's a method `tryGet()` that returns a `Retained<>`. If the object still exists it creates a new strong reference that remains valid as long as the returned `Retained<>` does. Otherwise the return value will contain `nullptr`. You have to check.

## Implementation

### High Level

We give `RefCounted` a second ref-count, `weakCount`. It starts at 0. Methods `_weakRetain` and `_weakRelease` increment and decrement it. The `WeakRetained<>` template calls these, the same way that `Retained` calls `_retain` / `_release`.

The magic happens when a `release` call drops the `refCount` to 0 while there is a non-zero `weakCount`. In this situation it does not delete the object; instead it just calls the destructor, without freeing/deleting the heap block. This way the weak references still point to valid memory. (Calling the destructor means the object frees any auxiliary memory it's holding onto, and -- importantly! -- it releases any references to other RefCounted objects. This minimizes the amount of left-over memory.)

`WeakRetained::tryGet()` checks the object's `refCount`; if it's zero it returns nullptr. Otherwise it calls `retain` and returns a `Retained<>` pointing to the object. That ensures that the object will remain intact until the caller is done using it.

The private `RefCounted::_weakRelease` decrements the `weakCount`. If it hits zero _and_ the `refCount` is also zero, it calls `operator delete` to free the object's heap block.

### Low Level

TBD