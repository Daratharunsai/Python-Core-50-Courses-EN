## Lesson 38: Scraping Dynamic Content

According to the Global Internet Accessibility Audit Report released by authoritative organizations, about three-quarters of the world's websites have their content, or part of it, dynamically generated through JavaScript. This means that when you "view page source" in the browser window, you cannot find this content in the HTML code. Consequently, the data scraping methods we used before cannot work properly. There are basically two solutions to this problem: one is to obtain the data interface that provides dynamic content, which is also suitable for scraping data from mobile apps; the other is to use the automated testing tool Selenium to run a browser and obtain the rendered dynamic content. For the first approach, we can use the browser's "Developer Tools" or more professional packet capture tools (such as Charles, Fiddler, Wireshark, etc.) to obtain the data interface. The subsequent operations are the same as those for obtaining data from the "360 Images" website explained in the previous chapter, so we will not repeat them here. In this chapter, we will focus on how to use the automated testing tool Selenium to obtain dynamic website content.

### Introduction to Selenium

Selenium is an automated testing tool that can be used to drive a browser to perform specific actions, ultimately helping crawler developers obtain dynamic web content. Simply put, as long as we can see the content in the browser window, we can obtain it using Selenium. For websites that use JavaScript dynamic rendering technology, Selenium will be an important choice. Below, we will use Chrome browser as an example to explain the usage of Selenium. You need to install Chrome browser and download its driver first. The Chrome browser driver can be downloaded from the [ChromeDriver official website](https://chromedriver.chromium.org/downloads). The driver version must correspond to the browser version. If there is no exact matching version, choose the version with the closest version number.

<img src="https://github.com/jackfrued/mypic/raw/master/20220310134558.png" style="zoom: 35%">

### Using Selenium

We can first install Selenium via `pip` with the following command.

```Shell
pip install selenium
```

#### Loading a Page

Next, we use the following code to drive Chrome browser to open Baidu.

```Python
from selenium import webdriver

# Create a Chrome browser object
browser = webdriver.Chrome()
# Load the specified page
browser.get('https://www.baidu.com/')
```

If you don't want to use Chrome, you can modify the above code to control other browsers by simply creating the corresponding browser object (such as Firefox, Safari, etc.). Running the above program, if you see an error like the one below, it means we have not added the Chrome browser driver to the PATH environment variable, nor have we specified the location of the Chrome browser driver in the program.

```Shell
selenium.common.exceptions.WebDriverException: Message: 'chromedriver' executable needs to be in PATH. Please see https://sites.google.com/a/chromium.org/chromedriver/home
```

There are three ways to solve this problem:

1. Place the downloaded ChromeDriver into an existing PATH environment variable directory. It is recommended to put it in the same directory as the Python interpreter, because we already added the Python interpreter path to the PATH environment variable when installing Python.

2. Place ChromeDriver into the `bin` folder of the project's virtual environment (the corresponding directory on Windows is `Scripts`), so that ChromeDriver is in the same location as the Python interpreter in the virtual environment and can definitely be found.

3. Modify the above code by configuring the `Service` object through the `service` parameter when creating the Chrome object, and specifying the location of ChromeDriver via the `executable_path` parameter of the `Service` object, as shown below:

    ```Python
    from selenium import webdriver
    from selenium.webdriver.chrome.service import Service
    
    browser = webdriver.Chrome(service=Service(executable_path='venv/bin/chromedriver'))
    browser.get('https://www.baidu.com/')
    ```

#### Finding Elements and Simulating User Actions

Next, we can try to simulate entering a search keyword in the text box on the Baidu homepage and clicking the "Baidu" button. After the page finishes loading, we can use the `find_element` and `find_elements` methods of the `Chrome` object to get page elements. Selenium supports multiple ways to obtain elements, including: CSS selectors, XPath, element names (tag names), element IDs, class names, etc. The former can get a single page element (`WebElement` object), while the latter can get a list of multiple elements. After obtaining a `WebElement` object, you can use `send_keys` to simulate user input and `click` to simulate a user click, as shown in the code below.

```Python
from selenium import webdriver
from selenium.webdriver.common.by import By

browser = webdriver.Chrome()
browser.get('https://www.baidu.com/')
# Get the element by its ID
kw_input = browser.find_element(By.ID, 'kw')
# Simulate user input
kw_input.send_keys('Python')
# Get the element by CSS selector
su_button = browser.find_element(By.CSS_SELECTOR, '#su')
# Simulate user click
su_button.click()
```

To execute a series of actions, such as simulating a drag operation, you can create an `ActionChains` object. Interested readers can explore this on their own.

#### Implicit Waits and Explicit Waits

There is another detail you need to know: elements on a web page may be dynamically generated. When we use the `find_element` or `find_elements` methods to retrieve them, they may not have finished rendering yet, which will raise a `NoSuchElementException` error. To solve this problem, we can use implicit waits by setting a wait time to allow the browser to finish rendering the page elements. Additionally, we can use explicit waits by creating a `WebDriverWait` object, setting the wait time and conditions. When the conditions are not met, we can wait and then attempt subsequent operations. The specific code is shown below.

```Python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support import expected_conditions
from selenium.webdriver.support.wait import WebDriverWait

browser = webdriver.Chrome()
# Set browser window size
browser.set_window_size(1200, 800)
browser.get('https://www.baidu.com/')
# Set implicit wait to 10 seconds
browser.implicitly_wait(10)
kw_input = browser.find_element(By.ID, 'kw')
kw_input.send_keys('Python')
su_button = browser.find_element(By.CSS_SELECTOR, '#su')
su_button.click()
# Create an explicit wait object
wait_obj = WebDriverWait(browser, 10)
# Set the wait condition (wait for the search results div to appear)
wait_obj.until(
    expected_conditions.presence_of_element_located(
        (By.CSS_SELECTOR, '#content_left')
    )
)
# Take a screenshot
browser.get_screenshot_as_file('python_result.png')
```

The wait condition set above, `presence_of_element_located`, means waiting for the specified element to appear. The following table lists commonly used wait conditions and their meanings.

| Wait Condition                               | Meaning                                    |
| -------------------------------------------- | ------------------------------------------ |
| `title_is / title_contains`                  | Title is the specified content / Title contains the specified content |
| `visibility_of`                              | Element is visible                         |
| `presence_of_element_located`                | Located element has finished loading       |
| `visibility_of_element_located`              | Located element becomes visible            |
| `invisibility_of_element_located`            | Located element becomes invisible          |
| `presence_of_all_elements_located`           | All located elements have finished loading |
| `text_to_be_present_in_element`              | Element contains the specified text        |
| `text_to_be_present_in_element_value`        | Element's `value` attribute contains the specified text |
| `frame_to_be_available_and_switch_to_it`     | Load and switch to the specified iframe    |
| `element_to_be_clickable`                    | Element is clickable                       |
| `element_to_be_selected`                     | Element is selected                        |
| `element_located_to_be_selected`             | Located element is selected                |
| `alert_is_present`                           | An Alert dialog appears                    |

#### Executing JavaScript Code

For pages that use waterfall loading, if you want to load more content in the browser window, you can execute JavaScript code using the browser object's `execute_scripts` method. For some advanced scraping operations, similar operations may also be needed. If your crawler code requires JavaScript support, it is recommended to gain a proper understanding of JavaScript first, especially BOM and DOM operations in JavaScript. We can add the following code before taking a screenshot in the code above, which uses JavaScript to scroll the page to the bottom.

```Python
# Execute JavaScript code
browser.execute_script('document.documentElement.scrollTop = document.documentElement.scrollHeight')
```

#### Bypassing Selenium Anti-Scraping

Some websites have specifically set up anti-scraping measures against Selenium. This is because, in a browser driven by Selenium, the `webdriver` property shown in the console has a value of `true`. To bypass this check, you can modify it to `undefined` by executing JavaScript code before loading the page.

<img src="https://github.com/jackfrued/mypic/raw/master/20220310154246.png" style="zoom:50%">

Additionally, we can hide the "Chrome is being controlled by automated test software" message on the browser window. The complete code is as follows.

```Python
# Create Chrome options object
options = webdriver.ChromeOptions()
# Add experimental options
options.add_experimental_option('excludeSwitches', ['enable-automation'])
options.add_experimental_option('useAutomationExtension', False)
# Create Chrome browser object with options
browser = webdriver.Chrome(options=options)
# Execute Chrome DevTools Protocol command (run specified JavaScript code when loading page)
browser.execute_cdp_cmd(
    'Page.addScriptToEvaluateOnNewDocument',
    {'source': 'Object.defineProperty(navigator, "webdriver", {get: () => undefined})'}
)
browser.set_window_size(1200, 800)
browser.get('https://www.baidu.com/')
```

#### Headless Browser

In many cases, when scraping data, we don't need to see the browser window. As long as we have the Chrome browser and its corresponding driver, our crawler can run. If you don't want to see the browser window, you can set it to use a headless browser as shown below.

```Python
options = webdriver.ChromeOptions()
options.add_argument('--headless')
browser = webdriver.Chrome(options=options)
```

### API Reference

There is much more to know about Selenium, so we won't go into every detail here. Below, we list some commonly used properties and methods of the browser object and the `WebElement` object. For more details, you can refer to the [Chinese translation of the Selenium official documentation](https://selenium-python-zh.readthedocs.io/en/latest/index.html).

#### Browser Object

Table 1. Common Properties

| Property Name           | Description                                        |
| ----------------------- | -------------------------------------------------- |
| `current_url`           | URL of the current page                            |
| `current_window_handle` | Handle of the current window                       |
| `name`                  | Name of the browser                                |
| `orientation`           | Current device orientation (landscape, portrait)   |
| `page_source`           | Source code of the current page (including dynamic content) |
| `title`                 | Title of the current page                          |
| `window_handles`        | Handles of all windows opened by the browser       |

Table 2. Common Methods

| Method Name                             | Description                                      |
| --------------------------------------- | ------------------------------------------------ |
| `back` / `forward`                      | Navigate back/forward in browser history         |
| `close` / `quit`                        | Close current browser window / Quit browser instance |
| `get`                                   | Load a page with the specified URL in the browser |
| `maximize_window`                       | Maximize the browser window                      |
| `refresh`                               | Refresh the current page                         |
| `set_page_load_timeout`                 | Set page load timeout                            |
| `set_script_timeout`                    | Set JavaScript execution timeout                 |
| `implicit_wait`                         | Set wait time for element to be found or command to complete |
| `get_cookie` / `get_cookies`            | Get a specific cookie / Get all cookies          |
| `add_cookie`                            | Add cookie information                           |
| `delete_cookie` / `delete_all_cookies`  | Delete a specific cookie / Delete all cookies    |
| `find_element` / `find_elements`        | Find a single element / Find a list of elements  |

#### WebElement Object

Table 1. WebElement Common Properties

| Property Name | Description              |
| ------------- | ------------------------ |
| `location`    | Position of the element  |
| `size`        | Size of the element      |
| `text`        | Text content of the element |
| `id`          | ID of the element        |
| `tag_name`    | Tag name of the element  |

Table 2. Common Methods

| Method Name                        | Description                                      |
| ---------------------------------- | ------------------------------------------------ |
| `clear`                            | Clear the content of a text field or text area   |
| `click`                            | Click the element                                |
| `get_attribute`                    | Get the attribute value of the element           |
| `is_displayed`                     | Determine if the element is visible to the user  |
| `is_enabled`                       | Determine if the element is enabled              |
| `is_selected`                      | Determine if the element (radio/checkbox) is selected |
| `send_keys`                        | Simulate typing text                             |
| `submit`                           | Submit a form                                    |
| `value_of_css_property`            | Get the specified CSS property value             |
| `find_element` / `find_elements`  | Get a single child element / Get a list of child elements |
| `screenshot`                       | Take a snapshot of the element                   |

### Simple Example

The following example demonstrates how to use Selenium to search and download images from the "360 Images" website.

```Python
import os
import time
from concurrent.futures import ThreadPoolExecutor

import requests
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys

DOWNLOAD_PATH = 'images/'


def download_picture(picture_url: str):
    """
    Download and save a picture
    :param picture_url: URL of the picture
    """
    filename = picture_url[picture_url.rfind('/') + 1:]
    resp = requests.get(picture_url)
    with open(os.path.join(DOWNLOAD_PATH, filename), 'wb') as file:
        file.write(resp.content)


if not os.path.exists(DOWNLOAD_PATH):
    os.makedirs(DOWNLOAD_PATH)
browser = webdriver.Chrome()
browser.get('https://image.so.com/z?ch=beauty')
browser.implicitly_wait(10)
kw_input = browser.find_element(By.CSS_SELECTOR, 'input[name=q]')
kw_input.send_keys('苍老师')
kw_input.send_keys(Keys.ENTER)
for _ in range(10):
    browser.execute_script(
        'document.documentElement.scrollTop = document.documentElement.scrollHeight'
    )
    time.sleep(1)
imgs = browser.find_elements(By.CSS_SELECTOR, 'div.waterfall img')
with ThreadPoolExecutor(max_workers=32) as pool:
    for img in imgs:
        pic_url = img.get_attribute('src')
        pool.submit(download_picture, pic_url)
```

Run the above code and check whether the specified directory contains images downloaded based on the searched keyword.
