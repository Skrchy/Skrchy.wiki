# <ins>Skyler Krchnak Wiki Page over OOP Concepts Learned in Class</ins>

# ***Core OOP Concepts***
## <ins>Public vs. Private</ins>
### A **Public Method** is a method that can be accessed from outside the class. This means any other part of the program (other objects, functions, etc.) can call and use this method. 
### **Example:** 
#### In a Fraction class, methods like add(), subtract(), or an overloaded + operator might be public, since these operations are intended to be used outside the class by users of the class.

### A **Private Method** is a method that can only be accessed from within the class where it is defined. No other part of the program, not even derived classes, can directly call a private method.
### **Example:** 
#### In a Fraction class, you might have methods like lcd() (to find the least common denominator) or lcm() (to find the least common multiple). These methods are used internally by the + operator and are not meant to be accessed directly by the user.

## <ins>Copy Constructors and Overloading the Assignment Operator</ins>
### **What is and when to use a Copy Constructor** 
#### When a class requires us to create a copy constructor, this means the class is dealing with dynamic memory (pointers) and requires whats called a deep copy. A deep copy copies the values to the new object along with allocating any new memory necessary to ensure separate copies of the data. A shallow copy is when there is no dynamically allocated memory (no pointers) and we can simply let the system copy the values over to the new object without doing anything special. When a class manages dynamically allocated resources (like a pointer to memory allocated with new), the default copy constructor will perform a shallow copy. This causes multiple objects to share the same resource (like the same memory block), which leads to issues like double deletion when objects are destructed.

## **Composition V Inheritance**
### The major topic of this lecture was Inheritance Vs Composition. Some other concepts that were mixed in:
## <ins>Polymorphism</ins> ### <ins>Dynamic Polymorphism</ins> (aka Run Time Polymorphism)
### <ins>Static Polymorphism ### </ins> (aka Compile Time Polymorphism)
### <ins>Overload</ins>
### <ins>Override</ins>





