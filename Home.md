# About CPP

CPP is the 12th project in the common core of the 42 ecole cursus. It introduces C++ and it's (luckly) the student's first Object Oriented project.

Originally designed to be a mini piscine, CPP is composed of 9 modules that attempt to navigate through the most important concepts of Object Oriented programming.

In this page, I'll attempt to gather all essencial information about the project, the language, and small tip´s about code readability and best practices.

# What is Object Oriented Programming?

Object-Oriented Programming (OOP) is a programming paradigm that organizes code around objects, which are instances of classes. It emphasizes the concept of modeling real-world entities as objects, which have both attributes (data) and behaviors (methods). OOP provides a structured approach to programming, promoting modularity, reusability, and easier maintenance of code.

# Why C++?

C++ is a powerful and widely-used programming language that fully supports OOP concepts. It combines the features of low-level languages like C with high-level abstractions, making it suitable for systems programming, game development, and other performance-critical applications. C++ provides comprehensive support for classes, objects, inheritance, polymorphism, and encapsulation, making it an excellent choice for OOP development.

For CPP, we will use exclusively C++98, which refers to the C++ programming language standard finalized in 1998. C++98, finalized in 1998 as "ISO/IEC 14882:1998," introduced core object-oriented programming features to C++. It included support for classes, objects, inheritance, and polymorphism. C++98 allowed developers to define classes and create objects, establish hierarchical relationships using inheritance, and interact with objects through a common base class. It also introduced access specifiers (private, protected, public) for controlling member visibility. However, C++98 had limitations such as limited Standard Library support and manual memory management. Despite its limitations, C++98 laid the groundwork for object-oriented programming in C++, providing the foundations for subsequent C++ standards to build upon.

# Object-Oriented Programming Key Concepts

Object-Oriented Programming (OOP) revolves around several key concepts that enable code organization, reusability, and flexibility. 

## Classes and Objects
Classes serve as blueprints or templates for creating objects. They encapsulate data (attributes) and behavior (methods) into a single unit.

```cpp
class Circle {
public:
    double radius;

    double calculateArea() {
        return 3.14 * radius * radius;
    }
};

Circle myCircle;
myCircle.radius = 5.0;
double area = myCircle.calculateArea();
```

In this example, the `Circle` class represents a geometric shape. The radius attribute stores the radius of the circle, and the `calculateArea()` method calculates the area of the circle using the radius attribute.

## Encapsulation
Encapsulation is the bundling of data and related behavior within a class. It hides the internal details of an object and provides a public interface for interacting with the object.

```cpp
class BankAccount {
private:
    double balance;

public:
    void deposit(double amount) {
        balance += amount;
    }

    double getBalance() {
        return balance;
    }
};

BankAccount account;
account.deposit(100.0);
double balance = account.getBalance();
```

In this example, the `BankAccount` class encapsulates the balance attribute and provides public methods (`deposit()` and `getBalance()`) to interact with it. Encapsulation ensures that the balance is accessed and modified through controlled methods, maintaining data integrity.

## Inheritance
Inheritance allows the creation of new classes (derived classes) based on existing classes (base classes). The derived classes inherit properties and behaviors from the base classes, promoting code reuse and establishing hierarchical relationships.

```cpp
class Animal {
public:
    void makeSound() {
        cout << "Animal makes a sound." << endl;
    }
};

class Cat : public Animal {
public:
    void purr() {
        cout << "Purrr..." << endl;
    }
};

Animal animal;
animal.makeSound(); // Output: "Animal makes a sound."

Cat cat;
cat.makeSound();   // Output: "Animal makes a sound."
cat.purr();        // Output: "Purrr..."
```

In this example, the `Animal` class serves as the base class, providing a common `makeSound()` method. The Cat class is derived from Animal using the public keyword. It inherits the `makeSound()` method and adds its own unique method, `purr()`.

## Polymorphism
Polymorphism allows objects of different classes to be treated as objects of a common base class. It enables methods to be called on objects dynamically at runtime, based on their actual object type.

```cpp
class Shape {
public:
    virtual void draw() {
        cout << "Drawing a shape." << endl;
    }
};

class Circle : public Shape {
public:
    void draw() {
        cout << "Drawing a circle." << endl;
    }
};

class Rectangle : public Shape {
public:
    void draw() {
        cout << "Drawing a rectangle." << endl;
    }
};

Shape* shape = new Circle();
shape->draw();  // Output: "Drawing a circle."

shape = new Rectangle();
shape->draw();  // Output: "Drawing a rectangle."
```

In this example, the `Shape` class has a virtual `draw()` method. The derived classes `Circle` and `Rectangle` override the `draw()` method with their own implementations. The shape pointer, of type `Shape*`, can refer to objects of derived classes (`Circle` and `Rectangle`). The appropriate `draw()` method is called based on the actual object type, allowing polymorphic behavior.