## Lesson 05: Branch Structure

### Application Scenarios

So far, the Python code we have written executes statements one by one in order. This code structure is usually called sequential structure. However, sequential structure alone cannot solve all problems. For example, suppose we design a game where the condition to pass the first level is for the player to score 1000 points. After completing the game, we need to decide whether to let the player enter the second level or tell them "Game Over" based on their score. This creates two branches, and only one of them will be executed. There are many similar scenarios. We call this structure "branch structure" or "selection structure". Take a minute and try to think of at least five more examples like this.

### Using the if Statement

In Python, you can use the `if`, `elif`, and `else` keywords to construct branch structures. **Keywords** are words with special meanings. `if` and `else` are keywords specifically used for constructing branch structures. Obviously, you cannot use them as variable names. The following example demonstrates how to construct a branch structure.

```Python
"""
User authentication

Version: 0.1
Author: Luo Hao
"""
username = input('Please enter username: ')
password = input('Please enter password: ')
# Authentication succeeds if username is admin and password is 123456, otherwise fails
if username == 'admin' and password == '123456':
    print('Authentication successful!')
else:
    print('Authentication failed!')
```

It should be noted that unlike programming languages such as C++ and Java, Python does not use curly braces to construct code blocks. Instead, **it uses indentation to indicate the hierarchy of code**. If multiple statements need to be executed when the `if` condition is true, just keep the same indentation for all those statements. In other words, **consecutive lines of code with the same indentation belong to the same code block**, forming a single execution unit. **Indentation** can use any number of spaces, but **4 spaces are typically used**. We strongly recommend **not using the tab key to indent code**. If you're used to doing so, you can **configure your code editor to automatically convert one tab to 4 spaces**. Many code editors support this feature.

> **Tip**: There is a `:` at the end of `if` and `else`, which is a colon entered in English input mode. Special characters like `'`, `"`, `=`, `(`, `)` in the program should also be entered in English input mode. Many beginners often overlook this and encounter various mysterious error messages when running their code. **We strongly recommend** that you **enable English input mode** (note: English input mode, not the English input mode of a Chinese IME) when writing code to avoid many unnecessary issues.

To construct more branches, you can use the `if...elif...else...` structure or nested `if...else...` structures. The following code demonstrates how to use a multi-branch structure to evaluate a piecewise function.

$$
f(x) = \begin{cases} 3x - 5, & (x \gt 1) \\\\ x + 2, & (-1 \le x \le 1) \\\\ 5x + 3, & (x \lt -1) \end{cases}
$$

```Python
"""
Piecewise function evaluation

Version: 0.1
Author: Luo Hao
"""
x = float(input('x = '))
if x > 1:
    y = 3 * x - 5
elif x >= -1:
    y = x + 2
else:
    y = 5 * x + 3
print(f'f({x}) = {y}')
```

Of course, depending on actual development needs, branch structures can be nested. For example, after determining whether the player has passed the level, you may also want to rate their performance (e.g., awarding two or three stars) based on the number of treasures or items they obtained. In this case, we need to construct a new branch structure inside `if`. Similarly, `elif` and `else` can also contain new branches. This is called a nested branch structure. The code above can also be written as follows.

```Python
"""
Piecewise function evaluation

Version: 0.1
Author: Luo Hao
"""
x = float(input('x = '))
if x > 1:
    y = 3 * x - 5
else:
    if x >= -1:
        y = x + 2
    else:
        y = 5 * x + 3
print(f'f({x}) = {y}')
```

> **Note**: You can evaluate and judge for yourself which of the two approaches is better. There is a saying in [**The Zen of Python**](https://zhuanlan.zhihu.com/p/111843067): "**Flat is better than nested**". Code "flatness" is advocated because deeply nested code can seriously affect readability. Therefore, using a flatter structure is often a better choice in many scenarios.

### Some Examples

#### Example 1: Convert between inches and centimeters.

```Python
"""
Convert between imperial inches and metric centimeters

Version: 0.1
Author: Luo Hao
"""
value = float(input('Please enter length: '))
unit = input('Please enter unit: ')
if unit == 'in' or unit == 'inch':
    print('%f inches = %f centimeters' % (value, value * 2.54))
elif unit == 'cm' or unit == 'centimeter':
    print('%f centimeters = %f inches' % (value, value / 2.54))
else:
    print('Please enter a valid unit')
```

#### Example 2: Convert percentage scores to letter grades.

> **Requirement**: Output A for scores 90 and above; output B for 80-89; output C for 70-79; output D for 60-69; output E for below 60.

```Python
"""
Convert percentage score to letter grade

Version: 0.1
Author: Luo Hao
"""
score = float(input('Please enter score: '))
if score >= 90:
    grade = 'A'
elif score >= 80:
    grade = 'B'
elif score >= 70:
    grade = 'C'
elif score >= 60:
    grade = 'D'
else:
    grade = 'E'
print('The corresponding grade is:', grade)
```

#### Example 3: Input three side lengths; if they can form a triangle, calculate the perimeter and area.

```Python
"""
Determine whether the input side lengths can form a triangle; if so, calculate the perimeter and area

Version: 0.1
Author: Luo Hao
"""
a = float(input('a = '))
b = float(input('b = '))
c = float(input('c = '))
if a + b > c and a + c > b and b + c > a:
    peri = a + b + c
    print(f'Perimeter: {peri}')
    half = peri / 2
    area = (half * (half - a) * (half - b) * (half - c)) ** 0.5
    print(f'Area: {area}')
else:
    print('Cannot form a triangle')
```

> **Note**: The formula used above to calculate the area of a triangle from its side lengths is called [Heron's formula](https://en.wikipedia.org/wiki/Heron%27s_formula).

### Brief Summary

Now that you've learned about branch structures and loop structures in Python, you can solve many practical problems using Python programs. This lesson should have helped you remember the keywords `if`, `elif`, and `else`, and how to use them to construct branch structures. In the next lesson, we will introduce loop structures. After finishing these two lessons, you will find that you can write a lot of very interesting code. Keep going!
