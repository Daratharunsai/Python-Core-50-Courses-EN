## Lesson 45: Indexes

Indexes are the most important means of improving query performance in relational databases. An index in a relational database is like the table of contents of a book. Imagine trying to find a specific topic in a book without a table of contents — what a terrible experience that would be! We would have to flip through every page to determine where that topic is located. Creating an index incurs storage space overhead, just as a book's table of contents takes up some pages, but the reduction in query time gained by sacrificing space is very significant.

All data type columns in MySQL databases can be indexed. For MySQL 8.0's InnoDB storage engine, it supports three types of indexes: B+ tree indexes, full-text indexes, and R-tree indexes. Here, we only introduce the most widely used B+ tree index. The reason for using B+ trees is simple: it is currently the most efficient data structure for disk-based mass data storage and sorting. A B+ tree is a [balanced tree](https://zh.wikipedia.org/zh-cn/%E5%B9%B3%E8%A1%A1%E6%A0%91), typically with a height of 3 or 4, yet it can store from millions to billions of data items. Querying a single piece of data from this amount of data requires only 3 or 4 I/O operations.

A B+ tree consists of root nodes, internal nodes, and leaf nodes, where leaf nodes store the sorted data. Since records are sorted on the index, binary search can be used within a leaf node to find data, which is very efficient. When data is very small, the B+ tree has only one root node, and data is stored on that root node. As records increase, the B+ tree splits, and the root node no longer stores data but provides pointers to access the next level of nodes, helping to quickly determine which leaf node the data is on.

When creating a two-dimensional table, we usually specify a primary key column, and an index is created by default on the primary key column. For MySQL's InnoDB storage engine, because it uses an index-organized table data storage structure, the index on the primary key is the entire table's data, and this type of index is called a **clustered index**. Obviously, a table can only have one clustered index, otherwise the table's data would have to be stored multiple times. Indexes we create ourselves are secondary indexes, more commonly called **non-clustered indexes**. Non-clustered indexes we define can only locate the primary key of a record. When retrieving data, it may be necessary to query through the clustered index on the primary key again — a phenomenon known as "back to the table." Therefore, retrieving data through non-clustered indexes is usually slower than using clustered indexes.

Next, we use a simple example to illustrate the significance of indexes. For example, we want to find a student by their name — a scenario frequently encountered in actual development, just like finding a product by its name. We can use MySQL's `explain` keyword to view the SQL execution plan (the specific steps the database takes to execute the SQL statement).

```SQL
explain select * from tb_student where stuname='林震南'\G
```

```
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
        table: tb_student
   partitions: NULL
         type: ALL
possible_keys: NULL
          key: NULL
      key_len: NULL
          ref: NULL
         rows: 11
     filtered: 10.00
        Extra: Using where
1 row in set, 1 warning (0.00 sec)
```

In the SQL execution plan above, several items are worth noting:

1. `select_type`: The type of query.
    - `SIMPLE`: Simple SELECT, no UNION or subquery needed.
    - `PRIMARY`: If the query contains subqueries, the outermost SELECT is marked as PRIMARY.
    - `UNION`: The second or subsequent SELECT statements in a UNION operation.
    - `SUBQUERY`: The first SELECT in a subquery.
    - `DERIVED`: The SELECT subquery of a derived table.
