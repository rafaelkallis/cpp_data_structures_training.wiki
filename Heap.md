#Data Structures C++ Library Wiki

A Heap is a basic ADT which Guarantees Constant Retrieval time of the Object with the Smallest Key. It is being implemented in various Sorting Algorithms.

You can fine it in `adt.h` **Note:** it is named SimpleHeap to avoid confusion with other Heap derived classes.
***
### Constructor:

`SimpleHeap<Type> *myHeap=new SimpleHeap<Type>();`

### Public Functions:

`void Insert(Comparable *Data);`  Inserts Data into the Heap.

`myHeap->Insert(new int(3));` 
***
`Comparable *Extract();` Returns the Object with the smallest key and removes it from the Heap.

`Comparable *Temp=myHeap->Extract();`