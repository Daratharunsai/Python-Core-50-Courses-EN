## Lesson 40: Relational Databases and MySQL Overview

### Overview of Relational Databases

1. Data Persistence - Saving data to a storage medium that can retain data for a long time, so data is not lost even when power is off.

2. Database History - Network databases, hierarchical databases, relational databases, NoSQL databases, NewSQL databases.

   > In 1970, IBM researcher E.F. Codd published a paper titled *A Relational Model of Data for Large Shared Data Banks* in *Communication of the ACM*, proposing the concept of the **relational model** and laying the theoretical foundation for the relational model. Later, Codd published several more articles discussing normalization theory and the 12 criteria for measuring relational systems, establishing the theoretical basis for relational databases using mathematics.

3. Characteristics of Relational Databases.

   - Theoretical Foundation: **Relational Algebra** (relational operations, set theory, first-order predicate logic).

   - Concrete Representation: Data is organized in **two-dimensional tables** (with rows and columns).

   - Programming Language: **Structured Query Language** (SQL).

4. ER Model (Entity-Relationship Model) and Conceptual Model Diagrams.

   **ER Model**, short for **Entity-Relationship Model**, was proposed by Chinese-American computer scientist Peter Pin-Shan Chen. It is a high-level description of conceptual data models, as shown in the figure below.

   <img src="https://github.com/jackfrued/mypic/raw/master/20210826003119.png" width="75%">

   - Entity - Rectangle
   - Attribute - Ellipse
   - Relationship - Diamond
   - Multiplicity - 1:1 (one-to-one) / 1:N (one-to-many) / M:N (many-to-many)

   In actual project development, we can use database modeling tools (such as PowerDesigner) to draw conceptual data models (which are essentially ER models), then set the target database system, convert the conceptual model into a physical model, and finally generate the SQL for creating two-dimensional tables (many tools can export SQL or directly generate tables based on our designed physical model diagram and the specified target database).

   ![](https://github.com/jackfrued/mypic/raw/master/20210826003212.png)

5. Relational Database Products.
   - [Oracle](https://www.oracle.com/index.html) - Currently the most widely used database management system in the world. As a general-purpose database system, it has complete data management functionality; as a relational database, it is a fully relational product; as a distributed database, it implements distributed processing capabilities. In Oracle's latest 12c version, a multi-tenant architecture is introduced, making it easy to deploy and manage database clouds.
   - [DB2](https://www.ibm.com/analytics/us/en/db2/) - A relational database product developed by IBM, mainly running on Unix (including IBM's own [AIX](https://zh.wikipedia.org/wiki/AIX)), Linux, and Windows Server editions. DB2 has a long history and is considered one of the earliest database products to use SQL, with relatively powerful business intelligence features.
   - [SQL Server](https://www.microsoft.com/en-us/sql-server/) - A relational database product developed and promoted by Microsoft. Originally suitable for data management in small and medium-sized enterprises, its application scope has expanded in recent years, with some large enterprises and even multinational companies starting to build their data management systems on it.
   - [MySQL](https://www.mysql.com/) - MySQL is open source. Anyone can download it under the GPL (General Public License) license and modify it according to personalized needs. MySQL is known for its speed, reliability, and adaptability.
   - [PostgreSQL]() - An open-source relational database product released under the BSD license.

### Introduction to MySQL

MySQL was originally developed by the Swedish company MySQL AB as an open-source relational database management system. The company was acquired by Sun Microsystems in 2008. In 2009, Oracle Corporation acquired Sun Microsystems, so MySQL is now an Oracle product.

Due to its high performance, low cost, and good reliability, MySQL has become the most popular open-source database and is widely used in small and medium-sized website development. As MySQL continues to mature, it is also increasingly used in larger-scale websites and applications, such as Wikipedia, Google, Facebook, Taobao, and others, all of which use MySQL for data persistence services.

After Oracle acquired Sun Microsystems, it significantly increased the price of the commercial version of MySQL and stopped supporting another free software project, [OpenSolaris](https://zh.wikipedia.org/wiki/OpenSolaris). This raised concerns in the free software community about whether Oracle would continue to support the MySQL Community Edition (the only free version among MySQL distributions). As a result, MySQL founder Michael Widenius created the [MariaDB](https://zh.wikipedia.org/wiki/MariaDB) (named after his daughter) branch based on MySQL. Many companies that originally used MySQL (e.g., Wikipedia) have gradually migrated from MySQL to MariaDB.

### Installing MySQL

#### Windows Environment

1. Download the "MySQL Community Server" installer from the [official website](https://www.mysql.com/) via the [download link](https://dev.mysql.com/downloads/windows/installer/8.0.html), as shown below. It is recommended to download the offline installation version of MySQL Installer.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105230905.png" style="zoom:50%">

2. Run the Installer and follow the steps below to install.

    - Select Custom installation.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105231152.jpg" style="zoom:35%">

    - Select the components to install.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105231255.jpg" style="zoom:35%">

    - If there are missing dependencies, install them first.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105231620.png" style="zoom:35%">

    - Ready to begin installation.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105231719.jpg" style="zoom:35%">

    - Installation complete.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105232024.jpg" style="zoom:35%">

    - Ready to run the configuration wizard.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105231815.jpg" style="zoom:35%">

3. Run the post-installation configuration wizard.

    - Configure server type and networking.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105232109.jpg" style="zoom:35%">

    - Configure authentication method (how passwords are protected).

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105232408.jpg" style="zoom:35%">

    - Configure users and roles.

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105232521.jpg" style="zoom:35%">

    - Configure the Windows service name and whether to start automatically on boot.

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105232608.jpg" style="zoom:35%">

    - Configure logging.

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105232641.jpg" style="zoom:35%">

    - Configure advanced options.

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105232724.jpg" alt="ACAC15B8633133B65476286A49BFBD7E" style="zoom:35%">

    - Apply configuration.

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105232800.jpg" style="zoom:35%">

4. You can start or stop MySQL in the Windows "Services" window.

    <img src="https://github.com/jackfrued/mypic/raw/master/20211105232926.jpg" style="zoom:50%">

5. Configure the PATH environment variable to use the MySQL client tools from the command prompt.

    - Open the Windows "System" window and click "Advanced system settings".

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105233054.jpg" style="zoom:50%">

    - In the "Advanced" tab of the "System Properties" window, click the "Environment Variables" button.

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105233312.jpg" style="zoom:50%">

    - Modify the PATH environment variable by adding the path to the `bin` folder in the MySQL installation directory to the PATH environment variable.

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105233359.jpg" style="zoom:50%">

    - After configuration, you can try using the MySQL command-line tool in the "Command Prompt".

        <img src="https://github.com/jackfrued/mypic/raw/master/20211105233643.jpg" style="zoom:50%">

#### Linux Environment

Below, using CentOS 7.x as an example, we demonstrate how to install MySQL 5.7.x. If you need to install other versions of MySQL on other Linux systems, please find the corresponding installation tutorials online.

1. Install MySQL.

   You can download the installation file from the [MySQL official website](<https://www.mysql.com/>). First, select the platform and version on the download page, then find the corresponding download link to directly download the archive containing all installation files. After extracting the archive, install it using the package management tool.

   ```Shell
   wget https://dev.mysql.com/get/Downloads/MySQL-5.7/mysql-5.7.26-1.el7.x86_64.rpm-bundle.tar
   tar -xvf mysql-5.7.26-1.el7.x86_64.rpm-bundle.tar
   ```

   If there are MariaDB-related files on the system, remove them first.

   ```Shell
   yum list installed | grep mariadb | awk '{print $1}' | xargs yum erase -y
   ```

   Update and install any necessary underlying dependency libraries.

   ```Bash
   yum update
   yum install -y libaio libaio-devel
   ```

   Next, install MySQL in the following order using the RPM (Redhat Package Manager) tool.

   ```Shell
   rpm -ivh mysql-community-common-5.7.26-1.el7.x86_64.rpm
   rpm -ivh mysql-community-libs-5.7.26-1.el7.x86_64.rpm
   rpm -ivh mysql-community-libs-compat-5.7.26-1.el7.x86_64.rpm
   rpm -ivh mysql-community-devel-5.7.26-1.el7.x86_64.rpm
   rpm -ivh mysql-community-client-5.7.26-1.el7.x86_64.rpm
   rpm -ivh mysql-community-server-5.7.26-1.el7.x86_64.rpm
   ```

   You can use the following command to view the installed MySQL-related packages.

   ```Shell
   rpm -qa | grep mysql
   ```

2. Configure MySQL.

   The MySQL configuration file is located in the `/etc` directory and is named `my.cnf`. The default configuration file content is as follows.

   ```Shell
   cat /etc/my.cnf
   ```

   ```INI
   # For advice on how to change settings please see
   # http://dev.mysql.com/doc/refman/5.7/en/server-configuration-defaults.html

   [mysqld]
   #
   # Remove leading # and set to the amount of RAM for the most important data
   # cache in MySQL. Start at 70% of total RAM for dedicated server, else 10%.
   # innodb_buffer_pool_size = 128M
   #
   # Remove leading # to turn on a very important data integrity option: logging
   # changes to the binary log between backups.
   # log_bin
   #
   # Remove leading # to set options mainly useful for reporting servers.
   # The server defaults are faster for transactions and fast SELECTs.
   # Adjust sizes as needed, experiment to find the optimal values.
   # join_buffer_size = 128M
   # sort_buffer_size = 2M
   # read_rnd_buffer_size = 2M
   datadir=/var/lib/mysql
   socket=/var/lib/mysql/mysql.sock

   # Disabling symbolic-links is recommended to prevent assorted security risks
   symbolic-links=0

   log-error=/var/log/mysqld.log
   pid-file=/var/run/mysqld/mysqld.pid
   ```

   Through the configuration file, we can modify settings such as the port used by the MySQL service, character set, maximum number of connections, socket queue size, maximum packet size, log file location, log expiration time, etc. Of course, we can also modify the configuration file to perform performance tuning and security management for the MySQL server.

3. Start the MySQL service.

   You can use the following command to start MySQL.

   ```Shell
   service mysqld start
   ```

   On CentOS 7, the following command is recommended for starting MySQL.

   ```Shell
   systemctl start mysqld
   ```

   After MySQL starts successfully, you can check the network port usage with the following command. MySQL uses port `3306` by default.

   ```Shell
   netstat -ntlp | grep mysql
   ```

   You can also use the following command to find if there is a process named `mysqld`.

   ```Shell
   pgrep mysqld
   ```

4. Connect to the server using a MySQL client tool.

   Command-line tool:

   ```Shell
   mysql -u root -p
   ```

   > Note: When starting the client, the `-u` parameter specifies the username. The default super administrator account for MySQL is `root`; `-p` means entering the password (user password); if connecting to a host other than the local machine, you can use `-h` to specify the hostname or IP address of the target host.

   If installing MySQL for the first time, you can use the following command to find the default initial password.

   ```Shell
   cat /var/log/mysqld.log | grep password
   ```

   The command above searches the MySQL log for lines containing `password`. In the displayed results, the part after `root@localhost:` is the default initial password.

   After entering the client tool, you can modify the super administrator (root) password to `123456` using the following commands.

   ```SQL
   set global validate_password_policy=0;
   set global validate_password_length=6;
   alter user 'root'@'localhost' identified by '123456';
   ```

   > **Note**: Newer versions of MySQL do not allow weak passwords by default, so the above code changes the password validation policy and length. In fact, we should not use weak passwords due to the risk of brute-force attacks. In recent years, incidents of **database attacks to steal data and ransomware attacks to extort Bitcoin** have become common. To avoid these potential risks, the most important point is to **not expose the database server to the public network** (the best practice is to place the database on an internal network, or at least not open the database server's access port to the public network). Additionally, protect the `root` account password. When an application system needs to access the database, it should not use the `root` account; instead, **create other accounts with appropriate permissions for access**.

   When connecting to the MySQL server again using the client tool, you can use the newly set password. In actual development, for user convenience, you can choose graphical client tools to connect to the MySQL server, including:

   - MySQL Workbench (official tool)

       <img src="https://github.com/jackfrued/mypic/raw/master/20211106063939.png" style="zoom:50%">

   - Navicat for MySQL (simple and user-friendly interface)

       <img src="https://github.com/jackfrued/mypic/raw/master/20210521152457.png" style="zoom:50%;">

#### macOS Environment

Installing MySQL on macOS is relatively simple. Just download the DMG installation file from the official website mentioned earlier and run it. When downloading, you need to choose the download link based on whether you are using an Intel chip or Apple's M1 chip, as shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20211121215901.png" style="zoom:50%;">

After installation, you can find "MySQL" in "System Preferences". In the screen shown below, you can start and stop the MySQL server, and configure the path to MySQL core files.

<img src="https://github.com/jackfrued/mypic/raw/master/20211121215153.png" style="zoom:40%;">

### MySQL Basic Commands

#### View Commands

1. View all databases

```SQL
show databases;
```

2. View all character sets

```SQL
show character set;
```

3. View all collations

```SQL
show collation;
```

4. View all engines

```SQL
show engines;
```

5. View all log files

```SQL
show binary logs;
```

6. View all tables in a database

```SQL
show tables;
```

#### Getting Help

In the MySQL command-line tool, you can use the `help` command or `?` to get help, as shown below.

1. View help for the `show` command.

    ```MySQL
    ? show
    ```

2. View available help categories.

    ```MySQL
    ? contents
    ```

3. Get help on functions.

    ```MySQL
    ? functions
    ```

4. Get help on data types.

    ```MySQL
    ? data types
    ```

#### Other Commands

1. Create/Reconnect to server - `connect` / `resetconnection`.

2. Clear current input - `\c`. When typing incorrectly, you can use `\c` to clear the current input and start over.

3. Change the delimiter - `delimiter`. The default delimiter is `;`. You can change it to another character, e.g., change it to `$` with the command `delimiter $`.

4. Open the system default editor - `edit`. After editing, save and close the editor; the command line will automatically execute the edited content.

5. View server status - `status`.

6. Change the default prompt - `prompt`.

7. Execute system commands - `system`. You can run system commands after the `system` command. The `system` command can also be abbreviated as `\!`.

8. Execute SQL files - `source`. The `source` command is followed by the SQL file path.

9. Redirect output - `tee` / `notee`. You can redirect command output to a specified file.

10. Switch databases - `use`.

11. Display warning messages - `warnings`.

12. Exit the command line - `quit` or `exit`.
