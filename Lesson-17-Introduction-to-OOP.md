## Lesson 17: Introduction to Object-Oriented Programming

Object-oriented programming is a very popular **programming paradigm**. A programming paradigm is a **methodology for program design** — simply put, it's how programmers understand and think about programs and how they write code.

In previous lessons, we said that "**a program is a collection of instructions**." When a program runs, the statements become one or more instructions that are executed by the CPU. To simplify program design, we introduced functions, **placing relatively independent and frequently reused code into functions**, and calling those functions when needed. If a function becomes too complex or bloated, we can further **split it into multiple sub-functions** to reduce system complexity.

Have you noticed that our programming work is essentially about writing code that controls machines to perform tasks according to the computer's way of working? However, the computer's way of working is different from normal human thinking patterns. If programming requires us to abandon normal human thinking to cater to the computer, then much of the joy of programming is lost, and the bold claim that "everyone should learn to program" becomes nothing more than a slogan. I'm not saying we shouldn't write code according to the computer's way of working, but when we need to develop a complex system, this approach makes the code overly complex, making development and maintenance extremely difficult.

As software complexity increases, writing correct and reliable code becomes an extremely challenging task. This is why many people believe that "software development is the most complex activity in human efforts to transform the world." How to use programs to describe complex systems and solve complex problems has become a question every programmer must think about and face. The Smalltalk language, born in the 1970s, gave software developers hope because it introduced a new programming paradigm called object-oriented programming. In the world of object-oriented programming, **data and the functions that operate on that data form a logical whole**, which we call an **object**. **Objects can receive messages**, and the way to solve problems is to **create objects and send various messages to them**. Through message passing, multiple objects in a program can work together, making it possible to construct complex systems and solve real-world problems. Of course, the rudiments of object-oriented programming can be traced back even further to the earlier Simula language, but that's not our focus now.

> **Note:** Many of today's high-level programming languages support object-oriented programming. However, object-oriented programming is not a "silver bullet" for solving all problems in software development. In fact, no such "silver bullet" currently exists in the software development industry. For more on this topic, you can refer to the paper "No Silver Bullet: Essence and Accidents of Software Engineering" by Frederick Brooks, the father of the IBM 360 system, or the classic software engineering book "The Mythical Man-Month."

### Classes and Objects

If I had to summarize object-oriented programming in one sentence, I believe the following is quite insightful and accurate.

> **Object-Oriented Programming**: Group a set of data and the methods that process that data into **objects**, group objects with the same behavior into **classes**, hide the internal details of objects through **encapsulation**, specialize and generalize classes through **inheritance**, and achieve dynamic dispatch based on object types through **polymorphism**.

This sentence may not be easy to understand for beginners, but let me highlight a few key terms: **object**, **class**, **encapsulation**, **inheritance**, **polymorphism**.

Let's first talk about the terms "class" and "object." In object-oriented programming, **a class is an abstract concept, while an object is a concrete concept**. Extracting the common features of a group of similar objects gives us a class. For example, we often talk about "human" as an abstract concept, while each of us is a concrete existence under this abstract concept — an object. In short, **a class is the blueprint and template for objects; an object is an instance of a class, an entity that can receive messages**.

In the world of object-oriented programming, **everything is an object**, **objects have attributes and behaviors**, **each object is unique**, and **each object belongs to a certain class**. The attributes of an object are its static characteristics, while the behaviors of an object are its dynamic characteristics. Based on this, if we extract the common attributes and behaviors of objects with shared characteristics, we can define a class.

<img src="https://github.com/jackfrued/mypic/raw/master/20210731182741.png" width="75%">

### Defining a Class

In Python, you can use the `class` keyword followed by the class name to define a class. Indentation defines the code block of the class, similar to defining a function. Within the class code block, we need to write some functions. We said that a class is an abstract concept, so these functions represent the extraction of common dynamic features of a class of objects. Functions written inside a class are usually called **methods**. Methods are the behaviors of objects — the messages that objects can receive. The first parameter of a method is usually `self`, which represents the object itself receiving the message.

```Python
class Student:

    def study(self, course_name):
        print(f'Student is studying {course_name}.')

    def play(self):
        print(f'Student is playing games.')
```

### Creating and Using Objects

After defining a class, we can create objects using constructor syntax, as shown below.

