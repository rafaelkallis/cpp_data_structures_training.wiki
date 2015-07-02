# Data Structures C++ Library Wiki

The Queue is a basic FIFO based data structured, useful in many appliances such as Web Server response management, or a Process Queue for the CPU.

The Queue is found in `adt.h`
***

###Constructor:

`Queue<Type> *myQueue=new Queue<Type>();` Type can be any Type of Class.

###Public Functions:

`void Push(Type *Data);` Inserts Data into the Queue.

`myQueue->Push(new int(3));` Inserts 3 into an Integer Queue.
***
`Type* Top();` Returns the First Inserted Data without removing it from the Stack.

`int *Temp=myQueue->Top();` Shallow Copies the First Inserted Integer to Temp.
***
`void Pop();` Removes the First Inserted Data from the Stack;

`myQueue->Pop();` Very Straightforward.
***
`int Size();` Returns the total number of elements inside the Stack.

`int Temp=myQueue->Size()` Assigns the total number of elements to Temp.