## Lesson 34: Concurrent Programming in Python - Part 1

Nowadays, the computers we use are already multi-CPU or multi-core, and the operating systems we use basically support "multitasking". This allows us to run multiple programs simultaneously, or break a program into several relatively independent sub-tasks and execute them "in parallel" or "concurrently", thereby shortening the program's execution time and giving users a better experience. Therefore, regardless of the programming language used for development, implementing "parallel" or "concurrent" programming has become a standard skill for programmers. To explain how to implement "parallel" or "concurrent" programming in Python, we first need to understand two important concepts: processes and threads.

### Threads and Processes

When we run a program through the operating system, one or more processes are created. A process is a running activity of a program with a certain independent function on a specific data set. Simply put, a process is the basic unit for the operating system to allocate storage space. Each process has its own address space, data stack, and other auxiliary data for tracking process execution. The operating system manages the execution of all processes and allocates resources to them reasonably. A process can create new processes to execute other tasks through fork or spawn. However, new processes have their own independent memory space, so if two processes need to share data, they must communicate through inter-process communication mechanisms, including pipes, signals, sockets, etc.

A process can also have multiple execution threads — simply put, multiple execution units that can obtain CPU scheduling. This is called a thread. Since threads are within the same process, they can share the same context. Therefore, compared to processes, information sharing and communication between threads is easier. Of course, in a single-core CPU system, multiple threads cannot execute simultaneously because only one thread can obtain the CPU at any given moment. Multiple threads achieve concurrency by sharing CPU execution time.

Using multi-threading technology in programs usually brings obvious benefits, mainly in improving program performance and enhancing user experience. Almost all software we use today employs multi-threading technology, which can be confirmed using the system's built-in process monitoring tools (such as "Activity Monitor" on macOS and "Task Manager" on Windows), as shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210822094243.png" width="80%">

Here, we need to emphasize two concepts again: **concurrency** and **parallelism**. **Concurrency** usually means that only one instruction can be executed at the same time, but instructions from multiple threads are quickly rotated for execution. For example, a processor executes thread A's instructions for a while, then thread B's instructions for a while, then switches back to thread A. Due to the extremely fast speed of processor instruction execution and context switching, people cannot perceive that the computer is switching between multiple threads. This gives the macroscopic impression that multiple threads are running simultaneously, but microscopically, only one thread is executing at a time. **Parallelism** means that at the same moment, multiple instructions are executed simultaneously on multiple processors. Parallelism must rely on multiple processors. Whether macroscopically or microscopically, multiple threads can execute together at the same time. Many times, we don't strictly distinguish between concurrency and parallelism, so we sometimes consider Python's multi-threading, multi-processing, and asynchronous I/O as means to implement concurrent programming. However, in reality, the first two can also implement parallel programming, though there is also the Global Interpreter Lock (GIL) issue, which we will discuss later.

### Multi-threaded Programming

The `Thread` class in Python's standard library `threading` module can help us implement multi-threaded programming very easily. Let's use an example of downloading files from the network to compare the difference between using multi-threading and not using it. The code is as follows.

Downloading without multi-threading.

```Python
import random
import time


def download(*, filename):
    start = time.time()
    print(f'Starting download of {filename}.')
    time.sleep(random.randint(3, 6))
    print(f'{filename} download complete.')
    end = time.time()
    print(f'Download time: {end - start:.3f} seconds.')


def main():
    start = time.time()
    download(filename='PythonFromIntroToHospital.pdf')
    download(filename='MySQLFromDeleteToRun.avi')
    download(filename='LinuxFromMasteryToAbandon.mp4')
    end = time.time()
    print(f'Total time: {end - start:.3f} seconds.')


if __name__ == '__main__':
    main()
```

> **Note**: The code above does not actually implement network downloading. It uses `time.sleep()` to simulate the time cost of downloading files, which is similar to actual download scenarios.

Running the above code gives the following output. As you can see, when our program has only one worker thread, each download task must wait for the previous one to finish before starting. Therefore, the total execution time is the sum of the execution times of the three download tasks.

