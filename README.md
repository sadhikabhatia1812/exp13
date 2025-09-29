AIM:-
To study and implement Constructor Overloading in C++.

THEORY:-
In C++, a constructor is a special member function of a class that is automatically called when an object is created. Its main purpose is to initialize the object’s data members. Constructors have the same name as the class and do not have a return type.

Sometimes, a class may need different ways of initializing its objects. For example, one object might need default values, another might need all values provided by the user, and another might need only a single parameter. To handle such cases, C++ allows constructor overloading.
Constructor Overloading means defining multiple constructors within the same class, but with different parameter lists (number of arguments or types of arguments). The compiler decides which constructor to invoke at runtime based on the arguments passed during object creation.

Types of constructors commonly used in overloading are:
Default Constructor – Takes no arguments and initializes members with default values.
Parameterized Constructor – Takes one or more arguments and initializes members with specific values.
Copy Constructor – Initializes a new object as a copy of an existing object.
Constructor with Default Arguments – Uses default values if no or fewer arguments are provided.

Advantages of Constructor Overloading:
Provides flexibility in object creation.
Makes code more readable and easier to maintain.
Eliminates the need for writing multiple setter functions for initialization.
Helps achieve polymorphism at the constructor level.

Example:
If a Box class has three constructors:
Box() → initializes all dimensions to 0.
Box(int x) → initializes all dimensions with the same value x.
Box(int l, int b, int h) → initializes each dimension separately.
This allows the programmer to create a Box object in different ways depending on the requirement, demonstrating the usefulness of constructor overloading.

ALGORITHM:-
Program 1: Function Overloading Example
Define a class Math.
Overload the method add() with different parameter types (int, double).
Create an object and call add() with integers and doubles.
Display the results.

Program 2: Constructor Overloading Example
Define a class Box with data members l, b, h.
Create multiple constructors:
Default constructor → initializes values to 0.
Single parameter constructor → initializes all dimensions to the same value.
Three parameter constructor → initializes each dimension individually.
Define a function volume() to calculate volume.
Create objects using different constructors and display volumes.

Program 3: Constructor with Default Arguments
Define a class Complex with real and imaginary parts.
Create a constructor with default arguments (r=0, i=0).
Overload the + operator to add two complex numbers.
Create objects and perform addition.
Display the result.

CONCLUSION:-
Constructor overloading allows the creation of multiple constructors within a class, enabling different ways to initialize objects.
It improves code flexibility, reusability, and readability.
Through the programs, we studied:
Function overloading (Math class).
Constructor overloading with different parameter lists (Box class).
Use of constructors with default arguments (Complex class).
Thus, the concept of constructor overloading has been successfully implemented and verified.
