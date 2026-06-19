## Lesson 42: SQL DML Explained

Continuing with the school course selection system database created in the previous lesson, we will now explain the use of DML. DML allows us to insert data into two-dimensional tables (`insert` operation), delete data from two-dimensional tables (`delete` operation), and update data in two-dimensional tables (`update` operation). Before executing DML, let's first switch to the `school` database using the `use` command below.

```SQL
use `school`;
```

### Insert Operation

As the name implies, `insert` is used to insert rows into a two-dimensional table. Insertion methods include: inserting complete rows, inserting partial rows, inserting multiple rows, and inserting query results. We can add a college to the college table using the following SQL.

```SQL
insert into `tb_college` values (default, 'School of Computer Science', 'A place to learn computer science and technology');
```

Since the primary key of the college table is an auto-increment field, we use `default` in the SQL above to indicate that the column should use its default value. We can also achieve the same result using the following approach.

```SQL
insert into `tb_college` (`col_name`, `col_intro`) values ('School of Computer Science', 'A place to learn computer science and technology');
```

We recommend using the latter approach, which specifies which fields to assign values to. This way, you don't have to follow the order of fields as defined in the table creation statement; you can assign values according to the field order given in the tuple before `values`. However, note that except for fields that allow `null` or have default values, all other fields must be listed and assigned values in the tuples after `values`. If you want to insert multiple records at once, you can include multiple tuples after `values` for batch insertion, as shown below.

```SQL
insert into `tb_college` 
    (`col_name`, `col_intro`) 
values 
    ('School of Foreign Languages', 'A college for learning foreign languages'),
    ('School of Economics and Management', 'Benefit the people, govern the country; management science, the way to prosper the nation'),
    ('School of Physical Education', 'Develop sports, strengthen the people\'s physique');
```

When inserting data, note that primary keys cannot be duplicated. If the data you insert has the same primary key as an existing record in the table, the `insert` operation will produce a Duplicate Entry error. Again, if the `insert` operation omits certain columns, those columns must either have default values or allow `null`; otherwise, an error will occur. In business systems, to prevent the `insert` operation from affecting the performance of other operations (mainly the `select` operation to be discussed later), you can add `low_priority` between `insert` and `into` to lower the priority of the `insert` operation. This approach also applies to the `delete` and `update` operations described below.

Suppose there is a table named `tb_temp` with columns `a` and `b` that store college names and college introductions, respectively. We can also obtain data from the `tb_temp` table through a query operation and insert it into the college table, as shown below. The `select` statement is part of DQL, which we mentioned earlier and will explain in detail in the next lesson.

```SQL
insert into `tb_college`
    (`col_name`, `col_intro`)
select `a`, `b` from `tb_temp`;
```

### Delete Operation

If you need to delete data from a table, you can use the `delete` operation. It allows you to delete specific rows or all rows. For example, to delete the college with ID `1`, you can use the following SQL.

```SQL
delete from `tb_college` where col_id=1;
```

Note that the `where` clause in the `delete` operation above is used to specify conditions; only rows that satisfy the conditions will be deleted. If we accidentally write the following SQL, it will delete all records in the college table. This is quite dangerous and is generally not done in real work.

```SQL
delete from `tb_college`;
```

It should be noted that even if all data is deleted, the `delete` operation does not drop the table itself, nor does it reset the value of the `AUTO_INCREMENT` field back to its initial value. If you need to delete all data and reset the `AUTO_INCREMENT` field to its initial value, you can use `truncate table` to perform a table truncation. The essence of `truncate` is to drop the original table and recreate a new one; it is actually faster because it does not need to delete data row by row. However, remember that using `truncate table` to delete data is very dangerous because it deletes all data, and since the original table is already dropped, recovering accidentally deleted data becomes extremely difficult.

### Update Operation

If you need to modify data in a table, you can use the `update` operation. It can be used to update specific rows or all rows. For example, let's change the name "杨过" (Yang Guo) to "杨逍" (Yang Xiao) in the student table. Assume that "杨过" has a student ID of `1001`. The code is as follows.

```SQL
update `tb_student` set `stu_name`='杨逍' where `stu_id`=1001;
```

Note the `where` clause in the SQL above. We use the student ID as the condition to filter the corresponding student, and then modify their name to "杨逍" using the assignment operation. Why not use the name directly as the filter condition? Because there might be multiple students named "杨过" in the student table. If we use `stu_name` as the filter condition, our `update` operation could update multiple records at once, which is certainly not what we want. Another important point is the `set` keyword in the `update` operation. In SQL, `=` does not represent assignment; it is a comparison operator for equality. Only `=` that appears after the `set` keyword has the ability to assign values.

If we also want to modify the student's name and birth date simultaneously, we can modify the above `update` statement slightly, as shown below.

```SQL
update `tb_student` set `stu_name`='杨逍', `stu_birth`='1975-12-29' where `stu_id`=1001;
```

The `update` statement can also use query results to obtain data and update the specified table accordingly. Interested readers can explore this on their own. When writing an `update` statement, a `where` clause is usually included because updating the entire table is rarely needed in real work. Be sure to keep this in mind.

### Complete Data

Below, we provide the complete SQL for inserting data into the five tables of the `school` database.