2. `table`: The table the query refers to.
3. `type`: The way MySQL finds matching rows in the table, also called the access type, including: `ALL` (full table scan), `index` (full index scan, traversing only the index tree), `range` (index range scan), `ref` (non-unique index scan), `eq_ref` (unique index scan), `const` / `system` (constant-level query), `NULL` (no need to access table or index). Among all access types, `ALL` is clearly the worst performer, as it means scanning every row in the table to find matching rows.
4. `possible_keys`: Indexes MySQL could potentially use, but it **may not actually use them**.
5. `key`: The index MySQL actually uses. If it is `NULL`, no index was used.
6. `key_len`: The length of the index used. Shorter is definitely better, as long as it does not affect the query.
7. `rows`: The number of rows the execution needs to scan. This is an **estimated value**.
8. `extra`: Additional information about the query.
    - `Using filesort`: MySQL cannot use the index to complete the sort operation.
    - `Using index`: Only index information is used without further table lookup to get more data.
    - `Using temporary`: MySQL needs a temporary table to store the result set, commonly used in grouping and sorting.
    - `Impossible where`: The `where` clause results in no matching rows.
    - `Distinct`: MySQL stops searching for more rows for the current row combination after finding the first match.
    - `Using where`: The queried column is not covered by the index, and the filter condition is not the leading column of the index.

From the execution plan above, we can see that querying a student by name performs a full table scan. Needless to say, this query performance is very poor, especially when the table has many rows. If we frequently need to look up students by name, we should create an index on the corresponding column to speed up the query.

```SQL
create index idx_student_name on tb_student(stuname);
```

Let's check the execution plan for the same SQL again.

```SQL
explain select * from tb_student where stuname='林震南'\G
```

```
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
        table: tb_student
   partitions: NULL
         type: ref
possible_keys: idx_student_name
          key: idx_student_name
      key_len: 62
          ref: const
         rows: 1
     filtered: 100.00
        Extra: NULL
1 row in set, 1 warning (0.00 sec)
```

Notice that after creating the index on the student name, the query is no longer a full table scan but an index-based query, and only one row is scanned. This significantly improves query performance. MySQL also allows creating prefix indexes, i.e., creating an index on the first N characters of an indexed field. This reduces the space occupied by the index (but saving space may waste time — **time and space are irreconcilable contradictions**), as shown below.

```SQL
create index idx_student_name_1 on tb_student(stuname(1));
```

The index above is effectively created based on the first character of the student's name. Let's look at the SQL execution plan again.

```SQL
explain select * from tb_student where stuname='林震南'\G
```

```
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
        table: tb_student
   partitions: NULL
         type: ref
possible_keys: idx_student_name
          key: idx_student_name
      key_len: 5
          ref: const
         rows: 2
     filtered: 100.00
        Extra: Using where
1 row in set, 1 warning (0.00 sec)
```

You may have noticed that this time the number of rows scanned is 2, because there are two students with the surname "Lin" in the student table. If we only use the first character of the name as the index, the query will find these two rows through the index.

To delete an index, use the following SQL.

```SQL
alter table tb_student drop index idx_student_name;
```

Or

```SQL
drop index idx_student_name on tb_student;
```

When creating indexes, we can also use composite indexes and function indexes (supported since MySQL 5.7). Using composite indexes well to achieve **index covering** can reduce unnecessary sorting and back-to-table operations, which can multiply query performance. Interested readers can research this further.

Here is a summary of index design principles:

1. The **most suitable** columns for indexing are those that appear in the **WHERE clause** and join clauses.
2. The higher the cardinality of the indexed column (more distinct values, fewer duplicates), the better the index effect.
3. Using **prefix indexes** can reduce the space occupied by the index, allowing more indexes to be cached in memory.
4. **More indexes are not always better**. Although indexes speed up read operations (queries), write operations (insert, delete, update) become slower because data changes cause index updates, just as adding or removing book chapters requires updating the table of contents.
5. When using the InnoDB storage engine, regular indexes on a table store the primary key value, so the **primary key should be as short a data type as possible**. This effectively reduces the space occupied by indexes and improves the caching effect of indexes.

Finally, one more thing to note: InnoDB uses B-tree indexes. For numeric columns, in addition to equality comparisons, indexes are still effective when using `>`, `<`, `>=`, `<=`, `BETWEEN...AND...`, `<>`. For string columns, if a fuzzy query does not start with a wildcard, the index still works. However, other situations will cause the index to become invalid, which likely means a full table scan.
