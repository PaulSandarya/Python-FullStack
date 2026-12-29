# Recursion in Python: The Complete Guide

From first principles to backtracking, memoization and interview practice

## 1. What is recursion?

Recursion is a technique in which a function solves a problem by calling itself on a smaller version of the same problem. Each call does a little work and hands the rest to another call, until the problem is so small that the answer is obvious.

Imagine you are standing in a long queue and want to know your position. You cannot see the front, so you ask the person ahead, "What is your position?" They ask the person ahead of them, and so on. The person at the front answers "1" without asking anyone. The answer then travels back, and each person adds 1. That is recursion: a question passed down, a simple stopping point, and answers combined on the way back.

```python
def position(people_ahead):
    if people_ahead == 0:      # front of the queue
        return 1
    return 1 + position(people_ahead - 1)

print(position(4))   # 5
```

### Where recursion fits naturally

- Data that contains smaller copies of itself, such as folders inside folders, nested lists, JSON and trees.
- Problems that split into independent halves, such as merge sort and binary search.
- Problems where you try a choice, explore it, then undo it, such as puzzles, permutations and mazes.

## 2. The two essential parts

Every correct recursive function has two parts.

1. **Base case:** an input simple enough to answer directly, with no further calls.
2. **Recursive case:** the function calls itself on a smaller input and uses that result.

```python
def countdown(n):
    if n <= 0:               # base case
        print("Lift off!")
        return
    print(n)
    countdown(n - 1)         # recursive case

countdown(3)
```

Output:

```text
3
2
1
Lift off!
```

### Three questions to check any recursion

- Is there a base case that can actually be reached?
- Does every recursive call move closer to that base case?
- If the smaller call returns the right answer, does my code build the right answer from it?

The third question is often called the **leap of faith**. You do not need to trace every level in your head. Assume the function already works for smaller inputs and concentrate on one step.

### What happens without a base case

```python
def forever(n):
    return forever(n - 1)

forever(5)   # RecursionError: maximum recursion depth exceeded
```

Notice that `if n == 0` can also be a weak base case: calling such a function with a negative number or with 2.5 skips past zero. Prefer `n <= 0`, or reject bad input with an exception.

## 3. How Python runs recursion: the call stack

Each function call gets its own **stack frame** holding its parameters, local variables and the line to return to. Frames are stacked on top of one another. The newest call runs first and finishes first (last in, first out).

Take the factorial function, where n! = n × (n − 1) × ... × 1 and 0! = 1.

```python
def factorial(n):
    if n < 0:
        raise ValueError("n must be non-negative")
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))   # 120
```

The **winding** phase pushes frames until the base case:

```text
factorial(5)
  5 * factorial(4)
    4 * factorial(3)
      3 * factorial(2)
        2 * factorial(1)
          returns 1
```

The **unwinding** phase pops them and finishes each multiplication:

```text
        2 * 1  = 2
      3 * 2    = 6
    4 * 6      = 24
  5 * 24       = 120
```

### Before and after the recursive call

Code placed before the call runs on the way down. Code placed after it runs on the way back up, in reverse order.

```python
def both_ways(n):
    if n == 0:
        return
    print("down", n)
    both_ways(n - 1)
    print("up", n)

both_ways(3)
```

```text
down 3
down 2
down 1
up 1
up 2
up 3
```

### Tracing with indentation

A `depth` parameter is the simplest way to see what your recursion is doing.

```python
def traced_factorial(n, depth=0):
    pad = "  " * depth
    print(f"{pad}call factorial({n})")
    result = 1 if n <= 1 else n * traced_factorial(n - 1, depth + 1)
    print(f"{pad}return {result}")
    return result

traced_factorial(3)
```

## 4. Basic examples

### 4.1 Sum of numbers from 1 to n

```python
def total(n):
    if n <= 0:
        return 0
    return n + total(n - 1)

print(total(10))   # 55
```

### 4.2 Power, slow and fast

The simple version makes n calls:

```python
def power(x, n):
    if n == 0:
        return 1
    return x * power(x, n - 1)
```

The fast version halves the exponent each time, so it needs only about log2(n) calls. Both assume n is a non-negative integer.

