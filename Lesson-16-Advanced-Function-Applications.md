## Lesson 16: Advanced Function Applications

In the previous lesson, we delved deeper into functions and explored higher-order functions and Lambda functions in Python. Building on that knowledge, this lesson covers two more topics related to functions: decorators and recursive function calls.

### Decorators

A **decorator** is a syntactic feature in Python where **a function decorates another function or class, providing additional functionality**. A decorator itself is a function whose parameter is the function or class being decorated, and its return value is a function with the decorating functionality. Clearly, a decorator is a higher-order function — both its parameter and return value are functions. Let's first illustrate the syntax and purpose of decorators with a simple example. Suppose we have two functions named `download` and `upload` for file downloading and uploading. The code below simulates the time needed for downloading and uploading by sleeping for a random period — no actual networking is involved.

> **Note**: Actually implementing download and upload over a network in Python is also straightforward. As you continue learning, you'll get to that soon.

```Python
import random
import time


def download(filename):
    print(f'Start downloading {filename}.')
    time.sleep(random.randint(2, 6))
    print(f'{filename} download complete.')

    
def upload(filename):
    print(f'Start uploading {filename}.')
    time.sleep(random.randint(4, 8))
    print(f'{filename} upload complete.')

    
download('MySQL from Delete to Run.avi')
upload('Python from Entry to Hospital.pdf')
```

Now, we want to know how much time the `download` and `upload` functions actually take. How can we achieve this? Many of you may have already thought of it: we can record a time before the function starts and another after it ends, then subtract the two to calculate the download or upload time, as shown below.

```Python
start = time.time()
download('MySQL from Delete to Run.avi')
end = time.time()
print(f'Time taken: {end - start:.3f} seconds')
start = time.time()
upload('Python from Entry to Hospital.pdf')
end = time.time()
print(f'Time taken: {end - start:.3f} seconds')
```

With the code above, we can get the download and upload times. However, have you noticed that the code for recording the start time, calculating, and displaying the execution time is all repeated code? Experienced programmers know that **repeated code is the root of all evil**. So, is there a way to record function execution time in a simple and elegant manner without writing repeated code? In Python, decorators are the best choice for solving such problems. We can encapsulate the functionality of recording function execution time into a decorator, and then simply use that decorator wherever needed, as shown below.

```Python
import time


# Define a decorator function; its parameter is the function or class being decorated
def record_time(func):
    
    # Define a function with decorating functionality (recording the execution time of the decorated function)
    # Since we don't know what parameters the decorated function has, we use *args and **kwargs to accept all arguments
    # In Python, functions can be nested (define a function inside another function)
    def wrapper(*args, **kwargs):
        # Record the start time before executing the decorated function
        start = time.time()
        # Execute the decorated function and get its return value
        result = func(*args, **kwargs)
        # Record the end time after executing the decorated function
        end = time.time()
        # Calculate and display the execution time of the decorated function
        print(f'{func.__name__} execution time: {end - start:.3f} seconds')
        # Return the return value of the decorated function (decorators usually don't change the result)
        return result
    
    # Return the wrapper function with decorating functionality
    return wrapper
```

There are two ways to use the decorator function above. The first is to directly call the decorator function, passing in the function to be decorated and obtaining the return value. We can then use this return value to overwrite the original function, so that calling it will have the additional functionality provided by the decorator (recording execution time). Try the code below to see for yourself.

```Python
download = record_time(download)
upload = record_time(upload)
download('MySQL from Delete to Run.avi')
upload('Python from Entry to Hospital.pdf')
```

There is no longer repeated code in the code above. Although writing the decorator takes some effort, it's a one-time investment. If other functions also need to record execution time, you can simply follow the same pattern.

In Python, there is an even more convenient **syntactic sugar** (a syntax added to a programming language that doesn't affect the language's functionality but makes it easier to use and improves code readability; we call it "syntactic sugar" or "sugar-coated syntax"). You can use `@decorator_function` to directly place the decorator on the decorated function, achieving the same effect as the code above. Here's the complete code.

```Python
import random
import time


def record_time(func):

    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f'{func.__name__} execution time: {end - start:.3f} seconds')
        return result

    return wrapper


@record_time
def download(filename):
    print(f'Start downloading {filename}.')
    time.sleep(random.randint(2, 6))
    print(f'{filename} download complete.')


@record_time
def upload(filename):
    print(f'Start uploading {filename}.')
    time.sleep(random.randint(4, 8))
    print(f'{filename} upload complete.')


download('MySQL from Delete to Run.avi')
upload('Python from Entry to Hospital.pdf')
```

In the code above, we added decorators to the `download` and `upload` functions using the decorator syntactic sugar. Now, calling `download` and `upload` will record their execution times. In fact, the decorated `download` and `upload` functions are the `wrapper` function returned by the `record_time` decorator. Calling them is essentially calling the `wrapper` function, so they have the ability to record execution time.

If you want to cancel the decorator's effect, you need to do some extra work when defining the decorator function. The `wraps` function from the Python standard library's `functools` module is also a decorator. If we place it on the `wrapper` function, it helps preserve the original undecorated function, allowing you to access it via the `__wrapped__` attribute of the decorated function when you want to cancel the decorator.

