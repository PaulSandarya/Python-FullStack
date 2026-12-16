# Python Technical Evaluation: 50 Questions with Answers

Covers basics, data structures, functions and OOP, advanced concepts, and practical coding problems.


---

## Section 1: Python Basics

### Q1. What is Python, and what are its key features?

**Answer:** Python is a high-level, interpreted, dynamically typed, general-purpose language. Key features: simple readable syntax, automatic memory management (garbage collection), large standard library, multi-paradigm support (procedural, OOP, functional), and cross-platform portability.

### Q2. What is the difference between a list and a tuple?

**Answer:** Lists are mutable (can be changed after creation) and use [ ]. Tuples are immutable and use ( ). Tuples are slightly faster, use less memory, and can be used as dictionary keys if all elements are hashable.

### Q3. What are Python's built-in data types?

**Answer:** Numeric: int, float, complex. Sequence: str, list, tuple, range. Mapping: dict. Set types: set, frozenset. Boolean: bool. Binary: bytes, bytearray, memoryview. None type: NoneType.

### Q4. What is the difference between == and is?

**Answer:** == compares values (equality). `is` compares identity (whether both names refer to the same object in memory).

```python
a = [1, 2]
b = [1, 2]
print(a == b)   # True
print(a is b)   # False
```

### Q5. What is PEP 8?

**Answer:** PEP 8 is the official Python style guide. It covers naming conventions (snake_case for functions and variables, CamelCase for classes), 4-space indentation, a line length of 79 characters, and import ordering.

### Q6. How is memory managed in Python?

**Answer:** Python uses a private heap managed by the interpreter. It combines reference counting with a cyclic garbage collector that frees objects involved in reference cycles. Memory allocation is handled by the Python memory manager.

### Q7. What is the difference between mutable and immutable types?

**Answer:** Mutable objects can be modified in place (list, dict, set). Immutable objects cannot be changed after creation (int, float, str, tuple, frozenset); any 'change' creates a new object.

### Q8. What does the 'pass' statement do?

**Answer:** `pass` is a null operation. It is a placeholder used where a statement is syntactically required but no code needs to run, e.g. in empty functions or classes.

### Q9. What is the difference between break, continue and pass?

**Answer:** break exits the loop entirely. continue skips the rest of the current iteration and moves to the next. pass does nothing and simply lets execution proceed.

### Q10. What are Python's namespaces and scopes (LEGB rule)?

**Answer:** A namespace maps names to objects. Python resolves names in this order: Local, Enclosing, Global, Built-in (LEGB).

```python
x = 'global'
def outer():
    x = 'enclosing'
    def inner():
        print(x)   # enclosing
    inner()
outer()
```


---

## Section 2: Data Structures

### Q11. How do you reverse a list in Python?

**Answer:** Use slicing [::-1] (creates a new list), list.reverse() (in place), or reversed() (returns an iterator).

```python
nums = [1, 2, 3]
print(nums[::-1])         # [3, 2, 1]
nums.reverse()            # in place
print(list(reversed(nums)))
```

### Q12. What is a list comprehension? Give an example.

**Answer:** A concise way to build a list from an iterable, optionally with a condition.

```python
squares = [x**2 for x in range(10) if x % 2 == 0]
print(squares)   # [0, 4, 16, 36, 64]
```

### Q13. What is the difference between append(), extend() and insert()?

**Answer:** append(x) adds one element at the end. extend(iterable) adds every element of the iterable at the end. insert(i, x) adds x at index i.

```python
l = [1, 2]
l.append([3, 4])   # [1, 2, [3, 4]]
l = [1, 2]
l.extend([3, 4])   # [1, 2, 3, 4]
```

### Q14. How do dictionaries work internally?

**Answer:** Dictionaries are hash tables. Keys are hashed to find the storage slot, giving average O(1) lookup, insertion and deletion. Keys must be hashable (immutable). Since Python 3.7, dicts preserve insertion order.

### Q15. How do you merge two dictionaries?

**Answer:** Use the | operator (3.9+), the unpacking syntax {**a, **b}, or a.update(b).

```python
a = {'x': 1}
b = {'y': 2}
print(a | b)        # {'x': 1, 'y': 2}
print({**a, **b})   # same result
```

### Q16. What is the difference between a set and a frozenset?

**Answer:** A set is mutable and unordered, containing unique elements. A frozenset is immutable and hashable, so it can be used as a dict key or an element of another set.

### Q17. How do you remove duplicates from a list while preserving order?

**Answer:** Use dict.fromkeys(), which keeps insertion order.

```python
items = [3, 1, 3, 2, 1]
print(list(dict.fromkeys(items)))   # [3, 1, 2]
```

### Q18. What is the difference between shallow copy and deep copy?

