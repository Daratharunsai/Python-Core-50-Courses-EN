## Lesson 48: Connecting Python to MySQL

In Python3, we can use the `mysqlclient` or `pymysql` third-party libraries to connect to MySQL databases and implement data persistence operations. The usage of both is exactly the same, only the module name imported differs. We recommend using the pure Python third-party library `pymysql` because it is easier to install successfully. Below, we will again use the `hrs` database created earlier as an example to demonstrate how to operate a MySQL database through Python programs to achieve data persistence.

### Connecting to MySQL

First, we can install `pymysql` from the command line or PyCharm's terminal using the following command. If you need to connect to MySQL 8, you also need to install a third-party library called `cryptography` to support MySQL 8's password authentication method.

```Shell
pip install pymysql cryptography
```

The steps to use `pymysql` to operate MySQL are as follows:

1. Create a connection. After the MySQL server starts, it provides network services based on TCP (Transmission Control Protocol). We can connect to the MySQL server using the `connect` function from the `pymysql` module. When calling the `connect` function, you need to specify parameters such as host (`host`), port (`port`), username (`user`), password (`password`), database (`database`), and character set (`charset`). This function returns a `Connection` object.
2. Get a cursor. After successfully connecting to the MySQL server, the next step is to send SQL statements to the database server. MySQL will execute the received SQL and return the results over the network. To achieve this, you first need to obtain a cursor (`Cursor`) object through the `cursor` method of the connection object.
3. Issue SQL. Through the cursor object's `execute` method, we can issue SQL statements to the database.
4. If executing `insert`, `delete`, or `update` operations, you need to commit or rollback the transaction based on the situation. Because the transaction environment is enabled by default when creating a connection, after the operation is completed, you need to use the connection object's `commit` or `rollback` method to commit or rollback the transaction. The `rollback` method is usually placed in the exception handling `except` block. If executing a `select` operation, you need to fetch the query results through the cursor object. There are three corresponding methods: `fetchone`, `fetchmany`, and `fetchall`. The `fetchone` method fetches one record and returns it as a tuple or dictionary; `fetchmany` and `fetchall` methods fetch multiple records and return them as a nested tuple or a list of dictionaries.
5. Close the connection. After completing persistence operations, do not forget to close the connection and release external resources. We usually use the connection object's `close` method in a `finally` block to close the connection.

### Code Practice

Below, we demonstrate the five steps mentioned above through hands-on code practice.

#### Inserting Data

```Python
import pymysql

no = int(input('Department number: '))
name = input('Department name: ')
location = input('Department location: ')

# 1. Create connection (Connection)
conn = pymysql.connect(host='127.0.0.1', port=3306,
                       user='guest', password='Guest.618',
                       database='hrs', charset='utf8mb4')
try:
    # 2. Get cursor object (Cursor)
    with conn.cursor() as cursor:
        # 3. Send SQL statement to the database server through the cursor object
        affected_rows = cursor.execute(
            'insert into `tb_dept` values (%s, %s, %s)',
            (no, name, location)
        )
        if affected_rows == 1:
            print('Department added successfully!!!')
    # 4. Commit transaction
    conn.commit()
except pymysql.MySQLError as err:
    # 4. Rollback transaction
    conn.rollback()
    print(type(err), err)
finally:
    # 5. Close connection to release resources
    conn.close()
```

> **Note**: The `127.0.0.1` above is called the loopback address, which represents the local machine. The `guest` below is a user I created earlier. This user has `insert`, `delete`, `update`, and `select` permissions on the `hrs` database. We do not recommend using the `root` super administrator account directly in projects — this is too dangerous. You can create a user named `guest` and grant permissions using the following command.
>
> ```SQL
> create user 'guest'@'%' identified by 'Guest.618';
> grant insert, delete, update, select on `hrs`.* to 'guest'@'%';
> ```

If you need to insert a large amount of data, it is recommended to use the cursor object's `executemany` method for batch processing (one `insert` statement followed by multiple sets of data). You can try inserting 10,000 records into a table and compare the difference between inserting one by one without batch processing and using batch processing. The first parameter of the cursor object's `executemany` method is still the SQL statement, and the second parameter can be a list or tuple containing multiple sets of data.

#### Deleting Data

```Python
import pymysql

no = int(input('Department number: '))

# 1. Create connection (Connection)
conn = pymysql.connect(host='127.0.0.1', port=3306,
                       user='guest', password='Guest.618',
                       database='hrs', charset='utf8mb4',
                       autocommit=True)
try:
    # 2. Get cursor object (Cursor)
    with conn.cursor() as cursor:
        # 3. Send SQL statement to the database server through the cursor object
        affected_rows = cursor.execute(
            'delete from `tb_dept` where `dno`=%s',
            (no, )
        )
        if affected_rows == 1:
            print('Department deleted successfully!!!')
finally:
    # 5. Close connection to release resources
    conn.close()
```

