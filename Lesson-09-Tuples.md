## Lesson 09: Tuples - Common Data Structures

In the previous lesson, we explained lists in Python, which are a container-type data structure. We can define list-type variables to store and manipulate multiple elements. Of course, Python has more container-type data structures than just lists. Next, we will introduce another important container-type data structure called a tuple.

### Defining and Using Tuples

In Python, a tuple is also a sequence of multiple elements arranged in a specific order. The difference between tuples and lists is that tuples are an immutable type, which means that once a tuple variable is defined, its elements cannot be added, removed, or modified. Tuples are usually defined using the `()` literal syntax, and this is the recommended way to create them. The operators supported by tuples are the same as those for lists. The following code demonstrates the definition and operations of tuples.

```Python
# Define a 3-element tuple
t1 = (30, 10, 55)
# Define a 4-element tuple
t2 = ('Luo Hao', 40, True, 'Chengdu, Sichuan')

# Check the type of the variable
print(type(t1), type(t2))    # <class 'tuple'> <class 'tuple'>
# Check the number of elements in the tuple
print(len(t1), len(t2))      # 3 4

# Access tuple elements through indexing
print(t1[0], t1[-3])         # 30 30
print(t2[3], t2[-1])         # Chengdu, Sichuan Chengdu, Sichuan

# Loop through the elements of the tuple
for member in t2:
    print(member)

# Membership testing
print(100 in t1)    # False
print(40 in t2)     # True

# Concatenation
t3 = t1 + t2
print(t3)           # (30, 10, 55, 'Luo Hao', 40, True, 'Chengdu, Sichuan')

# Slicing
print(t3[::3])      # (30, 'Luo Hao', 'Chengdu, Sichuan')

# Comparison operations
print(t1 == t3)    # False
print(t1 >= t3)    # False
print(t1 < (30, 11, 55))    # True
```

A tuple with two elements is called a 2-tuple; a tuple with five elements is called a 5-tuple. It is important to note that `()` represents an empty tuple, but if a tuple has only one element, a comma must be added after it. Otherwise, `()` is not the literal syntax for a tuple but rather parentheses for changing operator precedence. So `('hello', )` and `(100, )` are 1-tuples, while `('hello')` and `(100)` are just a string and an integer. We can verify this with the following code.

```Python
# Empty tuple
a = ()
print(type(a))    # <class 'tuple'>
# Not a tuple
b = ('hello')
print(type(b))    # <class 'str'>
c = (100)
print(type(c))    # <class 'int'>
# 1-tuple
d = ('hello', )
print(type(d))    # <class 'tuple'>
e = (100, )
print(type(e))    # <class 'tuple'>
```

### Application Scenarios for Tuples

Now that we've covered this, I'm sure you're eager to know what application scenarios tuples have. Let's provide a few examples.

#### Example 1: Packing and Unpacking.

When we assign multiple comma-separated values to a variable, the multiple values are packed into a tuple type. When we assign a tuple to multiple variables, the tuple is unpacked into multiple values and assigned to the corresponding variables, as shown in the code below.

```Python
# Packing
a = 1, 10, 100
print(type(a), a)    # <class 'tuple'> (1, 10, 100)
# Unpacking
i, j, k = a
print(i, j, k)       # 1 10 100
```

When unpacking, if the number of unpacked elements does not match the number of variables, a `ValueError` exception will be raised, with the error message: `too many values to unpack` or `not enough values to unpack`.

```Python
a = 1, 10, 100, 1000
# i, j, k = a             # ValueError: too many values to unpack (expected 3)
# i, j, k, l, m, n = a    # ValueError: not enough values to unpack (expected 6, got 4)
```

One way to handle having fewer variables than elements is to use the star expression, which we previously used when discussing variable-length function parameters. With the star expression, one variable can receive multiple values, as shown below. Note that a variable decorated with a star expression becomes a list containing zero or more elements. Also, in unpacking syntax, the star expression can only appear once.

