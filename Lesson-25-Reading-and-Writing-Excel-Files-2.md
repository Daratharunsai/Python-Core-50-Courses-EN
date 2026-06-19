## Lesson 25: Reading and Writing Excel Files with Python - Part 2

### Introduction to Excel

Excel is a spreadsheet software developed by Microsoft for Windows and macOS operating systems. With its intuitive interface, excellent calculation capabilities, and chart tools, along with successful marketing, Excel has always been the most popular data processing software for personal computers. Of course, Excel has many competitors, such as Google Sheets, LibreOffice Calc, Numbers, etc. These competitors can basically be compatible with Excel, at least being able to read and write newer versions of Excel files, but these are not the focus of our discussion. Mastering how to operate Excel files with Python programs can make daily office automation work easier and more enjoyable, and in many commercial projects, importing and exporting Excel files are particularly common features.

In this chapter, we continue to explain how to perform Excel file operations based on another third-party library `openpyxl`. First, we need to install it.

```Bash
pip install openpyxl
```

The advantage of `openpyxl` is that when we open an Excel file, we can both read and write it, and its ease of operation is superior to `xlwt` and `xlrd`. In addition, if you need to do style editing and formula calculations, using `openpyxl` is much simpler than the method we explained in the previous chapter. Moreover, `openpyxl` also supports pivot tables and inserting charts, making it very powerful. One thing to emphasize again is that `openpyxl` does not support operating Excel files from before Office 2007.

### Reading Excel Files

For example, there is an Excel file named "Alibaba 2020 Stock Data.xlsx" in the current folder. If you want to read and display its content, you can use the following code.

```Python
import datetime

import openpyxl

# Load a workbook ---> Workbook
wb = openpyxl.load_workbook('Alibaba 2020 Stock Data.xlsx')
# Get sheet names
print(wb.sheetnames)
# Get worksheet ---> Worksheet
sheet = wb.worksheets[0]
# Get cell range
print(sheet.dimensions)
# Get number of rows and columns
print(sheet.max_row, sheet.max_column)

# Get the value of a specified cell
print(sheet.cell(3, 3).value)
print(sheet['C3'].value)
print(sheet['G255'].value)

# Get multiple cells (nested tuple)
print(sheet['A2:C5'])

# Read all cell data
for row_ch in range(2, sheet.max_row + 1):
    for col_ch in 'ABCDEFG':
        value = sheet[f'{col_ch}{row_ch}'].value
        if type(value) == datetime.datetime:
            print(value.strftime('%Y-%m-%d'), end='\t')
        elif type(value) == int:
            print(f'{value:<10d}', end='\t')
        elif type(value) == float:
            print(f'{value:.4f}', end='\t')
        else:
            print(value, end='\t')
    print()
```

> **Note**: The Excel file "Alibaba 2020 Stock Data.xlsx" used in the code above can be obtained via the Baidu Cloud Drive link below. Link: https://pan.baidu.com/s/1rQujl5RQn9R7PadB2Z5g_g Extraction code: e7b4.

One thing to remind everyone: `openpyxl` has two ways to get a specified cell. One is through the `cell` method. Note that the row and column indices of this method both start from `1`, which is to accommodate people accustomed to using Excel. The other is through index operation, by specifying the cell coordinates, such as `C3`, `G255`, you can also get the corresponding cell, and then get the cell value through the `value` attribute of the cell object. From the code above, I believe you have also noticed that you can get multiple cells through slice operations like `sheet['A2:C5']` or `sheet['A2':'C5']`. This operation will return nested tuples, equivalent to getting multiple rows and columns.

### Writing Excel Files

Now let's use `openpyxl` to perform Excel write operations.

```Python
import random

import openpyxl

# Step 1: Create a Workbook
wb = openpyxl.Workbook()

# Step 2: Add a Worksheet
sheet = wb.active
sheet.title = 'Final Grades'

titles = ('Name', 'Chinese', 'Math', 'English')
for col_index, title in enumerate(titles):
    sheet.cell(1, col_index + 1, title)

names = ('Guan Yu', 'Zhang Fei', 'Zhao Yun', 'Ma Chao', 'Huang Zhong')
for row_index, name in enumerate(names):
    sheet.cell(row_index + 2, 1, name)
    for col_index in range(2, 5):
        sheet.cell(row_index + 2, col_index, random.randrange(50, 101))

# Step 4: Save the workbook
wb.save('Exam Results.xlsx')
```