**Answer:** A shallow copy creates a new container but references the same nested objects. A deep copy recursively copies everything, so nested objects are independent.

```python
import copy
a = [[1, 2], [3]]
b = copy.copy(a)
c = copy.deepcopy(a)
a[0].append(99)
print(b)  # [[1, 2, 99], [3]]
print(c)  # [[1, 2], [3]]
```

### Q19. What is slicing? Explain a[start:stop:step].

**Answer:** Slicing extracts a portion of a sequence. start is inclusive, stop is exclusive, and step is the stride. Negative indices count from the end.

```python
s = 'abcdefg'
print(s[1:5])    # bcde
print(s[::2])    # aceg
print(s[-3:])    # efg
```

### Q20. What is a defaultdict and when is it useful?

**Answer:** defaultdict (from collections) provides a default value for missing keys via a factory function, which avoids KeyError and removes the need for manual key checks.

```python
from collections import defaultdict
d = defaultdict(list)
d['a'].append(1)
print(d)   # defaultdict(<class 'list'>, {'a': [1]})
```


---

## Section 3: Functions and OOP

### Q21. What are *args and **kwargs?

**Answer:** *args collects extra positional arguments into a tuple. **kwargs collects extra keyword arguments into a dict.

```python
def f(*args, **kwargs):
    print(args, kwargs)
f(1, 2, a=3)   # (1, 2) {'a': 3}
```

### Q22. What is a lambda function?

**Answer:** A small anonymous function defined with the lambda keyword. It can take any number of arguments but contains only one expression.

```python
add = lambda x, y: x + y
print(add(2, 3))   # 5
```

### Q23. What is the mutable default argument pitfall?

**Answer:** Default argument values are evaluated once, when the function is defined. A mutable default (like a list) is therefore shared across calls. Use None and create the object inside the function.

```python
def bad(x, lst=[]):
    lst.append(x); return lst
print(bad(1), bad(2))   # [1, 2] [1, 2]

def good(x, lst=None):
    lst = lst or []
    lst.append(x); return lst
```

### Q24. What are decorators?

**Answer:** A decorator is a function that takes another function and returns a modified version, adding behaviour without changing the original code.

```python
import time
def timer(fn):
    def wrapper(*a, **k):
        t = time.time()
        r = fn(*a, **k)
        print(time.time() - t)
        return r
    return wrapper

@timer
def work(): sum(range(10**6))
```

### Q25. What is a closure?

**Answer:** A closure is an inner function that remembers variables from its enclosing scope even after the outer function has finished executing.

```python
def multiplier(n):
    def inner(x): return x * n
    return inner
triple = multiplier(3)
print(triple(5))   # 15
```

### Q26. What are the four pillars of OOP in Python?

