In C++, the `friend` keyword is used to declare a non-member function or a non-member class as a friend of a class. When a function or class is declared as a friend, it is granted access to the private and protected members of the class, even though it is not a member of the class itself.

```cpp
class MyClass {
private:
    int privateData;

public:
    MyClass() : privateData(0) {}

    friend void friendFunction(MyClass& obj);
};

void friendFunction(MyClass& obj) {
    obj.privateData = 42;  // Accessing the private member of MyClass
}
```

In this example, the `friendFunction` is declared as a friend of the `MyClass` class using the `friend` keyword. As a result, the `friendFunction` can access and modify the private member `privateData` of any `MyClass` object.

The `friend` keyword can also be used to declare an entire class as a friend. This allows the friend class to access the private and protected members of the class declaring it as a friend. For example:

```cpp
class MyClass {
private:
    int privateData;

public:
    MyClass() : privateData(0) {}

    friend class FriendClass;
};

class FriendClass {
public:
    void doSomething(MyClass& obj) {
        obj.privateData = 42;  // Accessing the private member of MyClass
    }
};
```

In this case, the `FriendClass` is declared as a friend of `MyClass`. As a result, the `FriendClass` can access and modify the private member `privateData` of any `MyClass` object.

It's important to use the `friend` keyword judiciously, as it can introduce tight coupling and reduce encapsulation. It should be used when necessary, such as when implementing operator overloading, providing access for utility functions, or establishing collaborations between classes.