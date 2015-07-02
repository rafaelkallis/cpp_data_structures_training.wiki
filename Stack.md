# Data Structures C++ Library Wiki

The Stack is a basic LIFO based data structured, useful in many appliances such as Topological Sort.

***

###Constructor:

`Stack<Type> *myStack=new Stack<Type>();`
Type can be any Type of Class.

###Public Functions:

`void Push(Type *Data);`
Inserts Data into the Stack.

`Type* Top();`
Returns the Last Inserted Data without removing it from the Stack.

`void Pop();`
Removes the Last Inserted Data from the Stack;

`int Size();`
Returns the total number of elements inside the Stack.