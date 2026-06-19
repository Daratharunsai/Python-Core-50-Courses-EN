## Lesson 08: Lists - Common Data Structures

Before we start today's lesson, let's give you a programming task: roll a die `6000` times and count how many times each face appears. This task should be very simple for you. We can use uniformly distributed random numbers from `1` to `6` to simulate rolling the die, and then use `6` variables to record the occurrences of each face. I believe everyone can write the following code.

```Python
import random

f1 = 0
f2 = 0
f3 = 0
f4 = 0
f5 = 0
f6 = 0
for _ in range(6000):
    face = random.randint(1, 6)
    if face == 1:
        f1 += 1
    elif face == 2:
        f2 += 1
    elif face == 3:
        f3 += 1
    elif face == 4:
        f4 += 1
    elif face == 5:
        f5 += 1
    else:
        f6 += 1
print(f'Face 1 appeared {f1} times')
print(f'Face 2 appeared {f2} times')
print(f'Face 3 appeared {f3} times')
print(f'Face 4 appeared {f4} times')
print(f'Face 5 appeared {f5} times')
print(f'Face 6 appeared {f6} times')
```

Looking at the code above, I'm sure you must find it very "bulky" and "ugly." Worse still, if we wanted to count the occurrences for rolling two or more dice, we would need to define even more variables and write more branch structures. At this point, I'm sure you're wondering: is there a way to use a single variable to store multiple pieces of data, and a unified way to operate on multiple pieces of data? The answer is yes. In Python, we can use container-type variables to store and manipulate multiple pieces of data. Let's first introduce a new data type: the list.

### Defining and Using Lists

In Python, a **list is a data sequence composed of a series of elements arranged in a specific order**. This means that defining a list-type variable can **store multiple pieces of data** and **allows duplicate data**. Like the string type we covered in the previous lesson, a list is also a structured, non-scalar type. To operate on a list-type variable, we can use operators as well as its methods.

In Python, you can define a list using the `[]` literal syntax, with multiple elements separated by commas, as shown below.

```Python
items1 = [35, 12, 99, 68, 55, 87]
items2 = ['Python', 'Java', 'Go', 'Kotlin']
```

Additionally, you can convert other sequences into lists using Python's built-in `list` function. Strictly speaking, `list` is not an ordinary function; it is a constructor that creates a list object (we will discuss the concepts of objects and constructors later).

```Python
items1 = list(range(1, 10))
print(items1)    # [1, 2, 3, 4, 5, 6, 7, 8, 9]
items2 = list('hello')
print(items2)    # ['h', 'e', 'l', 'l', 'o']
```

It should be noted that lists are a mutable data type, meaning that lists can add, delete, and update elements. This is a stark contrast to the string type we discussed in the previous lesson. Strings are an immutable data type, meaning that operations such as concatenation, repetition, case conversion, and trimming spaces on a string produce a new string, while the original string remains unchanged.

#### List Operators

Like the string type, lists also support concatenation, repetition, membership testing, indexing and slicing, and comparison operations. We will not go into detail here; please refer to the code below.

```Python
items1 = [35, 12, 99, 68, 55, 87]
items2 = [45, 8, 29]

# List concatenation
items3 = items1 + items2
print(items3)    # [35, 12, 99, 68, 55, 87, 45, 8, 29]

# List repetition
items4 = ['hello'] * 3
print(items4)    # ['hello', 'hello', 'hello']

# List membership testing
print(100 in items3)        # False
print('hello' in items4)    # True

# Getting the length of a list (number of elements)
size = len(items3)
print(size)                 # 9

# List indexing
print(items3[0], items3[-size])        # 35 35
items3[-1] = 100
print(items3[size - 1], items3[-1])    # 100 100

# List slicing
print(items3[:5])          # [35, 12, 99, 68, 55]
print(items3[4:])          # [55, 87, 45, 8, 100]
print(items3[-5:-7:-1])    # [55, 68]
print(items3[::-2])        # [100, 45, 55, 99, 35]

# List comparison operations
items5 = [1, 2, 3, 4]
items6 = list(range(1, 5))
# Comparing two lists for equality compares elements at corresponding index positions
print(items5 == items6)    # True
items7 = [3, 2, 1]
# Comparing two lists for order compares elements at corresponding index positions
print(items5 <= items7)    # True
```