```SQL
use `school`;

-- Insert college data
insert into `tb_college` 
    (`col_name`, `col_intro`) 
values 
    ('School of Computer Science', 'The School of Computer Science established a computer major in 1958, founded the Computer Science Department in 1981, and established the School of Computer Science in 1998. In May 2005, to further integrate teaching and research resources, the university decided that the School of Computer Science and the School of Software would merge their administrative teams to operate jointly, while maintaining independent teaching and student management. The school has three departments: Computer Science and Technology, Internet of Things Engineering, and Computational Finance; two research institutes: the Institute of Image and Graphics and the Institute of Cyberspace Security (established in 2015); and three teaching experiment centers: the Computer Basic Teaching Experiment Center, the IBM Technology Center, and the Computer Professional Experiment Center.'),
    ('School of Foreign Languages', 'The School of Foreign Languages has 7 teaching units and 6 undergraduate programs that accept both arts and science students. It has 1 first-level doctoral degree authorization point, 3 second-level doctoral degree authorization points, 5 first-level master\'s degree authorization points, 5 second-level master\'s degree authorization points, 5 professional master\'s authorization fields, and 2 professional master\'s degrees (MTI). It has over 210 faculty and staff members, including more than 80 professors and associate professors. The proportion of teachers with doctoral degrees from prestigious domestic and international universities or currently pursuing doctoral degrees exceeds 60% of the full-time faculty.'),
    ('School of Economics and Management', 'The School of Economics was formerly the Economics Department founded in 1905. Deceased economists Peng Dixian, Zhang Yujiu, Jiang Xuemo, Hu Jichuang, Tao Dayong, Hu Daiguang, and contemporary scholar Liu Shibai have taught or studied here.');

-- Insert student data
insert into `tb_student` 
    (`stu_id`, `stu_name`, `stu_sex`, `stu_birth`, `stu_addr`, `col_id`) 
values
    (1001, 'Yang Guo', 1, '1990-3-4', 'Changsha, Hunan', 1),
    (1002, 'Ren Woxing', 1, '1992-2-2', 'Changsha, Hunan', 1),
    (1033, 'Wang Yuyan', 0, '1989-12-3', 'Chengdu, Sichuan', 1),
    (1572, 'Yue Buqun', 1, '1993-7-19', 'Xianyang, Shaanxi', 1),
    (1378, 'Ji Yanran', 0, '1995-8-12', 'Mianyang, Sichuan', 1),
    (1954, 'Lin Pingzhi', 1, '1994-9-20', 'Putian, Fujian', 1),
    (2035, 'Dongfang Bubai', 1, '1988-6-30', null, 2),
    (3011, 'Lin Zhennan', 1, '1985-12-12', 'Putian, Fujian', 3),
    (3755, 'Xiang Shaolong', 1, '1993-1-25', 'Chengdu, Sichuan', 3),
    (3923, 'Yang Buhui', 0, '1985-4-17', 'Chengdu, Sichuan', 3);

-- Insert teacher data
insert into `tb_teacher` 
    (`tea_id`, `tea_name`, `tea_title`, `col_id`) 
values 
    (1122, 'Zhang Sanfeng', 'Professor', 1),
    (1133, 'Song Yuanqiao', 'Associate Professor', 1),
    (1144, 'Yang Xiao', 'Associate Professor', 1),
    (2255, 'Fan Yao', 'Associate Professor', 2),
    (3366, 'Wei Yixiao', default, 3);

-- Insert course data
insert into `tb_course` 
    (`cou_id`, `cou_name`, `cou_credit`, `tea_id`) 
values 
    (1111, 'Python Programming', 3, 1122),
    (2222, 'Web Front-end Development', 2, 1122),
    (3333, 'Operating Systems', 4, 1122),
    (4444, 'Computer Networks', 2, 1133),
    (5555, 'Compiler Principles', 4, 1144),
    (6666, 'Algorithms and Data Structures', 3, 1144),
    (7777, 'Business French', 3, 2255),
    (8888, 'Cost Accounting', 2, 3366),
    (9999, 'Auditing', 3, 3366);

-- Insert enrollment record data
insert into `tb_record` 
    (`stu_id`, `cou_id`, `sel_date`, `score`) 
values 
    (1001, 1111, '2017-09-01', 95),
    (1001, 2222, '2017-09-01', 87.5),
    (1001, 3333, '2017-09-01', 100),
    (1001, 4444, '2018-09-03', null),
    (1001, 6666, '2017-09-02', 100),
    (1002, 1111, '2017-09-03', 65),
    (1002, 5555, '2017-09-01', 42),
    (1033, 1111, '2017-09-03', 92.5),
    (1033, 4444, '2017-09-01', 78),
    (1033, 5555, '2017-09-01', 82.5),
    (1572, 1111, '2017-09-02', 78),
    (1378, 1111, '2017-09-05', 82),
    (1378, 7777, '2017-09-02', 65.5),
    (2035, 7777, '2018-09-03', 88),
    (2035, 9999, '2019-09-02', null),
    (3755, 1111, '2019-09-02', null),
    (3755, 8888, '2019-09-02', null),
    (3755, 9999, '2017-09-01', 92);
```

> **Note**: The `insert` statements above use batch processing to insert data, which is more efficient for inserting data.
