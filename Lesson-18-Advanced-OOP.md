## Lesson 18: Advanced Object-Oriented Programming

In the previous lesson, we covered the basics of object-oriented programming in Python. In this lesson, we will continue discussing related topics.

### Visibility and Property Decorators

In many object-oriented programming languages, object attributes are often set as private or protected members — simply put, they cannot be accessed directly. Object methods are usually public because public methods are the messages that objects can receive and the calling interfaces exposed to the outside world. This is called access visibility. In Python, you can indicate the access visibility of an attribute by adding a prefix underscore to the attribute name. For example, `__name` represents a private attribute, and `_name` represents a protected attribute, as shown below.

```Python
class Student:

    def __init__(self, name, age):
        self.__name = name
        self.__age = age

    def study(self, course_name):
        print(f'{self.__name} is studying {course_name}.')


stu = Student('Wang Dachui', 20)
stu.study('Python Programming')
print(stu.__name)
```

The last line of the code above will raise an `AttributeError` exception with the message: `'Student' object has no attribute '__name'`. This shows that the attribute `__name` prefixed with `__` is private and cannot be accessed directly outside the class. However, the `study` method inside the class can access it via `self.__name`.

It's worth noting that Python does not strictly enforce the privacy of private attributes at the syntax level. It merely renames private attributes and methods to deter direct access. In fact, if you know the renaming rule, you can still access them. We can modify the code above slightly to access the private attributes.

```Python
class Student:

    def __init__(self, name, age):
        self.__name = name
        self.__age = age

    def study(self, course_name):
        print(f'{self.__name} is studying {course_name}.')


stu = Student('Wang Dachui', 20)
stu.study('Python Programming')
print(stu._Student__name, stu._Student__age)
```

There is a famous saying in Python: "**We are all consenting adults here**". The designers of the Python language believe that programmers should be responsible for their own actions, rather than having the Python language strictly enforce access visibility. Most programmers believe that **open is better than closed**, and making object attributes private is not a necessary feature of a programming language. Therefore, Python does not impose the strictest restrictions at the syntax level.

In Python, you can use the `property` decorator to provide read and modify methods for "private" attributes. As mentioned earlier, decorators are usually placed before the declaration of a class, function, or method, indicated by an `@` symbol to signify that the decorator is applied to the class, function, or method.

```Python
class Student:

    def __init__(self, name, age):
        self.__name = name
        self.__age = age

    # Property accessor (getter method) - get the __name attribute
    @property
    def name(self):
        return self.__name
    
    # Property modifier (setter method) - modify the __name attribute
    @name.setter
    def name(self, name):
        # If the name parameter is not empty, assign it to the object's __name attribute
        # Otherwise, assign 'Unknown' to the __name attribute, two possible ways:
        # self.__name = name if name else 'Unknown'
        self.__name = name or 'Unknown'
    
    @property
    def age(self):
        return self.__age


stu = Student('Wang Dachui', 20)
print(stu.name, stu.age)    # Wang Dachui 20
stu.name = ''
print(stu.name)    # Unknown
# stu.age = 30     # AttributeError: can't set attribute
```

In actual project development, we don't often use private attributes or property decorators very frequently. So, just having a basic understanding of the above points is sufficient.

### Dynamic Attributes

Python is a dynamic language. Wikipedia defines a dynamic language as: "A language that can change its structure at runtime, such as introducing new functions, objects, or even code, and deleting existing functions or making other structural changes. Dynamic languages are very flexible. Currently popular Python and JavaScript are dynamic languages, as are PHP, Ruby, etc., while languages like C and C++ are not dynamic languages."

In Python, we can dynamically add attributes to an object, which is a privilege of Python as a dynamically typed language, as shown below. It's worth noting that methods are essentially attributes of objects. If you send a message that an object cannot receive, the exception raised is still `AttributeError`.

```Python
class Student:

    def __init__(self, name, age):
        self.name = name
        self.age = age


stu = Student('Wang Dachui', 20)
# Dynamically add a sex attribute to the Student object
stu.sex = 'Male'
```

If you don't want to allow dynamically adding attributes to objects, you can use Python's `__slots__` magic. For the `Student` class, you can specify `__slots__ = ('name', 'age')` so that `Student` objects can only have `name` and `age` attributes. Attempting to dynamically add any other attribute will raise an exception, as shown below.

```Python
class Student:
    __slots__ = ('name', 'age')

    def __init__(self, name, age):
        self.name = name
        self.age = age


stu = Student('Wang Dachui', 20)
# AttributeError: 'Student' object has no attribute 'sex'
stu.sex = 'Male'
```

### Static Methods and Class Methods

Previously, the methods we defined in classes were instance methods — in other words, these methods are messages that objects can receive. In addition to instance methods, classes can also have static methods and class methods. These two types of methods are messages sent to the class. In the world of object-oriented programming, everything is an object; every class we define is also an object, and static methods and class methods are messages sent to the class object. So, what kind of messages would be sent directly to a class object?

