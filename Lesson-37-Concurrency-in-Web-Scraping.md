## Lesson 37: Concurrency in Web Scraping

In previous lessons, we introduced Python's multithreading, multiprocessing, and asynchronous programming. Through these three approaches, we can achieve concurrent or parallel programming, which can speed up code execution on one hand and provide a better user experience on the other. Web crawlers are典型的 I/O-bound tasks. For I/O-bound tasks, multithreading and asynchronous I/O are both good choices, because when one part of the program is blocked by an I/O operation, other parts of the program can still run, so we don't waste a lot of time waiting and blocking. Below, we will use scraping images from the "[360 Images](https://image.so.com/)" website and saving them locally as an example to demonstrate the differences between single-threaded, multithreaded, and asynchronous I/O crawlers, while also briefly comparing their execution efficiency.

The "360 Images" website uses [Ajax](https://developer.mozilla.org/zh-CN/docs/Web/Guide/AJAX) technology, which is an asynchronous data loading and partial page refresh technique used by many websites. Simply put, the images on the page are obtained asynchronously via JavaScript code that fetches JSON data and dynamically renders it. Furthermore, the entire page uses waterfall loading (scrolling down loads more images). We can find the data interface that provides dynamic content in the browser's "Developer Tools", as shown in the image below. The image information we need is in the JSON data returned by the server.

<img src="https://github.com/jackfrued/mypic/raw/master/20211205221352.png" style="zoom:50%;">

For example, to fetch images from the "Beauty" channel, we can request a URL like the one below, where the parameter `ch` indicates the requested channel, and the parameter value `beauty` after `=` represents the "Beauty" channel. The parameter `sn` is roughly equivalent to the page number, where `0` means the first page (a total of `30` images), `30` means the second page, `60` means the third page, and so on.

```
https://image.so.com/zjl?ch=beauty&sn=0
```

### Single-threaded Version

Download a total of `90` images from the "Beauty" channel using the URL above.

```Python
"""
example04.py - Single-threaded version crawler
"""
import os

import requests


def download_picture(url):
    filename = url[url.rfind('/') + 1:]
    resp = requests.get(url)
    if resp.status_code == 200:
        with open(f'images/beauty/{filename}', 'wb') as file:
            file.write(resp.content)


def main():
    if not os.path.exists('images/beauty'):
        os.makedirs('images/beauty')
    for page in range(3):
        resp = requests.get(f'https://image.so.com/zjl?ch=beauty&sn={page * 30}')
        if resp.status_code == 200:
            pic_dict_list = resp.json()['list']
            for pic_dict in pic_dict_list:
                download_picture(pic_dict['qhimg_url'])

if __name__ == '__main__':
    main()
```

On macOS or Linux systems, we can use the `time` command to check the execution time and CPU utilization of the code above, as shown below.

```Bash
time python3 example04.py 
```

Below is the result of executing the single-threaded crawler code on my computer.

```
python3 example04.py  2.36s user 0.39s system 12% cpu 21.578 total
```

Here we only need to note that the total execution time is `21.578` seconds, and the CPU utilization is `12%`.

### Multithreaded Version

We use the thread pool technology mentioned earlier to modify the above code into a multithreaded version.

```Python
"""
example05.py - Multithreaded version crawler
"""
import os
from concurrent.futures import ThreadPoolExecutor

import requests


def download_picture(url):
    filename = url[url.rfind('/') + 1:]
    resp = requests.get(url)
    if resp.status_code == 200:
        with open(f'images/beauty/{filename}', 'wb') as file:
            file.write(resp.content)


def main():
    if not os.path.exists('images/beauty'):
        os.makedirs('images/beauty')
    with ThreadPoolExecutor(max_workers=16) as pool:
        for page in range(3):
            resp = requests.get(f'https://image.so.com/zjl?ch=beauty&sn={page * 30}')
            if resp.status_code == 200:
                pic_dict_list = resp.json()['list']
                for pic_dict in pic_dict_list:
                    pool.submit(download_picture, pic_dict['qhimg_url'])


if __name__ == '__main__':
    main()
```

Execute the following command.

```Bash
time python3 example05.py
```

The execution result is as follows:

```
python3 example05.py  2.65s user 0.40s system 95% cpu 3.193 total
```

### Asynchronous I/O Version

We use `aiohttp` to modify the above code into an asynchronous I/O version. To implement network resource fetching and file writing operations in an asynchronous I/O manner, we first need to install the third-party libraries `aiohttp` and `aiofile`, as shown below.

```Bash
pip install aiohttp aiofile
```

The usage of `aiohttp` was briefly introduced in previous lessons. The `async_open` function in the `aiofile` module is roughly similar to Python's built-in `open` function, except it supports asynchronous operations. Below is the asynchronous I/O version of the crawler code.

```Python
"""
example06.py - Asynchronous I/O version crawler
"""
import asyncio
import json
import os

import aiofile
import aiohttp


async def download_picture(session, url):
    filename = url[url.rfind('/') + 1:]
    async with session.get(url, ssl=False) as resp:
        if resp.status == 200:
            data = await resp.read()
            async with aiofile.async_open(f'images/beauty/{filename}', 'wb') as file:
                await file.write(data)


async def fetch_json():
    async with aiohttp.ClientSession() as session:
        for page in range(3):
            async with session.get(
                url=f'https://image.so.com/zjl?ch=beauty&sn={page * 30}',
                ssl=False
            ) as resp:
                if resp.status == 200:
                    json_str = await resp.text()
                    result = json.loads(json_str)
                    for pic_dict in result['list']:
                        await download_picture(session, pic_dict['qhimg_url'])


def main():
    if not os.path.exists('images/beauty'):
        os.makedirs('images/beauty')
    loop = asyncio.get_event_loop()
    loop.run_until_complete(fetch_json())
    loop.close()


if __name__ == '__main__':
    main()
```

Execute the following command.

```Bash
time python3 example06.py
```

The execution result is as follows:

```
python3 example06.py  0.82s user 0.21s system 27% cpu 3.782 total
```

### Summary

By comparing the execution results of the three code snippets above, we can draw a conclusion: using multithreading and asynchronous I/O can both improve the performance of crawler programs, because we do not waste time waiting and blocking due to I/O operations. The `time` command results also tell us that the CPU utilization of the single-threaded code is only `12%`, while the multithreaded version reaches as high as `95%`; the execution time of the single-threaded crawler is about `21` seconds, while the multithreaded and asynchronous I/O versions only take about `3` seconds. Additionally, when the runtime difference is not significant, the multithreaded code consumes more CPU resources than the asynchronous I/O code, because thread scheduling and context switching also cost CPU time. At this point, the pros and cons of the three approaches for I/O-bound tasks are clear. Of course, these are just the results from my computer. If the network conditions are not ideal or the target website responds slowly, the advantages of using multithreading and asynchronous I/O will be even more pronounced. Interested readers can experiment on their own.
