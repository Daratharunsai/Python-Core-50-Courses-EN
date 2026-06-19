## Lesson 19: Object-Oriented Programming Applications

Object-oriented programming is not difficult for beginners to understand but is hard to apply. Although we have summarized the three-step method of object-oriented programming (defining classes, creating objects, sending messages to objects), it is easier said than done. **Lots of programming practice** and **reading high-quality code** are probably the two things that can help you the most at this stage. Next, we will still analyze the knowledge of object-oriented programming through classic cases, and at the same time, explain how to use the Python knowledge learned before through these cases.

### Classic Cases

#### Case 1: Poker Game.

> **Note**: For simplicity, our poker has only 52 cards (no jokers). The game needs to distribute 52 cards to 4 players, each player has 13 cards, arranged in the order of spades, hearts, clubs, diamonds and point values from small to large. No other functions are implemented for now.

Using the object-oriented programming method, we first need to find objects from the problem requirements and abstract the corresponding classes, and also find the attributes and behaviors of the objects. Of course, this is not particularly difficult. We can find nouns and verbs from the description of the requirements. Nouns are usually objects or attributes of objects, while verbs are usually behaviors of objects. In a poker game, there should be at least three types of objects, namely cards, a deck of poker, and players. The three classes of cards, poker, and players are not isolated. The relationship between classes can be roughly divided into **is-a relationship (inheritance)**, **has-a relationship (association)**, and **use-a relationship (dependency)**. Obviously, poker and cards have a has-a relationship, because a deck of poker has (has-a) 52 cards; players have both an association and dependency relationship with cards, because players have (has-a) cards and players use (use-a) cards.

The attributes of a card are obvious, with suit and face value. We can use four numbers from 0 to 3 to represent four different suits, but the readability of such code would be very poor because we don't know the correspondence between spades, hearts, clubs, diamonds and the numbers 0 to 3. If a variable's value only has a limited number of options, we can use enums. Unlike languages such as C and Java, Python does not have a keyword for declaring enum types, but we can create enum types by inheriting the `Enum` class from the `enum` module. The code is as follows.

```Python
from enum import Enum


class Suite(Enum):
    """Suit (Enum)"""
    SPADE, HEART, CLUB, DIAMOND = range(4)
```

From the above code, we can see that defining an enum type is actually defining symbolic constants, such as `SPADE`, `HEART`, etc. Each symbolic constant has a corresponding value. To represent spades, we don't need to use the number `0`, but instead use `Suite.SPADE`; similarly, to represent diamonds, we don't need to use the number `3`, but use `Suite.DIAMOND`. Note that using symbolic constants is definitely better than using literal constants, because being able to read English means you can understand the meaning of symbolic constants, and code readability will be greatly improved. Enum types in Python are iterable types. Simply put, you can put an enum type in a `for-in` loop to take out each symbolic constant and its corresponding value, as shown below.

```Python
for suite in Suite:
    print(f'{suite}: {suite.value}')
```

Next, we can define the Card class.

```Python
class Card:
    """Card"""

    def __init__(self, suite, face):
        self.suite = suite
        self.face = face

    def __repr__(self):
        suites = '♠♥♣♦'
        faces = ['', 'A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K']
        # Get the corresponding character based on the card's suit and face value
        return f'{suites[self.suite.value]}{faces[self.face]}'
```

We can test the `Card` class with the following code.

```Python
card1 = Card(Suite.SPADE, 5)
card2 = Card(Suite.HEART, 13)
print(card1, card2)    # ♠5 ♥K
```

Next, we define the Poker class.

```Python
import random


class Poker:
    """Poker"""

    def __init__(self):
        # Create a list of 52 cards using list comprehension
        self.cards = [Card(suite, face) for suite in Suite
                      for face in range(1, 14)]
        # current attribute indicates the dealing position
        self.current = 0

    def shuffle(self):
        """Shuffle"""
        self.current = 0
        # Use random module's shuffle function to randomly order the list
        random.shuffle(self.cards)

    def deal(self):
        """Deal a card"""
        card = self.cards[self.current]
        self.current += 1
        return card

    @property
    def has_next(self):
        """Whether there are cards left to deal"""
        return self.current < len(self.cards)
```

We can test the `Poker` class with the following code.

```Python
poker = Poker()
poker.shuffle()
print(poker.cards)
```

Define the Player class.

```Python
class Player:
    """Player"""

    def __init__(self, name):
        self.name = name
        self.cards = []

    def get_one(self, card):
        """Draw a card"""
        self.cards.append(card)

    def arrange(self):
        self.cards.sort()
```

Create four players and deal the cards to them.

```Python
poker = Poker()
poker.shuffle()
players = [Player('东邪'), Player('西毒'), Player('南帝'), Player('北丐')]
for _ in range(13):
    for player in players:
        player.get_one(poker.deal())
for player in players:
    player.arrange()
    print(f'{player.name}: ', end='')
    print(player.cards)
```

Executing the above code will cause an exception at `player.arrange()` because the `Player`'s `arrange` method uses the list's `sort` to sort the cards in the player's hand. Sorting requires comparing the size of two `Card` objects, but the `<` operator cannot be directly applied to the `Card` type, so a `TypeError` exception occurs, with the error message: `'<' not supported between instances of 'Card' and 'Card'`.

