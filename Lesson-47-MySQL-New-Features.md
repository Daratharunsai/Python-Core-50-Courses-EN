## Lesson 47: MySQL New Features

#### JSON Type

Many developers often find structured storage lacking in flexibility when using relational databases for data persistence, because all columns and their corresponding data types must be designed in advance. During business development and changes, modifying the table structure is definitely troublesome and unpleasant. Starting from MySQL 5.7, MySQL introduced support for the JSON data type (MySQL 8.0 solved the JSON log performance bottleneck). Making good use of the JSON type essentially breaks the boundary between relational and non-relational databases, bringing more convenience to data persistence operations.

The JSON type is mainly divided into JSON objects and JSON arrays, as shown below.

1. JSON objects

```JSON
{"name": "Luo Hao", "tel": "13122335566", "QQ": "957658"}
```

2. JSON arrays

```JSON
[1, 2, 3]
```

```JSON
[{"name": "Luo Hao", "tel": "13122335566"}, {"name": "Wang Dachui", "QQ": "123456"}]
```

Where is the JSON type needed? Here is a simple example. Many products now support multiple login methods, such as phone number, WeChat, QQ, Sina Weibo, etc. However, users are usually not required to provide all of this information. With traditional design, multiple columns would need to be created to correspond to multiple login methods, and these columns might need to allow null values — clearly not a good choice. On the other hand, if the product adds another login method, the previous table structure must be modified, which is even more painful. However, with the JSON type, the above problem is easily solved. We can create a design as shown below.

```SQL
create table `tb_test`
(
`user_id` bigint unsigned,
`login_info` json,
primary key (`user_id`)
) engine=innodb;

insert into `tb_test` values 
    (1, '{"tel": "13122335566", "QQ": "654321", "wechat": "jackfrued"}'),
    (2, '{"tel": "13599876543", "weibo": "wangdachui123"}');
```

To query a user's phone number and WeChat ID, use the following SQL statement.

```SQL
select 
    `user_id`,
    json_unquote(json_extract(`login_info`, '$.tel')) as 手机号,
    json_unquote(json_extract(`login_info`, '$.wechat')) as 微信 
from `tb_test`;
```

```
+---------+-------------+-----------+
| user_id | 手机号      | 微信       |
+---------+-------------+-----------+
|       1 | 13122335566 | jackfrued |
|       2 | 13599876543 | NULL      |
+---------+-------------+-----------+
```

Because JSON type is supported, MySQL also provides supporting functions for processing JSON data, like `json_extract` and `json_unquote` used above. Of course, the SQL above also has a more convenient syntax, as shown below.

```SQL
select 
	`user_id`,
    `login_info` ->> '$.tel' as 手机号,
    `login_info` ->> '$.wechat' as 微信
from `tb_test`;
```

As another example, if our product needs to implement a user profiling feature (tagging users), and then recommend services or products based on user profiles, we can also use the JSON type to store user profile data. Sample code is shown below.

Create a tag table.

```SQL
create table `tb_tags`
(
`tag_id` int unsigned not null comment 'Tag ID',
`tag_name` varchar(20) not null comment 'Tag name',
primary key (`tag_id`)
) engine=innodb;

insert into `tb_tags` (`tag_id`, `tag_name`) 
values
    (1, 'Born in 70s'),
    (2, 'Born in 80s'),
    (3, 'Born in 90s'),
    (4, 'Born in 00s'),
    (5, 'Loves sports'),
    (6, 'Highly educated'),
    (7, 'Petty bourgeoisie'),
    (8, 'Has a house'),
    (9, 'Has a car'),
    (10, 'Loves watching movies'),
    (11, 'Loves online shopping'),
    (12, 'Frequently orders takeout');
```

Tag users.

```SQL
create table `tb_users_tags`
(
`user_id` bigint unsigned not null comment 'User ID',
`user_tags` json not null comment 'User tags'
) engine=innodb;

insert into `tb_users_tags` values 
    (1, '[2, 6, 8, 10]'),
    (2, '[3, 10, 12]'),
    (3, '[3, 8, 9, 11]');
```

