## Lesson 06: Loop Structure

### Application Scenarios

When writing programs, we will inevitably encounter scenarios where a certain instruction or set of instructions needs to be executed repeatedly. For example, consider a program that controls a robot playing soccer. If the robot has the ball but is not yet within shooting range, we need to continuously issue commands for the robot to move toward the goal. In this scenario, moving the robot toward the goal is an action that needs to be repeated. Of course, this would also involve the branch structure from the previous lesson to determine whether the robot has the ball and whether it is within shooting range. Another simple example: if we want to print "hello, world" on the screen every second for an hour, we certainly wouldn't write the `print('hello, world')` statement 3600 times. We need to construct a loop structure.

A loop structure is a structure in a program that controls the repeated execution of a certain instruction or set of instructions. In Python, there are two ways to construct loop structures: the `for-in` loop and the `while` loop.

### for-in Loop

If you know exactly how many times the loop will execute, we recommend using the `for-in` loop, such as outputting 100 lines of "hello, world". The block of statements controlled by the `for-in` loop is also constructed using indentation, exactly the same as the branch structure. Take a look at the code below and you'll understand.

```Python
"""
Sum 1 to 100 using a for loop

Version: 0.1
Author: Luo Hao
"""
total = 0
for x in range(1, 101):
    total += x
print(total)
```

It should be noted that `range(1, 101)` in the code above constructs a range from `1` to `100`. When we place such a range in a `for-in` loop, we can use the loop variable `x` to successively take out integers from `1` to `100`. Of course, `range` is very flexible. Here are some examples:

- `range(101)`: Generates integers from 0 to 100. Note that 101 is not included.
- `range(1, 101)`: Generates integers from 1 to 100. This is a half-open interval (inclusive of the start, exclusive of the end).
- `range(1, 101, 2)`: Generates odd numbers from 1 to 100, where 2 is the step size (the value to increment by each time).
- `range(100, 0, -2)`: Generates even numbers from 100 down to 1, where -2 is the step size (the value to decrement by each time).

With this knowledge, we can use the following code to sum even numbers between 1 and 100.

```Python
"""
Sum even numbers between 1 and 100 using a for loop

Version: 0.1
Author: Luo Hao
"""
total = 0
for x in range(2, 101, 2):
    total += x
print(total)
```

### while Loop

If you need to construct a loop structure where the exact number of iterations is unknown, we recommend using the `while` loop. The `while` loop controls the loop using an expression that produces a `bool` value. When the expression evaluates to `True`, the loop continues; when it evaluates to `False`, the loop ends.

Let's look at a "guess the number" game to see how to use the `while` loop. The rules of the guess the number game are: the computer generates a random number between `1` and `100`, the player enters their guess, and the computer gives corresponding hints (higher, lower, or correct). If the player guesses correctly, the computer tells the player how many guesses they made, and the game ends; otherwise, the game continues.

```Python
"""
Guess the number game

Version: 0.1
Author: Luo Hao
"""
import random

# Generate a random number between 1 and 100
answer = random.randint(1, 100)
counter = 0
while True:
    counter += 1
    number = int(input('Please enter: '))
    if number < answer:
        print('A bit higher')
    elif number > answer:
        print('A bit lower')
    else:
        print('Congratulations, you guessed it!')
        break
# When exiting the while loop, display how many times the user guessed
print(f'You guessed a total of {counter} times')
```

### break and continue

In the code above, we used `while True` to construct a loop with an always-true condition, meaning that without special handling, the loop would never end. This is commonly known as an "infinite loop". To exit the loop structure when the user guesses correctly, we used the `break` keyword, which terminates the loop early. Note that `break` only terminates the loop it is in. This is important to keep in mind when using nested loop structures. We'll cover nested loop structures below. Besides `break`, there is another keyword called `continue`, which can skip the remaining code in the current iteration and directly proceed to the next iteration of the loop.

### Nested Loop Structures

Like branch structures, loop structures can also be nested. That is, you can construct a loop structure inside another loop. The following example demonstrates how to output a multiplication table (the 99 multiplication table) using nested loops.

```Python
"""
Print the multiplication table

Version: 0.1
Author: Luo Hao
"""
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f'{i}*{j}={i * j}', end='\t')
    print()
```

Obviously, in the code above, the outer loop controls the total number of rows (9 rows), while the inner loop controls how many columns each row outputs. The output in the inner loop represents all the columns in one row of the multiplication table. Therefore, when the inner loop completes, a `print()` is used to achieve a newline effect.

### Loop Examples

#### Example 1: Input a positive integer and determine if it is a prime number.

> **Hint**: A prime number is an integer greater than 1 that is only divisible by 1 and itself.

```Python
"""
Input a positive integer and determine if it is a prime number

Version: 0.1
Author: Luo Hao
"""
num = int(input('Please enter a positive integer: '))
end = int(num ** 0.5)
is_prime = True
for x in range(2, end + 1):
    if num % x == 0:
        is_prime = False
        break
if is_prime and num != 1:
    print(f'{num} is a prime number')
else:
    print(f'{num} is not a prime number')
```

#### Example 2: Input two positive integers and calculate their greatest common divisor and least common multiple.

> **Hint**: The greatest common divisor of two numbers is the largest number among their common factors. The least common multiple is the smallest number that is divisible by both numbers.

```Python
"""
Input two positive integers and calculate their greatest common divisor and least common multiple

Version: 0.1
Author: Luo Hao
"""

x = int(input('x = '))
y = int(input('y = '))
for factor in range(x, 0, -1):
    if x % factor == 0 and y % factor == 0:
        print(f'The greatest common divisor of {x} and {y} is {factor}')
        print(f'The least common multiple of {x} and {y} is {x * y // factor}')
        break
```

### Brief Summary

Now that you've learned about branch structures and loop structures in Python, you can solve many practical problems. Through this lesson, you should know that you can use the `for` and `while` keywords to construct loop structures. **If you know the number of iterations, we usually use a** `for` **loop**; if **the number of iterations is uncertain, you can use a** `while` **loop**. You can also **use** `break` **to terminate a loop early**.
