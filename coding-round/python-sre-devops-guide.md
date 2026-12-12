# Python for SRE, Platform and DevOps Engineers: From Core Python to Production Tooling

A two-part guide for product-based company coding rounds and day-to-day engineering.

- **Part A: Core Python, basic to advanced.** The language itself: types, functions, OOP, iterators, decorators, typing, concurrency, internals.
- **Part B: Python for your role.** Planning and writing production tools for SRE, Platform and DevOps work: CLIs, retries, logging, cloud and Kubernetes APIs, testing, packaging, and interview exercises.

Every code block is followed by a table that explains each statement, construct or design choice, so the *why* sticks along with the *what*.

> **Assumptions:** Python 3.10 or newer (3.11 or 3.12 recommended). Examples that use only the standard library were executed and checked. Examples that need `boto3`, `requests`, `kubernetes` and similar packages were syntax-checked but not run against live systems.

---

## Table of Contents

**Part A: Core Python**

- [A1. The mental model: how Python really works](#a1-the-mental-model-how-python-really-works)
- [A2. Basics: values, operators, strings, control flow](#a2-basics-values-operators-strings-control-flow)
- [A3. Data structures and the `collections` module](#a3-data-structures-and-the-collections-module)
- [A4. Functions](#a4-functions)
- [A5. Modules, packages and environments](#a5-modules-packages-and-environments)
- [A6. Files, paths and data formats](#a6-files-paths-and-data-formats)
- [A7. Exceptions](#a7-exceptions)
- [A8. Object-oriented Python](#a8-object-oriented-python)
- [A9. Iterators, generators, decorators and context managers](#a9-iterators-generators-decorators-and-context-managers)
- [A10. Type hints](#a10-type-hints)
- [A11. Concurrency: threads, processes, asyncio](#a11-concurrency-threads-processes-asyncio)
- [A12. Advanced internals and classic gotchas](#a12-advanced-internals-and-classic-gotchas)

**Part B: Python for SRE, Platform and DevOps**

- [B1. Plan before you write](#b1-plan-before-you-write)
- [B2. Build a real CLI tool: `logstat`](#b2-build-a-real-cli-tool-logstat)
- [B3. Production behaviour: config, logging, retries, shutdown](#b3-production-behaviour-config-logging-retries-shutdown)
- [B4. Talking to systems: subprocess, HTTP, AWS, Kubernetes, metrics](#b4-talking-to-systems-subprocess-http-aws-kubernetes-metrics)
- [B5. Testing and code quality](#b5-testing-and-code-quality)
- [B6. Packaging and delivery](#b6-packaging-and-delivery)
- [B7. Interview preparation](#b7-interview-preparation)
- [B8. Cheatsheet and study plan](#b8-cheatsheet-and-study-plan)

---

# Part A: Core Python

## A1. The mental model: how Python really works

Knowing the machine behind the syntax is what lets you answer the "why" questions.

| Concept | Technical explanation |
|---|---|
| **Interpreter** | The usual implementation is **CPython**. It compiles source to **bytecode** (cached in `__pycache__/*.pyc`) and runs it on a stack-based virtual machine. |
| **Everything is an object** | Integers, functions, classes and modules are objects with an identity, a type and a value. |
| **Names, not boxes** | `x = [1, 2]` creates a list object and **binds the name** `x` to it. Assignment never copies. `y = x` binds a second name to the *same* object. |
| **Dynamic typing** | A name has no type. The **object** has one. The same name can be rebound to a different type. |
| **Strong typing** | Python does not silently convert unrelated types: `"1" + 1` raises `TypeError`. |
| **Mutable vs immutable** | Immutable: `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`. Mutable: `list`, `dict`, `set`, most user classes. Mutating through one name is visible through every other name. |
| **Identity vs equality** | `a is b` compares object identity. `a == b` compares values (`__eq__`). Use `is` only for `None`, `True`, `False` and sentinels. |
| **Argument passing** | "Pass by object reference": the function receives a reference to the same object. Mutating it affects the caller. Rebinding the parameter does not. |
| **Memory management** | **Reference counting** frees an object when its count reaches zero, plus a **cyclic garbage collector** for reference cycles. |
| **GIL** | The Global Interpreter Lock allows only **one thread to run Python bytecode at a time** in CPython. Threads still help with I/O waits. CPU-bound work needs processes (see A11). |
| **Scope (LEGB)** | Name lookup order: **L**ocal, **E**nclosing function, **G**lobal (module), **B**uilt-in. |
| **Import system** | `import x` finds the module through `sys.path`, executes its top-level code **once**, and caches it in `sys.modules`. |
| **`__name__`** | `"__main__"` when the file is run directly, otherwise the module name. This is why `if __name__ == "__main__":` exists. |

```python
a = [1, 2, 3]
b = a                  # same object, second name
b.append(4)
print(a)               # [1, 2, 3, 4]  (mutation is visible through both names)
print(a is b)          # True

c = a.copy()           # new list, same elements (shallow copy)
print(c == a, c is a)  # True False


def add_item(items, value):
    items.append(value)     # mutates the caller's list
    items = ["rebound"]     # rebinding the local name does NOT affect the caller
    return items


data = [1]
add_item(data, 2)
print(data)            # [1, 2]
```

| Line | What it shows |
|---|---|
| `b = a` | Binding, not copying. Both names reference one list. |
| `a is b` | `True` because there is one object. |
| `a.copy()` | A *shallow* copy: a new outer list, but nested objects are still shared. Use `copy.deepcopy` for nested structures. |
| `items.append(...)` in the function | Mutates the shared object, so the caller sees the change. |
| `items = [...]` | Rebinds only the local name. The caller's variable is untouched. |

### The data model (dunder methods)

Python syntax maps to special methods. Knowing this is what "Pythonic" means.

| Syntax | Calls |
|---|---|
| `len(x)` | `x.__len__()` |
| `x[i]` | `x.__getitem__(i)` |
| `for a in x` | `iter(x)`, then repeated `__next__()` |
| `a == b` | `a.__eq__(b)` |
| `x in y` | `y.__contains__(x)` |
| `with x as v:` | `x.__enter__()` ... `x.__exit__(...)` |
| `f(...)` | `f.__call__(...)` |
| `repr(x)` / `str(x)` | `x.__repr__()` / `x.__str__()` |
| `a + b` | `a.__add__(b)` |
| `hash(x)` | `x.__hash__()` |

---

## A2. Basics: values, operators, strings, control flow

### A2.1 A first complete script

```python
#!/usr/bin/env python3
"""Print the squares of the numbers 1 to 5."""

LIMIT = 5


def square(n):
    return n * n


def main():
    for i in range(1, LIMIT + 1):
        print(f"{i} squared is {square(i)}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

| Part | Technical explanation |
|---|---|
| `#!/usr/bin/env python3` | **Shebang**. On Unix it lets you run `./script.py` and picks `python3` from `PATH`. |
| `"""..."""` at the top | **Module docstring**, available as `module.__doc__` and shown by `help()`. |
| `LIMIT = 5` | A **constant** by convention (UPPER_CASE). Python does not enforce it. |
| `def square(n):` | A function. It takes input as a parameter and returns output, so it can be reused and tested. |
| `range(1, LIMIT + 1)` | A lazy sequence of integers. The end value is **excluded**. |
| `f"{i} squared ..."` | An **f-string**: expressions inside `{}` are evaluated and formatted. |
| `return 0` / `raise SystemExit(main())` | The return value becomes the **process exit code**. `0` means success. |
| `if __name__ == "__main__":` | Runs `main()` only when executed directly, not when imported. |

### A2.2 Variables and naming

| Rule | Detail |
|---|---|
| Naming | `snake_case` for variables, functions, modules. `PascalCase` for classes. `UPPER_CASE` for constants. A leading `_` means "internal". |
| Case sensitive | `Name` and `name` are different. |
| Reserved words | `if`, `class`, `lambda`, `None` and similar cannot be used as names. Avoid shadowing built-ins such as `list`, `id`, `type`, `input`. |
| Multiple assignment | `a, b = 1, 2` and swapping with `a, b = b, a`. |
| Chained assignment | `x = y = 0` binds both names to the same object. Be careful with mutable values. |
| Style | PEP 8: 4-space indentation, maximum line length about 88 to 100, two blank lines between top-level definitions. |

### A2.3 Numbers and operators

```python
print(7 / 2)        # 3.5   true division, always float
print(7 // 2)       # 3     floor division
print(-7 // 2)      # -4    floors toward negative infinity
print(7 % 2)        # 1     modulo
print(divmod(7, 2)) # (3, 1)
print(2 ** 10)      # 1024  power
print(0.1 + 0.2 == 0.3)               # False (binary floating point)
print(abs((0.1 + 0.2) - 0.3) < 1e-9)  # True  (compare with a tolerance)

from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))  # 0.3  (exact decimal arithmetic)
print(10_000_000)                       # 10000000  (underscores for readability)
print(int("42"), float("3.5"), str(7), bool(0))  # 42 3.5 7 False
```

| Item | Technical explanation |
|---|---|
| `/` vs `//` | `/` always returns a `float`. `//` floors, so `-7 // 2` is `-4`, not `-3`. |
| `%` | The result has the sign of the divisor. `divmod(a, b)` returns `(a // b, a % b)`. |
| `int` | **Arbitrary precision**: no overflow, memory is the only limit. |
| `float` | IEEE-754 double. Never compare floats with `==`. Use `math.isclose` or a tolerance. |
| `Decimal` | Exact decimal arithmetic. Use it for money, not for general computation. |
| `10_000_000` | Underscores are ignored. They only aid reading. |
| Conversion | `int()`, `float()`, `str()`, `bool()` convert explicitly. `int("abc")` raises `ValueError`. |

### A2.4 Booleans, truthiness and comparison

```python
falsy = [0, 0.0, "", [], {}, set(), (), None, False]
print([bool(x) for x in falsy])     # all False

name = ""
display = name or "anonymous"       # or returns the first truthy operand
print(display)                      # anonymous
print(None and 5)                   # None   (and returns the first falsy operand)

x = 7
print(1 < x < 10)                   # True   (comparison chaining)
print(x in (1, 7, 9))               # True   (membership)
print(x is None, x is not None)     # False True
```

| Item | Technical explanation |
|---|---|
| Truthiness | Empty containers, zero, `None` and `False` are falsy. Everything else is truthy. Write `if items:` rather than `if len(items) > 0:`. |
| `and` / `or` | **Short-circuit** and return one of their *operands*, not necessarily a bool. `a or b` is a common default idiom. |
| `1 < x < 10` | Chained comparison. It is equivalent to `1 < x and x < 10`, with `x` evaluated once. |
| `in` | Membership test. O(1) average for `set` and `dict`, O(n) for `list`. |
| `is None` | The correct test for `None`. `None` is a singleton. |
| Careful: `0` vs `None` | `if not value:` treats `0` and `None` the same. If `0` is valid, test `value is None`. |

### A2.5 Strings and bytes

```python
s = "  Hello, World  "
print(s.strip().lower())                 # hello, world
print(s.strip().split(", "))             # ['Hello', 'World']
print("-".join(["a", "b", "c"]))         # a-b-c
print("error: disk full".startswith("error"))   # True
print("Hello"[1:4], "Hello"[::-1])       # ell olleH
print("a,b,,c".split(","))               # ['a', 'b', '', 'c']
print("x=1".partition("="))              # ('x', '=', '1')
print(r"C:\new\table")                   # raw string: backslashes kept as typed

name, ratio, count = "api", 0.98765, 1234567
print(f"{name:>8}|{ratio:.2%}|{count:,}|{count:08d}|{255:#x}")
#            api|98.77%|1,234,567|01234567|0xff
print(f"{name=}")                        # name='api'   (debug form)

raw = "naïve".encode("utf-8")            # str -> bytes
print(raw, raw.decode("utf-8"))          # b'na\xc3\xafve' naïve
```

| Item | Technical explanation |
|---|---|
| Immutable | `s.upper()` returns a **new** string. Strings never change in place. |
| `strip`, `lower`, `split`, `join` | The workhorses. `sep.join(items)` is the correct, fast way to build a string from pieces (repeated `+=` in a loop is O(n²) in the worst case). |
| Slicing `s[start:stop:step]` | `stop` is exclusive. Negative indices count from the end. `[::-1]` reverses. |
| `partition("=")` | Splits once into `(before, sep, after)`. It never raises, which makes it handy for `key=value`. |
| Raw string `r"..."` | Backslashes are literal. Useful for regular expressions and Windows paths. |
| Format spec `{value:spec}` | `>8` right-align in 8 columns, `.2%` percentage, `,` thousands separator, `08d` zero-padded, `#x` hex with prefix. |
| `{name=}` | Prints the expression and its value. Good for quick debugging. |
| `str` vs `bytes` | `str` is Unicode text. `bytes` is raw data. `encode` converts text to bytes. `decode` converts back. Network, files and subprocess output start as bytes. Always specify the encoding. |
| Do not build commands with f-strings | For shell, SQL or URLs, use `subprocess` argument lists, query parameters and `urllib.parse`. Interpolation invites injection bugs. |

### A2.6 Control flow

```python
# if / elif / else and the conditional expression
status = 503
label = "server error" if status >= 500 else "ok"

# for with enumerate and zip
hosts = ["web1", "web2", "db1"]
for i, host in enumerate(hosts, start=1):
    print(i, host)
for host, port in zip(hosts, [80, 80, 5432]):
    print(f"{host}:{port}")

# for ... else: the else runs only if the loop did NOT break
for host in hosts:
    if host.startswith("db"):
        print("found database", host)
        break
else:
    print("no database host")

# while with a counter
attempt = 0
while attempt < 3:
    attempt += 1
    if attempt == 2:
        continue          # skip to the next iteration
    print("attempt", attempt)

# walrus operator: assign inside an expression (3.8+)
data = [1, 2, 3, 4]
if (n := len(data)) > 3:
    print(f"{n} items is too many")

# structural pattern matching (3.10+)
def describe(event):
    match event:
        case {"type": "deploy", "env": "prod"}:
            return "production deploy"
        case {"type": "deploy"}:
            return "deploy"
        case [first, *rest]:
            return f"list starting with {first} and {len(rest)} more"
        case str() as text:
            return f"text: {text}"
        case _:
            return "unknown"


print(describe({"type": "deploy", "env": "prod"}))   # production deploy
print(describe([1, 2, 3]))                           # list starting with 1 and 2 more
```

| Construct | Technical explanation |
|---|---|
| `a if cond else b` | The **conditional expression**. Good for short, simple choices. |
| `enumerate(it, start=1)` | Yields `(index, item)` pairs. Use it instead of `range(len(x))`. |
| `zip(a, b)` | Pairs items from several iterables and stops at the shortest. `zip(..., strict=True)` (3.10+) raises if lengths differ. |
| `for ... else` | `else` runs when the loop ends **without** `break`. It is useful for search loops. |
| `continue` / `break` | Skip to the next iteration or leave the loop. |
| `:=` (walrus) | Assigns and evaluates in one expression. It avoids computing a value twice. |
| `match` / `case` | **Structural pattern matching**. It matches on shape, destructures mappings and sequences, and `_` is the wildcard. It is not a plain `switch`. |
| Indentation | Blocks are defined by indentation, never by braces. Use 4 spaces, never tabs mixed with spaces. |

---

## A3. Data structures and the `collections` module

### A3.1 Lists, tuples and unpacking

```python
nums = [5, 3, 8, 1]
nums.append(9)                 # add one at the end
nums.extend([2, 7])            # add many
nums.insert(0, 10)             # O(n)
last = nums.pop()              # remove and return the last item, O(1)
print(sorted(nums))            # new sorted list; the original is unchanged
nums.sort(reverse=True)        # sort in place
print(nums[:3], nums[-2:], nums[::2])

words = ["pear", "fig", "banana"]
print(sorted(words, key=len))                         # ['fig', 'pear', 'banana']
print(sorted(words, key=lambda w: (-len(w), w)))      # longest first, then A to Z

point = (3, 4)                 # tuple: immutable
x, y = point                   # unpacking
first, *middle, last = [1, 2, 3, 4, 5]
print(first, middle, last)     # 1 [2, 3, 4] 5

from collections import namedtuple
Pair = namedtuple("Pair", "host port")
p = Pair("db1", 5432)
print(p.host, p.port, p[0])    # db1 5432 db1
```

| Item | Technical explanation |
|---|---|
| `append` / `extend` | `append(x)` adds one element (even a list as a single element). `extend(it)` adds each element of an iterable. |
| `insert(0, x)`, `pop(0)` | O(n), because every element shifts. Use `collections.deque` for queues. |
| `sorted(x)` vs `x.sort()` | `sorted` returns a new list and accepts any iterable. `.sort()` mutates a list and returns `None`. |
| `key=` | A function that returns the value to sort by. Sorting is **stable** (equal keys keep their original order) and O(n log n). Tuple keys sort by several fields. |
| Slicing | `a[start:stop:step]` creates a **new** list (a shallow copy). `a[:]` copies the list. |
| Tuple | Immutable and hashable if its elements are, so it can be a dict key. Use it for fixed-shape records. |
| Unpacking | `a, b = pair`, and `first, *rest = items` for the "head and tail" pattern. |
| `namedtuple` | A tuple whose fields have names. Lightweight and immutable. Prefer `dataclass` when you need methods or defaults. |

### A3.2 Dictionaries

```python
server = {"host": "web1", "port": 80}
print(server["host"])                    # web1 (KeyError if missing)
print(server.get("tls", False))          # False (no error, default value)
server["tls"] = True                     # add or update
server.setdefault("tags", []).append("prod")    # create-if-missing, then use
print(server.pop("port"))                # 80  (remove and return)

merged = {"a": 1} | {"b": 2}             # dict union (3.9+)
print(merged)                            # {'a': 1, 'b': 2}

for key, value in server.items():        # iterate keys and values together
    print(key, value)

inverse = {v: k for k, v in {"a": 1, "b": 2}.items()}
print(inverse)                           # {1: 'a', 2: 'b'}

from collections import defaultdict
by_env = defaultdict(list)
for host, env in [("web1", "prod"), ("web2", "dev"), ("db1", "prod")]:
    by_env[env].append(host)             # missing keys create an empty list
print(dict(by_env))                      # {'prod': ['web1', 'db1'], 'dev': ['web2']}
```

| Item | Technical explanation |
|---|---|
| Hash table | A `dict` is a hash table: average **O(1)** lookup, insert and delete. Keys must be **hashable** (immutable such as `str`, `int`, `tuple`, not `list`). |
| Ordered | Since Python 3.7 a dict preserves **insertion order**. |
| `d[k]` vs `d.get(k, default)` | The first raises `KeyError`. The second returns the default. |
| `setdefault(k, v)` | Returns the existing value or inserts `v` first. Useful for grouping. |
| `d1 \| d2` | Union, where the right-hand side wins on conflicts. `d.update(other)` mutates instead. |
| `.items()` | Yields `(key, value)`. Do not modify the dict's size while iterating over it. |
| `defaultdict(list)` | A dict that creates a default value for a missing key. It removes the "if key not in d" boilerplate. |
| Comprehension | `{k: v for ...}` builds a dict in one expression. |

### A3.3 Sets

```python
prod = {"web1", "web2", "db1"}
canary = {"web2", "cache1"}

print(prod & canary)        # {'web2'}                         intersection
print(prod | canary)        # all 4 hosts                      union
print(prod - canary)        # {'web1', 'db1'}                  difference
print(prod ^ canary)        # symmetric difference
print("web1" in prod)       # True, O(1) on average
print(prod <= {"web1", "web2", "db1", "x"})   # True         subset

print(list(dict.fromkeys([3, 1, 3, 2, 1])))   # [3, 1, 2]    de-duplicate, keep order
```

| Item | Technical explanation |
|---|---|
| Set | Unordered unique elements, backed by a hash table. Membership is O(1) average. |
| Operators | `&` intersection, `\|` union, `-` difference, `^` symmetric difference. They are fast and expressive for "what is in A but not in B" questions. |
| `set(items)` | Quick de-duplication, but order is lost. |
| `dict.fromkeys(items)` | De-duplicates **and keeps order**. |
| `frozenset` | An immutable, hashable set. It can be a dict key or a set member. |

### A3.4 The `collections`, `heapq` and `bisect` modules

```python
from collections import Counter, deque
from heapq import heappush, heappop, nlargest
from bisect import bisect_left, insort

c = Counter("mississippi")
print(c.most_common(2))              # [('i', 4), ('s', 4)]

q = deque([1, 2, 3], maxlen=3)       # bounded: oldest items fall off
q.append(4)                          # deque([2, 3, 4])
q.appendleft(0)                      # deque([0, 2, 3])   (4 is dropped from the right)
print(q.popleft(), q)                # 0 deque([2, 3], maxlen=3)

heap = []
for priority, job in [(3, "backup"), (1, "deploy"), (2, "scan")]:
    heappush(heap, (priority, job))
print(heappop(heap))                 # (1, 'deploy')   smallest first
print(nlargest(2, [5, 1, 9, 3]))     # [9, 5]

sorted_ids = [10, 20, 30, 40]
print(bisect_left(sorted_ids, 25))   # 2   insertion point by binary search, O(log n)
insort(sorted_ids, 25)               # insert keeping the list sorted
print(sorted_ids)                    # [10, 20, 25, 30, 40]
```

| Item | Technical explanation |
|---|---|
| `Counter` | A dict for counting. `most_common(n)` gives the top n. Supports arithmetic (`c1 + c2`). The usual tool for "top N" problems. |
| `deque` | A double-ended queue with O(1) append and pop at **both** ends. `maxlen` gives a ring buffer, handy for "last N log lines" or sliding windows. |
| `heapq` | A **min-heap** on a plain list. `heappush` and `heappop` are O(log n). Use it for priority queues, scheduling and top-k. For a max-heap, negate the priority. |
| `nlargest` / `nsmallest` | Top-k without sorting everything, O(n log k). |
| `bisect` | Binary search on a sorted list in O(log n). `insort` inserts and keeps the list sorted (the insert itself is O(n)). |

### A3.5 Comprehensions and copying

```python
import copy

squares = [n * n for n in range(6) if n % 2 == 0]        # [0, 4, 16]
pairs = [(a, b) for a in "ab" for b in (1, 2)]           # nested loops
flat = [x for row in [[1, 2], [3], [4, 5]] for x in row] # [1, 2, 3, 4, 5]

grid = [[0] * 3] * 2           # WRONG: both rows are the same list
grid[0][0] = 1
print(grid)                    # [[1, 0, 0], [1, 0, 0]]
grid = [[0] * 3 for _ in range(2)]   # correct: a new list per row
grid[0][0] = 1
print(grid)                    # [[1, 0, 0], [0, 0, 0]]

nested = {"tags": ["a"]}
shallow = nested.copy()
deep = copy.deepcopy(nested)
nested["tags"].append("b")
print(shallow["tags"], deep["tags"])   # ['a', 'b'] ['a']
```

| Item | Technical explanation |
|---|---|
| List comprehension | `[expr for x in it if cond]`. Clearer and usually faster than a loop with `append`. Keep it to one or two clauses. |
| Generator expression | The same syntax with `()`. It is lazy, so `sum(x for x in big)` uses O(1) memory. |
| `[[0] * 3] * 2` | `*` repeats the **reference**, so both rows are the same object. Build nested lists with a comprehension. |
| Shallow vs deep copy | A shallow copy duplicates only the outer container. `deepcopy` duplicates the whole object graph. |

### A3.6 Complexity cheat table

| Operation | `list` | `dict` / `set` | `deque` |
|---|---|---|---|
| Index `x[i]` | O(1) | O(1) average (key lookup) | O(n) in the middle |
| Append at end | O(1) amortised | O(1) average | O(1) |
| Insert or pop at start | **O(n)** | O(1) average | **O(1)** |
| Membership `x in c` | **O(n)** | **O(1)** average | O(n) |
| Sort | O(n log n) | n/a | n/a |

Takeaway: use a `set` or `dict` for repeated membership tests, a `deque` for queues, a `heap` for priorities.

---

## A4. Functions

### A4.1 Parameters, returns and calling styles

```python
def connect(host, port=443, *args, timeout=5.0, **options):
    """Open a connection (demo).

    host and port are positional-or-keyword, extra positionals land in args,
    timeout is keyword-only, and any other keywords land in options.
    """
    return host, port, args, timeout, options


print(connect("db"))                                   # ('db', 443, (), 5.0, {})
print(connect("db", 5432, "x", timeout=2, retries=3))  # ('db', 5432, ('x',), 2, {'retries': 3})

settings = {"timeout": 1.5, "retries": 9}
print(connect("db", **settings))                       # dict unpacked into keywords


def stats(values):
    return min(values), max(values), sum(values) / len(values)   # returns a tuple


low, high, mean = stats([4, 8, 6])
print(low, high, mean)                                 # 4 8 6.0


def position_only(a, b, /, c, *, d):
    return a, b, c, d


print(position_only(1, 2, 3, d=4))                     # (1, 2, 3, 4)
```

| Part | Technical explanation |
|---|---|
| Docstring | The first string in a function. Available as `func.__doc__`. Describe purpose, parameters and exceptions. |
| `port=443` | **Default value**, evaluated **once** at definition time. Never use a mutable default (see below). |
| `*args` | Collects extra positional arguments into a `tuple`. |
| `timeout=5.0` after `*args` | **Keyword-only**: must be passed by name. Keeps call sites readable and prevents positional mix-ups. |
| `**options` | Collects extra keyword arguments into a `dict`. |
| `f(**settings)` / `f(*items)` | Unpacks a dict or sequence into arguments at the call site. |
| Multiple return values | You return **one tuple**. The caller unpacks it. |
| `/` and `*` markers | `a, b, /` are positional-only. `*, d` makes `d` keyword-only. Used in library design to keep the public API stable. |
| No return | A function without `return` returns `None`. |

### A4.2 The mutable default argument trap

```python
def bad_append(item, bucket=[]):          # the list is created ONCE
    bucket.append(item)
    return bucket


print(bad_append(1))      # [1]
print(bad_append(2))      # [1, 2]   surprise: the default list is shared


def good_append(item, bucket=None):
    if bucket is None:
        bucket = []       # a new list on every call
    bucket.append(item)
    return bucket


print(good_append(1))     # [1]
print(good_append(2))     # [2]
```

| Point | Explanation |
|---|---|
| Why it happens | Defaults are evaluated when `def` runs, then stored on the function object. Every call without the argument reuses the same list. |
| The fix | Use `None` as a sentinel and create the mutable object inside the function. |
| Where it matters | Caches, accumulators and config dicts as defaults. It is a classic interview question. |

### A4.3 Functions are objects: closures, lambdas, higher-order functions

```python
def make_multiplier(factor):
    def multiply(x):
        return x * factor          # 'factor' is captured from the enclosing scope
    return multiply


double = make_multiplier(2)
print(double(21))                  # 42


def make_counter():
    count = 0

    def increment():
        nonlocal count             # rebind the enclosing variable
        count += 1
        return count
    return increment


tick = make_counter()
print(tick(), tick(), tick())      # 1 2 3

hosts = [{"name": "web1", "cpu": 70}, {"name": "db1", "cpu": 95}]
busiest = max(hosts, key=lambda h: h["cpu"])       # lambda: a small anonymous function
print(busiest["name"])                             # db1
print(list(map(str.upper, ["a", "b"])))            # ['A', 'B']
print(list(filter(lambda n: n % 2, range(6))))     # [1, 3, 5]
print(any(h["cpu"] > 90 for h in hosts), all(h["cpu"] > 90 for h in hosts))   # True False
```

| Concept | Technical explanation |
|---|---|
| First-class functions | Functions can be assigned, passed as arguments and returned, like any object. |
| **Closure** | An inner function that remembers variables from its enclosing scope after that scope has finished. `make_multiplier(2)` keeps `factor = 2`. |
| `nonlocal` | Lets an inner function **rebind** a variable of the enclosing function. Without it, `count += 1` would create a local and fail. (`global` does the same for module-level names.) |
| `lambda` | A single-expression anonymous function. Use it for short `key=` callbacks. For anything longer, write a `def`. |
| `map`, `filter` | Lazy iterators. Comprehensions are usually more readable. |
| `any` / `all` | Short-circuit over an iterable. With a generator expression, they stop at the first deciding element. |

### A4.4 Recursion

```python
import sys
from functools import lru_cache


def factorial(n):
    if n < 0:
        raise ValueError("n must be >= 0")
    return 1 if n in (0, 1) else n * factorial(n - 1)


@lru_cache(maxsize=None)               # memoization: remember results by arguments
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)


print(factorial(5), fib(80))           # 120 23416728348467685
print(sys.getrecursionlimit())         # 1000 by default
```

| Point | Explanation |
|---|---|
| Base case | Every recursion needs one, otherwise `RecursionError`. |
| Recursion limit | CPython does **not** optimise tail calls. The default depth is about 1000. For deep structures, use a loop or an explicit stack. |
| `lru_cache` | Memoises results keyed on the arguments (they must be hashable). It turns exponential `fib` into linear. |
| Typical uses | Tree and directory walks, JSON traversal, divide and conquer. |

### A4.5 Scope: LEGB

```python
level = "global"


def outer():
    level = "enclosing"

    def inner():
        level = "local"
        return level

    return inner(), level


print(outer(), level)       # ('local', 'enclosing') global
```

| Rule | Explanation |
|---|---|
| Lookup order | Local, then Enclosing function, then Global (module), then Built-in. |
| Assignment creates a local | Assigning to a name inside a function makes it local for the **whole** function. Reading a global before assigning it locally gives `UnboundLocalError`. |
| `global` / `nonlocal` | Explicit declarations to rebind a module-level or enclosing variable. Prefer passing values and returning results instead. |

---

## A5. Modules, packages and environments

### A5.1 Modules and imports

A **module** is one `.py` file. A **package** is a directory of modules (usually with an `__init__.py`).

```python
import os                                   # whole module: os.getcwd()
from pathlib import Path                    # one name: Path(...)
from collections import Counter as Count    # alias
import json, sys                            # works, but one import per line is the PEP 8 style
```

```text
mytool/
├── pyproject.toml
├── src/
│   └── mytool/
│       ├── __init__.py        # makes it a package; may expose the public API
│       ├── __main__.py        # enables:  python -m mytool
│       ├── cli.py
│       └── utils/
│           ├── __init__.py
│           └── retry.py
└── tests/
    └── test_retry.py
```

```python
# inside src/mytool/cli.py
from mytool.utils.retry import retry      # absolute import (preferred)
from .utils.retry import retry            # relative import (same package)
```

| Item | Technical explanation |
|---|---|
| Import order (PEP 8) | Standard library, then third-party, then local. A blank line between groups. Tools such as `isort` or `ruff` automate this. |
| `import x` runs `x` once | The module's top-level code executes on first import and is cached in `sys.modules`. Keep import-time side effects out of modules (no network calls, no file writes). |
| Search path | `sys.path` (current script directory, `PYTHONPATH`, site-packages). Shadowing a standard module with your own file (for example `json.py`) breaks imports. |
| Absolute vs relative | Absolute imports are clearer. Relative imports (`.`) work only inside a package. |
| `__init__.py` | Marks a package and can re-export names. Keep it light. |
| `__main__.py` | Makes `python -m mytool` work. |
| `src/` layout | Prevents accidentally importing the uninstalled source tree, so tests exercise the installed package. |
| Avoid `from x import *` | It pollutes the namespace and hides where names come from. |
| Circular imports | Module A imports B and B imports A. Fix by moving shared code to a third module or importing inside a function. |

### A5.2 Virtual environments and dependencies

```bash
python -m venv .venv                    # create an isolated environment
source .venv/bin/activate               # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install requests==2.32.3
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
python -m pip install -e .              # editable install of your own package
deactivate
```

| Item | Technical explanation |
|---|---|
| Why a venv | Each project gets its own interpreter and packages, so versions never clash and the project is reproducible. Never `pip install` into the system Python. |
| `python -m pip` | Guarantees you use the pip that belongs to **this** interpreter. |
| Pin versions | Exact versions (`==`) for applications. Ranges (`>=1,<2`) for libraries. A lock file (`pip-tools`, `uv`, `poetry`) records the full resolved tree. |
| `pyproject.toml` | The modern, standard place for project metadata, dependencies and tool settings. |
| Supply chain | Review new dependencies, pin hashes where possible, run `pip-audit`. |

### A5.3 Standard library you should know

| Area | Modules |
|---|---|
| Files and paths | `pathlib`, `os`, `shutil`, `tempfile`, `glob`, `fnmatch` |
| Data formats | `json`, `csv`, `configparser`, `tomllib` (3.11+), `pickle` (never unpickle untrusted data), `gzip`, `zipfile` |
| Text | `re`, `string`, `textwrap`, `difflib` |
| Time | `datetime`, `time`, `zoneinfo` |
| Processes and OS | `subprocess`, `os`, `signal`, `platform`, `shlex` |
| CLI and logging | `argparse`, `logging`, `getpass` |
| Concurrency | `threading`, `multiprocessing`, `concurrent.futures`, `asyncio`, `queue` |
| Networking | `urllib`, `http.server`, `socket`, `ssl`, `ipaddress` |
| Utilities | `collections`, `itertools`, `functools`, `dataclasses`, `typing`, `enum`, `contextlib`, `hashlib`, `secrets`, `uuid`, `statistics`, `random` |
| Testing | `unittest`, `unittest.mock`, `doctest` |

---

## A6. Files, paths and data formats

### A6.1 Reading and writing files

```python
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    path = Path(tmp) / "hosts.txt"

    path.write_text("web1\nweb2\n# comment\n\ndb1\n", encoding="utf-8")

    with path.open(encoding="utf-8") as fh:            # stream line by line
        hosts = [line.strip() for line in fh
                 if line.strip() and not line.startswith("#")]
    print(hosts)                                       # ['web1', 'web2', 'db1']

    with path.open("a", encoding="utf-8") as fh:       # append mode
        fh.write("cache1\n")

    print(path.read_text(encoding="utf-8").count("\n"))    # 6
    print(path.stat().st_size, path.suffix, path.stem)

    with path.open("rb") as fh:                        # binary mode
        print(fh.read(4))                              # b'web1'

    for chunk_start in range(1):                       # reading big files in chunks
        with path.open("rb") as fh:
            while chunk := fh.read(1024 * 1024):       # 1 MiB at a time
                pass
```

| Item | Technical explanation |
|---|---|
| Modes | `"r"` read (default), `"w"` write and **truncate**, `"a"` append, `"x"` create and fail if it exists, `"b"` binary, `"+"` read and write. |
| `with` | Closes the file on exit, even on exceptions. It also flushes buffers. |
| Iterate the file object | Reads lazily, one line at a time. Memory stays constant for huge files. `read()` and `readlines()` load everything. |
| `line.strip()` | Removes leading and trailing whitespace, including the newline. |
| `encoding="utf-8"` | Always set it. Add `errors="replace"` for untrusted logs that may contain bad bytes. |
| Chunked binary read | `while chunk := fh.read(n)` is the idiom for processing or hashing large files. |
| `tempfile` | Creates unique temporary files and directories and cleans them up. Use it instead of hard-coded `/tmp/x` names (race conditions, collisions). |

### A6.2 `pathlib` essentials

```python
from pathlib import Path

base = Path("/var/log/app")
config = base / "conf" / "settings.json"       # "/" joins paths
print(config.name, config.stem, config.suffix, config.parent)
print(config.with_suffix(".bak").name)         # settings.bak
print(Path("a/b/../c").resolve().name)         # c   (resolve normalises '..')
print(Path.home().name != "")                  # True

# useful queries (they hit the filesystem)
# config.exists(), config.is_file(), config.is_dir()
# sorted(base.glob("*.log")), base.rglob("*.gz")
# config.parent.mkdir(parents=True, exist_ok=True)
# newest = max(base.glob("*.log"), key=lambda p: p.stat().st_mtime)
```

| Item | Technical explanation |
|---|---|
| `Path` | An object that represents a path and works on Windows and POSIX. Prefer it over string concatenation and `os.path`. |
| `/` | Safe path joining via `__truediv__`. |
| `.name .stem .suffix .parent` | Path components, with no string slicing. |
| `glob` / `rglob` | Lazy pattern matching, non-recursive and recursive. |
| `mkdir(parents=True, exist_ok=True)` | Idempotent directory creation. |
| `resolve()` | Absolute path with `..` and symlinks resolved. Use it before security checks on user-supplied paths (path traversal). |

### A6.3 JSON, CSV and INI

```python
import csv
import io
import json

doc = {"service": "api", "replicas": 3, "tags": ["prod", "eu"], "debug": None}
text = json.dumps(doc, indent=2, sort_keys=True)
print(json.loads(text)["tags"])                 # ['prod', 'eu']
print(json.dumps(doc, separators=(",", ":")))   # compact: {"service":"api",...}

csv_text = "name,cpu\nweb1,70\ndb1,95\n"
rows = list(csv.DictReader(io.StringIO(csv_text)))
print(rows[1]["name"], int(rows[1]["cpu"]))     # db1 95

out = io.StringIO()
writer = csv.DictWriter(out, fieldnames=["name", "cpu"])
writer.writeheader()
writer.writerow({"name": "web1", "cpu": 70})
print(out.getvalue().strip().splitlines()[-1])  # web1,70
```

| Item | Technical explanation |
|---|---|
| `json.dumps` / `loads` | Convert between Python objects and JSON **strings**. `dump` / `load` do the same with file objects. |
| Type mapping | `dict` to object, `list` and `tuple` to array, `None` to `null`, `True` to `true`. JSON keys are always strings. |
| `indent`, `sort_keys` | Human-readable and deterministic output (good for diffs). `separators=(",", ":")` gives the most compact form. |
| Not serialisable | `datetime`, `set`, `Decimal`, custom objects raise `TypeError`. Provide `default=` or convert first. |
| `csv.DictReader` / `DictWriter` | Treat rows as dicts keyed by header. Values arrive as **strings**, so convert them. Never split CSV lines on commas by hand (quoting rules). |
| `io.StringIO` | An in-memory text file, useful for tests and examples. |
| YAML | Not in the standard library. Use `PyYAML` and **always `yaml.safe_load`**, never `yaml.load` on untrusted input. |

### A6.4 Atomic writes and environment variables

```python
import os
import tempfile
from pathlib import Path


def atomic_write(path: Path, data: str) -> None:
    """Write so that readers never see a half-written file."""
    path.parent.mkdir(parents=True, exist_ok=True)
    fd, tmp_name = tempfile.mkstemp(dir=path.parent, prefix=path.name, suffix=".tmp")
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as fh:
            fh.write(data)
            fh.flush()
            os.fsync(fh.fileno())          # force data to disk
        os.replace(tmp_name, path)         # atomic rename on the same filesystem
    except BaseException:
        os.unlink(tmp_name)
        raise


with tempfile.TemporaryDirectory() as tmp:
    target = Path(tmp) / "state.json"
    atomic_write(target, '{"ok": true}\n')
    print(target.read_text(encoding="utf-8").strip())     # {"ok": true}

region = os.environ.get("AWS_REGION", "us-east-1")        # optional with default
print(region != "")
# token = os.environ["API_TOKEN"]                         # required: KeyError if missing
```

| Item | Technical explanation |
|---|---|
| Why atomic | A crash or a concurrent reader during a plain `write` can see a truncated file. Writing to a temp file and renaming makes the change all-or-nothing. |
| `mkstemp(dir=...)` | The temp file must be in the **same directory** (same filesystem) so `os.replace` is a true atomic rename. |
| `os.fsync` | Pushes data to disk before the rename, so a power loss does not leave an empty file. |
| `os.replace` | Atomically replaces the destination, on both POSIX and Windows. |
| `except BaseException` then `raise` | Cleans up, then re-raises the original error without hiding it. |
| `os.environ.get` vs `[]` | `.get(name, default)` for optional values. `os.environ[name]` raises `KeyError` for required ones, which is a good fail-fast behaviour. Environment variables are always strings. |

---

## A7. Exceptions

### A7.1 The mechanics

```python
import json


def load_config(text: str) -> dict:
    try:
        data = json.loads(text)
    except json.JSONDecodeError as exc:
        raise ValueError(f"invalid config: {exc.msg}") from exc    # chained exception
    else:
        return data                       # runs only if the try body did not raise
    finally:
        print("load_config finished")     # always runs


print(load_config('{"a": 1}'))            # prints the finally line, then {'a': 1}
try:
    load_config("{bad")
except ValueError as err:
    print("caught:", err, "| cause:", type(err.__cause__).__name__)
    # caught: invalid config: Expecting property name enclosed in double quotes | cause: JSONDecodeError
```

| Construct | Technical explanation |
|---|---|
| `try` / `except X` | Handles only the listed types. Order handlers from **most specific to most general**. |
| Never a bare `except:` | It would also swallow `KeyboardInterrupt` and `SystemExit`. If you must be broad, use `except Exception`, and log it. |
| `as exc` | Binds the exception object, giving access to its message and attributes. |
| `raise ... from exc` | **Chains** exceptions. The original is kept as `__cause__`, so debugging shows both. `from None` hides the original deliberately. |
| Bare `raise` | Inside an `except`, re-raises the current exception unchanged. |
| `else` | Code that should run only on success. It keeps the `try` block small. |
| `finally` | Cleanup that runs in every case, even on `return`. Prefer `with` for resources. |
| Keep `try` small | Wrap only the line that can raise what you handle. |

### A7.2 Hierarchy and custom exceptions

```text
BaseException
├── KeyboardInterrupt, SystemExit, GeneratorExit
└── Exception
    ├── ValueError, TypeError, KeyError, IndexError, AttributeError
    ├── OSError (FileNotFoundError, PermissionError, TimeoutError, ConnectionError ...)
    ├── RuntimeError, NotImplementedError
    └── your own exceptions
```

```python
class ToolError(Exception):
    """Base class for all errors raised by this tool."""


class ConfigError(ToolError):
    """Invalid or missing configuration."""


class ApiError(ToolError):
    def __init__(self, status: int, message: str) -> None:
        super().__init__(f"HTTP {status}: {message}")
        self.status = status

    @property
    def retryable(self) -> bool:
        return self.status in (429, 500, 502, 503, 504)


try:
    raise ApiError(503, "upstream unavailable")
except ToolError as err:                       # one handler catches the whole family
    print(err, getattr(err, "retryable", False))     # HTTP 503: upstream unavailable True
```

| Item | Technical explanation |
|---|---|
| Inherit from `Exception` | Not from `BaseException`. |
| A base class per tool or library | Callers can catch `ToolError` for everything you raise, or a subclass for one case. |
| Add data, not just text | Attributes such as `status` let callers decide what to do (retry or not) without parsing messages. |
| Pick the right built-in | `ValueError` for a bad value, `TypeError` for a wrong type, `KeyError` for a missing key, `FileNotFoundError` for a missing file. |
| Do not use exceptions for normal flow | In hot loops, test cheaply first. For "key may be missing", use `dict.get`. |

### A7.3 Handling patterns

```python
import contextlib
import logging
import os

log = logging.getLogger(__name__)

# 1. Ignore one specific, expected error
with contextlib.suppress(FileNotFoundError):
    os.remove("/tmp/definitely-not-here.lock")

# 2. Catch, log with a traceback, continue
for item in ["10", "x", "30"]:
    try:
        total = int(item)
    except ValueError:
        log.exception("skipping bad value %r", item)   # logs the traceback
        continue

# 3. Validate with assert only for internal invariants, never for user input
def percent(part: int, whole: int) -> float:
    assert whole != 0, "whole must be non-zero"   # removed when run with python -O
    return part / whole * 100


# 4. ExceptionGroup and except* (3.11+): handle several errors raised together
try:
    raise ExceptionGroup("batch failed", [ValueError("a"), TypeError("b")])
except* ValueError as group:
    print("value errors:", [str(e) for e in group.exceptions])    # ['a']
except* TypeError as group:
    print("type errors:", [str(e) for e in group.exceptions])     # ['b']
```

| Pattern | Technical explanation |
|---|---|
| `contextlib.suppress` | A concise, explicit way to ignore one expected exception. |
| `log.exception(...)` | Logs at ERROR level **with the traceback**. Use it only inside an `except` block. |
| Lazy `%r` formatting in logging | Arguments are formatted only if the record is emitted. Prefer it over f-strings in log calls. |
| `assert` | For programmer errors and internal invariants. It is stripped under `python -O`, so never use it to validate input or enforce security. |
| `ExceptionGroup` / `except*` | Python 3.11+. Needed when several tasks fail at once (for example in `asyncio.TaskGroup`). |
| Fail fast, handle at the edge | Let low-level code raise. Catch and translate errors in `main()` into a log message and an exit code. |

---

## A8. Object-oriented Python

### A8.1 Classes, methods and properties

```python
class Server:
    default_port = 443                      # class attribute, shared by all instances
    _count = 0

    def __init__(self, name: str, cpu: float = 0.0) -> None:
        self.name = name                    # instance attributes
        self._cpu = cpu                     # leading underscore: internal by convention
        Server._count += 1

    @property
    def cpu(self) -> float:                 # read access looks like an attribute
        return self._cpu

    @cpu.setter
    def cpu(self, value: float) -> None:    # write access with validation
        if not 0 <= value <= 100:
            raise ValueError("cpu must be between 0 and 100")
        self._cpu = value

    def is_busy(self, threshold: float = 80) -> bool:      # instance method
        return self._cpu >= threshold

    @classmethod
    def from_string(cls, text: str) -> "Server":           # alternative constructor
        name, cpu = text.split(":")
        return cls(name, float(cpu))

    @staticmethod
    def valid_name(name: str) -> bool:                     # utility, no self or cls
        return name.isidentifier()

    def __repr__(self) -> str:                             # for developers and debugging
        return f"Server(name={self.name!r}, cpu={self._cpu})"

    def __str__(self) -> str:                              # for end users
        return f"{self.name} ({self._cpu}% CPU)"


s = Server.from_string("web1:92.5")
print(s, repr(s), s.is_busy(), Server.valid_name("web-1"))
# web1 (92.5% CPU) Server(name='web1', cpu=92.5) True False
s.cpu = 40
print(s.cpu, Server._count)                                # 40 1
```

| Part | Technical explanation |
|---|---|
| `class Server:` | Defines a new type. Calling `Server(...)` creates an instance. |
| `__init__(self, ...)` | The **initialiser**, called right after the object is created. `self` is the instance, passed automatically. |
| Instance vs class attribute | `self.name` belongs to one object. `default_port` is stored on the class and shared. Assigning `obj.default_port = x` creates an instance attribute that shadows it. |
| `_name` convention | One underscore means "internal, do not rely on it". Python has no true private members. `__name` triggers name mangling and is rarely needed. |
| `@property` | Exposes a method as an attribute. Start with a plain public attribute, and add a property later (for validation) without changing callers. |
| `@classmethod` | Receives the class (`cls`). Ideal for **alternative constructors** and works correctly with subclasses. |
| `@staticmethod` | A function that lives in the class namespace for organisation only. It gets neither `self` nor `cls`. |
| `__repr__` vs `__str__` | `repr` is unambiguous, for debugging, and ideally looks like the constructor call. `str` is for display. If only `__repr__` exists, it is used for both. |
| `!r` in f-strings | Applies `repr()` to the value (shows quotes). |

### A8.2 Inheritance, `super()` and the MRO

```python
class Resource:
    def __init__(self, name: str) -> None:
        self.name = name

    def describe(self) -> str:
        return f"resource {self.name}"


class Database(Resource):
    def __init__(self, name: str, engine: str) -> None:
        super().__init__(name)              # run the parent initialiser
        self.engine = engine

    def describe(self) -> str:              # overrides the parent method
        return f"{super().describe()} running {self.engine}"


class Loggable:
    def log(self, msg: str) -> str:
        return f"[{self.name}] {msg}"


class AuditedDatabase(Database, Loggable):  # multiple inheritance (a mixin)
    pass


db = AuditedDatabase("orders", "postgres")
print(db.describe())                        # resource orders running postgres
print(db.log("started"))                    # [orders] started
print([c.__name__ for c in AuditedDatabase.__mro__])
# ['AuditedDatabase', 'Database', 'Resource', 'Loggable', 'object']
print(isinstance(db, Resource), issubclass(Database, Resource))   # True True
```

| Item | Technical explanation |
|---|---|
| `class Child(Parent)` | Inherits attributes and methods, and can override them. |
| `super()` | Returns a proxy that follows the **method resolution order (MRO)**. It does not simply mean "the parent". With multiple inheritance it calls the *next* class in the MRO. |
| MRO | The C3 linearisation order used for attribute lookup: `Class.__mro__`. |
| Mixin | A small class that adds one capability (logging, serialisation) and is combined with others. |
| `isinstance` / `issubclass` | The correct type checks (they respect inheritance). Avoid `type(x) == Y`. |
| **Composition over inheritance** | Prefer "has a" (hold another object) to "is a" unless there is a true subtype relationship. It is simpler and less brittle. |
| Duck typing | Python cares about what an object *can do*, not its class. If it has the needed methods, it works. |

### A8.3 More dunder methods: making your class behave like built-ins

```python
from functools import total_ordering


@total_ordering
class Version:
    def __init__(self, text: str) -> None:
        self.parts = tuple(int(p) for p in text.split("."))

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Version):
            return NotImplemented
        return self.parts == other.parts

    def __lt__(self, other: "Version") -> bool:
        return self.parts < other.parts

    def __hash__(self) -> int:                  # required if you define __eq__ and want hashing
        return hash(self.parts)

    def __repr__(self) -> str:
        return f"Version({'.'.join(map(str, self.parts))!r})"


class Inventory:
    def __init__(self, hosts):
        self._hosts = list(hosts)

    def __len__(self):                          # len(inv)
        return len(self._hosts)

    def __getitem__(self, i):                   # inv[i] and slicing, and also makes it iterable
        return self._hosts[i]

    def __contains__(self, host):               # host in inv
        return host in self._hosts

    def __bool__(self):                         # truthiness
        return bool(self._hosts)


print(sorted([Version("1.10.0"), Version("1.2.9"), Version("1.2.10")]))
# [Version('1.2.9'), Version('1.2.10'), Version('1.10.0')]
print(Version("2.0") > Version("1.9"), Version("1.0") == Version("1.0"))   # True True
inv = Inventory(["web1", "web2"])
print(len(inv), inv[0], "web2" in inv, bool(inv), list(inv))   # 2 web1 True True ['web1', 'web2']
```

| Method | Technical explanation |
|---|---|
| `__eq__` and `__lt__` | Define equality and ordering. `@total_ordering` fills in `<=`, `>`, `>=` from them. |
| Returning `NotImplemented` | Tells Python "I do not know how to compare with that type", so it tries the other operand. |
| `__hash__` | If you define `__eq__`, Python sets `__hash__` to `None` unless you define it. Objects that compare equal **must** have equal hashes. Only hash immutable state. |
| Comparing version strings | Compare **tuples of integers**, not strings (`"1.10" < "1.2"` is `True` as text). |
| `__len__`, `__getitem__`, `__contains__`, `__bool__` | Make a class work with `len()`, indexing, `in` and `if`. `__getitem__` alone also makes it iterable. |

### A8.4 Dataclasses, enums and abstract classes

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from enum import Enum, auto


class Severity(Enum):
    LOW = auto()
    HIGH = auto()
    CRITICAL = auto()


@dataclass(frozen=True, order=True, slots=True)
class Alert:
    severity_rank: int
    name: str = field(compare=False)
    labels: tuple = ()

    def __post_init__(self):
        if self.severity_rank < 0:
            raise ValueError("severity_rank must be >= 0")


@dataclass
class Host:
    name: str
    tags: list[str] = field(default_factory=list)       # never write tags: list = []
    port: int = 22


class Notifier(ABC):
    @abstractmethod
    def send(self, message: str) -> None: ...


class ConsoleNotifier(Notifier):
    def send(self, message: str) -> None:
        print("NOTIFY:", message)


print(Severity.HIGH, Severity.HIGH.name, Severity["LOW"], list(Severity)[0])
# Severity.HIGH HIGH Severity.LOW Severity.LOW
print(Alert(2, "disk") < Alert(3, "cpu"))              # True (ordered by severity_rank only)
h = Host("web1")
h.tags.append("prod")
print(h)                                               # Host(name='web1', tags=['prod'], port=22)
ConsoleNotifier().send("deploy finished")
try:
    Notifier()
except TypeError as exc:
    print("cannot instantiate:", exc)
```

| Item | Technical explanation |
|---|---|
| `@dataclass` | Generates `__init__`, `__repr__` and `__eq__` from annotated fields. It removes boilerplate for data holders. |
| `field(default_factory=list)` | The only safe way to give a mutable default. A plain `= []` raises `ValueError` in dataclasses (same trap as function defaults). |
| `frozen=True` | Instances are immutable and hashable. Good for values that must not change. |
| `order=True` | Generates comparison methods using the fields in order. `compare=False` excludes a field. |
| `slots=True` (3.10+) | Uses `__slots__`: no per-instance `__dict__`, so less memory and faster attribute access. |
| `__post_init__` | Runs after the generated `__init__`. Use it for validation and derived fields. |
| `Enum` | A fixed set of named constants. Safer than magic strings. Look up by name (`Severity["LOW"]`) or value (`Severity(1)`). `auto()` assigns values. |
| `ABC` and `@abstractmethod` | Defines an interface. Subclasses must implement the abstract methods, or instantiation raises `TypeError`. |
| When to use which | Plain `dict` for ad-hoc data, `dataclass` for typed records with behaviour, `NamedTuple` for tiny immutable records, `pydantic` when you need parsing and validation of external input. |

---

## A9. Iterators, generators, decorators and context managers

### A9.1 The iterator protocol and generators

```python
class Countdown:
    """An iterable object written by hand (the protocol)."""

    def __init__(self, start):
        self.start = start

    def __iter__(self):                 # returns an iterator
        n = self.start
        while n > 0:
            yield n                     # a generator method is the easy way
            n -= 1


print(list(Countdown(3)))               # [3, 2, 1]

it = iter([10, 20])                     # the manual protocol
print(next(it), next(it), next(it, "done"))     # 10 20 done


def read_lines(lines):
    for line in lines:
        yield line.strip()


def non_empty(lines):
    return (line for line in lines if line)        # generator expression


def numbered(lines):
    for n, line in enumerate(lines, 1):
        yield f"{n}: {line}"


raw = ["  a ", "", " b", "  "]
pipeline = numbered(non_empty(read_lines(raw)))    # lazy: nothing has run yet
print(list(pipeline))                              # ['1: a', '2: b']


def flatten(nested):
    for item in nested:
        if isinstance(item, list):
            yield from flatten(item)               # delegate to a sub-generator
        else:
            yield item


print(list(flatten([1, [2, [3, 4]], 5])))          # [1, 2, 3, 4, 5]
```

| Concept | Technical explanation |
|---|---|
| **Iterable** | An object with `__iter__` that returns an iterator (lists, dicts, files, generators). |
| **Iterator** | An object with `__next__`. It raises `StopIteration` when finished, and `for` handles that for you. Iterators are **single use**. |
| `yield` | Turns a function into a **generator**. Calling it returns a generator object without running the body. Each `next()` runs until the next `yield` and pauses, keeping local state. |
| Why generators | **Lazy and memory-efficient**: process a 50 GB log line by line, or an infinite stream, with O(1) memory. |
| Pipelines | Chain generators (`read -> filter -> transform`). Data flows one item at a time through the whole chain. |
| `yield from` | Delegates to another iterable or generator. It is the clean way to write recursive traversals. |
| `next(it, default)` | Returns a default instead of raising `StopIteration`. |
| Gotcha | A generator can be consumed only once. Convert to a `list` if you need to iterate twice. |

### A9.2 `itertools` and `functools`

```python
import itertools
from functools import partial, reduce, cached_property

print(list(itertools.islice(itertools.count(10, 5), 3)))        # [10, 15, 20]
print(list(itertools.chain([1, 2], [3], "ab")))                 # [1, 2, 3, 'a', 'b']
print(list(itertools.accumulate([1, 2, 3, 4])))                 # [1, 3, 6, 10]
print(list(itertools.combinations("abc", 2)))                   # [('a', 'b'), ('a', 'c'), ('b', 'c')]
print(len(list(itertools.product([0, 1], repeat=3))))           # 8

events = sorted([("web", 1), ("db", 2), ("web", 3)])            # groupby needs sorted input
for key, group in itertools.groupby(events, key=lambda e: e[0]):
    print(key, [v for _, v in group])                           # db [2] / web [1, 3]


def batched(iterable, n):                                       # itertools.batched in 3.12+
    it = iter(iterable)
    while batch := tuple(itertools.islice(it, n)):
        yield batch


print(list(batched(range(7), 3)))                               # [(0, 1, 2), (3, 4, 5), (6,)]

ping = partial(print, "[ping]")                                 # pre-fill arguments
ping("host up")                                                 # [ping] host up
print(reduce(lambda a, b: a * b, [1, 2, 3, 4]))                 # 24


class Report:
    def __init__(self, n):
        self.n = n

    @cached_property                                            # computed once, then cached
    def total(self):
        print("computing...")
        return sum(range(self.n))


r = Report(100)
print(r.total, r.total)                                         # computing... then 4950 4950
```

| Tool | Technical explanation |
|---|---|
| `islice`, `count`, `chain` | Slice, generate and join iterators lazily. |
| `groupby` | Groups **consecutive** equal keys, so sort first. Yields `(key, iterator)`. |
| `accumulate` | Running totals (or any running function). |
| `combinations`, `permutations`, `product` | Combinatorics without writing nested loops. |
| Batching | Process items in fixed-size chunks (bulk API calls, DB inserts). `itertools.batched` exists from 3.12. |
| `functools.partial` | Fixes some arguments of a function and returns a new callable. |
| `reduce` | Folds an iterable to a single value. Often a loop or `sum` is clearer. |
| `cached_property` | A property computed on first access and stored on the instance. |
| `lru_cache` | Memoises function results. Arguments must be hashable. Beware of caching functions with side effects or time-dependent results. |

### A9.3 Decorators

A decorator is a function that takes a function and returns a (usually wrapped) function. `@d` above `def f` means `f = d(f)`.

```python
import functools
import time


def timed(func):
    @functools.wraps(func)              # keep the original name and docstring
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed = time.perf_counter() - start
            print(f"{func.__name__} took {elapsed * 1000:.1f} ms")
    return wrapper


def retry(times=3, delay=0.0, exceptions=(Exception,)):
    """A decorator FACTORY: retry(...) returns the real decorator."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as exc:
                    if attempt == times:
                        raise                       # out of attempts: re-raise
                    print(f"attempt {attempt} failed: {exc}")
                    time.sleep(delay)
        return wrapper
    return decorator


calls = {"n": 0}


@timed
@retry(times=3, exceptions=(ConnectionError,))
def flaky():
    """Fails twice, then succeeds."""
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("temporary failure")
    return "ok"


print(flaky())                  # attempt 1 failed..., attempt 2 failed..., timing line, ok
print(flaky.__name__, flaky.__doc__)    # flaky Fails twice, then succeeds.
```

| Part | Technical explanation |
|---|---|
| `def timed(func)` | Receives the function to wrap. |
| `wrapper(*args, **kwargs)` | Accepts and forwards any arguments, so the decorator works for any signature. |
| `@functools.wraps(func)` | Copies `__name__`, `__doc__` and other metadata onto the wrapper. Without it, tracebacks, logs and introspection show `wrapper`. |
| `try ... finally` | Guarantees the timing line is printed even if the function raises. |
| `time.perf_counter()` | The right clock for measuring durations (monotonic, high resolution). `time.time()` can jump. |
| Decorator **factory** | `retry(times=3)` is a function that returns a decorator. That is why there are three nested functions. |
| `except exceptions` | Retry only on the exception types you expect, never everything. |
| Stacking | `@timed` above `@retry` means `flaky = timed(retry(...)(flaky))`: the timing covers all attempts. The decorator nearest the function runs innermost. |
| Real production version | Add exponential backoff with jitter, a deadline, logging, and no retry on non-idempotent calls (section B3). |

### A9.4 Context managers

```python
import contextlib
import time


class Timer:
    """Class-based: implements the protocol."""

    def __enter__(self):
        self.start = time.perf_counter()
        return self

    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        return False            # False: do not swallow exceptions


@contextlib.contextmanager
def working_directory(path):
    """Generator-based: code before yield is __enter__, after is __exit__."""
    import os
    previous = os.getcwd()
    os.chdir(path)
    try:
        yield path
    finally:
        os.chdir(previous)      # always restored, even if the block raised


with Timer() as t:
    sum(range(100_000))
print(t.elapsed >= 0)           # True

with working_directory("."):
    pass

with contextlib.ExitStack() as stack:        # a dynamic number of context managers
    items = [stack.enter_context(contextlib.nullcontext(i)) for i in range(3)]
print(items)                                 # [0, 1, 2]
```

| Concept | Technical explanation |
|---|---|
| `with` | Guarantees setup and teardown. It is the right tool for files, locks, DB connections, temporary state and timers. |
| `__enter__` / `__exit__` | `__enter__`'s return value becomes the `as` target. `__exit__(exc_type, exc, tb)` runs on exit, and returning a **truthy** value suppresses the exception. |
| `@contextmanager` | Turns a generator into a context manager. The code before `yield` is setup, and the code after it is teardown. Put the teardown in `finally`. |
| `ExitStack` | Manages a variable number of resources and callbacks. |
| `nullcontext` | A no-op context manager, handy for optional resources. |
| Async version | `async with`, `__aenter__` / `__aexit__`, and `contextlib.asynccontextmanager`. |

---

## A10. Type hints

Type hints document intent and let tools (`mypy`, `pyright`, editors) catch bugs **before** runtime. Python does **not** enforce them at runtime.

```python
from __future__ import annotations

from collections.abc import Callable, Iterable, Iterator, Mapping, Sequence
from typing import Any, Final, Generic, Literal, Protocol, TypedDict, TypeVar

MAX_RETRIES: Final = 3                              # must not be reassigned

Env = Literal["dev", "staging", "prod"]             # only these exact values


def deploy(service: str, env: Env, replicas: int = 1) -> bool:
    return env != "prod" or replicas >= 2


def first(items: Sequence[str]) -> str | None:      # X | None (3.10+), same as Optional[X]
    return items[0] if items else None


def apply_all(fn: Callable[[int], int], values: Iterable[int]) -> list[int]:
    return [fn(v) for v in values]


T = TypeVar("T")


def last(items: Sequence[T]) -> T:                  # generic: input and output types are linked
    return items[-1]


class Stack(Generic[T]):
    def __init__(self) -> None:
        self._items: list[T] = []

    def push(self, item: T) -> None:
        self._items.append(item)

    def pop(self) -> T:
        return self._items.pop()


class Closable(Protocol):                           # structural typing ("duck typing" for checkers)
    def close(self) -> None: ...


def shutdown(resource: Closable) -> None:           # accepts ANY object with close()
    resource.close()


class HostInfo(TypedDict):                          # a dict with a known shape
    name: str
    port: int


def describe(host: HostInfo) -> str:
    return f"{host['name']}:{host['port']}"


s: Stack[int] = Stack()
s.push(1)
print(deploy("api", "prod", 3), first([]), last([1, 2, 3]), describe({"name": "db", "port": 5432}))
# True None 3 db:5432
```

```bash
python -m pip install mypy
mypy --strict src/            # static type check; run it in CI
```

| Item | Technical explanation |
|---|---|
| `from __future__ import annotations` | Annotations become strings and are not evaluated at definition time. It allows forward references and newer syntax on older versions. |
| `list[str]`, `dict[str, int]` | Built-in generics (3.9+). Use `collections.abc` types (`Sequence`, `Mapping`, `Iterable`) for **parameters** (accept the most general type) and concrete types for **returns**. |
| `X \| None` | A union. `Optional[X]` is the older spelling. A value that may be `None` forces callers to handle that case. |
| `Callable[[int], int]` | A function taking an `int` and returning an `int`. |
| `TypeVar` / `Generic[T]` | Write code that works for any type while keeping input and output types connected. |
| `Protocol` | **Structural** subtyping: a class conforms if it has the methods, with no inheritance required. |
| `TypedDict` | Describes the keys and value types of a dict (good for JSON-shaped data). |
| `Literal`, `Final` | Restrict to exact values, and mark names that must not be reassigned. |
| `Any` | Opts out of checking. Use sparingly. |
| Runtime validation | If you need runtime enforcement of external data, use `pydantic` or `dataclasses` plus explicit checks. |

---

## A11. Concurrency: threads, processes, asyncio

### A11.1 Choosing the right model

| Workload | Best tool | Why |
|---|---|---|
| Waiting on network, disk or subprocesses (**I/O-bound**), moderate concurrency | `threading` / `ThreadPoolExecutor` | The GIL is released while waiting, so threads overlap. Simple. |
| Very many concurrent connections (thousands) | `asyncio` | Lightweight tasks on one thread. Needs async-aware libraries (`httpx`, `aiohttp`, `aioboto3`). |
| Heavy computation (**CPU-bound**) | `multiprocessing` / `ProcessPoolExecutor` | Separate processes, each with its own GIL, so real parallelism. |
| Shared work across machines | A queue and workers (Celery, SQS, Kubernetes Jobs) | Out of process scope. |

**The GIL:** in CPython only one thread executes Python bytecode at a time. Threads do not speed up CPU-bound pure-Python code. (Python 3.13 adds an optional experimental free-threaded build, but treat the GIL as present.)

### A11.2 Threads with `concurrent.futures`

```python
import threading
import time
from concurrent.futures import ThreadPoolExecutor, as_completed


def check(host: str) -> tuple[str, bool]:
    time.sleep(0.1)                      # stands in for a network call
    return host, not host.startswith("bad")


hosts = ["web1", "web2", "bad1", "db1", "web3"]

start = time.perf_counter()
with ThreadPoolExecutor(max_workers=5) as pool:
    futures = {pool.submit(check, h): h for h in hosts}
    results = {}
    for fut in as_completed(futures):                 # in completion order
        host = futures[fut]
        try:
            _, ok = fut.result()                      # re-raises exceptions from the worker
        except Exception as exc:
            results[host] = f"error: {exc}"
        else:
            results[host] = ok
print(sorted(results.items()))
print("ran concurrently:", time.perf_counter() - start < 0.4)       # True (about 0.1 s, not 0.5 s)

# map keeps input order
with ThreadPoolExecutor(max_workers=3) as pool:
    print(list(pool.map(lambda h: h.upper(), hosts)))

# Shared state needs a lock
counter = 0
lock = threading.Lock()


def work():
    global counter
    for _ in range(50_000):
        with lock:                    # without the lock, updates can be lost (race condition)
            counter += 1


threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(counter)                        # 200000
```

| Part | Technical explanation |
|---|---|
| `ThreadPoolExecutor(max_workers=N)` | A pool of reusable threads. Bound the size, otherwise you can exhaust sockets, file descriptors or an API's rate limit. |
| `submit(fn, *args)` | Schedules a call and returns a **Future** immediately. |
| `as_completed(futures)` | Yields futures as they finish, so you can handle results early. |
| `future.result()` | Returns the value, or **re-raises** the worker's exception. Always collect results, or errors are silently lost. |
| `pool.map(fn, items)` | Returns results in **input order**. An exception is raised when you reach that item. |
| `with` pool | Waits for all work to finish on exit (`shutdown(wait=True)`). |
| `threading.Lock` | Protects shared state. `counter += 1` is **not** atomic (read, add, write), so concurrent threads can lose updates. |
| Queue-based design | Prefer passing messages through `queue.Queue` (thread-safe) over sharing mutable state. |
| Timeouts | Always set them on network calls. A hung thread cannot be killed from outside. |

### A11.3 Processes for CPU-bound work

```python
from concurrent.futures import ProcessPoolExecutor


def is_prime(n: int) -> bool:
    if n < 2:
        return False
    i = 2
    while i * i <= n:
        if n % i == 0:
            return False
        i += 1
    return True


if __name__ == "__main__":            # REQUIRED on Windows and macOS (spawn start method)
    numbers = range(10_000, 10_040)
    with ProcessPoolExecutor() as pool:
        flags = list(pool.map(is_prime, numbers, chunksize=10))
    print([n for n, p in zip(numbers, flags) if p])
```

| Part | Technical explanation |
|---|---|
| Separate processes | Each worker has its own interpreter and GIL, so CPU work scales across cores. |
| `if __name__ == "__main__":` | Child processes **re-import** your module on spawn platforms. Without the guard you get an infinite spawn loop. |
| Arguments and results are **pickled** | They must be picklable, and large objects are expensive to transfer. Send small inputs and results. |
| `chunksize` | Batches tasks to reduce inter-process overhead. |
| Default `max_workers` | The number of CPUs. For mixed workloads, tune it. |
| Memory | Each process has its own copy of memory, so large data multiplies. |

### A11.4 `asyncio`

```python
import asyncio


async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)             # yields control to the event loop
    return f"{name} done"


async def main() -> None:
    # run concurrently, results in order
    print(await asyncio.gather(fetch("a", 0.2), fetch("b", 0.1)))   # ['a done', 'b done']

    # limit concurrency
    sem = asyncio.Semaphore(2)

    async def limited(n: int) -> int:
        async with sem:
            await asyncio.sleep(0.05)
            return n * n

    print(await asyncio.gather(*(limited(n) for n in range(5))))    # [0, 1, 4, 9, 16]

    # timeout (3.11+)
    try:
        async with asyncio.timeout(0.05):
            await asyncio.sleep(1)
    except TimeoutError:
        print("timed out")

    # structured concurrency (3.11+): if one task fails, the others are cancelled
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch("x", 0.01))
        t2 = tg.create_task(fetch("y", 0.01))
    print(t1.result(), t2.result())                                 # x done y done

    # run blocking code without freezing the loop
    print(await asyncio.to_thread(sum, range(1000)))                # 499500


asyncio.run(main())
```

| Part | Technical explanation |
|---|---|
| `async def` | Defines a **coroutine function**. Calling it returns a coroutine object, and nothing runs until it is awaited or scheduled. |
| `await` | Suspends this coroutine until the awaited thing finishes, letting the **event loop** run other tasks. Concurrency is **cooperative**: tasks switch only at `await`. |
| Single thread | Everything runs on one thread. No locks are needed for simple shared state, but a blocking call (like `time.sleep` or `requests.get`) **freezes every task**. |
| `asyncio.gather` | Runs awaitables concurrently and returns their results in order. Use `return_exceptions=True` to collect failures instead of failing fast. |
| `Semaphore` | Limits concurrent operations (rate limiting, connection caps). Never fire 10,000 unbounded requests. |
| `asyncio.timeout` (3.11+) | Cancels the block if it takes too long. On older versions use `asyncio.wait_for`. |
| `TaskGroup` (3.11+) | **Structured concurrency**: all tasks finish or are cancelled together, and errors surface as an `ExceptionGroup`. |
| `asyncio.to_thread` | Runs a blocking function in a worker thread so the loop stays responsive. |
| `asyncio.run(main())` | Creates the event loop, runs the coroutine and closes the loop. Call it once at the entry point. |
| When not to use it | If your libraries are synchronous or concurrency is small, threads are simpler. Mixing sync and async code is the main source of async bugs. |

---

## A12. Advanced internals and classic gotchas

### A12.1 Memory, references and slots

```python
import gc
import sys
import weakref


class Node:
    def __init__(self, name):
        self.name = name
        self.peer = None


a, b = Node("a"), Node("b")
a.peer, b.peer = b, a                  # a reference cycle
r = weakref.ref(a)                     # a weak reference does not keep 'a' alive
del a, b
print(r() is not None)                 # True: the cycle keeps both alive (refcount never hits 0)
print(gc.collect() >= 0)               # the cyclic collector frees them
print(r())                             # None

x = []
print(sys.getrefcount(x))              # 2 (the name 'x' plus the temporary argument)


class WithDict:
    def __init__(self):
        self.a = 1


class WithSlots:
    __slots__ = ("a",)

    def __init__(self):
        self.a = 1


print(hasattr(WithDict(), "__dict__"), hasattr(WithSlots(), "__dict__"))   # True False
```

| Concept | Technical explanation |
|---|---|
| Reference counting | Each object counts its references. At zero, memory is freed immediately and deterministically (CPython specific). |
| Reference cycles | Objects that reference each other never reach zero. The **generational garbage collector** (`gc`) finds and frees them. |
| `weakref` | A reference that does not increase the count. Used for caches and observer lists that must not keep objects alive. |
| `__del__` | A finaliser with unpredictable timing. Do not rely on it for cleanup. Use context managers. |
| `__slots__` | Declares a fixed attribute set. There is no per-instance `__dict__`, which saves memory for millions of small objects. The trade-off is less flexibility. |
| Memory leaks in practice | Unbounded caches or lists, global registries, closures capturing big objects, and unclosed resources. Tools: `tracemalloc`, `objgraph`. |

### A12.2 Descriptors, `__init_subclass__` and metaclasses

```python
class Positive:
    """A descriptor: controls attribute access on the owning class."""

    def __set_name__(self, owner, name):
        self.private = "_" + name

    def __get__(self, obj, objtype=None):
        if obj is None:
            return self
        return getattr(obj, self.private)

    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError("must be positive")
        setattr(obj, self.private, value)


class Deployment:
    replicas = Positive()

    def __init__(self, replicas):
        self.replicas = replicas            # goes through Positive.__set__


class Plugin:
    registry = {}

    def __init_subclass__(cls, **kwargs):   # runs whenever a subclass is defined
        super().__init_subclass__(**kwargs)
        Plugin.registry[cls.__name__.lower()] = cls


class S3Backend(Plugin):
    pass


class GcsBackend(Plugin):
    pass


Dyn = type("Dyn", (), {"greet": lambda self: "hi"})        # a class is created by a metaclass: type
print(Deployment(3).replicas, sorted(Plugin.registry), Dyn().greet())
# 3 ['gcsbackend', 's3backend'] hi
try:
    Deployment(0)
except ValueError as exc:
    print("rejected:", exc)
```

| Concept | Technical explanation |
|---|---|
| Descriptor | An object with `__get__`, `__set__` or `__delete__` defined on a **class**. It is the mechanism behind `property`, methods, `classmethod` and `staticmethod`. |
| `__set_name__` | Called at class creation with the attribute name, so descriptors can store per-instance data under the right key. |
| `__init_subclass__` | A simple hook that runs for every subclass. It is the modern way to build plugin registries and validate subclasses, and it replaces most metaclass uses. |
| Metaclass | The class of a class (`type` by default). It customises class creation. Powerful but rarely needed: prefer decorators or `__init_subclass__`. |
| `type(name, bases, dict)` | Creates a class dynamically. |
| `__new__` vs `__init__` | `__new__` **creates** the instance (needed for immutable types and singletons). `__init__` **initialises** it. |

### A12.3 Gotchas that interviewers love

```python
# 1. Late-binding closures
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])                 # [2, 2, 2]   all see the final i
funcs = [lambda i=i: i for i in range(3)]   # bind the current value as a default
print([f() for f in funcs])                 # [0, 1, 2]

# 2. += on a list inside a tuple: mutates, then raises
t = ([1],)
try:
    t[0] += [2]
except TypeError as exc:
    print("TypeError:", exc)
print(t)                                    # ([1, 2],)

# 3. Modifying a dict or list while iterating
d = {"a": 1, "b": 2}
try:
    for k in d:
        del d[k]
except RuntimeError as exc:
    print("RuntimeError:", exc)             # dictionary changed size during iteration
d = {"a": 1, "b": 2}
for k in list(d):                           # iterate over a snapshot
    del d[k]
print(d)                                    # {}

# 4. is vs ==
print([1] == [1], [1] is [1])               # True False
print(None is None)                         # True   (identity is right for None)

# 5. Truthiness trap
count = 0
print(count or 10, count if count is not None else 10)    # 10 0

# 6. Integer caching is an implementation detail
a = int("1000")
b = int("1000")
print(a == b, a is b)                       # True False  (never compare numbers with 'is')

# 7. Floating point
print(round(2.675, 2), 0.1 * 3)             # 2.67 0.30000000000000004

# 8. String concatenation in a loop vs join
parts = [str(i) for i in range(5)]
print("".join(parts))                       # 01234   (O(n); += in a loop can be O(n^2))
```

| Gotcha | Why it happens | Remedy |
|---|---|---|
| Late-binding closures | The closure captures the **variable**, not its value at creation time. | Bind with a default argument (`i=i`) or `functools.partial`. |
| `t[0] += [2]` on a tuple | `+=` on a list mutates it in place, then tries to rebind the tuple slot, which fails. | Do not mutate through immutable containers. |
| Mutating while iterating | The container's internal state changes under the iterator. | Iterate over a copy (`list(d)`) or build a new container. |
| `is` vs `==` | Identity versus value. | Use `==` for values and `is` for `None` and sentinels. |
| `x or default` | Replaces **any** falsy value, including `0` and `""`. | Test `is None` when falsy values are valid. |
| Mutable default arguments | Defaults are created once (see A4.2). | Use `None` plus creation inside the function. |
| Shared nested lists `[[0]*3]*2` | Repeats references. | List comprehension. |
| Float equality | Binary floating point cannot represent most decimals exactly. | `math.isclose`, `Decimal`, or integers (cents). |
| Catching `Exception` too broadly | Hides real bugs. | Catch specific exceptions. |
| Global state and import-time side effects | Hard to test, order-dependent. | Pass dependencies in, and keep module top level free of work. |

### A12.4 Looking under the hood

```python
import dis
import timeit


def add(a, b):
    return a + b


dis.dis(add)                                           # bytecode instructions
print(timeit.timeit("[i*i for i in range(100)]", number=2000) > 0)
print(timeit.timeit("list(map(lambda i: i*i, range(100)))", number=2000) > 0)
```

| Tool | Use |
|---|---|
| `dis` | Shows bytecode. Useful for understanding performance and semantics. |
| `timeit` | Reliable micro-benchmarks. It disables GC and repeats runs. |
| `cProfile` / `pstats` | Finds the functions where time goes (`python -m cProfile -s cumtime script.py`). |
| `tracemalloc` | Tracks allocations to find memory growth. |
| `sys.getsizeof` | Shallow size of one object (not the objects it references). |

---

# Part B: Python for SRE, Platform and DevOps

## B1. Plan before you write

In a product-based company, the code you write is run by other people, on a schedule, at 3 a.m., against production. Planning separates a script that works on your laptop from a tool people trust.

### B1.1 Decide what you are building

| Kind | Characteristics | Typical structure |
|---|---|---|
| **One-off script** | Run once, by you, then thrown away | One file, a few functions |
| **Automation tool / CLI** | Run by many people or by CI, must be predictable | A package with `main()`, arguments, exit codes, tests |
| **Long-running service** | Daemon, exporter, webhook, controller | Startup and shutdown handling, health endpoint, metrics, structured logs |
| **Library** | Imported by other code | Stable public API, type hints, docs, semantic versioning |

Choose the **smallest** kind that solves the problem, but write it as if it will be promoted. Throwaway scripts become critical tools surprisingly often.

### B1.2 The planning checklist (also the questions to ask in an interview)

| Question | Why it matters | Example answer |
|---|---|---|
| **Inputs**: what, how big, what format, how trustworthy? | Decides streaming vs loading into memory, and how much validation is needed | "Access logs up to 20 GB, text, may contain garbage lines" |
| **Outputs**: for humans, machines or both? | Decides text vs JSON, and what goes to stdout vs stderr | "Table for humans, JSON for CI" |
| **Contract**: arguments, environment, exit codes | Other tools and pipelines depend on it | "0 ok, 1 threshold exceeded, 2 bad usage" |
| **Failure modes**: what can go wrong? | Decides exceptions, retries, timeouts | "File missing, malformed lines, API 429 and 500, network hang" |
| **Idempotency**: is it safe to run twice? | Needed for retries and schedulers | "Read-only, so yes" or "Check state before changing it" |
| **Scale**: rows, requests, time budget | Decides algorithm and concurrency model | "1 million lines per minute, single pass" |
| **Observability**: how will I know it worked? | Logs, metrics, exit status | "Counts at INFO, errors at ERROR, non-zero exit on failure" |
| **Security**: secrets, permissions, untrusted input | Avoid injection and leaks | "Token from environment, never logged, no `shell=True`" |
| **Testing**: how do I prove it works? | Shapes code into small pure functions | "Parser is pure, unit-tested with sample lines" |
| **Delivery**: how does it reach users? | Packaging, container, CI | "Installable package, Docker image, run by cron or CI" |

### B1.3 Design principle: separate the layers

```text
 [ input ]  →  [ parse / validate ]  →  [ business logic ]  →  [ output ]
 files, HTTP     pure functions          pure functions         print, JSON, exit code
 (side effects)  (easy to test)          (easy to test)         (side effects)
```

| Principle | Reason |
|---|---|
| Pure functions (same input gives same output, no side effects) | Trivial to test and reason about |
| Side effects (network, disk, clock, randomness) at the **edges**, passed in as arguments | Makes mocking and testing easy (for example, pass `sleep=` or a `client`) |
| `main()` only wires pieces together | Logic stays importable and testable |
| stdout for results, stderr for logs and diagnostics | Lets users pipe output (`tool \| jq`) without noise |
| Fail fast on bad input, translate errors **once** at the edge | One place decides exit codes and messages |

### B1.4 A one-page design template

```text
Tool:          logstat
Purpose:       Summarise an access log and fail CI when the 5xx rate is too high
Inputs:        log file path, or stdin
Outputs:       text or JSON summary on stdout; diagnostics on stderr
Exit codes:    0 ok, 1 error-rate threshold exceeded, 2 bad usage / unreadable input
Failure modes: unreadable file, malformed lines (skip and count), huge files (stream)
Modules:       parser.py (one line), stats.py (aggregate), cli.py (args and wiring)
Dependencies:  none (standard library only)
Tests:         parser edge cases, stats maths, CLI exit codes
Delivery:      pip-installable package, Docker image
```

---

## B2. Build a real CLI tool: `logstat`

We build a tool that reads a web server access log (combined format), summarises it, and can fail a CI job when the 5xx rate is too high. Each file starts with a comment giving its path.

```text
logstat/
├── pyproject.toml
├── src/logstat/
│   ├── __init__.py
│   ├── __main__.py
│   ├── parser.py        # parse ONE line (pure)
│   ├── stats.py         # aggregate lines (pure, streaming)
│   └── cli.py           # arguments, wiring, exit codes
└── tests/
    ├── test_parser.py
    ├── test_stats.py
    └── test_cli.py
```

### B2.1 `parser.py`: one line in, one record out

```python
# src/logstat/parser.py
"""Parse one line of an nginx/Apache combined-format access log."""
from __future__ import annotations

import re
from dataclasses import dataclass

_LOG_RE = re.compile(
    r'^(?P<ip>\S+) \S+ \S+ \[(?P<ts>[^\]]+)\] '
    r'"(?P<method>[A-Z]+) (?P<path>\S+) [^"]*" '
    r'(?P<status>\d{3}) (?P<size>\d+|-)'
)


@dataclass(frozen=True, slots=True)
class LogEntry:
    ip: str
    timestamp: str
    method: str
    path: str
    status: int
    size: int


def parse_line(line: str) -> LogEntry | None:
    """Return a LogEntry, or None if the line is not a valid access-log line."""
    match = _LOG_RE.match(line)
    if match is None:
        return None
    size = match["size"]
    return LogEntry(
        ip=match["ip"],
        timestamp=match["ts"],
        method=match["method"],
        path=match["path"],
        status=int(match["status"]),
        size=0 if size == "-" else int(size),
    )
```

| Part | Technical explanation |
|---|---|
| Module docstring and `from __future__ import annotations` | Documentation, and annotations such as `LogEntry \| None` that work consistently across versions. |
| `re.compile(...)` at module level | The regex is compiled **once** at import, not on every line. Compilation is the expensive part. |
| Raw strings `r'...'` | Backslashes reach the regex engine unchanged. Adjacent string literals are concatenated, which lets us split the pattern across lines. |
| Named groups `(?P<ip>...)` | Self-documenting and accessed as `match["ip"]`. Better than numbered groups. |
| `\S+`, `[^\]]+`, `\d{3}` | Non-whitespace run, "anything except `]`", exactly three digits. Specific patterns avoid slow, ambiguous matching. |
| `^` and `.match` | Anchor at the start of the line. `.match` only tries from position 0. |
| `@dataclass(frozen=True, slots=True)` | An immutable, memory-light record, one per log line. For millions of entries `slots` matters. |
| Return `None` for bad lines | Malformed lines are **expected** in real logs. Returning `None` lets the caller count and skip them without exceptions. |
| `0 if size == "-" else int(size)` | The log uses `-` for "no body". Normalise at the boundary so the rest of the code sees an `int`. |
| Pure function | No I/O, no globals mutated. It can be tested with a string literal. |

### B2.2 `stats.py`: streaming aggregation

```python
# src/logstat/stats.py
"""Aggregate access-log lines into a summary, in a single streaming pass."""
from __future__ import annotations

from collections import Counter
from collections.abc import Iterable
from dataclasses import dataclass, field

from .parser import parse_line


@dataclass
class Summary:
    total: int = 0
    skipped: int = 0
    errors_5xx: int = 0
    bytes_sent: int = 0
    status_counts: Counter[int] = field(default_factory=Counter)
    ip_counts: Counter[str] = field(default_factory=Counter)

    @property
    def error_rate(self) -> float:
        return self.errors_5xx / self.total if self.total else 0.0


def summarize(lines: Iterable[str]) -> Summary:
    summary = Summary()
    for line in lines:
        entry = parse_line(line)
        if entry is None:
            if line.strip():                 # blank lines are not worth counting
                summary.skipped += 1
            continue
        summary.total += 1
        summary.bytes_sent += entry.size
        summary.status_counts[entry.status] += 1
        summary.ip_counts[entry.ip] += 1
        if 500 <= entry.status <= 599:
            summary.errors_5xx += 1
    return summary
```

| Part | Technical explanation |
|---|---|
| `lines: Iterable[str]` | Accepts **any** iterable: an open file, `sys.stdin`, a list in a test, a generator. This is what makes it flexible and testable. |
| Single pass, O(1) memory per line | Counters grow with the number of *distinct* statuses and IPs, not with file size. The file is never fully loaded. |
| `@dataclass` with `field(default_factory=Counter)` | Each `Summary` gets its **own** `Counter`. A shared default would be the mutable-default bug. |
| `@property error_rate` | Derived value computed on demand, never stale. |
| `... if self.total else 0.0` | Guards against **division by zero** for an empty log. |
| `if line.strip()` | Skip empty lines silently, but count genuinely malformed ones. A rising `skipped` number is a useful signal. |
| `500 <= status <= 599` | Chained comparison. Clear and exact. |

### B2.3 `cli.py`: arguments, wiring, exit codes

```python
# src/logstat/cli.py
"""Command-line interface: parse arguments, wire the pieces, return an exit code."""
from __future__ import annotations

import argparse
import json
import logging
import sys
from collections.abc import Sequence
from pathlib import Path

from . import __version__
from .stats import Summary, summarize

log = logging.getLogger(__name__)

EXIT_OK = 0
EXIT_THRESHOLD = 1
EXIT_USAGE = 2


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(prog="logstat", description="Summarise a web access log.")
    parser.add_argument("logfile", nargs="?", type=Path,
                        help="log file to read (default: standard input)")
    parser.add_argument("--top", type=int, default=5, metavar="N",
                        help="show the top N client IPs (default: %(default)s)")
    parser.add_argument("--max-error-rate", type=float, metavar="RATE",
                        help="exit with status 1 if the 5xx rate (0 to 1) is above RATE")
    parser.add_argument("--format", choices=("text", "json"), default="text")
    parser.add_argument("-v", "--verbose", action="count", default=0,
                        help="-v for info, -vv for debug logging (on stderr)")
    parser.add_argument("--version", action="version", version=f"%(prog)s {__version__}")
    return parser


def render(summary: Summary, top: int, fmt: str) -> str:
    if fmt == "json":
        return json.dumps(
            {
                "total": summary.total,
                "skipped": summary.skipped,
                "error_rate": round(summary.error_rate, 6),
                "bytes_sent": summary.bytes_sent,
                "status_counts": {str(k): v for k, v in sorted(summary.status_counts.items())},
                "top_clients": [
                    {"ip": ip, "requests": n} for ip, n in summary.ip_counts.most_common(top)
                ],
            },
            indent=2,
        )
    lines = [
        f"requests : {summary.total}",
        f"skipped  : {summary.skipped}",
        f"5xx rate : {summary.error_rate:.2%}",
        f"bytes    : {summary.bytes_sent:,}",
        "status codes:",
    ]
    lines += [f"  {code}: {n}" for code, n in sorted(summary.status_counts.items())]
    lines.append(f"top {top} clients:")
    lines += [f"  {ip}: {n}" for ip, n in summary.ip_counts.most_common(top)]
    return "\n".join(lines)


def configure_logging(verbosity: int) -> None:
    level = logging.WARNING - 10 * min(verbosity, 2)       # 0: WARNING, 1: INFO, 2: DEBUG
    logging.basicConfig(
        level=level,
        format="%(asctime)s %(levelname)s %(name)s: %(message)s",
        stream=sys.stderr,
    )


def main(argv: Sequence[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    configure_logging(args.verbose)

    try:
        if args.logfile is None:
            summary = summarize(sys.stdin)
        else:
            with args.logfile.open(encoding="utf-8", errors="replace") as fh:
                summary = summarize(fh)
    except OSError as exc:
        log.error("cannot read input: %s", exc)
        return EXIT_USAGE

    log.info("parsed %d lines, skipped %d", summary.total, summary.skipped)
    print(render(summary, args.top, args.format))

    if args.max_error_rate is not None and summary.error_rate > args.max_error_rate:
        log.error("5xx rate %.2f%% exceeds limit %.2f%%",
                  summary.error_rate * 100, args.max_error_rate * 100)
        return EXIT_THRESHOLD
    return EXIT_OK
```

```python
# src/logstat/__init__.py
"""logstat: summarise web server access logs."""

__version__ = "0.1.0"
```

```python
# src/logstat/__main__.py
from .cli import main

raise SystemExit(main())
```

| Part | Technical explanation |
|---|---|
| `main(argv=None) -> int` | **Takes arguments and returns an exit code**, instead of reading `sys.argv` and calling `sys.exit` deep inside. Tests call `main(["file.log"])` directly. `argv=None` makes argparse use `sys.argv[1:]`. |
| `build_parser()` as a function | Keeps the parser testable and avoids work at import time. |
| `nargs="?"` and `type=Path` | Optional positional argument, converted to a `Path` automatically. `None` means "use stdin", which supports `cat log \| logstat`. |
| `%(default)s` | argparse substitutes the default value into the help text. |
| `choices=(...)` | argparse rejects other values with a clear message and exit code 2. |
| `action="count"` for `-v` | `-v` gives 1, `-vv` gives 2: the standard verbosity convention. |
| `action="version"` | Provides `--version` for free. Always provide it. |
| `render` separated from `main` | **Presentation is isolated**: easy to unit-test and to add formats. |
| `round(..., 6)` and `sort` | Deterministic, diff-friendly JSON. |
| `configure_logging` called **only in `main`** | Libraries must not configure logging. Only the application entry point does. Logs go to **stderr**, results to **stdout**. |
| `logging.WARNING - 10 * min(v, 2)` | Maps the verbosity count to a level (30, 20, 10). |
| `errors="replace"` | Bad bytes in a log do not crash the tool. |
| `except OSError` | The base class of `FileNotFoundError`, `PermissionError`, `IsADirectoryError`. We translate it **once** at the edge to a clean message and exit code 2. |
| `log.error("... %s", exc)` | Lazy `%` formatting is the logging idiom. |
| `EXIT_*` constants | A documented exit-code contract. CI can act on code 1 versus 2. |
| `__main__.py` | Enables `python -m logstat`. `raise SystemExit(main())` turns the return value into the process exit status. |

### B2.4 `pyproject.toml`

```toml
# pyproject.toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "logstat"
version = "0.1.0"
description = "Summarise web server access logs"
requires-python = ">=3.10"
dependencies = []

[project.optional-dependencies]
dev = ["pytest>=8", "pytest-cov", "ruff", "mypy"]

[project.scripts]
logstat = "logstat.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ruff]
line-length = 100

[tool.mypy]
strict = true
```

| Section | Technical explanation |
|---|---|
| `[build-system]` | Tells `pip` how to build the package (PEP 517). |
| `[project]` | Standard metadata. `requires-python` stops installation on unsupported versions. |
| `[project.scripts]` | Creates a `logstat` command that calls `logstat.cli:main`. The function's return value becomes the exit code. |
| `optional-dependencies.dev` | Install with `pip install -e ".[dev]"` for test and lint tools. |
| `[tool.*]` | One file holds the configuration for pytest, ruff and mypy. |

### B2.5 Run it

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\Activate.ps1
pip install -e ".[dev]"

logstat access.log --top 3
logstat access.log --format json | jq .error_rate
cat access.log | logstat --max-error-rate 0.01        # stdin; exit 1 above 1% errors
echo $?                                               # the exit code (Windows: $LASTEXITCODE)
logstat missing.log; echo $?                          # 2
```

---

## B3. Production behaviour: config, logging, retries, shutdown

### B3.1 Configuration: environment, defaults and secrets

```python
import os
from dataclasses import dataclass, field


class ConfigError(Exception):
    """Raised when configuration is missing or invalid."""


@dataclass(frozen=True)
class Settings:
    api_url: str
    token: str = field(repr=False)          # never appears in repr() or logs
    timeout: float = 10.0
    dry_run: bool = False

    @classmethod
    def from_env(cls, env=None) -> "Settings":
        env = os.environ if env is None else env      # injectable for tests
        try:
            api_url = env["APP_API_URL"]
            token = env["APP_TOKEN"]
        except KeyError as exc:
            raise ConfigError(f"missing required environment variable: {exc.args[0]}") from None
        try:
            timeout = float(env.get("APP_TIMEOUT", "10"))
        except ValueError:
            raise ConfigError("APP_TIMEOUT must be a number") from None
        dry_run = env.get("APP_DRY_RUN", "").lower() in {"1", "true", "yes"}
        return cls(api_url, token, timeout, dry_run)


settings = Settings.from_env({"APP_API_URL": "https://api.example.com", "APP_TOKEN": "s3cr3t"})
print(settings)          # Settings(api_url='https://api.example.com', timeout=10.0, dry_run=False)
try:
    Settings.from_env({})
except ConfigError as exc:
    print("config error:", exc)               # config error: missing required environment variable: APP_API_URL
```

| Practice | Technical explanation |
|---|---|
| Precedence | Typical order, highest first: command-line flags, environment variables, config file, built-in defaults. |
| Environment variables | The standard way to configure containers (12-factor). They are always **strings**, so parse booleans and numbers explicitly. `bool("false")` is `True`! |
| `field(repr=False)` | Keeps secrets out of `repr`, tracebacks and accidental `print(settings)`. |
| `env=None` parameter | **Dependency injection** of the environment. Tests pass a dict instead of touching `os.environ`. |
| Validate at startup, **fail fast** | A clear `ConfigError` at start is far better than a `KeyError` 20 minutes in. |
| `from None` | Hides the low-level `KeyError` and shows a friendly message. |
| Secrets | Never in code, Git, command-line arguments (visible in `ps`) or logs. Use environment variables injected from a secret manager, mounted files, or a cloud identity. Use `getpass.getpass()` for interactive input. |
| Never `eval` configuration | Use `json`, `tomllib`, or `yaml.safe_load`. |

### B3.2 Logging properly

```python
import json
import logging
import sys
from datetime import datetime, timezone


class JsonFormatter(logging.Formatter):
    """One JSON object per line: easy for Loki, ELK, CloudWatch and Datadog to parse."""

    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": datetime.fromtimestamp(record.created, tz=timezone.utc).isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        }
        payload.update(getattr(record, "fields", {}))      # structured context
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload)


handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())
log = logging.getLogger("deployer")
log.setLevel(logging.INFO)
log.addHandler(handler)
log.propagate = False

log.info("deploy started", extra={"fields": {"service": "api", "version": "1.4.2"}})
try:
    1 / 0
except ZeroDivisionError:
    log.exception("deploy failed", extra={"fields": {"service": "api"}})
log.debug("not shown: below INFO")
```

| Concept | Technical explanation |
|---|---|
| Four parts | **Logger** (named, hierarchical, `getLogger(__name__)`), **level** (DEBUG, INFO, WARNING, ERROR, CRITICAL), **handler** (where it goes), **formatter** (how it looks). |
| Hierarchy | A logger named `a.b` propagates records to `a` and the root logger. Configure handlers on the root (or app) logger, and let libraries just create loggers. |
| Libraries never configure | A library calls `logging.getLogger(__name__)` only. The application configures handlers once in `main()`. |
| `print` vs `logging` | `print` is for program **output** (stdout). Logging is for diagnostics (stderr or a log pipeline). |
| Structured (JSON) logs | Machine-parseable fields (`service`, `request_id`) are searchable and aggregatable, far better than regexes over free text. |
| `extra={...}` | Adds attributes to the `LogRecord`, which the formatter can read. |
| `log.exception(...)` | ERROR level plus the traceback. Use it in `except` blocks. |
| Lazy arguments `log.info("x %s", v)` | Formatting happens only if the record is emitted. |
| Levels in production | INFO normally, DEBUG on demand (a flag or environment variable). Never log secrets, tokens or full request bodies with personal data. |
| `propagate = False` | Prevents duplicate output when a parent logger also has a handler. |
| Correlation | Add a request or trace ID to every record (`contextvars` plus a `logging.Filter`) so one request can be followed across services. |

### B3.3 Retries with exponential backoff and jitter

```python
import logging
import random
import time
from collections.abc import Callable
from typing import TypeVar

log = logging.getLogger(__name__)
T = TypeVar("T")


def retry_call(
    func: Callable[[], T],
    *,
    attempts: int = 5,
    base_delay: float = 0.5,
    max_delay: float = 30.0,
    deadline: float | None = None,
    retry_on: tuple[type[BaseException], ...] = (ConnectionError, TimeoutError),
    sleep: Callable[[float], None] = time.sleep,
) -> T:
    """Call func(); retry transient failures with exponential backoff and full jitter."""
    start = time.monotonic()
    for attempt in range(1, attempts + 1):
        try:
            return func()
        except retry_on as exc:
            if attempt == attempts:
                raise
            ceiling = min(max_delay, base_delay * 2 ** (attempt - 1))
            delay = random.uniform(0, ceiling)                  # full jitter
            if deadline is not None and time.monotonic() - start + delay > deadline:
                raise                                           # would exceed the time budget
            log.warning("attempt %d/%d failed (%s); retry in %.2fs", attempt, attempts, exc, delay)
            sleep(delay)
    raise AssertionError("unreachable")


calls = {"n": 0}


def flaky_call() -> str:
    calls["n"] += 1
    if calls["n"] < 3:
        raise ConnectionError("connection reset")
    return "payload"


recorded: list[float] = []
print(retry_call(flaky_call, sleep=recorded.append), len(recorded), all(d <= 1.0 for d in recorded))
# payload 2 True      (two retries; delays are bounded by 0.5 s then 1.0 s)
```

| Concept | Technical explanation |
|---|---|
| Why retry | Networks and APIs fail transiently (timeouts, 429, 502, 503). Retrying turns most blips into non-events. |
| **Exponential backoff** | The delay ceiling doubles each attempt (0.5, 1, 2, 4 ...), up to `max_delay`. It gives a struggling service time to recover. |
| **Jitter** | A random delay within the ceiling ("full jitter") prevents the **thundering herd**, where thousands of clients retry in lock-step and re-overload the service. |
| Retry only what is retryable | `retry_on` is an explicit tuple. Retrying a 400 or a bug is useless. Retry only 429, 5xx, timeouts and connection errors. |
| **Idempotency** | Only retry operations that are safe to repeat (GET, PUT, "ensure X exists"). For a non-idempotent POST, use an idempotency key, or do not retry. |
| `deadline` | An overall time budget. Retrying must not exceed it, or callers hang forever. |
| `time.monotonic()` | A clock that never goes backwards. Use it for elapsed time, not `time.time()`. |
| `sleep=` parameter | **Injected dependency**: tests pass a fake and run instantly. |
| Re-raise the last error | After the final attempt, `raise` preserves the original exception and traceback. |
| Libraries | `tenacity` and `urllib3.util.Retry` provide these features, with more options. Know how to write the loop yourself. |

### B3.4 Graceful shutdown (containers and Kubernetes)

```python
import signal
import threading
import time

stop = threading.Event()


def handle_signal(signum, frame):
    print(f"received {signal.Signals(signum).name}, finishing current work...")
    stop.set()                           # only set a flag inside a handler


signal.signal(signal.SIGTERM, handle_signal)     # sent by Kubernetes and systemd
signal.signal(signal.SIGINT, handle_signal)      # Ctrl+C

iterations = 0
while not stop.is_set():
    iterations += 1
    if iterations == 3:
        signal.raise_signal(signal.SIGTERM)      # simulate the orchestrator stopping us
    stop.wait(timeout=0.05)                      # interruptible sleep, instead of time.sleep
print("clean shutdown after", iterations, "iterations")
```

| Concept | Technical explanation |
|---|---|
| Why it matters | Kubernetes sends **SIGTERM**, waits `terminationGracePeriodSeconds` (default 30 s), then sends SIGKILL. A service that ignores SIGTERM drops in-flight work. |
| `signal.signal` | Registers a handler. Handlers run in the **main thread** between bytecode instructions. |
| Keep the handler tiny | Set a flag (`Event`). Do the real cleanup in the main loop, not in the handler. |
| `Event.wait(timeout)` | A sleep that **wakes immediately** when the flag is set. A bare `time.sleep(30)` would delay shutdown by 30 seconds. |
| After the loop | Stop accepting work, finish or checkpoint in-flight work, flush buffers, close connections, then exit with code 0. |
| Also | Handle `SIGHUP` for config reload if needed. In containers make Python PID 1 handle signals, or use `tini`. |

### B3.5 Idempotent, safe automation

```python
def ensure_tag(resource: dict, key: str, value: str, *, dry_run: bool = False) -> bool:
    """Make the desired state true. Safe to run many times. Returns True if it changed anything."""
    tags = resource.setdefault("tags", {})
    if tags.get(key) == value:
        return False                                   # already correct: do nothing
    if dry_run:
        print(f"[dry-run] would set {key}={value} on {resource['id']}")
        return True
    tags[key] = value
    return True


instance = {"id": "i-0abc", "tags": {"env": "dev"}}
print(ensure_tag(instance, "env", "prod", dry_run=True), instance["tags"])   # True {'env': 'dev'}
print(ensure_tag(instance, "env", "prod"), instance["tags"])                 # True {'env': 'prod'}
print(ensure_tag(instance, "env", "prod"))                                   # False  (second run: no-op)
```

| Principle | Technical explanation |
|---|---|
| **Desired state, not actions** | "Ensure tag X is Y" is safe to repeat. "Add a tag" may duplicate. This is the core idea behind Terraform, Kubernetes and Ansible. |
| Check, then act | Read current state, compare, change only if different. Return whether anything changed. |
| `--dry-run` | Print what **would** happen. Make it the default for destructive tools, and require an explicit flag to apply. |
| Blast radius | Limit scope (a namespace, a tag filter, a batch size) and require confirmation for deletes. |
| Pagination, rate limits and partial failure | Handle all pages, respect throttling, and continue past one failing item while reporting it at the end. |
| Time | Use timezone-aware UTC (`datetime.now(timezone.utc)`). Store and compare in UTC, convert only for display. |

---

## B4. Talking to systems: subprocess, HTTP, AWS, Kubernetes, metrics

### B4.1 Running commands safely with `subprocess`

```python
import subprocess
import sys

# Safe form: a list of arguments, no shell
result = subprocess.run(
    [sys.executable, "-c", "print('hello from child')"],
    capture_output=True,
    text=True,
    timeout=10,
    check=True,
)
print(result.stdout.strip(), result.returncode)             # hello from child 0

# Failure handling
try:
    subprocess.run([sys.executable, "-c", "import sys; sys.exit(3)"], check=True, timeout=10)
except subprocess.CalledProcessError as exc:
    print("failed with code", exc.returncode)               # failed with code 3

try:
    subprocess.run([sys.executable, "-c", "import time; time.sleep(5)"], timeout=0.2)
except subprocess.TimeoutExpired:
    print("timed out and the child was killed")

# Streaming output of a long process, line by line
with subprocess.Popen(
    [sys.executable, "-c", "print('a'); print('b')"],
    stdout=subprocess.PIPE, text=True,
) as proc:
    for line in proc.stdout:
        print("child says:", line.strip())
print("exit code:", proc.returncode)                        # exit code: 0
```

| Option | Technical explanation |
|---|---|
| **List of arguments, never `shell=True` with user input** | With a list, arguments reach the program verbatim, so there is **no shell injection** (`; rm -rf /`). `shell=True` interprets the string with the shell. If you truly need it, escape with `shlex.quote`. |
| `capture_output=True` | Captures stdout and stderr (`result.stdout`, `result.stderr`). |
| `text=True` | Decodes bytes to `str` (use `encoding=` to choose). |
| `check=True` | Raises `CalledProcessError` on a non-zero exit code. Otherwise failures pass silently. |
| `timeout=` | Always set one. On timeout the child is killed and `TimeoutExpired` is raised. |
| `Popen` | For streaming and interactive control. Use it as a context manager so the process is reaped. Avoid reading both pipes sequentially, which can deadlock. Use `communicate()` or threads. |
| `env=` and `cwd=` | Pass a controlled environment and working directory explicitly. |
| `sys.executable` | The path to the current interpreter, so child Python processes use the same environment. |
| Prefer libraries | If a Python SDK exists (boto3, kubernetes, docker), use it instead of parsing the output of a CLI. |

### B4.2 HTTP clients: timeouts, retries, errors

```python
from collections.abc import Iterator
from typing import Any

import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry


def make_session(token: str) -> requests.Session:
    retry = Retry(
        total=5,
        backoff_factor=0.5,                                   # 0.5s, 1s, 2s ...
        status_forcelist=(429, 500, 502, 503, 504),
        allowed_methods=frozenset({"GET", "HEAD", "PUT", "DELETE"}),   # idempotent methods only
        respect_retry_after_header=True,
    )
    session = requests.Session()
    session.mount("https://", HTTPAdapter(max_retries=retry, pool_maxsize=20))
    session.headers.update({"Authorization": f"Bearer {token}", "Accept": "application/json"})
    return session


def list_all(session: requests.Session, url: str, timeout: float = 10.0) -> Iterator[Any]:
    """Generator over a paginated API: yields items one at a time."""
    params = {"page": 1, "per_page": 100}
    while True:
        resp = session.get(url, params=params, timeout=timeout)    # ALWAYS set a timeout
        resp.raise_for_status()                                    # 4xx/5xx become exceptions
        items = resp.json()
        if not items:
            return
        yield from items
        params["page"] += 1
```

| Concept | Technical explanation |
|---|---|
| **`timeout=` is mandatory** | `requests` has **no default timeout**. A call can hang forever and stall a whole pipeline. Use `(connect, read)` tuples when needed. |
| `Session` | Reuses TCP and TLS connections (connection pooling), and shares headers. Much faster than separate `requests.get` calls. |
| `Retry` + `HTTPAdapter` | Transport-level retries with backoff. `status_forcelist` selects retryable statuses. `allowed_methods` restricts retries to idempotent verbs (do **not** retry POST blindly). |
| `respect_retry_after_header` | Honours the server's `Retry-After` on 429 and 503. |
| `raise_for_status()` | Turns HTTP errors into `requests.HTTPError`. Without it, a 500 looks like success. |
| Generator for pagination | The caller iterates items without knowing about pages, and memory stays flat. |
| `resp.json()` | Parses the body. It can raise `JSONDecodeError`, so handle unexpected bodies. |
| Exceptions to catch | `requests.exceptions.Timeout`, `ConnectionError`, `HTTPError`, all subclasses of `RequestException`. |
| TLS | Never set `verify=False` in production. Fix the CA bundle instead. |
| Async alternative | `httpx.AsyncClient` with `asyncio` and a `Semaphore` for thousands of requests. |

### B4.3 A runnable concurrent health checker (standard library only)

```python
import json
import threading
import time
import urllib.error
import urllib.request
from concurrent.futures import ThreadPoolExecutor
from http.server import BaseHTTPRequestHandler, HTTPServer


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/healthy":
            code, body = 200, b'{"status": "ok"}'
        elif self.path == "/slow":
            time.sleep(1)
            code, body = 200, b"{}"
        else:
            code, body = 503, b'{"status": "down"}'
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, *args):          # silence request logging
        pass


def check(url: str, timeout: float = 0.3) -> dict:
    start = time.perf_counter()
    try:
        with urllib.request.urlopen(url, timeout=timeout) as resp:
            status = resp.status
    except urllib.error.HTTPError as exc:           # server answered with 4xx/5xx
        status = exc.code
    except (urllib.error.URLError, TimeoutError) as exc:   # network error or timeout
        return {"url": url, "ok": False, "error": type(exc).__name__}
    ms = round((time.perf_counter() - start) * 1000)
    return {"url": url, "ok": 200 <= status < 300, "status": status, "ms_under_300": ms < 300}


server = HTTPServer(("127.0.0.1", 0), Handler)      # port 0: the OS picks a free port
threading.Thread(target=server.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{server.server_port}"

urls = [f"{base}/healthy", f"{base}/down", f"{base}/slow"]
with ThreadPoolExecutor(max_workers=len(urls)) as pool:
    for result in pool.map(check, urls):            # results in input order
        print(json.dumps(result, sort_keys=True))
server.shutdown()
```

| Part | Technical explanation |
|---|---|
| Local test server | `HTTPServer` on port `0` picks a free port. Running it in a daemon thread gives a self-contained demo and a pattern for integration tests. |
| `check()` | A small, pure-ish function: one URL in, one result dict out. Returns data instead of printing, so callers decide what to do. |
| Three outcome classes | A good response, an HTTP error (the server answered, such as 503), and a network error or timeout (no answer). Distinguishing them matters for alerting. |
| `HTTPError` is also a response | `urllib` raises `HTTPError` for 4xx and 5xx, and it carries the status code. It must be caught **before** its parent `URLError`. |
| `timeout=0.3` | The slow endpoint exceeds it and is reported as an error, not hung. |
| `ThreadPoolExecutor.map` | Checks all URLs concurrently (I/O-bound) and preserves order. Cap `max_workers`. |
| `perf_counter` | Accurate latency measurement. |

### B4.4 AWS with `boto3`

```python
import boto3
from botocore.config import Config
from botocore.exceptions import ClientError

BOTO_CONFIG = Config(
    retries={"max_attempts": 8, "mode": "adaptive"},      # built-in backoff and rate-limit awareness
    connect_timeout=5,
    read_timeout=30,
)


def untagged_instances(session: boto3.Session, required_tag: str = "Owner"):
    """Yield (instance_id, state) for EC2 instances that lack a required tag."""
    ec2 = session.client("ec2", config=BOTO_CONFIG)
    paginator = ec2.get_paginator("describe_instances")           # handles NextToken for you
    for page in paginator.paginate(
        Filters=[{"Name": "instance-state-name", "Values": ["running", "stopped"]}]
    ):
        for reservation in page["Reservations"]:
            for inst in reservation["Instances"]:
                tags = {t["Key"] for t in inst.get("Tags", [])}
                if required_tag not in tags:
                    yield inst["InstanceId"], inst["State"]["Name"]


def tag_instance(ec2, instance_id: str, key: str, value: str, *, dry_run: bool = True) -> None:
    try:
        ec2.create_tags(Resources=[instance_id], Tags=[{"Key": key, "Value": value}], DryRun=dry_run)
    except ClientError as exc:
        code = exc.response["Error"]["Code"]
        if code == "DryRunOperation":                  # means: you WOULD have been allowed
            print(f"[dry-run] would tag {instance_id}")
        elif code in {"InvalidInstanceID.NotFound", "InvalidInstanceID.Malformed"}:
            print(f"skipping {instance_id}: {code}")
        else:
            raise


if __name__ == "__main__":
    session = boto3.Session(profile_name="prod", region_name="ap-south-1")
    sts = session.client("sts")
    print("running as", sts.get_caller_identity()["Arn"])         # always confirm the account first
    ec2 = session.client("ec2", config=BOTO_CONFIG)
    for instance_id, state in untagged_instances(session):
        tag_instance(ec2, instance_id, "Owner", "unassigned", dry_run=True)
```

| Part | Technical explanation |
|---|---|
| `boto3.Session(profile_name=..., region_name=...)` | An explicit session. Credentials come from the default chain (environment variables, shared config, SSO, **IAM role** on EC2/EKS). Never hard-code keys. |
| `Config(retries=..., timeouts)` | botocore retries throttling and 5xx automatically. `adaptive` mode also rate-limits the client. Set timeouts explicitly. |
| `client` vs `resource` | The `client` is a low-level, one-to-one API wrapper (recommended, always up to date). `resource` is a higher-level interface that is in maintenance mode. |
| **Paginators** | Most `describe_*` and `list_*` calls return one page (for example 1000 items). `get_paginator` iterates all pages. Forgetting this is the classic "my script only saw part of the fleet" bug. |
| Generator return | Yields results lazily, so large fleets do not use much memory. |
| `ClientError` | Every AWS service error is a `ClientError`. The machine-readable code is `exc.response["Error"]["Code"]`. Branch on the **code**, not on the message. |
| `DryRun=True` | Many EC2 calls support a dry run. AWS raises `DryRunOperation` if the call would succeed. A safe default for tools. |
| `get_caller_identity` | Prints which account and role you are acting as. Prevents the "I ran it in prod by mistake" incident. |
| Waiters | `ec2.get_waiter("instance_running").wait(InstanceIds=[...])` polls until a state is reached, with built-in timeouts. |
| Cross-account | Use `sts.assume_role`, then create a session from the temporary credentials. |
| Testing | Use `moto` to mock AWS in unit tests, or `botocore.stub.Stubber`. |

### B4.5 Kubernetes with the Python client

```python
from kubernetes import client, config
from kubernetes.client.rest import ApiException


def load_kube() -> None:
    try:
        config.load_incluster_config()          # running inside a pod: uses the service account
    except config.ConfigException:
        config.load_kube_config()               # on a laptop: uses ~/.kube/config


def not_ready_pods(namespace: str | None = None):
    v1 = client.CoreV1Api()
    pods = (v1.list_namespaced_pod(namespace, limit=200) if namespace
            else v1.list_pod_for_all_namespaces(limit=200))
    while True:
        for pod in pods.items:
            ready = any(c.type == "Ready" and c.status == "True"
                        for c in (pod.status.conditions or []))
            if pod.status.phase == "Running" and not ready:
                yield pod.metadata.namespace, pod.metadata.name
        if not pods.metadata._continue:                         # pagination token
            return
        pods = (v1.list_namespaced_pod(namespace, limit=200, _continue=pods.metadata._continue)
                if namespace else
                v1.list_pod_for_all_namespaces(limit=200, _continue=pods.metadata._continue))


def scale(namespace: str, name: str, replicas: int) -> None:
    apps = client.AppsV1Api()
    try:
        apps.patch_namespaced_deployment_scale(
            name, namespace, {"spec": {"replicas": replicas}}
        )
    except ApiException as exc:
        if exc.status == 404:
            raise SystemExit(f"deployment {namespace}/{name} not found") from exc
        raise


if __name__ == "__main__":
    load_kube()
    for ns, pod in not_ready_pods():
        print(f"{ns}/{pod} is running but not ready")
```

| Part | Technical explanation |
|---|---|
| `load_incluster_config` vs `load_kube_config` | One code path for both environments. In a pod, the client reads the mounted service account token and the CA. Locally it uses your kubeconfig. |
| API groups | `CoreV1Api` for pods, services, nodes. `AppsV1Api` for Deployments and StatefulSets. `BatchV1Api` for Jobs. Each object model mirrors the YAML. |
| `status.conditions` may be `None` | Defensive access (`or []`). API objects have many optional fields. |
| `limit` and `_continue` | Server-side **pagination** for large clusters. |
| `ApiException.status` | The HTTP status (403 RBAC, 404 missing, 409 conflict). Branch on it. |
| `patch_*` with a small body | Sends only the change (strategic merge patch). Prefer patch over replace to avoid overwriting concurrent edits. |
| RBAC | The service account needs a Role with exactly the verbs used (`get`, `list`, `patch`). Least privilege. |
| `watch.Watch().stream(...)` | For event-driven code (controllers). Handle disconnects with a resourceVersion and a retry loop. For serious operators use `kopf` or controller-runtime. |

### B4.6 Exposing metrics (Prometheus)

```python
import random
import time

from prometheus_client import Counter, Gauge, Histogram, start_http_server

REQUESTS = Counter("jobs_processed_total", "Jobs processed", ["status"])
QUEUE_DEPTH = Gauge("job_queue_depth", "Jobs waiting in the queue")
LATENCY = Histogram("job_duration_seconds", "Time spent processing a job",
                    buckets=(0.05, 0.1, 0.25, 0.5, 1, 2.5, 5))


def process_one():
    with LATENCY.time():                          # records duration into the histogram
        time.sleep(random.uniform(0.01, 0.3))
    REQUESTS.labels(status="ok").inc()


if __name__ == "__main__":
    start_http_server(9100)                       # serves /metrics
    while True:
        QUEUE_DEPTH.set(random.randint(0, 50))
        process_one()
```

| Metric type | Use |
|---|---|
| `Counter` | A value that only goes up (requests, errors). You graph its **rate**. Name it `*_total`. |
| `Gauge` | A value that goes up and down (queue depth, temperature, in-flight requests). |
| `Histogram` | Distribution of observations (latency) in buckets. It lets Prometheus compute percentiles (`histogram_quantile`). |
| Labels | Dimensions such as `status`. **Keep cardinality low**: never use user IDs, URLs or timestamps as label values, or you will blow up the time-series database. |
| `start_http_server` | Runs a background thread that serves `/metrics` for Prometheus to scrape. |
| SRE tie-in | Instrument the **four golden signals**: latency, traffic, errors, saturation. |

### B4.7 Parsing structured config safely

```python
import json
import tomllib          # standard library in 3.11+
from pathlib import Path

import yaml             # pip install pyyaml


def load_any(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    if path.suffix in {".yaml", ".yml"}:
        data = yaml.safe_load(text)               # safe_load: never yaml.load on untrusted input
    elif path.suffix == ".json":
        data = json.loads(text)
    elif path.suffix == ".toml":
        data = tomllib.loads(text)
    else:
        raise ValueError(f"unsupported config type: {path.suffix}")
    if not isinstance(data, dict):
        raise ValueError("top-level config must be a mapping")
    return data


def validate(cfg: dict) -> list[str]:
    """Return a list of problems instead of failing on the first one."""
    problems = []
    for key in ("name", "replicas"):
        if key not in cfg:
            problems.append(f"missing required key: {key}")
    replicas = cfg.get("replicas")
    if replicas is not None and (not isinstance(replicas, int) or replicas < 1):
        problems.append("replicas must be an integer >= 1")
    return problems
```

| Part | Technical explanation |
|---|---|
| `yaml.safe_load` | `yaml.load` can construct arbitrary Python objects and execute code from a crafted file. **Always** `safe_load`. |
| Validate the shape | External data is untrusted. Check types and required keys, and report **all** problems at once. For complex schemas use `pydantic`, `jsonschema` or `cerberus`. |
| Dispatch on suffix | One loader function for several formats keeps callers simple. |
| `tomllib` | Read-only TOML parser in the standard library from 3.11. |
| YAML gotchas | `NO`, `on`, `yes` parse as booleans in YAML 1.1, and `1.10` becomes a float. Quote values that must stay strings. |

---

## B5. Testing and code quality

### B5.1 Unit tests with `pytest` for `logstat`

```python
# tests/test_parser.py
import pytest

from logstat.parser import parse_line

GOOD = (
    '203.0.113.9 - - [10/Oct/2025:13:55:36 +0000] '
    '"GET /index.html HTTP/1.1" 200 2326 "-" "curl/8.0"'
)


def test_parses_valid_line():
    entry = parse_line(GOOD)
    assert entry is not None
    assert entry.ip == "203.0.113.9"
    assert (entry.method, entry.path, entry.status, entry.size) == ("GET", "/index.html", 200, 2326)


def test_dash_size_becomes_zero():
    entry = parse_line(GOOD.replace("2326", "-"))
    assert entry is not None and entry.size == 0


@pytest.mark.parametrize(
    "line",
    ["", "garbage", '1.2.3.4 - - [x] "GET / HTTP/1.1" 20 5', "1.2.3.4"],
    ids=["empty", "garbage", "short-status", "ip-only"],
)
def test_rejects_malformed_lines(line):
    assert parse_line(line) is None
```

```python
# tests/test_stats.py
import pytest

from logstat.stats import summarize


def line(ip, status, size=100):
    return f'{ip} - - [10/Oct/2025:13:55:36 +0000] "GET / HTTP/1.1" {status} {size} "-" "ua"'


def test_counts_and_error_rate():
    summary = summarize(
        [line("1.1.1.1", 200), line("1.1.1.1", 500), line("2.2.2.2", 503), "bad line", ""]
    )
    assert summary.total == 3
    assert summary.skipped == 1                      # the blank line is not counted
    assert summary.errors_5xx == 2
    assert summary.error_rate == pytest.approx(2 / 3)
    assert summary.ip_counts.most_common(1) == [("1.1.1.1", 2)]


def test_empty_input_has_zero_error_rate():
    assert summarize([]).error_rate == 0.0
```

```python
# tests/test_cli.py
import io
import json

import pytest

from logstat.cli import EXIT_OK, EXIT_THRESHOLD, EXIT_USAGE, main

LOG = "\n".join(
    f'10.0.0.{i} - - [10/Oct/2025:13:55:36 +0000] "GET / HTTP/1.1" {code} 10 "-" "ua"'
    for i, code in enumerate([200, 200, 500], start=1)
)


@pytest.fixture
def logfile(tmp_path):                       # tmp_path: a unique temporary directory per test
    path = tmp_path / "access.log"
    path.write_text(LOG + "\n", encoding="utf-8")
    return path


def test_text_output(logfile, capsys):
    assert main([str(logfile), "--top", "1"]) == EXIT_OK
    assert "requests : 3" in capsys.readouterr().out


def test_json_output(logfile, capsys):
    assert main([str(logfile), "--format", "json"]) == EXIT_OK
    data = json.loads(capsys.readouterr().out)
    assert data["total"] == 3 and data["status_counts"] == {"200": 2, "500": 1}


def test_threshold_breach_returns_exit_1(logfile):
    assert main([str(logfile), "--max-error-rate", "0.1"]) == EXIT_THRESHOLD


def test_missing_file_returns_exit_2(tmp_path, caplog):
    assert main([str(tmp_path / "nope.log")]) == EXIT_USAGE
    assert "cannot read input" in caplog.text


def test_reads_stdin(monkeypatch, capsys):
    monkeypatch.setattr("sys.stdin", io.StringIO(LOG))
    assert main([]) == EXIT_OK
    assert "requests : 3" in capsys.readouterr().out
```

```python
# tests/test_retry.py  (tests the retry_call function from section B3.3, saved as mytool/retry.py)
import pytest

from mytool.retry import retry_call


def test_retries_then_succeeds():
    calls = {"n": 0}
    delays = []

    def flaky():
        calls["n"] += 1
        if calls["n"] < 3:
            raise ConnectionError("boom")
        return "ok"

    assert retry_call(flaky, sleep=delays.append) == "ok"
    assert calls["n"] == 3 and len(delays) == 2          # no real sleeping happened


def test_gives_up_and_reraises():
    def always_fails():
        raise TimeoutError("slow")

    with pytest.raises(TimeoutError):
        retry_call(always_fails, attempts=3, sleep=lambda _: None)


def test_does_not_retry_unexpected_errors():
    calls = {"n": 0}

    def bug():
        calls["n"] += 1
        raise ValueError("a bug, not a transient failure")

    with pytest.raises(ValueError):
        retry_call(bug, sleep=lambda _: None)
    assert calls["n"] == 1
```

```python
# tests/test_api.py  (tests list_all from section B4.2, saved as mytool/api.py)
from unittest.mock import Mock

from mytool.api import list_all


def test_list_all_follows_pagination():
    def page(items):
        resp = Mock()
        resp.json.return_value = items
        return resp

    session = Mock()
    session.get.side_effect = [page([1, 2]), page([3]), page([])]      # last page is empty

    assert list(list_all(session, "https://api.example.com/items")) == [1, 2, 3]
    assert session.get.call_count == 3
    assert session.get.call_args_list[0].kwargs["timeout"] == 10.0     # the timeout is always set
```

```bash
pip install -e ".[dev]"
pytest -q                                 # run all tests
pytest -k threshold -x                    # select by name, stop at first failure
pytest --cov=logstat --cov-report=term-missing
ruff check .                              # lint (add --select I to also sort imports)
ruff format .                             # auto-format (use --check in CI once the codebase is formatted)
mypy src                                  # static types
```

| Concept | Technical explanation |
|---|---|
| Discovery | `pytest` finds `test_*.py` files and `test_*` functions. A plain `assert` is enough: pytest rewrites it to show values on failure. |
| `parametrize` | Runs one test function over many inputs, each reported separately. `ids=` gives readable names. This is how you cover edge cases cheaply. |
| **Fixtures** | Reusable setup, injected by argument name. `tmp_path` (unique temp dir), `capsys` (capture stdout and stderr), `caplog` (capture log records), `monkeypatch` (temporarily patch attributes, environment variables and `sys.stdin`, and undo automatically). |
| Testing `main()` | Because `main(argv)` returns an exit code and takes arguments, a test calls it like a function. No subprocess is needed. |
| `pytest.raises(X)` | Asserts that an exception is raised. Use `match=` to check the message. |
| `pytest.approx` | Compare floats with tolerance. |
| **Dependency injection for tests** | `sleep=delays.append` makes the retry test instant. A `clock=` parameter does the same for time. Design for testability. |
| `unittest.mock.Mock` | A stand-in object. `return_value` and `side_effect` (a list returns items in sequence, an exception class raises) configure it. Inspect with `call_count` and `call_args_list`. |
| **Patch where it is used** | With `mock.patch("pkg.module.name")`, patch the name in the module that **uses** it, not where it was defined. |
| Do not mock what you do not own too deeply | Wrap third-party calls in a thin function of your own and mock that. For AWS, prefer `moto`. For HTTP, `responses` or `respx`. |
| Test pyramid | Many fast unit tests, fewer integration tests (real DB or local server in a container), very few end-to-end tests. |
| Coverage | A guide, not a goal. 100% line coverage with weak assertions proves little. Cover branches and error paths. |
| Flaky tests | Usually caused by real time, real network, shared state or random data. Inject clocks, mock the network, isolate state, and seed randomness. |
| Static checks | `ruff` (lint and format), `mypy` or `pyright` (types), `bandit` (security smells), `pip-audit` (vulnerable dependencies). Run them in pre-commit and CI. |

---

## B6. Packaging and delivery

### B6.1 A production Dockerfile

```dockerfile
# Dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY pyproject.toml ./
COPY src ./src
RUN pip install --no-cache-dir build \
 && python -m build --wheel --outdir /wheels

FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1
RUN useradd --create-home --uid 10001 app
COPY --from=builder /wheels /wheels
RUN pip install /wheels/*.whl && rm -rf /wheels
USER 10001
ENTRYPOINT ["logstat"]
CMD ["--help"]
```

```text
# .dockerignore
.git
.venv
__pycache__
*.pyc
tests
.pytest_cache
```

| Line | Technical explanation |
|---|---|
| Multi-stage build | The builder stage has build tools. The final image copies only the wheel, so it is **smaller** and has a smaller attack surface. |
| `python:3.12-slim` | A small Debian-based image. Pin the version. Pin by digest for fully reproducible builds. |
| `PYTHONUNBUFFERED=1` | Logs appear immediately in `docker logs` and `kubectl logs`, rather than being held in a buffer. |
| `PYTHONDONTWRITEBYTECODE=1` | No `.pyc` files in the image layer. |
| `--no-cache-dir` | Keeps pip's cache out of the image layer. |
| Non-root user | `USER 10001` (numeric UID, so Kubernetes `runAsNonRoot` can verify it). Never run as root in production. |
| `ENTRYPOINT` + `CMD` | `ENTRYPOINT` is the executable and `CMD` supplies default arguments that users can override. |
| Layer ordering | Copy dependency manifests before source code, so Docker caches the slow dependency layer. |
| `.dockerignore` | Keeps secrets, virtual environments and Git history out of the build context. |
| Exec-form `["logstat"]` | The process receives signals (PID 1), so SIGTERM works (see B3.4). A shell-form entrypoint would not forward signals. |

### B6.2 CI pipeline (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python: ["3.10", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
          cache: pip
      - run: pip install -e ".[dev]"
      - run: ruff check .
      - run: mypy src
      - run: pytest -q --cov=logstat --cov-fail-under=85
      - run: pip-audit
```

| Step | Technical explanation |
|---|---|
| Matrix | Runs the suite on every supported Python version. |
| `cache: pip` | Reuses downloaded packages across runs. |
| Lint, type check, test, audit | Cheap checks first (they fail fast), then tests, then a dependency vulnerability scan. |
| `--cov-fail-under` | A minimum coverage gate. Use it carefully (a floor, not a target). |
| Release | Build the wheel or image on a tag, scan it (`trivy`), push to a registry, and deploy by version, never `latest`. |

### B6.3 Running the tool on a schedule

```yaml
# a Kubernetes CronJob that runs the container above
apiVersion: batch/v1
kind: CronJob
metadata:
  name: logstat-nightly
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          securityContext:
            runAsNonRoot: true
          containers:
            - name: logstat
              image: registry.example.com/logstat:0.1.0
              args: ["/data/access.log", "--max-error-rate", "0.01", "--format", "json"]
```

Exit code 1 (threshold exceeded) fails the Job, which alerts through your normal Job-failure monitoring. That is why the exit-code contract matters.

---

## B7. Interview preparation

### B7.1 Core Python concept questions

| Question | Answer to give |
|---|---|
| What is the GIL and how do you work around it? | A lock in CPython that lets one thread run bytecode at a time. Threads still overlap during I/O waits. For CPU-bound work use `multiprocessing`, native extensions (NumPy), or other tools. For high I/O concurrency use `asyncio`. |
| `list` vs `tuple`? | Lists are mutable, tuples are immutable and hashable (if their contents are). Tuples are good for fixed records and dict keys. |
| `is` vs `==`? | `==` compares values. `is` compares identity. Use `is` for `None`. |
| Mutable default arguments? | Defaults are evaluated once at definition time, so a mutable default is shared. Use `None` and create the object inside. |
| Shallow vs deep copy? | A shallow copy duplicates the outer container only, a deep copy duplicates nested objects (`copy.deepcopy`). |
| How does a generator work and why use it? | A function with `yield` returns a lazy iterator that keeps its state between `next()` calls. It processes huge or infinite data in O(1) memory. |
| Iterator vs iterable? | An iterable has `__iter__` and returns an iterator. An iterator has `__next__` and is consumed once. |
| What is a decorator? | A callable that takes a function and returns a new function (usually a wrapper). `@d` is `f = d(f)`. Use `functools.wraps`. |
| What is a context manager? | An object with `__enter__` and `__exit__` that guarantees setup and cleanup (`with`). `contextlib.contextmanager` builds one from a generator. |
| `*args` and `**kwargs`? | Collect extra positional arguments into a tuple and extra keyword arguments into a dict. Also used to unpack at call sites. |
| `@staticmethod` vs `@classmethod`? | Static: no `self` or `cls`, just namespacing. Class: receives the class, used for alternative constructors. |
| What is the MRO? | The order in which Python searches base classes (C3 linearisation). `super()` follows it. `Class.__mro__` shows it. |
| How is memory managed? | Reference counting plus a cyclic garbage collector. |
| What makes an object hashable? | An immutable state with consistent `__hash__` and `__eq__`. Lists and dicts are not hashable. |
| Dictionary complexity and ordering? | Average O(1) lookup, insert and delete. Insertion-ordered since 3.7. |
| `__new__` vs `__init__`? | `__new__` creates the instance. `__init__` initialises it. |
| What is duck typing? | An object's suitability depends on its methods, not its class. `Protocol` expresses this for type checkers. |
| What are `__slots__`? | A fixed attribute list that avoids the per-instance `__dict__` and saves memory. |
| Thread, process or asyncio? | I/O-bound and moderate: threads. I/O-bound at massive scale: asyncio. CPU-bound: processes. |
| How do you handle a 100 GB file? | Stream it line by line (or in chunks) with a generator pipeline, keep only aggregates in memory, and avoid `read()`. |
| How do you make a script safe to run twice? | Describe the desired state, check before acting, use atomic writes, and support `--dry-run`. |
| How do you handle secrets? | Environment variables or a secret manager, never in code or logs, `repr=False` on fields, and least-privilege credentials. |
| How do you test code that calls an API? | Inject the client or session, mock it or use a fake server, test success, error, timeout and pagination paths. |
| What does `if __name__ == "__main__"` do? | Runs code only when the file is executed, not when it is imported. |
| `copy` vs reference? | Assignment never copies. It binds another name to the same object. |
| How do you deploy a Python tool? | A pinned, tested package, built into a minimal non-root image, scanned, versioned, run by a scheduler with proper exit codes and alerts. |
| What is monkey-patching? | Changing a class or module at runtime. Used in tests (`monkeypatch`). Avoid it in production code. |
| How would you debug a memory leak? | `tracemalloc` snapshots, `objgraph`, look for unbounded caches, global lists, and closures holding large objects. |
| How would you profile slow code? | `cProfile`, `py-spy` on a live process, `timeit` for micro-benchmarks. Measure first. |

### B7.2 Coding exercises (all runnable, with the reasoning)

For each exercise: **clarify the input, state the approach and complexity, handle edge cases, then write the code, then test with a couple of cases aloud.**

#### Exercise 1: Top N client IPs in a log

```python
import heapq
from collections import Counter


def top_n_ips(lines, n=3):
    counts = Counter(line.split(maxsplit=1)[0] for line in lines if line.strip())
    return heapq.nsmallest(n, counts.items(), key=lambda kv: (-kv[1], kv[0]))   # count desc, ip asc


logs = ["1.1.1.1 GET /", "2.2.2.2 GET /", "1.1.1.1 POST /x", "", "3.3.3.3 GET /", "2.2.2.2 GET /y", "1.1.1.1 GET /z"]
assert top_n_ips(logs, 2) == [("1.1.1.1", 3), ("2.2.2.2", 2)]
print(top_n_ips(logs, 3))     # [('1.1.1.1', 3), ('2.2.2.2', 2), ('3.3.3.3', 1)]
```

| Aspect | Explanation |
|---|---|
| Approach | One pass counting with `Counter`, then a heap-based top-k. |
| Complexity | O(L) to count (L lines) + O(M log n) for M distinct IPs. Memory O(M). |
| Why `nsmallest` with a negated count | Gives a deterministic order (count descending, then IP ascending) without sorting all entries. |
| Edge cases | Blank lines, ties, `n` larger than the number of IPs. |
| Follow-up | "The log does not fit in memory": the distinct-IP count may still fit. If not, use a count-min sketch, or shard by hash and merge. |

#### Exercise 2: Latency percentile

```python
import math


def percentile(values, p):
    """Nearest-rank percentile, 0 < p <= 100."""
    if not values:
        raise ValueError("no values")
    if not 0 < p <= 100:
        raise ValueError("p must be in (0, 100]")
    ordered = sorted(values)
    rank = math.ceil(p / 100 * len(ordered))
    return ordered[rank - 1]


assert percentile([15, 20, 35, 40, 50], 50) == 35
assert percentile(list(range(1, 101)), 95) == 95
assert percentile([7], 99) == 7
print(percentile([120, 80, 95, 300, 110, 90, 85, 100, 105, 2000], 90))      # 300
```

| Aspect | Explanation |
|---|---|
| Definition | Nearest-rank: the smallest value such that at least p% of values are less than or equal to it. |
| Complexity | O(n log n) for the sort. `heapq.nlargest` or a selection algorithm (quickselect) gives O(n). |
| Why percentiles | Averages hide tail latency (the 2000 ms outlier). SLOs are set on p95 and p99. |
| Follow-up | Streaming percentiles: use histograms with fixed buckets (as Prometheus does), or t-digest. `statistics.quantiles` offers other interpolation methods. |

#### Exercise 3: Rate limiters (token bucket and sliding window)

```python
import time
from collections import deque


class TokenBucket:
    """Allows bursts up to `capacity`, with a steady refill of `rate` tokens per second."""

    def __init__(self, rate, capacity, clock=time.monotonic):
        self.rate, self.capacity, self.clock = rate, capacity, clock
        self.tokens = capacity
        self.updated = clock()

    def allow(self, cost=1):
        now = self.clock()
        self.tokens = min(self.capacity, self.tokens + (now - self.updated) * self.rate)
        self.updated = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False


class SlidingWindowLimiter:
    """At most `limit` events in any `window` seconds."""

    def __init__(self, limit, window, clock=time.monotonic):
        self.limit, self.window, self.clock = limit, window, clock
        self.events = deque()

    def allow(self):
        now = self.clock()
        while self.events and self.events[0] <= now - self.window:
            self.events.popleft()                        # forget events outside the window
        if len(self.events) < self.limit:
            self.events.append(now)
            return True
        return False


t = [0.0]                                              # a fake clock we control
bucket = TokenBucket(rate=1, capacity=2, clock=lambda: t[0])
assert [bucket.allow() for _ in range(3)] == [True, True, False]    # burst of 2, then limited
t[0] = 1.0
assert bucket.allow() is True                                       # one token refilled

t2 = [0.0]
window = SlidingWindowLimiter(limit=2, window=10, clock=lambda: t2[0])
assert [window.allow(), window.allow(), window.allow()] == [True, True, False]
t2[0] = 10.0
assert window.allow() is True                                       # old events expired
print("limiters ok")
```

| Aspect | Explanation |
|---|---|
| Token bucket | Tokens refill continuously, up to a cap. Each request spends one. It allows **bursts** while enforcing an average rate. Used by AWS, Stripe and nginx. |
| Sliding window log | Stores the timestamps and counts those in the window. Exact, but O(limit) memory. |
| Complexity | Token bucket: O(1) time and memory. Sliding window: amortised O(1) time, O(limit) memory. |
| `clock` injected | Tests control time with no sleeping. |
| `time.monotonic` | Immune to system clock changes. |
| Follow-ups | Thread safety (add a `threading.Lock`), distributed limiting (Redis with Lua or `INCR` and `EXPIRE`), per-key limits (a dict of buckets). |

#### Exercise 4: LRU cache

```python
from collections import OrderedDict


class LRUCache:
    def __init__(self, capacity):
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.capacity = capacity
        self._data = OrderedDict()

    def get(self, key, default=None):
        if key not in self._data:
            return default
        self._data.move_to_end(key)                 # mark as most recently used
        return self._data[key]

    def put(self, key, value):
        self._data[key] = value
        self._data.move_to_end(key)
        if len(self._data) > self.capacity:
            self._data.popitem(last=False)          # evict the least recently used


cache = LRUCache(2)
cache.put("a", 1)
cache.put("b", 2)
cache.get("a")                 # "a" is now the most recent
cache.put("c", 3)              # evicts "b"
assert cache.get("b") is None and cache.get("a") == 1 and cache.get("c") == 3
print("lru ok")
```

| Aspect | Explanation |
|---|---|
| Data structure | A hash map plus a recency order. `OrderedDict` provides both with O(1) `move_to_end` and `popitem`. |
| Complexity | O(1) for `get` and `put`. |
| Interview variant | "Implement it without `OrderedDict`": a dict plus a doubly linked list. |
| In practice | `functools.lru_cache` for functions, `cachetools` for TTL and size policies. Mention thread safety and TTL. |

#### Exercise 5: Valid brackets (config and expression parsing)

```python
def is_balanced(text):
    pairs = {")": "(", "]": "[", "}": "{"}
    stack = []
    for ch in text:
        if ch in "([{":
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
    return not stack


assert is_balanced("{[()]}") and is_balanced("a(b)c")
assert not is_balanced("{[(])}") and not is_balanced("(((") and not is_balanced(")")
print("brackets ok")
```

| Aspect | Explanation |
|---|---|
| Approach | A **stack**: push openers, and on a closer the top of the stack must be its matching opener. |
| Complexity | O(n) time, O(n) space. |
| Edge cases | A closer with an empty stack, leftover openers at the end, non-bracket characters. |

#### Exercise 6: Merge overlapping intervals (maintenance windows)

```python
def merge_intervals(intervals):
    merged = []
    for start, end in sorted(intervals):
        if merged and start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)      # overlap: extend the last interval
        else:
            merged.append([start, end])
    return merged


assert merge_intervals([(8, 10), (1, 3), (2, 6), (15, 18), (17, 20)]) == [[1, 6], [8, 10], [15, 20]]
assert merge_intervals([(1, 4), (4, 5)]) == [[1, 5]]
assert merge_intervals([]) == []
print("intervals ok")
```

| Aspect | Explanation |
|---|---|
| Approach | Sort by start, then sweep. Compare each interval with the last merged one. |
| Complexity | O(n log n) for the sort, O(n) sweep. |
| Edge cases | Touching intervals (`<=` merges them), contained intervals (`max`), empty input. |
| Real use | Combining overlapping downtime windows, on-call shifts, IP ranges. |

#### Exercise 7: Dependency ordering with cycle detection (topological sort)

```python
from collections import defaultdict, deque


def build_order(deps):
    """deps maps a node to the nodes it requires. Returns a valid build/start order."""
    nodes = set(deps) | {r for requires in deps.values() for r in requires}
    indegree = {n: 0 for n in nodes}
    dependents = defaultdict(list)
    for node, requires in deps.items():
        for req in requires:
            dependents[req].append(node)
            indegree[node] += 1

    ready = deque(sorted(n for n, d in indegree.items() if d == 0))
    order = []
    while ready:
        node = ready.popleft()
        order.append(node)
        for nxt in sorted(dependents[node]):
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                ready.append(nxt)
    if len(order) != len(nodes):
        raise ValueError("dependency cycle detected")
    return order


deps = {"app": ["db", "cache"], "db": ["net"], "cache": ["net"], "net": []}
assert build_order(deps) == ["net", "cache", "db", "app"]
try:
    build_order({"a": ["b"], "b": ["a"]})
except ValueError as exc:
    print("detected:", exc)
```

| Aspect | Explanation |
|---|---|
| Approach | **Kahn's algorithm**: repeatedly take nodes with no unmet dependencies (in-degree 0) and release their dependents. |
| Cycle detection | If not every node was emitted, a cycle exists. |
| Complexity | O(V + E). |
| Real use | Terraform's graph, Makefiles, CI job dependencies, service start order, package install order. |
| Standard library | `graphlib.TopologicalSorter` (3.9+) does this. Know the algorithm, mention the library. |

#### Exercise 8: Deep-merge and flatten configuration

```python
def deep_merge(base, override):
    result = dict(base)
    for key, value in override.items():
        if isinstance(value, dict) and isinstance(result.get(key), dict):
            result[key] = deep_merge(result[key], value)       # merge nested mappings
        else:
            result[key] = value                                # override wins
    return result


def flatten(data, parent="", sep="."):
    out = {}
    for key, value in data.items():
        full = f"{parent}{sep}{key}" if parent else str(key)
        if isinstance(value, dict) and value:
            out.update(flatten(value, full, sep))
        else:
            out[full] = value
    return out


defaults = {"db": {"host": "localhost", "port": 5432}, "debug": False}
prod = {"db": {"host": "db.prod"}, "debug": True}
merged = deep_merge(defaults, prod)
assert merged == {"db": {"host": "db.prod", "port": 5432}, "debug": True}
assert defaults["db"]["host"] == "localhost"                   # inputs were not mutated
assert flatten(merged) == {"db.host": "db.prod", "db.port": 5432, "debug": True}
print(flatten(merged))
```

| Aspect | Explanation |
|---|---|
| Deep merge | Recurse when **both** sides are dicts, otherwise the override wins. Copy at each level so the inputs are never mutated. |
| Flatten | Recursion builds dotted keys (`db.host`), which is how environment variables, Helm `--set` and many configuration systems address values. |
| Complexity | O(total keys). Recursion depth equals nesting depth. |
| Edge cases | Lists (replace, or concatenate? state your rule), `None` values, empty dicts. |

#### Exercise 9: Configuration drift report

```python
def diff_configs(old, new):
    added = {k: new[k] for k in new.keys() - old.keys()}
    removed = {k: old[k] for k in old.keys() - new.keys()}
    changed = {k: (old[k], new[k]) for k in old.keys() & new.keys() if old[k] != new[k]}
    return added, removed, changed


old = {"replicas": 3, "image": "api:1.0", "debug": True}
new = {"replicas": 5, "image": "api:1.0", "region": "eu"}
added, removed, changed = diff_configs(old, new)
assert added == {"region": "eu"} and removed == {"debug": True} and changed == {"replicas": (3, 5)}
print(added, removed, changed)
```

| Aspect | Explanation |
|---|---|
| Approach | `dict.keys()` supports **set operations**: `-` for only in one, `&` for the intersection. |
| Complexity | O(n). |
| Extension | Recurse for nested dicts, and sort the output so reports are deterministic. |

#### Exercise 10: Classic warm-ups

```python
from collections import Counter, defaultdict


def two_sum(nums, target):
    seen = {}                                        # value -> index
    for i, n in enumerate(nums):
        if target - n in seen:
            return seen[target - n], i
        seen[n] = i
    return None


def first_unique_char(s):
    counts = Counter(s)
    return next((i for i, ch in enumerate(s) if counts[ch] == 1), -1)


def group_anagrams(words):
    groups = defaultdict(list)
    for w in words:
        groups["".join(sorted(w))].append(w)
    return list(groups.values())


def chunked(seq, size):
    for i in range(0, len(seq), size):
        yield seq[i:i + size]


assert two_sum([2, 7, 11, 15], 9) == (0, 1) and two_sum([1, 2], 10) is None
assert first_unique_char("swiss") == 1 and first_unique_char("aabb") == -1
assert group_anagrams(["eat", "tea", "tan", "ate", "nat"]) == [["eat", "tea", "ate"], ["tan", "nat"]]
assert list(chunked([1, 2, 3, 4, 5], 2)) == [[1, 2], [3, 4], [5]]
print("warm-ups ok")
```

| Problem | Approach and complexity |
|---|---|
| Two sum | One pass with a dict of seen values: O(n) time, O(n) space. Beats the O(n²) double loop. |
| First unique character | Count with `Counter`, then scan in order: O(n). |
| Group anagrams | The key is the sorted letters: O(n k log k) for n words of length k. |
| Chunking | A generator with slicing: lazy, handy for batching API calls. |

#### Exercise 11: Parse an `.env` file

```python
def parse_env(text):
    env = {}
    for raw in text.splitlines():
        line = raw.strip()
        if not line or line.startswith("#"):
            continue
        key, sep, value = line.partition("=")
        if not sep or not key.strip():
            raise ValueError(f"invalid line: {raw!r}")
        value = value.strip()
        if len(value) >= 2 and value[0] == value[-1] and value[0] in "\"'":
            value = value[1:-1]                           # strip matching quotes
        env[key.strip()] = value
    return env


sample = '# comment\nHOST=db.local\nPASSWORD="p=ss word"\nEMPTY=\n\nNAME = demo\n'
assert parse_env(sample) == {"HOST": "db.local", "PASSWORD": "p=ss word", "EMPTY": "", "NAME": "demo"}
try:
    parse_env("not a pair")
except ValueError as exc:
    print("rejected:", exc)
```

| Aspect | Explanation |
|---|---|
| `partition("=")` | Splits only on the **first** `=`, so values may contain `=`. It never raises. |
| Edge cases | Comments, blank lines, quoted values, empty values, whitespace around `=`, malformed lines (fail with context). |
| Production | Use `python-dotenv`. The interview checks that you handle the edge cases. |

#### Exercise 12: `tail -f` as a generator

```python
import tempfile
import threading
import time
from pathlib import Path


def follow(path, *, poll=0.05, max_idle=None, clock=time.monotonic, sleep=time.sleep):
    """Yield lines appended to a file, like `tail -f`. Stops after max_idle seconds without data."""
    with open(path, encoding="utf-8") as fh:
        fh.seek(0, 2)                                    # start at the end of the file
        idle_since = clock()
        while True:
            line = fh.readline()
            if line:
                idle_since = clock()
                yield line.rstrip("\n")
            else:
                if max_idle is not None and clock() - idle_since >= max_idle:
                    return
                sleep(poll)


with tempfile.TemporaryDirectory() as tmp:
    log_path = Path(tmp) / "app.log"
    log_path.write_text("old line\n", encoding="utf-8")

    def writer():
        time.sleep(0.2)
        with log_path.open("a", encoding="utf-8") as fh:
            fh.write("error: disk full\n")
            fh.write("info: ok\n")

    threading.Thread(target=writer).start()
    print([ln for ln in follow(log_path, max_idle=0.6) if ln.startswith("error")])   # ['error: disk full']
```

| Aspect | Explanation |
|---|---|
| Approach | Open the file, `seek` to the end, then loop on `readline()`. An empty string means "no new data", so sleep briefly and poll. |
| Generator | The consumer decides what to do with each line (filter, alert, parse). Memory is constant. |
| `max_idle` | Gives the loop an exit condition, which also makes it testable. |
| Limits to mention | Log **rotation** (the inode changes, so detect and reopen), partial lines without a newline, and `inotify` or `watchdog` instead of polling. |

### B7.3 Complexity cheat table

| Notation | Meaning | Typical examples |
|---|---|---|
| O(1) | Constant | dict lookup, `deque.append`, `list[i]` |
| O(log n) | Halving | binary search (`bisect`), heap push and pop |
| O(n) | One pass | scan a list, `Counter(lines)`, `in` on a list |
| O(n log n) | Sort-like | `sorted`, merge intervals, `heapq.nlargest` for k close to n |
| O(n²) | Nested loops | naive two-sum, repeated `list.insert(0)`, string `+=` in a loop |
| O(2ⁿ) | Exponential | naive recursive Fibonacci (fixed with `lru_cache`) |

### B7.4 How to behave in a live coding round

| Do | Why |
|---|---|
| Restate the problem and ask about input size, format and edge cases | Shows you plan before you code |
| Say the approach and its complexity **before** typing | Interviewers grade your thinking more than your typing |
| Start with a simple correct solution, then optimise | A working answer beats an unfinished clever one |
| Use meaningful names, small functions and type hints | Signals production habits |
| Handle edge cases explicitly (empty input, duplicates, bad data) | Shows reliability thinking, which is core to SRE |
| Test with 2 or 3 examples aloud, including an edge case | Catches bugs and shows discipline |
| Reach for the standard library (`Counter`, `heapq`, `deque`, `itertools`) | Shows fluency |
| Mention production concerns (timeouts, retries, logging, idempotency, secrets) without being asked | Differentiates an SRE or DevOps engineer from a plain coder |
| If stuck, say what you would check or look up and why | Honesty and method beat guessing |
| Discuss trade-offs ("a heap saves memory, sorting is simpler") | Senior engineers reason about trade-offs |

---

## B8. Cheatsheet and study plan

### B8.1 Python idioms at a glance

| Task | Idiom |
|---|---|
| Count items | `Counter(items).most_common(n)` |
| Group items | `defaultdict(list)` and `d[key].append(x)` |
| Remove duplicates, keep order | `list(dict.fromkeys(items))` |
| Iterate with index | `for i, x in enumerate(items, 1):` |
| Iterate two lists | `for a, b in zip(xs, ys, strict=True):` |
| Safe dict access | `d.get(k, default)` |
| Merge dicts | `{**a, **b}` or `a \| b` |
| Read a file lazily | `with open(p, encoding="utf-8") as f: for line in f:` |
| Join paths | `Path(base) / "sub" / "file.txt"` |
| Run a command | `subprocess.run([...], check=True, capture_output=True, text=True, timeout=30)` |
| Timing | `time.perf_counter()` (durations), `time.monotonic()` (deadlines) |
| Current UTC time | `datetime.now(timezone.utc)` |
| Fail fast on config | `os.environ["NAME"]` (raises `KeyError`) |
| Top-k | `heapq.nlargest(k, items, key=...)` |
| Queue | `collections.deque` |
| Run I/O tasks in parallel | `ThreadPoolExecutor` with `map` or `submit` |
| Retry | Exponential backoff with jitter, only for retryable errors |
| Entry point | `def main(argv=None) -> int:` and `raise SystemExit(main())` |

### B8.2 Production-readiness checklist for any Python tool

- [ ] Clear contract: arguments, environment variables, exit codes documented
- [ ] `main()` returns an exit code, and errors are translated once at the edge
- [ ] Every network call has a **timeout**, and retries use backoff with jitter on idempotent operations only
- [ ] Pagination and rate limits handled
- [ ] Idempotent, with `--dry-run` for anything destructive
- [ ] Logs on **stderr**, structured where possible, no secrets in logs
- [ ] Secrets from environment or a secret manager, never in code, Git or arguments
- [ ] Graceful shutdown on SIGTERM for services
- [ ] Type hints, `ruff` and `mypy` clean
- [ ] Unit tests for pure logic, and tests for exit codes and error paths
- [ ] Pinned dependencies, `pip-audit` in CI
- [ ] Small, non-root container image with an exec-form entrypoint

### B8.3 Study plan (14 days)

| Days | Focus | Practice |
|---|---|---|
| 1 to 2 | Part A: A1 to A3 (model, basics, data structures) | Re-type the examples. Solve 5 problems with `Counter`, `dict` and `set`. |
| 3 to 4 | A4 to A7 (functions, modules, files, exceptions) | Write a script that parses a file and handles bad input. |
| 5 to 6 | A8 to A9 (OOP, generators, decorators, context managers) | Write a `retry` decorator and a `timer` context manager from memory. |
| 7 | A10 to A12 (typing, concurrency, internals) | Do the gotchas section without looking. Explain the GIL aloud. |
| 8 to 9 | B1 to B3 (planning, CLI, production behaviour) | Rebuild `logstat` from scratch with tests. |
| 10 | B4 (subprocess, HTTP, AWS, Kubernetes, metrics) | Write an AWS or Kubernetes audit script with pagination and `--dry-run`. |
| 11 | B5 to B6 (testing, packaging) | Reach 90% coverage and build the Docker image. |
| 12 to 13 | B7 exercises 1 to 12 | Solve each under a 20-minute timer, explaining aloud. |
| 14 | Mock interview | One live-coding problem plus the concept questions in B7.1. |

---

### Final mental checklist before you write any Python

1. **What are the inputs, outputs and exit codes?** Write the contract first.
2. **Which parts are pure logic**, and which touch the outside world? Keep them apart.
3. **What can fail**, and what should happen then (retry, skip, abort)?
4. **Is it safe to run twice**, and is there a dry-run?
5. **How will I know it worked** (logs, metrics, exit status)?
6. **Where are the secrets**, and can they leak into logs or arguments?
7. **How do I test it** without real services (injection and mocks)?




