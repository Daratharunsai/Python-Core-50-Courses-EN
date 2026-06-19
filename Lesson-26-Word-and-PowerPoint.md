## Lesson 26: Working with Word and PowerPoint in Python

In daily work, there are many simple repetitive tasks that can actually be handed over to Python programs, such as batch generating many Word files or PowerPoint files based on template files. Word is a word processing program developed by Microsoft. I believe everyone is familiar with it. Many formal documents in daily office work are written and edited using Word. The current Word file extension is generally `.docx`. PowerPoint is a presentation program developed by Microsoft. It is a member of Microsoft's Office suite and is widely used by business professionals, teachers, students, and other groups. It is often referred to as "slides." In Python, you can use a third-party library called `python-docx` to operate Word, and a third-party library called `python-pptx` to generate PowerPoint.

### Working with Word Documents

We can first install the `python-docx` third-party library using the following command.

```bash
pip install python-docx
```

According to the [official documentation](https://python-docx.readthedocs.io/en/latest/), we can use the following code to generate a simple Word document.

```Python
from docx import Document
from docx.shared import Cm, Pt

from docx.document import Document as Doc

# Create a Doc object representing a Word document
document = Document()  # type: Doc
# Add a main title
document.add_heading('Happy Learning Python', 0)
# Add a paragraph
p = document.add_paragraph('Python is a very popular programming language, it is')
run = p.add_run('simple')
run.bold = True
run.font.size = Pt(18)
p.add_run(' and ')
run = p.add_run('elegant')
run.font.size = Pt(18)
run.underline = True
p.add_run('. ')

# Add a level 1 heading
document.add_heading('Heading, level 1', level=1)
# Add a styled paragraph
document.add_paragraph('Intense quote', style='Intense Quote')
# Add an unordered list
document.add_paragraph(
    'first item in unordered list', style='List Bullet'
)
document.add_paragraph(
    'second item in ordered list', style='List Bullet'
)
# Add an ordered list
document.add_paragraph(
    'first item in ordered list', style='List Number'
)
document.add_paragraph(
    'second item in ordered list', style='List Number'
)

# Add an image (note that the path and image must exist)
document.add_picture('resources/guido.jpg', width=Cm(5.2))

# Add a section break
document.add_section()

records = (
    ('Luo Hao', 'Male', '1995-5-5'),
    ('Sun Meili', 'Female', '1992-2-2')
)
# Add a table
table = document.add_table(rows=1, cols=3)
table.style = 'Dark List'
hdr_cells = table.rows[0].cells
hdr_cells[0].text = 'Name'
hdr_cells[1].text = 'Gender'
hdr_cells[2].text = 'Date of Birth'
# Add rows to the table
for name, sex, birthday in records:
    row_cells = table.add_row().cells
    row_cells[0].text = name
    row_cells[1].text = sex
    row_cells[2].text = birthday

# Add a page break
document.add_page_break()

# Save the document
document.save('demo.docx')
```

> **Note**: The comment `# type: Doc` on line 7 of the code above is used to get code completion hints in PyCharm. Because if the specific data type of the object is not clear, PyCharm cannot provide code completion hints for the `Doc` object in subsequent code.

After executing the above code, open the generated Word document, and the effect is shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820002742.png" alt="Word Document Example 1" width="40%">&nbsp;&nbsp;<img src="https://github.com/jackfrued/mypic/raw/master/20210820002843.png" alt="Word Document Example 2" width="40%">

For an existing Word file, we can iterate through all its paragraphs and get the corresponding content using the following code.

```Python
from docx import Document
from docx.document import Document as Doc

doc = Document('resources/Certificate of Resignation.docx')  # type: Doc
for no, p in enumerate(doc.paragraphs):
    print(no, p.text)
```

> **Note**: If you need the Word file used in the code above, you can obtain it via the Baidu Cloud Drive link below. Link: https://pan.baidu.com/s/1rQujl5RQn9R7PadB2Z5g_g Extraction code: e7b4.

The read content is as follows.

```
0 
1 Certificate of Resignation
2 
3 This is to certify that Wang Dachui, ID number: 100200199512120001, worked in our company's Development department as a Java Development Engineer from August 7, 2018 to June 28, 2020, with no negative performance during employment. Due to personal reasons, the employment contract was terminated as of June 28, 2020. All financial expenses have been settled, and relevant procedures for termination of labor relations have been completed. There are no labor disputes between the two parties.
4 
5 This is hereby certified!
6 
7 
8 Company Name (Seal): Chengdu Fengcheche Technology Co., Ltd.
9    			June 28, 2020
```

At this point, I believe many readers have already thought that we can make the above certificate of resignation into a template file, replacing information such as name, ID number, start and end dates with placeholders. By replacing these placeholders, we can write corresponding information based on actual needs, thus batch-generating Word documents.

Following this idea, we first edit a certificate of resignation template file, as shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820004223.png" alt="Certificate of Resignation Template" width="75%" style="border:1px solid black"/>

Next, we read this file, replace the placeholders with real information, and generate a new Word document, as shown below.

```Python
from docx import Document
from docx.document import Document as Doc

# Store real information in a list of dictionaries
employees = [
    {
        'name': 'Luo Hao',
        'id': '100200198011280001',
        'sdate': 'March 1, 2008',
        'edate': 'February 29, 2012',
        'department': 'Product R&D',
        'position': 'Architect',
        'company': 'Chengdu Huawei Technologies Co., Ltd.'
    },
    {
        'name': 'Wang Dachui',
        'id': '510210199012125566',
        'sdate': 'January 1, 2019',
        'edate': 'April 30, 2021',
        'department': 'Product R&D',
        'position': 'Python Development Engineer',
        'company': 'Chengdu Gudao Technology Co., Ltd.'
    },
    {
        'name': 'Li Yuanfang',
        'id': '2102101995103221599',
        'sdate': 'May 10, 2020',
        'edate': 'March 5, 2021',
        'department': 'Product R&D',
        'position': 'Java Development Engineer',
        'company': 'Tongcheng Enterprise Management Group Co., Ltd.'
    },
]
# Loop through the list to batch generate Word documents
for emp_dict in employees:
    # Read the certificate of resignation template file
    doc = Document('resources/Certificate of Resignation Template.docx')  # type: Doc
    # Loop through all paragraphs to find placeholders
    for p in doc.paragraphs:
        if '{' not in p.text:
            continue
        # Cannot directly modify paragraph content, otherwise styles will be lost
        # So we need to iterate through the elements in the paragraph and perform find and replace
        for run in p.runs:
            if '{' not in run.text:
                continue
            # Replace placeholders with actual content
            start, end = run.text.find('{'), run.text.find('}')
            key, place_holder = run.text[start + 1:end], run.text[start:end + 1]
            run.text = run.text.replace(place_holder, emp_dict[key])
    # Save a Word document for each person
    doc.save(f'{emp_dict["name"]} Certificate of Resignation.docx')
```

After executing the above code, three Word documents will be generated in the current path, as shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820004825.png" alt="Generated Word Documents" width="50%">

### Generating PowerPoint

First, we need to install the third-party library called `python-pptx`, using the following command.

```Bash
pip install python-pptx
```

Since the practical application scenarios for operating PowerPoint with Python are not very common, I will not elaborate here. Interested readers can read the `python-pptx` [official documentation](https://python-pptx.readthedocs.io/en/latest/) on their own. Below is just a piece of code from the official documentation.

```Python
from pptx import Presentation

# Create a presentation object
pres = Presentation()

# Select a layout and add a slide
title_slide_layout = pres.slide_layouts[0]
slide = pres.slides.add_slide(title_slide_layout)
# Get the title and subtitle placeholders
title = slide.shapes.title
subtitle = slide.placeholders[1]
# Edit the title and subtitle
title.text = "Welcome to Python"
subtitle.text = "Life is short, I use Python"

# Select a layout and add a slide
bullet_slide_layout = pres.slide_layouts[1]
slide = pres.slides.add_slide(bullet_slide_layout)
# Get all shapes on the page
shapes = slide.shapes
# Get the title and body
title_shape = shapes.title
body_shape = shapes.placeholders[1]
# Edit the title
title_shape.text = 'Introduction'
# Edit the body content
tf = body_shape.text_frame
tf.text = 'History of Python'
# Add a level 1 paragraph
p = tf.add_paragraph()
p.text = 'X\'max 1989'
p.level = 1
# Add a level 2 paragraph
p = tf.add_paragraph()
p.text = 'Guido began to write interpreter for Python.'
p.level = 2

# Save the presentation
pres.save('test.pptx')
```

After running the above code, the generated PowerPoint file is shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210820010306.png" alt="Generated PowerPoint Slide" width="75%" />

### Brief Summary

Using Python programs to solve office automation problems is really cool. It can free us from tedious and boring work. Writing this kind of code is about doing something once and reaping the benefits forever. Even if the process of writing code is not very pleasant, using these code should be very enjoyable.