To solve this problem, we can slightly modify the code of the `Card` class so that two `Card` objects can be directly compared using `<`. The technique used here is called **operator overloading**. To overload the `<` operator in Python, we need to add a magic method named `__lt__` to the class. Obviously, `lt` in the magic method `__lt__` is the abbreviation of the English word "less than". By the same logic, the magic method `__gt__` corresponds to the `>` operator, `__le__` corresponds to the `<=` operator, `__ge__` corresponds to the `>=` operator, `__eq__` corresponds to the `==` operator, and `__ne__` corresponds to the `!=` operator.

The modified `Card` class code is as follows.

```Python
class Card:
    """Card"""

    def __init__(self, suite, face):
        self.suite = suite
        self.face = face

    def __repr__(self):
        suites = '♠♥♣♦'
        faces = ['', 'A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K']
        # Get the corresponding character based on the card's suit and face value
        return f'{suites[self.suite.value]}{faces[self.face]}'
    
    def __lt__(self, other):
        # If suits are the same, compare face values
        if self.suite == other.suite:
            return self.face < other.face
        # If suits are different, compare the corresponding suit values
        return self.suite.value < other.suite.value
```

> **Note:** You can try to write a simple poker game based on the above code, such as Blackjack. You can find the rules of the game online.

#### Case 2: Salary Settlement System.

> **Requirement**: A company has three types of employees, namely department managers, programmers, and salespeople. A salary settlement system needs to be designed to calculate the monthly salary of employees based on the provided employee information. Among them, the monthly salary of department managers is a fixed 15,000 yuan; programmers are paid monthly based on working hours (in hours), at 200 yuan per hour; salespeople's monthly salary consists of a base salary of 1,800 yuan plus a 5% commission on sales.

Through the analysis of the above requirements, we can see that department managers, programmers, and salespeople are all employees with the same attributes and behaviors. Then we can first design a parent class called `Employee`, and then derive three subclasses (department manager, programmer, and salesperson) from this parent class through inheritance. Obviously, the subsequent code will not create objects of the `Employee` class, because we need specific employee objects. So this class can be designed as an abstract class specifically for inheritance. Python does not have a keyword for defining abstract classes, but we can define abstract classes through a metaclass called `ABCMeta` in the `abc` module. Knowledge about metaclasses will be covered in a later lesson, so don't worry too much about this concept here, just remember the usage.

```Python
from abc import ABCMeta, abstractmethod


class Employee(metaclass=ABCMeta):
    """Employee"""

    def __init__(self, name):
        self.name = name

    @abstractmethod
    def get_salary(self):
        """Calculate monthly salary"""
        pass
```

In the employee class above, there is a method called `get_salary` for calculating the monthly salary. However, since the type of employee has not been determined yet, although calculating the monthly salary is a common behavior of employees, it cannot be implemented here. For methods that cannot be implemented yet, we can use the `abstractmethod` decorator to declare them as abstract methods. The so-called **abstract methods are methods with only declarations and no implementation**. **Declaring this method is for subclasses to override it**. The following code shows how to derive the three subclasses (department manager, programmer, salesperson) from the employee class and how the subclasses override the abstract method of the parent class.

```Python
class Manager(Employee):
    """Department Manager"""

    def get_salary(self):
        return 15000.0


class Programmer(Employee):
    """Programmer"""

    def __init__(self, name, working_hour=0):
        super().__init__(name)
        self.working_hour = working_hour

    def get_salary(self):
        return 200 * self.working_hour


class Salesman(Employee):
    """Salesperson"""

    def __init__(self, name, sales=0):
        super().__init__(name)
        self.sales = sales

    def get_salary(self):
        return 1800 + self.sales * 0.05
```

The three classes `Manager`, `Programmer`, and `Salesman` above all inherit from `Employee`, and all three classes override the `get_salary` method respectively. **Overriding means that a subclass re-implements an existing method of the parent class**. I believe everyone has noticed that the `get_salary` methods in the three subclasses are different, so this method will exhibit **polymorphic behavior** at runtime. Polymorphism simply means **calling the same method**, **different subclass objects doing different things**.

We complete this salary settlement system through the following code. Since programmers and salespeople need to enter their working hours and sales amounts for this month respectively, we use Python's built-in `isinstance` function to determine the type of employee object in the code below. The `type` function we discussed earlier can also identify the type of an object, but the `isinstance` function is more powerful because it can determine whether an object is a subtype under a certain inheritance structure. You can simply understand that the `type` function is an exact match of the object type, while the `isinstance` function is a fuzzy match of the object type.

```Python
emps = [
    Manager('刘备'), Programmer('诸葛亮'), Manager('曹操'), 
    Programmer('荀彧'), Salesman('吕布'), Programmer('张辽'),
]
for emp in emps:
    if isinstance(emp, Programmer):
        emp.working_hour = int(input(f'请输入{emp.name}本月工作时间: '))
    elif isinstance(emp, Salesman):
        emp.sales = float(input(f'请输入{emp.name}本月销售额: '))
    print(f'{emp.name}本月工资为: ￥{emp.get_salary():.2f}元')
```

### Brief Summary

The idea of object-oriented programming is very good and conforms to normal human thinking habits. However, to flexibly use abstraction, encapsulation, inheritance, and polymorphism in object-oriented programming requires long-term accumulation and沉淀. This cannot be achieved overnight; it is a journey of "the road ahead is long and winding, I will search high and low."
