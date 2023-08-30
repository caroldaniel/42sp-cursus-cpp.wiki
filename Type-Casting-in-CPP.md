Type conversion, also known as **type casting**, is the process of changing the data type of an object from one type to another. C++ supports both **implicit** and **explicit** type conversions.

# Implicit Type Conversion (Coercion)
Implicit type conversion, also called coercion, happens automatically by the compiler when it is safe to do so. It is also known as "type promotion." Implicit conversion occurs when:

* A value is assigned to a variable of a different type.
* An expression involving different types is evaluated.

For example, consider the following code snippet:

```cpp
int a = 5;
double b = a; // Implicit conversion: int to double
```

In this case, the integer a is implicitly converted to a double when assigned to the variable b.

Coercions are supported for various combinations of fundamental data types. These conversions help make expressions involving different types more convenient. Here are the main types of implicit conversions that are accepted in C++:

## Numeric Promotion
* Smaller integral types (`char`, `short`) are promoted to larger integral types (`int`) when used in expressions.
* `float` is promoted to `double` when used in expressions.
## Usual Arithmetic Conversions
* When different arithmetic types are used in expressions, they are converted to a common type based on a hierarchy of types. The hierarchy generally starts with `int`, followed by `unsigned int`, `long`, `unsigned long`, `float`, and `double`.
* The goal is to prevent loss of precision and data loss during calculations.
## Assignment Conversion
* When assigning a value of one type to a variable of another type, an implicit conversion might occur if the types are compatible.
* For example, assigning an `int` to a `float` or a `double` is an implicit conversion.
## Function Arguments and Return Types
* When calling functions, arguments that do not match the parameter types exactly can undergo implicit conversions if a suitable conversion exists.
* The return type of a function can also be subject to implicit conversion if the return value's type differs from the expected type.
## Boolean Conversion
* Any scalar type can be implicitly converted to `bool` for conditions and logical operations. Zero values are converted to false, and non-zero values are converted to true.
## Pointer Conversions
* `Null` pointers (`nullptr`) can be converted to any pointer type.
* Derived class pointers can be converted to base class pointers (inherited-to-base conversion) without explicit casting.
* `Void` pointers can hold pointers of any type without explicit casting.
## Enum Conversions
* Enumerated types can be converted to integers, and vice versa. `Enum` values can be used in arithmetic expressions.

It's important to note that while implicit conversions can be convenient, they can also lead to unintended behavior. Mixing different types without careful consideration can lead to unexpected results. Explicit type conversions (casting) should be used when precision, data integrity, and desired behavior are critical.

Keep in mind that this information is based on the C++98 standard. Later versions of C++ introduced some changes and improvements to type conversions.

# Explicit Type Conversion (Type Casting)
Explicit type conversion involves explicitly instructing the compiler to convert a value from one type to another. This can be done using C++'s casting operators:

## C-style casting: `(type) expression`
C-style casting is a traditional form of casting that allows you to convert between different types. It combines multiple casting operations into a single syntax. However, it can be less clear and less safe compared to C++-style casting operators.

Example:

```cpp
double a = 3.14;
int b = (int)a; // C-style cast: double to int
```

## `static_cast<type>(expression)`

`static_cast` is a safer and more explicit form of type casting. It is used to perform conversions that can be determined at compile-time. It is commonly used for straightforward type conversions.

Example:

```cpp
int x = 10;
double y = static_cast<double>(x); // Explicit cast: int to double
```

## `dynamic_cast<type>(expression)` 
`dynamic_cast` is specifically used for converting pointers or references in the context of polymorphic classes (classes with virtual functions). It performs a runtime type check and returns a valid pointer if the conversion is valid, otherwise, it returns a null pointer.

Example:

```cpp
class Base {
    virtual void foo() {}
};

class Derived : public Base {
    // ...
};

Base* basePtr = new Derived;
Derived* derivedPtr = dynamic_cast<Derived*>(basePtr); // Polymorphic cast

if (derivedPtr) {
    // Conversion successful
} else {
    // Conversion failed
}
```

## `reinterpret_cast<type>(expression)`
`reinterpret_cast` is used for low-level conversions that change the actual bit pattern of an object. It is not intended for normal type conversions and should be used with extreme caution. This type of casting is often used in scenarios like converting pointers to integers and vice versa.

Example:

```cpp
int intValue = 42;
double doubleValue = reinterpret_cast<double>(intValue); // Reinterpret int as do
```

## `const_cast<type>(expression)`
`const_cast` is used to add or remove the const qualifier from a variable. It's typically used to enable modification of a variable that was originally declared as const.

Example:

```cpp
const int constValue = 5;
int* mutablePtr = const_cast<int*>(&constValue); // Removing constness

*mutablePtr = 10; // OK, since we removed constness
```

Remember that while explicit casting operators provide control over type conversions, using them inappropriately can lead to errors and undefined behavior. Choose the appropriate casting operator based on the specific conversion you need and the type safety you want to maintain in your code.

# Literals
In C++, a **literal** refers to a notation used to represent fixed values in the source code. These values can be of various types, such as integers, floating-point numbers, characters, strings, and more. Literals provide a straightforward way to specify constant values directly in your code without needing to compute or evaluate them.

Here are some common types of literals in C++:

* **Integer Literals**
> Int literals are whole numbers without a fractional part.
> Examples: `42`, `-123`, `0`
* **Floating-Point Literals**
> Float literals are used to represent single-precision floating-point numbers.
> They can have a fractional part and can be followed by f or F to indicate it's a float.
> Examples: `3.14f`, `-0.001f`, `1.0f`
* **Double Literals**
> Double literals are used to represent double-precision floating-point numbers.
> They can have a fractional part, and they're the default type for floating-point literals without a suffix.
> Examples: `3.14`, `-0.001`, `1.0`

For float and double literals, you can omit the f or F suffix, and C++ will treat the literal as a double by default. If you add the f or F suffix, it explicitly indicates a float literal.

* **Character Literals**
> Char literals are represented within single quotes ''. 
> They can represent a single character.
> Examples: `'a'`, `'5'`, `'%'`
* **String Literals**
> Represented within double quotes ("").
> Example: "Hello, World!", "C++ programming"
* **Boolean Literals**
> Represented as true or false.
* **Pointer Literals**
> The `nullptr` keyword represents a null pointer value.
* **User-Defined Literals**
> **C++11** introduced the concept of user-defined literals, which allow you to define your own custom syntax for literals of specific types. These literals are invoked by using an underscore followed by the literal's name.
> Example of a user-defined literal:
```cpp
constexpr long double operator"" _deg(long double deg) {
    return deg * 3.141592 / 180.0;
}

int main() {
    long double angle_rad = 90.0_deg; // Calling the user-defined literal
    return 0;
}
```

Literals play a fundamental role in programming, as they enable you to provide constant values directly in your code. They make the code more readable and reduce the need for manually calculating or converting values. However, it's important to use literals judiciously and avoid magic numbers (unexplained constants) in your code to enhance its maintainability and clarity.
