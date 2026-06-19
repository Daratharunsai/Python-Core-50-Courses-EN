## Lesson 30: Application of Regular Expressions

### Regular Expression Basics

When writing programs that handle strings, you often encounter the need to find strings within a text that match certain rules. Regular expressions are tools used to describe these rules. In other words, we can use regular expressions to define matching patterns for strings — how to check if a string matches a certain pattern, or to extract or replace parts of a string that match a pattern.

To give a simple example, if you have used file search in Windows and used wildcards (`*` and `?`) when specifying filenames, then regular expressions are similar text matching tools. However, regular expressions are more powerful than wildcards; they can describe your needs more precisely. Of course, the price you pay is that writing a regular expression is much more complex than using wildcards, because anything that brings you benefits requires a corresponding effort.

Another example: we obtain a string from somewhere (maybe a text file or an online news article) and want to find phone numbers and landline numbers in the string. Of course, we can assume that mobile phone numbers are 11 digits (note that they are not random 11-digit numbers, because you've never seen a phone number like "25012345678"), while landline numbers follow a pattern like "area code-number". Without regular expressions, completing this task would be quite troublesome. Originally, computers were created for mathematical calculations, and the information they processed was mostly numerical. However, today, much of the information we process in daily work is text data. We want computers to recognize and process text that matches certain patterns, and regular expressions become very important. Today, almost all programming languages support regular expression operations. Python supports regular expression operations through the `re` module in its standard library.

For knowledge about regular expressions, you can read a very famous blog post called [Regular Expression 30-Minute Tutorial](https://deerchao.net/tutorials/regex/regex.htm). After reading this article, you will be able to understand the table below, which is a summary of some basic symbols in regular expressions.

| Symbol    | Explanation                         | Example             | Description                                                                        |
| --------- | ----------------------------------- | ------------------- | ---------------------------------------------------------------------------------- |
| `.`       | Matches any character               | `b.t`               | Can match bat / but / b#t / b1t, etc.                                              |
| `\w`      | Matches letter/digit/underscore     | `b\wt`              | Can match bat / b1t / b_t, etc.<br>But cannot match b#t                            |
| `\s`      | Matches whitespace (including \r, \n, \t, etc.) | `love\syou` | Can match love you                                                                 |
| `\d`      | Matches a digit                     | `\d\d`              | Can match 01 / 23 / 99, etc.                                                       |
| `\b`      | Matches a word boundary             | `\bThe\b`           |                                                                                    |
| `^`       | Matches the start of a string       | `^The`              | Can match strings starting with The                                                |
| `$`       | Matches the end of a string         | `.exe$`             | Can match strings ending with .exe                                                 |
| `\W`      | Matches non-letter/digit/underscore | `b\Wt`              | Can match b#t / b@t, etc.<br>But cannot match but / b1t / b_t, etc.                |
| `\S`      | Matches non-whitespace character    | `love\Syou`         | Can match love#you, etc.<br>But cannot match love you                              |
| `\D`      | Matches non-digit                   | `\d\D`              | Can match 9a / 3# / 0F, etc.                                                       |
| `\B`      | Matches non-word boundary           | `\Bio\B`            |                                                                                    |
| `[]`      | Matches any single character from the set | `[aeiou]`      | Can match any vowel character                                                      |
| `[^]`     | Matches any single character not in the set | `[^aeiou]`   | Can match any non-vowel character                                                  |
| `*`       | Matches 0 or more times             | `\w*`               |                                                                                    |
| `+`       | Matches 1 or more times             | `\w+`               |                                                                                    |
| `?`       | Matches 0 or 1 time                 | `\w?`               |                                                                                    |
| `{N}`     | Matches exactly N times             | `\w{3}`             |                                                                                    |
| `{M,}`    | Matches at least M times            | `\w{3,}`            |                                                                                    |
| `{M,N}`   | Matches at least M and at most N times | `\w{3,6}`        |                                                                                    |
| `\|`       | Branch                              | `foo\|bar`          | Can match foo or bar                                                               |
| `(?#)`    | Comment                             |                     |                                                                                    |
| `(exp)`   | Matches exp and captures in auto-named group |                  |                                                                                    |
| `(?<name>exp)` | Matches exp and captures in group named name |               |                                                                                    |
| `(?:exp)` | Matches exp but does not capture    |                     |                                                                                    |
| `(?=exp)` | Matches position before exp         | `\b\w+(?=ing)`      | Can match "danc" in "I'm dancing"                                                  |
| `(?<=exp)` | Matches position after exp         | `(?<=\bdanc)\w+\b`  | Can match the first "ing" in "I love dancing and reading"                          |
| `(?!exp)` | Matches position not followed by exp |                    |                                                                                    |
| `(?<!exp)` | Matches position not preceded by exp |                   |                                                                                    |
| `*?`      | Repeats any number of times, but as few as possible | `a.*b`<br>`a.*?b` | Apply regex to aabab: former matches entire "aabab", latter matches "aab" and "ab" |
| `+?`      | Repeats 1 or more times, but as few as possible |                   |                                                                                    |
| `??`      | Repeats 0 or 1 time, but as few as possible |                     |                                                                                    |
| `{M,N}?`  | Repeats M to N times, but as few as possible |                   |                                                                                    |
| `{M,}?`   | Repeats M or more times, but as few as possible |                 |                                                                                    |

> **Note:** If the character you need to match is a special character in regular expressions, you can use `\` for escaping. For example, to match a decimal point, you can write `\.` because writing `.` directly would match any character. Similarly, to match parentheses, you must write `\(` and `\)`, otherwise parentheses are treated as grouping in regular expressions.

### Python's Support for Regular Expressions

Python provides the `re` module to support regular expression operations. Below are the core functions in the `re` module.

| Function                                         | Description                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `compile(pattern, flags=0)`                      | Compiles a regular expression and returns a regular expression object                                    |
| `match(pattern, string, flags=0)`                | Matches the string with the regex; returns a match object on success, otherwise returns `None`           |
| `search(pattern, string, flags=0)`               | Searches the string for the first occurrence of the regex pattern; returns a match object on success, otherwise returns `None` |
| `split(pattern, string, maxsplit=0, flags=0)`    | Splits the string using the regex pattern as delimiter; returns a list                                   |
| `sub(pattern, repl, string, count=0, flags=0)`   | Replaces regex matches in the string with the specified string; `count` can specify the number of replacements |
| `fullmatch(pattern, string, flags=0)`            | Full match version of `match` (from start to end of string)                                              |
| `findall(pattern, string, flags=0)`              | Finds all matches of the regex pattern in the string; returns a list of strings                          |
| `finditer(pattern, string, flags=0)`             | Finds all matches of the regex pattern in the string; returns an iterator                                |
| `purge()`                                        | Clears the cache of implicitly compiled regular expressions                                              |
| `re.I` / `re.IGNORECASE`                         | Case-insensitive matching flag                                                                           |
| `re.M` / `re.MULTILINE`                          | Multi-line matching flag                                                                                 |

> **Note:** The functions in the `re` module mentioned above can also be replaced in actual development by methods of the regex object (`Pattern` object). If a regular expression needs to be used repeatedly, it is undoubtedly wiser to first compile the regex using the `compile` function and create a regex object.

Next, we will use a series of examples to show you how to use regular expressions in Python.

#### Example 1: Validate whether the input username and QQ number are valid and provide corresponding prompt messages.

```Python
"""
Requirements: Username must consist of letters, digits, or underscores and be between 6 and 20 characters long.
QQ number must be 5 to 12 digits and cannot start with 0.
"""
import re

username = input('Please enter username: ')
qq = input('Please enter QQ number: ')
# The first argument of the match function is a regex string or regex object
# The second argument of the match function is the string object to match against the regex
m1 = re.match(r'^[0-9a-zA-Z_]{6,20}$', username)
if not m1:
    print('Please enter a valid username.')
# The fullmatch function requires the string to exactly match the regex
# So the regex does not need start and end anchors
m2 = re.fullmatch(r'[1-9]\d{4,11}', qq)
if not m2:
    print('Please enter a valid QQ number.')
if m1 and m2:
    print('The information you entered is valid!')
```

> **Note:** When writing regular expressions above, we used the "raw string" notation (adding `r` before the string). A "raw string" means that every character in the string has its literal meaning. More directly, there are no so-called escape characters in the string. Because there are many metacharacters and places that need escaping in regular expressions, if you don't use raw strings, you would need to write backslashes as `\\`, for example, `\d` for digits would need to be written as `\\d`. This is not only inconvenient to write but also difficult to read.

#### Example 2: Extract domestic mobile phone numbers from a piece of text.

The image below shows the mobile number segments launched by the three domestic operators as of the end of 2017.

<img src="https://github.com/jackfrued/mypic/raw/master/20210803203134.png">

```Python
import re

# Create a regex object, using lookahead and lookbehind to ensure no digits appear before or after the phone number
pattern = re.compile(r'(?<=\D)1[34578]\d{9}(?=\D)')
sentence = '''Important things are repeated 8130123456789 times. My phone number is 13512346789, this is a nice number,
not 15600998765, nor 110 or 119. Wang Dachui's phone number is 15600998765.'''
# Method 1: Find all matches and save them to a list
tels_list = re.findall(pattern, sentence)
for tel in tels_list:
    print(tel)
print('--------Fancy Separator--------')

# Method 2: Use an iterator to get match objects and retrieve matched content
for temp in pattern.finditer(sentence):
    print(temp.group())
print('--------Fancy Separator--------')

# Method 3: Use the search function to specify a search position and find all matches
m = pattern.search(sentence)
while m:
    print(m.group())
    m = pattern.search(sentence, m.end())
```

> **Note:** The regular expression above for matching domestic mobile phone numbers is not perfect. For example, numbers starting with 14 are only 145 or 147, but the regex above does not account for this. A better regex for matching domestic mobile phone numbers is: `(?<=\D)(1[38]\d{9}|14[57]\d{8}|15[0-35-9]\d{8}|17[678]\d{8})(?=\D)`. There are already mobile numbers starting with 19 and 16 in China, but these are not within our consideration for now.

#### Example 3: Replace inappropriate content in a string

```Python
import re

sentence = 'Oh, shit! You are an idiot? Fuck you.'
purified = re.sub('fuck|shit|[idiot|stupid]',
                  '*', sentence, flags=re.IGNORECASE)
print(purified)  # Oh, *! You are *? * you.
```

> **Note:** The regex-related functions in the `re` module all have a `flags` parameter, which represents the matching flags for the regex. You can use this flag to specify whether to ignore case, perform multi-line matching, display debug information, etc. If you need to specify multiple values for the `flags` parameter, you can use the [bitwise OR operator](http://www.runoob.com/python/python-operators.html#ysf5) to combine them, such as `flags=re.I | re.M`.

#### Example 4: Split a long string

```Python
import re

poem = 'Moonlight before my bed, I suspect it is frost on the ground. I raise my head to look at the bright moon, I lower my head to think of my hometown.'
sentences_list = re.split(r'[，。]', poem)
sentences_list = [sentence for sentence in sentences_list if sentence]
for sentence in sentences_list:
    print(sentence)
```

### Brief Summary

Regular expressions are really powerful in string processing and matching. Through the examples above, I believe you have already experienced the charm of regular expressions. Of course, writing a regular expression is not that easy for beginners, but many things improve with practice. Just go ahead and try boldly. There is an online [regular expression testing tool](https://c.runoob.com/front-end/854) that should help you to some extent.