#### Adjusting Styles and Formula Calculations

When using `openpyxl` to operate Excel, if you need to adjust cell styles, you can directly operate through the properties of the cell object (`Cell` object). The properties of the cell object include font (`font`), alignment (`alignment`), border (`border`), etc. For specifics, please refer to the `openpyxl` [official documentation](https://openpyxl.readthedocs.io/en/stable/index.html). When using `openpyxl` for formula calculations, you can follow the exact same way as in Excel. The specific code is as follows.

```Python
import openpyxl
from openpyxl.styles import Font, Alignment, Border, Side

# Alignment
alignment = Alignment(horizontal='center', vertical='center')
# Border line
side = Side(color='ff7f50', style='mediumDashed')

wb = openpyxl.load_workbook('Exam Results.xlsx')
sheet = wb.worksheets[0]

# Adjust row height and column width
sheet.row_dimensions[1].height = 30
sheet.column_dimensions['E'].width = 120

sheet['E1'] = 'Average'
# Set font
sheet.cell(1, 5).font = Font(size=18, bold=True, color='ff1493', name='KaiTi')
# Set alignment
sheet.cell(1, 5).alignment = alignment
# Set cell border
sheet.cell(1, 5).border = Border(left=side, top=side, right=side, bottom=side)
for i in range(2, 7):
    # Formula to calculate each student's average
    sheet[f'E{i}'] = f'=average(B{i}:D{i})'
    sheet.cell(i, 5).font = Font(size=12, color='4169e1', italic=True)
    sheet.cell(i, 5).alignment = alignment

wb.save('Exam Results.xlsx')
```

### Generating Statistical Charts

Through the `openpyxl` library, you can directly insert statistical charts into Excel. The specific approach is roughly the same as inserting charts in Excel. We can create a chart object of a specified type, and then configure the chart through the object's properties. Of course, the most important thing is to bind data to the chart, i.e., what the horizontal axis represents, what the vertical axis represents, and what the specific values are. Finally, the chart object can be added to the sheet. The specific code is as follows.

```Python
from openpyxl import Workbook
from openpyxl.chart import BarChart, Reference

wb = Workbook(write_only=True)
sheet = wb.create_sheet()

rows = [
    ('Category', 'Sales Group A', 'Sales Group B'),
    ('Phones', 40, 30),
    ('Tablets', 50, 60),
    ('Laptops', 80, 70),
    ('Peripherals', 20, 10),
]

# Add rows to the sheet
for row in rows:
    sheet.append(row)

# Create chart object
chart = BarChart()
chart.type = 'col'
chart.style = 10
# Set chart title
chart.title = 'Sales Statistics'
# Set chart vertical axis title
chart.y_axis.title = 'Sales Volume'
# Set chart horizontal axis title
chart.x_axis.title = 'Product Category'
# Set data range
data = Reference(sheet, min_col=2, min_row=1, max_row=5, max_col=3)
# Set category range
cats = Reference(sheet, min_col=1, min_row=2, max_row=5)
# Add data to chart
chart.add_data(data, titles_from_data=True)
# Set categories for chart
chart.set_categories(cats)
chart.shape = 4
# Add chart to specified cell in the sheet
sheet.add_chart(chart, 'A10')

wb.save('demo.xlsx')
```

After running the above code, open the generated Excel file, and the effect is shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210819235009.png" alt="Sales Statistics Chart" width="75%">

### Brief Summary

Mastering the method of operating Excel files with Python programs can solve many tedious spreadsheet processing tasks in daily office work. The most common tasks include merging multiple Excel files with the same data format into one file, and extracting specified data from multiple Excel files or sheets. If the data volume is large or the data processing method is complex, we still recommend using the `pandas` library, one of the Python data analysis tools.
