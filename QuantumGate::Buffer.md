`QuantumGate::Buffer` is a class that represents a memory buffer. It's used to pass data into and out of a QuantumGate instance. `QuantumGate::Buffer` shares the same underlying implementation (and thus the same interface) with `QuantumGate::ProtectedBuffer`; the only difference between them is the memory allocator being used. 

`QuantumGate::ProtectedBuffer` uses a special allocator that adds some extra protection to sensitive data in memory (the data gets locked in memory and prevented from being swapped to disk, and the buffer gets wiped (filled with zeros) whenever it's freed). 

### Member functions

| Name | Description |
| --- | --- |
| [`Constructor`](https://github.com/kareldonk/QuantumGate/wiki/QuantumGate::Buffer::Buffer) | Constructs a `Buffer` object. |
| `operator=` | Assigns a value to the buffer. |
| `operator[]` | Returns a reference to the byte at the specified position in the buffer. |
| `operator+=` | Adds data to the buffer. |
| `GetVector` | Returns a reference to the underlying `std::vector` object with the buffer data. |
| `GetData` | Returns a pointer to the data contained in the buffer. |
| `GetSize` | Returns the size of the data in the buffer in bytes. |
| `IsEmpty` | Returns whether the buffer is empty. |
| `operator bool` | Returns whether the buffer is empty. |
| `Swap` | Swaps the contents of two buffer objects. |
| `Allocate` | Allocates memory for the buffer. |
| `PreAllocate` | Pre-allocates memory for the buffer. |
| `Resize` | Resizes the buffer. |
| `RemoveFirst` | Removes the first specified number of bytes from the buffer. |
| `RemoveLast` | Removes the last specified number of bytes form the buffer. |
| `Clear` | Clears the buffer. |