```
Starting download of PythonFromIntroToHospital.pdf.
PythonFromIntroToHospital.pdf download complete.
Download time: 3.005 seconds.
Starting download of MySQLFromDeleteToRun.avi.
MySQLFromDeleteToRun.avi download complete.
Download time: 5.006 seconds.
Starting download of LinuxFromMasteryToAbandon.mp4.
LinuxFromMasteryToAbandon.mp4 download complete.
Download time: 6.007 seconds.
Total time: 14.018 seconds.
```

In fact, there is no logical causal relationship between the three download tasks above. They can be executed "concurrently". The next download task does not need to wait for the previous one to finish. To achieve this, we can use multi-threaded programming to rewrite the code.

```Python
import random
import time
from threading import Thread


def download(*, filename):
    start = time.time()
    print(f'Starting download of {filename}.')
    time.sleep(random.randint(3, 6))
    print(f'{filename} download complete.')
    end = time.time()
    print(f'Download time: {end - start:.3f} seconds.')


def main():
    threads = [
        Thread(target=download, kwargs={'filename': 'PythonFromIntroToHospital.pdf'}),
        Thread(target=download, kwargs={'filename': 'MySQLFromDeleteToRun.avi'}),
        Thread(target=download, kwargs={'filename': 'LinuxFromMasteryToAbandon.mp4'})
    ]
    start = time.time()
    # Start three threads
    for thread in threads:
        thread.start()
    # Wait for threads to finish
    for thread in threads:
        thread.join()
    end = time.time()
    print(f'Total time: {end - start:.3f} seconds.')


if __name__ == '__main__':
    main()
```

A sample run result is shown below.

```
Starting download of PythonFromIntroToHospital.pdf.
Starting download of MySQLFromDeleteToRun.avi.
Starting download of LinuxFromMasteryToAbandon.mp4.
MySQLFromDeleteToRun.avi download complete.
Download time: 3.005 seconds.
PythonFromIntroToHospital.pdf download complete.
Download time: 5.006 seconds.
LinuxFromMasteryToAbandon.mp4 download complete.
Download time: 6.003 seconds.
Total time: 6.004 seconds.
```

From the results above, we can see that the total execution time of the program is almost equal to the execution time of the longest download task. This means the three download tasks are executed concurrently, with no task waiting for another. This obviously improves the program's execution efficiency. Simply put, if there are very time-consuming execution units in the program, and there is no logical causal relationship between these units (i.e., unit B's execution does not depend on unit A's result), then units A and B can be placed in two different threads to execute concurrently. The benefit of this, besides reducing waiting time, is providing a better user experience, because a blocked unit will not cause the program to "freeze", as other units can still run.

#### Creating Thread Objects Using the Thread Class

From the code above, we can see that directly using the `Thread` class constructor creates a thread object, and the `start()` method of the thread object starts a thread. After starting, the thread executes the function specified by the `target` parameter, provided it obtains CPU scheduling. If the target function has parameters, they need to be specified via the `args` parameter; for keyword arguments, they can be passed via the `kwargs` parameter. The `Thread` class constructor has many other parameters, which we will explain when we encounter them. For now, you need to master `target`, `args`, and `kwargs`.

#### Inheriting the Thread Class to Customize Threads

Besides the method shown above, you can also customize threads by inheriting the `Thread` class and overriding the `run()` method, as shown below.

```Python
import random
import time
from threading import Thread


class DownloadThread(Thread):

    def __init__(self, filename):
        self.filename = filename
        super().__init__()

    def run(self):
        start = time.time()
        print(f'Starting download of {self.filename}.')
        time.sleep(random.randint(3, 6))
        print(f'{self.filename} download complete.')
        end = time.time()
        print(f'Download time: {end - start:.3f} seconds.')


def main():
    threads = [
        DownloadThread('PythonFromIntroToHospital.pdf'),
        DownloadThread('MySQLFromDeleteToRun.avi'),
        DownloadThread('LinuxFromMasteryToAbandon.mp4')
    ]
    start = time.time()
    # Start three threads
    for thread in threads:
        thread.start()
    # Wait for threads to finish
    for thread in threads:
        thread.join()
    end = time.time()
    print(f'Total time: {end - start:.3f} seconds.')


if __name__ == '__main__':
    main()
```

