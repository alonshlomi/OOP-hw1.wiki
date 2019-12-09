# Ex1
Ex1 is made out of 4 classes: [Monom](##-Monom-Class) , <a herf="##-Polynom-Class">Polynom</a>, [ComplexFunction](##-ComplexFunction) ,Functions_GUI.

## Monom Class
Monom class implements **function** interface.  

Object variables: 
* _**double _coefficient**_ which represents the coefficient of the Monom.
* _**int _power**_ which represents the power of the Monom.

### Constructors and methods implemented:
* _**public Monom(double a, int b)**_: Constructor that initialize _a_ as the coefficient and _b_ as the power of the Monom.
* _**public Monom(Monom ot)**_: Copy constructor.
* _**public Monom(String s)**_: Initialize Monom from a given string.
* _**public Monom derivative()**_: Returns Monom which represents this Monom's derivative.
* _**public double f(double x)**_: Computes the y value in _x_ given.
* _**public boolean isZero()**_: Returns true if and only if the Monom is **logically** equals to 0.
* _**public void add(Monom m)**_: Add _m_ to this Monom, only if its power is equal to this Monom's power, the result saved on this Monom.
* _**public void subtract(Monom m)**_: Subtract _m_ from this Monom, the result saved on this Monom.
* _**public void multiply(Monom d)**_: Multiply _d_ with this Monom, the result saved on this Monom.
* _**public boolean equals(Object obj)**_: return true if and only if _obj_ is **logically** equals to this Monom.
* _**public String toString()**_: Print the Monom as "_ax^b_". If the power is 1 it returns "_ax_". If the power is 0 it returns "_a_". And if the coefficient is zero it returns "_0_".
* _**public function initFromString(String s)**_: Returns function type object from a given string.
* _**public function copy()**_: Returns a function with a deep copy of this Monom.

### Static functions, Getters and Setters:
* _**public static Comparator<Monom\> getComp()**_: Returns the comparator between Monom's.
* _**public double get_coefficient()**_.
* _**private void set_coefficient(double a)**_.
* _**private void set_power(int p)**_.
* _**private static Monom getNewZeroMonom()**_: Returns a zero Monom.
* _**public double get_power()**_.

## Polynom Class
Polynom class implements **Polynom_able** interface.

Object variables:
* _**LinkedList<Monom\> poly**_: Polynom represents a Linked List of Monom's.

### Constructors and methods implemented:
* _**public Polynom()**_: Initialize an empty Polynom.
* _**public Polynom(String s)**_: Initialize a Polynom from a String such as: "x", "3+1.4X^3-34x".
* _**public double f(double x)**_: Computes the y value in _x_ given.
* _**public void add(Monom m1)**_: Add _m1_ to this Polynom, only if its power is equal to this Monom's power, the result saved on this Polynom, then its add it to the Polynom and sort it by the bigger power.
* _**public void subtract(Monom m1)**_: Substract _m1_ from this Polynom, only if its power is equal to this Monom's power, the result saved on this Polynom, then its add it to the Polynom and sort it by the bigger power.
* _**public void multiply(Monom m1)**_: Multiply _m1_ with this Polynom, the result will save on this Polynom.
* _**public void multiply(Polynom_able p1)**_: Multiply _p1_ with this Polynom, the result will save on this Polynom.
* _**public boolean equals(Object obj)**_: Returns true if and only if _obj_ is **logically** equal to this Polynom.  
Equals between this Polynom and Monom is also valid.
* _**public boolean isZero()**_: Returns true if and only if this Polynom is **logically** equal to 0.
* _**public double root(double x0, double x1, double eps)**_: Returns x which its value is 0 (f(x)=0), between _x0_ and _x1_ with approximately of _eps_.
* _**public Polynom_able copy()**_: Returns deep copy of this Polynom.
* _**public Polynom_able derivative()**_: Returns new Polynom_able contains this Polynom derivative.
* _**public double area(double x0, double x1, double eps)**_: Computes Reimann's Integral between _x0_ and _x1_ with _eps_ steps.
* _**public Iterator<Monom\> iteretor()**_: Returns Monom iterator.
* _**public String toString()**_: Prints the Polynom as "a1x^b1+a2x^b2..anx^bn".
* _**public function initFromString(String s)**_: Returns function type object from a given string.

## ComplexFunction Class
ComplexFunction class implements **complex_function** interface.

Object variables:
* _**function f1**_: Represents the left function of this Complex Function (f1).
* _**function f2**_: Represents the right function of this Complex Function (f2).
* _**Operation op**_: Represents the operation between _f1_ and _f2_. (can be Plus/Times/Divide/Max/Min/Comp/None/Error).

### Constructors and methods implemented:
* _**public ComplexFunction()**_: Default constructor, Initialize _f1_ as empty Polynom, _f2_ null, and _op_ is None.
* _**public ComplexFunction(function f1)**_: Initialize only _f1_ and _op_ is None.
* _**public ComplexFunction(Operation op, function f1,function f2)**_: Initialize this Complex Function with given parameters.
* _**public ComplexFunction(String op_str, function f1, function f2)**_: Initialize the functions and _op_ is initialized by string. (Such as "mul","plus","div","max","min","comp").
* _**public double f(double x)**_: Computes the y value in x given.
* _**public function initFromString(String s)**_: Returns function type object from a given string. (Explanation on how it works written in notes in the code itsself).
* _**public function copy()**_: Return function with a deep copy of this Complex Function.
* _**public void plus(function f1)**_: Add to this ComplexFunction the _f1_ ComplexFunction.
* _**public void mul(function f1)**_: Multiply this ComplexFunction with _f1_ ComplexFunction.
* _**public void div(function f1)**_: Divide this ComplexFunction with _f1_ ComplexFunction.
* _**public void max(function f1)**_: Compute the Maximum between this ComplexFunction and _f1_ ComplexFunction.
* _**public void min(function f1)**_: Compute the Minimum between this ComplexFunction and _f1_ ComplexFunction.
* _**public void comp(function f1)**_: Wraps the _f1_ ComplexFunction with this ComplexFunction: this.f(f1(x)).
* _**public boolean equals(Object obj)**_: Returns true if and only if this ComplexFunction is **logically** equals to _obj_ **and** _obj_ is instance of ComplexFunction. (Cannot compare between ComplexFunction and Polynom/Monom).
* _**public String toString()**_: Print the function as: "op(f1,f2)".

### Static functions, Getters and Setters:
* _**public function left()**_: Returns the left function. (f1).
* _**public function right()**_: Returns the right function. (f2).
* _**public Operation getOp()**_: Returns the operation.

## Functions_GUI Class
Functions_GUI class implements **functions** interface.

Object and static variables:
* _**LinkedList<function\> functions**_: Represents a Linked List of functions to be draw.
* _**File f**_.
* _**FileReader in**_.
* _**FileWriter fw**_.
* _**BufferedReader b**_.
* _**Color[] Colors**_: Contains a list of colors.

### Constructors and methods implemented:
* _**public Functions_GUI()**_: Initialize an object with empty Linked List of functions.
* _**public Functions_GUI(Collection<? extends function> c)**_: Initialize an object with functions given from a _collection_.
* _**Collection interface methods**_.
* _**public void initFromFile(String file)**_: Initialize function to this object from a given _file_. (Throws IOExepction)
* _**public void saveToFile(String file)**_: Save the object's functions on a _file_. (Create new file named "_file_" if isnt exist. Throws IOExpection).
* _**public void drawFunctions(int width, int height, Range rx, Range ry, int resolution)**_: Draw the object's function on a graphic window by given parameters.
* _**public void drawFunctions(String json\_file)**_: Draw the object's function on a graphic window by given parameters on _json file_.

#### JsonParam - Inner Class
Class that recives the parameter from the _json file_.
