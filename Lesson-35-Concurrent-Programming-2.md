## Lesson 35: Concurrent Programming in Python - Part 2

In the previous lesson, we mentioned that due to the GIL, multi-threading in CPython cannot leverage the multi-core advantage of the CPU. If you want to break through the GIL limitation, you can consider using multi-processing. In a multi-process program, each process has its own GIL, so multi-processing is not affected by the GIL. So, how should we create and use multi-processing in Python programs?

### Creating Processes

In Python, you can create processes based on the `Process` class. Although processes and threads are fundamentally different, the usage of the `Process` class is very similar to that of the `Thread` class. When creating an object using the `Process` class constructor, you also pass a function through the `target` parameter to specify the code to be executed by the process, and the `args` and `kwargs` parameters can specify the parameter values for that function.

```Python
from multiprocessing import Process, current_process
from time import sleep


def sub_task(content, nums):
    # Get the current process object using the current_process function
    # Get the process ID and name through the pid and name attributes of the process object
    print(f'PID: {current_process().pid}')
    print(f'Name: {current_process().name}')
    # From the output below, it is not difficult to see that each process has its own nums list; processes do not share memory
    # When creating child processes, the parent process's data structure is copied. The values obtained by three processes pop(0) from the list are all 20
    counter, total = 0, nums.pop(0)
    print(f'Loop count: {total}')
    sleep(0.5)
    while counter < total:
        counter += 1
        print(f'{counter}: {content}')
        sleep(0.01)


def main():
    nums = [20, 30, 40]
    # Create and start processes to execute the specified function
    Process(target=sub_task, args=('Ping', nums)).start()
    Process(target=sub_task, args=('Pong', nums)).start()
    # Execute the sub_task function in the main process
    sub_task('Good', nums)


if __name__ == '__main__':
    main()
```

> **Note**: The code above uses the `current_process` function to get the current process object, and then gets the process ID through the `pid` attribute. In Python, using the `getpid` function from the `os` module achieves the same effect.

If you prefer, you can also use the `fork` function from the `os` module to create processes. When this function is called, the operating system automatically copies the current process (parent process) to create a child process. The `fork` function in the parent process returns the child process's ID, while the `fork` function in the child process returns `0`. This means that a single call to this function yields two different return values in the parent and child processes. Note that the Windows system does not support the `fork` function. If you are using Linux or macOS, you can try the code below.

```Python
import os

print(f'PID: {os.getpid()}')
pid = os.fork()
if pid == 0:
    print(f'Child process - PID: {os.getpid()}')
    print('Todo: Code to execute in the child process')
else:
    print(f'Parent process - PID: {os.getpid()}')
    print('Todo: Code to execute in the parent process')
```

In short, we recommend using the `Process` class directly, inheriting the `Process` class, or using process pools (`ProcessPoolExecutor`) to create and use multi-processing. These three approaches, unlike the `fork` function above, ensure code compatibility and portability. The specific methods are quite similar to those for creating and using multi-threading discussed earlier, so we won't repeat them here.

### Comparison of Multi-processing and Multi-threading

For I/O-bound tasks like web crawling, using multi-processing does not provide significant advantages. However, for CPU-bound tasks, multi-processing offers a significant efficiency improvement over multi-threading. We can demonstrate this with the code below. The following code uses both multi-threading and multi-processing to determine whether a set of large integers are prime numbers. This is clearly a CPU-bound task. We distribute the task across multiple threads and multiple processes to accelerate execution. Let's see how the multi-threaded and multi-processed code perform differently.

First, let's implement a multi-threaded version.

```Python
import concurrent.futures

PRIMES = [
    1116281,
    1297337,
    104395303,
    472882027,
    533000389,
    817504243,
    982451653,
    112272535095293,
    112582705942171,
    112272535095293,
    115280095190773,
    115797848077099,
    1099726899285419
] * 5


def is_prime(n):
    """Check if a number is prime"""
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return n != 1


def main():
    """Main function"""
    with concurrent.futures.ThreadPoolExecutor(max_workers=16) as executor:
        for number, prime in zip(PRIMES, executor.map(is_prime, PRIMES)):
            print('%d is prime: %s' % (number, prime))


if __name__ == '__main__':
    main()
```

Assume the code above is saved in a file named `example.py`. On Linux or macOS, you can use the `time python example.py` command to execute the program and get execution time statistics from the operating system. On my Mac, the last line of output from one run is as shown below.

```
python example09.py  38.69s user 1.01s system 101% cpu 39.213 total
```

From the results, we can see that the multi-threaded code only achieves 100% CPU utilization. This confirms that multi-threaded code cannot leverage CPU multi-core features to accelerate execution. Now let's look at the multi-process version. We replace the thread pool (`ThreadPoolExecutor`) in the code above with a process pool (`ProcessPoolExecutor`).

Multi-process version:

