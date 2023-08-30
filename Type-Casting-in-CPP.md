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

## Numeric Promotion:
* Smaller integral types (`char`, `short`) are promoted to larger integral types (`int`) when used in expressions.
* `float` is promoted to `double` when used in expressions.
## Usual Arithmetic Conversions:
* When different arithmetic types are used in expressions, they are converted to a common type based on a hierarchy of types. The hierarchy generally starts with `int`, followed by `unsigned int`, `long`, `unsigned long`, `float`, and `double`.
* The goal is to prevent loss of precision and data loss during calculations.
## Assignment Conversion:
* When assigning a value of one type to a variable of another type, an implicit conversion might occur if the types are compatible.
* For example, assigning an `int` to a `float` or a `double` is an implicit conversion.
## Function Arguments and Return Types:
* When calling functions, arguments that do not match the parameter types exactly can undergo implicit conversions if a suitable conversion exists.
* The return type of a function can also be subject to implicit conversion if the return value's type differs from the expected type.
## Boolean Conversion:
* Any scalar type can be implicitly converted to `bool` for conditions and logical operations. Zero values are converted to false, and non-zero values are converted to true.
## Pointer Conversions:
* `Null` pointers (`nullptr`) can be converted to any pointer type.
* Derived class pointers can be converted to base class pointers (inherited-to-base conversion) without explicit casting.
* `Void` pointers can hold pointers of any type without explicit casting.
## Enum Conversions:
* Enumerated types can be converted to integers, and vice versa. `Enum` values can be used in arithmetic expressions.

It's important to note that while implicit conversions can be convenient, they can also lead to unintended behavior. Mixing different types without careful consideration can lead to unexpected results. Explicit type conversions (casting) should be used when precision, data integrity, and desired behavior are critical.

Keep in mind that this information is based on the C++98 standard. Later versions of C++ introduced some changes and improvements to type conversions.