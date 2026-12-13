# Template
Templates are one Of the most powerful and flexible features Of the language, allowing you to write generic and reusable code that can work with any data type. 
Templates can be used to create generic functions and generic classes that can operate on any type specified at compile-time. 
This not only reduces code duplication but also increases the efficiency and maintainability Of your programs. 
Mastering templates is essential for writing efficient, scalable, and type-safe code in Modern C++ (C++11, C++ 14, 17, 20 and C ++23).

# Focusing on two primary types: 
Function Templates and Class Templates. 
Both types of templates enable developers to create flexible and reusable components, which are particularly useful in large projects or 
libraries where generic code can be applied across different data types.

We will also examine how templates contribute to code reusability and flexibility.
1) allow you to write code that works with any data type.
2) Instead of writing multiple overloaded functions or duplicated class definitions for every possible data type, you can create a template a blueprint that thc compiler can use to generate code for the required data type when the program is compiled.
3) Templates enable a mechanism called generic programming, that emphasizes writing algorithms and data structures that can work with any data type.

# 3.1.1 Function Templates 
A function template is a blueprint for a function that can operate on any data type Rather than writing different versions Of the same function for different data types,
a function template allows you to write a single function definition aud then use it with any type during instantiation. 

Syntax Of Function Templates 
The syntax for defining a function template is simple and intuitive:

template <typename T>                 //declaration of template, T is placeholder for any data type
// that will be specified when thc function is called.
template T funName(T parameter)  
{ / / function body}

Note: template T funName(T parameter)  
//This defines the function. The type of the parameter and the return type are both T, which allows the function to handle any type.


1) Example of a Simple Function Template
   Here's an example of a function template that returns thc larger of two values:
   <img width="803" height="910" alt="image" src="https://github.com/user-attachments/assets/fabc274b-465a-49fd-b1d4-eeb35c61b427" />
   
   The getMax function is defined as a template and can bc used with any type. 
   In this example, the template function is called twice: once with int values and once with double values.
   The compiler generates the appropriate function code for each type. The key point here is that the same function template works with multiple types
   (like int and double in the example), making the code much more reusable.

## Template Specialization for Functions 
While function templates provide a generic solution for most use cases, sometimes you may want a different behavior for a specific type. 
In such cases, you can specialize a template function for a particular type:
<img width="795" height="914" alt="image" src="https://github.com/user-attachments/assets/f855b09e-14a0-4dc8-a4bd-c4feb8506ca5" />

The function getMax has a specialization for char types, so when the char type is passed, a different implementation is used. 
This allows for customized behavior for specific data types. 
Template specialization is an important tool when a generic template cannot handle certain types in the same way as others.

## Multiple Template Parameters 
A function template can have more than one parameter, allowing you to handle functions with multiple types. 
For example:
<img width="801" height="792" alt="image" src="https://github.com/user-attachments/assets/537de189-6071-4db2-aa2f-a5895dec3d78" />

Here, add is a template function that takes two parameters of different types (T and U) and returns a result Of type T. 
This allows the function to work with values Of different types, such as adding an integer and a double.

# 3.1 2 Class Templates 
A class template is similar to a function template but for defining classes that can work with any data type. 
By using class templates, you can define a single class that works with any type and then instantiate objects of that class with specific types. 

Syntax Of Class Templates : 
The syntax for defining a class template is similar to that Of a function template:
<img width="940" height="459" alt="image" src="https://github.com/user-attachments/assets/ae540d4c-2a1b-4824-9c1d-9522b069ce92" />
<img width="809" height="888" alt="image" src="https://github.com/user-attachments/assets/2ff2abcd-1032-4f08-8c72-b2afaea2366d" />

The Box class is a template that works with any type. We instantiate two objects: intBox (which stores an int) and doubleBox (which stores a double). 
By using class templates, you can create a single class that is capable of working with any type.

## Template Specialization for Classes 
Class templates can also be specialized for specific types. This allows you to customize behavior for a particular type:
<img width="622" height="919" alt="image" src="https://github.com/user-attachments/assets/2e36bd3d-442d-47bf-82d3-a59ec7b7cc59" />
Here, the Printer class is specialized for int, so when an int is passed to the print method, the specialized implementation is used. 
This provides the flexibility to handle types differently when needed.

## Template Parameters with Multiple Types 
Just like function templates, class templates can also take multiple type parameters, allowing you to define classes that can work with multiple types at once.
<img width="764" height="920" alt="image" src="https://github.com/user-attachments/assets/4784989b-f0f2-43d9-972f-746577eff309" />
In this example, Pair is a class template that accepts two type parameters (T andU). It stores two values of different types and provides a method to print them.

# Advantages of Using Templates
1. Code Reusability: Templates allow you to write code once and reuse it with
different types. This eliminates code duplication and simplifies maintenance.
2. Type Safety: Templates ensure that the correct types are used in the function or
class, allowing the compiler to catch type mismatches at compile time rather than
runtime.
3. Efficiency: Templates arc resolved at compile time, which often leads to more
efficient code compared to traditional polymorphism (e.g., using virtual functions)
since the compiler can optimize it for specific types.
4. Flexibility: Templates allow you to create generic functions and classes that can
work with a wide range of data types, making your code morc flexible and
extensible.
5. Generic Programming: Templates enable you to write generic code that can be
applied across various data types without being constrained to specific ones.