```python
def fast_power(x, n):
    if n == 0:
        return 1
    half = fast_power(x, n // 2)
    if n % 2 == 0:
        return half * half
    return x * half * half

print(fast_power(2, 10))   # 1024
```

Storing `half` matters. Writing `fast_power(x, n//2) * fast_power(x, n//2)` would repeat the work and lose the speed-up.

### 4.3 Reverse a string

```python
def reverse(s):
    if len(s) <= 1:
        return s
    return reverse(s[1:]) + s[0]

print(reverse("python"))   # nohtyp
```

### 4.4 Palindrome check

```python
def is_palindrome(s):
    s = "".join(c.lower() for c in s if c.isalnum())

    def check(i, j):
        if i >= j:
            return True
        if s[i] != s[j]:
            return False
        return check(i + 1, j - 1)

    return check(0, len(s) - 1)

print(is_palindrome("A man, a plan, a canal: Panama"))   # True
```

The inner helper passes indexes instead of slicing, which avoids making a new string at each level.

### 4.5 Greatest common divisor (Euclid)

```python
def gcd(a, b):
    if b == 0:
        return a
    return gcd(b, a % b)

print(gcd(48, 18))   # 6
```

### 4.6 Sum of digits and binary conversion

```python
def digit_sum(n):          # n >= 0
    if n < 10:
        return n
    return n % 10 + digit_sum(n // 10)

def to_binary(n):          # n >= 0
    if n < 2:
        return str(n)
    return to_binary(n // 2) + str(n % 2)

print(digit_sum(9875))     # 29
print(to_binary(13))       # 1101
```

## 5. Types of recursion

### 5.1 Direct recursion

A function calls itself. All the examples so far are direct.

### 5.2 Indirect (mutual) recursion

Two or more functions call each other.

```python
def is_even(n):            # n >= 0
    if n == 0:
        return True
    return is_odd(n - 1)

def is_odd(n):
    if n == 0:
        return False
    return is_even(n - 1)

print(is_even(10))   # True
```

### 5.3 Linear and tree recursion

Linear recursion makes at most one recursive call per step, so the calls form a chain. Tree recursion makes two or more, so the calls branch.

```python
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print([fib(i) for i in range(10)])
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

The call tree for `fib(4)`:

```text
              fib(4)
            /        \
        fib(3)       fib(2)
        /    \       /    \
    fib(2)  fib(1) fib(1) fib(0)
    /    \
fib(1)  fib(0)
```

### 5.4 Tail recursion

A call is in tail position when nothing remains to be done after it returns. An extra **accumulator** argument carries the running result.

```python
def factorial_tail(n, acc=1):
    if n <= 1:
        return acc
    return factorial_tail(n - 1, acc * n)
```

Some languages reuse the stack frame for tail calls. CPython does not perform this optimisation, so a deep tail-recursive function still raises `RecursionError`.

### 5.5 Head recursion

The recursive call comes first and the work happens afterwards.

```python
def print_up_to(n):
    if n == 0:
        return
    print_up_to(n - 1)
    print(n)          # prints 1, 2, ..., n
```

## 6. Recursion on lists and nested data

### 6.1 Sum and maximum of a list

```python
def list_sum(items, i=0):
    if i == len(items):
        return 0
    return items[i] + list_sum(items, i + 1)

def list_max(items, i=0):
    if not items:
        raise ValueError("empty list")
    if i == len(items) - 1:
        return items[i]
    return max(items[i], list_max(items, i + 1))

print(list_sum([4, 9, 2]))   # 15
print(list_max([4, 9, 2]))   # 9
```

### 6.2 Flatten a nested list

This is where recursion starts to beat plain loops, because you do not know how deep the nesting goes.

```python
def flatten(data):
    result = []
    for item in data:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result

print(flatten([1, [2, [3, 4], 5], [], 6]))
# [1, 2, 3, 4, 5, 6]
```

The same idea as a generator uses `yield from`:

```python
def iter_flatten(data):
    for item in data:
        if isinstance(item, list):
            yield from iter_flatten(item)
        else:
            yield item
```

### 6.3 Search nested dictionaries (JSON)

```python
def find_key(data, key):
    """Yield every value stored under key, at any depth."""
    if isinstance(data, dict):
        for k, v in data.items():
            if k == key:
                yield v
            yield from find_key(v, key)
    elif isinstance(data, list):
        for item in data:
            yield from find_key(item, key)

