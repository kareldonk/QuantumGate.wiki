`QuantumGate::Buffer` is a class that represents a memory buffer. It's used to pass data into and out of a QuantumGate instance.

### Member functions

| Name | Description |
| --- | --- |
| `Constructor` | Constructs a `Buffer` object. |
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