```Python
import random
import time

from functools import wraps


def record_time(func):

    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f'{func.__name__} execution time: {end - start:.3f} seconds')
        return result

    return wrapper


@record_time
def download(filename):
    print(f'Start downloading {filename}.')
    time.sleep(random.randint(2, 6))
    print(f'{filename} download complete.')


@record_time
def upload(filename):
    print(f'Start uploading {filename}.')
    time.sleep(random.randint(4, 8))
    print(f'{filename} upload complete.')


download('MySQL from Delete to Run.avi')
upload('Python from Entry to Hospital.pdf')
# Cancel the decorator
download.__wrapped__('MySQL必知必会.pdf')
upload = upload.__wrapped__
upload('Python from Novice to Master.pdf')
```

**Decorator functions themselves can also be parameterized**. In simple terms, our decorator can be customized through parameters passed by the caller. We'll explain this concept when we actually use it later.

### Recursive Calls

Python allows functions to be defined inside other functions, allows functions to call each other, and also allows a function to call itself, directly or indirectly. When a function calls itself, it is called a recursive call. What is the use of recursive calls? In practice, many problems are inherently defined recursively. For example, the factorial we discussed earlier: the factorial of a non-negative integer `N` is `N` times the factorial of `N-1`, i.e., $ N! = N \times (N-1)! $. Both sides of the definition involve the concept of factorial, so it is a recursive definition. Therefore, we can write a factorial function using recursive calls.

```Python
def fac(num):
    if num in (0, 1):
        return 1
    return num * fac(num - 1)
```

In the code above, the `fac` function calls itself, which is a recursive call. The `if` condition on line 2 is called the convergence condition (or base case) of the recursion — it determines when to stop the recursive call. When calculating the factorial, if we reach the factorial of `0` or `1`, we stop the recursion and return `1` directly. The expression `num * fac(num - 1)` on line 4 is the recursive formula, i.e., the recursive definition of factorial. Let's briefly analyze the entire process when calling `fac(5)` to calculate `5!`.

```Python
# Recursive function calls pushing onto the stack
# 5 * fac(4)
# 5 * (4 * fac(3))
# 5 * (4 * (3 * fac(2)))
# 5 * (4 * (3 * (2 * fac(1))))
# Stop recursion, functions popping off the stack
# 5 * (4 * (3 * (2 * 1)))
# 5 * (4 * (3 * 2))
# 5 * (4 * 6)
# 5 * 24
# 120
print(fac(5))    # 120
```

Note that function calls use a data structure in memory called the "stack" to save the execution context of the current code. After a function call ends, this stack structure is used to restore the previous execution context. The stack is a last-in-first-out data structure, meaning the function that was pushed onto the stack first will return last, and the function that was pushed onto the stack last will return first. For example, if a function `a` calls function `b`, and `b` calls function `c`, then `a` is pushed onto the stack first and `c` is popped first. Each time a function call is entered, the stack adds one stack frame (which holds the current code execution context). When a function call ends, the stack removes one stack frame. Typically, the stack space in memory is small, so if there are too many recursive calls, it can cause a stack overflow. Therefore, **recursive calls must ensure rapid convergence**. You can try executing `fac(5000)` and see if it raises a `RecursionError` with the message: `maximum recursion depth exceeded in comparison`.

The default maximum stack depth for function calls in the official Python interpreter is `1000` levels. If this depth is exceeded, the `RecursionError` mentioned above will occur. We can change the maximum recursion depth using the `setrecursionlimit` function from the `sys` module, e.g., `sys.setrecursionlimit(10000)`, which would allow `fac(5000)` to execute successfully. However, this is not recommended because we should focus on making recursion converge quickly; otherwise, we should consider using iterative loops instead of recursion.

Another example is the Fibonacci sequence we discussed earlier. The first two numbers of the Fibonacci sequence are both `1`. Starting from the third number, each number is the sum of the two preceding numbers, which can be written as `f(n) = f(n - 1) + f(n - 2)`. This is clearly another recursive definition, so we can use the following recursive function to calculate the `n`-th Fibonacci number.

```Python
def fib(n):
    if n in (1, 2):
        return 1
    return fib(n - 1) + fib(n - 2)


# Print the first 20 Fibonacci numbers
for i in range(1, 21):
    print(fib(i))
```

It's worth noting that although the code above for calculating Fibonacci numbers looks very simple and clear, its performance is quite poor. You can think about why that is. A better approach is still the iterative loop method we discussed earlier, as shown below.

```Python
def fib(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

### Brief Summary

Decorators are a distinctive feature of Python. **They can be used to enhance existing functions**, which is a very useful programming technique. Some complex problems can be solved very simply using recursive function calls. However, **recursive calls must pay attention to the convergence condition and the recursive formula**. Only by finding the recursive formula can recursion be used, and the convergence condition determines when the recursion stops. Function calls use the stack space in memory to save and restore contexts. Stack space is typically small, so **if recursion cannot converge quickly, it is likely to cause a stack overflow error, leading to program crashes**.