order = {"id": 1, "items": [{"id": 2}, {"meta": {"id": 3}}]}
print(list(find_key(order, "id")))   # [1, 2, 3]
```

### 6.4 Walk a folder tree

```python
from pathlib import Path

def show_tree(path, depth=0):
    path = Path(path)
    print("  " * depth + path.name)
    if path.is_dir() and not path.is_symlink():
        for child in sorted(path.iterdir()):
            show_tree(child, depth + 1)
```

Skipping symbolic links prevents endless loops. For production code, `os.walk` (or `Path.walk` from Python 3.12) is usually the better choice.

## 7. Divide and conquer

Divide and conquer splits a problem into smaller parts, solves each recursively, then combines the results.

### 7.1 Binary search

The list must already be sorted. Each call discards half of the remaining range, giving O(log n) time.

```python
def binary_search(a, target, low=0, high=None):
    if high is None:
        high = len(a) - 1
    if low > high:
        return -1
    mid = (low + high) // 2
    if a[mid] == target:
        return mid
    if a[mid] < target:
        return binary_search(a, target, mid + 1, high)
    return binary_search(a, target, low, mid - 1)

print(binary_search([2, 5, 8, 12, 16, 23], 16))   # 4
```

### 7.2 Merge sort

Split the list in two, sort each half, then merge. It takes O(n log n) time and O(n) extra space.

```python
def merge_sort(a):
    if len(a) <= 1:
        return a
    mid = len(a) // 2
    left = merge_sort(a[:mid])
    right = merge_sort(a[mid:])
    return merge(left, right)

def merge(left, right):
    out, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            out.append(left[i])
            i += 1
        else:
            out.append(right[j])
            j += 1
    return out + left[i:] + right[j:]

print(merge_sort([38, 27, 43, 3, 9, 82, 10]))
# [3, 9, 10, 27, 38, 43, 82]
```

### 7.3 Quick sort

Pick a pivot, partition around it and sort the partitions. The average time is O(n log n). The worst case is O(n²), which a random pivot makes unlikely. This version favours readability over memory use.

```python
import random

def quick_sort(a):
    if len(a) <= 1:
        return a
    pivot = random.choice(a)
    less    = [x for x in a if x < pivot]
    equal   = [x for x in a if x == pivot]
    greater = [x for x in a if x > pivot]
    return quick_sort(less) + equal + quick_sort(greater)
```

### 7.4 Tower of Hanoi

Move n disks from the source peg to the target peg, one at a time, never placing a larger disk on a smaller one. The recursive insight: move n − 1 disks out of the way, move the biggest disk, then move the n − 1 disks back on top of it.

```python
def hanoi(n, source, target, spare):
    if n == 0:
        return
    hanoi(n - 1, source, spare, target)
    print(f"Move disk {n}: {source} -> {target}")
    hanoi(n - 1, spare, target, source)

hanoi(3, "A", "C", "B")
```

It always takes 2ⁿ − 1 moves: 7 for three disks, 1,023 for ten.

## 8. Trees

A tree is recursive by definition: each child is the root of a smaller tree. The base case is usually an empty node.

```python
class Node:
    def __init__(self, value, left=None, right=None):
        self.value = value
        self.left = left
        self.right = right

root = Node(4, Node(2, Node(1), Node(3)), Node(6, Node(5), Node(7)))

def size(node):
    if node is None:
        return 0
    return 1 + size(node.left) + size(node.right)

def height(node):
    if node is None:
        return 0
    return 1 + max(height(node.left), height(node.right))

def inorder(node):
    if node:
        yield from inorder(node.left)
        yield node.value
        yield from inorder(node.right)

