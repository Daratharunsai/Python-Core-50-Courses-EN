## Lesson 01: Getting Started with Python

### Introduction to Python

Python is a programming language invented by the Dutchman Guido van Rossum. It is currently the most popular programming language in the world with the largest user base.

<img src="https://github.com/jackfrued/mypic/raw/master/20210816232538.png" width="85%">

#### History of Python

1. Christmas 1989: Guido started writing the Python language compiler.
2. February 1991: The first Python interpreter was born. It was implemented in C and could call C library functions.
3. January 1994: Python 1.0 was officially released.
4. October 2000: Python 2.0 was released. The entire Python development process became more transparent, and the ecosystem began to form.
5. December 2008: Python 3.0 was released, introducing many new features of modern programming languages, but it was not fully backward compatible with previous Python code.
6. January 2020: After Python 2 and Python 3 coexisted for 11 years, the official team stopped updating and maintaining Python 2, hoping users would transition to Python 3 as soon as possible.

> **Note**: The version numbers of most software are generally divided into three segments, in the form A.B.C. A represents the major version number, which is incremented when the software undergoes a complete rewrite or introduces backward-incompatible changes; B represents feature updates, incremented when new features are added; C represents minor changes (e.g., fixing a bug), incremented whenever there is a modification.

#### Pros and Cons of Python

Python has many advantages. Here are a few:

1. Simple and clear: Compared to many other languages, Python is easier to learn.
2. Do more with less code, improving development efficiency.
3. Open source, with a strong community and ecosystem.
4. Extremely versatile with strong adaptability.
5. Runs on various systems such as Windows, macOS, and Linux.

The main disadvantage of Python is its low execution efficiency. However, when we value development efficiency over execution efficiency, Python is an excellent choice.

#### Application Areas of Python

Currently, Python is used in web server application development, cloud infrastructure development, **web data scraping** (crawlers), **data analysis**, quantitative trading, **machine learning**, **deep learning**, automated testing, automated operations, and many other fields.

### Installing the Python Environment

To start your Python programming journey, you first need to install a Python environment on your computer. Simply put, you need to install a tool to run Python programs, often called a Python interpreter. We strongly recommend installing Python 3, as it is clearly the better choice today.

#### Windows Environment

You can find the download link on the [Python official website](https://www.python.org/downloads/) to download the Python 3 installer.

![](https://github.com/jackfrued/mypic/raw/master/20210719222940.png)

For the Windows operating system, you can download the "executable installer". Note that if you are installing Python 3 on Windows 7, you need to install Service Pack 1 patch first. You can enter the `winver` command in Windows "Run" to see if your system has this patch installed. If not, be sure to install it automatically through "Windows Update" or tools like "CCleaner". After installation, you usually need to restart your Windows system before installing the Python environment.

![](https://github.com/jackfrued/mypic/raw/master/20210719222956.png)

Double-click the downloaded installer to open the Python environment installation wizard. When running the installation wizard, remember to check the "Add Python 3.x to PATH" option. This option will help add the Python interpreter to the PATH environment variable (don't worry if you don't understand, just follow along). The specific steps are shown in the following figure.

![](https://github.com/jackfrued/mypic/raw/master/20210719223007.png)

![](https://github.com/jackfrued/mypic/raw/master/20210719223021.png)

![](https://github.com/jackfrued/mypic/raw/master/20210719223317.png)

![](https://github.com/jackfrued/mypic/raw/master/20210719223332.png)

After installation, open the Windows "Command Prompt" tool (or "PowerShell") and enter `python --version` or `python -V` to check if the installation was successful. The command prompt can be opened by entering `cmd` in the "Run" dialog or by finding it in the "Start Menu" under "Accessories". If you see the corresponding version number of the Python interpreter (e.g., Python 3.7.8), your installation was successful, as shown below.

![](https://github.com/jackfrued/mypic/raw/master/20210719223350.png)

> **Note**: If the installation fails or the above command reports an error, it may be because your Windows system is missing some dynamic link library files or C build tools. You can download the Visual C++ Redistributable for Visual Studio 2015 from the [Microsoft official website](https://www.microsoft.com/zh-cn/download/details.aspx?id=48145) to fix it. 64-bit systems should download the installer with the x64 marker. You can also get the repair tool via the Baidu Netdisk link below and follow the steps shown in the image to repair it. Link: https://pan.baidu.com/s/1iNDnU5UVdDX5sKFqsiDg5Q Password: cjs3.
>
> ![QQ20210711-0](https://github.com/jackfrued/mypic/raw/master/20210816234614.png)

Additionally, you should check if Python's package management tool is available using the command `pip --version`.

#### macOS Environment

macOS comes with Python 2, but we need to install and use Python 3. You can find the "macOS installer" suitable for macOS through the [download link](<https://www.python.org/downloads/release/python-376/>) on the Python official website to install Python 3. The installation process basically requires no selections; just click "Next". After installation, you can use the `python3` command in the macOS "Terminal" to call the Python 3 interpreter, because entering `python` directly will call the Python 2 interpreter.

### Summary

Python can do many things and is worth learning. To use Python, you first need to install the Python environment on your computer, which is the Python interpreter that runs Python programs.
