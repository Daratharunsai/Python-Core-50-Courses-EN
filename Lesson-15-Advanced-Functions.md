## Lesson 15: Advanced Functions

Earlier, we covered the basics of functions and the common data types in Python. Variables of these types can serve as function parameters or return values, and using functions well allows us to accomplish even more.

### Keyword Arguments

Below is a function that determines whether three given side lengths can form a triangle. When calling the function, you can either specify parameter names or not, as shown below.

```Python
def is_triangle(a, b, c):
    print(f'a = {a}, b = {b}, c = {c}')
    return a + b > c and b + c > a and a + c > b


# When calling the function without specifying parameter names, arguments are matched by position
print(is_triangle(1, 2, 3))
# Call the function using "parameter_name=parameter_value" in order
print(is_triangle(a=1, b=2, c=3))
# Call the function using "parameter_name=parameter_value" out of order
print(is_triangle(c=3, a=1, b=2))
```

Without special handling, function parameters are **positional parameters**, meaning arguments are matched by position, as shown in line 7 of the code above, where the values `1`, `2`, `3` are assigned to parameters `a`, `b`, `c` respectively. You can also pass arguments using the `parameter_name=parameter_value` syntax. Since parameter names are specified, the order of arguments can be rearranged, as shown in lines 9 and 11 above.

If you want to force the caller to always pass arguments using the `parameter_name=parameter_value` syntax, you can use **keyword-only arguments** instead of positional parameters. Keyword-only arguments are parameters written after a `*` in the function's parameter list, as shown below.

```Python
def is_triangle(*, a, b, c):
    print(f'a = {a}, b = {b}, c = {c}')
    return a + b > c and b + c > a and a + c > b


# TypeError: is_triangle() takes 0 positional arguments but 3 were given
# print(is_triangle(3, 4, 5))
# Arguments must be passed using "parameter_name=parameter_value"; order doesn't matter
print(is_triangle(a=3, b=4, c=5))
print(is_triangle(c=5, b=4, a=3))
```

> **Note**: In the `is_triangle` function above, the `*` in the parameter list acts as a separator. Parameters before `*` are positional parameters, while parameters after `*` are keyword-only arguments.

We've previously learned that **variable-length arguments** `*args` can be used in a function's parameter list to accept any number of arguments. However, let's see if `*args` can accept named arguments.

```Python
def calc(*args):
    result = 0
    for arg in args:
        if type(arg) in (int, float):
            result += arg
    return result


print(calc(a=1, b=2, c=3))
```

Executing the code above will raise a `TypeError` with the message `calc() got an unexpected keyword argument 'a'`. This shows that `*args` cannot handle named arguments. When designing a function, if you don't know how many arguments the caller will pass or whether they will specify parameter names, you can use both variable-length arguments and **keyword arguments**. Keyword arguments assemble the named arguments into a dictionary, where the parameter names are the keys and the parameter values are the values, as shown below.

```Python
def calc(*args, **kwargs):
    result = 0
    for arg in args:
        if type(arg) in (int, float):
            result += arg
    for value in kwargs.values():
        if type(value) in (int, float):
            result += value
    return result


print(calc())                  # 0
print(calc(1, 2, 3))           # 6
print(calc(a=1, b=2, c=3))     # 6
print(calc(1, 2, c=3, d=4))    # 10
```

> **Tip**: **Arguments without parameter names (positional arguments) must appear before arguments with parameter names (keyword arguments)**; otherwise, an exception will be raised. For example, executing `calc(1, 2, c=3, d=4, 5)` will raise a `SyntaxError` with the message `positional argument follows keyword argument`.

### Higher-Order Functions

In the previous lessons, we discussed object-oriented programming. In the world of object-oriented programming, everything is an object, so classes and functions are also objects. Function parameters and return values can be objects of any type, which means **functions themselves can also be used as parameters or return values of other functions**. This is what we call **higher-order functions**.

If we want the `calc` function above to not only sum multiple arguments but also multiply them or perform other binary operations, we can rewrite the code using higher-order functions. We remove the addition operation from the function, as shown below.

```Python
def calc(*args, init_value, op, **kwargs):
    result = init_value
    for arg in args:
        if type(arg) in (int, float):
            result = op(result, arg)
    for value in kwargs.values():
        if type(value) in (int, float):
            result = op(result, value)
    return result
```

Note that the function above now has two additional parameters: `init_value` represents the initial value for the operation, and `op` represents the binary operation function. The refactored `calc` function can not only sum multiple parameters but also multiply them, as shown below.

```Python
def add(x, y):
    return x + y


def mul(x, y):
    return x * y


print(calc(1, 2, 3, init_value=0, op=add, x=4, y=5))      # 15
print(calc(1, 2, x=3, y=4, z=5, init_value=1, op=mul))    # 120
```