print(size(root), height(root))   # 7 3
print(list(inorder(root)))        # [1, 2, 3, 4, 5, 6, 7]
```

| Traversal | Order | Typical use |
| --- | --- | --- |
| Preorder | node, left, right | Copying or saving a tree |
| Inorder | left, node, right | Sorted output from a binary search tree |
| Postorder | left, right, node | Deleting a tree, computing folder sizes |

## 9. Backtracking

Backtracking builds a solution one choice at a time. If a choice leads nowhere, you undo it and try the next. The pattern is **choose, explore, un-choose**.

### 9.1 All subsets

```python
def subsets(items):
    result, path = [], []

    def walk(i):
        if i == len(items):
            result.append(path[:])   # store a copy
            return
        path.append(items[i])        # choose
        walk(i + 1)                  # explore
        path.pop()                   # un-choose
        walk(i + 1)                  # explore without it

    walk(0)
    return result

print(subsets([1, 2, 3]))
# [[1, 2, 3], [1, 2], [1, 3], [1], [2, 3], [2], [3], []]
```

### 9.2 Permutations

```python
def permutations(s):
    if len(s) <= 1:
        return [s]
    out = []
    for i, ch in enumerate(s):
        for rest in permutations(s[:i] + s[i+1:]):
            out.append(ch + rest)
    return out

print(permutations("abc"))
# ['abc', 'acb', 'bac', 'bca', 'cab', 'cba']
```

In real code, use `itertools.permutations`.

### 9.3 N-Queens

Place n queens on an n × n board so that none attacks another. Place one queen per row and track which columns and diagonals are taken.

```python
def solve_queens(n):
    solutions, queens = [], []
    cols, diag1, diag2 = set(), set(), set()

    def place(row):
        if row == n:
            solutions.append(queens[:])
            return
        for col in range(n):
            if col in cols or row - col in diag1 or row + col in diag2:
                continue
            queens.append(col)
            cols.add(col); diag1.add(row - col); diag2.add(row + col)
            place(row + 1)
            queens.pop()
            cols.remove(col); diag1.remove(row - col); diag2.remove(row + col)

    place(0)
    return solutions

print(len(solve_queens(4)))   # 2
print(len(solve_queens(8)))   # 92
```

### 9.4 Maze solver

`0` is open and `1` is a wall. The function returns a path from the top-left to the bottom-right, not necessarily the shortest one.

```python
def solve_maze(maze, r=0, c=0, seen=None):
    if seen is None:
        seen = set()
    rows, cols = len(maze), len(maze[0])
    if not (0 <= r < rows and 0 <= c < cols):
        return None
    if maze[r][c] == 1 or (r, c) in seen:
        return None
    if (r, c) == (rows - 1, cols - 1):
        return [(r, c)]
    seen.add((r, c))
    for dr, dc in ((1, 0), (0, 1), (-1, 0), (0, -1)):
        path = solve_maze(maze, r + dr, c + dc, seen)
        if path:
            return [(r, c)] + path
    return None

maze = [[0, 0, 1],
        [1, 0, 0],
        [1, 1, 0]]
print(solve_maze(maze))
# [(0, 0), (0, 1), (1, 1), (1, 2), (2, 2)]
```

## 10. Memoization and dynamic programming

The simple `fib` function recomputes the same values again and again, so its running time grows exponentially. **Memoization** stores each result the first time and reuses it.

### 10.1 By hand

```python
def fib_memo(n, cache=None):
    if cache is None:
        cache = {}
    if n < 2:
        return n
    if n not in cache:
        cache[n] = fib_memo(n - 1, cache) + fib_memo(n - 2, cache)
    return cache[n]
```

### 10.2 With functools

```python
from functools import lru_cache

@lru_cache(maxsize=None)     # or @cache on Python 3.9+
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(90))   # 2880067194370816120
```

Arguments must be hashable, so pass tuples rather than lists.

### 10.3 Climbing stairs and coin change

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def ways(n):                 # climb 1 or 2 steps at a time
    if n <= 1:
        return 1
    return ways(n - 1) + ways(n - 2)

def min_coins(coins, amount):
    @lru_cache(maxsize=None)
    def best(rem):
        if rem == 0:
            return 0
        options = [best(rem - c) for c in coins if c <= rem]
        return 1 + min(options, default=float("inf"))

    answer = best(amount)
    return -1 if answer == float("inf") else answer

print(ways(5))                    # 8
print(min_coins([1, 3, 4], 6))    # 2
```

## 11. Recursion limits, complexity and iteration

### 11.1 The recursion limit

CPython limits recursion depth, by default to 1000, to protect against crashing the interpreter.

