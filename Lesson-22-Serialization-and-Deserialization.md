## Lesson 22: Serialization and Deserialization of Objects

### JSON Overview

Through the explanation above, we already know how to save text data and binary data to files. However, here is another question: what if we want to save the data from a list or a dictionary to a file? In Python, we can save data in the program in JSON format. JSON stands for "JavaScript Object Notation". It was originally a literal syntax for creating objects in the JavaScript language, but is now widely used for cross-language and cross-platform data exchange. The reason for using JSON is very simple: it has a compact structure and is plain text. Any operating system and programming language can handle plain text, which is the prerequisite for **achieving cross-language and cross-platform data exchange**. Currently, JSON has basically replaced XML (Extensible Markup Language) as the **de facto standard for data exchange between heterogeneous systems**. You can find more knowledge about JSON on the [JSON official website](https://www.json.org/json-zh.html). This website also provides tools or third-party libraries that can be used with each language to process JSON data formats.

```JavaScript
{
    name: "骆昊",
    age: 40,
    friends: ["王大锤", "白元芳"],
    cars: [
        {"brand": "BMW", "max_speed": 240},
        {"brand": "Benz", "max_speed": 280},
        {"brand": "Audi", "max_speed": 280}
    ]
}
```

The above is a simple example of JSON. You may have noticed that it is very similar to dictionaries in Python and supports nested structures, just like a value in a Python dictionary can be another dictionary. We can try to enter the following code into the browser's console (for Chrome browser, you can find the "Developer Tools" submenu under the "More Tools" menu to open the browser's console). The browser's console provides an interactive environment for running JavaScript code (similar to Python's interactive environment). The following code will help us create a JavaScript object, which we assign to a variable named `obj`.

```JavaScript
let obj = {
    name: "骆昊",
    age: 40,
    friends: ["王大锤", "白元芳"],
    cars: [
        {"brand": "BMW", "max_speed": 240},
        {"brand": "Benz", "max_speed": 280},
        {"brand": "Audi", "max_speed": 280}
    ]
}
```

<img src="https://github.com/jackfrued/mypic/raw/master/20210820143803.png" alt="image-20210820143756353" width="80%">

The `obj` above is an object in JavaScript. We can get the value corresponding to `name` through either `obj.name` or `obj["name"]`, as shown in the figure below. It can be noted that the way `obj["name"]` retrieves data is exactly the same as the indexing operation of getting values through keys in a Python dictionary. Python also provides bidirectional conversion support between dictionaries and JSON through a module called `json`.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820144411.png" width="85%">

The data types we use in JSON (JavaScript data types) and the data types in Python can also easily find corresponding relationships. You can take a look at the two tables below.

Table 1: JavaScript data types (values) corresponding to Python data types (values)

| JSON | Python |
| ------------ | ------------ |
| `object` | `dict` |
| `array` | `list` |
| `string` | `str` |
| `number` | `int` / `float` |
| `number` (real) | `float` |
| `boolean` (`true` / `false`) | `bool` (`True` / `False`) |
| `null` | `None` |

Table 2: Python data types (values) corresponding to JavaScript data types (values)

| Python | JSON |
| --------------------------- | ---------------------------- |
| `dict` | `object` |
| `list` / `tuple` | `array` |
| `str` | `string` |
| `int` / `float` | `number` |
| `bool` (`True` / `False`) | `boolean` (`true` / `false`) |
| `None` | `null` |

### Reading and Writing JSON Format Data

In Python, if you want to process a dictionary into JSON format (existing as a string), you can use the `dumps` function of the `json` module. The code is as follows.

```Python
import json

my_dict = {
    'name': '骆昊',
    'age': 40,
    'friends': ['王大锤', '白元芳'],
    'cars': [
        {'brand': 'BMW', 'max_speed': 240},
        {'brand': 'Audi', 'max_speed': 280},
        {'brand': 'Benz', 'max_speed': 280}
    ]
}
print(json.dumps(my_dict))
```

Run the above code, and the output is as shown below. You can notice that Chinese characters are displayed using Unicode encoding.

```JSON
{"name": "\u9a86\u660a", "age": 40, "friends": ["\u738b\u5927\u9524", "\u767d\u5143\u82b3"], "cars": [{"brand": "BMW", "max_speed": 240}, {"brand": "Audi", "max_speed": 280}, {"brand": "Benz", "max_speed": 280}]}
```

