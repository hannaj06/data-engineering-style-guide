
# Style
- [General](#general)
- [Naming](#naming)
- [Functions](#functions)
- [Comments](#comments)
- [Formatting and Structure](#formatting-and-structure)
- [Python](#python)
- [SQL](sql.md#sql-style-guide)
- [Snowflake](sql.md#snowflake-guide)

A note on language:

- "Avoid" means don't do it unless you have good reason.
- "Don't" means there is never a good reason.
- "Prefer" indicates a better option than alternatives.
- "Use" is a positive instruction.

## General
- Keep it simple.
- Don't repeat yourself (DRY).
- Follow the [boy scout rule](https://martinfowler.com/bliki/OpportunisticRefactoring.html). Leave code cleaner than you found it.
- Don't guess at future functionality. [You aren't gonna need it](https://martinfowler.com/bliki/Yagni.html).
- Don't duplicate the functionality of a built-in library.
- Most importantly, be consistent.

## Naming
- Use descriptive and unambiguous names that reveal intent.
- Make meaningful distinctions. Could a reader easily understand the distinction between `account_info` and `account_data`?
- Pick one word per concept, e.g. don't use both `fetch_account` and `get_account` to perform similar operations.
- Avoid abbreviations.
- Avoid single character names. `i` is acceptable for iterators/counters with a small scope, as is `e` as an exception in `try/except` blocks.
- Avoid encoding data types into names, e.g. use `accounts` instead of `account_list`.
- Prefer to name items in an iterator the singular of the collection, e.g. `for account in accounts:`
- Prefer to name functions with verbs and classes with nouns.

## Functions
- A function should only do one thing.
- Prefer small functions. There is no hard rule, but fewer than 15 lines is best.
- Prefer fewer arguments. Is the function doing too much? Should the arguments be attributes of a single object?

## Comments
- Prefer code to be as self-explanatory as possible.
- Don't write comments that re-explain what the code is doing.
- Use comments to add context that can't be expressed in code. Say why, not what.

## Formatting and Structure
- Use vertical whitespace to group logically related lines of code.
- Group similar or dependent functions near each other.
- Declare variables close to their usage.
- Use spaces/soft tabs, end files with a blank newline, and trim trailing whitespace. Most editors have settings to do this automatically.

## Python
- For anything not explicitly outlined in this guide, follow [PEP-8](https://www.python.org/dev/peps/pep-0008/).
- Use [Black](https://black.readthedocs.io/en/stable/) and [Flake8](https://flake8.pycqa.org/en/latest/) to enforce a consistent style.
- Avoid global variables, with the exception of module and class constants such as `MAX_RETRIES = 3`.
- Prefer list comprehension to `map`, `filter`, `reduce`.
```python
def double(number):
    return number * 2

numbers = [1,2,3]

# No
doubles = map(double, numbers)

# Yes
doubles = [double(number) for number in numbers]
```
- List comprehension and ternary operators should only be used if the resulting expression fits on one line. Otherwise, use traditional loops and if statements.
```python
# Yes
variable = short_function() if condition else other_function()

# No
variable = (
    some_long_function_name()
    if first_condition and second_condition
    else some_even_longer_function_name()
)

# Yes
if first_condition and second_condition:
    variable = some_long_function_name()
else:
    variable = some_even_longer_function_name()
```
- Don't use [mutable objects for default argument values]((https://docs.python-guide.org/writing/gotchas/#mutable-default-arguments)).
```python
# No:
def append_something(things=[]):
    things.append(1)
    return things

append_something() # => [1]
append_something() # => [1, 1]

# Yes:
def append_something(things=None):
    if things is None:
        things = []
    things.append(1)
    return things
```
- Use implicit `False` where possible e.g. `if foo:` instead of `if foo != []:` or `if len(foo) > 0:`. Explicitly check for `None` and integer values that would evaluate to `False`.
- Use `snake_case` for functions/variables, `CapWords` for classes, and `SCREAMING_SNAKE_CASE` for constants.
- Use a single leading underscore e.g. `_single_leading_underscore` in names as a weak internal use indicator. These objects should be considered private and subject to change without notice.
- Don't use catch-all `except:` or `except Exception` statements unless you re-raise the exception.
- All files should be importable without executing the main functionality. This means checking `if __name__ == "__main__":` in any file that is intended as executable.