#### Using Thread Pools

We can also use thread pools to distribute tasks across multiple threads. Using thread pools is arguably the ideal choice for multi-threaded programming. In fact, creating and releasing threads incurs significant overhead, and frequently creating and releasing threads is usually not a good choice. With a thread pool, we can prepare several threads in advance. During usage, we don't need to create or release threads through custom code; instead, we directly reuse threads from the pool. Python's built-in `concurrent.futures` module provides support for thread pools, as shown below.

```Python
import random
import time
from concurrent.futures import ThreadPoolExecutor
from threading import Thread


def download(*, filename):
    start = time.time()
    print(f'Starting download of {filename}.')
    time.sleep(random.randint(3, 6))
    print(f'{filename} download complete.')
    end = time.time()
    print(f'Download time: {end - start:.3f} seconds.')


def main():
    with ThreadPoolExecutor(max_workers=4) as pool:
        filenames = ['PythonFromIntroToHospital.pdf', 'MySQLFromDeleteToRun.avi', 'LinuxFromMasteryToAbandon.mp4']
        start = time.time()
        for filename in filenames:
            pool.submit(download, filename=filename)
    end = time.time()
    print(f'Total time: {end - start:.3f} seconds.')


if __name__ == '__main__':
    main()
```

### Daemon Threads

A "daemon thread" is an execution thread that is not worth keeping around when the main thread ends. "Not worth keeping" means that the daemon thread will be destroyed after all other non-daemon threads have finished running. It guards all non-daemon threads in the current process. Simply put, a daemon thread will exit along with the main thread, and the main thread's lifecycle is the process's lifecycle. If you don't understand, take a look at the simple code below.

```Python
import time
from threading import Thread


def display(content):
    while True:
        print(content, end='', flush=True)
        time.sleep(0.1)


def main():
    Thread(target=display, args=('Ping', )).start()
    Thread(target=display, args=('Pong', )).start()


if __name__ == '__main__':
    main()
```

> **Note**: In the code above, we set the `flush` parameter of the `print` function to `True`. If `flush` is `False` and `print` does not output a newline, each printed content is placed in the operating system's output buffer until the buffer is full, at which point it is flushed. This is a setting made by the operating system to reduce I/O interrupts and improve CPU utilization. To make the code produce intuitive interaction, we set the `flush` parameter to `True` to force flushing the output buffer with each print.

The code above will never stop when run, because both child threads have infinite loops, unless you manually interrupt the execution. However, if you set the `daemon` parameter to `True` when creating the thread objects, these two threads become daemon threads. Then, when other threads end, even if there is an infinite loop, the two daemon threads will exit and stop executing, as shown below.

```Python
import time
from threading import Thread


def display(content):
    while True:
        print(content, end='', flush=True)
        time.sleep(0.1)


def main():
    Thread(target=display, args=('Ping', ), daemon=True).start()
    Thread(target=display, args=('Pong', ), daemon=True).start()
    time.sleep(5)


if __name__ == '__main__':
    main()
```

In the code above, we added `time.sleep(5)` to the main thread to make it sleep for 5 seconds. During this time, the daemon threads outputting `Ping` and `Pong` continue to run. After the main thread ends (5 seconds later), these two daemon threads are destroyed and stop running.

> **Thinking**: If you remove `daemon=True` on line 12 of the above code, how would the code execute? Interested readers can try it and see if the actual results match your expectations.

### Resource Contention

When writing multi-threaded code, it is inevitable to encounter situations where multiple threads compete for the same resource (object). Without a reasonable mechanism to protect the contended resource, unexpected situations can occur. The following code creates `100` threads to transfer money to the same bank account (initial balance is `0` yuan), with each thread transferring `1` yuan. Under normal circumstances, the final balance of our bank account should be `100` yuan, but running the code below does not yield the expected `100` yuan result.

