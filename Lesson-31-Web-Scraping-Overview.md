## Lesson 31: Web Scraping Overview

A crawler, also often called a web spider, is a robot program (automated script) that automatically browses websites and retrieves needed information according to certain rules. It is widely used in internet search engines and data collection. Anyone who has used the internet and browsers knows that web pages contain not only text for users to read but also hyperlinks. Web crawlers continuously discover addresses of other pages on the web through these hyperlinks and persistently collect data. Because of this, the process of web data collection resembles a crawler or spider roaming the web, hence the name crawler or web spider.

### Application Areas of Crawlers

In an ideal world, all ICPs (Internet Content Providers) would provide API interfaces for their websites to share data that other programs are allowed to access, eliminating the need for crawlers altogether. Well-known domestic e-commerce platforms (such as Taobao, JD.com, etc.) and social platforms (such as Weibo, WeChat, etc.) all provide their own API interfaces. However, these API interfaces usually impose restrictions on the data that can be crawled and the frequency of crawling. For most companies, timely acquisition of industry data and competitor data is one of the important aspects of business survival, yet data is an inherent weakness for most enterprises. In this case, using crawlers appropriately to obtain data and extract commercially valuable information becomes crucial for these businesses.

The application areas of crawlers are actually very broad. Below we list some of them. Interested readers can explore the related content on their own.

1. Search engines
2. News aggregation
3. Social applications
4. Public opinion monitoring
5. Industry data

### Legality of Crawlers

People often say, "If you write crawlers well, you might eat prison meals." So, is programming a crawler illegal? We can interpret this from the following perspectives:

1. The field of web crawlers is still in its pioneering stage. Although the internet world has established certain moral codes through its own rules—namely the Robots protocol (full name: "Web Crawler Exclusion Standard")—the legal aspects are still being established and improved. In other words, this area is currently in a gray zone.
2. "What is not prohibited by law is permitted." If a crawler, like a browser, only retrieves front-end display data (public information on web pages) rather than private sensitive information from the website backend, there is less concern about legal constraints, because the development speed of the big data industry chain far exceeds the perfection of the law.
3. When crawling a website, you should limit your crawler to comply with the Robots protocol and control the speed at which the crawler fetches data. When using the data, you must respect the website's intellectual property rights (since the Web 2.0 era, although much of the data on the web is provided by users, website platforms have invested operational costs; when users register and publish content, the platform usually obtains ownership, usage rights, and distribution rights over the data). Violating these rules can lead to a high probability of losing in court.
4. It is necessary to appropriately hide your identity when writing crawler programs, and it is best not to be proven by the other party that your crawler has damaged their property (such as servers).
5. Do not open source or display your crawler code on public networks (such as code hosting platforms), as these actions can often cause unnecessary trouble.

#### Robots Protocol

