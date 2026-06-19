## Lesson 43: SQL in Detail - DQL

Next, we will use the school course selection system database created earlier to explain the application of DQL. DQL is very important for both developers and data analysts, as it determines whether we can obtain the data we need from relational databases. It is recommended to re-execute the DDL for creating the database and tables from the lesson before last, and the DML for inserting data from the last lesson, to ensure the tables and data are correct before executing the following operations.

```SQL
use `school`;

-- 01. Query all information for all students
select *
  from tb_student;
  
select stu_id
     , stu_name
     , stu_sex
     , stu_birth
     , stu_addr
     , col_id
  from tb_student;

-- 02. Query student ID, name, and hometown (projection and alias)
select stu_id as 学号
     , stu_name as 姓名
     , stu_addr as 籍贯
  from tb_student;

-- 03. Query the names and credits of all courses (projection and alias)
select cou_name as 课程名称
     , cou_credit as 学分
  from tb_course;

-- 04. Query the names and birth dates of all female students (data filtering)
select stu_name
     , stu_birth
  from tb_student
 where stu_sex = 0;

-- 05. Query the names and birth dates of female students from "Sichuan Chengdu" (data filtering)
select stu_name
     , stu_birth
  from tb_student
 where stu_sex = 0 and stu_addr = '四川成都';

-- 06. Query students from "Sichuan Chengdu" or female students (data filtering)
select stu_name
     , stu_birth
  from tb_student
 where stu_sex = 0 or stu_addr = '四川成都';

-- 07. Query the names, genders, and birth dates of students born in the 1980s (data filtering)
select stu_name
     , stu_sex
     , stu_birth
  from tb_student
 where '1980-1-1' <= stu_birth and stu_birth <= '1989-12-31';
 
select stu_name
     , stu_sex
     , stu_birth
  from tb_student
 where stu_birth between '1980-1-1' and '1989-12-31';

-- MySQL dialect
select stu_name
     , if(stu_sex, '男', '女') as stu_sex
     , stu_birth
  from tb_student
 where stu_birth between '1980-1-1' and '1989-12-31';

select stu_name
     , case stu_sex 
            when 1 then '男' 
            else '女'
	   end as stu_sex
     , stu_birth
  from tb_student
 where stu_birth between '1980-1-1' and '1989-12-31';

-- 08. Query the names and credits of courses with credits greater than 2 (data filtering)
select cou_name
     , cou_credit
  from tb_course
 where cou_credit > 2;

-- 09. Query the names and credits of courses with odd credits (data filtering)
select cou_name
     , cou_credit
   from tb_course
 where cou_credit mod 2 <> 0;

-- 10. Query the student IDs of students who scored above 90 in course 1111 (data filtering)
select stu_id
  from tb_record
 where cou_id = 1111 and score > 90;

-- 11. Query the name and gender of the student named "Yang Guo"
select stu_name
     , stu_sex
   from tb_student
 where stu_name = '杨过';
    
-- 12. Query the names and genders of students with surname "Yang" (fuzzy query)
-- wild card - % - represents zero or any number of characters
select stu_name
     , stu_sex
   from tb_student
 where stu_name like '杨%';

-- 13. Query the names and genders of students with surname "Yang" and a two-character name (fuzzy query)
-- wild card - _ - matches exactly one character
select stu_name
     , stu_sex
   from tb_student
 where stu_name like '杨_';

-- 14. Query the names and genders of students with surname "Yang" and a three-character name (fuzzy query)
select stu_name
     , stu_sex
   from tb_student
 where stu_name like '杨__';

-- 15. Query the names of students whose name contains "不" or "嫣" (fuzzy query)
select stu_name
  from tb_student
 where stu_name like '%不%' or stu_name like '%嫣%';
 
select stu_name
  from tb_student
 where stu_name like '%不%'
 union
select stu_name
  from tb_student
 where stu_name like '%嫣%';
 
update tb_student
   set stu_name = '岳不嫣'
 where stu_id = 1572;

select stu_name
  from tb_student
 where stu_name like '%不%'
 union all
select stu_name
  from tb_student
 where stu_name like '%嫣%';

-- 16. Query the names of students with surname "Yang" or "Lin" and a three-character name (regex fuzzy query)
-- regular expression
select stu_name
  from tb_student
 where stu_name regexp '[杨林][\\u4e00-\\u9fa5]{2}';

-- 17. Query the names of students without registered hometown (null handling)
select stu_name
  from tb_student
 where stu_addr is null or trim(stu_addr) = '';
 
update tb_student
   set stu_addr = ' '
 where stu_id = 1572;

-- 18. Query the names of students with registered hometown (null handling)
select stu_name
  from tb_student
 where stu_addr is not null and trim(stu_addr) <> '';

-- 19. Query all distinct dates of student course selections (deduplication)
select distinct sel_date
  from tb_record;

-- 20. Query distinct hometowns of students (null handling and deduplication)
select distinct stu_addr
  from tb_student
 where stu_addr is not null and trim(stu_addr) <> '';

-- 21. Query male students' names and birth dates, sorted by age from oldest to youngest (sorting)
-- ascending / descending
select stu_name
     , stu_birth
  from tb_student
 where stu_sex = 1
 order by stu_birth asc;

-- 22. Convert birth dates to age in the query above (date functions, numeric functions)
-- Get current date: curdate()
-- Calculate time difference: timestampdiff(unit, date1, date2)
select stu_name
     , timestampdiff(year, stu_birth, curdate()) as stu_age
  from tb_student
 where stu_sex = 1
 order by stu_age desc;

-- Aggregate functions: max / min / avg / sum / count / std / variance
-- Aggregate functions automatically ignore null values
-- 23. Query the birth date of the oldest student (aggregate function)
select min(stu_birth)
  from tb_student;

-- 24. Query the birth date of the youngest student (aggregate function)
select max(stu_birth)
  from tb_student;

-- 25. Query the highest exam score for course 1111 (aggregate function)
select max(score)
  from tb_record
 where cou_id = 1111;

-- 26. Query the lowest exam score for student 1001 (aggregate function)
select min(score)
  from tb_record
 where stu_id = 1001;

-- 27. Query the average exam score and standard deviation for student 1001 (aggregate function)
-- Rounding function: round(num, n)
select round(avg(score), 1) as avg_score
     , round(std(score), 4) as std_score
  from tb_record
 where stu_id = 1001;

-- 28. Query the average exam score for student 1001, treating null values as 0 (aggregate function)
select sum(score) / count(*)
  from tb_record
 where stu_id = 1001;

-- 29. Query the count of male and female students (grouping and aggregate functions)
select case stu_sex when 1 then '男' else '女' end as stu_sex
     , count(*) as total
  from tb_student
 group by stu_sex;

-- 30. Query the number of students in each college (grouping and aggregate functions)
select col_id
     , count(*) as total
  from tb_student
 group by col_id
   with rollup;

-- 31. Query the number of male and female students in each college (grouping and aggregate functions)
select col_id
     , case stu_sex when 1 then '男' else '女' end as stu_sex
     , count(*) as total
  from tb_student
 group by col_id, stu_sex;

-- 32. Query student IDs and average scores of students who selected courses (grouping and aggregate functions)
select stu_id
     , round(avg(score), 1) as avg_score
  from tb_record
 group by stu_id;

-- 33. Query student IDs and average scores of students with average score >= 90 (grouping and aggregate functions)
-- Conclusion: Use WHERE clause for filtering before grouping, use HAVING clause for filtering after grouping
select stu_id
     , round(avg(score), 1) as avg_score
  from tb_record
 group by stu_id
having avg(score) >= 90;

-- 34. Query student IDs of students who scored > 80 in all courses (grouping and aggregate functions)
select stu_id
  from tb_record
 group by stu_id
having min(score) > 80;

-- Error Code: 1242. Subquery returns more than 1 row
select stu_id
	 , stu_name
  from tb_student
 where stu_id in (select stu_id
					from tb_record
				   group by stu_id
				  having min(score) > 80);

-- 35. Query the name of the oldest student (nested query)
-- Nested query / subquery: using the result of one query as part of another query
select @a := min(stu_birth)
  from tb_student;
  
select stu_name
  from tb_student
 where stu_birth = @a;
 
select stu_name
  from tb_student
 where stu_birth = (select min(stu_birth)
                      from tb_student);

-- 36. Query the names of students who selected more than two courses (nested query / grouping / data filtering)
select stu_name
  from tb_student
 where stu_id in (select stu_id
                    from tb_record
                   group by stu_id
                  having count(*) > 2);

-- 37. Query student names, birth dates, and college names (join query)
select stu_name
     , stu_birth
     , col_name
  from tb_student, tb_college
 where tb_student.col_id = tb_college.col_id;

select stu_name
     , stu_birth
     , col_name
  from tb_student inner join tb_college
       on tb_student.col_id = tb_college.col_id;

select stu_name
     , stu_birth
     , col_name
  from tb_student natural join tb_college;

-- 38. Query student names, course names, and scores (join query)
select stu_name
     , cou_name
     , score
  from tb_student, tb_course, tb_record
 where tb_student.stu_id = tb_record.stu_id
       and tb_course.cou_id = tb_record.cou_id
       and score is not null;

select stu_name
     , cou_name
     , score
  from tb_student 
	   inner join tb_record
           on tb_student.stu_id = tb_record.stu_id
	   inner join tb_course
           on tb_course.cou_id = tb_record.cou_id
 where score is not null;
 
select stu_name
     , cou_name
     , score
  from tb_student 
       natural join tb_record 
	   natural join tb_course
 where score is not null;
 
-- 39. Sort the above query results by course and score, and get the top 5 records (pagination)
select stu_name
     , cou_name
     , score
  from tb_student 
       natural join tb_record 
	   natural join tb_course
 where score is not null
 order by cou_id asc, score desc
 limit 5;

-- 40. Sort the above query results by course and score, and get records 6-10 (pagination)
select stu_name
     , cou_name
     , score
  from tb_student 
       natural join tb_record 
	   natural join tb_course
 where score is not null
 order by cou_id asc, score desc
 limit 5
offset 5;

-- 41. Sort the above query results by course and score, and get records 11-15 (pagination)
select stu_name
     , cou_name
     , score
  from tb_student 
       natural join tb_record 
	   natural join tb_course
 where score is not null
 order by cou_id asc, score desc
 limit 5
offset 10;

-- 42. Query student names and average scores of students who selected courses (nested query and join query)
select stu_name
     , avg_score
  from tb_student
       natural join (select stu_id
					     , avg(score) as avg_score
					  from tb_record
					 group by stu_id) as tmp;

-- 43. Query student names and the number of courses they selected (nested query and join query)
select stu_name
     , total
  from tb_student
       inner join (select stu_id
					   , count(*) as total
					from tb_record
				   group by stu_id) as tmp
	       on tb_student.stu_id = tmp.stu_id;

-- 44. Query all students' names and the number of courses they selected (left outer join and nested query)
-- Left outer join: returns all rows from the left table, fills with null where no match is found in the right table
-- Right outer join: returns all rows from the right table, fills with null where no match is found in the left table
-- Full outer join: returns all rows from both tables even if there is no match, MySQL does not support full outer join
select stu_name
     , coalesce(total, 0) as total
  from tb_student
       left join (select stu_id
				      , count(*) as total
				   from tb_record
				  group by stu_id) as tmp
	       on tb_student.stu_id = tmp.stu_id;

-- 45. Query the names of students who did not select any courses (left outer join and data filtering)
select stu_name
  from tb_student
       left join tb_record
	       on tb_student.stu_id = tb_record.stu_id
 where tb_record.stu_id is null;
```

