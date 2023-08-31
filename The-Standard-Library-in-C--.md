Up until Module CPP07, we've used a lot of the standard library: strings, exceptions, input and output for example. However, there's much more to it then we've been introduced up until this point, so let's clear some things up.

# `STD`: The C++ Standard Library
In C++, `std` stands for _**Standard**_. It is the namespace abbreviation used for the C++ Standard Library. The C++ Standard Library is a collection of pre-built classes and functions that provide common programming utilities, data structures, algorithms, and I/O facilities, among other things. These components are defined in the "`std`" namespace to avoid naming conflicts and provide a structured way to access the library's features. To access elements from the C++ Standard Library, you typically include headers like `<iostream>` for input/output operations, `<string>` for string utilities, `<chrono>` for time and date, `<stdexcept>` for exceptions, and so on.

## Smart Pointers
Smart pointers are classes that manage the memory of dynamically allocated objects. They automatically handle memory deallocation, preventing memory leaks and improving resource management.

```cpp
#include <memory>
#include <iostream>

int main() {
    std::unique_ptr<int> uniqueInt = std::make_unique<int>(42);

    if (uniqueInt) {
        std::cout << "Value: " << *uniqueInt << std::endl;
    }

    return 0;
}
```

## Strings and Input/Output
The STD provides efficient string handling and powerful input/output capabilities through streams. Streams allow you to read from and write to various sources, like files and standard input/output.

```cpp
#include <iostream>
#include <string>

int main() {
    std::string name;
    std::cout << "Enter your name: ";
    std::cin >> name;
    std::cout << "Hello, " << name << "!" << std::endl;

    return 0;
}
```

## Time and Date (Chrono Library)
The `<chrono>` library offers facilities for time and date manipulation, including high-resolution clocks, durations, and time points.

```cpp
#include <iostream>
#include <chrono>

int main() {
    auto start = std::chrono::high_resolution_clock::now();

    // Some time-consuming task
    for (int i = 0; i < 1000000; ++i) {
        // Do something
    }

    auto end = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start).count();
    std::cout << "Time taken: " << duration << " microseconds" << std::endl;

    return 0;
}
```

## Exceptions
The `<stdexcept>` header provides standard exception classes for error handling. You can use these classes to catch and handle various types of exceptions that might occur during program execution.

```cpp
#include <iostream>
#include <stdexcept>

int main() {
    try {
        int divisor = 0;
        int result = 10 / divisor;
    } catch (const std::exception& e) {
        std::cerr << "Error: " << e.what() << std::endl;
    }

    return 0;
}
```

# `STL`: The C++ Standard Template Library
`STL` stands for "Standard Template Library." The Standard Template Library is a **subset** of the C++ Standard Library that focuses on providing generic and reusable data structures and algorithms using templates. It includes containers (like vectors, lists, and maps) and algorithms (like sorting, searching, and manipulating) that can work with various data types. The key idea behind the STL is to provide a framework for creating efficient and flexible code by using template-based generic programming.

In essence, the STL is a part of the larger C++ Standard Library, but it specifically refers to the **template-based components** that enable developers to write code that is independent of data types while maintaining high performance. The STL plays a crucial role in modern C++ programming and has had a significant impact on how developers design and implement algorithms and data structures in the language.

## Containers
**Containers** are at the core of the STL, providing versatile data structures to store and manage collections of objects. Each container type has unique features that cater to specific needs:

* **Vector**: This dynamic array automatically adjusts its size as elements are added or removed. It grants fast random access and is handy when the container's size fluctuates frequently. Example:

```cpp
#include <vector>
std::vector<int> numbers = {1, 2, 3, 4};
numbers.push_back(5); // Adds 5 to the end
```

* **List**: A doubly-linked list excelling in fast insertions and deletions, even within the middle of the container. It doesn't support random access as effectively as vectors. Example:

```cpp
#include <list>
std::list<std::string> names = {"Alice", "Bob", "Charlie"};
names.insert(++names.begin(), "David"); // Inserts "David" after "Alice"
```

* **Deque**: The double-ended queue enables efficient insertions and deletions at both ends. It balances features of vectors and lists. Example:

```cpp
#include <deque>
std::deque<double> values = {1.1, 2.2, 3.3};
values.push_front(0.0); // Adds 0.0 to the front
```

* **Set and Multiset**: These maintain unique elements. The former is sorted, while the latter allows duplicates. Example:

```cpp
#include <set>
std::set<int> uniqueNumbers = {3, 1, 4, 1};
uniqueNumbers.insert(2); // Adds 2 to the set
```

* **Map and Multimap**: These are associative containers with key-value pairs. Maps are sorted based on keys, and multimaps allow duplicate keys. Example:

```cpp
#include <map>
std::map<std::string, int> ageMap;
ageMap["Alice"] = 25; // Sets Alice's age to 25
```

* **Unordered Set and Map**: Similar to their ordered counterparts, these use hashing for faster average lookup times. Example:

```cpp
#include <unordered_set>
std::unordered_set<std::string> uniqueNames = {"Alice", "Bob", "Alice"};
uniqueNames.insert("Charlie"); // Adds "Charlie" to the set
```

## Algorithm Library
The Algorithm Library extends the capabilities of STL containers by providing numerous pre-implemented algorithms that operate on container elements. Here are some common use cases:

* **Sorting**: The `std::sort` algorithm arranges elements in a specified order. Example:

```cpp
#include <algorithm>

std::vector<int> nums = {5, 2, 7, 1, 3};
std::sort(nums.begin(), nums.end()); // Sorts in ascending order
```

* **Searching**: The `std::find` algorithm locates an element within a range. Example:

```cpp
#include <algorithm>

std::vector<std::string> words = {"apple", "banana", "cherry"};
auto it = std::find(words.begin(), words.end(), "banana");
```

* **Transformation**: The `std::transform` algorithm applies a function to each element and produces a new container. Example:

```cpp
#include <algorithm>

std::vector<int> input = {1, 2, 3};
std::vector<double> output;
std::transform(input.begin(), input.end(), std::back_inserter(output), [](int x) { return x * 2.0; });
```

* **Iteration**: The `std::for_each` algorithm performs an action on each element. Example:

```cpp
#include <algorithm>

std::vector<int> values = {10, 20, 30};
std::for_each(values.begin(), values.end(), [](int x) { std::cout << x << " "; });
```

* **Merging and Set Operations**: The `std::merge`, `std::set_union`, and `std::set_intersection` algorithms work with sorted ranges to perform operations. Example:

```cpp
#include <algorithm>

std::vector<int> sorted1 = {1, 3, 5};
std::vector<int> sorted2 = {2, 4, 5};
std::vector<int> result;
std::merge(sorted1.begin(), sorted1.end(), sorted2.begin(), sorted2.end(), std:
```