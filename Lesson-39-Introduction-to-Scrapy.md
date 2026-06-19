## Lesson 39: Introduction to Scrapy

After writing many crawler programs, you'll find that each time you write one, you need to implement page fetching, page parsing, crawler scheduling, exception handling, and anti-scraping countermeasures from scratch. A lot of this work is simply tedious repetition. So, is there any way to improve the efficiency of writing crawler code? The answer is yes—by using a crawler framework. Among all crawler frameworks, Scrapy is arguably the most popular and powerful.

### Scrapy Overview

Scrapy is a very popular web crawling framework based on Python. It can be used to crawl websites and extract structured data from pages. The image below shows the basic architecture of Scrapy, including the main components and the system's data processing flow (indicated by the red arrows with numbers in the diagram).

![](https://github.com/jackfrued/mypic/raw/master/20210824003638.png)

#### Scrapy Components

Let's first talk about the components in Scrapy.

1. Scrapy Engine: Controls the entire data processing flow of the system.
2. Scheduler: The scheduler accepts requests from the engine, enqueues them in order, and returns them to the engine when requested.
3. Downloader: The main responsibility of the downloader is to fetch web pages and return their content to the Spiders.
4. Spiders: Spiders are user-defined classes used to parse web pages and extract specific URLs. Each spider can handle a domain name or a group of domain names. Simply put, they are modules used to define the crawling and parsing rules for specific websites.
5. Item Pipeline: The main responsibility of the pipeline is to process the data items extracted by the spiders from web pages. Its primary tasks are cleaning, validating, and storing data. When a page is parsed by a spider, it is sent to the pipeline and processed through a specific sequence of steps. Each pipeline component is a Python class that receives data items and executes methods to process them, while also determining whether to continue to the next step in the pipeline or discard the item entirely. Common tasks performed by pipelines include: cleaning HTML data, validating parsed data (checking if items contain necessary fields), checking for duplicates (discarding if duplicate), and storing parsed data in a database (relational or NoSQL).
6. Middlewares: Middlewares are a hook framework between the engine and other components, primarily used to provide custom code to extend Scrapy's functionality. This includes downloader middlewares and spider middlewares.

#### Data Processing Flow

The entire data processing flow of Scrapy is controlled by the engine. The typical operation flow includes the following steps:

1. The engine asks the spider which website to process and has the spider give it the first URL to process.

2. The engine tells the scheduler to place the URL to be processed into the queue.

3. The engine gets the next page to crawl from the scheduler.

4. The scheduler returns the next URL to crawl to the engine, which sends it to the downloader via the downloader middleware.

5. After the web page is downloaded by the downloader, the response content is sent back to the engine via the downloader middleware; if the download fails, the engine notifies the scheduler to record the URL for a later retry.

6. The engine receives the response from the downloader and sends it to the spider for processing via the spider middleware.

7. The spider processes the response and returns the scraped data items, along with any new URLs to follow, to the engine.

8. The engine sends the scraped data items to the pipeline and sends the new URLs to the scheduler to be placed in the queue.

Steps 2 through 8 above are repeated until there are no more URLs to request in the scheduler, at which point the crawler stops.

### Installing and Using Scrapy

You can use Python's package manager `pip` to install Scrapy.

```Shell
pip install scrapy
```

Use the `scrapy` command in the terminal to create a project named `demo`.

```Bash
scrapy startproject demo
```

The project directory structure is shown below.

```Shell
demo
|____ demo
|________ spiders
|____________ __init__.py
|________ __init__.py
|________ items.py
|________ middlewares.py
|________ pipelines.py
|________ settings.py
|____ scrapy.cfg
```

Switch to the `demo` directory and use the following command to create a spider named `douban`.

```Bash
scrapy genspider douban movie.douban.com
```

#### A Simple Example

Next, let's implement a crawler that scrapes the titles, ratings, and taglines of the top 250 movies from Douban Movies.

1. Define fields in the `Item` class in `items.py`. These fields are used to store data for subsequent operations.

   ```Python
   import scrapy


   class DoubanItem(scrapy.Item):
       title = scrapy.Field()
       score = scrapy.Field()
       motto = scrapy.Field()
   ```

2. Modify the file named `douban.py` in the `spiders` folder. This is the core of the spider program, and we need to add code for parsing pages. Here, we can obtain movie information by parsing the `Response` object. The code is as follows.

   ```Python
   import scrapy
   from scrapy import Selector, Request
   from scrapy.http import HtmlResponse

   from demo.items import MovieItem


   class DoubanSpider(scrapy.Spider):
       name = 'douban'
       allowed_domains = ['movie.douban.com']
       start_urls = ['https://movie.douban.com/top250?start=0&filter=']

       def parse(self, response: HtmlResponse):
           sel = Selector(response)
           movie_items = sel.css('#content > div > div.article > ol > li')
           for movie_sel in movie_items:
               item = MovieItem()
               item['title'] = movie_sel.css('.title::text').extract_first()
               item['score'] = movie_sel.css('.rating_num::text').extract_first()
               item['motto'] = movie_sel.css('.inq::text').extract_first()
               yield item
   ```
   From the above code, it's easy to see that we can use CSS selectors for page parsing. Of course, if you prefer, you can also use XPath or regular expressions for page parsing, with the corresponding methods being `xpath` and `re`.

   If you also need to generate subsequent crawl requests, you can use `yield` to produce a `Request` object. The `Request` object has two very important properties: `url`, which represents the address to request; and `callback`, which represents the callback function to execute after receiving the response. We can slightly modify the above code.

   ```Python
   import scrapy
   from scrapy import Selector, Request
   from scrapy.http import HtmlResponse

   from demo.items import MovieItem


   class DoubanSpider(scrapy.Spider):
       name = 'douban'
       allowed_domains = ['movie.douban.com']
       start_urls = ['https://movie.douban.com/top250?start=0&filter=']

       def parse(self, response: HtmlResponse):
           sel = Selector(response)
           movie_items = sel.css('#content > div > div.article > ol > li')
           for movie_sel in movie_items:
               item = MovieItem()
               item['title'] = movie_sel.css('.title::text').extract_first()
               item['score'] = movie_sel.css('.rating_num::text').extract_first()
               item['motto'] = movie_sel.css('.inq::text').extract_first()
               yield item

           hrefs = sel.css('#content > div > div.article > div.paginator > a::attr("href")')
           for href in hrefs:
               full_url = response.urljoin(href.extract())
               yield Request(url=full_url)
   ```

   At this point, we can already run the crawler using the following command.

   ```Shell
   scrapy crawl movie
   ```

   You can see the scraped data in the console. If you want to save this data to a file, you can specify the filename using the `-o` parameter. Scrapy supports exporting scraped data to formats such as JSON, CSV, and XML.

   ```Shell
   scrapy crawl moive -o result.json
   ```

   Have you noticed that the JSON file obtained by running the crawler contains `275` records? That's because the homepage was scraped repeatedly. To fix this, you can slightly adjust the above code. Instead of parsing and extracting URLs for new pages in the `parse` method, you can prepare the URLs for the pages to be scraped in advance using the `start_requests` method. The adjusted code is as follows.

   ```Python
   import scrapy
   from scrapy import Selector, Request
   from scrapy.http import HtmlResponse

   from demo.items import MovieItem


   class DoubanSpider(scrapy.Spider):
       name = 'douban'
       allowed_domains = ['movie.douban.com']

       def start_requests(self):
           for page in range(10):
               yield Request(url=f'https://movie.douban.com/top250?start={page * 25}')

       def parse(self, response: HtmlResponse):
           sel = Selector(response)
           movie_items = sel.css('#content > div > div.article > ol > li')
           for movie_sel in movie_items:
               item = MovieItem()
               item['title'] = movie_sel.css('.title::text').extract_first()
               item['score'] = movie_sel.css('.rating_num::text').extract_first()
               item['motto'] = movie_sel.css('.inq::text').extract_first()
               yield item
   ```

3. If you want to persist the scraped data, you can handle the `Item` objects generated by the spider in the data pipeline. For example, we can use the `openpyxl` library mentioned earlier to write data to an Excel file. The code is as follows.

   ```Python
   import openpyxl

   from demo.items import MovieItem


   class MovieItemPipeline:

       def __init__(self):
           self.wb = openpyxl.Workbook()
           self.sheet = self.wb.active
           self.sheet.title = 'Top250'
           self.sheet.append(('Name', 'Rating', 'Tagline'))

       def process_item(self, item: MovieItem, spider):
           self.sheet.append((item['title'], item['score'], item['motto']))
           return item

       def close_spider(self, spider):
           self.wb.save('douban_movie_data.xlsx')
   ```

   The `process_item` and `close_spider` methods above are both callback methods (hook functions). Simply put, they are methods automatically called by the Scrapy framework. When a spider generates an `Item` object and sends it to the engine, the engine passes the `Item` object to the pipeline. At that point, the configured pipeline's `process_item` method is executed, allowing us to obtain data and perform data persistence operations. The other method, `close_spider`, is automatically executed just before the crawler finishes running. In the code above, we save the Excel file at this point. This code should be easy to understand.

   In summary, the data pipeline can help us with the following operations:

   - Clean HTML data and validate scraped data.
   - Discard duplicate or unnecessary content.
   - Persist the scraped results.

4. Modify the `settings.py` file to configure the project. The main configurations to modify are as follows.

   ```Python
   # User browser agent
   USER_AGENT = 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_6) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/92.0.4515.159 Safari/537.36'

   # Concurrent request count
   CONCURRENT_REQUESTS = 4

   # Download delay
   DOWNLOAD_DELAY = 3
   # Randomize download delay
   RANDOMIZE_DOWNLOAD_DELAY = True

   # Whether to obey robots.txt
   ROBOTSTXT_OBEY = True

   # Configure data pipeline
   ITEM_PIPELINES = {
      'demo.pipelines.MovieItemPipeline': 300,
   }
   ```

   > **Note**: The `ITEM_PIPELINES` option in the configuration file above is a dictionary that can configure multiple data processing pipelines. The number after each represents the execution priority; smaller numbers are executed first.
