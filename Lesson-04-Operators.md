## Lesson 04: Operators in Python

Python supports many types of operators. We'll first list them in a table, and then explain some operators that we will use right away.

| Operator                                                     | Description                      |
| ------------------------------------------------------------ | -------------------------------- |
| `[]` `[:]`                                                   | Subscript, slicing               |
| `**`                                                         | Exponentiation                   |
| `~` `+` `-`                                                  | Bitwise NOT, unary plus/minus    |
| `*` `/` `%` `//`                                             | Multiplication, division, modulus, floor division |
| `+` `-`                                                      | Addition, subtraction            |
| `>>` `<<`                                                    | Right shift, left shift          |
| `&`                                                          | Bitwise AND                      |
| `^` `\|`                                                     | Bitwise XOR, bitwise OR          |
| `<=` `<` `>` `>=`                                            | Less than or equal, less than, greater than, greater than or equal |
| `==` `!=`                                                    | Equal, not equal                 |
| `is`  `is not`                                               | Identity operators               |
| `in` `not in`                                                | Membership operators             |
| `not` `or` `and`                                             | Logical operators                |
| `=` `+=` `-=` `*=` `/=` `%=` `//=` `**=` `&=` `\|=` `^=` `>>=` `<<=` | (Compound) assignment operators |

> **Note**: The table above lists operators from top to bottom according to their precedence. Precedence refers to the order in which operations are executed when multiple operators appear in an expression. In actual development, if you are unsure about operator precedence, you can use parentheses to ensure the order of execution.

### Arithmetic Operators

Python's arithmetic operators are very rich. Besides the most familiar addition, subtraction, multiplication, and division, there are floor division, modulo (remainder), and exponentiation operators. The following example demonstrates the use of arithmetic operators.

```Python
"""
Arithmetic operators

Version: 0.1
Author: Luo Hao
"""
print(321 + 123)     # Addition
print(321 - 123)     # Subtraction
print(321 * 123)     # Multiplication
print(321 / 123)     # Division
print(321 % 123)     # Modulo
print(321 // 123)    # Floor division
print(321 ** 123)    # Exponentiation
```

### Assignment Operators

Assignment operators are probably the most common operators. Their purpose is to assign the value on the right to the variable on the left. The following example demonstrates the use of assignment operators and compound assignment operators.

```Python
"""
Assignment operators and compound assignment operators

Version: 0.1
Author: Luo Hao
"""
a = 10
b = 3
a += b        # Equivalent to: a = a + b
a *= a + 2    # Equivalent to: a = a * (a + 2)
print(a)      # Guess what will be output here
```

### Comparison Operators and Logical Operators

Comparison operators, sometimes called relational operators, include `==`, `!=`, `<`, `>`, `<=`, `>=`. I believe there's nothing much to explain; you can understand them at a glance. One thing to note is that equality comparison uses `==`, with two equal signs, because `=` is the assignment operator we just discussed. `==` is the equality comparison operator. Inequality comparison uses `!=`, which differs from the mathematical not-equal sign. Python 2 once used `<>` to represent inequality; just be aware of this. Comparison operators produce boolean values, either `True` or `False`.

There are three logical operators: `and`, `or`, and `not`. `and` literally means "and", so the `and` operator connects two boolean values. If both boolean values are `True`, the result is `True`; if either is `False`, the result is `False`. As you might have guessed, if the boolean value on the left of `and` is `False`, the result is `False` regardless of the value on the right, so the right side is skipped (short-circuit evaluation). This means that when the left side of `and` is `False`, the expression on the right is never executed. `or` literally means "or", so the `or` operator also connects two boolean values. If either boolean value is `True`, the result is `True`. Of course, `or` also has short-circuit behavior: when the left side is `True`, the right side is never executed. The `not` operator is followed by a boolean value and produces the opposite boolean value. That is, if the boolean value after `not` is `True`, the result is `False`; if it's `False`, the result is `True`.

```Python
"""
Using comparison operators and logical operators

Version: 0.1
Author: Luo Hao
"""
flag0 = 1 == 1
flag1 = 3 > 2
flag2 = 2 < 1
flag3 = flag1 and flag2
flag4 = flag1 or flag2
flag5 = not (1 != 2)
print('flag0 =', flag0)    # flag0 = True
print('flag1 =', flag1)    # flag1 = True
print('flag2 =', flag2)    # flag2 = False
print('flag3 =', flag3)    # flag3 = False
print('flag4 =', flag4)    # flag4 = True
print('flag5 =', flag5)    # flag5 = False
```

> **Note**: Comparison operators have higher precedence than assignment operators, so `flag0 = 1 == 1` first evaluates `1 == 1` to produce the boolean value `True`, and then assigns this value to variable `flag0`. The `print` function can output multiple values separated by commas, with spaces between them by default.

### Examples of Operators

#### Example 1: Convert Fahrenheit to Celsius.

> **Hint**: The formula for converting Fahrenheit to Celsius is: `C = (F - 32) / 1.8`.

```Python
"""
Convert Fahrenheit to Celsius

Version: 0.1
Author: Luo Hao
"""
f = float(input('Please enter Fahrenheit temperature: '))
c = (f - 32) / 1.8
print('%.1f Fahrenheit = %.1f Celsius' % (f, c))
```

> **Note**: When using the `print` function to output, you can also format the string content. The string `%.1f` in the `print` function above is a placeholder that will be replaced by a `float` variable value. Similarly, if the string contains `%d`, it can be replaced by an `int` variable value, and `%s` will be replaced by a string value. Besides this formatting method, you can also format strings in the following way, where `{f:.1f}` and `{c:.1f}` can first be seen as `{f}` and `{c}`, meaning they will be replaced by the values of variables `f` and `c` during output. The `:.1f` indicates a floating-point number with one decimal place.
>
> ```Python
> print(f'{f:.1f} Fahrenheit = {c:.1f} Celsius')
> ```

#### Example 2: Calculate the circumference and area of a circle given its radius.

```Python
"""
Calculate the circumference and area of a circle given the radius

Version: 0.1
Author: Luo Hao
"""
radius = float(input('Please enter the radius of the circle: '))
perimeter = 2 * 3.1416 * radius
area = 3.1416 * radius * radius
print('Perimeter: %.2f' % perimeter)
print('Area: %.2f' % area)
```

#### Example 3: Determine if a year is a leap year.

```Python
"""
Input a year, output True if it's a leap year, otherwise output False

Version: 0.1
Author: Luo Hao
"""
year = int(input('Please enter a year: '))
is_leap = year % 4 == 0 and year % 100 != 0 or year % 400 == 0
print(is_leap)
```

> **Note**: Comparison operators produce boolean values, and the logical operators `and` and `or` combine these boolean values, ultimately resulting in a single boolean value. Leap years output `True`, common years output `False`.

### Summary

Through the examples above, I believe you can see that learning to use operators and expressions composed of operators can help us solve many practical problems. **Operators and expressions are very important for any programming language**.
