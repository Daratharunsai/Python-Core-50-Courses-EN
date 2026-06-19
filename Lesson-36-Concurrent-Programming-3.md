## Lesson 36: Concurrent Programming in Python - Part 3

Crawlers are typical I/O-bound tasks. The characteristic of I/O-bound tasks is that the program frequently enters a blocked state due to I/O operations. For example, when we previously used `requests` to fetch page code or binary content, after sending a request, the program must wait for the website to return a response before it can continue. If the target website is not very responsive or the network conditions are not ideal, the waiting time for a response can be very long. During this time, the entire program remains blocked, doing nothing. From previous lessons, we have learned that we can use multi-threading to speed up crawlers. The essence of using multi-threading is that when one thread is blocked, other threads in the program can continue running, so the entire program does not waste a lot of time in blocking and waiting.

In fact, there is another concurrency programming approach that is very suitable for I/O-bound tasks, called asynchronous programming, also known as asynchronous I/O. This approach does not require starting multiple threads or multiple processes to achieve concurrency. Instead, it improves CPU utilization through the cooperative interaction of multiple subprograms, solving the problem of low CPU utilization in I/O-bound tasks. I generally refer to this as "cooperative concurrency". Here, I do not intend to discuss the various I/O models of the operating system, as that would be too abstract for many readers. However, we need to introduce two sets of concepts: one is "blocking" and "non-blocking", and the other is "synchronous" and "asynchronous".

### Basic Concepts

#### Blocking

A blocking state refers to a state where a program is suspended because it has not obtained the required computing resources. If a program cannot continue processing other tasks while waiting for an operation to complete, the program is said to be blocked on that operation. Blocking can occur at any time. The most typical cases are I/O interrupts (including network I/O, disk I/O, user input, etc.), sleep operations, waiting for a thread to finish executing, and even when the CPU is switching contexts, the program cannot truly execute. This is what is called blocking.

#### Non-blocking

A program is said to be non-blocking on an operation if it can continue processing other tasks while waiting for that operation, without being blocked itself. Non-blocking is not possible at any program level or in every situation. It can only exist when the program's encapsulation level can encompass independent subprogram units. Obviously, the blocking nature of a certain operation can cause the program to be time-consuming and inefficient, so we hope to make it non-blocking.

#### Synchronous

When different program units need to coordinate with each other through some communication method to accomplish a task, we say these program units are executing synchronously. For example, in the bank account deposit operation we discussed earlier, we used a "lock" as a communication signal to force multiple deposit operations to queue up and execute sequentially. This is what is called synchronous.

#### Asynchronous

When different program units can accomplish a task without communication and coordination during execution, we call this approach asynchronous. For example, when using a crawler to download pages, the scheduler can schedule other tasks after calling the download program, without needing to maintain communication with the download task to coordinate behavior. The downloading and saving of different web pages are unrelated and do not need to notify or coordinate with each other. Obviously, the completion time and order of asynchronous operations cannot be determined.

