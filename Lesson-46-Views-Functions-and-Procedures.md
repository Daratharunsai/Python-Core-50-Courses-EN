## Lesson 46: Views, Functions, and Procedures

To explain views, functions, and procedures, we first use the following DDL and DML to create a database named hrs and add the following data to its two-dimensional tables.

```SQL
-- Create a database named hrs and specify the default character set
create database `hrs` default charset utf8mb4;

-- Switch to the hrs database
use `hrs`;

-- Create department table
create table `tb_dept`
(
`dno` int not null comment 'Number',
`dname` varchar(10) not null comment 'Name',
`dloc` varchar(20) not null comment 'Location',
primary key (`dno`)
);

-- Insert 4 departments
insert into `tb_dept` values 
    (10, 'Accounting Department', 'Beijing'),
    (20, 'R&D Department', 'Chengdu'),
    (30, 'Sales Department', 'Chongqing'),
    (40, 'Operations Department', 'Shenzhen');

-- Create employee table
create table `tb_emp`
(
`eno` int not null comment 'Employee number',
`ename` varchar(20) not null comment 'Employee name',
`job` varchar(20) not null comment 'Employee position',
`mgr` int comment 'Manager number',
`sal` int not null comment 'Monthly salary',
`comm` int comment 'Monthly allowance',
`dno` int not null comment 'Department number',
primary key (`eno`),
constraint `fk_emp_mgr` foreign key (`mgr`) references tb_emp (`eno`),
constraint `fk_emp_dno` foreign key (`dno`) references tb_dept (`dno`)
);

-- Insert 14 employees
insert into `tb_emp` values 
    (7800, 'Zhang Sanfeng', 'President', null, 9000, 1200, 20),
    (2056, 'Qiao Feng', 'Analyst', 7800, 5000, 1500, 20),
    (3088, 'Li Mochou', 'Designer', 2056, 3500, 800, 20),
    (3211, 'Zhang Wuji', 'Programmer', 2056, 3200, null, 20),
    (3233, 'Qiu Chuji', 'Programmer', 2056, 3400, null, 20),
    (3251, 'Zhang Cuishan', 'Programmer', 2056, 4000, null, 20),
    (5566, 'Song Yuanqiao', 'Accountant', 7800, 4000, 1000, 10),
    (5234, 'Guo Jing', 'Cashier', 5566, 2000, null, 10),
    (3344, 'Huang Rong', 'Sales Manager', 7800, 3000, 800, 30),
    (1359, 'Hu Yidao', 'Salesperson', 3344, 1800, 200, 30),
    (4466, 'Miao Renfeng', 'Salesperson', 3344, 2500, null, 30),
    (3244, 'Ouyang Feng', 'Programmer', 3088, 3200, null, 20),
    (3577, 'Yang Guo', 'Accountant', 5566, 2200, null, 10),
    (3588, 'Zhu Jiuzhen', 'Accountant', 5566, 2500, null, 10);
```

### Views

A view is an object in a relational database that combines the result set of a set of query instructions into a queryable data table. Simply put, a view is a virtual table. Unlike a data table, a data table is an entity structure, while a view is a virtual structure. You can also think of a view as a named SQL statement stored in the database.

Using views offers the following benefits:

1. Entity data tables can be hidden, preventing external programs from knowing the actual data structure. Visitors can use components of the table rather than the entire table, reducing the risk of database attacks.
2. In most cases, views are read-only (operations to update views usually have many restrictions), so external programs cannot directly modify data through views.
3. SQL statements can be reused. Highly complex queries can be packaged in a view table, and accessing the view directly retrieves the needed data. Views can also be treated as data tables for join queries.
4. Views can return data in a format different from the entity data table. Data can be formatted when creating the view.

Creating a view.

```SQL
create view `vw_emp_simple`
as
select  `eno`,
        `ename`,
        `job`,
        `dno`
  from  `tb_emp`;
```