```Python
a = 1, 10, 100, 1000
i, j, *k = a
print(i, j, k)          # 1 10 [100, 1000]
i, *j, k = a
print(i, j, k)          # 1 [10, 100] 1000
*i, j, k = a
print(i, j, k)          # [1, 10] 100 1000
*i, j = a
print(i, j)             # [1, 10, 100] 1000
i, *j = a
print(i, j)             # 1 [10, 100, 1000]
i, j, k, *l = a
print(i, j, k, l)       # 1 10 100 [1000]
i, j, k, l, *m = a
print(i, j, k, l, m)    # 1 10 100 1000 []
```

It should be noted that the unpacking syntax works for all sequences, meaning it works for lists and the range sequences returned by the `range` function that we discussed earlier. You can try running the following code to see what happens.

```Python
a, b, *c = range(1, 10)
print(a, b, c)
a, b, c = [1, 10, 100]
print(a, b, c)
a, *b, c = 'hello'
print(a, b, c)
```

#### Example 2: Swapping Two Variables.

Swapping the values of two variables is a classic example in programming languages. In many programming languages, swapping values requires a temporary variable. Without a temporary variable, one would need to use more obscure bitwise operations. In Python, swapping the values of two variables `a` and `b` only requires the following code.

```Python
a, b = b, a
```

Similarly, if you want to rotate the values of three variables `a`, `b`, and `c` — assigning `b` to `a`, `c` to `b`, and `a` to `c` — you can do the same.

```Python
a, b, c = b, c, a
```

It should be noted that the above does not use packing and unpacking syntax. Python has bytecode instructions such as `ROT_TWO` and `ROT_THREE` that can accomplish this operation very efficiently. However, if there are more than three variables to swap values in sequence, there is no direct bytecode instruction available, and the underlying principle is the packing and unpacking operation we discussed above.

### Comparison Between Tuples and Lists

There is another question worth exploring: since Python already has lists, why does it need tuples? This question might seem a bit difficult for beginners, but that's okay. Let's present some viewpoints, and you can learn and gradually understand them over time.

1. Tuples are immutable types, and **immutable types are more suitable for multi-threaded environments** because they reduce the synchronization overhead of concurrent variable access. We will discuss this in detail later when we cover multi-threading.

2. Tuples are immutable types, and **immutable types generally outperform their mutable counterparts in terms of creation time and memory footprint**. We can use the `getsizeof` function from the `sys` module to check how much memory is occupied by a list and a tuple containing the same elements. We can also use the `timeit` function from the `timeit` module to see how long it takes to create a list and a tuple containing the same elements, as shown below.

   ```Python
   import sys
   import timeit
   
   a = list(range(100000))
   b = tuple(range(100000))
   print(sys.getsizeof(a), sys.getsizeof(b))    # 900120 800056
   
   print(timeit.timeit('[1, 2, 3, 4, 5, 6, 7, 8, 9]'))
   print(timeit.timeit('(1, 2, 3, 4, 5, 6, 7, 8, 9)'))
   ```

3. Tuples and lists in Python can be converted to each other, as shown in the following code.

   ```Python
   # Convert a tuple to a list
   info = ('Luo Hao', 175, True, 'Chengdu, Sichuan')
   print(list(info))       # ['Luo Hao', 175, True, 'Chengdu, Sichuan']
   # Convert a list to a tuple
   fruits = ['apple', 'banana', 'orange']
   print(tuple(fruits))    # ('apple', 'banana', 'orange')
   ```

### Brief Summary

**Lists and tuples are both container-type data structures**, meaning a single variable can store multiple pieces of data. **Lists are mutable data types**, while **tuples are immutable data types**. Therefore, methods such as adding elements, deleting elements, clearing, and sorting are not applicable to tuples. However, both lists and tuples support **concatenation**, **membership testing**, **indexing and slicing**. The string type we will cover next also behaves similarly because strings are sequences of characters arranged in a specific order. In this respect, there is no difference between the three. We **recommend using list comprehensions to create lists** — they are very useful and a unique feature of Python.