```Python
stu1 = Student()
stu2 = Student()
print(stu1)    # <__main__.Student object at 0x10ad5ac50>
print(stu2)    # <__main__.Student object at 0x10ad5acd0> 
print(hex(id(stu1)), hex(id(stu2)))    # 0x10ad5ac50 0x10ad5acd0
```

Putting parentheses after the class name is the so-called constructor syntax. The code above creates two student objects, one assigned to `stu1` and the other to `stu2`. When we print `stu1` and `stu2` using the `print` function, we see the memory addresses of the objects (in hexadecimal form), which are the same as the values we get from using the `id` function to check the object's identity. Now we can explain: the variables we define actually store the logical address (location) of an object in memory. Through this logical address, we can find the object in memory. Therefore, an assignment like `stu3 = stu2` does not create a new object; it simply uses a new variable to store the address of an existing object.

Next, let's try sending messages to objects — i.e., calling their methods. In the `Student` class above, we defined two methods: `study` and `play`. The first parameter `self` of both methods represents the student object receiving the message. The second parameter of the `study` method is the course name being studied. In Python, there are two ways to send messages to objects.

```Python
# Calling a method via "Class.method", the first parameter is the object receiving the message, the second is the course name
Student.study(stu1, 'Python Programming')    # Student is studying Python Programming.
# Calling a method via "object.method", the object before the dot is the receiver; only the second parameter needs to be passed
stu1.study('Python Programming')             # Student is studying Python Programming.

Student.play(stu2)    # Student is playing games.
stu2.play()           # Student is playing games. 
```

### Initialization Method

You may have noticed that the student objects we created earlier only have behaviors, not attributes. If we want to define attributes for student objects, we can modify the `Student` class by adding a method called `__init__`. When we call the `Student` class's constructor to create an object, the system first allocates memory space to hold the student object, then automatically executes the `__init__` method to initialize the memory — i.e., place data into the memory space. Therefore, by adding the `__init__` method to the `Student` class, we can specify attributes for the student object and assign initial values at the same time. For this reason, the `__init__` method is often referred to as the initialization method.

Let's modify the `Student` class above by adding two attributes: `name` and `age`.

```Python
class Student:
    """Student"""

    def __init__(self, name, age):
        """Initialization method"""
        self.name = name
        self.age = age

    def study(self, course_name):
        """Study"""
        print(f'{self.name} is studying {course_name}.')

    def play(self):
        """Play"""
        print(f'{self.name} is playing games.')
```

Modify the code that creates objects and sends messages, then run it again to see how the output changes.

```Python
# Since the initialization method has two parameters besides self,
# you need to pass these two arguments when calling the Student constructor
stu1 = Student('Luo Hao', 40)
stu2 = Student('Wang Dachui', 15)
stu1.study('Python Programming')    # Luo Hao is studying Python Programming.
stu2.play()                         # Wang Dachui is playing games.
```

### Printing Objects

Above, we used the `__init__` method to bind attributes to objects and assign initial values during creation. In Python, methods that start and end with double underscores `__` (pronounced "dunder") usually have special purposes and meanings. We generally call them **magic methods**. If we don't want to see the object's address when printing but instead want to see custom information, we can achieve this by placing the `__repr__` magic method in the class. The string returned by this method is what will be displayed when printing the object with the `print` function.

```Python
class Student:
    """Student"""

    def __init__(self, name, age):
        """Initialization method"""
        self.name = name
        self.age = age

    def study(self, course_name):
        """Study"""
        print(f'{self.name} is studying {course_name}.')

    def play(self):
        """Play"""
        print(f'{self.name} is playing games.')
    
    def __repr__(self):
        return f'{self.name}: {self.age}'


stu1 = Student('Luo Hao', 40)
print(stu1)        # Luo Hao: 40
students = [stu1, Student('Li Yuanfang', 36), Student('Wang Dachui', 25)]
print(students)    # [Luo Hao: 40, Li Yuanfang: 36, Wang Dachui: 25]
```

### Pillars of Object-Oriented Programming

