## Lesson 32: Fetching Web Data with Python

Web data collection is an area where the Python language excels. As we mentioned in the previous lesson, programs that implement web data collection are commonly called web crawlers or spider programs. Even in the era of big data, data remains a pain point and weakness for small and medium-sized enterprises. Some data needs to be obtained through open or paid data interfaces, while other industry data and competitor data must be obtained through web data collection. Regardless of the method used to obtain web data resources, Python is an excellent choice because its standard library and third-party libraries provide good support for web data collection.

### The requests Library

To fetch web data using Python, we recommend using a third-party library called `requests`, which we have actually used in previous lessons. According to its official website, `requests` is built on top of the Python standard library, simplifying the operation of accessing network resources via HTTP or HTTPS. As we mentioned earlier, HTTP is a request-response protocol. When we enter a correct [URL](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_is_a_URL) (often called a web address) in the browser and press Enter, we send an HTTP request to a [Web server](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_is_a_web_server) on the network. After receiving the request, the server returns an HTTP response to us. In Chrome, open "Developer Tools" from the menu and switch to the "Network" tab to see what HTTP requests and responses look like, as shown below.

![](http://localhost/mypic/20210822093434.png)

With the `requests` library, we can make Python programs act like browsers, sending requests to web servers and receiving responses from which we can extract the desired data. The web pages presented to us by browsers are written in [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML). The browser acts as an interpreter for HTML, and the content we see on web pages is contained within HTML tags. After obtaining the HTML code, we can extract content from the attributes or bodies of the tags. The following example demonstrates how to fetch the HTML code of a web page. Using the `get` function from the `requests` library, we obtain the homepage code of Sohu.

```Python
import requests

resp = requests.get('https://www.sohu.com/')
if resp.status_code == 200:
    print(resp.text)
```

> **Note**: In the code above, the variable `resp` is a `Response` object (a type encapsulated by the `requests` library). The `status_code` attribute of this object gives the response status code, and the `text` attribute helps us get the HTML code of the page.

Since the `text` attribute of the `Response` object is a string, we can use the regular expression knowledge we learned earlier to extract news titles and links from the page's HTML code, as shown below.

```Python
import re

import requests

pattern = re.compile(r'<a.*?href="(.*?)".*?title="(.*?)".*?>')
resp = requests.get('https://www.sohu.com/')
if resp.status_code == 200:
    all_matches = pattern.findall(resp.text)
    for href, title in all_matches:
        print(href)
        print(title)
```

Besides text content, we can also use the `requests` library to fetch binary resources via URLs. The following example demonstrates how to fetch the Baidu logo and save it to a local file named `baidu.png`. You can right-click the Baidu logo on Baidu's homepage and select "Copy image address" from the context menu to get the image's URL.

```Python
import requests

resp = requests.get('https://www.baidu.com/img/PCtm_d9c8750bed0b3c7d089fa7d55720d6cf.png')
with open('baidu.png', 'wb') as file:
    file.write(resp.content)
```

> **Note**: The `content` attribute of the `Response` object provides the binary data of the server's response.

The `requests` library is very easy to use and quite powerful and comprehensive. We will explore its specifics gradually as we use it. To unlock more knowledge about the `requests` library, you can read its [official documentation](https://docs.python-requests.org/en/latest/).

### Writing Crawler Code

Next, we will use "Douban Movie" as an example to demonstrate how to write crawler code. Following the method above, we first use `requests` to get the HTML code of the page, then treat the entire code as a long string, and use regex capture groups to extract the content we need from the string. The following code demonstrates how to get the names of the top 250 movies from [Douban Movie](https://movie.douban.com/). The page structure and corresponding code for [Douban Movie Top 250](https://movie.douban.com/top250) are shown below. Each page displays 25 movies, so to get the Top 250 data, we need to access 10 pages. The corresponding URL is <https://movie.douban.com/top250?start=xxx>, where `xxx` is `0` for the first page, and if `xxx` is `100`, we can access the fifth page. For simplicity, we only fetch the movie titles and ratings.

![](http://localhost/mypic/20210822093447.png)

```Python
import random
import re
import time

import requests

for page in range(1, 11):
    resp = requests.get(
        url=f'https://movie.douban.com/top250?start={(page - 1) * 25}',
        # If the User-Agent in the HTTP request header is not set, Douban will detect that it is not a browser and block our request.
        # Set the User-Agent value through the headers parameter of the get function. The specific value can be found in the browser's developer tools.
        # When using a crawler to access most websites, disguising the crawler as a browser request is a very important step.
        headers={'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_6) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/92.0.4515.159 Safari/537.36'}
    )
    # Use regex to get span tags whose class attribute is "title" and whose tag body does not start with &, then extract the tag content with capture groups
    pattern1 = re.compile(r'<span class="title">([^&]*?)</span>')
    titles = pattern1.findall(resp.text)
    # Use regex to get span tags whose class attribute is "rating_num" and extract the tag content with capture groups
    pattern2 = re.compile(r'<span class="rating_num".*?>(.*?)</span>')
    ranks = pattern2.findall(resp.text)
    # Use zip to combine the two lists, then loop through all movie titles and ratings
    for title, rank in zip(titles, ranks):
        print(title, rank)
    # Randomly sleep for 1-5 seconds to avoid crawling pages too frequently
    time.sleep(random.random() * 4 + 1)
```

> **Note**: By analyzing Douban's robots protocol, we found that Douban does not refuse Baidu's crawler to fetch its data. Therefore, we can also disguise our crawler as Baidu's crawler by modifying the `headers` parameter of the `get` function to: `headers={'User-Agent': 'BaiduSpider'}`.

### Using IP Proxies

Making the crawler program hide its identity is quite important when writing crawler programs. Many websites are averse to crawlers because they consume a lot of network bandwidth and generate a lot of invalid traffic. To hide your identity, you usually need to use **commercial IP proxies** (such as Mogu Proxy, Sesame Proxy, Fast Proxy, etc.), so that the target website cannot obtain the real IP address of the crawler program and thus cannot simply block the crawler based on IP address.

Below, we use [Mogu Proxy](http://www.moguproxy.com/) as an example to explain how to use commercial IP proxies. First, you need to register an account on that website. After registering, you can [purchase](http://www.moguproxy.com/buy) the corresponding plan to obtain commercial IP proxies. For commercial use, we recommend purchasing the unlimited plan, so you can get enough proxy IP addresses as needed. For learning purposes, you can purchase a time-based plan or decide based on your own needs. Mogu Proxy provides two ways to access proxies: API private proxy and HTTP tunnel proxy. The former obtains the proxy server address by requesting Mogu Proxy's API interface, while the latter uses a unified entry point (the domain name provided by Mogu Proxy) for access.

<img src="http://localhost/mypic/20210829080647.png" width="75%">

Below, we take HTTP tunnel proxy as an example to explain how to access IP proxies. You can also directly refer to the code provided on the Mogu Proxy official website to set up a proxy for the crawler.

```Python
import requests

APP_KEY = 'Wnp******************************XFx'
PROXY_HOST = 'secondtransfer.moguproxy.com:9001'

for page in range(1, 11):
    resp = requests.get(
        url=f'https://movie.douban.com/top250?start={(page - 1) * 25}',
        # Need to set proxy authentication in the HTTP request headers
        headers={
            'Proxy-Authorization': f'Basic {APP_KEY}',
            'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_6) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/92.0.4515.159 Safari/537.36',
            'Accept-Language': 'zh-CN,zh;q=0.8,en-US;q=0.6,en;q=0.4'
        },
        # Set the proxy server
        proxies={
            'http': f'http://{PROXY_HOST}',
            'https': f'https://{PROXY_HOST}'
        },
        verify=False
    )
    pattern1 = re.compile(r'<span class="title">([^&]*?)</span>')
    titles = pattern1.findall(resp.text)
    pattern2 = re.compile(r'<span class="rating_num".*?>(.*?)</span>')
    ranks = pattern2.findall(resp.text)
    for title, rank in zip(titles, ranks):
        print(title, rank)
```

> **Note**: The code above needs to modify `APP_KEY` to the `Appkey` value corresponding to the order you created. This value can be viewed in the user center under user orders. Mogu Proxy provides free trials for API proxy and HTTP tunnel proxy, but the trial proxy connection rate is not guaranteed. It is recommended to purchase a proxy service within your budget to experience it.
>
> **Additional note**: Mogu Proxy has ceased its services. You can use other commercial proxies following the method described above.

### Brief Summary

Python can really do a lot of things. In terms of web data collection alone, Python is almost unmatched. A large number of companies and individuals use Python to obtain the data they need from the web, and this may also be part of your daily work in the future. Additionally, although extracting content from web pages using regular expressions is feasible, writing a regex that meets the requirements is not easy, especially for beginners. In the next lesson, we will introduce two other methods for extracting data from pages. Although they may not be as performant as regular expressions, they reduce the complexity of coding, and we believe you will like them.