> **Note**: Because views do not contain data, each time a view is used, a query must be executed to obtain the data. If you use join queries or nested queries to create complex views, you may find that query performance degrades significantly. Therefore, before using complex views, you should test them to ensure their performance meets application requirements.

With the view above, we can use the previously discussed DCL to restrict certain users from only accessing employee information through the view. This way, sensitive fields such as salary (`sal`) and allowance (`comm`) in the employee table will not be exposed to users. The following code demonstrates how to retrieve data from the view.

```SQL
select * from `vw_emp_simple`;
```

Query result:

```
+------+-----------+--------------+-----+
| eno  | ename     | job          | dno |
+------+-----------+--------------+-----+
| 1359 | Hu Yidao  | Salesperson  |  30 |
| 2056 | Qiao Feng | Analyst      |  20 |
| 3088 | Li Mochou | Designer     |  20 |
| 3211 | Zhang Wuji| Programmer   |  20 |
| 3233 | Qiu Chuji | Programmer   |  20 |
| 3244 | Ouyang Feng| Programmer  |  20 |
| 3251 | Zhang Cuishan| Programmer|  20 |
| 3344 | Huang Rong| Sales Manager|  30 |
| 3577 | Yang Guo  | Accountant   |  10 |
| 3588 | Zhu Jiuzhen| Accountant  |  10 |
| 4466 | Miao Renfeng| Salesperson|  30 |
| 5234 | Guo Jing  | Cashier      |  10 |
| 5566 | Song Yuanqiao| Accountant |  10 |
| 7800 | Zhang Sanfeng| President |  20 |
+------+-----------+--------------+-----+
```

Since a view is a virtual table, can the data in a view be updated? The updatability of a view depends on the specific situation. The following types of views cannot be updated:

1. Views that use aggregate functions (`SUM`, `MIN`, `MAX`, `AVG`, `COUNT`, etc.), `DISTINCT`, `GROUP BY`, `HAVING`, `UNION`, or `UNION ALL`.
2. Views where the `SELECT` contains a subquery.
3. Views where the `FROM` clause contains a view that cannot be updated.
4. Views where the subquery in the `WHERE` clause references a table in the `FROM` clause.

Dropping a view.

```SQL
drop view if exists `vw_emp_simple`;
```

> **Note**: If you want to update a view, you can either drop it first using the command above, or use `create or replace view` to update it.

View rules and restrictions.

1. Views can be nested. A new view can be constructed using data retrieved from other views. Views can also be used together with tables.
2. An `order by` clause can be used when creating a view, but if `order by` is also used when retrieving data from the view, the original `order by` in the view will be overridden.
3. Views cannot use indexes and do not trigger triggers (in actual development, triggers are usually not recommended due to performance considerations, so we will not introduce this concept).

### Functions

Functions in MySQL are similar to functions in Python, as both are used to encapsulate functionally independent and reusable code. If there is any difference, it is that MySQL functions can execute SQL statements. In the following example, we implement a function to truncate overly long strings.

```SQL
delimiter $$

create function fn_truncate_string(
    content varchar(10000),
    max_length int unsigned
) returns varchar(10000) no sql
begin
    declare result varchar(10000) default content;
    if char_length(content) > max_length then
        set result = left(content, max_length);
        set result = concat(result, '...');
    end if;
    return result;
end $$

delimiter ;
```

> **Note 1**: The `no sql` after the function declaration states that the function body does not use SQL statements. If the function body needs to read data via SQL, it must be declared as `reads sql data`.
>
> **Note 2**: The `delimiter` command before and after defining the function is used to change the terminator (delimiter). Since statements in the function body all end with `;`, if the delimiter is not redefined, the code would be truncated when encountering `;`, which is not what we want.

Calling a custom function in a query.

```SQL
select fn_truncate_string('Walk along the streets of Chengdu with me until all the lights go out and never stop', 10) as short_string;
```

