## Lesson 21: File I/O and Exception Handling

In actual development, we often encounter scenarios where data needs to be persisted. Persistence refers to transferring data from a storage medium that cannot retain data for a long time (usually memory) to a storage medium that can retain data for a long time (usually a hard disk). The most direct and simple way to achieve data persistence is to save data to **files** through the **file system**.

A computer's **file system** is a method for storing and organizing computer data, making it easy to access and retrieve data. The file system uses abstract logical concepts such as **files** and **tree directories** to replace the data block concepts of physical devices like hard drives, optical discs, and flash memory. When users use the file system to save data, they don't need to worry about which data block on the hard drive the data is actually saved to; they only need to remember the file's path and name. Before writing new data, users don't need to care about which data blocks on the hard drive are unused. The management (allocation and release) of hard drive storage space is handled automatically by the file system. Users only need to remember which file the data was written to.

### Opening and Closing Files

With the file system, we can easily read and write data through files; implementing file operations in Python is very simple. We can use Python's built-in `open` function to open a file. When using the `open` function, we can specify the **file name**, **operation mode**, **character encoding**, and other information through the function's parameters. Then we can proceed with reading and writing operations on the file. The operation mode here refers to what type of file to open (character file or binary file) and what kind of operation to perform (read, write, or append), as shown in the table below.

| Operation Mode | Specific Meaning |
| -------- | -------------------------------- |
| `'r'`    | Read (default) |
| `'w'`    | Write (will truncate the previous content first) |
| `'x'`    | Write, raises an exception if the file already exists |
| `'a'`    | Append, writes content to the end of the existing file |
| `'b'`    | Binary mode |
| `'t'`    | Text mode (default) |
| `'+'`    | Update (can both read and write) |

The following diagram shows how to set the operation mode of the `open` function according to the needs of the program.

<img src="https://github.com/jackfrued/mypic/raw/master/20210803201644.png" width="75%">

