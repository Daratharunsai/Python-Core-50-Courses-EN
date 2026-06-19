## Lesson 27: Working with PDF Files in Python

PDF stands for Portable Document Format, and such files typically use `.pdf` as their extension. In daily development work, the most common tasks are reading text content from PDFs and generating PDF documents from existing content.

### Extracting Text from PDF

In Python, you can use a third-party library called `PyPDF2` to read PDF files. You can install it using the following command.

```Bash
pip install PyPDF2
```

`PyPDF2` cannot extract images, charts, or other media from PDF documents, but it can extract text and return it as a Python string.

```Python
import PyPDF2

reader = PyPDF2.PdfReader('test.pdf')
for page in reader.pages:
    print(page.extract_text())
```

> **Note**: The PDF file "test.pdf" used in the code above, as well as the PDF files needed in the code below, can also be obtained via the Baidu Cloud Drive link below. Link: https://pan.baidu.com/s/1rQujl5RQn9R7PadB2Z5g_g Extraction code: e7b4.

Of course, `PyPDF2` cannot extract text from all types of PDF documents. As far as I know, there is no particularly good solution to this problem, especially when extracting Chinese text. There are many articles online about extracting text from PDF. I recommend reading the article [Three Great Tools to Help Python Extract PDF Document Information](https://cloud.tencent.com/developer/article/1395339) for more information.

To extract text from PDF files, you can also directly use third-party command-line tools. The specific approach is as follows.

```Bash
pip install pdfminer.six
pdf2text.py test.pdf
```

### Rotating and Overlaying Pages

In the code above, we read a PDF document by creating a `PdfFileReader` object. The `getPage` method of this object can obtain a specified page of the PDF document and return a `PageObject` object. Through the `rotateClockwise` and `rotateCounterClockwise` methods of the `PageObject` object, you can rotate the page clockwise and counterclockwise. Through the `addBlankPage` method of the `PageObject` object, you can add a new blank page. The code is as follows.

```Python
reader = PyPDF2.PdfReader('XGBoost.pdf')
writer = PyPDF2.PdfWriter()

for no, page in enumerate(reader.pages):
    if no % 2 == 0:
        new_page = page.rotate(-90)
    else:
        new_page = page.rotate(90)
    writer.add_page(new_page)

with open('temp.pdf', 'wb') as file_obj:
    writer.write(file_obj)
```

### Encrypting PDF Files

Using the `PdfFileWrite` object in `PyPDF2`, you can encrypt PDF documents. If you need to set a unified access password for a series of PDF documents, using a Python program to handle it would be very convenient.

```Python
import PyPDF2

reader = PyPDF2.PdfReader('XGBoost.pdf')
writer = PyPDF2.PdfWriter()

for page in reader.pages:
    writer.add_page(page)
    
writer.encrypt('foobared')

with open('temp.pdf', 'wb') as file_obj:
    writer.write(file_obj)
```

### Batch Adding Watermarks

The `PageObject` mentioned above also has a method called `mergePage` that can overlay two PDF pages. Through this operation, we can easily implement the function of adding watermarks to PDF files. For example, to add a watermark to the "XGBoost.pdf" file above, we can first prepare a PDF file that provides the watermark page, then read out the `PageObject` containing the watermark, then loop through each page of the "XGBoost.pdf" file, get the `PageObject` object, and then use the `mergePage` method to merge the watermark page with the original page. The code is as follows.

```Python
reader1 = PyPDF2.PdfReader('XGBoost.pdf')
reader2 = PyPDF2.PdfReader('watermark.pdf')
writer = PyPDF2.PdfWriter()
watermark_page = reader2.pages[0]

for page in reader1.pages:
    page.merge_page(watermark_page)
    writer.add_page(page)

with open('temp.pdf', 'wb') as file_obj:
    writer.write(file_obj)
```

If you want, you can also use different watermarks for odd and even pages. You can think about how to do this yourself.

### Creating PDF Files

Creating PDF documents requires the third-party library `reportlab`. The installation method is as follows.

```Bash
pip install reportlab
```

Below is an example to demonstrate the usage of `reportlab`.

```Python
from reportlab.lib.pagesizes import A4
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont
from reportlab.pdfgen import canvas

pdf_canvas = canvas.Canvas('resources/demo.pdf', pagesize=A4)
width, height = A4

# Draw image
image = canvas.ImageReader('resources/guido.jpg')
pdf_canvas.drawImage(image, 20, height - 395, 250, 375)

# Show current page
pdf_canvas.showPage()

# Register font files
pdfmetrics.registerFont(TTFont('Font1', 'resources/fonts/Vera.ttf'))
pdfmetrics.registerFont(TTFont('Font2', 'resources/fonts/Qinggua Stone.ttf'))

# Write text
pdf_canvas.setFont('Font2', 40)
pdf_canvas.setFillColorRGB(0.9, 0.5, 0.3, 1)
pdf_canvas.drawString(width // 2 - 120, height // 2, 'Hello, World!')
pdf_canvas.setFont('Font1', 40)
pdf_canvas.setFillColorRGB(0, 1, 0, 0.5)
pdf_canvas.rotate(18)
pdf_canvas.drawString(250, 250, 'hello, world!')

# Save
pdf_canvas.save()
```

If you don't fully understand the code above, it's okay. When you really need to create PDF documents with Python, you can study the `reportlab` [official documentation](https://www.reportlab.com/docs/reportlab-userguide.pdf) thoroughly.

> **Note**: The images and fonts used in the code above can also be obtained via the Baidu Cloud Drive link below. Link: https://pan.baidu.com/s/1rQujl5RQn9R7PadB2Z5g_g Extraction code: e7b4.

### Brief Summary

After learning the above content, I believe you already know how to use Python code to handle tasks like merging multiple PDF files. Go ahead and try it yourself!