> **Note**: If you don't want to manually commit or rollback transactions after each SQL operation, you can add a parameter named `autocommit` in the `connect` function and set its value to `True`, which means each executed SQL will be auto-committed. However, we recommend manually committing or rolling back, so you can construct a transaction environment based on actual business needs. If you don't want to catch and handle exceptions, you can directly follow the `try` block with a `finally` block; omitting `except` means that when an exception occurs, the code will crash directly and display the exception stack in the terminal.

#### Updating Data

```Python
import pymysql

no = int(input('Department number: '))
name = input('Department name: ')
location = input('Department location: ')

# 1. Create connection (Connection)
conn = pymysql.connect(host='127.0.0.1', port=3306,
                       user='guest', password='Guest.618',
                       database='hrs', charset='utf8mb4')
try:
    # 2. Get cursor object (Cursor)
    with conn.cursor() as cursor:
        # 3. Send SQL statement to the database server through the cursor object
        affected_rows = cursor.execute(
            'update `tb_dept` set `dname`=%s, `dloc`=%s where `dno`=%s',
            (name, location, no)
        )
        if affected_rows == 1:
            print('Department information updated successfully!!!')
    # 4. Commit transaction
    conn.commit()
except pymysql.MySQLError as err:
    # 4. Rollback transaction
    conn.rollback()
    print(type(err), err)
finally:
    # 5. Close connection to release resources
    conn.close()
```

#### Querying Data

1. Query department table data.

```Python
import pymysql

# 1. Create connection (Connection)
conn = pymysql.connect(host='127.0.0.1', port=3306,
                       user='guest', password='Guest.618',
                       database='hrs', charset='utf8mb4')
try:
    # 2. Get cursor object (Cursor)
    with conn.cursor() as cursor:
        # 3. Send SQL statement to the database server through the cursor object
        cursor.execute('select `dno`, `dname`, `dloc` from `tb_dept`')
        # 4. Fetch data through the cursor object
        row = cursor.fetchone()
        while row:
            print(row)
            row = cursor.fetchone()
except pymysql.MySQLError as err:
    print(type(err), err)
finally:
    # 5. Close connection to release resources
    conn.close()
```
> **Note**: In the code above, we implement fetching query results row by row by constructing a `while` loop. This approach is especially suitable when there are very many rows in the query result. Using `fetchall` to fetch all records at once into a nested tuple would cause significant memory overhead, which is not a good idea in many scenarios. If you don't want to use a `while` loop, you can also consider using the `iter` function to construct an iterator to fetch data row by row. Interested readers can research this further.

2. Paginated query of employee table data.

```Python
import pymysql

page = int(input('Page number: '))
size = int(input('Page size: '))

# 1. Create connection (Connection)
con = pymysql.connect(host='127.0.0.1', port=3306,
                      user='guest', password='Guest.618',
                      database='hrs', charset='utf8')
try:
    # 2. Get cursor object (Cursor)
    with con.cursor(pymysql.cursors.DictCursor) as cursor:
        # 3. Send SQL statement to the database server through the cursor object
        cursor.execute(
            'select `eno`, `ename`, `job`, `sal` from `tb_emp` order by `sal` desc limit %s,%s',
            ((page - 1) * size, size)
        )
        # 4. Fetch data through the cursor object
        for emp_dict in cursor.fetchall():
            print(emp_dict)
finally:
    # 5. Close connection to release resources
    con.close()
```

### Case Study

Below, we demonstrate an example of exporting database table data to an Excel file. We first need to install the `openpyxl` third-party library, as shown in the following command.

```Bash
pip install openpyxl
```

Next, we use the following code to export all employees' numbers, names, positions, monthly salaries, allowances, and department names from the `hrs` database to an Excel file.

```Python
import openpyxl
import pymysql

# Create a workbook object
workbook = openpyxl.Workbook()
# Get the default worksheet
sheet = workbook.active
# Modify the worksheet title
sheet.title = 'Basic Employee Information'
# Add headers to the worksheet
sheet.append(('Employee ID', 'Name', 'Position', 'Monthly Salary', 'Allowance', 'Department'))
# Create connection (Connection)
conn = pymysql.connect(host='127.0.0.1', port=3306,
                       user='guest', password='Guest.618',
                       database='hrs', charset='utf8mb4')
try:
    # Get cursor object (Cursor)
    with conn.cursor() as cursor:
        # Execute SQL statement through the cursor object
        cursor.execute(
            'select `eno`, `ename`, `job`, `sal`, coalesce(`comm`, 0), `dname` '
            'from `tb_emp` natural join `tb_dept`'
        )
        # Fetch data through cursor
        row = cursor.fetchone()
        while row:
            # Write data to the worksheet row by row
            sheet.append(row)
            row = cursor.fetchone()
    # Save the workbook
    workbook.save('hrs.xlsx')
except pymysql.MySQLError as err:
    print(err)
finally:
    # Close connection to release resources
    conn.close()
```

You can refer to the example above and try to import data from an Excel file into a specified table in a specified database to see if it works.