Most websites define a `robots.txt` file. This is a gentleman's agreement, not a rule that all crawlers must follow. Below, we use Taobao's [`robots.txt`](http://www.taobao.com/robots.txt) file as an example to see what restrictions Taobao imposes on crawlers.

```
User-agent: Baiduspider
Disallow: /

User-agent: baiduspider
Disallow: /
```

From the file above, it can be seen that Taobao prohibits Baidu's crawler from crawling any of its resources. Therefore, when you search for "Taobao" on Baidu, the search result will display: "Due to the restriction instructions in the site's `robots.txt` file (limiting search engine crawling), the system cannot provide a description of the page's content." Baidu, as a search engine, at least ostensibly complies with Taobao's `robots.txt` protocol, so users cannot find Taobao's internal product information through Baidu search.

Figure 1. Baidu search results for Taobao

![](http://localhost/mypic/20210824004320.png)

Below is the [`robots.txt`](https://www.douban.com/robots.txt) file from Douban. You can interpret it yourself to see what restrictions it imposes.

```
User-agent: *
Disallow: /subject_search
Disallow: /amazon_search
Disallow: /search
Disallow: /group/search
Disallow: /event/search
Disallow: /celebrities/search
Disallow: /location/drama/search
Disallow: /forum/
Disallow: /new_subject
Disallow: /service/iframe
Disallow: /j/
Disallow: /link2/
Disallow: /recommend/
Disallow: /doubanapp/card
Disallow: /update/topic/
Disallow: /share/
Allow: /ads.txt
Sitemap: https://www.douban.com/sitemap_index.xml
Sitemap: https://www.douban.com/sitemap_updated_index.xml
# Crawl-delay: 5

User-agent: Wandoujia Spider
Disallow: /

User-agent: Mediapartners-Google
Disallow: /subject_search
Disallow: /amazon_search
Disallow: /search
Disallow: /group/search
Disallow: /event/search
Disallow: /celebrities/search
Disallow: /location/drama/search
Disallow: /j/
```

### Hypertext Transfer Protocol (HTTP)

Before we start explaining crawlers, let's briefly review the Hypertext Transfer Protocol (HTTP). The content we see on web pages is usually the result of the browser executing HTML (Hypertext Markup Language), and HTTP is the protocol for transmitting HTML data. Like many other application-level protocols, HTTP is built on top of TCP (Transmission Control Protocol). It uses the reliable transmission service provided by TCP to achieve data exchange in web applications. According to Wikipedia, the original purpose of designing HTTP was to provide a method for publishing and receiving [HTML](https://en.wikipedia.org/wiki/HTML) pages. In other words, this protocol is the carrier of data transmitted between browsers and web servers. For detailed information about HTTP and its current development status, you can read articles such as ["HTTP Protocol Introduction"](http://www.ruanyifeng.com/blog/2016/08/http.html), ["Internet Protocol Introduction"](http://www.ruanyifeng.com/blog/2012/05/internet_protocol_suite_part_i.html), and ["Illustrated HTTPS Protocol"](http://www.ruanyifeng.com/blog/2014/09/illustration-ssl.html).

The image below shows HTTP request and response packets (protocol data) captured using the open-source protocol analysis tool Ethereal (the predecessor of WireShark) while I was working at the Sichuan Provincial Key Laboratory of Network Communication Technology. Since Ethereal captures data passing through the network adapter, the protocol data from the physical link layer to the application layer can be clearly seen.

Figure 2. HTTP Request

![http-request](http://localhost/mypic/20210824003915.png)

An HTTP request usually consists of four parts: the request line, request headers, an empty line, and the message body. If there is no data to send to the server, the message body is not necessary. The request line contains the request method (GET, POST, etc., as shown in the table below), the resource path, and the protocol version. The request headers consist of several key-value pairs, containing information such as the browser, encoding method, preferred language, and caching strategy. After the request headers comes the empty line and the message body.

<img src="http://localhost/mypic/20210825002720.PNG" width="65%">

Figure 3. HTTP Response

![http-response](http://localhost/mypic/20210824234158.png)

An HTTP response usually consists of four parts: the response line, response headers, an empty line, and the message body. The message body is the data returned by the server, which could be an HTML page, JSON, binary data, etc. The response line contains the protocol version and the response status code. There are many types of response status codes, with common ones shown in the table below.

<img src="http://localhost/mypic/20210825002802.PNG" width="65%">

#### Related Tools

Below we introduce some auxiliary tools for developing crawler programs. These tools will help you achieve more with less effort.

1. Chrome Developer Tools: The built-in developer tools in the Google Chrome browser. The most commonly used functional modules are:

   - Elements: Used to view or modify HTML element attributes, CSS properties, event listeners, etc. CSS can be modified and displayed instantly, greatly facilitating page debugging.
   - Console: Used to execute one-time code, view JavaScript objects, and view debug log information or exceptions. The console is essentially an interactive environment for executing JavaScript code.
   - Sources: Used to view the page's HTML file source code, JavaScript source code, and CSS source code. Most importantly, it allows debugging JavaScript source code by adding breakpoints and single-step execution.
   - Network: Used for HTTP requests, HTTP responses, and information related to network connections.
   - Application: Used to view browser local storage, background tasks, etc. Local storage mainly includes Cookies, Local Storage, Session Storage, etc.

   ![chrome-developer-tools](http://localhost/mypic/20210824004034.png)

2. Postman: A powerful web debugging and RESTful request tool. Postman helps us simulate requests, easily customize our requests, and view server responses.

   ![postman](http://localhost/mypic/20210824004048.png)

3. HTTPie: A command-line HTTP client.

   Installation:

   ```Bash
   pip install httpie
   ```

   Usage:

   ```Bash
   http --header http --header https://movie.douban.com/
   
   HTTP/1.1 200 OK
   Connection: keep-alive
   Content-Encoding: gzip
   Content-Type: text/html; charset=utf-8
   Date: Tue, 24 Aug 2021 16:48:00 GMT
   Keep-Alive: timeout=30
   Server: dae
   Set-Cookie: bid=58h4BdKC9lM; Expires=Wed, 24-Aug-22 16:48:00 GMT; Domain=.douban.com; Path=/
   Strict-Transport-Security: max-age=15552000
   Transfer-Encoding: chunked
   X-Content-Type-Options: nosniff
   X-DOUBAN-NEWBID: 58h4BdKC9lM
   ```

4. `builtwith` library: A tool for identifying the technologies used by a website.

   Installation:

   ```Bash
   pip install builtwith
   ```

   Usage:

   ```Python
   import ssl
   
   import builtwith
   
   ssl._create_default_https_context = ssl._create_unverified_context
   print(builtwith.parse('http://www.bootcss.com/'))
   ```

5. `python-whois` library: A tool for querying website ownership information.

   Installation:

   ```Bash
   pip3 install python-whois
   ```

   Usage:

   ```Python
   import whois
   
   print(whois.whois('https://www.bootcss.com'))
   ```

### Basic Workflow of a Crawler

A basic crawler is usually divided into three parts: data collection (page downloading), data processing (page parsing), and data storage (persisting useful information). More advanced crawlers use concurrent programming or distributed technology during data collection and processing, which involves schedulers (arranging threads or processes to execute corresponding tasks) and backend management programs (monitoring the crawler's working status and checking data scraping results).

![](http://localhost/mypic/20210824004107.png)

Generally speaking, the workflow of a crawler includes the following steps:

1. Set the crawling target (seed page / starting page) and fetch the web page.
2. When the server is inaccessible, retry downloading the page according to the specified number of retries.
3. Set a user agent or hide the real IP when necessary; otherwise, the page may not be accessible.
4. Perform necessary decoding operations on the fetched page, then extract the required information.
5. Extract link information from the fetched page using some method (such as regular expressions).
6. Further process the links (fetch the page and repeat the above actions).
7. Persist useful information for subsequent processing.
