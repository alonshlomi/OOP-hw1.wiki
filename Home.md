# Ex1
Ex1 is made out of 4 classes: Monom, Polynom, ComplexFunction,Functions_GUI.

## Monom Class
Monom class implements **function** interface.  

Object variables: 
* double __coefficient_ which represents the coefficient of the Monom.
* int __power_ which represents the power of the Monom.

### Constructors and methods implemented:
* _public Monom(double a, int b)_: Constructor that initialize _a_ as the coefficient and _b_ as the power of the Monom.
* _public Monom(Monom ot)_: Copy constructor.
* _public Monom(String s)_: Initialize Monom from a given string.
* _public Monom derivative()_: Returns Monom which represents this Monom's derivative.
* _public double f(double x)_: Computes the y value in x given.
* _public boolean isZero()_: Returns true if and only if the Monom is **logically** equals to 0.
* _public void add(Monom m)_: Add m to this Monom, only if its power is equal to this Monom's power, the result saved on this Monom.
* _public void subtract(Monom m)_: Subtract m from this Monom, the result saved on this Monom.
* _public void multiply(Monom d)_: Multiply d with this Monom, the result saved on this Monom.
* _public boolean equals(Object obj)_: return true if and only if obj is **logically** equals to this Monom.
* _public String toString()_: Print the Monom as "ax^b". If the power is 1 it returns "ax". If the power is 0 it returns "a". And if the coefficient is zero it returns "0".
* _public function initFromString(String s)_: Returns function type object from a given string.
* _public function copy()_: Returns a function with a deep copy of this Monom.

### Static functions, Getters and Setters:
* _public static Comparator<Monom> getComp()_: Returns the comparator between Monom's.
* _public double get_coefficient()_.
* _private void set_coefficient(double a)_.
* _private void set_power(int p)_.
* _private static Monom getNewZeroMonom()_: Returns a zero Monom.
* _public double get_power()_.

## Polynom Class
Polynom class implements **Polynom_able** interface.

Object variables:
* _LinkedList<\Monom\> poly_: Polynom represents a Linked List of Monom's.

### Constructors and methods implemented:
* _public Polynom()_: Initialize an empty Polynom.
* _public Polynom(String s)_: Initialize a Polynom from a String such as: "x", "3+1.4X^3-34x".
* _public void add(Monom m1)_: Add m1 to this Polynom, only if its power is equal to this Monom's power, the result saved on this Polynom, then its add it to the Polynom and sort it by the bigger power.
* _public void subtract(Monom m1)_: Substract m1 from this Polynom, only if its power is equal to this Monom's power, the result saved on this Polynom, then its add it to the Polynom and sort it by the bigger power.
* _public void multiply(Monom m1)_: Multiply m1 with this Polynom, the result will save on this Polynom.
* _public void multiply(Polynom_able p1)_: Multiply p1 with this Polynom, the result will save on this Polynom.
* _public boolean equals(Object obj)_: Returns true if and only if obj is **logically** equal to this Polynom.  
Equals between this Polynom and Monom is also valid.
* _public boolean isZero()_: Returns true if and only if this Polynom is **logically** equal to 0.
* _public double root(double x0, double x1, double eps)_: Returns x which its value is 0 (f(x)=0), between x0 and x1 with approximately of eps.
* _public Polynom_able copy()_: Returns deep copy of this Polynom.
* _public Polynom_able derivative()_: Returns new Polynom_able contains this Polynom derivative.
* _public double area(double x0, double x1, double eps)_: Computes Reimann's Integral between x0 and x1 with eps steps.
* _public Iterator<Monom> iteretor()_: Returns Monom iterator.
* _public String toString()_: Prints the Polynom as "a1x^b1+a2x^b2..anx^bn".
* _public function initFromString(String s)_: Returns function type object from a given string.