```
+--------------------------------------+
| short_string                         |
+--------------------------------------+
| Walk along t...                      |
+--------------------------------------+
```

### Procedures

Procedures (also known as stored procedures) are a set of precompiled SQL statements stored in a database. Calling procedures can simplify the work of application developers, reduce communication with the database server, and help improve the performance of data operations. Up to now, the SQL statements we have used have all been single statements targeting one or more tables. However, in actual development, we often encounter operations that require multiple SQL statements to complete. For example, when an e-commerce website processes a customer order, it needs to perform the following series of operations:

1. Query the inventory to check if the corresponding item is in stock and whether the stock is sufficient.
2. If the item is in stock, lock the inventory to ensure the item is not sold to someone else, and reduce the available quantity to reflect the correct inventory level.
3. If the stock is insufficient, further interaction with suppliers may be needed, or at least a system prompt message should be generated.
4. Regardless of whether the order is successful, a transaction record must be generated, and a notification message must be sent to the corresponding user.

We can encapsulate complex operations through procedures, which not only helps ensure data consistency but also allows for easy adjustment and modification of procedures if business requirements change in the future. For users calling the procedure, the procedure does not expose the details of the data tables, and executing a procedure is much faster than executing a set of SQL statements one by one.

The following procedure implements a general salary adjustment for employees in the hrs database. The specific rules are: department `10` employees get a raise of `300`, department `20` employees get a raise of `800`, and department `30` employees get a raise of `500`.

```SQL
delimiter $$

create procedure sp_upgrade_salary()
begin
    declare flag boolean default 1;
    -- Define an exception handler
    declare continue handler for sqlexception set flag=0;

    -- Start transaction environment
    start transaction;
    
    update tb_emp set sal=sal+300 where dno=10;
    update tb_emp set sal=sal+800 where dno=20;
    update tb_emp set sal=sal+500 where dno=30;

    -- Commit or rollback transaction
    if flag then
        commit;
    else
        rollback;
    end if;
end $$

delimiter ;
```

> **Note**: The procedure code above uses `start transaction` to start a transaction environment. For more on transactions, there is a brief introduction at the end of this lesson. To determine whether an exception occurs in the code and thus commit or rollback the transaction, a variable named `flag` and an exception handler are defined in the procedure above. If an exception occurs, `flag` will be assigned the value `0`, and the subsequent branching structure will decide whether to execute `commit` or `rollback` based on the value of `flag`.

Calling a procedure.

```SQL
call sp_upgrade_salary();
```

Dropping a procedure.

```SQL
drop procedure if exists sp_upgrade_salary;
```

In procedures, we can define variables, conditions, use branching and looping statements, manipulate query results through cursors, and use event schedulers. However, we will not cover these topics here for now. Although we have discussed many benefits of procedures, in actual development, if procedures are used frequently and a large amount of complex computation is placed in procedures, it will put tremendous pressure on the database server. Databases are often the performance bottleneck, and using procedures would only make the situation worse. Therefore, for internet product development, we generally recommend letting the database focus only on storage, and having complex computations and processing handled by programs on the application server. If the application server becomes overloaded, we can more easily deploy multiple application servers to share the load.