```Python
import concurrent.futures

PRIMES = [
    1116281,
    1297337,
    104395303,
    472882027,
    533000389,
    817504243,
    982451653,
    112272535095293,
    112582705942171,
    112272535095293,
    115280095190773,
    115797848077099,
    1099726899285419
] * 5


def is_prime(n):
    """Check if a number is prime"""
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return n != 1


def main():
    """Main function"""
    with concurrent.futures.ProcessPoolExecutor(max_workers=16) as executor:
        for number, prime in zip(PRIMES, executor.map(is_prime, PRIMES)):
            print('%d is prime: %s' % (number, prime))


if __name__ == '__main__':
    main()
```

> **Tip**: When running the code above, you can use the operating system's task manager (resource monitor) to check whether multiple Python interpreter processes have been started.

We still execute the code using `time python example.py`. The last line of the output is as follows.

```
python example09.py 106.63s user 0.57s system 389% cpu 27.497 total
```

As you can see, the multi-process version achieved nearly 400% CPU utilization on my computer. The user-mode CPU time (106.63 seconds) is almost 4 times the total execution time (27.497 seconds). Both observations indicate that my computer uses a 4-core CPU. Of course, to know how many CPUs or cores your computer has, you can use the following code directly.

```Python
import os

print(os.cpu_count())
```

In summary, multi-processing can break through GIL limitations and fully leverage CPU multi-core features. This is especially important for CPU-bound tasks. Common CPU-bound tasks include scientific computing, image processing, audio/video encoding and decoding, etc. If these CPU-bound tasks can be parallelized, using multi-processing is the better choice.

### Inter-process Communication

Before explaining inter-process communication, let me give you a task: start two processes, one outputting "Ping" and the other outputting "Pong". When the total number of "Ping" and "Pong" outputs reaches 50, end the program. Sounds simple, right? However, when actually writing the code, because multiple processes cannot directly exchange data through shared memory like multiple threads can, the code below will not achieve the desired result.

```Python
from multiprocessing import Process
from time import sleep

counter = 0


def sub_task(string):
    global counter
    while counter < 50:
        print(string, end='', flush=True)
        counter += 1
        sleep(0.01)

        
def main():
    Process(target=sub_task, args=('Ping', )).start()
    Process(target=sub_task, args=('Pong', )).start()


if __name__ == '__main__':
    main()
```

The code above looks correct, but the result is that "Ping" and "Pong" each output 50 times. Let me remind you again: when creating processes in a program, child processes copy the parent process and all its data structures. Each child process has its own independent memory space, which means each of the two child processes has its own `counter` variable, each incrementing from `0` to `50`. So the result is predictable. A simple way to solve this problem is to use the `Queue` class from the `multiprocessing` module. This is a queue that can be shared by multiple processes, implemented at the operating system level through pipes and semaphores. The code is as follows.

```Python
import time
from multiprocessing import Process, Queue


def sub_task(content, queue):
    counter = queue.get()
    while counter < 50:
        print(content, end='', flush=True)
        counter += 1
        queue.put(counter)
        time.sleep(0.01)
        counter = queue.get()


def main():
    queue = Queue()
    queue.put(0)
    p1 = Process(target=sub_task, args=('Ping', queue))
    p1.start()
    p2 = Process(target=sub_task, args=('Pong', queue))
    p2.start()
    while p1.is_alive() and p2.is_alive():
        pass
    queue.put(50)


if __name__ == '__main__':
    main()
```

> **Tip**: The `get` method of `multiprocessing.Queue` objects blocks by default when the queue is empty, until data is available. If you don't want it to block or need to specify a timeout for blocking, you can set the `block` and `timeout` parameters.

The code above uses the `get` and `put` methods of the `Queue` class to enable data sharing among three processes (`p1`, `p2`, and the main process). This is what is called inter-process communication. With this approach, when the value retrieved from the `Queue` reaches or exceeds `50`, `p1` and `p2` will exit the `while` loop, thereby terminating process execution. The loop on line 22 waits for one of the two processes (`p1` or `p2`) to end. At that point, the main process needs to place a value greater than or equal to `50` into the `Queue`, so that the other unfinished process will also terminate upon reading this value.

There are many other ways to achieve inter-process communication, such as using sockets, which can even communicate between two processes not on the same host. Interested readers can explore this on their own.

### Brief Summary

In Python, you can also use the `call` function from the `subprocess` module to execute other commands to create child processes, which is equivalent to calling other programs from within your program. We won't discuss this further here; interested readers can research it on their own.

For Python developers, consider using multi-threading in the following situations:

1. The program needs to maintain many shared states (especially mutable states). Python's lists, dictionaries, and sets are thread-safe (multiple threads operating on the same list, dictionary, or set simultaneously will not cause errors or data problems), so using threads instead of processes has a relatively lower cost for maintaining shared states.
2. The program spends a lot of time on I/O operations, does not have much need for parallel computing, and does not require too much memory.

When encountering the following situations, consider using multi-processing:

1. The program executes CPU-bound tasks (e.g., audio/video encoding and decoding, data compression, scientific computing, etc.).
2. The program's input can be divided into blocks that can be processed in parallel, and the results can be merged.
3. The program has no memory usage limitations and does not heavily rely on I/O operations (such as file reading/writing, sockets, etc.).
