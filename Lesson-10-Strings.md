## Lesson 10: Strings - Common Data Structures

World War II catalyzed the birth of modern electronic computers. The world's first general-purpose electronic computer, called ENIAC (Electronic Numerical Integrator and Computer), was built at the University of Pennsylvania in the United States. It occupied 167 square meters, weighed 27 tons, and could perform approximately 5,000 floating-point operations per second, as shown in the image below. After its creation, ENIAC was used to calculate missile trajectories, and numerical computation remains one of the most important functions of modern electronic computers.

<img src="https://github.com/jackfrued/mypic/raw/master/20210727163610.jpg" width="65%">

Over time, although numerical computation remains a crucial part of daily computer work, today's computers also need to process vast amounts of text-based information. If we want to use Python programs to manipulate this text information, we must first understand the string data type and the related concepts.

### String Definition

A **string** is a **finite sequence of zero or more characters**, generally denoted as:

$$
s = a_1a_2 \cdots a_n \,\,\,\,\, (0 \le n \le \infty)
$$

In Python programs, if we surround a single or multiple characters with single or double quotes, we can represent a string. Characters in a string can include special symbols, English letters, Chinese characters, Japanese hiragana or katakana, Greek letters, [Emoji characters](<http://www.ruanyifeng.com/blog/2017/04/emoji.html>), etc.

```Python
s1 = 'hello, world!'
s2 = "Hello, world!"
print(s1, s2)
# Strings starting with three double quotes or single quotes can span multiple lines
s3 = '''
hello, 
world!
'''
print(s3, end='')
```

> **Tip**: The `end=''` in the `print` function means no newline after output, i.e., replacing the default terminator `\n` (newline) with `''` (empty character).

### Escape Characters and Raw Strings

You can use `\` (backslash) in a string to represent an escape, meaning the character after `\` no longer has its original meaning. For example, `\n` does not represent a backslash and the character `n`, but a newline; `\t` does not represent a backslash and the character `t`, but a tab. Therefore, if a string itself contains special characters like `'`, `"`, or `\`, they must be escaped using `\`. For example, to output a string containing a single quote or backslash, you would use the following approach.

```Python
s1 = '\'hello, world!\''
print(s1)
s2 = '\\hello, world!\\'
print(s2)
```

Strings in Python can be prefixed with `r` or `R`, which makes them raw strings. This means every character in the string has its literal meaning, with no escape characters. For example, in the string `'hello\n'`, `\n` represents a newline; but in `r'hello\n'`, `\n` no longer represents a newline — it's just a backslash followed by the character `n`. You can run the following code to see what it outputs.

```Python
# In string s1, \t is a tab character, \n is a newline character
s1 = '\time up \now'
print(s1)
# In string s2, there are no escape characters; every character has its original meaning
s2 = r'\time up \now'
print(s2)
```

Python also allows a backslash followed by an octal or hexadecimal number to represent a character. For example, `\141` and `\x61` both represent the lowercase letter `a`; the former is octal notation, the latter is hexadecimal notation. Another way to represent a character is to follow `\u` with a Unicode character code, for example, `\u9a86\u660a` represents the Chinese name "Luo Hao". Run the following code to see what it outputs.

```Python
s1 = '\141\142\143\x61\x62\x63'
s2 = '\u9a86\u660a'
print(s1, s2)
```

### String Operations

Python provides very rich operators for the string type. We can use the `+` operator to concatenate strings, the `*` operator to repeat a string's content, `in` and `not in` to check whether one string contains another, and `[]` and `[:]` operators to extract a character or a range of characters from a string.

#### Concatenation and Repetition

The following example demonstrates using the `+` and `*` operators for string concatenation and repetition.

```Python
s1 = 'hello' + ' ' + 'world'
print(s1)    # hello world
s2 = '!' * 3
print(s2)    # !!!
s1 += s2     # s1 = s1 + s2
print(s1)    # hello world!!!
s1 *= 2      # s1 = s1 * 2
print(s1)    # hello world!!!hello world!!!
```

Using `*` for string repetition is a very interesting operator. In many programming languages, to represent a string of ten `a` characters, you would have to write `"aaaaaaaaaa"`. But in Python, you can write `'a' * 10`. You might think `"aaaaaaaaaa"` is not that inconvenient, but what if the character `a` needs to be repeated 100 or 1000 times?

#### Comparison Operations

For two string-type variables, you can directly use comparison operators to compare their equality or order. It should be noted that since strings are stored in binary form in computer memory, comparing strings compares the encoding values of each corresponding character. For example, the encoding of `A` is `65`, and the encoding of `a` is `97`, so `'A' < 'a'` is essentially `65 < 97`, which is obviously `True`. For `'boy' < 'bad'`, since the first characters are both `'b'`, the comparison proceeds to the second character; obviously `'o' < 'a'` is `False`, so `'boy' < 'bad'` is also `False`. If you don't know the encoding of two characters, you can use the `ord` function to obtain it. For example, `ord('A')` is `65`, and `ord('Hao')` is `26122`. The following code demonstrates string comparison operations.

```Python
s1 = 'a whole new world'
s2 = 'hello world'
print(s1 == s2, s1 < s2)      # False True
print(s2 == 'hello world')    # True
print(s2 == 'Hello world')    # False
print(s2 != 'Hello world')    # True
s3 = 'Luo Hao'
print(ord('Luo'), ord('Hao'))               # 39558 26122
s4 = 'Wang Dazhui'
print(ord('Wang'), ord('Da'), ord('Zhui'))    # 29579 22823 38180
print(s3 > s4, s3 <= s4)      # True False
```

It is important to emphasize that string comparison operators compare the content of strings. Python also has the `is` operator (identity operator). If you use `is` to compare two strings, it compares whether the two variables correspond to the same string object in memory (skip this if you don't understand). Simply put, it checks whether the two variables refer to the same string in memory. The following code makes the role of the `is` operator clearer.

```Python
s1 = 'hello world'
s2 = 'hello world'
s3 = s2
# Compare string content
print(s1 == s2, s2 == s3)    # True True
# Compare string memory addresses
print(s1 is s2, s2 is s3)    # False True
```

#### Membership Operations

In Python, you can use `in` and `not in` to check whether a string contains another character or string. The `in` and `not in` operations are commonly called membership operations and produce boolean values `True` or `False`, as shown below.

```Python
s1 = 'hello, world'
print('wo' in s1)    # True
s2 = 'goodbye'
print(s2 in s1)      # False
```

#### Getting String Length

There is no direct operator for getting the length of a string; instead, we use the built-in function `len`, which we mentioned in the previous lesson, as shown below.

```Python
s = 'hello, world'
print(len(s))                   # 12
print(len('goodbye, world'))    # 14
```

#### Indexing and Slicing

If you want to extract a specific character from a string, you can use indexing on the string. The operator is `[n]`, where `n` is an integer. Assuming the string length is `N`, `n` can be an integer from `0` to `N-1`, where `0` is the index of the first character and `N-1` is the index of the last character. This is called forward indexing. In Python, string indices can also range from `-1` to `-N`, where `-1` is the index of the last character and `-N` is the index of the first character. This is called backward indexing. Note that because **strings are immutable**, **you cannot modify characters in a string through indexing**.

```Python
s = 'abc123456'
N = len(s)

# Get the first character
print(s[0], s[-N])    # a a

# Get the last character
print(s[N-1], s[-1])  # 6 6

# Get the character at index 2 or -7
print(s[2], s[-7])    # c c

# Get the character at index 5 and -4
print(s[5], s[-4])    # 3 3
```

It is important to note that when performing indexing, if the index is out of bounds (forward index not in the range `0` to `N-1`, backward index not in the range `-1` to `-N`), an `IndexError` exception will be raised, with the error message: `string index out of range`.

If you want to extract multiple characters from a string, you can use slicing. The operator is `[i:j:k]`, where `i` is the start index (the character at this index is included), `j` is the end index (the character at this index is not included), and `k` is the step size, which defaults to `1`, meaning consecutive characters taken from front to back. The `:k` part can be omitted. Assuming the string length is `N`, when `k > 0`, it represents forward slicing (taking characters from front to back). If `i` and `j` are not given, the default value for `i` is `0` and for `j` is `N`. When `k < 0`, it represents backward slicing (taking characters from back to front). If `i` and `j` are not given, the default value for `i` is `-1` and for `j` is `-N - 1`. If you don't understand, just look at the examples below. Just remember that the index of the first character is `0` or `-N`, and the index of the last character is `N-1` or `-1`.

```Python
s = 'abc123456'

# Forward slice with i=2, j=5, k=1
print(s[2:5])       # c12

# Forward slice with i=-7, j=-4, k=1
print(s[-7:-4])     # c12

# Forward slice with i=2, j=9, k=1
print(s[2:])        # c123456

# Forward slice with i=-7, j=9, k=1
print(s[-7:])       # c123456

# Forward slice with i=2, j=9, k=2
print(s[2::2])      # c246

# Forward slice with i=-7, j=9, k=2
print(s[-7::2])     # c246

# Forward slice with i=0, j=9, k=2
print(s[::2])       # ac246

# Forward slice with i=1, j=-1, k=2
print(s[1:-1:2])    # b135

# Backward slice with i=7, j=1, k=-1
print(s[7:1:-1])    # 54321c

# Backward slice with i=-2, j=-8, k=-1
print(s[-2:-8:-1])  # 54321c

# Backward slice with i=7, j=-10, k=-1
print(s[7::-1])     # 54321cba

# Backward slice with i=-1, j=1, k=-1
print(s[:1:-1])     # 654321c

# Forward slice with i=0, j=9, k=1
print(s[:])         # abc123456

# Forward slice with i=0, j=9, k=2
print(s[::2])       # ac246

# Backward slice with i=-1, j=-10, k=-1
print(s[::-1])      # 654321cba

# Backward slice with i=-1, j=-10, k=-2
print(s[::-2])      # 642ca
```

#### Iterating Over Each Character

If you want to extract each character from a string, you can use a `for` loop to traverse the string. There are two approaches.

Method 1:

```Python
s1 = 'hello'
for index in range(len(s1)):
    print(s1[index])
```

Method 2:

```Python
s1 = 'hello'
for ch in s1:
    print(ch)
```

### String Methods

In Python, we can use the built-in methods of the string type to operate on and process strings. For a string-type variable, we call its methods using `variable_name.method_name()`. A method is essentially a function bound to a variable of a specific type. We will elaborate on this concept later when we discuss object-oriented programming.

#### Case-Related Operations

The following code demonstrates methods related to changing the case of strings.

```Python
s1 = 'hello, world!'

# Use the capitalize method to get a string with the first letter capitalized
print(s1.capitalize())   # Hello, world!
# Use the title method to get a string with the first letter of each word capitalized
print(s1.title())        # Hello, World!
# Use the upper method to get a string in all uppercase
print(s1.upper())        # HELLO, WORLD!

s2 = 'GOODBYE'
# Use the lower method to get a string in all lowercase
print(s2.lower())        # goodbye
```

#### Search Operations

If you want to search for a substring within a string from front to back, you can use the `find` or `index` methods.

```Python
s = 'hello, world!'

# The find method searches for a substring within a string
# If found, it returns the index of the first character of the substring
print(s.find('or'))        # 8
# If not found, it returns -1
print(s.find('shit'))      # -1
# The index method is similar to find
# If found, it returns the index of the first character of the substring
print(s.index('or'))       # 8
# If not found, it raises an exception
print(s.index('shit'))     # ValueError: substring not found
```

When using the `find` and `index` methods, you can also specify the search range through method parameters, so the search does not have to start from index `0`. There are also reverse search versions (searching from back to front) called `rfind` and `rindex`, as shown below.

```Python
s = 'hello good world!'

# Search for the character o from front to back (equivalent to the first occurrence)
print(s.find('o'))       # 4
# Search for the character o starting from index 5
print(s.find('o', 5))    # 7
# Search for the character o from back to front (equivalent to the last occurrence)
print(s.rfind('o'))      # 12
```

#### Character Property Checking

You can use `startswith` and `endswith` to check whether a string starts or ends with a specific substring. You can also use methods that start with `is` to check the properties of a string. These methods all return boolean values, as shown below.

```Python
s1 = 'hello, world!'

# The startswith method checks whether the string starts with a specified substring and returns a boolean
print(s1.startswith('He'))    # False
print(s1.startswith('hel'))   # True
# The endswith method checks whether the string ends with a specified substring and returns a boolean
print(s1.endswith('!'))       # True

s2 = 'abc123456'

# The isdigit method checks whether the string consists only of digits and returns a boolean
print(s2.isdigit())    # False
# The isalpha method checks whether the string consists only of letters and returns a boolean
print(s2.isalpha())    # False
# The isalnum method checks whether the string consists of digits and letters and returns a boolean
print(s2.isalnum())    # True
```

#### String Formatting

In Python, the string type provides the `center`, `ljust`, and `rjust` methods for centering, left-aligning, and right-aligning strings. If you want to pad zeros to the left of a string, you can also use the `zfill` method.

```Python
s = 'hello, world'

# The center method centers the string within a width of 20 and pads both sides with *
print(s.center(20, '*'))  # ****hello, world****
# The rjust method right-aligns the string within a width of 20 and pads the left with spaces
print(s.rjust(20))        #         hello, world
# The ljust method left-aligns the string within a width of 20 and pads the right with ~
print(s.ljust(20, '~'))   # hello, world~~~~~~~~
# Pad zeros to the left of the string
print('33'.zfill(5))      # 00033
print('-33'.zfill(5))     # -0033
```

We mentioned earlier that when using the `print` function to output strings, you can format the string as follows.

```Python
a = 321
b = 123
print('%d * %d = %d' % (a, b, a * b))
```

Of course, we can also use string methods to format strings, as shown below.

```Python
a = 321
b = 123
print('{0} * {1} = {2}'.format(a, b, a * b))
```

Starting from Python 3.6, there is an even more concise way to format strings: prefix the string with `f`. In an f-string, `{variable_name}` is a placeholder that gets replaced by the corresponding variable's value, as shown below.

```Python
a = 321
b = 123
print(f'{a} * {b} = {a * b}')
```

If you need further control over the format of variable values in the formatting syntax, refer to the table below for string formatting operations.

| Variable Value | Placeholder  | Formatted Result | Description |
| -------------- | ------------ | ---------------- | ----------- |
| `3.1415926`    | `{:.2f}`     | `'3.14'`         | Keep 2 decimal places |
| `3.1415926`    | `{:+.2f}`    | `'+3.14'`        | Keep 2 decimal places with sign |
| `-1`           | `{:+.2f}`    | `'-1.00'`        | Keep 2 decimal places with sign |
| `3.1415926`    | `{:.0f}`     | `'3'`            | No decimal places |
| `123`          | `{:0>10d}`   | `'0000000123'`   | Pad left with `0` to 10 digits |
| `123`          | `{:x<10d}`   | `'123xxxxxxx'`   | Pad right with `x` to 10 digits |
| `123`          | `{:>10d}`    | `'       123'`   | Pad left with spaces to 10 digits |
| `123`          | `{:<10d}`    | `'123       '`   | Pad right with spaces to 10 digits |
| `123456789`    | `{:,}`       | `'123,456,789'`  | Comma-separated format |
| `0.123`        | `{:.2%}`     | `'12.30%'`       | Percentage format |
| `123456789`    | `{:.2e}`     | `'1.23e+08'`     | Scientific notation format |

#### Trimming Operations

The `strip` method of strings can help us obtain a new string with leading and trailing spaces removed. This method is very practical and is often used to remove accidental leading or trailing spaces from user input. The `strip` method also has `lstrip` and `rstrip` versions; you can probably guess what these two methods do from their names.

```Python
s = '   jackfrued@126.com  \t\r\n'
# The strip method obtains the string with leading and trailing spaces removed
print(s.strip())    # jackfrued@126.com
```

#### Replacement Operations

If you want to replace specified content in a string with new content, you can use the `replace` method, as shown below. The first parameter of `replace` is the content to be replaced, the second parameter is the replacement content, and a third parameter can be used to specify the number of replacements.

```Python
s = 'hello, world'
print(s.replace('o', '@'))     # hell@, w@rld
print(s.replace('o', '@', 1))  # hell@, world
```

#### Splitting / Joining Operations

You can use the `split` method of a string to split it into multiple strings (placed in a list), and you can also use the `join` method to concatenate multiple strings from a list into one string, as shown below.

```Python
s = 'I love you'
words = s.split()
print(words)            # ['I', 'love', 'you']
print('#'.join(words))  # I#love#you
```

It should be noted that the `split` method uses spaces as delimiters by default. You can also specify other characters to split the string, and you can specify a maximum number of splits to control the splitting effect, as shown below.

```Python
s = 'I#love#you#so#much'
words = s.split('#')
print(words)  # ['I', 'love', 'you', 'so', 'much']
words = s.split('#', 3)
print(words)  # ['I', 'love', 'you', 'so#much']
```

#### Encoding / Decoding Operations

In addition to the `str` type, Python also has a byte string type (`bytes`) that represents binary data. A byte string is a **finite sequence of zero or more bytes**. Through the `encode` method of a string, we can encode the string into a byte string using a specific encoding. We can also use the `decode` method of a byte string to decode it back into a string, as shown below.

```Python
a = 'Luo Hao'
b = a.encode('utf-8')
c = a.encode('gbk')
print(b, c)  # b'\xe9\xaa\x86\xe6\x98\x8a' b'\xc2\xe6\xea\xbb'
print(b.decode('utf-8'))
print(c.decode('gbk'))
```

Note that if the encoding and decoding methods are inconsistent, it will cause garbled characters (inability to reproduce the original content) or raise a `UnicodeDecodeError` exception, causing the program to crash.

#### Other Methods

For the string type, there is another commonly used operation: pattern matching, which checks whether a string satisfies a specific pattern. For example, a website's validation of usernames and email addresses during user registration is a type of pattern matching. The tool for pattern matching is called regular expressions. Python provides support for regular expressions through the `re` module in the standard library. We will cover this topic in a future lesson.

### Brief Summary

Knowing how to represent and manipulate strings is very important for programmers because we need to process text information. In Python, strings can be manipulated using operators such as concatenation and slicing, as well as string type methods.