It is worth mentioning that since lists are mutable, indexing can be used to both retrieve and update elements. When indexing a list, you must also be careful about index out-of-bounds issues. For a list with `N` elements, the forward index range is `0` to `N-1`, and the backward index range is `-1` to `-N`. If the index exceeds this range, an `IndexError` exception will be raised, with the error message: `list index out of range`.

#### Traversing List Elements

If you want to retrieve elements from a list one by one, you can use a `for` loop. There are two approaches.

Method 1:

```Python
items = ['Python', 'Java', 'Go', 'Kotlin']

for index in range(len(items)):
    print(items[index])
```

Method 2:

```Python
items = ['Python', 'Java', 'Go', 'Kotlin']

for item in items:
    print(item)
```

Now that we've covered lists, we can refactor the "roll the die and count occurrences" code from earlier using lists.

```Python
import random

counters = [0] * 6
for _ in range(6000):
    face = random.randint(1, 6)
    counters[face - 1] += 1
for face in range(1, 7):
    print(f'Face {face} appeared {counters[face - 1]} times')
```

In the code above, we use the six elements of the `counters` list to represent the occurrence counts for faces 1 through 6 respectively. Initially, all six elements are `0`. Then, we use random numbers to simulate rolling the die. If a 1 is rolled, `counters[0]` is incremented by `1`; if a 2 is rolled, `counters[1]` is incremented by `1`; and so on. Can you feel that this code is much simpler and more elegant than the previous version?

### List Methods

Like strings, list types have many methods. Below we explain the more important ones.

#### Adding and Removing Elements

```Python
items = ['Python', 'Java', 'Go', 'Kotlin']

# Use the append method to add an element to the end of the list
items.append('Swift')
print(items)    # ['Python', 'Java', 'Go', 'Kotlin', 'Swift']
# Use the insert method to insert an element at a specific index
items.insert(2, 'SQL')
print(items)    # ['Python', 'Java', 'SQL', 'Go', 'Kotlin', 'Swift']

# Remove a specified element
items.remove('Java')
print(items)    # ['Python', 'SQL', 'Go', 'Kotlin', 'Swift']
# Remove the element at a specified index
items.pop(0)
items.pop(len(items) - 1)
print(items)    # ['SQL', 'Go', 'Kotlin']

# Clear all elements in the list
items.clear()
print(items)    # []
```

It is important to note that when using the `remove` method, if the element to be removed is not in the list, a `ValueError` exception will be raised, with the error message: `list.remove(x): x not in list`. When using the `pop` method, if the index is out of range, an `IndexError` exception will be raised, with the error message: `pop index out of range`.

There is also another way to remove elements from a list: using Python's `del` keyword followed by the element to be deleted. This approach is essentially the same as using the `pop` method with a specified index, but the latter returns the deleted element, while the former has slightly better performance (`del` corresponds to the bytecode instruction `DELETE_SUBSCR`, while `pop` corresponds to `CALL_METHOD` and `POP_TOP` — if you don't understand this, just skip it and don't worry!!!).

```Python
items = ['Python', 'Java', 'Go', 'Kotlin']
del items[1]
print(items)    # ['Python', 'Go', 'Kotlin']
```

#### Element Position and Count

The `index` method of list types can find the index position of an element in the list. Since lists allow duplicate elements, the list type also provides the `count` method to count how many times an element appears in the list. See the code below.

```Python
items = ['Python', 'Java', 'Java', 'Go', 'Kotlin', 'Python']

# Find the index position of an element
print(items.index('Python'))       # 0
print(items.index('Python', 2))    # 5
# Note: although 'Java' exists in the list, there is no 'Java' starting from index 3
print(items.index('Java', 3))      # ValueError: 'Java' is not in list
```

Now let's look at the following code.

```Python
items = ['Python', 'Java', 'Java', 'Go', 'Kotlin', 'Python']

# Count occurrences of an element
print(items.count('Python'))    # 2
print(items.count('Go'))        # 1
print(items.count('Swfit'))     # 0
```

#### Element Sorting and Reversal

The `sort` operation on a list can sort the elements, and the `reverse` operation can reverse the elements, as shown below.

