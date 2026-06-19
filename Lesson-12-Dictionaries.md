## Lesson 12: Dictionaries - Common Data Structures

So far, we have introduced three container-type data structures in Python, but these data structures are still not sufficient to solve all our problems. For example, if we want to store a person's information — including name, age, weight, work address, home address, personal phone number, emergency contact phone number, etc. — you'll find that the lists, tuples, and sets we've learned so far are not the most ideal choices.

```Python
person1 = ['Wang Dazhui', 55, 60, '62 Kehua North Road', '8 Zhongtongren Road', '13122334455', '13800998877']
person2 = ('Wang Dazhui', 55, 60, '62 Kehua North Road', '8 Zhongtongren Road', '13122334455', '13800998877')
person3 = {'Wang Dazhui', 55, 60, '62 Kehua North Road', '8 Zhongtongren Road', '13122334455', '13800998877'}
```

A set is definitely the least suitable choice because sets have deduplication — if a person's age and weight are the same, an item of information would be missing from the set; similarly, if the person's home address and work address are the same, another item would be missing. On the other hand, although lists and tuples can store all of a person's information, when you want to retrieve the person's phone number, you need to know whether it is the 6th or 7th element in the list or tuple. When you want to retrieve a person's home address, you also need to know which element it is. In short, for the scenarios described above, lists, tuples, and sets are not the most suitable choices. We need the dictionary type, which is best suited for assembling related information together and can help us solve the problem of modeling real-world things in programs.

When we say the word "dictionary," it must be familiar to you. When you were in elementary school, almost everyone had a copy of the *Xinhua Dictionary*, as shown in the image below.