6. Ease of Maintenance: Instead of maintaining multiple versions of a function or
class for different types, templates let you maintain just one implementation,
making it easier to modify and update the code

# Conclusion
Templates are a cornerstone of Modern C++ programming. They enable you to create generic functions and classes that are type-safe, reusable, and efficient. 
Mastering function and class templates will allow you to write more flexible, scalable, and maintainable code. 
Understanding the power of templates is critical to mastering in C++11/14/17/20/23 and is essential for writing high performance code that can handle a wide range of use cases.

# 3.2 Advanced Templates
Templates are a cornerstone of generic programming, enabling developers to write functions and classes that can operate on any data type.
while basic templates allow you to handle a single type parameter, advanced template features in Modern C++ provide an even more powerful 
and flexible approach to generic programming. 
This section will dive deep into advanced template techniques, focusing on templates with multiple parameters, variadic templates, and template specialization, 
including SFINAE (Substitution Failure Is Not An Error).

## 3.2.1 Templates with Multiple Parameters
Templates with multiple parameters allow you to define more complex generic algorithms that can operate on multiple types at once. 
These multi-parameter templates are not only useful for defining more versatile functions and classes but also enhance type safety and maintainability 
by allowing you to create more complex, reusable code that can work across a variety of types.
In Real world, handle functions and classes that deal with more than just one type.

## Defining Templates with Multiple Parameters : Class Example
TO define a template with multiple parameters, simply list the type parameters separated by commas inside the angle brackets (< >). 
This enables you to work with two or more types in the same function or class. 

The syntax is simple and intuitive:
<img width="940" height="599" alt="image" src="https://github.com/user-attachments/assets/f1b6ab4f-9ea0-4ab5-ae87-9fd319274671" />
 
In this example, the Pair class takes two type parameters: T and U. 
These parameters represent the types of the two elements in the pair.
When you instantiate the Pair class with int and double, the template is specialized for these types. 
This enables you to have a pair of different types, like int and double.

## Template with Multiple Parameters: Function Example
Templates with multiple parameters are not limited to classes. 
You can also define function templates that work with multiple types. 
Consider a function that swaps two values of different types:
<img width="940" height="613" alt="image" src="https://github.com/user-attachments/assets/917698b2-72fa-4716-af0a-8e7761351dc0" />

In this function template, T and U are used as placeholder types. 
The function can handle two parameters of different types (int and double in the example above). 
This is a simple but powerful way to create functions that work generically across multiple types, eliminating the need for overloads or duplicating code.

# 3.2.2 Variadic Templates
Introduced in C++11, variadic templates are one of the most significant advancements in template programming.
A variadic template allows a function or class to accept any number of arguments, making it ideal for situations where the number of parameters is not known in advance.
This capability is critical when working with collections of values, like in containers or tuples, or when defining functions that need to handle a flexible number of arguments.

Syntax and Functionality Of Variadic Templates :

## Variadic Templates with Functions:
The key to variadic templates is the ellipsis(…) operator, which allows you to define templates that accept a variable number of parameters. 
The most common use of this feature is for recursive functions that process each argument individually until all arguments are consumed. 
Here's an example Of a simple variadic template function that prints all the arguments passed to it:
<img width="672" height="879" alt="image" src="https://github.com/user-attachments/assets/89579067-3364-449b-89bd-54d5f9d8b64e" />

In this example: 
The first print function is the base case that handles when there is only one argument left. 
The second print function is a recursive variadic template that takes at least One argument of type T and any number of additional arguments (Args...). 
The recursion unpacks thc variadic arguments and calls thc print function until no arguments remain.

## 3.2.3 Variadic Templates with Classes
 Variadic templates aren't just for functions; you can also use them in class templates. 
 One powerful use case for variadic class templates is storing multiple types in a data structure, like a tuple. 
 Let's look at an example where a variadic class template is used to store a collection of values:
 <img width="557" height="947" alt="image" src="https://github.com/user-attachments/assets/0209eb8c-a9dc-4f1e-9304-4f33446638b0" />

Here, Storage is a variadic class template that accepts any number of types. 
It uses a tuple to store these types. 
The printHelper function recursively prints each element Of the tuple, utilizing constexpr to ensure the recursion terminates once all elements are processed.

## Variadic Templates in Standard Library
Variadic templates are a cornerstone of many features in the C++ standard library. 
For example, and variadic function templates like std::printf all rely heavily on variadic templates. 
Understanding how to use them will help you write more efficient and flexible code that can adapt to many different use cases.

# 3.2.4 Specialization and SFINAE (Substitution Failure Is Not An Error) 
Template specialization and SFINAE (Substitution Failure Is Not An Error) are techniques that enhance the flexibility and safety Of generic programming in C++. 
While templates are incredibly powerful, sometimes you need to adjust the behavior of a template based on specific types or conditions. 
Template specialization allows you to provide custom logic for particular types, 
while SFINAE enables you to selectively disable or enable template instantiation based on type traits.

