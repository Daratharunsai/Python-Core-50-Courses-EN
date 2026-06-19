## Lesson 41: SQL DDL Explained

We can usually divide SQL into four categories: DDL (Data Definition Language), DML (Data Manipulation Language), DQL (Data Query Language), and DCL (Data Control Language). DDL is mainly used to create, delete, and modify objects in a database, such as creating, deleting, and modifying two-dimensional tables. The core keywords include `create`, `drop`, and `alter`. DML is primarily responsible for inserting, deleting, and updating data, with keywords including `insert`, `delete`, and `update`. DQL is responsible for data queries, with the most important keyword being `select`. DCL is typically used to grant and revoke permissions, with core keywords being `grant` and `revoke`.

> **Note**: SQL is a case-insensitive language. Some people recommend capitalizing keywords and leaving other parts in lowercase. For ease of writing and identification, the SQL below is written in lowercase. If your company's SQL coding standards require otherwise, follow the company's requirements; personal preferences should not override company coding standards. This should be common sense for professionals.

### Creating Databases and Tables

Below, we implement a very simple school course selection system database. We'll name the database `school`. The four key entities are College, Teacher, Student, and Course. Students belong to Colleges; this is a many-to-one relationship, because one college can have many students, and a student typically belongs to only one college. Similarly, the relationship between Teachers and Colleges is also many-to-one. A teacher can teach multiple courses, and if a course has only one instructor, then the course-to-teacher relationship is also many-to-one. If multiple teachers are allowed to collaboratively teach a course, then the relationship between courses and teachers is many-to-many. For simplicity, we'll design the course-to-teacher relationship as many-to-one. Students and courses form a classic many-to-many relationship, because one student can select multiple courses, and one course can be selected by multiple students. Relational databases require an intermediate table to maintain many-to-many relationships between two entities. Ultimately, our school course selection system will have five tables: College table (`tb_college`), Student table (`tb_student`), Teacher table (`tb_teacher`), Course table (`tb_course`), and Enrollment Record table (`tb_record`). The enrollment record table is the intermediate table that maintains the many-to-many relationship between students and courses.

```SQL
-- If a database named school exists, drop it
drop database if exists `school`;

-- Create a database named school with default character set and collation
create database `school` default character set utf8mb4 collate utf8mb4_general_ci;

-- Switch to the school database context
use `school`;

-- Create the college table
create table `tb_college`
(
`col_id` int unsigned auto_increment comment 'ID',
`col_name` varchar(50) not null comment 'Name',
`col_intro` varchar(500) default '' comment 'Introduction',
primary key (`col_id`)
) engine=innodb auto_increment=1 comment 'College table';

-- Create the student table
create table `tb_student`
(
`stu_id` int unsigned not null comment 'Student ID',
`stu_name` varchar(20) not null comment 'Name',
`stu_sex` boolean default 1 not null comment 'Gender',
`stu_birth` date not null comment 'Birth Date',
`stu_addr` varchar(255) default '' comment 'Hometown',
`col_id` int unsigned not null comment 'College ID',
primary key (`stu_id`),
constraint `fk_student_col_id` foreign key (`col_id`) references `tb_college` (`col_id`)
) engine=innodb comment 'Student table';

-- Create the teacher table
create table `tb_teacher`
(
`tea_id` int unsigned not null comment 'Teacher ID',
`tea_name` varchar(20) not null comment 'Name',
`tea_title` varchar(10) default 'Assistant' comment 'Title',
`col_id` int unsigned not null comment 'College ID',
primary key (`tea_id`),
constraint `fk_teacher_col_id` foreign key (`col_id`) references `tb_college` (`col_id`)
) engine=innodb comment 'Teacher table';

-- Create the course table
create table `tb_course`
(
`cou_id` int unsigned not null comment 'Course ID',
`cou_name` varchar(50) not null comment 'Name',
`cou_credit` int not null comment 'Credits',
`tea_id` int unsigned not null comment 'Instructor ID',
primary key (`cou_id`),
constraint `fk_course_tea_id` foreign key (`tea_id`) references `tb_teacher` (`tea_id`)
) engine=innodb comment 'Course table';

-- Create the enrollment record table
create table `tb_record`
(
`rec_id` bigint unsigned auto_increment comment 'Record ID',
`stu_id` int unsigned not null comment 'Student ID',
`cou_id` int unsigned not null comment 'Course ID',
`sel_date` date not null comment 'Enrollment Date',
`score` decimal(4,1) comment 'Exam Score',
primary key (`rec_id`),
constraint `fk_record_stu_id` foreign key (`stu_id`) references `tb_student` (`stu_id`),
constraint `fk_record_cou_id` foreign key (`cou_id`) references `tb_course` (`cou_id`),
constraint `uk_record_stu_cou` unique (`stu_id`, `cou_id`)
) engine=innodb comment 'Enrollment record table';
```

