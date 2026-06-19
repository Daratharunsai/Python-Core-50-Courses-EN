## Lesson 11: Sets - Common Data Structures

After learning about lists and tuples, we will now learn another container-type data structure called a set. The term "set" should be familiar to you, as it is a concept from mathematics. Generally, a set is defined as "**a collection of definite, distinct objects within a certain range, considered as a whole**". The individual objects in a set are usually called **elements** of the set. A set should satisfy the following properties:

1. **Unordered**: In a set, each element has the same status, and elements are unordered.
2. **Uniqueness**: In a set, any two elements are distinct, meaning each element can appear only once in a set.
3. **Determinacy**: Given a set and any element, that element either belongs to the set or does not belong to the set; there is no ambiguity.

Sets in Python programs are completely consistent with mathematical sets. We need to emphasize the unordered and unique properties mentioned above. Unordered means that elements in a set are not arranged one after another like elements in a list, and they cannot be accessed randomly through indexing (random access refers to obtaining a random integer within a valid range and then using that integer to retrieve the corresponding element). Therefore, **sets in Python definitely do not support indexing operations**. Additionally, the uniqueness of sets dictates that **sets cannot contain duplicate elements**. This is also a key distinction between sets and lists. Put more simply, Python's set type will deduplicate its elements. Python's sets definitely support the `in` and `not in` membership operations, which allow us to determine whether an element belongs to the set — this corresponds to the determinacy property mentioned above. **Membership operations on sets have better performance than those on lists**, which is determined by the underlying storage characteristics of sets (hash storage). We won't discuss this now, but you can keep this conclusion in mind for now.

### Creating Sets

In Python, you can create a set using the `{}` literal syntax. `{}` must contain at least one element, because an empty `{}` is not an empty set but an empty dictionary (which we will cover in the next lesson). Of course, you can also use the built-in function `set` to create a set. Strictly speaking, `set` is not a function but a constructor that creates a set object. We will cover this concept soon; for now, just skip it if you don't understand. To create an empty set, use `set()`. You can also convert other sequences into sets, for example: `set('hello')` will give you a set containing 4 characters (the duplicate `l` is removed). In addition to these two methods, we can also use comprehension syntax to create sets, similar to how we used comprehensions to create lists. To find out how many elements are in a set, use the built-in function `len`. A `for` loop can be used to iterate over the elements of a set.

```Python
# Set literal syntax (duplicate elements will not appear in the set)
set1 = {1, 2, 3, 3, 3, 2}
print(set1)         # {1, 2, 3}
print(len(set1))    # 3

# Set constructor syntax (we will explain what a constructor is later)
set2 = set('hello')
print(set2)         # {'h', 'l', 'o', 'e'}

# Convert a list to a set (removes duplicate elements from the list)
set3 = set([1, 2, 3, 3, 2, 1])
print(set3)         # {1, 2, 3}

# Set comprehension syntax (replace [] from list comprehension with {})
set4 = {num for num in range(1, 20) if num % 3 == 0 or num % 5 == 0}
print(set4)         # {3, 5, 6, 9, 10, 12, 15, 18}

# Iterate over set elements
for elem in set4:
    print(elem)
```

It is important to note that elements in a set must be of `hashable` type. The term `hashable` refers to data types for which a hash code can be computed. You can think of a hash code as a unique ID value corresponding to a variable. Generally, immutable types are `hashable` (e.g., integers, floats, strings, tuples), while mutable types are not `hashable`. Since mutable types cannot have a unique ID value determined, they cannot be placed in a set. Sets themselves are also mutable, so a set cannot be an element of another set. Keep this in mind when using sets.

### Set Operations

Python provides very rich operators for set types, mainly including: membership operations, intersection, union, difference, and comparison operations (equality, subset, superset).

#### Membership Operations

You can use the `in` and `not in` membership operators to check whether an element is in a set, as shown below.

```Python
set1 = {11, 12, 13, 14, 15}
print(10 in set1)        # False 
print(15 in set1)        # True
set2 = {'Python', 'Java', 'Go', 'Swift'}
print('Ruby' in set2)    # False
print('Java' in set2)    # True
```

#### Intersection, Union, and Difference Operations

Sets in Python, like mathematical sets, support intersection, union, difference, and symmetric difference operations. These can be performed using operators or method calls, as shown below.

```Python
set1 = {1, 2, 3, 4, 5, 6, 7}
set2 = {2, 4, 6, 8, 10}

# Intersection
# Method 1: use the & operator
print(set1 & set2)                # {2, 4, 6}
# Method 2: use the intersection method
print(set1.intersection(set2))    # {2, 4, 6}

# Union
# Method 1: use the | operator
print(set1 | set2)         # {1, 2, 3, 4, 5, 6, 7, 8, 10}
# Method 2: use the union method
print(set1.union(set2))    # {1, 2, 3, 4, 5, 6, 7, 8, 10}

# Difference
# Method 1: use the - operator
print(set1 - set2)              # {1, 3, 5, 7}
# Method 2: use the difference method
print(set1.difference(set2))    # {1, 3, 5, 7}

# Symmetric difference
# Method 1: use the ^ operator
print(set1 ^ set2)                        # {1, 3, 5, 7, 8, 10}
# Method 2: use the symmetric_difference method
print(set1.symmetric_difference(set2))    # {1, 3, 5, 7, 8, 10}
# Method 3: symmetric difference is equivalent to the union minus the intersection
print((set1 | set2) - (set1 & set2))      # {1, 3, 5, 7, 8, 10}
```

