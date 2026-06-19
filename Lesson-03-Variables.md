## Lesson 03: Variables in Python

As a programmer, you may often be asked two questions by non-technical people: one is "what is a (computer) program", and the other is "what can writing (computer) programs do". Let me answer these two questions first. **A program is a collection of instructions**, and **writing a program is about using instructions to control a computer to do what we want**. So why use Python to write programs? Because **Python is simple and elegant**. Compared to programming languages like C, C++, and Java, **Python is more beginner-friendly**. Of course, this doesn't mean Python is not as powerful as other languages. **Python is almost omnipotent**. In the first lesson, we mentioned that Python can be used for server program development, cloud platform development, data analysis, machine learning, and many other fields. Python can also be used to glue together systems developed in other languages, so it is often jokingly called a "**glue language**".

### Some Computer Basics

Before systematically learning programming, let's first popularize some basic computer knowledge. A computer hardware system usually consists of five major components: **arithmetic logic unit**, **control unit**, **memory**, **input devices**, and **output devices**. The arithmetic logic unit and control unit together form what is commonly known as the **central processing unit (CPU)**, whose function is to execute various operations and control instructions. We mentioned earlier that a program is a collection of instructions. Writing a program means organizing a series of instructions in a certain way, and then using these instructions to control the computer to do what we want. Currently, the computers we use are basically based on the "von Neumann architecture". This type of computer has two key points: one is to **separate storage devices from the central processing unit**; the other is to **encode data in binary**.

Binary is a base-2 counting system, which is essentially the same as the base-10 counting system used by humans. Humans use decimal because we have ten fingers. When counting, after using all ten fingers, we have to use carry to represent larger values. Of course, there are exceptions. The Mayans, perhaps because they went barefoot for long periods, also used their toes, so they used a base-20 counting system. Guided by this counting system, the Mayan calendar differs from the one we commonly use. According to the Mayan calendar, 2012 was the last year of the previous so-called "Sun Age", and 2013 was the beginning of a new "Sun Age". This fact was later misrepresented as the absurd claim that "2012 is the end of the world according to Mayan prophecy". Many people today speculate that the reason for the slow development of Mayan civilization was related to their use of base-20. For computers, binary is the easiest to implement physically, as high voltage can represent 1 and low voltage can represent 0. Not everyone who writes programs needs to know how to convert between decimal and binary. Most of the time, we can write programs without this knowledge, but we must understand that **computers use binary counting**, and no matter what **data enters the computer's memory, it exists in binary form**.

### Variables and Types

To store data in a computer's memory, we first need to talk about the concept of variables. In programming languages, **variables are carriers of data**. Simply put, they are blocks of memory used to hold data. **The values of variables can be read and modified**, which is the foundation of all computation and control. Computers can process many types of data, the most common being numeric values. Besides numbers, there are various types of data such as text, graphics, audio, and video. Although data exists in binary form in computers, we can use different types of variables to represent the differences in data types. **Python has many data types**, and it also **allows us to define new data types** (more on this later). Here we need to understand several commonly used data types.

- Integer (`int`): Python can handle integers of any size and supports binary (e.g., `0b100`, which is 4 in decimal), octal (e.g., `0o100`, which is 64 in decimal), decimal (`100`), and hexadecimal (e.g., `0x100`, which is 256 in decimal) notations.
- Float (`float`): Floating-point numbers are decimals. They are called floating-point numbers because, when expressed in scientific notation, the decimal point's position can vary. Floats support mathematical notation (e.g., `123.456`) and scientific notation (e.g., `1.23456e2`).
- String (`str`): Strings are any text enclosed in single or double quotes, such as `'hello'` and `"hello"`.
- Boolean (`bool`): Boolean values have only two values: `True` or `False`.

### Variable Naming

Each variable needs a name, just like each of us has a name. In Python, variable naming must follow certain rules, which are divided into mandatory hard rules and recommended non-hard rules.

- Hard rules:
  - Rule 1: Variable names consist of **letters**, digits, and **underscores**, and cannot start with a digit. It should be noted that letters here refer to Unicode characters. Unicode, known as the universal character encoding, covers most of the world's writing systems, which means Chinese, Japanese, Greek letters, etc., can all be used as characters in variable names. However, special characters like `!`, `@`, and `#` cannot appear in variable names, and we strongly recommend **using English letters whenever possible**.
  - Rule 2: **Case-sensitive**. Simply put, uppercase `A` and lowercase `a` are two different variables.
  - Rule 3: Variable names **should not conflict with Python keywords** (words with special meanings, discussed later) and **reserved words** (names of existing functions, modules, etc.).
- Non-hard rules:
  - Rule 1: Variable names typically use lowercase English letters, with multiple words connected by underscores.
  - Rule 2: Protected variables start with a single underscore.
  - Rule 3: Private variables start with double underscores.

You don't need to understand rules 2 and 3 for now; they will become clear later. Of course, as a professional programmer, naming variables (in fact, all identifiers) to be **self-explanatory** is very important.

### Using Variables

The following examples illustrate variable types and their usage.

```Python
"""
Using variables to store data and perform arithmetic operations

Version: 0.1
Author: Luo Hao
"""
a = 45          # Variable a stores 45
b = 12          # Variable b stores 12
print(a + b)    # 57
print(a - b)    # 33
print(a * b)    # 540
print(a / b)    # 3.75
```

In Python, you can use the `type` function to check the type of a variable. The concept of functions in programming is basically the same as in mathematics. I'm sure everyone is familiar with mathematical functions, which include a function name, arguments, and return values. If you don't understand the concept of functions yet, don't worry; we will cover the definition and usage of functions in detail later.

```Python
"""
Using type() to check variable types

Version: 0.1
Author: Luo Hao
"""
a = 100
b = 12.345
c = 'hello, world'
d = True
print(type(a))    # <class 'int'>
print(type(b))    # <class 'float'>
print(type(c))    # <class 'str'>
print(type(d))    # <class 'bool'>
```

Different types of variables can be converted between each other using Python's built-in functions.

- `int()`: Converts a number or string to an integer, with an optional base parameter.
- `float()`: Converts a string to a floating-point number.
- `str()`: Converts the specified object to a string form, with an optional encoding parameter.
- `chr()`: Converts an integer to the corresponding Unicode character (a single character).
- `ord()`: Converts a character (a single character) to its corresponding Unicode code point (integer).

The following example demonstrates type conversion operations in Python.

```Python
"""
Type conversion operations in Python

Version: 0.1
Author: Luo Hao
"""
a = 100
b = 12.345
c = 'hello, world'
d = True
# Convert integer to float
print(float(a))    # 100.0
# Convert float to string (quotes won't appear when outputting)
print(str(b))      # 12.345
# Convert string to boolean (non-empty strings become True)
print(bool(c))     # True
# Convert boolean to integer (True becomes 1, False becomes 0)
print(int(d))      # 1
# Convert integer to corresponding character (97 corresponds to 'a')
print(chr(97))     # a
# Convert character to its ASCII code (in Python, characters use the same representation as strings)
print(ord('a'))    # 97
```

### Summary

In Python programs, we can **use variables to store data**, **variables have different types**, **variables can be operated on** (explained in detail in the next lesson), and **variable types can be converted using built-in functions**.