Let's take an example. Define a triangle class that constructs a triangle by passing in the lengths of three sides and provides methods to calculate the perimeter and area. Calculating the perimeter and area are definitely methods of the triangle object — there is no doubt about that. However, when creating a triangle object, the three side lengths passed in may not necessarily form a triangle. Therefore, we can write a method to verify whether the given three side lengths can form a triangle. This method is clearly not an object method because the triangle object hasn't been created yet when the method is called. We can design such methods as static methods or class methods — that is, these methods are not messages sent to a triangle object, but messages sent to the triangle class, as shown below.

```Python
class Triangle(object):
    """Triangle class"""

    def __init__(self, a, b, c):
        """Initialization method"""
        self.a = a
        self.b = b
        self.c = c

    @staticmethod
    def is_valid(a, b, c):
        """Determine whether three side lengths can form a triangle (static method)"""
        return a + b > c and b + c > a and a + c > b

    # @classmethod
    # def is_valid(cls, a, b, c):
    #     """Determine whether three side lengths can form a triangle (class method)"""
    #     return a + b > c and b + c > a and a + c > b

    def perimeter(self):
        """Calculate perimeter"""
        return self.a + self.b + self.c

    def area(self):
        """Calculate area"""
        p = self.perimeter() / 2
        return (p * (p - self.a) * (p - self.b) * (p - self.c)) ** 0.5
```

The code above uses the `staticmethod` decorator to declare `is_valid` as a static method of the `Triangle` class. To declare a class method, you can use the `classmethod` decorator. Static methods and class methods can be called directly using `Classname.methodname`. The difference between the two is that the first parameter of a class method is the class object itself, while a static method does not have this parameter. To summarize: **Instance methods, class methods, and static methods can all be called using `Classname.methodname`. The difference lies in whether the first parameter is a regular object, a class object, or no object at all**. Static methods can usually be written as independent functions because they are not bound to any specific object.

### Inheritance and Polymorphism

Object-oriented programming languages support creating new classes based on existing ones, thereby reducing code repetition. The class that provides inheritance information is called the parent class (superclass, base class), and the class that receives inheritance information is called the child class (subclass, derived class). For example, if we define a student class and a teacher class, we will find a lot of repeated code. These repeated parts are the common attributes and behaviors of both students and teachers as humans. In this case, we should first define a `Person` class, and then derive the `Student` and `Teacher` classes from `Person` through inheritance.

```Python
class Person:
    """Person class"""

    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def eat(self):
        print(f'{self.name} is eating.')
    
    def sleep(self):
        print(f'{self.name} is sleeping.')


class Student(Person):
    """Student class"""
    
    def __init__(self, name, age):
        # super(Student, self).__init__(name, age)
        super().__init__(name, age)
    
    def study(self, course_name):
        print(f'{self.name} is studying {course_name}.')


class Teacher(Person):
    """Teacher class"""

    def __init__(self, name, age, title):
        # super(Teacher, self).__init__(name, age)
        super().__init__(name, age)
        self.title = title
    
    def teach(self, course_name):
        print(f'{self.name} {self.title} is teaching {course_name}.')



stu1 = Student('Bai Yuanfang', 21)
stu2 = Student('Di Renjie', 22)
teacher = Teacher('Wu Zetian', 35, 'Associate Professor')
stu1.eat()
stu2.sleep()
teacher.teach('Python Programming')
stu1.study('Python Programming')
```

The syntax for inheritance is to specify the parent class of the current class in parentheses after the class name when defining the class. If a class is defined without specifying its parent class, the default parent class is `object`. The `object` class is the top-level class in Python, meaning all classes are its subclasses, either directly or indirectly. Python supports multiple inheritance, meaning a class can have one or more parent classes. We will discuss multiple inheritance in more detail later. In the subclass's initialization method, we can call the parent class's initialization method via `super().__init__()`. The `super` function is a built-in Python function designed specifically to obtain the parent class object of the current object. From the code above, we can see that subclasses not only inherit the attributes and methods provided by the parent class but can also define their own unique attributes and methods. Therefore, subclasses have more capabilities than parent classes. In actual development, we often use subclass objects to replace parent class objects, which is a common behavior in object-oriented programming, also known as the "Liskov Substitution Principle."

After a subclass inherits a method from its parent class, it can also override that method (re-implement it). Different subclasses can provide different implementations of the same parent class method. Such methods exhibit polymorphic behavior at runtime (calling the same method but doing different things). Polymorphism is the most essential part of object-oriented programming, but it is also one of the most difficult parts for beginners to understand and apply flexibly. We will use a dedicated example to explain polymorphism in the next lesson.

### Brief Summary

Python is a dynamic language. Objects in Python can have attributes added dynamically. In the world of object-oriented programming, **everything is an object**. The classes we define are also objects, so **classes can also receive messages**, and the corresponding methods are class methods or static methods. Through inheritance, we **can create new classes from existing ones**, achieving code reuse from existing classes.
