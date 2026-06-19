## Lesson 13: Functions and Modules

Before we dive into today's topic, let's first look at a math problem. How many positive integer solutions does the following equation have?

$$
x_1 + x_2 + x_3 + x_4 = 8
$$

You may have already realized that this problem is equivalent to dividing `8` apples into four groups with at least one apple per group. Therefore, it can be further equated to inserting three separators into the `7` gaps between `8` apples to divide them into four groups, i.e., the number of ways to choose `3` gaps out of `7` to place the separators. So the answer is $C_7^3=35$. The formula for combinations is shown below.

$$
C_M^N = \frac {M!} {N!(M-N)!}
$$

Based on what we've learned earlier, we can use loops with multiplication to calculate factorials. The following Python code calculates the value of $C_M^N$.

```Python
"""
Input M and N to calculate C(M,N)

Version: 0.1
Author: Luo Hao
"""
m = int(input('m = '))
n = int(input('n = '))
# Calculate the factorial of m
fm = 1
for num in range(1, m + 1):
    fm *= num
# Calculate the factorial of n
fn = 1
for num in range(1, n + 1):
    fn *= num
# Calculate the factorial of m-n
fk = 1
for num in range(1, m - n + 1):
    fk *= num
# Calculate C(M,N)
print(fm // fn // fk)
```

### The Role of Functions

Did you notice that in the code above, we calculated the factorial three times? Although the values of `m`, `n`, and `m - n` are different, the three blocks of code are essentially the same — they are repeated code. The world-class programming master *Martin Fowler* once said: "**There are many kinds of bad smells in code, and repetition is the worst!**" To write high-quality code, the first thing to solve is the problem of repeated code. For the code above, we can encapsulate the factorial calculation functionality into a code block called a "function". Whenever we need to calculate a factorial, we simply "call the function".

### Defining Functions

Mathematical functions usually take the form `y = f(x)` or `z = g(x, y)`. In `y = f(x)`, `f` is the function name, `x` is the independent variable, and `y` is the dependent variable. In `z = g(x, y)`, `g` is the function name, `x` and `y` are independent variables, and `z` is the dependent variable. Python functions follow the same structure — each function has its own name, parameters, and return value. We usually refer to the independent variables of a Python function as parameters and the dependent variable as the return value.

In Python, you can define a function using the `def` keyword. Like variables, each function should have a descriptive name, following the same naming rules as variables (recall the variable naming rules we discussed earlier). Parameters to be passed to the function are placed in parentheses after the function name — these are the independent variables we just mentioned. After the function finishes executing, we use the `return` keyword to return the function's result, which is the dependent variable. The code block that a function executes (what it does) is also represented by indentation, just like the code blocks in branches and loops. Don't forget the `:` at the end of the `def` line — as we've reminded before, it should be entered in English input mode.

We can refactor the earlier code using functions. **Refactoring means adjusting the structure of the code without affecting the execution result.** The refactored code is shown below.

```Python
"""
Input M and N to calculate C(M,N)

Version: 0.1
Author: Luo Hao
"""


# Define function: def is the keyword for defining a function, fac is the function name, num is the parameter (independent variable)
def fac(num):
    """Calculate factorial"""
    result = 1
    for n in range(1, num + 1):
        result *= n
    # Return the factorial of num (dependent variable)
    return result


m = int(input('m = '))
n = int(input('n = '))
# When factorial calculation is needed, no need to write repeated code; just call the function fac
# The syntax for calling a function is to put parentheses after the function name and pass in arguments
print(fac(m) // fac(n) // fac(m - n))
```

> **Note**: In fact, the `math` module in the Python standard library already has a function called `factorial` that calculates factorials. We can directly use that function. **The functions we use in the future will either be custom functions or functions provided by the Python standard library or third-party libraries.**

### Function Parameters

#### Default Parameter Values

If a function does not have a `return` statement, it returns `None` by default, which represents a null value. Additionally, when defining a function, it can have no parameters, but the parentheses after the function name are mandatory. Python also allows function parameters to have default values. We can encapsulate the dice-rolling functionality from the earlier "CRAPS gambling game" example into a function, as shown below.

```Python
"""
Default parameter values

Version: 0.1
Author: Luo Hao
"""
from random import randint


# Define the dice rolling function, n indicates the number of dice, default value is 2
def roll_dice(n=2):
    """Roll dice and return the total points"""
    total = 0
    for _ in range(n):
        total += randint(1, 6)
    return total


# If no argument is specified, n uses the default value 2, meaning roll two dice
print(roll_dice())
# Pass argument 3, variable n is assigned the value 3, meaning roll three dice
print(roll_dice(3))
```

Let's look at an even simpler example.

```Python
def add(a=0, b=0, c=0):
    """Sum three numbers"""
    return a + b + c


# Call add with no arguments; a, b, c all use default value 0
print(add())         # 0
# Call add with one argument; it is assigned to a, b and c use default value 0
print(add(1))        # 1
# Call add with two arguments; 1 and 2 are assigned to a and b, c uses default value 0
print(add(1, 2))     # 3
# Call add with three arguments; assigned to a, b, c respectively
print(add(1, 2, 3))  # 6
# Arguments can be passed out of order using "parameter_name=parameter_value"
print(add(c=50, a=100, b=200))    # 350
```

> **Note**: Parameters with default values must be placed after parameters without default values; otherwise, a `SyntaxError` will be raised with the message: `non-default argument follows default argument`.

#### Variable-length Arguments

Next, we can implement an `add` function that sums an arbitrary number of values. Python functions support variable-length arguments through the star expression syntax. Variable-length arguments allow a function to accept `0` or any number of arguments. When developing commercial projects as a team, you may need to design functions for others to use, but sometimes you don't know how many arguments the caller will pass. In such cases, variable-length arguments come in handy. The following code demonstrates an `add` function that sums an arbitrary number of values using variable-length arguments.

