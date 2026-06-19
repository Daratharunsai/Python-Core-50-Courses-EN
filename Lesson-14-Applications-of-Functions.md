## Lesson 14: Applications of Functions

Next, we will walk through some cases to demonstrate the application of functions.

### Classic Mini Cases

#### Case 1: Design a function to generate a verification code.

> **Note**: The verification code consists of digits and uppercase/lowercase English letters, and its length can be specified by a parameter.

```Python
import random
import string

ALL_CHARS = string.digits + string.ascii_letters


def generate_code(code_len=4):
    """Generate a verification code of the specified length
    
    :param code_len: length of the verification code (default 4 characters)
    :return: a random verification code string consisting of uppercase/lowercase letters and digits
    """
    return ''.join(random.choices(ALL_CHARS, k=code_len))
```

You can use the following code to generate 10 sets of random verification codes to test the function above.

```Python
for _ in range(10):
    print(generate_code()) 
```

> **Note**: The `sample` and `choices` functions of the `random` module both perform random sampling. `sample` performs sampling without replacement, meaning selected characters will not be repeated; `choices` performs sampling with replacement, meaning characters may be selected multiple times. The first parameter of these two functions represents the population to sample from, and the parameter `k` represents the number of samples.

#### Case 2: Design a function to return the file extension.

> **Note**: A filename is usually a string. The file extension refers to the part after the last `.` in the filename, also known as the file suffix. It is a mechanism used by some operating systems to indicate the file type. For example, on Windows, the extension `exe` indicates an executable program, while `txt` indicates a plain text file. Note that on Linux and macOS systems, filenames can start with a `.`, indicating a hidden file. For filenames like `.gitignore`, the part after `.` is not an extension; such files have no extension, or their extension is `''`.

```Python
def get_suffix(filename, ignore_dot=True):
    """Get the file extension
    
    :param filename: filename
    :param ignore_dot: whether to ignore the dot before the extension
    :return: the file extension
    """
    # Search backwards for the position of '.'
    pos = filename.rfind('.')
    # Use slicing to extract the extension from the filename
    if pos <= 0:
        return ''
    return filename[pos + 1:] if ignore_dot else filename[pos:]
```

You can use the following code to test the function above.

```Python
print(get_suffix('readme.txt'))       # txt
print(get_suffix('readme.txt.md'))    # md
print(get_suffix('.readme'))          #
print(get_suffix('readme.'))          #
print(get_suffix('readme'))           #
```

There is an even more convenient way to implement the `get_suffix` function above: directly using the `splitext` function from the `os.path` module. This function splits the filename into a tuple of (path-with-filename, extension), where the second element is the file extension (including the `.`). If you want to remove the `.` from the extension, you can perform a string slice operation, as shown below.

```Python
from os.path import splitext


def get_suffix(filename, ignore_dot=True):
    return splitext(filename)[1][1:]
```

> **Think**: If you wanted to add a parameter to control whether the file extension includes the `.`, how would you do it?

#### Case 3: Write a function to determine whether a given positive integer is a prime number.

```Python
def is_prime(num: int) -> bool:
    """Determine whether a positive integer is a prime number

    :param num: positive integer
    :return: True if it is a prime, False otherwise
    """
    for i in range(2, int(num ** 0.5) + 1):
        if num % i == 0:
            return False
    return num != 1
```

#### Case 4: Write functions to calculate the greatest common divisor (GCD) and least common multiple (LCM) of two positive integers.

Code 1:

```Python
def gcd_and_lcm(x: int, y: int) -> int:
    """Calculate GCD and LCM"""
    a, b = x, y
    while b % a != 0:
        a, b = b % a, a
    return a, x * y // a
```

Code 2:

```Python
def gcd(x: int, y: int) -> int:
    """Calculate GCD"""
    while y % x != 0:
        x, y = y % x, x
    return x


def lcm(x: int, y: int) -> int:
    """Calculate LCM"""
    return x * y // gcd(x, y)
```

> **Think**: Compare Code 1 and Code 2 above and consider which approach is the better choice.

#### Case 5: Write functions to compute descriptive statistics for a set of sample data.

```Python
import math


def ptp(data):
    """Calculate the range (peak-to-peak)"""
    return max(data) - min(data)


def average(data):
    """Calculate the mean"""
    return sum(data) / len(data)


def variance(data):
    """Calculate the variance"""
    x_bar = average(data)
    temp = [(num - x_bar) ** 2 for num in data]
    return sum(temp) / (len(temp) - 1)


def standard_deviation(data):
    """Calculate the standard deviation"""
    return math.sqrt(variance(data))


def median(data):
    """Find the median"""
    temp, size = sorted(data), len(data)
    if size % 2 != 0:
        return temp[size // 2]
    else:
        return average(temp[size // 2 - 1:size // 2 + 1])
```

### Brief Summary

When writing code, especially when developing commercial projects, always be conscious of **encapsulating relatively independent and recurring functionality into functions**. This way, whether it's you or other team members, these features can be used simply by calling the functions.
