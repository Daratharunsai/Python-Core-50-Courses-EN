## Lesson 44: SQL in Detail - DCL

Database servers usually contain very important data. Access control can ensure the security of this data, and DCL is the solution to this problem. DCL allows granting access permissions to specified users or revoking specified permissions from specified users. DCL is very important for database administrators because user permission management is related to the security of the database. Simply put, we can use DCL to allow trusted users to access the database, prevent untrusted users from accessing the database, and also minimize each visitor's permissions (making permissions just enough for their needs).

### Creating Users

We can use the following SQL to create a user and specify their access password.

```SQL
create user 'wangdachui'@'%' identified by 'Wang.618';
```

The SQL above creates a user named wangdachui with the access password Wang.618. This user can access the database server from any host because the `@` is followed by the wildcard `%` which represents any number of characters. To restrict the wangdachui user to only access the database server from hosts on the 192.168.0.x subnet, you can modify the SQL statement as follows.

```SQL
drop user if exists 'wangdachui'@'%';

create user 'wangdachui'@'192.168.0.%' identified by 'Wang.618';
```

At this point, if we use the wangdachui account to access the database server, we can hardly do anything because the account has no operation permissions.

### Granting Permissions

We use the following statement to grant wangdachui the permission to query the college table (`tb_college`) in the school database.

```SQL
grant select on `school`.`tb_college` to 'wangdachui'@'192.168.0.%';
```

We can also let wangdachui have query permission on all objects in the school database, as shown below.

```SQL
grant select on `school`.* to 'wangdachui'@'192.168.0.%';
```

If we want wangdachui to also have insert, delete, and update permissions, we can do the following.

```SQL
grant insert, delete, update on `school`.* to 'wangdachui'@'192.168.0.%';
```

If we also want to grant wangdachui DDL permissions, we can use the following SQL.

```SQL
grant create, drop, alter on `school`.* to 'wangdachui'@'192.168.0.%';
```

If we want the wangdachui account to have all operation permissions on all objects in all databases, we can execute the following. However, generally we would not do this because, as mentioned before, permissions should be just enough for the task; a regular account should not have such extensive permissions.

```SQL
grant all privileges on *.* to 'wangdachui'@'192.168.0.%';
```

### Revoking Permissions

To revoke wangdachui's insert, delete, and update permissions on the school database, use the following operation.

```SQL
revoke insert, delete, update on `school`.* from 'wangdachui'@'192.168.0.%';
```

To revoke all permissions, proceed as follows.

```SQL
revoke all privileges on *.* from 'wangdachui'@'192.168.0.%';
```

It should be noted that since the database may cache user permissions, you can execute the following statement after granting or revoking permissions to make the new permissions take effect immediately.

```SQL
flush privileges;
```
