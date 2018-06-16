`QuantumGate::Buffer` is a class that represents a memory buffer. It's used to pass data into and out of a QuantumGate instance. `QuantumGate::Buffer` shares the same underlying implementation (and thus the same interface) with `QuantumGate::ProtectedBuffer`; the only difference between them is the memory allocator being used. 

`QuantumGate::ProtectedBuffer` uses a special allocator that adds some extra protection to sensitive data in memory (the data gets locked in memory and prevented from being swapped to disk, and the buffer gets wiped (filled with zeros) whenever it's freed). 

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::Buffer) | Constructs a `Buffer` object. |
| `operator=` | Assigns a value to the buffer. |
| `operator[]` | Returns a reference to the `Byte` at the specified position in the buffer. |
| `operator+=` | Adds data to the buffer. |
| [`GetVector`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::GetVector) | Returns a reference to the underlying `std::vector` object with the buffer data. |
| [`GetBytes`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::GetBytes) | Returns a pointer to the data contained in the buffer. |
| [`GetSize`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::GetSize) | Returns the size of the data in the buffer in bytes. |
| [`IsEmpty`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::IsEmpty) | Returns whether the buffer is empty. |
| `operator bool` | Returns whether the buffer is empty. |
| [`Swap`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::Swap) | Swaps the contents of two buffer objects. |
| [`Allocate`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::Allocate) | Allocates memory for the buffer. |
| [`Preallocate`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::Preallocate) | Preallocates memory for the buffer. |
| [`FreeUnused`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::FreeUnused) | Frees any unused memory that was allocated. |
| [`Resize`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::Resize) | Resizes the buffer. |
| [`RemoveFirst`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::RemoveFirst) | Removes the first specified number of bytes from the buffer. |
| [`RemoveLast`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::RemoveLast) | Removes the last specified number of bytes from the buffer. |
| [`Clear`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::Clear) | Clears the buffer. |