By using higher-order functions, the `calc` function is no longer coupled to the addition operation, making it more flexible and versatile. This is a decoupling technique that, while slightly harder for beginners to grasp, is very powerful. Note that **passing a function as an argument is different from calling a function**. **Calling a function requires parentheses after the function name, whereas passing a function as an argument only requires the function name.** The code above could also be written without defining `add` and `mul` functions, since the `operator` module in the Python standard library provides the `add` function for addition and the `mul` function for multiplication. We can use them directly, as shown below.

```Python
import operator

print(calc(1, 2, 3, init_value=0, op=operator.add, x=4, y=5))      # 15
print(calc(1, 2, x=3, y=4, z=5, init_value=1, op=operator.mul))    # 120
```

Python has several built-in higher-order functions. The `filter` and `map` functions we mentioned earlier are higher-order functions. The former can filter elements in a sequence, and the latter can map elements in a sequence. For example, if we want to remove all odd numbers from a list of integers and square each even number to create a new list, we can use these two functions as follows.

```Python
def is_even(num):
    return num % 2 == 0


def square(num):
    return num ** 2


numbers1 = [35, 12, 8, 99, 60, 52]
numbers2 = list(map(square, filter(is_even, numbers1)))
print(numbers2)    # [144, 64, 3600, 2704]
```

Of course, the same result can be achieved with a list comprehension, which is simpler and more elegant.

```Python
numbers1 = [35, 12, 8, 99, 60, 52]
numbers2 = [num ** 2 for num in numbers1 if num % 2 == 0]
print(numbers2)    # [144, 64, 3600, 2704]
```

### Lambda Functions

When using higher-order functions, if the function being passed as an argument or returned as a value is very simple — just a single line of code — we can use a **Lambda function**. Lambda functions in Python are functions without a name, often referred to as **anonymous functions**. An anonymous function can only have one line of code, and the result of the expression in that line serves as the return value of the anonymous function. Both the `is_even` and `square` functions in the code above consist of a single line, so we can replace them with Lambda functions.

```Python
numbers1 = [35, 12, 8, 99, 60, 52]
numbers2 = list(map(lambda x: x ** 2, filter(lambda x: x % 2 == 0, numbers1)))
print(numbers2)    # [144, 64, 3600, 2704]
```

As shown above, the keyword for defining a Lambda function is `lambda`, followed by the function's parameters (separated by commas if there are multiple). After the colon is the function body, which is usually an expression whose result is the return value of the Lambda function — no `return` keyword is needed.

If you need simple binary functions like addition, subtraction, multiplication, or division, you can also write them as Lambda functions. For example, when calling the `calc` function above, you can pass a Lambda function as the value for the `op` parameter. The `op` parameter can also have a default value, such as a Lambda function for addition.

```Python
def calc(*args, init_value=0, op=lambda x, y: x + y, **kwargs):
    result = init_value
    for arg in args:
        if type(arg) in (int, float):
            result = op(result, arg)
    for value in kwargs.values():
        if type(value) in (int, float):
            result = op(result, value)
    return result


# Call calc using default values for init_value and op
print(calc(1, 2, 3, x=4, y=5))    # 15
# Call calc, passing a Lambda function as the op argument
print(calc(1, 2, 3, x=4, y=5, init_value=1, op=lambda x, y: x * y))    # 120
```

> **Tip**: Note the `calc` function above uses variable-length arguments, keyword arguments, and keyword-only arguments simultaneously. Keyword-only arguments must be placed between variable-length and keyword arguments. When passing arguments, variable-length arguments come first, and the order of keyword and keyword-only arguments does not matter.

Many functions can be implemented in a single line of code in Python. We can define these functions using Lambda functions and call them just like regular functions.

```Python
import operator, functools

# One-liner to define a factorial function
fac = lambda num: functools.reduce(operator.mul, range(1, num + 1), 1)
# One-liner to define a prime-checking function
is_prime = lambda x: x > 1 and all(map(lambda f: x % f, range(2, int(x ** 0.5) + 1)))

# Call the Lambda functions
print(fac(10))        # 3628800
print(is_prime(9))    # False
```

> **Tip 1**: The `reduce` function used above comes from the `functools` module in the Python standard library. It performs reduction operations on data. Generally speaking, **filtering**, **mapping**, and **reducing** are three crucial steps in data processing, and Python's standard library provides support for all three.
>
> **Tip 2**: The `all` function used above is a built-in Python function. If all boolean values in the passed sequence are `True`, `all` returns `True`; otherwise, it returns `False`.

### Brief Summary

Functions in Python can use variable-length arguments `*args` and keyword arguments `**kwargs` to accept any number of arguments. Arguments can be passed with or without parameter names. Variable-length arguments are treated as a tuple, while keyword arguments are treated as a dictionary. **Functions in Python are first-class functions; they can be assigned to variables and used as parameters or return values of other functions**, meaning we can use higher-order functions in Python. If the function we want to define is very simple — just one line of code without needing a name — we can use a Lambda function (anonymous function).
