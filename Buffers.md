## Buffer Table

PawnDB use a simple ring buffer table to manage buffer. This data structure is both simple and fast.

## Why PawnDB does not use smart pointer for buffers?

PawnDB does not use smart pointer for buffer life management, instead, programmers need to manually release the buffer if it is not needed.

The reason behind this decision is that smart pointers have runtime overhead than "dumb" pointers.

Also because PawnDB code is simple enough, there is really no need to make the code more complicated than they need to be right now.

However this may be changed in the future.