Next, we use a set of queries to understand the cleverness of the JSON type.

1. Query user IDs who love watching movies (have tag `10`).

    ```SQL
    select `user_id` from `tb_users_tags` where 10 member of (`user_tags`->'$');
    ```

2. Query user IDs who love watching movies (have tag `10`) and were born in the 80s (have tag `2`).

    ```SQL
    select `user_id` from `tb_users_tags` where json_contains(`user_tags`->'$', '[2, 10]');
    ```

3. Query user IDs who love watching movies or were born in the 80s or 90s.

    ```SQL
    select `user_id` from `tb_users_tags` where json_overlaps(user_tags->'$', '[2, 3, 10]');
    ```

> **Note**: The queries above use the `member of` predicate and two JSON functions. `json_contains` checks whether a JSON array contains the specified elements, while `json_overlaps` checks whether a JSON array overlaps with the specified array.

#### Window Functions

MySQL has supported window functions since version 8.0. Most commercial databases and some open-source databases already supported window functions, also known as OLAP (Online Analytical Processing) functions. As the name suggests, they are related to statistics and analysis. To help everyone understand window functions, let's first explain the concept of a window.

A window can be thought of as a collection of records. A window function is a special function that executes over a set of records that meet certain conditions. For each record, the function is executed within this window. Window functions are easily confused with the aggregate functions discussed earlier. The main difference is that aggregate functions aggregate multiple records into one record, while window functions execute for each record, and the number of records does not change after execution. Window functions are not just a few functions; they are a complete syntax. Functions are only part of this syntax. The basic syntax is as follows:

```SQL
<window function> over (partition by <column for grouping> order by <column for sorting>)
```

In the syntax above, the position of the window function can hold the following two types of functions:

1. Dedicated window functions, including: `lead`, `lag`, `first_value`, `last_value`, `rank`, `dense_rank`, and `row_number`, etc.
2. Aggregate functions, including: `sum`, `avg`, `max`, `min`, and `count`, etc.

Below are a few simple examples of using window functions. We will directly use the hrs database created in the previous lesson.

Example 1: Query the names and monthly salaries of employees ranked 4th to 6th by monthly salary in descending order.

```SQL
select * from (
	select 
		`ename`, `sal`,
		row_number() over (order by `sal` desc) as `rank`
	from `tb_emp`
) `temp` where `rank` between 4 and 6;
```

The function `row_number()` used above generates a row number for each record. In practice, it can be replaced with `rank()` or `dense_rank()` as needed. The differences between the three can be found in the official documentation or by reading [*A Simple Guide to SQL Window Functions*](https://zhuanlan.zhihu.com/p/92654574). In versions before MySQL 8, similar operations could be accomplished as follows.

 ```SQL
select `rank`, `ename`, `sal` from (
        select @a:=@a+1 as `rank`, `ename`, `sal` 
       from `tb_emp`, (select @a:=0) as t1 order by `sal` desc
) as `temp` where `rank` between 4 and 6;
 ```

Example 2: Query the names and department names of the top two highest-paid employees in each department.

```SQL
select `ename`, `sal`, `dname` 
from (
    select 
        `ename`, `sal`, `dno`,
        rank() over (partition by `dno` order by `sal` desc) as `rank`
    from `tb_emp`
) as `temp` natural join `tb_dept` where `rank`<=2;
```

Note: In versions before MySQL 8, similar operations could be accomplished as follows.

```SQL
select `ename`, `sal`, `dname` from `tb_emp` as `t1` 
natural join `tb_dept` 
where (
   select count(*) from `tb_emp` as `t2` 
   where `t1`.`dno`=`t2`.`dno` and `t2`.`sal`>`t1`.`sal` 
)<2 order by `dno` asc, `sal` desc;
```
