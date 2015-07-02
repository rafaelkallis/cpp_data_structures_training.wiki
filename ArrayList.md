#Data Structures C++ Library Wiki
The ArrayList is a dynamic memory (de)allocating, useful in many appliances such as Heaps and any other Database which needs Constant Insertion and Retrieval Complexity. 

The ArrayList is found in `arrays.h`

The Array Expands when it's filled up. It grows by a 1.5 factor, which close to the Golden Ration (φ = 1.61803398.. ) as it's proven to be very efficient and the Java API ArrayList also uses the same factor.

The Array Collapses when its used capacity is 45% of the available capacity. I have chosen this factor as after private research I concluded it's efficient (45% of Total Capacity is exactly in the middle of the Previous and Next Expansion Points of the Array, and minimises repeatedly shrinking and growing of array so it keeps the amortised costs as low as possible).

For more info, there is a [Wikipedia Article](https://en.wikipedia.org/wiki/Dynamic_array).

###Constructor:

`ArrayList<Type> *myArrayList=new ArrayList<Type>();` Type can be any Type of Class.

###Public Functions:

`void Insert(Type *Data);` Inserts Data into the ArrayList.

`myArrayList->Insert(new int(3));` Inserts the Integer 3 after the last occupied position of the ArrayList.
***
`Type* Get(int index);` Returns the Data inside position of index. If index is not valid it throws an OutofBoundsException.

`int *Temp=myArrayList->Get(1);` Shallow Copies the Data in position 1 to Temp
***
`void Set(int index,Type *Data);` Changes the Data of position index with the new Data provided.

`myArrayList->Set(1,new int(2));` Overrides Data in position 1 with the Integer 2.
***
`void Reset();` Deletes All Data inside the ArrayList and Initialises it in its original capacity (2).

`myArrayList->Reset()` 
***
`void RemoveLast()` Deletes the last occupied position's Data. Useful for Heaps and Priority Queues.

`myArrayList->RemoveLast();` 
***
`int Size();` Returns the total number of occupied positions inside the ArrayList.

`int Temp=myStack->Size();` Assigns the total number of  occupied positions to Temp.