```Python
items = ['Python', 'Java', 'Go', 'Kotlin', 'Python']

# Sorting
items.sort()
print(items)    # ['Go', 'Java', 'Kotlin', 'Python', 'Python']
# Reversal
items.reverse()
print(items)    # ['Python', 'Python', 'Kotlin', 'Java', 'Go']
```

### List Comprehensions

In Python, lists can also be created using a special literal syntax called a comprehension (or list comprehension). We'll show two pieces of code so you can compare which approach is simpler and more elegant.

Using a `for` loop to add elements to an empty list.

```Python
# Create a list consisting of numbers from 1 to 9
items1 = []
for x in range(1, 10):
    items1.append(x)
print(items1)

# Create a list consisting of characters from 'hello world' excluding spaces and vowels
items2 = []
for x in 'hello world':
    if x not in ' aeiou':
        items2.append(x)
print(items2)

# Create a list consisting of the Cartesian product of characters from two strings
items3 = []
for x in 'ABC':
    for y in '12':
        items3.append(x + y)
print(items3)
```

Creating a list using a comprehension.

```Python
# Create a list consisting of numbers from 1 to 9
items1 = [x for x in range(1, 10)]
print(items1)    # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Create a list consisting of characters from 'hello world' excluding spaces and vowels
items2 = [x for x in 'hello world' if x not in ' aeiou']
print(items2)    # ['h', 'l', 'l', 'w', 'r', 'l', 'd']

# Create a list consisting of the Cartesian product of characters from two strings
items3 = [x + y for x in 'ABC' for y in '12']
print(items3)    # ['A1', 'A2', 'B1', 'B2', 'C1', 'C2']
```

The approach below is not only simpler and more elegant, but also has better performance than the above method using a `for` loop and the `append` method to add elements to an empty list. Let me briefly explain why comprehensions have better performance: the Python interpreter has a dedicated bytecode instruction for comprehensions (the `LIST_APPEND` instruction); whereas a `for` loop adds elements to a list through method calls (`LOAD_METHOD` and `CALL_METHOD` instructions), and method calls themselves are relatively time-consuming operations. If you don't understand this, it's fine — just remember the conclusion: "**It is strongly recommended to use comprehension syntax to create lists**."

### Nested Lists

Python does not restrict the elements of a list to be of the same data type; elements in a list can be of any data type, including lists themselves. When elements of a list are themselves lists, we call it a nested list. Nested lists can be used to represent tables or mathematical matrices. For example, if we want to store the scores of 5 students in 3 courses, we can define a list of 5 elements to hold the information of 5 students, where each list element is itself a list of 3 elements representing the scores of the 3 courses. However, be aware that the following code has a problem.

```Python
scores = [[0] * 3] * 5
print(scores)    # [[0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]
```

It looks like we've created a `5 * 3` nested list, but when we actually enter the first student's first course score, you'll see the problem. Let's look at the output of the code below.

```Python
# Nested lists require multiple indexing operations to access elements
scores[0][0] = 95
print(scores)
# [[95, 0, 0], [95, 0, 0], [95, 0, 0], [95, 0, 0], [95, 0, 0]]
```

We won't go into too much detail about why this problem occurs. If you want to investigate this issue in depth, you can use the [Python Tutor](<http://www.pythontutor.com/visualize.html>) website's visual code execution feature to see what happens in computer memory when creating a list. The image below was generated on that website. We suggest you don't dwell on this issue; for now, just remember that you cannot use `[[0] * 3] * 5]` to create nested lists. So what is the correct way to create nested lists? The following code will give you the answer.

```Python
scores = [[0] * 3 for _ in range(5)]
scores[0][0] = 95
print(scores)
# [[95, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]
```

### Brief Summary

Under the hood, Python lists are dynamically expandable arrays, and list elements are stored contiguously in memory, which enables random access (accessing the corresponding element through a valid index with an operation time independent of the number of list elements). We won't delve into these low-level storage details or the asymptotic time complexity of each list method (the relationship between the time a method takes to execute and the number of list elements) for now. We'll cover them when needed. For the time being, you just need to know that **lists are containers** that can **store various types of data**, and **elements can be accessed through indexing**.