A few things about the DDL above need to be emphasized:

- First, the database name, table names, and column names in the SQL above are wrapped in backticks (`` ` ``). Backticks are not strictly necessary, but they can resolve conflicts where table names, column names, etc., clash with SQL keywords (words with special meaning in SQL).

- When creating the database, we specify the default character set as `utf8mb4` (maximum `4`-byte `utf-8` encoding) using `default character set utf8mb4`. We recommend using this character set, which is also the default character set for MySQL 8.x, because it supports international encoding and can store Emoji characters. You can view the character sets supported by MySQL and their default collations using the following command:

  ```SQL
  show character set;
  ```

  ```
  +----------+---------------------------------+---------------------+--------+
  | Charset  | Description                     | Default collation   | Maxlen |
  +----------+---------------------------------+---------------------+--------+
  | big5     | Big5 Traditional Chinese        | big5_chinese_ci     |      2 |
  | dec8     | DEC West European               | dec8_swedish_ci     |      1 |
  | cp850    | DOS West European               | cp850_general_ci    |      1 |
  | hp8      | HP West European                | hp8_english_ci      |      1 |
  | koi8r    | KOI8-R Relcom Russian           | koi8r_general_ci    |      1 |
  | latin1   | cp1252 West European            | latin1_swedish_ci   |      1 |
  | latin2   | ISO 8859-2 Central European     | latin2_general_ci   |      1 |
  | swe7     | 7bit Swedish                    | swe7_swedish_ci     |      1 |
  | ascii    | US ASCII                        | ascii_general_ci    |      1 |
  | ujis     | EUC-JP Japanese                 | ujis_japanese_ci    |      3 |
  | sjis     | Shift-JIS Japanese              | sjis_japanese_ci    |      2 |
  | hebrew   | ISO 8859-8 Hebrew               | hebrew_general_ci   |      1 |
  | tis620   | TIS620 Thai                     | tis620_thai_ci      |      1 |
  | euckr    | EUC-KR Korean                   | euckr_korean_ci     |      2 |
  | koi8u    | KOI8-U Ukrainian                | koi8u_general_ci    |      1 |
  | gb2312   | GB2312 Simplified Chinese       | gb2312_chinese_ci   |      2 |
  | greek    | ISO 8859-7 Greek                | greek_general_ci    |      1 |
  | cp1250   | Windows Central European        | cp1250_general_ci   |      1 |
  | gbk      | GBK Simplified Chinese          | gbk_chinese_ci      |      2 |
  | latin5   | ISO 8859-9 Turkish              | latin5_turkish_ci   |      1 |
  | armscii8 | ARMSCII-8 Armenian              | armscii8_general_ci |      1 |
  | utf8     | UTF-8 Unicode                   | utf8_general_ci     |      3 |
  | ucs2     | UCS-2 Unicode                   | ucs2_general_ci     |      2 |
  | cp866    | DOS Russian                     | cp866_general_ci    |      1 |
  | keybcs2  | DOS Kamenicky Czech-Slovak      | keybcs2_general_ci  |      1 |
  | macce    | Mac Central European            | macce_general_ci    |      1 |
  | macroman | Mac West European               | macroman_general_ci |      1 |
  | cp852    | DOS Central European            | cp852_general_ci    |      1 |
  | latin7   | ISO 8859-13 Baltic              | latin7_general_ci   |      1 |
  | utf8mb4  | UTF-8 Unicode                   | utf8mb4_general_ci  |      4 |
  | cp1251   | Windows Cyrillic                | cp1251_general_ci   |      1 |
  | utf16    | UTF-16 Unicode                  | utf16_general_ci    |      4 |
  | utf16le  | UTF-16LE Unicode                | utf16le_general_ci  |      4 |
  | cp1256   | Windows Arabic                  | cp1256_general_ci   |      1 |
  | cp1257   | Windows Baltic                  | cp1257_general_ci   |      1 |
  | utf32    | UTF-32 Unicode                  | utf32_general_ci    |      4 |
  | binary   | Binary pseudo charset           | binary              |      1 |
  | geostd8  | GEOSTD8 Georgian                | geostd8_general_ci  |      1 |
  | cp932    | SJIS for Windows Japanese       | cp932_japanese_ci   |      2 |
  | eucjpms  | UJIS for Windows Japanese       | eucjpms_japanese_ci |      3 |
  | gb18030  | China National Standard GB18030 | gb18030_chinese_ci  |      4 |
  +----------+---------------------------------+---------------------+--------+
  41 rows in set (0.00 sec)
  ```

  To set the default character set used when the MySQL server starts, you can modify the MySQL configuration and add the following content.

  ```INI
  [mysqld]
  character-set-server=utf8
  ```

  > **Tip**: If you don't know how to modify the MySQL configuration file, just ignore it for now.

- When creating and dropping databases, the keyword `database` can also be replaced with `schema`; they have the same effect.

- In the table creation statement, `not null` is a NOT NULL constraint, which restricts the field from being empty; `default` is used to specify a default value for a field, called a default constraint; `primary key` is a primary key constraint, which sets the column(s) that can uniquely identify a record, ensuring each record is unique since primary keys cannot repeat; `foreign key` is a foreign key constraint, which maintains referential integrity between two tables. For example, since the `col_id` column in the student table has a foreign key constraint that restricts it to reference (`references`) the `col_id` in the college table, the college ID in the student table must come from the college ID in the college table; it cannot be arbitrarily assigned. If you want to name constraints such as primary keys and foreign keys, you can use the `constraint` keyword followed by the constraint name.

- The `comment` keyword in the table creation statement is used to add comments to columns and tables, enhancing code readability and maintainability.

- When creating a table, you can choose the underlying storage engine. MySQL supports multiple storage engines, which can be viewed with the `show engines` command. Since MySQL 5.5, the default storage engine is InnoDB, which we recommend using (because it is more suitable for modern internet applications' requirements for high concurrency, performance, and transaction support). For SQL backward compatibility, you can specify `engine=innodb` after the closing parenthesis at the end of the table creation statement.

  ```SQL
  show engines\G
  ```

  > **Note**: The `\G` above is used to change the output format. In the command-line client, if a table has many columns that cannot be displayed on one line, the output can be difficult to read. Using `\G` displays each column of a record on its own line, which is much more readable in the command-line client.

  ```
  *************************** 1. row ***************************
        Engine: InnoDB
       Support: DEFAULT
       Comment: Supports transactions, row-level locking, and foreign keys
  Transactions: YES
            XA: YES
    Savepoints: YES
  *************************** 2. row ***************************
        Engine: MRG_MYISAM
       Support: YES
       Comment: Collection of identical MyISAM tables
  Transactions: NO
            XA: NO
    Savepoints: NO
  *************************** 3. row ***************************
        Engine: MEMORY
       Support: YES
       Comment: Hash based, stored in memory, useful for temporary tables
  Transactions: NO
            XA: NO
    Savepoints: NO
  *************************** 4. row ***************************
        Engine: BLACKHOLE
       Support: YES
       Comment: /dev/null storage engine (anything you write to it disappears)
  Transactions: NO
            XA: NO
    Savepoints: NO
  *************************** 5. row ***************************
        Engine: MyISAM
       Support: YES
       Comment: MyISAM storage engine
  Transactions: NO
            XA: NO
    Savepoints: NO
  *************************** 6. row ***************************
        Engine: CSV
       Support: YES
       Comment: CSV storage engine
  Transactions: NO
            XA: NO
    Savepoints: NO
  *************************** 7. row ***************************
        Engine: ARCHIVE
       Support: YES
       Comment: Archive storage engine
  Transactions: NO
            XA: NO
    Savepoints: NO
  *************************** 8. row ***************************
        Engine: PERFORMANCE_SCHEMA
       Support: YES
       Comment: Performance Schema
  Transactions: NO
            XA: NO
    Savepoints: NO
  *************************** 9. row ***************************
        Engine: FEDERATED
       Support: NO
       Comment: Federated MySQL storage engine
  Transactions: NULL
            XA: NULL
    Savepoints: NULL
  9 rows in set (0.00 sec)
  ```

  The following table provides a brief comparison of several common MySQL storage engines.

  | Feature         | InnoDB       | MRG_MYISAM | MEMORY | MyISAM |
  | --------------- | ------------ | ---------- | ------ | ------ |
  | Storage limit   | Yes          | No         | Yes    | Yes    |
  | Transactions    | Supported    |            |        |        |
  | Lock mechanism  | Row lock     | Table lock | Table lock | Table lock |
  | B-tree index    | Supported    | Supported  | Supported | Supported |
  | Hash index      |              |            | Supported |        |
  | Full-text search| Supported (5.6+) |         |        | Supported |
  | Clustered index | Supported    |            |        |        |
  | Data cache      | Supported    |            | Supported |        |
  | Index cache     | Supported    | Supported  | Supported | Supported |
  | Data compression|              |            |        | Supported |
  | Memory usage    | High         | Low        | Medium | Low     |
  | Storage space usage | High     | Low        |        | Low     |
  | Batch insert performance | Low | High       | High   | High    |
  | Foreign key support | Supported |            |        |        |

  From the comparison above, we can see that InnoDB is the only storage engine that supports foreign keys, transactions, and row-level locking. This is why we previously said it is more suitable for internet applications. In newer versions of MySQL, it is also the default storage engine.

- When defining table structures and selecting data types for each field, if you are unsure which data type is appropriate, you can use MySQL's help system to learn about the characteristics, data length, precision, and other relevant information for each data type.

  ```SQL
  ? data types
  ```

  > **Note**: In MySQL Workbench, you cannot use `?` to get help; you should use the corresponding `help` command.

  ```
  You asked for help about help category: "Data Types"
  For more information, type 'help <item>', where <item> is one of the following
  topics:
     AUTO_INCREMENT
     BIGINT
     BINARY
     BIT
     BLOB
     BLOB DATA TYPE
     BOOLEAN
     CHAR
     CHAR BYTE
     DATE
     DATETIME
     DEC
     DECIMAL
     DOUBLE
     DOUBLE PRECISION
     ENUM
     FLOAT
     INT
     INTEGER
     LONGBLOB
     LONGTEXT
     MEDIUMBLOB
     MEDIUMINT
     MEDIUMTEXT
     SET DATA TYPE
     SMALLINT
     TEXT
     TIME
     TIMESTAMP
     TINYBLOB
     TINYINT
     TINYTEXT
     VARBINARY
     VARCHAR
     YEAR DATA TYPE
  ```

  Getting help for the varchar type:

  ```SQL
  ? varchar
  ```

  Execution result:

  ```
  Name: 'VARCHAR'
  Description:
  [NATIONAL] VARCHAR(M) [CHARACTER SET charset_name] [COLLATE
  collation_name]

  A variable-length string. M represents the maximum column length in
  characters. The range of M is 0 to 65,535. The effective maximum length
  of a VARCHAR is subject to the maximum row size (65,535 bytes, which is
  shared among all columns) and the character set used. For example, utf8
  characters can require up to three bytes per character, so a VARCHAR
  column that uses the utf8 character set can be declared to be a maximum
  of 21,844 characters. See
  http://dev.mysql.com/doc/refman/5.7/en/column-count-limit.html.

  MySQL stores VARCHAR values as a 1-byte or 2-byte length prefix plus
  data. The length prefix indicates the number of bytes in the value. A
  VARCHAR column uses one length byte if values require no more than 255
  bytes, two length bytes if values may require more than 255 bytes.

  *Note*:

  MySQL follows the standard SQL specification, and does not remove
  trailing spaces from VARCHAR values.

  VARCHAR is shorthand for CHARACTER VARYING. NATIONAL VARCHAR is the
  standard SQL way to define that a VARCHAR column should use some
  predefined character set. MySQL uses utf8 as this predefined character
  set. http://dev.mysql.com/doc/refman/5.7/en/charset-national.html.
  NVARCHAR is shorthand for NATIONAL VARCHAR.

  URL: http://dev.mysql.com/doc/refman/5.7/en/string-type-overview.html
  ```

  When choosing data types, VARCHAR and CHAR are the two most commonly used types for storing string data. The former is often called a variable-length string, while the latter is called a fixed-length string. For the InnoDB storage engine, the row storage format does not distinguish between fixed-length and variable-length columns, so there is no essential difference between VARCHAR and CHAR types; the latter is not necessarily more performant than the former. If you need to store very large strings, you can use the TEXT type; if you need to store very large byte strings, you can use the BLOB (Binary Large Object) type. In MySQL, TEXT and BLOB each have three subtypes: TEXT, MEDIUMTEXT, LONGTEXT and BLOB, MEDIUMBLOB, LONGBLOB. Their main difference is the maximum data size they can store. For floating-point numbers, you can use FLOAT or DOUBLE. FLOAT is no longer recommended and may be removed in future versions of MySQL. For fixed-point numbers, you should use the DECIMAL type, which allows you to specify the number of significant digits before and after the decimal point. For storing dates and times, the DATETIME type is better than TIMESTAMP because it can represent a wider range of dates and times. TIMESTAMP is essentially an integer that records the number of milliseconds between the specified datetime and 1970-01-01 00:00:00. This type will overflow after 2038-01-19 03:14:07.

  For auto-increment fields (`AUTO_INCREMENT`), if you are using MySQL 5.x, be aware of the auto-increment field rollback issue. This issue has been well resolved in MySQL 8.x. Of course, MySQL 8.x has many other benefits, including numerous optimizations and adjustments in both functionality and performance. Therefore, it is highly recommended to use MySQL 8.x. For high-concurrency database access scenarios, `AUTO_INCREMENT` not only has performance issues but can also produce duplicate IDs in multi-machine setups. In such scenarios, using distributed ID generation algorithms (such as SnowFlake, TinyID, etc.) is the best choice. Interested readers can research this on their own.

### Dropping and Modifying Tables

Below, using the student table as an example, we will explain how to drop and modify tables. To drop a table, use `drop table` as shown below.

```SQL
drop table `tb_student`;
```

Or

```SQL
drop table if exists `tb_student`;
```

Note that if the student table already contains data and that data is referenced by other tables, the student table cannot be dropped; otherwise, the above operation will result in an error. In the next lesson, we will explain how to insert data into tables, and you can try whether the student table can be dropped successfully.

To modify a table, use `alter table`. This can be broken down into the following scenarios:

Modify a table by adding a new column, for example, adding a phone number column to the student table.

```SQL
alter table `tb_student` add column `stu_tel` varchar(20) not null comment 'Phone Number';
```

> **Note**: If you specify a NOT NULL constraint when adding a column, the student table must not have any data; otherwise, the existing data will not have a value for the `stu_tel` column, violating the NOT NULL constraint. Alternatively, you can use a default value constraint when adding the column to solve this problem.

Modify a table by dropping a specified column, for example, removing the phone number column added above.

```SQL
alter table `tb_student` drop column `stu_tel`;
```

Modify a table by changing the data type of a column, for example, changing `stu_sex` in the student table to a character type.

```SQL
alter table `tb_student` modify column `stu_sex` char(1) not null default 'M' comment 'Gender';
```

Modify a table by renaming a column, for example, renaming `stu_sex` to `stu_gender` in the student table.

```SQL
alter table `tb_student` change column `stu_sex` `stu_gender` boolean default 1 comment 'Gender';
```

Modify a table by dropping a constraint, for example, removing the foreign key constraint on the `col_id` column in the student table.

```SQL
alter table `tb_student` drop foreign key `fk_student_col_id`;
```

Modify a table by adding a constraint, for example, adding a foreign key constraint to the `col_id` column in the student table.

```SQL
alter table `tb_student` add foreign key (`col_id`) references `tb_college` (`col_id`);
```

Or

```SQL
alter table `tb_student` add constraint `fk_student_col_id` foreign key (`col_id`) references `tb_college` (`col_id`);
```

> **Note**: When adding a foreign key constraint, you can also use `on update` and `on delete` to specify what should happen when the referenced table undergoes delete and update operations. Both default to `restrict`, meaning that if a foreign key constraint exists, the referenced data cannot be updated or deleted. Besides `restrict`, possible values also include `cascade` (cascading operation) and `set null` (set to null). Interested readers can research this on their own.

Modify a table by renaming it, for example, renaming the student table to `tb_stu_info`.

```SQL
alter table `tb_student` rename to `tb_stu_info`;
```

> **Tip**: Generally, do not easily modify database or table names.
