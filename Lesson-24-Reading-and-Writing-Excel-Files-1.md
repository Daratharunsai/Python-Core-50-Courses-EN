## Lesson 24: Reading and Writing Excel Files with Python - 1

### Excel Introduction

Excel is a spreadsheet software developed by Microsoft for the Windows and macOS operating systems. With its intuitive interface, excellent calculation functions, and chart tools, coupled with successful marketing, Excel has always been the most popular personal computer data processing software. Of course, Excel has many competitors, such as Google Sheets, LibreOffice Calc, Numbers, etc. These competitors can basically be compatible with Excel, at least being able to read and write newer versions of Excel files. Of course, these are not the focus of our discussion. Mastering the use of Python programs to operate Excel files can make daily office automation work easier and more enjoyable. Moreover, in many commercial projects, importing and exporting Excel files are particularly common features.

Python operating Excel requires the support of third-party libraries. To be compatible with versions before Excel 2007, i.e., Excel files in xls format, you can use the third-party libraries xlrd and xlwt, the former for reading Excel files and the latter for writing Excel files. If you are using newer versions of Excel, i.e., operating Excel files in xlsx format, you can use the openpyxl library. Of course, this library can not only operate Excel but also other spreadsheet files based on Office Open XML.

In this lesson, we will first explain operating Excel files based on xlwt and xlrd. You can first use the following command to install these two third-party libraries and the supporting tool module xlutils.

`Bash
pip install xlwt xlrd xlutils
`

### Reading Excel Files

For example, there is an Excel file named "阿里巴巴2020年股票数据.xls" in the current folder. If you want to read and display the content of this file, you can do so with the following code.

`Python
import xlrd

# Use the open_workbook function of the xlrd module to open the specified Excel file and obtain a Book object (workbook)
wb = xlrd.open_workbook('阿里巴巴2020年股票数据.xls')
# Get all sheet names through the Book object's sheet_names method
sheetnames = wb.sheet_names()
print(sheetnames)
# Get the Sheet object (worksheet) by the specified sheet name
sheet = wb.sheet_by_name(sheetnames[0])
# Get the number of rows and columns of the sheet through the Sheet object's nrows and ncols properties
print(sheet.nrows, sheet.ncols)
for row in range(sheet.nrows):
    for col in range(sheet.ncols):
        # Get the specified Cell object (cell) through the Sheet object's cell method
        # Get the value in the cell through the Cell object's value property
        value = sheet.cell(row, col).value
        # Format data for rows other than the first row
        if row > 0:
            # Convert the xldate type in column 1 to a tuple first, then format it as "year-month-day"
            if col == 0:
                # The second parameter of the xldate_as_tuple function only has two values: 0 and 1
                # 0 represents a date based on 1900-01-01, 1 represents a date based on 1904-01-01
                value = xlrd.xldate_as_tuple(value, 0)
                value = f'{value[0]}年{value[1]:>02d}月{value[2]:>02d}日'
            # Process the number type in other columns as a floating point number with two decimal places
            else:
                value = f'{value:.2f}'
        print(value, end='\t')
    print()
# Get the data type of the last cell
# 0 - Empty, 1 - String, 2 - Number, 3 - Date, 4 - Boolean, 5 - Error
last_cell_type = sheet.cell_type(sheet.nrows - 1, sheet.ncols - 1)
print(last_cell_type)
# Get the values of the first row (list)
print(sheet.row_values(0))
# Get data for a specified column range in a specified row (list)
# The first parameter represents the row index, the second and third parameters represent the start (inclusive) and end (exclusive) column indices
print(sheet.row_slice(3, 0, 5))
`

> **Tip**: The Excel file "阿里巴巴2020年股票数据.xls" used in the above code can be obtained through the Baidu Cloud Drive address below. Link:https://pan.baidu.com/s/1rQujl5RQn9R7PadB2Z5g_g Extraction code:e7b4.