A few things to note about the DQL above:

1. The current version of MySQL does not support full outer join. We can achieve the effect of full outer join by using the `union` operation to combine the results of left outer join and right outer join. You can deepen your understanding of join operations through the diagram below.

   <img src="http://localhost/mypic/20211121135117.png" style="zoom:50%">

2. MySQL supports multiple types of operators, including: arithmetic operators (`+`, `-`, `*`, `/`, `%`), comparison operators (`=`, `<>`, `<=>`, `<`, `<=`, `>`, `>=`, `BETWEEN...AND...`, `IN`, `IS NULL`, `IS NOT NULL`, `LIKE`, `RLIKE`, `REGEXP`), logical operators (`NOT`, `AND`, `OR`, `XOR`), and bitwise operators (`&`, `|`, `^`, `~`, `>>`, `<<`). We can use these operators in DML to process data.

3. When querying data, functions can be used in the `SELECT` statement and its clauses (such as `WHERE`, `ORDER BY`, `HAVING`, etc.). These functions include string functions, numeric functions, date/time functions, flow control functions, etc., as shown in the tables below.

   Common string functions.

   | Function                     | Description                                         |
   | ---------------------------- | --------------------------------------------------- |
   | `CONCAT`                     | Concatenates multiple strings into one string      |
   | `FORMAT`                     | Formats a number as a string with specified decimal places |
   | `FROM_BASE64` / `TO_BASE64`  | BASE64 decode/encode                               |
   | `BIN` / `OCT` / `HEX`        | Converts a number to binary/octal/hex string       |
   | `LOCATE`                     | Finds the position of a substring in a string      |
   | `LEFT` / `RIGHT`             | Returns a specified number of characters from the left/right |
   | `LENGTH` / `CHAR_LENGTH`     | Returns the length of a string in bytes/characters |
   | `LOWER` / `UPPER`            | Returns the lowercase/uppercase form of a string   |
   | `LPAD` / `RPAD`              | Pads the left/right of a string with specified characters |
   | `LTRIM` / `RTRIM`            | Removes leading/trailing spaces from a string      |
   | `ORD` / `CHAR`               | Returns the character code / returns the character for a code |
   | `STRCMP`                     | Compares two strings, returns -1, 0, 1              |
   | `SUBSTRING`                  | Returns a substring within a specified range        |

   Common numeric functions.

   | Function                                                | Description                              |
   | ------------------------------------------------------- | ---------------------------------------- |
   | `ABS`                                                    | Returns the absolute value of a number   |
   | `CEILING` / `FLOOR`                                      | Returns the ceiling/floor of a number    |
   | `CONV`                                                   | Converts a number from one base to another |
   | `CRC32`                                                  | Calculates a cyclic redundancy check code |
   | `EXP` / `LOG` / `LOG2` / `LOG10`                         | Calculates exponent/logarithm            |
   | `POW`                                                    | Raises to the power of                   |
   | `RAND`                                                   | Returns a random number in [0,1)         |
   | `ROUND`                                                  | Returns a number rounded to specified decimal places |
   | `SQRT`                                                   | Returns the square root of a number      |
   | `TRUNCATE`                                               | Truncates a number to specified precision |
   | `SIN` / `COS` / `TAN` / `COT` / `ASIN` / `ACOS` / `ATAN` | Trigonometric functions                  |

   Common date/time functions.

   | Function                         | Description                                 |
   | -------------------------------- | -------------------------------------------- |
   | `CURDATE` / `CURTIME` / `NOW`    | Gets current date/time/datetime              |
   | `ADDDATE` / `SUBDATE`            | Adds/subtracts two date expressions          |
   | `DATE` / `TIME`                  | Extracts date/time from a string             |
   | `YEAR` / `MONTH` / `DAY`         | Extracts year/month/day from a date          |
   | `HOUR` / `MINUTE` / `SECOND`     | Extracts hour/minute/second from a time      |
   | `DATEDIFF` / `TIMEDIFF`          | Returns the difference between two date/time in days/hours |
   | `MAKEDATE` / `MAKETIME`          | Creates a date/time                          |

   Common flow control functions.

   | Function | Description                                         |
   | -------- | --------------------------------------------------- |
   | `IF`     | Returns different values based on a condition       |
   | `IFNULL` | Returns a specified value if NULL, otherwise returns itself |
   | `NULLIF` | Returns NULL if two expressions are equal, otherwise returns the first expression |

   Other common functions.

   | Function                      | Description                           |
   | ----------------------------- | ------------------------------------- |
   | `MD5` / `SHA1` / `SHA2`       | Returns the hash digest of a string   |
   | `CHARSET` / `COLLATION`       | Returns the character set/collation   |
   | `USER` / `CURRENT_USER`       | Returns the current user             |
   | `DATABASE`                    | Returns the current database name    |
   | `VERSION`                     | Returns the current database version |
   | `FOUND_ROWS` / `ROW_COUNT`    | Returns the number of rows found/affected |
   | `LAST_INSERT_ID`              | Returns the last auto-increment primary key value |
   | `UUID` / `UUID_SHORT`         | Returns a universally unique identifier |