When using the `open` function, if the file being opened is a character file (text file), you can use the `encoding` parameter to specify the character encoding used for reading and writing the file. If you are unfamiliar with the concepts of character encoding and character sets, you can refer to the article [《字符集和字符编码》](https://www.cnblogs.com/skynet/archive/2011/05/03/2035105.html), which will not be elaborated on here.

After successfully opening a file using the `open` function, a file object is returned. Through this object, we can perform read and write operations on the file. If opening the file fails, the `open` function will raise an exception, which will be explained shortly. To close an opened file, you can use the file object's `close` method, which releases the file after finishing file operations.

### Reading and Writing Text Files

When opening a text file with the `open` function, you need to specify the file name and set the operation mode to `'r'`. If not specified, the default value is also `'r'`. If you need to specify the character encoding, you can pass the `encoding` parameter. If not specified, the default value is None, in which case the operating system's default encoding is used when reading the file. It is important to note that if the encoding used when saving the file is not consistent with the encoding specified by the `encoding` parameter, reading the file may fail due to the inability to decode characters.

The following example demonstrates how to read a plain text file (generally refers to a file composed only of raw character encoding, unlike rich text, plain text does not contain control elements for character styles and can be directly read by the simplest text editors).

```Python
file = open('致橡树.txt', 'r', encoding='utf-8')
print(file.read())
file.close()
```

> **Note**: [《致橡树》](http://www.china.org.cn/learning_english/2011-02/21/content_21967654.htm) is a love poem created by Shu Ting in March 1977, and it is also one of my favorite modern poems.

In addition to using the file object's `read` method to read the file, you can also use a `for-in` loop to read line by line, or use the `readlines` method to read the file into a list container line by line, as shown in the code below.

```Python
file = open('致橡树.txt', 'r', encoding='utf-8')
for line in file:
    print(line, end='')
file.close()

file = open('致橡树.txt', 'r', encoding='utf-8')
lines = file.readlines()
for line in lines:
    print(line, end='')
file.close()
```

To write content to a file, you can use `w` or `a` as the operation mode when opening the file. The former truncates the previous text content before writing new content, while the latter appends new content at the end of the original content.

```Python
file = open('致橡树.txt', 'a', encoding='utf-8')
file.write('\n标题：《致橡树》')
file.write('\n作者：舒婷')
file.write('\n时间：1977年3月')
file.close()
```

### Exception Handling Mechanism

Please note the code above. If the file specified by the `open` function does not exist or cannot be opened, an exception will be raised, causing the program to crash. To make the code robust and fault-tolerant, we can **use Python's exception mechanism to properly handle code that may encounter issues at runtime**. There are five keywords related to exceptions in Python: `try`, `except`, `else`, `finally`, and `raise`. Let's first look at the code below and then introduce the usage of these keywords.

```Python
file = None
try:
    file = open('致橡树.txt', 'r', encoding='utf-8')
    print(file.read())
except FileNotFoundError:
    print('无法打开指定的文件!')
except LookupError:
    print('指定了未知的编码!')
except UnicodeDecodeError:
    print('读取文件时解码错误!')
finally:
    if file:
        file.close()
```

In Python, we can place code that may encounter issues at runtime in a `try` block. After `try`, one or more `except` blocks can be used to catch exceptions and handle them accordingly. For example, in the code above, if the file is not found, it raises `FileNotFoundError`; specifying an unknown encoding raises `LookupError`; and if the file cannot be decoded using the specified encoding when reading, it raises `UnicodeDecodeError`. So we have three `except` blocks after `try` to handle these three different exception scenarios. After `except`, we can also add an `else` block, which executes if no exception occurs in the `try` block. Moreover, the code in `else` does not undergo further exception catching, meaning if an exception does occur, the program will terminate due to the exception and report the exception information. Finally, we use a `finally` block to close the opened file and release external resources obtained in the program. Since the code in the `finally` block executes regardless of whether the program is normal or an exception occurs (even if the `exit` function from the `sys` module is called to terminate the Python program, the code in the `finally` block will still execute because the essence of the `exit` function is to raise a `SystemExit` exception), we call the `finally` block the "always executed block," and it is most suitable for releasing external resources.

Python has a large number of built-in exception types. In addition to the exception types used in the code above and those encountered in previous lessons, there are many more exception types. Their inheritance structure is shown below.

```
BaseException
 +-- SystemExit
 +-- KeyboardInterrupt
 +-- GeneratorExit
 +-- Exception
      +-- StopIteration
      +-- StopAsyncIteration
      +-- ArithmeticError
      |    +-- FloatingPointError
      |    +-- OverflowError
      |    +-- ZeroDivisionError
      +-- AssertionError
      +-- AttributeError
      +-- BufferError
      +-- EOFError
      +-- ImportError
      |    +-- ModuleNotFoundError
      +-- LookupError
      |    +-- IndexError
      |    +-- KeyError
      +-- MemoryError
      +-- NameError
      |    +-- UnboundLocalError
      +-- OSError
      |    +-- BlockingIOError
      |    +-- ChildProcessError
      |    +-- ConnectionError
      |    |    +-- BrokenPipeError
      |    |    +-- ConnectionAbortedError
      |    |    +-- ConnectionRefusedError
      |    |    +-- ConnectionResetError
      |    +-- FileExistsError
      |    +-- FileNotFoundError
      |    +-- InterruptedError
      |    +-- IsADirectoryError
      |    +-- NotADirectoryError
      |    +-- PermissionError
      |    +-- ProcessLookupError
      |    +-- TimeoutError
      +-- ReferenceError
      +-- RuntimeError
      |    +-- NotImplementedError
      |    +-- RecursionError
      +-- SyntaxError
      |    +-- IndentationError
      |         +-- TabError
      +-- SystemError
      +-- TypeError
      +-- ValueError
      |    +-- UnicodeError
      |         +-- UnicodeDecodeError
      |         +-- UnicodeEncodeError
      |         +-- UnicodeTranslateError
      +-- Warning
           +-- DeprecationWarning
           +-- PendingDeprecationWarning
           +-- RuntimeWarning
           +-- SyntaxWarning
           +-- UserWarning
           +-- FutureWarning
           +-- ImportWarning
           +-- UnicodeWarning
           +-- BytesWarning
           +-- ResourceWarning
```

From the inheritance structure above, we can see that all exceptions in Python are subtypes of `BaseException`. It has four direct subclasses: `SystemExit`, `KeyboardInterrupt`, `GeneratorExit`, and `Exception`. Among them, `SystemExit` indicates that the interpreter requests to exit, `KeyboardInterrupt` is the user interrupting program execution (pressing `Ctrl+C`), and `GeneratorExit` indicates that the generator has encountered an exception and notifies to exit. It's okay if you don't understand these exceptions; just continue learning. It's worth mentioning the `Exception` class, which is the parent type of conventional exception types. Many exceptions directly or indirectly inherit from the `Exception` class. If the built-in exception types in Python cannot meet the needs of the application, we can define custom exception types, and custom exception types should also directly or indirectly inherit from the `Exception` class. Of course, you can also override or add methods as needed.

In Python, you can use the `raise` keyword to raise an exception (throw an exception object), and the caller can catch and handle the exception through the `try...except...` structure. For example, in a function, when the execution conditions of the function are not met, you can use throwing an exception to inform the caller of the problem. The caller can recover from the exception by catching and handling the exception. The code for defining an exception and throwing an exception is shown below.

```Python
class InputError(ValueError):
    """Custom exception type"""
    pass


def fac(num):
    """Calculate factorial"""
    if num < 0:
        raise InputError('只能计算非负整数的阶乘')
    if num in (0, 1):
        return 1
    return num * fac(num - 1)
```

Call the factorial function `fac` and use the `try...except...` structure to catch the input error exception and print the exception object (displaying the exception information). If the input is correct, calculate the factorial and end the program.

```Python
flag = True
while flag:
    num = int(input('n = '))
    try:
        print(f'{num}! = {fac(num)}')
        flag = False
    except InputError as err:
        print(err)
```

### Context Syntax

For the file object returned by the `open` function, you can also use the `with` context syntax to automatically execute the file object's `close` method after file operations are completed. This makes the code simpler and more elegant because there is no need to write a `finally` block to close the file and release resources. It is important to note that not all objects can be used with the `with` context syntax; only objects that conform to the **context manager protocol** (having `__enter__` and `__exit__` magic methods) can use this syntax. The `contextlib` module in the Python standard library also provides support for the `with` context syntax, which will be explained later.

The code rewritten using the `with` context syntax is as follows.

```Python
try:
    with open('致橡树.txt', 'r', encoding='utf-8') as file:
        print(file.read())
except FileNotFoundError:
    print('无法打开指定的文件!')
except LookupError:
    print('指定了未知的编码!')
except UnicodeDecodeError:
    print('读取文件时解码错误!')
```

### Reading and Writing Binary Files

Reading and writing binary files is similar to reading and writing text files, but it is important to note that when using the `open` function to open a file, if you want to read, the operation mode is `'rb'`, and if you want to write, the operation mode is `'wb'`. Another point is that when reading and writing text files, the return value of the `read` method and the parameter of the `write` method are `str` objects (strings), while when reading and writing binary files, the return value of the `read` method and the parameter of the `write` method are `bytes-like` objects (byte strings). The following code implements copying an image file named `guido.jpg` in the current path to a file named `吉多.jpg`.

```Python
try:
    with open('guido.jpg', 'rb') as file1:
        data = file1.read()
    with open('吉多.jpg', 'wb') as file2:
        file2.write(data)
except FileNotFoundError:
    print('指定的文件无法打开.')
except IOError:
    print('读写文件时出现错误.')
print('程序执行结束.')
```

If the image file to be copied is very large, reading the entire file content directly into memory at once may cause significant memory overhead. To reduce memory usage, you can pass a `size` parameter to the `read` method to specify the number of bytes to read each time, and complete the above operation through a loop of reading and writing, as shown in the code below.

```Python
try:
    with open('guido.jpg', 'rb') as file1, open('吉多.jpg', 'wb') as file2:
        data = file1.read(512)
        while data:
            file2.write(data)
            data = file1.read()
except FileNotFoundError:
    print('指定的文件无法打开.')
except IOError:
    print('读写文件时出现错误.')
print('程序执行结束.')
```

### Brief Summary

Through file read and write operations, we can achieve data persistence. In Python, we can obtain a file object through the `open` function, and perform file read and write operations through the `read` and `write` methods of the file object. Programs may encounter unexpected exceptional situations at runtime, and Python's exception mechanism can be used to handle these situations. Python's exception mechanism mainly includes five core keywords: `try`, `except`, `else`, `finally`, and `raise`. The `except` statement after `try` is not mandatory, nor is the `finally` statement, but at least one of the two must be present. There can be one or more `except` statements, and multiple `except` statements will match specified exceptions in order of writing. If an exception has already been handled, subsequent `except` statements will not be entered. `except` statements can also specify multiple exception types simultaneously through a tuple for catching. If no exception type is specified after the `except` statement, all exceptions are caught by default. After catching an exception, you can use `raise` to re-raise it, but it is not recommended to catch and raise the same exception. It is not recommended to catch all exceptions without understanding the logic, as this may hide serious problems in the program. Finally, it is emphasized that **the exception mechanism should not be used to handle normal business logic or control program flow**. Simply put, do not abuse the exception mechanism; this is a common mistake made by beginners.