```python
import sys
print(sys.getrecursionlimit())   # usually 1000
sys.setrecursionlimit(5000)      # use with care
```

Raising the limit too far can crash Python outright. If depth grows with the size of the input, rewrite the function with a loop or your own stack.

### 11.2 Replacing recursion with a stack

```python
def flatten_iterative(data):
    result, stack = [], [iter(data)]
    while stack:
        for item in stack[-1]:
            if isinstance(item, list):
                stack.append(iter(item))
                break
            result.append(item)
        else:
            stack.pop()
    return result
```

### 11.3 Analysing complexity

Time is roughly the number of calls multiplied by the work per call. Stack space grows with the maximum depth, not the total number of calls.

| Algorithm | Time | Extra space |
| --- | --- | --- |
| Factorial | O(n) | O(n) |
| Binary search (recursive) | O(log n) | O(log n) |
| Naive Fibonacci | O(2ⁿ) upper bound | O(n) |
| Memoized Fibonacci | O(n) | O(n) |
| Merge sort | O(n log n) | O(n) |
| Tower of Hanoi | O(2ⁿ) | O(n) |
| Permutations | O(n × n!) or more | O(n × n!) for the output |

The figures for numbers treat each arithmetic operation as constant time.

### 11.4 Recursion or iteration?

| Choose recursion when | Choose a loop when |
| --- | --- |
| The data is nested or tree-shaped | You are stepping through a flat sequence |
| The problem needs backtracking | Depth could reach thousands |
| Clarity matters and depth stays small | Speed and memory are tight |

## 12. Common mistakes

**Forgetting to return the recursive result.**

```python
def bad(n):
    if n == 0:
        return 0
    bad(n - 1)          # result thrown away, returns None

def good(n):
    if n == 0:
        return 0
    return good(n - 1)
```

**Using a mutable default argument.** The same list is shared between calls.

```python
def collect_bad(n, out=[]):      # avoid
    ...

def collect(n, out=None):
    if out is None:
        out = []
    if n > 0:
        collect(n - 1, out)
        out.append(n)
    return out
```

**Not shrinking the problem.** Calling `f(n)` from inside `f(n)` never ends.

**Saving a reference instead of a copy.** In backtracking, append `path[:]`, not `path`.

**Slicing large inputs.** `s[1:]` copies the string every time. Pass an index instead.

## 13. Practice problems

Try each one before reading the solutions.

1. Count how many times a character appears in a string.
2. Check whether a list is sorted in ascending order.
3. Find the depth of a nested list, where `[1, [2, [3]]]` has depth 3.
4. Generate all valid strings of n pairs of parentheses.
5. Count the paths from the top-left to the bottom-right of an m × n grid, moving only right or down.

### Solutions

```python
# 1
def count_char(s, ch, i=0):
    if i == len(s):
        return 0
    return (s[i] == ch) + count_char(s, ch, i + 1)

# 2
def is_sorted(a, i=0):
    if i >= len(a) - 1:
        return True
    return a[i] <= a[i + 1] and is_sorted(a, i + 1)

# 3
def depth(x):
    if not isinstance(x, list):
        return 0
    return 1 + max((depth(i) for i in x), default=0)

# 4
def parentheses(n, s="", opened=0, closed=0):
    if len(s) == 2 * n:
        return [s]
    out = []
    if opened < n:
        out += parentheses(n, s + "(", opened + 1, closed)
    if closed < opened:
        out += parentheses(n, s + ")", opened, closed + 1)
    return out

# 5
from functools import lru_cache

@lru_cache(maxsize=None)
def grid_paths(m, n):
    if m == 1 or n == 1:
        return 1
    return grid_paths(m - 1, n) + grid_paths(m, n - 1)
```

## 14. Quick reference

A template to start from:

```python
def solve(problem):
    if is_trivial(problem):          # 1. base case
        return direct_answer(problem)
    smaller = reduce(problem)        # 2. shrink
    partial = solve(smaller)         # 3. trust the recursion
    return combine(problem, partial) # 4. build the answer
```

- Write the base case first.
- Make sure every call moves toward it.
- Return the result of the recursive call when you need it.
- Memoize when the same inputs repeat.
- Switch to a loop or an explicit stack when depth can grow large.