Object-oriented programming has three main pillars: **encapsulation**, **inheritance**, and **polymorphism** — the keywords we highlighted earlier. We'll explain inheritance and polymorphism in detail in the next lesson. For now, let's talk about encapsulation. My understanding of encapsulation is: **hide all implementation details that can be hidden, exposing only simple calling interfaces**. The methods we define in a class are a form of encapsulation. This encapsulation allows us to simply send a message to an object after creating it to execute the code within the method. In other words, we can use the method knowing only its name and parameters (the external view of the method), without needing to know the internal implementation details (the internal view of the method).

For example, suppose we want to control a robot to get me a glass of water. Without object-oriented programming and without any encapsulation, we would need to issue a series of instructions to the robot: stand up, turn left, walk forward 5 steps, pick up the glass in front, turn back, walk forward 10 steps, bend down, put down the glass, press the water button, wait 10 seconds, release the water button, pick up the glass, turn right, walk forward 5 steps, put down the glass, etc. Just thinking about it is exhausting! Following the object-oriented programming approach, we can encapsulate the entire water-pouring operation into a method of the robot. When we need the robot to get us water, we simply send the "pour water" message to the robot object. Isn't that much better?

In many scenarios, object-oriented programming is essentially a three-step process: first, define a class; second, create an object; third, send messages to the object. Of course, sometimes we don't need the first step because the class we need may already exist. We've mentioned before that Python's built-in `list`, `set`, and `dict` are not functions but classes. To create list, set, or dictionary objects, we don't need to define our own classes. Additionally, some classes are not directly provided by the Python standard library but come from third-party code. We'll discuss how to install and use third-party code in later lessons. In some special scenarios, we use objects called "built-in objects," which means both steps one and two above are unnecessary because the class already exists and the object has already been created — we can just send messages to the object directly. This is what we often call "out-of-the-box" functionality.

### Classic Cases

#### Case 1: Define a class to describe a digital clock.

```Python
import time


# Define the digital clock class
class Clock(object):
    """Digital Clock"""

    def __init__(self, hour=0, minute=0, second=0):
        """Initialization method
        :param hour: hour
        :param minute: minute
        :param second: second
        """
        self.hour = hour
        self.min = minute
        self.sec = second

    def run(self):
        """Tick"""
        self.sec += 1
        if self.sec == 60:
            self.sec = 0
            self.min += 1
            if self.min == 60:
                self.min = 0
                self.hour += 1
                if self.hour == 24:
                    self.hour = 0

    def show(self):
        """Display time"""
        return f'{self.hour:0>2d}:{self.min:0>2d}:{self.sec:0>2d}'


# Create a clock object
clock = Clock(23, 59, 58)
while True:
    # Send message to clock object to read time
    print(clock.show())
    # Sleep for 1 second
    time.sleep(1)
    # Send message to clock object to tick
    clock.run()
```

#### Case 2: Define a class to describe a point on a plane, with a method to calculate the distance to another point.

```Python
class Point(object):
    """Point on a plane"""

    def __init__(self, x=0, y=0):
        """Initialization method
        :param x: x-coordinate
        :param y: y-coordinate
        """
        self.x, self.y = x, y

    def distance_to(self, other):
        """Calculate distance to another point
        :param other: another point
        """
        dx = self.x - other.x
        dy = self.y - other.y
        return (dx * dx + dy * dy) ** 0.5

    def __str__(self):
        return f'({self.x}, {self.y})'


p1 = Point(3, 5)
p2 = Point(6, 9)
print(p1, p2)
print(p1.distance_to(p2))
```

### Brief Summary

Object-oriented programming is a very popular programming paradigm, alongside other paradigms such as **imperative programming** and **functional programming**. Since the real world is composed of objects, and objects are entities that can receive messages, **object-oriented programming aligns more closely with normal human thinking patterns**. Classes are abstract; objects are concrete. With a class, we can create objects; with objects, we can receive messages. This is the foundation of object-oriented programming. The process of defining a class is a process of abstraction. Finding the common attributes of objects is data abstraction, while finding the common methods of objects is behavioral abstraction. Abstraction is a subjective process — different people may abstract different results from the same class of objects, as shown in the figure below.

<img src="https://github.com/jackfrued/mypic/raw/master/20210731182914.png" width="75%">

> **Note:** The illustrations in this lesson come from the book "Object-Oriented Analysis and Design" by Grady Booch et al., a classic work on object-oriented programming. Interested readers can purchase and read this book to learn more about object-oriented concepts.