<img width="772" height="684" alt="image" src="https://github.com/user-attachments/assets/4536a8ce-e13d-46e7-b79e-3ab17ce7ce63" />
<img width="734" height="864" alt="image" src="https://github.com/user-attachments/assets/9ecf0478-6096-4e9a-9e9a-beed2c831ac4" />
<img width="764" height="895" alt="image" src="https://github.com/user-attachments/assets/aec2fdd5-1a76-44a7-88e4-a21c26b26aab" />
<img width="823" height="935" alt="image" src="https://github.com/user-attachments/assets/9f93e9e3-eee3-4fb9-bf6e-23ac7f226bcd" />
<img width="735" height="503" alt="image" src="https://github.com/user-attachments/assets/94d65e06-bdab-4f27-b008-3f94dbba260a" />

Template specialization allows you to provide a specific implementation of a template for a particular type. 
This can be helpful when the generic template doesn't behave as expected for certain types and needs to be customized. 
Here's an example of function template specialization:
<img width="634" height="935" alt="image" src="https://github.com/user-attachments/assets/bccf5124-6f60-4058-88d8-58f52e88a41a" />

In this example:
The printValue function is specialized for int, meaning that when you pass an int, it uses the specialized version. 
For other types, the general template is used.
Specialization is a powerful tool for creating more optimized or tailored behavior for certain types without abandoning the flexibility of templates.

# SFINAE (Substitution Failure Is Not An Error) 
SFINAE is a concept in C++ that allows you to enable or disable certain template instantiations based on type traits. 
The idea behind SFINAE is that if a template cannot be instantiated for a particular type, the compiler doesn't throw an error but instead "fails" gracefully and continues to try Other possible instantiations. 
This enables more fine-grained control over template behavior.
SFINAE is often used in combination with std::enable_if to conditionally enable or disable template overloads based on type properties. 

Here's an example using SFINAE with to differentiate between integral and floating-point types:
<img width="816" height="917" alt="image" src="https://github.com/user-attachments/assets/f5a6ccf0-b62e-4707-94cb-2d6900dd0989" />

# Conclusion 
Advanced template features such as templates with multiple parameters, variadic templates, specialization, and SFINAE are some Of the most powerful and flexible aspects of C++ programming. 
Mastering these techniques will greatly enhance your ability to write type-safe, generic, and efficient code. 
Understanding when and how to apply these features allows you to harness the full potential of templates in Modern 
C++, making your code more reusable, maintainable, and scalable across different use cases and projects. 
These tools form the foundation for many of the sophisticated generic programming techniques found in the C++ Standard Library and beyond.

# 5.1 Improvements in C++14
C++14 was a relatively minor update to the C++ language compared to C++11, but it introduced several important refinements that improved usability, performance, and the expressiveness of the language.
it polished and expanded upon many of the language's features, making it more efficient and developer-friendly.
 1. Template Enhancements
 2. Advanced Lambda Expressions 
 3. Enhancements in Data Types
# 1. Template Enhancements
C++14 enhanced the template system in a number of useful ways. These changes improve the efficiency and flexibility of templates, 
making it easier for developers to write generic code and deal with advanced template metaprogramming scenarios.
## 1. Variable Templates 
A highly anticipated feature in C++14 was variable templates, which allows you to create templates for variables,
rather than just functions or classes. This helps improve readability and simplifies many scenarios, such as defining constant values or providing type-dependent variables.

<img width="940" height="711" alt="image" src="https://github.com/user-attachments/assets/0f3de620-bb0c-439b-a27d-7f948d432f5f" />

## 2. Template Parameter Deduction for Function 
C++14 introduced simplified template parameter deduction, which allows the compiler to deduce the types of template parameters based on function arguments more intelligently. This reduces the need for verbose type declarations and enables the development of more flexible generic functions. 
For example, when writing template functions that take only one argument, you don't need to explicitly specify the type for that argument. The compiler will deduce it: 
Example: 
<img width="940" height="562" alt="image" src="https://github.com/user-attachments/assets/ba3acecc-2a6c-4750-a349-7354d02ec9d9" />

## 3. Generic Lambdas in Templates 
In C++ 14, lambda expressions became more versatile, as you could use generic lambdas with template-like argument types.
This feature eliminates the need for complex std::function objects and offers the ability to write highly generic, reusable lambda functions.
<img width="940" height="575" alt="image" src="https://github.com/user-attachments/assets/88dcbd11-af3a-4318-aa55-55d42b14dd9f" />

## 4. Extended decltype Usage
C++14 improved the usability of the decltype specifier in templates, allowing it to deduce return types more easily and without explicit specification.
<img width="940" height="412" alt="image" src="https://github.com/user-attachments/assets/aa91ed6f-595b-4abb-a063-fcefdeb8f91f" />

 
Improvements in C++20 
6.1 Concepts
6.2 Ranges











































 

