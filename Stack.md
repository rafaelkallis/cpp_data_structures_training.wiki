# Data Structures C++ Library Wiki

A Stack is a basic LIFO based data structured, useful in many appliances such as Topological Sort, Undo/Redo operations, Virtual machines (e.g JVM).

The Stack is found in `adt.h`

***

###Constructor:

`Stack<Type> *myStack=new Stack<Type>();`Type can be any Type of Class.

###Public Functions:

`void Push(Type *Data);` Inserts Data into the Stack.

`myStack->Push(new int(3));` Inserts the Integer 3 into the Stack.
***
`Type* Top();` Returns the Last Inserted Data without removing it from the Stack.

`int *Temp=Stack->Top()` Shallow Copies the Last Inserted Data from the Stack.
***
`void Pop();` Removes the Last Inserted Data from the Stack;

`myStack->Pop();` Very Straightforward.
***
`int Size();` Returns the total number of elements inside the Stack.

`int Temp=myStack->Size();` Assigns the total number of elements to Temp.