I believe through the above code, you have learned how to read an Excel file. If you want to know more about the xlrd module, you can read its [official documentation](https://xlrd.readthedocs.io/en/latest/).

### Writing Excel Files

Writing Excel files can be done through the Workbook class of the xlwt module to create a workbook object, the dd_sheet method of the workbook object to add a worksheet, the write method of the worksheet object to write data to a specified cell, and finally the save method of the workbook object to write the workbook to a specified file or memory. The following code implements the operation of writing the exam scores of 5 students in 3 subjects to an Excel file.

`Python
import random

import xlwt

student_names = ['关羽', '张飞', '赵云', '马超', '黄忠']
scores = [[random.randrange(50, 101) for _ in range(3)] for _ in range(5)]
# Create a workbook object (Workbook)
wb = xlwt.Workbook()
# Create a worksheet object (Worksheet)
sheet = wb.add_sheet('一年级二班')
# Add header data
titles = ('姓名', '语文', '数学', '英语')
for index, title in enumerate(titles):
    sheet.write(0, index, title)
# Write student names and exam scores to cells
for row in range(len(scores)):
    sheet.write(row + 1, 0, student_names[row])
    for col in range(len(scores[row])):
        sheet.write(row + 1, col + 1, scores[row][col])
# Save the Excel workbook
wb.save('考试成绩表.xls')
`

#### Adjusting Cell Styles

When writing Excel files, we can also set styles for cells, mainly including Font, Alignment, Border, and Background settings. xlwt encapsulates corresponding classes to support each of these settings. To set cell styles, you first need to create an XFStyle object, and then set the font, alignment, border, etc. through the properties of this object. For example, in the above example, if you want to change the background color of the header cells to yellow, you can do it as follows.

`Python
header_style = xlwt.XFStyle()
pattern = xlwt.Pattern()
pattern.pattern = xlwt.Pattern.SOLID_PATTERN
# 0 - Black, 1 - White, 2 - Red, 3 - Green, 4 - Blue, 5 - Yellow, 6 - Pink, 7 - Cyan
pattern.pattern_fore_colour = 5
header_style.pattern = pattern
titles = ('姓名', '语文', '数学', '英语')
for index, title in enumerate(titles):
    sheet.write(0, index, title, header_style)
`

If you want to set a specified font for the header, you can use the Font class and add the following code.

`Python
font = xlwt.Font()
# Font name
font.name = '华文楷体'
# Font size (20 is the base unit, 18 means 18px)
font.height = 20 * 18
# Whether to use bold
font.bold = True
# Whether to use italic
font.italic = False
# Font color
font.colour_index = 1
header_style.font = font
`

> **Note**: The font name specified in the above code (ont.name) should be a font available on the local system. For example, on my computer, there is a font named "华文楷体".

If you want the header to be vertically centered, you can use the following code to set it.

`Python
align = xlwt.Alignment()
# Vertical alignment
align.vert = xlwt.Alignment.VERT_CENTER
# Horizontal alignment
align.horz = xlwt.Alignment.HORZ_CENTER
header_style.alignment = align
`

If you want to add a yellow dashed border to the header, you can use the following code to set it.

`Python
borders = xlwt.Borders()
props = (
    ('top', 'top_colour'), ('right', 'right_colour'),
    ('bottom', 'bottom_colour'), ('left', 'left_colour')
)
# Set border styles and colors for all four directions through a loop
for position, color in props:
    # Use the setattr built-in function to dynamically assign values to the specified property of the object
    setattr(borders, position, xlwt.Borders.DASHED)
    setattr(borders, color, 5)
header_style.borders = borders
`

To adjust the cell width (column width) and header height (row height), you can follow the code below.

`Python
# Set row height to 40px
sheet.row(0).set_style(xlwt.easyxf(f'font:height {20 * 40}'))
titles = ('姓名', '语文', '数学', '英语')
for index, title in enumerate(titles):
    # Set column width to 200px
    sheet.col(index).width = 20 * 200
    # Set the cell data and style
    sheet.write(0, index, title, header_style)
`

#### Formula Calculation

For the "阿里巴巴2020年股票数据.xls" file opened earlier, if you want to calculate the average of the full year closing price (Close field) and the sum of the full year trading volume (Volume field), you can use Excel's formula calculation. We can first use xlrd to read the Excel file, then use the copy function provided by the xlutils third-party library to convert the read Excel file into a Workbook object for write operations. When calling the write method, you can write a Formula object to the cell.

The code for implementing formula calculation is as follows.

`Python
import xlrd
import xlwt
from xlutils.copy import copy

wb_for_read = xlrd.open_workbook('阿里巴巴2020年股票数据.xls')
sheet1 = wb_for_read.sheet_by_index(0)
nrows, ncols = sheet1.nrows, sheet1.ncols
wb_for_write = copy(wb_for_read)
sheet2 = wb_for_write.get_sheet(0)
sheet2.write(nrows, 4, xlwt.Formula(f'average(E2:E{nrows})'))
sheet2.write(nrows, 6, xlwt.Formula(f'sum(G2:G{nrows})'))
wb_for_write.save('阿里巴巴2020年股票数据汇总.xls')
`

> **Note**: The above code has some minor flaws. Interested readers can explore and think about how to solve them.

### Brief Summary

Mastering the method of operating Excel files with Python programs can solve many tedious tasks of processing Excel spreadsheets in daily office work. The most common ones include merging multiple Excel files with the same data format into one file and extracting specified data from multiple Excel files or sheets. Of course, if you want to process tabular data, using the pandas library, one of the Python data analysis magic tools, may be more convenient.