![dictionary](https://github.com/jackfrued/mypic/raw/master/20210820204829.jpg)

Dictionaries in Python programs are very similar to real-life dictionaries. They organize data in the form of key-value pairs (a combination of a key and a value). We can find the corresponding value through a key and perform operations on it. Just like in the *Xinhua Dictionary*, each word (key) has its corresponding explanation (value). Each word and its explanation together form an entry in the dictionary, and a dictionary usually contains many such entries.

### Creating and Using Dictionaries

In Python, you can create a dictionary using the `{}` literal syntax, which is the same as sets from the previous lesson. However, the elements in a dictionary's `{}` are in the form of key-value pairs, with each element consisting of two values separated by `:`. The part before `:` is the key, and the part after `:` is the value, as shown below.

```Python
xinhua = {
    '麓': 'foot of a mountain',
    '路': 'road, path; way, means; district, region; kind, sort',
    '蕗': 'another name for licorice',
    '潞': 'Lu River, a river name, now the Zhuozhang River in Shanxi Province; Lu River, another name for the Nu River in Yunnan Province'
}
print(xinhua)
person = {
    'name': 'Wang Dazhui', 'age': 55, 'weight': 60, 'office': '62 Kehua North Road',
    'home': '8 Zhongtongren Road', 'tel': '13122334455', 'econtact': '13800998877'
}
print(person)
```

From the code above, you can see that using a dictionary to store a person's information is far superior to using lists or tuples, because we can use the key before `:` to represent the meaning of the entry, and the value after `:` is the corresponding data for that entry.

Of course, if you prefer, you can also use the built-in function `dict` or dictionary comprehension syntax to create dictionaries, as shown below.

```Python
# Each set of parameters in the dict function (constructor) corresponds to a key-value pair in the dictionary
person = dict(name='Wang Dazhui', age=55, weight=60, home='8 Zhongtongren Road')
print(person)    # {'name': 'Wang Dazhui', 'age': 55, 'weight': 60, 'home': '8 Zhongtongren Road'}

# You can use the built-in zip function to compress two sequences and create a dictionary
items1 = dict(zip('ABCDE', '12345'))
print(items1)    # {'A': '1', 'B': '2', 'C': '3', 'D': '4', 'E': '5'}
items2 = dict(zip('ABCDE', range(1, 10)))
print(items2)    # {'A': 1, 'B': 2, 'C': 3, 'D': 4, 'E': 5}

# Create a dictionary using dictionary comprehension syntax
items3 = {x: x ** 3 for x in range(1, 6)}
print(items3)     # {1: 1, 2: 8, 3: 27, 4: 64, 5: 125}
```

To find out how many key-value pairs are in a dictionary, you still use the `len` function. If you want to iterate over a dictionary, you can use a `for` loop. However, note that a `for` loop only iterates over the keys of the dictionary. That's fine — after we cover dictionary operations, we can retrieve the value corresponding to a key.

```Python
person = {'name': 'Wang Dazhui', 'age': 55, 'weight': 60, 'office': '62 Kehua North Road'}
print(len(person))    # 4
for key in person:
    print(key)
```

### Dictionary Operations

For dictionary types, membership operations and indexing operations are certainly the most important. The former allows you to determine whether a specified key is in the dictionary, and the latter allows you to retrieve the corresponding value through a key or add a new key-value pair to the dictionary. It is worth noting that dictionary indexing is different from list indexing. Elements in a list have their own sequential index numbers, so list indexing uses integers. Since a dictionary stores key-value pairs, dictionary indexing uses the key from the key-value pair. Through indexing operations, you can modify existing values or insert new key-value pairs into the dictionary. It is **especially important** to note that **keys in a dictionary must be of immutable types**, such as integers (`int`), floats (`float`), strings (`str`), and tuples (`tuple`). Obviously, lists (`list`) and sets (`set`) cannot be used as dictionary keys, and the dictionary type itself cannot be used as a key either (since dictionaries are mutable). However, dictionaries can be used as values. We will explain in detail why mutable types cannot be used as dictionary keys in later lessons. For now, let's look at the code below to understand dictionary membership and indexing operations.

```Python
person = {'name': 'Wang Dazhui', 'age': 55, 'weight': 60, 'office': '62 Kehua North Road'}
# Check whether the keys 'name' and 'tel' are in the person dictionary
print('name' in person, 'tel' in person)    # True False
# Modify the value corresponding to 'age' in the person dictionary to 25
if 'age' in person:
    person['age'] = 25
# Use indexing to add a new key-value pair to the person dictionary
person['tel'] = '13122334455'
person['signature'] = 'Your boyfriend is a garbage hero who will step on colorful clouds to marry your best friend'
print('name' in person, 'tel' in person)    # True True
# Check the number of key-value pairs in the person dictionary
print(len(person))    # 6
# Loop through the keys of the dictionary and use indexing to get the corresponding values
for key in person:
    print(f'{key}: {person[key]}')
```

Note that when using indexing to retrieve a value from a dictionary, if the specified key is not present in the dictionary, a `KeyError` exception will be raised.

### Dictionary Methods

Most dictionary methods are related to operations on key-value pairs. You can learn about these methods through the following examples. For instance, suppose we want to use a dictionary to store student information. We can use the student ID as the key in the dictionary, and then use indexing on the student ID to retrieve the corresponding student. We can also make the dictionary's value itself a dictionary, allowing us to store the student's name, gender, age, place of origin, etc., using multiple key-value pairs, as shown below.

```Python
# The value in the dictionary is itself a dictionary (nested dictionary)
students = {
    1001: {'name': 'Di Renjie', 'sex': True, 'age': 22, 'place': 'Datong, Shanxi'},
    1002: {'name': 'Bai Yuanfang', 'sex': True, 'age': 23, 'place': 'Baoding, Hebei'},
    1003: {'name': 'Wu Zetian', 'sex': False, 'age': 20, 'place': 'Guangyuan, Sichuan'}
}

# Use the get method to retrieve the value by key; if not found, it returns None or a default value instead of raising KeyError
print(students.get(1002))    # {'name': 'Bai Yuanfang', 'sex': True, 'age': 23, 'place': 'Baoding, Hebei'}
print(students.get(1005))    # None
print(students.get(1005, {'name': 'Unknown'}))    # {'name': 'Unknown'}

# Get all the keys in the dictionary
print(students.keys())      # dict_keys([1001, 1002, 1003])
# Get all the values in the dictionary
print(students.values())    # dict_values([{...}, {...}, {...}])
# Get all key-value pairs in the dictionary
print(students.items())     # dict_items([(1001, {...}), (1002, {....}), (1003, {...})])
# Iterate over all key-value pairs in the dictionary
for key, value in students.items():
    print(key, '--->', value)

# Use the pop method to delete the key-value pair by key and return the value
stu1 = students.pop(1002)
print(stu1)             # {'name': 'Bai Yuanfang', 'sex': True, 'age': 23, 'place': 'Baoding, Hebei'}
print(len(students))    # 2
# stu2 = students.pop(1005)    # KeyError: 1005
stu2 = students.pop(1005, {})
print(stu2)             # {}

# Use the popitem method to delete the last key-value pair in the dictionary and return it as a 2-tuple
# If the dictionary is empty, calling this method will raise a KeyError exception
key, value = students.popitem()
print(key, value)    # 1003 {'name': 'Wu Zetian', 'sex': False, 'age': 20, 'place': 'Guangyuan, Sichuan'}

# If the key exists in the dictionary, setdefault returns the original value corresponding to that key
# If the key does not exist in the dictionary, add the key-value pair and return the second parameter (defaults to None)
result = students.setdefault(1005, {'name': 'Fang Qihe', 'sex': True})
print(result)        # {'name': 'Fang Qihe', 'sex': True}
print(students)      # {1001: {...}, 1005: {...}}

# Use update to update dictionary elements; for existing keys, the new value overwrites the old one; for new keys, they are added to the dictionary
others = {
    1005: {'name': 'Qiao Feng', 'sex': True, 'age': 32, 'place': 'Daxing, Beijing'},
    1010: {'name': 'Wang Yuyan', 'sex': False, 'age': 19},
    1008: {'name': 'Zhong Ling', 'sex': False}
}
students.update(others)
print(students)      # {1001: {...}, 1005: {...}, 1010: {...}, 1008: {...}}
```

Similar to lists, you can also use the `del` keyword to delete elements from a dictionary. When deleting an element, if the specified key is not found, a `KeyError` exception will also be raised. The specific approach is shown below.

```Python
person = {'name': 'Wang Dazhui', 'age': 25, 'sex': True}
del person['age']
print(person)    # {'name': 'Wang Dazhui', 'sex': True}
```

### Dictionary Applications

We will explain the application of dictionaries through a few simple examples.

**Example 1**: Input a sentence and count the occurrences of each English letter.

```Python
sentence = input('Please enter a sentence: ')
counter = {}
for ch in sentence:
    if 'A' <= ch <= 'Z' or 'a' <= ch <= 'z':
        counter[ch] = counter.get(ch, 0) + 1
for key, value in counter.items():
    print(f'The letter {key} appears {value} times.')
```

**Example 2**: A dictionary stores stock codes and prices. Find stocks with prices greater than 100 yuan and create a new dictionary.

> **Note**: You can use dictionary comprehension syntax to create this new dictionary.

```Python
stocks = {
    'AAPL': 191.88,
    'GOOG': 1186.96,
    'IBM': 149.24,
    'ORCL': 48.44,
    'ACN': 166.89,
    'FB': 208.09,
    'SYMC': 21.29
}
stocks2 = {key: value for key, value in stocks.items() if value > 100}
print(stocks2)
```

### Brief Summary

Dictionaries in Python programs are very similar to real-life dictionaries. They allow us to **store data in the form of key-value pairs** and then **look up the corresponding value by key**. This is a data type that is very **conducive to data retrieval**. We will explain the underlying principles in later lessons. Once again, please note that **keys in a dictionary must be of immutable types**, while values in a dictionary can be of any type.
