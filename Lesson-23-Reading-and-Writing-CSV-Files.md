## Lesson 23: Reading and Writing CSV Files with Python

### Introduction to CSV Files

CSV (Comma Separated Values) file is a simple, versatile file format widely used for importing and exporting data in applications (databases, spreadsheets, etc.) and for data exchange between heterogeneous systems. Because CSV is a plain text file, it can be processed by any operating system and programming language. Moreover, many programming languages provide support for reading and writing CSV files. Therefore, CSV format is widely used in data processing and data science.

CSV files have the following characteristics:

1. Plain text, using a certain character set (such as [ASCII](https://zh.wikipedia.org/wiki/ASCII), [Unicode](https://zh.wikipedia.org/wiki/Unicode), [GB2312](https://zh.wikipedia.org/wiki/GB2312), etc.);
2. Composed of records (typically one record per line);
3. Each record is separated by a delimiter (such as comma, semicolon, tab, etc.) into fields (columns);
4. Each record has the same sequence of fields.

CSV files can be opened and edited using text editors or tools like Excel spreadsheets. When opening a CSV file with a spreadsheet like Excel, you may not even notice the difference between a CSV and an Excel file. Many database systems support exporting data to CSV files, and of course, they also support reading data from CSV files and saving it to the database. These are not the focus of our discussion right now.

### Writing Data to a CSV File

Now we have exam scores for five students in three subjects that need to be saved to a CSV file. To achieve this goal, we can use the `csv` module from the Python standard library. The `writer` function of this module returns a `csvwriter` object. Through the `writerow` or `writerows` methods of this object, we can write data to a CSV file. The specific code is as follows.

```Python
import csv
import random

with open('scores.csv', 'w') as file:
    writer = csv.writer(file)
    writer.writerow(['姓名', '语文', '数学', '英语'])
    names = ['关羽', '张飞', '赵云', '马超', '黄忠']
    for name in names:
        scores = [random.randrange(50, 101) for _ in range(3)]
        scores.insert(0, name)
        writer.writerow(scores)
```

The content of the generated CSV file.

```
姓名,语文,数学,英语
关羽,98,86,61
张飞,86,58,80
赵云,95,73,70
马超,83,97,55
黄忠,61,54,87
```

It should be noted that in addition to passing the file object to write data, the `writer` function above can also accept a `dialect` parameter, which indicates the dialect of the CSV file, with the default value being `excel`. Additionally, the `delimiter`, `quotechar`, and `quoting` parameters can be used to specify the delimiter (default is comma), the character to surround values (default is double quotes), and the quoting method. The character to surround values is mainly used when there are special symbols in a field; adding a surrounding character can avoid ambiguity. You can try modifying line 5 of the above code to the following code, and then check the generated CSV file.

```Python
writer = csv.writer(file, delimiter='|', quoting=csv.QUOTE_ALL)
```

The content of the generated CSV file.

```
"姓名"|"语文"|"数学"|"英语"
"关羽"|"88"|"64"|"65"
"张飞"|"76"|"93"|"79"
"赵云"|"78"|"55"|"76"
"马超"|"72"|"77"|"68"
"黄忠"|"70"|"72"|"51"
```

### Reading Data from a CSV File

To read the CSV file just created, you can use the following code. The `reader` function of the `csv` module creates a `csvreader` object, which is an iterator. You can read data from the file using the `next` function or a `for-in` loop.

```Python
import csv

with open('scores.csv', 'r') as file:
    reader = csv.reader(file, delimiter='|')
    for data_list in reader:
        print(reader.line_num, end='\t')
        for elem in data_list:
            print(elem, end='\t')
        print()
```

> **Note**: When iterating over the `csvreader` object with a `for` loop in the code above, a list object is retrieved each time, which contains all the fields in one row.

### Brief Summary

If you use Python for data analysis in the future, you are likely to use a third-party library called `pandas`, which is one of the magic tools for Python data analysis. `pandas` encapsulates functions called `read_csv` and `to_csv` for reading and writing CSV files. `read_csv` converts the read data into a `DataFrame` object, and `DataFrame` is the most important type in the `pandas` library, encapsulating a series of methods for data processing (cleaning, transformation, aggregation, etc.). `to_csv` writes the data from a `DataFrame` object to a CSV file, achieving data persistence. The `read_csv` and `to_csv` functions are far more powerful than the native `csvreader` and `csvwriter`.