Many people cannot accurately grasp these concepts. Here is a brief summary: the focus of synchronous vs. asynchronous is the **message communication mechanism**, which ultimately manifests as the difference between "ordered" and "unordered". The focus of blocking vs. non-blocking is the **state of the program while waiting for a message**, which ultimately manifests as whether the program can do something else while waiting. If you want to understand these concepts deeply, I recommend reading the classic book ["UNIX Network Programming"](https://www.amazon.com/UNIX-Network-Programming-Sockets-Networking/dp/0131411551). It is an excellent book.

### Generators and Coroutines

As mentioned earlier, asynchronous programming is a form of "cooperative concurrency". It improves CPU utilization through the cooperative interaction of multiple subprograms, thereby reducing the time wasted on blocking and waiting, ultimately achieving concurrency. We can refer to these cooperating subprograms as "coroutines", which are key to implementing asynchronous programming. Before introducing coroutines, let's first look at what a generator is through the code below.

```Python
def fib(max_count):
    a, b = 0, 1
    for _ in range(max_count):
        a, b = b, a + b
        yield a
```

Above, we wrote a generator that produces Fibonacci numbers. Calling the `fib` function does not execute the function and return a value because the `fib` function contains the special keyword `yield`. This keyword makes `fib` different from ordinary functions. Calling this function returns a generator object. We can verify this with the following code.

```Python
gen_obj = fib(20)
print(gen_obj)
```

Output:

```
<generator object fib at 0x106daee40>
```

We can use the built-in `next` function to get Fibonacci numbers from the generator object, or use a `for-in` loop to iterate through the values the generator can provide, as shown below.

```Python
for value in gen_obj:
    print(value)
```

A generator, when pre-activated, becomes a coroutine that can cooperate with other subprograms.

```Python
def calc_average():
    total, counter = 0, 0
    avg_value = None
    while True:
        curr_value = yield avg_value
        total += curr_value
        counter += 1
        avg_value = total / counter


def main():
    obj = calc_average()
    # Pre-activate the generator
    obj.send(None)
    for _ in range(5):
        print(obj.send(float(input())))


if __name__ == '__main__':
    main()
```

In the `main` function above, the generator object is first activated as a coroutine by sending a `None` value via the `send` method. You can also achieve the same effect with `next(obj)`. Subsequently, the coroutine object receives data sent by the `main` function and yields the average value of the data. Through the example above, I wonder if you can see how the two subprograms "cooperate".

### Asynchronous Functions

Python 3.5 introduced two very interesting elements: `async` and `await`. They became official keywords in Python 3.7. These two keywords simplify the writing of coroutine code and allow multiple subprograms to cooperate in a simpler way. Let's illustrate this with an example. Please look at the code below first.

```Python
import time


def display(num):
    time.sleep(1)
    print(num)


def main():
    start = time.time()
    for i in range(1, 10):
        display(i)
    end = time.time()
    print(f'{end - start:.3f} seconds')


if __name__ == '__main__':
    main()
```

The code above outputs the numbers `1` to `9` sequentially, with a 1-second interval between each. The entire code takes about 9+ seconds to execute. I'm sure everyone understands this. Do you realize that this code executes synchronously and in a blocking manner? The synchronous nature can be seen from the sequential output. The blocking nature means that when the `display` function goes to sleep, no other part of the code can continue executing — it must wait for the sleep to end.

Next, let's try to rewrite the code above in an asynchronous manner, making the `display` function run asynchronously.

```Python
import asyncio
import time


async def display(num):
    await asyncio.sleep(1)
    print(num)


def main():
    start = time.time()
    objs = [display(i) for i in range(1, 10)]
    loop = asyncio.get_event_loop()
    loop.run_until_complete(asyncio.wait(objs))
    loop.close()
    end = time.time()
    print(f'{end - start:.3f} seconds')


if __name__ == '__main__':
    main()
```

Python's `asyncio` module provides support for asynchronous I/O. In the code above, we first added the `async` keyword before the `display` function to make it an asynchronous function. Calling an asynchronous function does not execute the body but returns a coroutine object. We changed `time.sleep(1)` in the `display` function to `await asyncio.sleep(1)`. The difference is that the latter does not cause the entire code to block, because the `await` operation allows other cooperating subprograms to obtain CPU resources and run. To make these subprograms cooperate, we need to place them on an event loop (a system that implements message dispatching), because **when a coroutine encounters an I/O operation that blocks, it goes to the event loop to monitor whether the I/O operation is complete, registers its own context and wake-up function (to resume execution), and then the coroutine enters a blocked state**. Line 12 of the code above creates `9` coroutine objects in a list. Line 13 obtains the system's event loop through the `asyncio` module's `get_event_loop` function. Line 14 mounts the coroutine objects onto the event loop using the `asyncio` module's `run_until_complete` function. Running the code above reveals that `9` coroutines, each blocking for `1` second, take only about `1` second in total, because **blocked coroutine objects give up CPU ownership instead of leaving the CPU idle. This approach greatly improves CPU utilization**. Also, notice that the numbers are not printed in order from `1` to `9`. This is exactly what we want, indicating that they are executing **asynchronously**. For I/O-bound tasks like web crawling, this kind of cooperative concurrency is a better choice than multi-threading in many scenarios, because it reduces the overhead of managing and maintaining multiple threads and thread switching.

### The aiohttp Library

The `requests` third-party library we used previously does not support asynchronous I/O. If you want to use asynchronous I/O to speed up crawler code execution, you can install and use a third-party library called `aiohttp`.

Installing `aiohttp`:

```Bash
pip install aiohttp
```

The following code uses `aiohttp` to fetch the homepages of `10` websites and parse their titles.

```Python
import asyncio
import re

import aiohttp
from aiohttp import ClientSession

TITLE_PATTERN = re.compile(r'<title.*?>(.*?)</title>', re.DOTALL)


async def fetch_page_title(url):
    async with aiohttp.ClientSession(headers={
        'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_6) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.69 Safari/537.36',
    }) as session:  # type: ClientSession
        async with session.get(url, ssl=False) as resp:
            if resp.status == 200:
                html_code = await resp.text()
                matcher = TITLE_PATTERN.search(html_code)
                title = matcher.group(1).strip()
                print(title)


def main():
    urls = [
        'https://www.python.org/',
        'https://www.jd.com/',
        'https://www.baidu.com/',
        'https://www.taobao.com/',
        'https://git-scm.com/',
        'https://www.sohu.com/',
        'https://gitee.com/',
        'https://www.amazon.com/',
        'https://www.usa.gov/',
        'https://www.nasa.gov/'
    ]
    objs = [fetch_page_title(url) for url in urls]
    loop = asyncio.get_event_loop()
    loop.run_until_complete(asyncio.wait(objs))
    loop.close()


if __name__ == '__main__':
    main()
```

Output:

```
JD(JD.COM) - Genuine low prices, guaranteed quality, timely delivery, easy shopping!
Sohu
Taobao - Shop! I like it
Baidu, and you'll know
Gitee - Git-based code hosting and R&D collaboration platform
Git
NASA
Official Guide to Government Information and Services   | USAGov
Amazon.com. Spend less. Smile more.
Welcome to Python.org
```

From the output above, we can see that the order of the website title outputs has nothing to do with the order of their URLs in the list. Lines 11 to 13 of the code create a `ClientSession` object, and its `get` method can initiate requests to the specified URL, as shown on line 14. This is essentially no different from the `Session` object in `requests`, except that it uses an asynchronous context. The `await` on line 16 causes the subprogram blocked by the I/O operation to give up CPU time, allowing other subprograms to run and fetch pages. Lines 17 and 18 use regex capture groups to parse the page title. `fetch_page_title` is an asynchronous function decorated with the `async` keyword. Calling this function returns a coroutine object, as shown on line 35. The rest of the code is similar to previous examples, and we believe you can understand it.

You can try replacing `aiohttp` with `requests` to see the difference between not using asynchronous I/O or multi-threading and the code above. Through this comparison, we believe you will gain a deeper understanding of the concepts we emphasized earlier: synchronous vs. asynchronous, and blocking vs. non-blocking.
