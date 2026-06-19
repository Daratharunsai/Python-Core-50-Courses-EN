## Lesson 02: First Python Program

In the previous lesson, we learned about the Python language and installed the environment needed to run Python programs. I believe everyone is eager to start their Python programming journey. First, let's see where we should write our Python programs.

### Tools for Writing Code

#### Interactive Environment

Open Windows "Command Prompt", enter the command `python`, and press Enter to enter the Python interactive environment. In the interactive environment, we enter a line of code and press Enter, the code is executed immediately. If the code produces output, the result is displayed in the window. For example:

```Bash
Python 3.7.6
Type "help", "copyright", "credits" or "license" for more information.
>>> 2 * 3
6
>>> 2 + 3
5
```

> **Tip**: macOS users need to open the "Terminal" tool and enter `python3` to enter the interactive environment.

If you want to exit the interactive environment, enter `quit()` as shown below.

```Bash
>>> quit()
```

#### A Better Interactive Environment - IPython

The default interactive environment of Python does not have a great user experience. We can replace it with IPython, which provides more powerful editing and interactive capabilities. You can install IPython using Python's package management tool `pip`, as shown below.

```bash
pip install ipython
```

> **Tips**: Before using the above command to install IPython, you can first execute `pip config set global.index-url https://pypi.doubanio.com/simple` to change the `pip` download source to the domestic Douban mirror; otherwise, the download and installation process may be very slow.

You can start IPython using the following command to enter the interactive environment.

```bash
ipython
```

#### Text Editor - Visual Studio Code

Visual Studio Code (often abbreviated as VSCode) is a code editing tool developed by Microsoft that runs on Windows, Linux, and macOS. It supports syntax highlighting, auto-completion, multi-point editing, running and debugging, and many other convenient features, and it supports multiple programming languages. If you want to choose an advanced text editing tool, VSCode is highly recommended. For more information on [downloading](https://code.visualstudio.com/), installing, and using VSCode, I recommend reading an article titled ["VScode Installation and Usage Guide"](<https://zhuanlan.zhihu.com/p/106357123>).

#### Integrated Development Environment - PyCharm

If you are developing commercial projects with Python, we recommend using a more professional tool called PyCharm. PyCharm is an integrated development environment (IDE) developed by a Czech company called [JetBrains](https://www.jetbrains.com/) for Python project development. An IDE typically provides a series of functions such as writing code, running code, debugging code, analyzing code, and version control, making it particularly suitable for commercial project development. The [download link](<https://www.jetbrains.com/pycharm/download>) for PyCharm is available on JetBrains' official website. The Community edition is free but has relatively fewer features (though it's still powerful enough), while the Professional edition is very feature-rich but requires an annual or monthly subscription. New users can try it for 30 days.

Running PyCharm shows the welcome screen as shown below. You can select "New Project" to create a new project.

<img src="https://github.com/jackfrued/mypic/raw/master/20210720102203.png" width="80%">

When creating a project, you need to specify the project path and create a "virtual environment" for the project, as shown below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210720102822.png" width="80%">

After the project is created, the screen looks like the following. You can right-click on the project folder, select "New" and then "Python File" to create a Python file. The created Python file will automatically open in an editable state.

![image-20210720133621079](https://github.com/jackfrued/mypic/raw/master/20210720133621.png)

After writing the code, you can right-click in the code editing window and select "Run" to execute the code. The "Run" window below will show the code execution results, as shown below.

![image-20210720134039848](https://github.com/jackfrued/mypic/raw/master/20210720134039.png)

Commonly used shortcuts in PyCharm are listed in the table below. You can also customize PyCharm shortcuts in "Settings" under the "File" menu (on macOS, it's in "Preferences" under the "PyCharm" menu).

Table 1. Commonly used PyCharm shortcuts.

| Shortcut                                  | Function                                |
| ----------------------------------------- | --------------------------------------- |
| `ctrl + j`                                | Show available code templates           |
| `ctrl + b`                                | View definition of a function, class, or method |
| `ctrl + alt + l`                          | Format code                             |
| `alt + enter`                             | Universal code fix shortcut             |
| `ctrl + /`                                | Comment/uncomment code                  |
| `shift + shift`                           | Universal search shortcut               |
| `ctrl + d` / `ctrl + y`                   | Copy/delete a line of code              |
| `ctrl + shift + -` / `ctrl + shift + +`   | Collapse/expand all code                |
| `F2`                                      | Quickly navigate to error code          |
| `ctrl + alt + F7`                         | View where a function, class, or method is used |

> **Note**: On macOS, replace the `ctrl` key with the `command` key. On macOS, you can use `ctrl + space` for universal suggestions. On Windows, this shortcut cannot be used because it conflicts with the default shortcut for switching input methods; it needs to be reassigned.

### hello, world

According to industry practice, the first program we write when learning any programming language is to output `hello, world`. This code was the first piece of code written by the great Dennis Ritchie (father of C language, co-developer of the Unix operating system with Ken Thompson) and Brian Kernighan (inventor of the awk language) in their不朽著作 *The C Programming Language*.

```Python
print('hello, world')
```

### Running the Program

If you are not using an IDE like PyCharm, you can name the above code `hello.py`. On Windows, navigate to the directory where you saved the code, hold down the `shift` key and right-click with the mouse. The right-click menu will show a "Command Prompt" option. Click it to open the "Command Prompt" tool, then enter the following command.

```Shell
python hello.py
```

> **Reminder**: You can also open "Command Prompt" from any location and drag the Python file to be executed into the "Command Prompt". This specifies the absolute path to run the Python code in that file. Again, macOS users should use the `python3` command to run the program.

You can try changing `hello, world` inside the single quotes to something else; you can also try writing several more such statements to see what happens. Note that `print('hello, world')` in the above code is a complete statement. When writing Python programs, it's best to have only one statement per line. Although using the `;` separator allows multiple statements on one line, it's better not to do so as it makes the code look messy.

### Commenting Your Code

Comments are an important part of programming languages, used to explain the role of code in the source code, thereby enhancing program readability. Of course, we can also temporarily remove code segments that are not needed by commenting them out, so that when you need to reuse these code segments, you can simply remove the comment symbols. Simply put, **comments make code easier to understand but do not affect the execution result of the program**.

Python has two forms of comments:

1. Single-line comment: Starts with `#` and a space, comments out the entire line after `#`.
2. Multi-line comment: Starts with three quotes and ends with three quotes, usually used to add multi-line explanatory content.

```Python
"""
First Python program - hello, world

Version: 0.1
Author: Luo Hao
"""
# print('hello, world')
print("Hello, world!")
```

### Summary

Now that we have run our first Python program, doesn't it feel great? As long as you keep learning, in a while, we will be able to create small games, write crawler programs, and automate office tasks using Python. **Writing programs is a cool thing in itself**. In the future, programming, like English, **will be a necessary skill for many people**.