```Python
import time

from concurrent.futures import ThreadPoolExecutor


class Account(object):
    """Bank account"""

    def __init__(self):
        self.balance = 0.0

    def deposit(self, money):
        """Deposit money"""
        new_balance = self.balance + money
        time.sleep(0.01)
        self.balance = new_balance


def main():
    """Main function"""
    account = Account()
    with ThreadPoolExecutor(max_workers=16) as pool:
        for _ in range(100):
            pool.submit(account.deposit, 1)
    print(account.balance)


if __name__ == '__main__':
    main()
```

The `Account` class above represents a bank account, and its `deposit` method represents depositing money. The parameter `money` represents the deposit amount. The method uses `time.sleep` to simulate the time needed to process the deposit. We start `100` threads to transfer money to one account using a thread pool, but the code above does not produce the expected result of `100`. This is a data inconsistency problem that can occur when multiple threads compete for a resource. Note line `14` of the code. When multiple threads execute this line, they perform the deposit operation on the same balance, causing a "lost update" phenomenon — the result of a previous modification is overwritten by a subsequent modification, so the correct result is not obtained.

To solve this problem, we can use a locking mechanism to protect the critical code that operates on data. Python's standard library `threading` module provides `Lock` and `RLock` classes to support locking. We won't delve into the differences here, but recommend using `RLock` directly. Next, we add a lock object to the bank account to solve the "lost update" problem during deposit, as shown below.

```Python
import time

from concurrent.futures import ThreadPoolExecutor
from threading import RLock


class Account(object):
    """Bank account"""

    def __init__(self):
        self.balance = 0.0
        self.lock = RLock()

    def deposit(self, money):
        # Acquire the lock
        self.lock.acquire()
        try:
            new_balance = self.balance + money
            time.sleep(0.01)
            self.balance = new_balance
        finally:
            # Release the lock
            self.lock.release()


def main():
    """Main function"""
    account = Account()
    with ThreadPoolExecutor(max_workers=16) as pool:
        for _ in range(100):
            pool.submit(account.deposit, 1)
    print(account.balance)


if __name__ == '__main__':
    main()
```

In the code above, acquiring and releasing the lock can also be done using context syntax, which makes the code simpler and more elegant. This is the approach we recommend.

```Python
import time

from concurrent.futures import ThreadPoolExecutor
from threading import RLock


class Account(object):
    """Bank account"""

    def __init__(self):
        self.balance = 0.0
        self.lock = RLock()

    def deposit(self, money):
        # Acquire and release the lock via context syntax
        with self.lock:
            new_balance = self.balance + money
            time.sleep(0.01)
            self.balance = new_balance


def main():
    """Main function"""
    account = Account()
    with ThreadPoolExecutor(max_workers=16) as pool:
        for _ in range(100):
            pool.submit(account.deposit, 1)
    print(account.balance)


if __name__ == '__main__':
    main()
```

> **Thinking**: Modify the code above to have 5 threads depositing money and 5 threads withdrawing money from the bank account. When the account balance is insufficient, the withdrawal threads should wait for the deposit threads to deposit money before attempting to withdraw. This requires knowledge of thread scheduling. You can research the `Condition` class in the `threading` module to see if it can accomplish this task.

### The GIL Problem

If you run Python programs using the official Python interpreter (commonly called CPython), you cannot achieve CPU utilization close to 400% (for a 4-core CPU) or 800% (for an 8-core CPU) through multi-threading. This is because CPython is subject to the GIL (Global Interpreter Lock) when executing code. Specifically, before CPython executes any code, the corresponding thread must first acquire the GIL. After executing every 100 (bytecode) instructions, CPython makes the thread that acquired the GIL voluntarily release it, so that other threads have a chance to execute. Due to the GIL, no matter how many CPU cores you have, the Python code we write never truly executes in parallel.

The GIL is a historical legacy issue in the design of the official Python interpreter. To solve this problem and allow multi-threading to leverage multi-core CPUs, a new Python interpreter without the GIL needs to be implemented. According to the official statement, this issue will be resolved when Python 4.0 is released. Let's wait and see. For now, when using CPython, if you want to fully leverage multi-core CPUs, you can consider using multi-processing. Since each process corresponds to a separate Python interpreter, each process has its own independent GIL, thus bypassing the GIL restriction. In the next chapter, we will introduce multi-processing相关知识 and compare the code and execution effects of multi-threading and multi-processing.