**Answer:** Encapsulation (bundling data and methods, with _ / __ naming for privacy), Inheritance (a class reuses another's behaviour), Polymorphism (same interface, different behaviour), and Abstraction (hiding implementation details, e.g. with the abc module).

### Q27. What is the difference between @staticmethod, @classmethod and an instance method?

**Answer:** An instance method receives self and works on one object. A classmethod receives cls and works on the class (often used as alternative constructors). A staticmethod receives neither and behaves like a plain function placed inside the class namespace.

### Q28. What is __init__ and how does it differ from __new__?

**Answer:** __new__ creates and returns a new instance (it is the true constructor). __init__ then initialises that instance's attributes. __new__ is rarely overridden except for immutable types and singletons.

### Q29. What is method resolution order (MRO)?

**Answer:** MRO is the order Python searches classes for a method, using the C3 linearisation algorithm. You can inspect it with ClassName.__mro__ or ClassName.mro().

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
print([c.__name__ for c in D.__mro__])
# ['D', 'B', 'C', 'A', 'object']
```

### Q30. What are dunder (magic) methods? Name a few.

**Answer:** Special methods surrounded by double underscores that customise object behaviour. Examples: __init__, __str__, __repr__, __len__, __eq__, __add__, __getitem__, __enter__ / __exit__, __call__.


---

## Section 4: Advanced Python

### Q31. What is a generator and how does it differ from a normal function?

**Answer:** A generator uses yield to produce values lazily, one at a time, pausing and resuming its state. It saves memory because values are not stored all at once.

```python
def count(n):
    for i in range(n):
        yield i
print(list(count(3)))   # [0, 1, 2]
```

### Q32. What is the difference between an iterator and an iterable?

**Answer:** An iterable implements __iter__ and can return an iterator (lists, strings, dicts). An iterator implements both __iter__ and __next__ and raises StopIteration when exhausted.

### Q33. What is the GIL?

**Answer:** The Global Interpreter Lock in CPython allows only one thread to execute Python bytecode at a time. It limits CPU-bound multithreading, so use multiprocessing for CPU-bound work and threading or asyncio for I/O-bound work.

### Q34. What is the difference between multithreading and multiprocessing?

**Answer:** Threads share memory within one process and are limited by the GIL for CPU-bound work. Processes have separate memory and interpreters, so they run truly in parallel but with more overhead and need IPC to share data.

### Q35. What is a context manager and the 'with' statement?

**Answer:** A context manager defines setup and teardown via __enter__ and __exit__ (or @contextmanager), ensuring resources such as files and locks are released even on errors.

```python
with open('f.txt', 'w') as f:
    f.write('hello')
# file is closed automatically
```

### Q36. How does exception handling work in Python?

**Answer:** Code in try is run; except catches specific errors; else runs if no exception occurred; finally always runs. Use raise to throw exceptions.

```python
try:
    x = 1 / 0
except ZeroDivisionError as e:
    print('error', e)
else:
    print('ok')
finally:
    print('done')
```

### Q37. What is async/await in Python?

**Answer:** asyncio provides single-threaded concurrency. async def defines a coroutine and await suspends it until an awaitable completes, letting the event loop run other tasks. It is ideal for I/O-bound work such as network calls.

```python
import asyncio
async def main():
    await asyncio.sleep(1)
    return 'done'
print(asyncio.run(main()))
```

### Q38. What is the difference between __str__ and __repr__?

**Answer:** __str__ returns a readable string for end users (used by print and str()). __repr__ returns an unambiguous string for developers, ideally one that could recreate the object. If __str__ is missing, Python falls back to __repr__.

### Q39. What are type hints, and are they enforced at runtime?

**Answer:** Type hints (PEP 484) annotate expected types, e.g. def f(x: int) -> str. They are not enforced by Python at runtime; tools like mypy and IDEs use them for static checking.

### Q40. What is a dataclass?

**Answer:** The @dataclass decorator (Python 3.7+) auto-generates __init__, __repr__ and __eq__ for classes that mainly store data.

```python
from dataclasses import dataclass
@dataclass
class Point:
    x: int
    y: int
print(Point(1, 2))   # Point(x=1, y=2)
```


---

## Section 5: Practical and Output-Based Questions

### Q41. What is the output?

**Answer:** Output: [1, 2, 3, 4]. Both names refer to the same list object, so changing one changes the other.

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)
```

### Q42. What is the output?

**Answer:** Output: 0.30000000000000004 and False. Floating-point numbers cannot represent 0.1 and 0.2 exactly. Use math.isclose() or the decimal module for comparison.

```python
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
```

### Q43. Write a function to check whether a string is a palindrome.

**Answer:** Normalise the string and compare it with its reverse.

```python
def is_palindrome(s):
    s = ''.join(c.lower() for c in s if c.isalnum())
    return s == s[::-1]

print(is_palindrome('A man, a plan, a canal: Panama'))  # True
```

### Q44. Write a function to return the nth Fibonacci number efficiently.

**Answer:** Use iteration (O(n) time, O(1) space) or memoisation with lru_cache.

```python
def fib(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

print(fib(10))   # 55
```

### Q45. Write code to count word frequency in a string.

**Answer:** Use collections.Counter.

```python
from collections import Counter
text = 'the cat and the hat'
print(Counter(text.split()))
# Counter({'the': 2, 'cat': 1, 'and': 1, 'hat': 1})
```

### Q46. How do you find the second largest number in a list?

**Answer:** Convert to a set to remove duplicates, sort, and take the second last element, or use heapq.nlargest.

```python
nums = [4, 1, 9, 9, 7]
print(sorted(set(nums))[-2])   # 7
```

### Q47. What is the output?

**Answer:** Output: [2, 2, 2]. Closures capture the variable i, not its value at creation time, and by the time the lambdas are called, i is 2. Fix with a default argument: lambda i=i: i.

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])   # [2, 2, 2]
```

### Q48. Write a function to check if two strings are anagrams.

**Answer:** Two strings are anagrams if their sorted characters (or character counts) match.

```python
from collections import Counter
def is_anagram(a, b):
    return Counter(a.lower()) == Counter(b.lower())
print(is_anagram('listen', 'silent'))   # True
```

### Q49. How do you read a CSV file and process it using Python?

**Answer:** Use the csv module for simple needs or pandas for analysis.

```python
import csv
with open('data.csv', newline='') as f:
    for row in csv.DictReader(f):
        print(row['name'], row['age'])

# pandas
import pandas as pd
df = pd.read_csv('data.csv')
```

### Q50. What is the difference between a module, a package and a library?

**Answer:** A module is a single .py file. A package is a directory of modules containing an __init__.py (optional in modern namespace packages). A library is a collection of packages and modules that provides related functionality, e.g. NumPy or requests.
