## Lesson 20: A First Look at the Python Standard Library

The most lovely thing about the Python language is that its standard library and third-party libraries are extremely rich. Many tasks in daily development can be directly solved through these standard libraries or third-party libraries. Below we first introduce some common modules in the Python standard library. In later lessons, we will gradually introduce the uses and usage of common Python third-party libraries.

### base64 - Base64 Encoding and Decoding Module

**Base64** is a method for representing binary data based on 64 printable characters. Since $log _{2}64=6$, Base64 uses 6 bits (binary digits, can represent 0 or 1) as a unit, each unit corresponds to a printable character. For 3 bytes (24 bits) of binary data, we can process it into 4 Base64 units, i.e., 3 bytes can be represented by 4 printable characters. Base64 encoding can be used as the transmission encoding for emails, and can also be used in other scenarios where binary data needs to be converted to text characters, which makes it possible to transmit binary content in text data formats such as XML, JSON, and YAML. The printable characters in Base64 include `A-Z`, `a-z`, `0-9`, which total 62 characters, and the other two printable symbols are usually `+` and `/`, with `=` used for padding at the end of Base64 encoding.

For details on Base64 encoding, you can refer to the article [《Base64笔记》](http://www.ruanyifeng.com/blog/2008/06/base64.html). The `base64` module in the Python standard library provides two functions, `b64encode` and `b64decode`, specifically for implementing Base64 encoding and decoding. The following demonstrates the execution of these two functions in the **Python interactive environment**.

```Python
>>> import base64
>>> 
>>> content = 'Man is distinguished, not only by his reason, but by this singular passion from other animals, which is a lust of the mind, that by a perseverance of delight in the continued and indefatigable generation of knowledge, exceeds the short vehemence of any carnal pleasure.'
>>> base64.b64encode(content.encode())
b'TWFuIGlzIGRpc3Rpbmd1aXNoZWQsIG5vdCBvbmx5IGJ5IGhpcyByZWFzb24sIGJ1dCBieSB0aGlzIHNpbmd1bGFyIHBhc3Npb24gZnJvbSBvdGhlciBhbmltYWxzLCB3aGljaCBpcyBhIGx1c3Qgb2YgdGhlIG1pbmQsIHRoYXQgYnkgYSBwZXJzZXZlcmFuY2Ugb2YgZGVsaWdodCBpbiB0aGUgY29udGludWVkIGFuZCBpbmRlZmF0aWdhYmxlIGdlbmVyYXRpb24gb2Yga25vd2xlZGdlLCBleGNlZWRzIHRoZSBzaG9ydCB2ZWhlbWVuY2Ugb2YgYW55IGNhcm5hbCBwbGVhc3VyZS4='
>>> content = b'TWFuIGlzIGRpc3Rpbmd1aXNoZWQsIG5vdCBvbmx5IGJ5IGhpcyByZWFzb24sIGJ1dCBieSB0aGlzIHNpbmd1bGFyIHBhc3Npb24gZnJvbSBvdGhlciBhbmltYWxzLCB3aGljaCBpcyBhIGx1c3Qgb2YgdGhlIG1pbmQsIHRoYXQgYnkgYSBwZXJzZXZlcmFuY2Ugb2YgZGVsaWdodCBpbiB0aGUgY29udGludWVkIGFuZCBpbmRlZmF0aWdhYmxlIGdlbmVyYXRpb24gb2Yga25vd2xlZGdlLCBleGNlZWRzIHRoZSBzaG9ydCB2ZWhlbWVuY2Ugb2YgYW55IGNhcm5hbCBwbGVhc3VyZS4='
>>> base64.b64decode(content).decode()
'Man is distinguished, not only by his reason, but by this singular passion from other animals, which is a lust of the mind, that by a perseverance of delight in the continued and indefatigable generation of knowledge, exceeds the short vehemence of any carnal pleasure.'
```

### collections - Container Data Types Module

The `collections` module provides many very useful data structures, mainly including:

- `namedtuple`: Named tuple, it is a class factory that accepts a type name and a list of attributes to create a class.
- `deque`: Double-ended queue, an alternative implementation of lists. The underlying implementation of lists in Python is based on arrays, while the underlying implementation of `deque` is a doubly linked list. Therefore, when you need to add and remove elements at the head and tail, `deque` will show better performance, with an asymptotic time complexity of $O(1)$.
- `Counter`: A subclass of `dict`, where keys are elements and values are counts of elements. Its `most_common()` method can help us get the most frequently occurring elements. The inheritance relationship between `Counter` and `dict` is debatable in my opinion; according to the CARP principle, the relationship between `Counter` and `dict` should be designed as an association relationship, which would be more reasonable.
- `OrderedDict`: A subclass of `dict` that records the insertion order of key-value pairs, appearing to have both dictionary behavior and linked list behavior.
- `defaultdict`: Similar to dictionary type, but can obtain the default value corresponding to a key through a default factory function. Compared to the `setdefault()` method in dictionaries, this approach is more efficient.

Below is an example of using `namedtuple` to create a poker card class in the **Python interactive environment**.

```Python
>>> from collections import namedtuple
>>>
>>> Card = namedtuple('Card', ('suite', 'face'))
>>> card1 = Card('红桃', 5)
>>> card2 = Card('草花', 9)
>>> card1
Card(suite='红桃', face=5)
>>> card2
Card(suite='草花', face=9)
>>> print(f'{card1.suite}{card1.face}')
红桃5
>>> print(f'{card2.suite}{card2.face}')
草花9
```

Below is an example of using the `Counter` class to count the three most frequently occurring elements in a list.

```Python
from collections import Counter

words = [
    'look', 'into', 'my', 'eyes', 'look', 'into', 'my', 'eyes',
    'the', 'eyes', 'the', 'eyes', 'the', 'eyes', 'not', 'around',
    'the', 'eyes', "don't", 'look', 'around', 'the', 'eyes',
    'look', 'into', 'my', 'eyes', "you're", 'under'
]
counter = Counter(words)
# Print the 3 most common elements and their counts from the words list
for elem, count in counter.most_common(3):
    print(elem, count)
```

### hashlib - Hash Function Module

Hash functions, also known as hash algorithms or digest functions, are methods for creating "digital fingerprints" (hash digests) for existing data. Hash functions compress data into a digest. For the same input, a hash function can generate the same digest (digital fingerprint). It should be noted that this process is irreversible (the input content cannot be calculated from the digest). A high-quality hash function can generate different digests for different inputs, and the probability of hash collisions (different inputs producing the same digest) is extremely low. [MD5](https://zh.wikipedia.org/wiki/MD5) and the [SHA family]([https://zh.wikipedia.org/wiki/SHA%E5%AE%B6%E6%97%8F](https://zh.wikipedia.org/wiki/SHA家族)) are examples of such good hash functions.

> **Note**: In 2011, RFC 6151 already prohibited the use of MD5 as a keyed-hash message authentication code. This issue is beyond the scope of our discussion.

The `hashlib` module in the Python standard library provides wrappers for hash functions. By using classes such as `md5`, `sha1`, and `sha256`, we can easily generate "digital fingerprints". As a simple example, when a user registers, we want to store the user's password in the database. Obviously, we cannot directly store the user's password in the database, as this could lead to the leakage of user privacy. Therefore, when storing user passwords in the database, we usually store the "fingerprint" of the password. When the user logs in, we calculate the "fingerprint" of the password through a hash function and then match it to determine whether the login is successful.

```Python
import hashlib

# Calculate the MD5 digest of the string "123456"
print(hashlib.md5('123456'.encode()).hexdigest())

# Calculate the MD5 digest of the file "Python-3.7.1.tar.xz"
hasher = hashlib.md5()
with open('Python-3.7.1.tar.xz', 'rb') as file:
    data = file.read(512)
    while data:
        hasher.update(data)
        data = file.read(512)
print(hasher.hexdigest())
```

> **Note**: Many websites provide hash digests next to download links. After completing the file download, we can calculate the hash digest of the file and check whether it matches the hash digest provided on the website (fingerprint comparison). If the calculated hash digest does not match the one provided on the website, it is likely that the download was incorrect or the file has been tampered with during transmission. In such cases, the file should not be used directly.

### heapq - Heap Sort Module

The `heapq` module implements the heap sort algorithm. If you wish to use heap sort, especially to solve the **TopK problem** (finding the K largest or smallest elements from a sequence), you can directly use this module. The code is as follows.

```Python
import heapq

list1 = [34, 25, 12, 99, 87, 63, 58, 78, 88, 92]
# Find the three largest elements in the list
print(heapq.nlargest(3, list1))
# Find the three smallest elements in the list
print(heapq.nsmallest(3, list1))

list2 = [
    {'name': 'IBM', 'shares': 100, 'price': 91.1},
    {'name': 'AAPL', 'shares': 50, 'price': 543.22},
    {'name': 'FB', 'shares': 200, 'price': 21.09},
    {'name': 'HPQ', 'shares': 35, 'price': 31.75},
    {'name': 'YHOO', 'shares': 45, 'price': 16.35},
    {'name': 'ACME', 'shares': 75, 'price': 115.65}
]
# Find the three stocks with the highest price
print(heapq.nlargest(3, list2, key=lambda x: x['price']))
# Find the three stocks with the highest number of shares held
print(heapq.nlargest(3, list2, key=lambda x: x['shares']))
```

### itertools - Iteration Tools Module

`itertools` can help us generate various iterators. You can take a look at the examples below.

```Python
import itertools

# Generate all permutations of ABCD
for value in itertools.permutations('ABCD'):
    print(value)

# Generate all 3-element combinations from ABCDE
for value in itertools.combinations('ABCDE', 3):
    print(value)

# Generate the Cartesian product of ABCD and 123
for value in itertools.product('ABCD', '123'):
    print(value)

# Generate an infinite cyclic sequence of ABC
it = itertools.cycle(('A', 'B', 'C'))
print(next(it))
print(next(it))
print(next(it))
print(next(it))
```

### random - Random Number and Random Sampling Module

We have used this module many times before. It generates random numbers, implements random shuffling and random sampling. Below is a list of commonly used functions.

- `getrandbits(k)`: Returns an integer with `k` random bits.
- `randrange(start, stop[, step])`: Returns a randomly selected element from `range(start, stop, step)`, but without actually building a `range` object.
- `randint(a, b)`: Returns a random integer `N` such that `a <= N <= b`, equivalent to `randrange(a, b+1)`.
- `choice(seq)`: Returns a random element from the non-empty sequence `seq`. If `seq` is empty, raises `IndexError`.
- `choices(population, weight=None, *, cum_weights=None, k=1)`: Returns a list of size `k` of elements chosen with replacement from `population`. If `population` is empty, raises `IndexError`.
- `shuffle(x[, random])`: Shuffles the sequence `x` in place.
- `sample(population, k)`: Returns a list of `k` unique elements chosen from the population sequence or set, used for random sampling without replacement.
- `random()`: Returns the next random floating point number in the range `[0.0, 1.0)`.
- `expovariate(lambd)`: Exponential distribution.
- `gammavariate(alpha, beta)`: Gamma distribution.
- `gauss(mu, sigma)` / `normalvariate(mu, sigma)`: Normal distribution.
- `paretovariate(alpha)`: Pareto distribution.
- `weibullvariate(alpha, beta)`: Weibull distribution.

### os.path - Path Operation Module

The `os.path` module encapsulates utility functions for operating on paths. If your program needs to concatenate, split, retrieve file paths, or check the existence and other attributes of files, this module will be very helpful. Below are some commonly used functions.

- `dirname(path)`: Returns the directory name of the path `path`.
- `exists(path)`: Returns `True` if `path` refers to an existing path or an open file descriptor.
- `getatime(path)` / `getmtime(path)` / `getctime(path)`: Returns the last access time / last modification time / creation time of `path`.
- `getsize(path)`: Returns the size of `path` in bytes. If the file does not exist or is inaccessible, raises `OSError`.
- `isfile(path)`: Returns `True` if `path` is a regular file.
- `isdir(path)`: Returns `True` if `path` is a directory.
- `join(path, *paths)`: Intelligently concatenates one or more path parts. The return value is the concatenation of `path` and all members of `*paths`, with a directory separator (`os.sep`) following each non-empty part except the last. This means the result will end in a separator if the last part is empty. If a component contains an absolute path, all previous components are thrown away and joining continues from the absolute path component.
- `splitext(path)`: Splits the path `path` into a pair `(root, ext)` such that `root + ext == path`, where `ext` is empty or begins with a period and contains at most one period.

### uuid - UUID Generation Module

The `uuid` module can help us generate universally unique identifiers (Universal Unique IDentifier). This module provides four functions for generating UUIDs, which are:

- `uuid1()`: Generated from MAC address, current timestamp, and random number, ensuring global uniqueness.
- `uuid3(namespace, name)`: Generated by computing the MD5 hash digest ("fingerprint") value of a namespace and name, ensuring uniqueness of different names within the same namespace and across different namespaces, but the same name within the same namespace will generate the same UUID.
- `uuid4()`: Generated from pseudo-random numbers, with a certain probability of repetition, which can be calculated.
- `uuid5()`: The algorithm is the same as `uuid3`, except the hash function uses SHA-1 instead of MD5.

Since `uuid4` has a probabilistic chance of repetition, it is best not to use it where truly globally unique identifiers are needed. In a distributed environment, `uuid1` is a good choice because it ensures global uniqueness of the generated ID. Below is an example of using the `uuid1` function in the **Python interactive environment** to generate globally unique identifiers.

```Python
>>> import uuid
>>> uuid.uuid1().hex
'622a8334baab11eaaa9c60f81da8d840'
>>> uuid.uuid1().hex
'62b066debaab11eaaa9c60f81da8d840'
>>> uuid.uuid1().hex
'642c0db0baab11eaaa9c60f81da8d840'
```

### Brief Summary

The Python standard library has a large number of modules. Many common tasks in daily development have encapsulated functions or classes available for use in the Python standard library. This is the most lovely aspect of the Python language.