From the code above, we can see that for finding the intersection of two sets, the `&` operator and the `intersection` method produce exactly the same result. Using the operator is more intuitive and the code is shorter. I believe you are familiar with the concepts of intersection, union, difference, and symmetric difference. If not, take a look at the diagram below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210819154520.png" width="90%">

Set intersection, union, and difference operations can also be combined with assignment operators to form compound assignment operations, as shown below.

```Python
set1 = {1, 3, 5, 7}
set2 = {2, 4, 6}
# Compute the union of set1 and set2 and assign it back to set1
# This can also be achieved with set1.update(set2)
set1 |= set2
print(set1)    # {1, 2, 3, 4, 5, 6, 7}
set3 = {3, 6, 9}
# Compute the intersection of set1 and set3 and assign it back to set1
# This can also be achieved with set1.intersection_update(set3)
set1 &= set3
print(set1)    # {3, 6}
```

#### Comparison Operations

Two sets can be checked for equality using `==` and `!=`. If the elements of both sets are exactly the same, the `==` comparison returns `True`; otherwise, it returns `False`. If every element of set `A` is also an element of set `B`, then set `A` is called a subset of set `B`. That is, for $ \forall{a} \in {A}$, we have $ {a} \in {B} $, so $ {A} \subseteq {B} $ — `A` is a subset of `B`, and conversely, `B` is a superset of `A`. If `A` is a subset of `B` and `A` is not equal to `B`, then `A` is a proper subset of `B`. Python provides operators for determining subsets and supersets for set types, which are the familiar `<` and `>` operators, as shown below.

```Python
set1 = {1, 3, 5}
set2 = {1, 2, 3, 4, 5}
set3 = set2
# The < operator represents a proper subset, and the <= operator represents a subset
print(set1 < set2, set1 <= set2)    # True True
print(set2 < set3, set2 <= set3)    # False True
# The issubset method can also be used for subset checking
print(set1.issubset(set2))      # True

# Conversely, you can use issuperset or the > operator for superset checking
print(set2.issuperset(set1))    # True
print(set2 > set1)              # True
```

### Set Methods

Sets in Python are mutable. We can add or remove elements from a set using its methods.

```Python
# Create an empty set
set1 = set()

# Add elements using the add method
set1.add(33)
set1.add(55)
set1.update({1, 10, 100, 1000})
print(set1)    # {33, 1, 100, 55, 1000, 10}

# Remove a specified element using the discard method
set1.discard(100)
set1.discard(99)
print(set1)    # {1, 10, 33, 55, 1000}

# Remove a specified element using the remove method; it's recommended to check membership first
# Otherwise, if the element is not in the set, a KeyError exception will be raised
if 10 in set1:
    set1.remove(10)
print(set1)    # {33, 1, 55, 1000}

# The pop method randomly removes an element from the set and returns it
print(set1.pop())

# The clear method empties the entire set
set1.clear()

print(set1)    # set()
```

To check whether two sets have any common elements, you can use the `isdisjoint` method. It returns `True` if they have no common elements, and `False` otherwise, as shown below.

```Python
set1 = {'Java', 'Python', 'Go', 'Kotlin'}
set2 = {'Kotlin', 'Swift', 'Java', 'Objective-C', 'Dart'}
set3 = {'HTML', 'CSS', 'JavaScript'}
print(set1.isdisjoint(set2))    # False
print(set1.isdisjoint(set3))    # True
```

### Immutable Sets

Python also has an immutable set type called `frozenset`. The difference between `set` and `frozenset` is similar to the difference between `list` and `tuple`. Since `frozenset` is immutable, it can have a hash code computed, so it can be used as an element of a `set`. Other than not being able to add or remove elements, `frozenset` is essentially the same as `set`. The following code briefly demonstrates the usage of `frozenset`.

```Python
set1 = frozenset({1, 3, 5, 7})
set2 = frozenset(range(1, 6))
print(set1 & set2)    # frozenset({1, 3, 5})
print(set1 | set2)    # frozenset({1, 2, 3, 4, 5, 7})
print(set1 - set2)    # frozenset({7})
print(set1 < set2)    # False
```

### Brief Summary

Sets in Python use **hash storage** under the hood. We won't go into detail about this now; we'll cover the underlying principles of sets later in the course when needed. For now, you just need to know that **a set is a container** whose elements must be of `hashable` type. Unlike lists, elements in a set are **unordered**, **cannot be accessed by index**, and **cannot be duplicated**.
