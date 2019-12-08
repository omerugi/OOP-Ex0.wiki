
 This class represents ComplexFunction OBJECT.
 ComplexFunction is a object inscence of function interface and have the folllowing fields: 

- **left**:   obtain an instance of function object (Monom,Polynom,Complex Function)
- **right**: obtain an instance of function object (Monom,Polynom,Complex Function)
- **opperation**: between left and right.

 **ComplexFunction class works as following:**
 
 Receiving F(x) ,G(x) which F(x) , G(x) can be any objects iff they are inscence of function interface. (F(x) represents the Left side object , G(x) represents the right side object).
 Recieving Operation to apply between them (G(x) can be null- in that case the operation will be none).
 Complex function will save will show the computes steps of computing and do a mathematicals operations on F(x). 
**Valid operations: **Plus, plus, Times, mul, Divid, div, Max, max, Min, min, Comp , None, Error	
 
 Ex. 
>  CF= comp(mul(x^2,x),none(3x,null))
 


Methods:

 * 1)	ComplexFunction(function p1)-Constructor Num 1.
 * 2)	ComplexFunction(op,left,right)-Constructor Num 2.
 * 3)	ComplexFunction(String func)-Constructor Num 3.
 * 4)	f(double x)-Calculating implement x on function.
 * 5)	initFromString(String s)-Initialized C.F using string.
 * 6)	copy()-Deep copy.
 * 7)	plus(function f1)-implement plus op between two function type objects in C.F.
 * 8)	mult(function f1) -implement mult op between two function type objects in C.F.
 * 9)	div(function f1)-implement div  op between two function type objects in C.F
 * 10)	max(function f1)-implement max  op between two function type objects in C.F.
 * 11)	min(function f1)-implement min  op between two function type objects in C.F.
 * 12)	comp(function f1)-implement comp op between two function type objects in C.F.
 * 13)	left(function f1)-returns the L.H.S of given C.F
 * 14)	right(function f1)-returns the R.H.S of given C.F
 * 15)	getop(function f1)-returns the operation of given C.F.
 * 16)	toString(function f1)-implement plus op between two function type objects in C.F.
 * 17)	equals(function f1)-if the two mathematical object are logicly equal.
