Exceptions in C++ provide a mechanism for handling error conditions and unexpected situations that can arise during program execution. They allow you to gracefully handle errors and propagate them up the call stack until they are caught and processed. Exception handling consists of three main components: `throw`, `try`, and `catch`.

# Basics of Exception Handling
## Throwing Exceptions (`throw`)
Use the `throw `keyword to indicate that an exceptional situation has occurred.
An exception can be of any data type, but it's often advisable to use types derived from the **standard exception** classes.
Example:

```cpp
#include <iostream>
#include <stdexcept>

double divide(double a, double b) {
    if (b == 0.0) {
        throw std::runtime_error("Division by zero!");
    }
    return a / b;
}

int main() {
    try {
        double result = divide(10.0, 0.0);
    } catch (const std::runtime_error& e) {
        std::cerr << "Error: " << e.what() << std::endl;
    }
    return 0;
}
```
## Handling Exceptions (`try `and `catch`)
Use the `try` block to enclose code that might throw exceptions.
Use `catch` blocks to catch and handle specific exception types.
Catching by reference (`const T&`) helps maintain the original exception type.
Example:

```cpp
try {
    // Code that might throw an exception
} catch (const SomeExceptionType& e) {
    // Handle the exception
} catch (const AnotherExceptionType& e) {
    // Handle a different exception
} catch (...) {
    // Handle any other exception
}
```
# Standard Exception Classes
C++ provides a set of standard exception classes defined in the `<stdexcept>` header. 

1. `std::exception`.
The base class for all standard exceptions.
It provides a virtual member function called `what()` that returns a C-style string describing the general nature of the exception.

2. `std::runtime_error:
Represents exceptions that can be detected during runtime.
Derived from `std::exception`.
Typically used to indicate logical errors that occur during the execution of a program.

3. `std::logic_error`:
Represents exceptions that are due to logical errors in the program.
Derived from `std::exception`.
Indicates that the error could have been prevented with better program design.

Here's an example of using these standard exception classes in C++98:

```cpp
#include <iostream>
#include <stdexcept>

void exampleFunction() {
    try {
        // Some code that might throw exceptions
        throw std::runtime_error("A runtime error occurred!");
    } catch (const std::runtime_error& e) {
        std::cerr << "Caught a runtime_error: " << e.what() << std::endl;
    } catch (const std::logic_error& e) {
        std::cerr << "Caught a logic_error: " << e.what() << std::endl;
    } catch (const std::exception& e) {
        std::cerr << "Caught a general exception: " << e.what() << std::endl;
    }
}

int main() {
    exampleFunction();
    return 0;
}
```
In this example, `exampleFunction` throws a `std::runtime_error`, which is then caught in the appropriate catch block. The catch blocks for `std::logic_error` and `std::exception` demonstrate how you can catch more general exception types if needed.

# Custom Exceptions
Standard exception classes like std::runtime_error and std::logic_error are versatile, but they might not always capture the exact nature of errors specific to your program. By creating custom exceptions, you can provide more meaningful error messages and unique handling for different situations.

## Creating a Custom Exception Class
To create a custom exception within a specific class, you need to define a new exception class that derives from `std::exception` or one of its subclasses. This allows you to provide additional context and behavior to your exceptions.

```cpp
#include <stdexcept>
#include <string>

class CustomException : public std::exception {
public:
    explicit CustomException(const std::string& message) : message_(message) {}

    virtual const char* what() const noexcept override {
        return message_.c_str();
    }

private:
    std::string message_;
};

void someFunction() {
    throw CustomException("An error occurred in someFunction");
}
````
## Benefits of Custom Exceptions within Classes
* **Clarity**: Custom exceptions give more precise information about errors specific to the class's behavior.
* **Separation of Concerns**: Each class can define its own set of exceptions, isolating error handling to relevant sections of code.
* **Better Handling**: Different exceptions can be caught and handled differently based on the class context.

## Custom Exceptions Inside a Specific Class in C++
In C++, you have the flexibility to create custom exceptions that are specific to the behavior of a particular class. This approach helps in encapsulating exception types and providing more meaningful error handling within the context of that class.

### Encapsulation of Exceptions
Encapsulation involves bundling data and behavior together. Similarly, you can encapsulate exception types within a class to ensure that these exceptions are relevant only within that class's context.

### Creating Custom Exceptions Inside a Class
To create a custom exception within a specific class, you follow the same procedure as creating a custom exception outside a class, but the scope is confined to that class.

Example:

```cpp
class MyCustomClass {
public:
    class CustomException : public std::exception {
    public:
        CustomException(const std::string& message)
            : std::exception(), message_(message) {}

        virtual const char* what() const noexcept override {
            return message_.c_str();
        }

    private:
        std::string message_;
    };

    void performTask() {
        if (/* error condition */) {
            throw CustomException("An error occurred in performTask()");
        }
    }
};
```

In this example, the MyCustomClass contains a nested class CustomException. This exception class is specific to MyCustomClass and encapsulates errors that might occur while performing tasks in that class.

### Using Custom Exceptions Inside the Class
The custom exception you've defined inside the class can be used within its methods to handle exceptional situations.

Example:

```cpp
try {
    MyCustomClass obj;
    obj.performTask();
} catch (const MyCustomClass::CustomException& e) {
    std::cerr << "Caught a custom exception: " << e.what() << std::endl;
}
```
In this example, we catch the CustomException within the context of the MyCustomClass.

### Benefits of Creating Custom Exceptions Inside a Class
* **Localized Exceptions**: Custom exceptions created inside a class are relevant only to that class, reducing confusion about their origin and scope.
* **Readability**: Encapsulating exceptions within a class makes your code more readable and self-contained.
* **Specific Handling**: Different classes can define and handle their own exceptions more effectively.

# Propagating Exceptions
Exceptions can be propagated up the call stack if they are not caught locally. This allows higher-level code to handle errors appropriately.

```cpp
void higherLevelFunction() {
    try {
        someFunction();
    } catch (const CustomException& e) {
        // Handle the exception at a higher level
    }
}
```

Exception handling in C++ is a powerful mechanism for managing errors and maintaining program stability. By throwing, catching, and propagating exceptions, you can gracefully handle unexpected situations and ensure your code remains robust.

Remember to:

* Use throw to indicate exceptions.
* Enclose potentially exception-throwing code in a try block.
* Catch and handle exceptions using catch blocks.
* Utilize standard exception classes or create custom ones as needed.
