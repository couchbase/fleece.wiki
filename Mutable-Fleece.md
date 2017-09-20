A Fleece-encoded document is not easily modifiable. Like JSON or XML, modification would require parsing into the data to find the position of a data value, then overwriting it with a new value. If the value changes size, all subsequent data has to be moved over, which is expensive ... and in Fleece (unlike JSON or XML) that will break internal pointers (offsets). So serialization formats like these generally aren't modified incrementally, rather rewritten from scratch.

However, there are two ways in which the Fleece API could be extended to support mutability, without needing to change the data format:

1. **In-memory mutability.** If the Array and Dict objects could be mutated directly, without needing to translate them into platform objects like NSArray or java.util.List, it would be a lot easier and more efficient to support the typical read-modify-write process. Case in point: Couchbase Lite 2.0 has had to build a complicated set of wrapper classes to support mutability of its Fleece-based data objects.
2. **Delta compression.** Similar to log-structured file formats, a Fleece document can be mutated by appending to it. The root object is always at the end, so appending always creates a new root object. This can point to other new objects (written earlier in the append process), and any of these can point back to pre-existing objects, avoiding the need to re-encode them. In a large complex object tree, this can save a lot of space. It's actually very much like the way the CouchStore and CouchDB database formats work.

These are synergistic: The data structures for in-memory mutability can easily keep track of which items are changed/unchanged, which can then be used to write out the delta data to append to the existing data.

## In-Memory Mutability

In the C++ implementation, the `Value`, `Array` and `Dict` classes have the exact layout of stored Fleece values. They're not really instantiated; instead a raw pointer to a Fleece value in the data is just cast to a const pointer to the appropriate class. This is key to making Fleece fast and lightweight: there's no memory allocation or data unpacking.

What we want to add are `MutableArray` and `MutableDict` subclasses that support adding and removing values, and which can be directly instantiated. These need to interoperate transparently with their superclasses. And we shouldn't add too much overhead to the existing code, or performance will suffer even when not using mutability.

This implies some constraints on the design of the mutable classes:
* They need to be true C++ subclasses, so you can pass a `MutableDict*` to a function parameter that wants a `Dict*`, without the compiler complaining.
* They'll be constructed like normal C++ objects, on the heap or (maybe even) on the stack.
* The value header (first two bytes) needs to identify them as Arrays/Dicts, so that methods like `Value::type()` identify them correctly.
* But they can't have the same data layout as regular Arrays/Dicts: their contents need to grow on demand, so there needs to be an indirection between the object itself and the relocatable array that stores the items. (Same story as with `std::vector` or other mutable collection classes like `NSMutableArray.`)
* Therefore the value header also has to distinguish them from regular Array/Dict instances, so the methods that operate on them as collections, like `Array::count()` and `Dict::get()`, know which layout to use.
* Finally, we have to preserve compatibility, so that no existing stored Fleece value can be misinterpreted as a mutable collection.

The only reasonable change in the value header I could think of is to define some additional values under the `special` tag. This type has 16 possible values but only 3 are used (null, true, false). I'm defining two more to denote MutableArray and MutableDict. This has the unfortunate side effect that all the internal code that checks the tag bits to determine a value's type now needs to check for these two special values as well, but that's a pretty minor change.

_To be continued..._