If you are interested in the views, functions, procedures, and triggers (which we did not cover) mentioned above, we recommend reading the introductory MySQL book [*MySQL Crash Course*](https://item.jd.com/12818982.html) for a general understanding. These topics may not necessarily be used in your future work, and learning them might just be for interviews.

### Other Content

#### Normalization Theory

Normalization theory is the guiding principle for designing two-dimensional tables in relational databases.

1. First Normal Form (1NF): Every column in a data table must have atomic values that cannot be further divided.
2. Second Normal Form (2NF): All data in a data table must have a complete functional dependency on the key (primary key and candidate keys) of that data table.
3. Third Normal Form (3NF): All non-key attributes must be related only to candidate keys, meaning non-key attributes should be independent of each other.

> **Note**: In practice, for efficiency reasons, we may design tables using denormalization, i.e., intentionally lowering the normal form level and adding redundant data to achieve better operational performance.

#### Data Integrity

1. Entity integrity - Every entity is unique
   - Primary key (`primary key`) / Unique constraint (`unique`)
2. Referential integrity - Relationships must not reference non-existent entities
   - Foreign key (`foreign key`)
3. Domain integrity - Data must be valid
   - Data type and length
   - Not null constraint (`not null`)
   - Default constraint (`default`)
   - Check constraint (`check`)
     > **Note**: Before MySQL 8.x, check constraints did not work.

#### Data Consistency

1. Transaction: A series of read/write operations on a database, where all operations either succeed or fail together.
2. ACID properties of transactions
   - Atomicity: A transaction is executed as a whole; the operations on the database within it are either all executed or not executed at all.
   - Consistency: A transaction should ensure that the database transitions from one consistent state to another consistent state.
   - Isolation: When multiple transactions execute concurrently, one transaction's execution should not affect the execution of other transactions.
   - Durability: Modifications made by a committed transaction to the database should be permanently saved in the database.
3. Transaction operations in MySQL
   - Start transaction environment
     ```SQL
     start transaction
     ```
   - Commit transaction
     ```SQL
     commit
     ```
   - Rollback transaction
     ```SQL
     rollback
     ```
4. View transaction isolation level
    ```SQL
    show variables like 'transaction_isolation';
    ```
    ```
    +-----------------------+-----------------+
    | Variable_name         | Value           |
    +-----------------------+-----------------+
    | transaction_isolation | REPEATABLE-READ |
    +-----------------------+-----------------+
    ```
    As can be seen, MySQL's default transaction isolation level is `REPEATABLE-READ`.
5. Modify (current session) transaction isolation level
    ```SQL
    set session transaction isolation level read committed;
    ```
    Re-checking the transaction isolation level yields the following result.
    ```
    +-----------------------+----------------+
    | Variable_name         | Value          |
    +-----------------------+----------------+
    | transaction_isolation | READ-COMMITTED |
    +-----------------------+----------------+
    ```

Relational database transactions are a big topic. When multiple concurrent transactions access data, three types of read problems (dirty reads, non-repeatable reads, phantom reads) and two types of update problems (first lost update, second lost update) can occur. To learn about these five types of problems, you can read question 80 of my article [*Java Interview Questions Collection (Part 1)*](https://blog.csdn.net/jackfrued/article/details/44921941) published on CSDN. To avoid these problems, relational databases have corresponding locking mechanisms at the underlying level. Depending on the object being locked, they can be divided into table-level locks and row-level locks; depending on the locking relationship of concurrent transactions, they can be divided into shared locks and exclusive locks. However, directly using locks is very troublesome. Therefore, databases provide automatic locking mechanisms for users. As long as the user specifies an appropriate transaction isolation level, the database will analyze the SQL statement and add appropriate locks to the resources accessed by the transaction. In addition, the database maintains these locks and uses various means to improve system performance, all of which are transparent to the user. To learn about the details of MySQL transactions and locks, we recommend the advanced book [*High Performance MySQL*](https://item.jd.com/11220393.html), which is also a classic in the database field.

The ANSI/ISO SQL 92 standard defines four levels of transaction isolation, as shown in the table below. It should be noted that transaction isolation level and data access concurrency are opposing forces; the higher the transaction isolation level, the worse the concurrency. Therefore, the specific transaction isolation level to use depends on the application — there is no universal principle here.

<img src="res/20211121225327.png" style="zoom:50%;">

### Summary

There is certainly much more to MySQL than what is listed above, such as MySQL performance tuning, MySQL operations tools, MySQL data backup and recovery, monitoring MySQL services, deploying high-availability architectures, etc. These issues cannot be discussed one by one here, so we will leave them for when they are needed. Readers are also welcome to explore on their own.
