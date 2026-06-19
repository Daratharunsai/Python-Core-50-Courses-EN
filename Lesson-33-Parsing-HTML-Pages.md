## Lesson 33: Parsing HTML Pages with Python

In previous lessons, we discussed using the `requests` third-party library to fetch network resources and introduced some front-end basics. Next, we will continue exploring how to parse HTML code and extract useful information from pages. Previously, we tried using regex capture groups to extract page content, but writing a correct regular expression can be quite troublesome. To solve this problem, we need to first understand the structure of HTML pages in depth, and then explore alternative methods for parsing pages.

### Structure of an HTML Page

When you open any website in a browser and select "View Page Source" from the right-click menu, you can see the corresponding HTML code of the page.

![](https://github.com/jackfrued/mypic/raw/master/20210822094218.png)

Line `1` of the code is the document type declaration. Line `2`'s `<html>` tag is the opening tag of the entire page root element, and the last line is the closing tag `</html>`. The `<html>` tag has two child tags: `<head>` and `<body>`. Content placed inside the `<body>` tag is displayed in the browser window and constitutes the main body of the page. Content placed inside the `<head>` tag is not displayed in the browser window but contains important meta-information about the page, commonly referred to as the page header. The general code structure of an HTML page is as follows.

```HTML
<!doctype html>
<html>
    <head>
        <!-- Page meta information, such as character encoding, title, keywords, media queries, etc. -->
    </head>
    <body>
        <!-- Page body, content displayed in the browser window -->
    </body>
</html>
```

Tags, Cascading Style Sheets (CSS), and JavaScript are the three elements that make up an HTML page. Tags carry the content to be displayed, CSS is responsible for rendering the page, and JavaScript controls the interactive behavior of the page. To parse HTML pages, you can use XPath syntax, which was originally a query syntax for XML. It can extract tag content or tag attributes based on the hierarchical structure of HTML tags. Alternatively, you can use CSS selectors to locate page elements, similar to how CSS renders page elements.

### XPath Parsing

XPath is a syntax for finding information in XML (eXtensible Markup Language) documents. XML, like HTML, is a tag-based language that uses tags to carry data. The difference is that XML tags are extensible and customizable, and XML has stricter syntax requirements. XPath uses path expressions to select nodes or node sets in an XML document. The nodes mentioned here include elements, attributes, text, namespaces, processing instructions, comments, root nodes, etc. Below, we use an example to illustrate how to parse a page using XPath.

```XML
<?xml version="1.0" encoding="UTF-8"?>
<bookstore>
    <book>
      <title lang="eng">Harry Potter</title>
      <price>29.99</price>
    </book>
    <book>
      <title lang='zh'>Learning XML</title>
      <price>39.95</price>
    </book>
</bookstore>
```

For the XML file above, we can use the following XPath syntax to get nodes in the document.

| Path Expression | Result |
| --------------- | ------ |
| `/bookstore` | Selects the root element bookstore. **Note**: If the path starts with a forward slash ( / ), this path always represents an absolute path to an element! |
| `//book` | Selects all book child elements, regardless of their position in the document. |
| `//@lang` | Selects all attributes named lang. |
| `/bookstore/book[1]` | Selects the first book element that is a child of bookstore. |
| `/bookstore/book[last()]` | Selects the last book element that is a child of bookstore. |
| `/bookstore/book[last()-1]` | Selects the second-to-last book element that is a child of bookstore. |
| `/bookstore/book[position()<3]` | Selects the first two book elements that are children of the bookstore element. |
| `//title[@lang]` | Selects all title elements that have an attribute named lang. |
| `//title[@lang='eng']` | Selects all title elements that have a lang attribute with a value of eng. |
| `/bookstore/book[price>35.00]` | Selects all book elements of the bookstore element where the price element value is greater than 35.00. |
| `/bookstore/book[price>35.00]/title` | Selects all title elements of the book elements of the bookstore element where the price element value is greater than 35.00. |

XPath also supports wildcards, as shown below.

| Path Expression | Result |
| --------------- | ------ |
| `/bookstore/*` | Selects all child elements of the bookstore element. |
| `//*` | Selects all elements in the document. |
| `//title[@*]` | Selects all title elements that have attributes. |

To select multiple nodes, you can use the following method.

| Path Expression | Result |
| --------------- | ------ |
| `//book/title \| //book/price` | Selects all title and price elements of the book elements. |
| `//title \| //price` | Selects all title and price elements in the document. |
| `/bookstore/book/title \| //price` | Selects all title elements of the book elements belonging to the bookstore element, as well as all price elements in the document. |

> **Note**: The examples above are from the [XPath Tutorial](https://www.w3schools.com/xml/xpath_intro.asp) on the W3Schools website. Interested readers can read the original text on their own.

Of course, if you don't understand or are not familiar with XPath syntax, you can view the XPath syntax of elements in the browser's developer tools as shown below. The image below shows viewing the XPath syntax of a movie title in the Douban movie detail page using Chrome's developer tools.

![](https://github.com/jackfrued/mypic/raw/master/20210822093707.png)

To implement XPath parsing, you need the third-party library `lxml`. You can install `lxml` using the following command.

```Bash
pip install lxml
```

Below, we rewrite the previous code for fetching Douban Movie Top 250 using XPath parsing.

```Python
from lxml import etree
import requests

for page in range(1, 11):
    resp = requests.get(
        url=f'https://movie.douban.com/top250?start={(page - 1) * 25}',
        headers={'User-Agent': 'BaiduSpider'}
    )
    tree = etree.HTML(resp.text)
    # Extract movie titles from the page using XPath syntax
    title_spans = tree.xpath('//*[@id="content"]/div/div[1]/ol/li/div/div[2]/div[1]/a/span[1]')
    # Extract movie ratings from the page using XPath syntax
    rank_spans = tree.xpath('//*[@id="content"]/div/div[1]/ol/li[1]/div/div[2]/div[2]/div/span[2]')
    for title_span, rank_span in zip(title_spans, rank_spans):
        print(title_span.text, rank_span.text)
```

### CSS Selector Parsing

For developers familiar with CSS selectors and JavaScript, obtaining page elements through CSS selectors may be a simpler choice, because JavaScript running in the browser itself can use the `querySelector()` and `querySelectorAll()` methods of the `document` object to get page elements based on CSS selectors. In Python, we can use the third-party libraries `beautifulsoup4` or `pyquery` to do the same thing. Beautiful Soup can be used to parse HTML and XML documents, fix documents with errors such as unclosed tags, and encapsulate data extraction from pages by creating a tree structure in memory for the parsed page. You can install Beautiful Soup using the following command.

```Python
pip install beautifulsoup4
```

Below is the code rewritten using `bs4` to get the names of Douban Movie Top 250 movies.

```Python
import bs4
import requests

for page in range(1, 11):
    resp = requests.get(
        url=f'https://movie.douban.com/top250?start={(page - 1) * 25}',
        headers={'User-Agent': 'BaiduSpider'}
    )
    # Create a BeautifulSoup object
    soup = bs4.BeautifulSoup(resp.text, 'lxml')
    # Extract span tags containing movie titles from the page using CSS selectors
    title_spans = soup.select('div.info > div.hd > a > span:nth-child(1)')
    # Extract span tags containing movie ratings from the page using CSS selectors
    rank_spans = soup.select('div.info > div.bd > div > span.rating_num')
    for title_span, rank_span in zip(title_spans, rank_spans):
        print(title_span.text, rank_span.text)
```

For more knowledge about BeautifulSoup, refer to its [official documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/).

### Brief Summary

Below is a simple comparison of the three parsing methods.

| Parsing Method | Corresponding Module | Speed | Difficulty |
| -------------- | -------------------- | ----- | ---------- |
| Regex Parsing | `re` | Fast | Hard |
| XPath Parsing | `lxml` | Fast | Moderate |
| CSS Selector Parsing | `bs4` or `pyquery` | Uncertain | Easy |
