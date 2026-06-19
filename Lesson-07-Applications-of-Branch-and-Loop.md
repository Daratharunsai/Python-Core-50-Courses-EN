## Lesson 07: Applications of Branch and Loop Structures

Through the previous two lessons, you have gained an intuitive understanding of Python's branch and loop structures. The importance of **branch and loop structures** is self-evident — they are **the foundation of program logic**, but they are also a relatively difficult part for beginners. Most beginners can understand the purpose and usage of branch and loop structures after learning them, but when faced with real problems, they don't know where to start. **It's easy to understand someone else's code, but it's very difficult to write the same code yourself.** If you have the same problems and confusion, don't be discouraged — this just means you're at the very beginning of your programming journey, and **you haven't practiced enough to write code freely yet**. As long as you strengthen your programming practice, this problem will be solved eventually. Below we will explain some classic cases.

### Classic Mini Cases

#### Example 1: Finding Narcissistic Numbers.

> **Note**: Narcissistic numbers are also known as pluperfect digital invariants (PPDI), self-love numbers, self-power numbers, Armstrong numbers. They are 3-digit numbers where the sum of the cubes of each digit equals the number itself, for example: $ 153=1^3+5^3+3^3 $.

The key to this problem is splitting a three-digit number into its ones, tens, and hundreds places. This is easily done using Python's `//` (integer division) and `%` (modulo) operators, as shown in the code below.

```Python
"""
Find all Narcissistic numbers

Version: 0.1
Author: Luo Hao
"""
for num in range(100, 1000):
    low = num % 10
    mid = num // 10 % 10
    high = num // 100
    if num == low ** 3 + mid ** 3 + high ** 3:
        print(num)
```

The technique of using `//` and `%` to split a number is quite common when writing code. If we want to reverse a positive integer with an unknown number of digits — for example, turning `12345` into `54321` — we can also use these two operators, as shown in the code below.

```Python
"""
Reversal of a positive integer

Version: 0.1
Author: Luo Hao
"""
num = int(input('num = '))
reversed_num = 0
while num > 0:
    reversed_num = reversed_num * 10 + num % 10
    num //= 10
print(reversed_num)
```

#### Example 2: Hundred Money Hundred Chickens Problem.

> **Note**: The Hundred Money Hundred Chickens problem was proposed by the ancient Chinese mathematician [Zhang Qiujian](https://baike.baidu.com/item/%E5%BC%A0%E4%B8%98%E5%BB%BA/10246238) in his book *Suàn Jīng* (The Mathematical Classic). The problem states: A rooster costs 5 coins, a hen costs 3 coins, and three chicks cost 1 coin. With 100 coins, buy exactly 100 chickens. How many roosters, hens, and chicks are there?

```Python
"""
Hundred Money Hundred Chickens Problem

Version: 0.1
Author: Luo Hao
"""
# Assume the number of roosters is x, ranging from 0 to 20
for x in range(0, 21):
    # Assume the number of hens is y, ranging from 0 to 33
    for y in range(0, 34):
        z = 100 - x - y
        if 5 * x + 3 * y + z // 3 == 100 and z % 3 == 0:
            print(f'Roosters: {x}, Hens: {y}, Chicks: {z}')
```

The method used above is called **brute force enumeration**, also known as **exhaustive search**. This method enumerates all possible candidates in the solution space one by one and checks whether each candidate satisfies the problem description, ultimately arriving at the solution. While this approach may seem笨拙 (crude), it is usually a feasible and even good choice for computers with their powerful computational capabilities — as long as a solution exists, it will be found.

#### Example 3: CRAPS Gambling Game.

> **Note**: CRAPS, also known as craps or dice, is a very popular table gambling game in Las Vegas, USA. The game uses two dice, and players roll them to obtain a score. The simplified rules are: On the first roll, if the player rolls a 7 or 11, the player wins; if the player rolls a 2, 3, or 12, the dealer wins; if the player rolls any other number, the player continues rolling. If the player rolls a 7, the dealer wins; if the player rolls the same number as the first roll, the player wins; otherwise, the player continues rolling until a winner is determined.

```Python
"""
Craps Gambling Game
We set the player's initial bet amount to 1000 yuan
The game ends when the player goes bankrupt (loses all money)

Version: 0.1
Author: Luo Hao
"""
from random import randint

money = 1000
while money > 0:
    print(f'Your total assets: {money} yuan')
    go_on = False
    # The bet amount must be greater than 0 and less than or equal to the player's total assets
    while True:
        debt = int(input('Please place your bet: '))
        if 0 < debt <= money:
            break
    # First roll of the dice
    # Use uniformly distributed random numbers from 1 to 6 to simulate the dice roll
    first = randint(1, 6) + randint(1, 6)
    print(f'\nPlayer rolled {first}')
    if first == 7 or first == 11:
        print('Player wins!\n')
        money += debt
    elif first == 2 or first == 3 or first == 12:
        print('Dealer wins!\n')
        money -= debt
    else:
        go_on = True
    # If the first roll did not decide the winner, the game continues
    while go_on:
        go_on = False
        current = randint(1, 6) + randint(1, 6)
        print(f'Player rolled {current}')
        if current == 7:
            print('Dealer wins!\n')
            money -= debt
        elif current == first:
            print('Player wins!\n')
            money += debt
        else:
            go_on = True
print('You are bankrupt, game over!')
```

#### Example 4: Fibonacci Sequence.

> **Note**: The Fibonacci sequence, also commonly known as the golden ratio sequence, was introduced by the Italian mathematician Leonardo Fibonacci in his book *Liber Abaci* when studying the rabbit population growth rate under ideal assumptions. Therefore, this sequence is also often jokingly called the "rabbit sequence." The Fibonacci sequence is characterized by the first two numbers both being 1; starting from the third number, each number is the sum of the two preceding numbers. Following this rule, the first 10 numbers of the Fibonacci sequence are: `1, 1, 2, 3, 5, 8, 13, 21, 34, 55`. The Fibonacci sequence has direct applications in modern physics, quasicrystal structures, chemistry, and other fields.

```Python
"""
Output the first 20 numbers of the Fibonacci sequence

Version: 0.1
Author: Luo Hao
"""

a, b = 0, 1
for _ in range(20):
    a, b = b, a + b
    print(a)
```

#### Example 5: Printing Prime Numbers Within 100.

> **Note**: A prime number is a positive integer that is only divisible by 1 and itself (excluding 1).

```Python
"""
Output prime numbers within 100

Version: 0.1
Author: Luo Hao
"""
for num in range(2, 100):
    # Assume num is prime
    is_prime = True
    # Look for factors of num in the range 2 to num-1
    for factor in range(2, num):
        # If a factor of num is found, num is not prime
        if num % factor == 0:
            is_prime = False
            break
    # If the boolean value is True, then num is prime
    if is_prime:
        print(num)
```

### Brief Summary

Again: **Branch and loop structures are very important** — they are the foundation of program logic. **You must practice extensively to achieve mastery.** The CRAPS gambling game example we just discussed can serve as a benchmark. If you can complete that code smoothly, you have mastered the knowledge of branch and loop structures.