If you want to process the dictionary into JSON format and write it to a text file, you just need to replace the `dumps` function with the `dump` function and pass the file object. The code is as follows.

```Python
import json

my_dict = {
    'name': '骆昊',
    'age': 40,
    'friends': ['王大锤', '白元芳'],
    'cars': [
        {'brand': 'BMW', 'max_speed': 240},
        {'brand': 'Audi', 'max_speed': 280},
        {'brand': 'Benz', 'max_speed': 280}
    ]
}
with open('data.json', 'w') as file:
    json.dump(my_dict, file)
```

Execute the above code, and a `data.json` file will be created. The content of the file is the same as the output of the above code.

The `json` module has four relatively important functions, which are:

- `dump` - Serializes a Python object to a file in JSON format
- `dumps` - Processes a Python object into a JSON format string
- `load` - Deserializes JSON data from a file into an object
- `loads` - Deserializes the content of a string into a Python object

Two concepts appear here: serialization and deserialization. The explanation from [Wikipedia](https://zh.wikipedia.org/) is: "Serialization is the process of translating data structures or object state into a format that can be stored or transmitted, so that it can be restored to its original state when needed, and the serialized data can be used to recreate a copy of the original object. The reverse process, extracting data structures from a series of bytes, is called deserialization."

We can read the `data.json` file created above through the following code and restore the JSON format data back into a Python dictionary.

```Python
import json

with open('data.json', 'r') as file:
    my_dict = json.load(file)
    print(type(my_dict))
    print(my_dict)
```

### Using the Package Management Tool pip

The performance of the `json` module in the Python standard library is not very ideal when serializing and deserializing data. To solve this problem, you can use the third-party library `ujson` to replace `json`. The so-called third-party libraries refer to Python modules that are not developed and used within a company and are not from the official standard library. These modules are usually developed by other companies, organizations, or individuals, hence they are called third-party libraries. Although the standard library of the Python language already provides many modules to facilitate our development, a powerful language must also have a very prosperous ecosystem.

When we installed the Python interpreter earlier, pip was already checked by default. You can confirm whether you have pip by using `pip --version` in the command prompt or terminal. pip is a package management tool for Python. Through pip, you can find, install, uninstall, and update Python third-party libraries or tools. macOS and Linux systems should use pip3. For example, to install `ujson` as a replacement for the `json` module, you can use the following command.

```Bash
pip install ujson
```

By default, pip will access `https://pypi.org/simple/` to obtain data related to third-party libraries. However, the speed of accessing this website domestically is not very ideal. Therefore, domestic users can use the mirror provided by Douban to replace this default download source, as shown below.

```Bash
pip install ujson
```

You can use the `pip search` command to find the required third-party library by name, and use the `pip list` command to view the installed third-party libraries. If you want to update a third-party library, you can use `pip install -U` or `pip install --upgrade`; if you want to delete a third-party library, you can use the `pip uninstall` command.

Search for the `ujson` third-party library.

```Bash
pip search ujson

micropython-cpython-ujson (0.2)  - MicroPython module ujson ported to CPython
pycopy-cpython-ujson (0.2)       - Pycopy module ujson ported to CPython
ujson (3.0.0)                    - Ultra fast JSON encoder and decoder for Python
ujson-bedframe (1.33.0)          - Ultra fast JSON encoder and decoder for Python
ujson-segfault (2.1.57)          - Ultra fast JSON encoder and decoder for Python. Continuing 
                                   development.
ujson-ia (2.1.1)                 - Ultra fast JSON encoder and decoder for Python (Internet 
                                   Archive fork)
ujson-x (1.37)                   - Ultra fast JSON encoder and decoder for Python
ujson-x-legacy (1.35.1)          - Ultra fast JSON encoder and decoder for Python
drf_ujson (1.2)                  - Django Rest Framework UJSON Renderer
drf-ujson2 (1.6.1)               - Django Rest Framework UJSON Renderer
ujsonDB (0.1.0)                  - A lightweight and simple database using ujson.
fast-json (0.3.2)                - Combines best parts of json and ujson for fast serialization
decimal-monkeypatch (0.4.3)      - Python 2 performance patches: decimal to cdecimal, json to 
                                   ujson for psycopg2
```

View installed third-party libraries.

```Bash
pip list

Package                       Version
----------------------------- ----------
aiohttp                       3.5.4
alipay                        0.7.4
altgraph                      0.16.1
amqp                          2.4.2
...							  ...
```

Update the `ujson` third-party library.

```Bash
pip install -U ujson
```

Delete the `ujson` third-party library.

```Bash
pip uninstall -y ujson
```

> **Tip**: To update pip itself, for macOS systems, you can use the command `pip install -U pip`. On Windows systems, you can replace the command with `python -m pip install -U --user pip`.

### Getting Data Using Web APIs

If we want to display information such as weather, traffic, flights, etc., in our own programs, we are not capable of providing this information ourselves, so we must use web data services. Currently, the vast majority of web data services (or web APIs) are based on [HTTP](https://zh.wikipedia.org/wiki/%E8%B6%85%E6%96%87%E6%9C%AC%E4%BC%A0%E8%BE%93%E5%8D%8F%E8%AE%AE) or HTTPS to provide JSON format data. We can send HTTP requests to a specified URL (Uniform Resource Locator) through a Python program. This URL is the so-called web API. If the request is successful, it will return an HTTP response, and the message body of the HTTP response contains the JSON format data we need. For related knowledge about HTTP, you can check out Ruan Yifeng's article [《HTTP协议入门》](http://www.ruanyifeng.com/blog/2016/08/http.html).

There are many websites in China that provide web API interfaces, such as [聚合数据](https://www.juhe.cn/) and [阿凡达数据](http://www.avatardata.cn/). These websites have both free and paid data interfaces. The foreign website [{API}Search](http://apis.io/) also provides similar functionality. Those interested can research it themselves. The following example demonstrates how to use the [`requests`](http://docs.python-requests.org/zh_CN/latest/) library (a third-party library for network resource access based on HTTP) to access a web API to get domestic news and display the news titles and links. In this example, we used the domestic news data interface provided by the website called [天行数据](https://www.tianapi.com/). The APIKey needs to be registered and applied for on the website yourself. After registering an account on the Tianxing Data website, an APIKey will be automatically assigned. However, to access the interface to get data, you need to bind and verify your email or phone, and then apply for the interface you need to use, as shown in the figure below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820151134.png" alt="image-20210820151134034" width="100%">

For Python to access the internet via URL, we recommend using the `requests` third-party library. It is simple and powerful, but needs to be installed manually.

```Bash
pip install requests
```

Get domestic news and display the news titles and links.

```Python
import requests

resp = requests.get('http://api.tianapi.com/guonei/?key=APIKey&num=10')
if resp.status_code == 200:
    data_model = resp.json()
    for news in data_model['newslist']:
        print(news['title'])
        print(news['url'])
        print('-' * 60)
```

The above code uses the `get` function of the `requests` module to initiate a request to the Tianxing Data domestic news interface. If the request process goes smoothly, the `get` function returns a `Response` object. The `status_code` attribute of this object represents the HTTP response status code. If you don't understand, that's okay; you just need to pay attention to its value. If the value equals `200` or other values starting with `2`, then our request was successful. Through the `json()` method of the `Response` object, the returned JSON format data can be directly processed into a Python dictionary, which is very convenient. The JSON format data (partial) returned by the Tianxing Data domestic news interface is shown in the figure below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820154455.png" width="100%">

> **Tip**: The APIKey in the above code needs to be replaced with the APIKey you applied for on the Tianxing Data website. The Tianxing Data website also provides many very interesting API interfaces, such as garbage classification, dream interpretation, etc. You can imitate the above code to call these interfaces. Each interface has a corresponding interface documentation with detailed instructions on how to use the interface.

### Brief Summary

In addition to using the `json` module, serialization and deserialization in Python can also use the `pickle` and `shelve` modules. However, these two modules use proprietary serialization protocols to serialize data, so the serialized data can only be recognized by Python. For related knowledge about these two modules, interested readers can search for information online themselves. Processing JSON format data is clearly a skill that programmers must master, because whether it is accessing web API interfaces or providing web API interfaces for others to use, you need to have the knowledge of processing JSON format data.