```Python
"""
Variable-length arguments

Version: 0.1
Author: Luo Hao
"""


# Use star expression to indicate that args can receive 0 or any number of arguments
def add(*args):
    total = 0
    # Variable-length arguments can be iterated in a for loop to retrieve each value
    for val in args:
        if type(val) in (int, float):
            total += val
    return total


# When calling add, you can pass 0 or any number of arguments
print(add())
print(add(1))
print(add(1, 2))
print(add(1, 2, 3))
print(add(1, 3, 5, 7, 9))
```

### Managing Functions with Modules

No matter what programming language you use, naming variables and functions can be a headache because we often encounter the awkward problem of **naming conflicts**. The simplest scenario is defining two functions with the same name in the same `.py` file, as shown below.

```Python
def foo():
    print('hello, world!')


def foo():
    print('goodbye, world!')

    
foo()    # Guess what calling foo will output
```

Of course, the above situation is easy to avoid. However, when working on a team project, multiple programmers might define functions named `foo`. How do we resolve naming conflicts in such cases? The answer is simple: in Python, each file represents a module. We can have functions with the same name in different modules. When using a function, we import the specific module using the `import` keyword and then use the **fully qualified name** to distinguish which module's `foo` function we want to call. The code is shown below.

`module1.py`

```Python
def foo():
    print('hello, world!')
```

`module2.py`

```Python
def foo():
    print('goodbye, world!')
```

`test.py`

```Python
import module1
import module2

# Call the function using "module_name.function_name" (fully qualified name)
module1.foo()    # hello, world!
module2.foo()    # goodbye, world!
```

When importing a module, we can also use the `as` keyword to give it an alias, allowing us to use a shorter fully qualified name.

`test.py`

```Python
import module1 as m1
import module2 as m2

m1.foo()    # hello, world!
m2.foo()    # goodbye, world!
```

In the code above, we imported the modules that define the functions. We can also use the `from...import...` syntax to directly import the needed functions from a module, as shown below.

`test.py`

```Python
from module1 import foo

foo()    # hello, world!

from module2 import foo

foo()    # goodbye, world!
```

However, if we import functions with the same name from two different modules, the later import will override the earlier one. In the code below, calling `foo` will output `hello, world!` because we first imported `foo` from `module2` and then imported `foo` from `module1`. If the two `from...import...` statements were reversed, the result would be different.

`test.py`

```Python
from module2 import foo
from module1 import foo

foo()    # hello, world!
```

If we want to use both `foo` functions from the two modules in the same code, there is a way — as you may have guessed — using the `as` keyword to alias the imported functions, as shown below.

`test.py`

```Python
from module1 import foo as f1
from module2 import foo as f2

f1()    # hello, world!
f2()    # goodbye, world!
```

### Modules and Functions in the Standard Library

The Python standard library provides a large number of modules and functions to simplify development. The `random` module we used earlier provides functions for generating random numbers and performing random sampling. The `time` module provides functions related to time operations. The factorial function we used above already exists in the `math` module of the Python standard library, so we don't need to write it ourselves in practice. The `math` module also includes mathematical functions for calculating sine, cosine, exponentiation, logarithms, and more. As we continue to learn Python programming, we will use more modules and functions.

The Python standard library also has a category of functions that can be used directly without `import`. These are called built-in functions. They are very useful and commonly used. The following table lists some of these built-in functions.

| Function | Description |
| ------- | ----------- |
| `abs`   | Returns the absolute value of a number, e.g., `abs(-1.3)` returns `1.3`. |
| `bin`   | Converts an integer to a binary string prefixed with `'0b'`, e.g., `bin(123)` returns `'0b1111011'`. |
| `chr`   | Converts a Unicode code to its corresponding character, e.g., `chr(8364)` returns `'€'`. |
| `hex`   | Converts an integer to a hexadecimal string prefixed with `'0x'`, e.g., `hex(123)` returns `'0x7b'`. |
| `input` | Reads a line from input and returns it as a string. |
| `len`   | Returns the length of a string, list, etc. |
| `max`   | Returns the maximum value among multiple arguments or an iterable, e.g., `max(12, 95, 37)` returns `95`. |
| `min`   | Returns the minimum value among multiple arguments or an iterable, e.g., `min(12, 95, 37)` returns `12`. |
| `oct`   | Converts an integer to an octal string prefixed with `'0o'`, e.g., `oct(123)` returns `'0o173'`. |
| `open`  | Opens a file and returns a file object. |
| `ord`   | Converts a character to its corresponding Unicode code, e.g., `ord('€')` returns `8364`. |
| `pow`   | Performs exponentiation, e.g., `pow(2, 3)` returns `8`; `pow(2, 0.5)` returns `1.4142135623730951`. |
| `print` | Prints output. |
| `range` | Constructs a range sequence, e.g., `range(100)` produces a sequence of integers from `0` to `99`. |
| `round` | Rounds a number to the specified precision, e.g., `round(1.23456, 4)` returns `1.2346`. |
| `sum`   | Sums the items in a sequence from left to right, e.g., `sum(range(1, 101))` returns `5050`. |
| `type`  | Returns the type of an object, e.g., `type(10)` returns `int`; `type('hello')` returns `str`. |

### Brief Summary

**A function encapsulates relatively independent and reusable code.** Learning to define and use functions allows you to write better quality code. Of course, the Python standard library already provides a large number of modules and commonly used functions. By using these modules and functions effectively, you can do more with less code. If these modules and functions don't meet your needs, you can define your own functions and use the module concept to manage them.
