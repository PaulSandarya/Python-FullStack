# Python Full Stack Developer: 300 Interview Questions & Answers

A comprehensive technical guide covering Python, Web Frameworks (Django, Flask, FastAPI), Frontend (HTML, CSS, JavaScript, React), Databases (SQL & NoSQL), REST/GraphQL APIs, System Design, Security, Testing, and DevOps/Cloud.

---

## Table of Contents
1. [Core Python & OOP (Questions 1–50)](#1-core-python--oop-questions-150)
2. [Advanced Python & Concurrency (Questions 51–80)](#2-advanced-python--concurrency-questions-5180)
3. [Django, Flask & FastAPI (Questions 81–130)](#3-django-flask--fastapi-questions-81130)
4. [Databases: SQL, PostgreSQL & NoSQL (Questions 131–170)](#4-databases-sql-postgresql--nosql-questions-131170)
5. [APIs, REST, GraphQL & WebSockets (Questions 171–200)](#5-apis-rest-graphql--websockets-questions-171200)
6. [Frontend: HTML5, CSS3 & JavaScript (Questions 201–235)](#6-frontend-html5-css3--javascript-questions-201235)
7. [React & Modern Frontend Architecture (Questions 236–260)](#7-react--modern-frontend-architecture-questions-236260)
8. [Testing, Security & Performance (Questions 261–280)](#8-testing-security--performance-questions-261280)
9. [DevOps, Docker, CI/CD & System Design (Questions 281–300)](#9-devops-docker-cicd--system-design-questions-281300)

---

## 1. Core Python & OOP (Questions 1–50)

1. **What are Python’s key features?**
   Interpreted, dynamically typed, high-level, object-oriented, cross-platform, with automatic memory management and a large standard library.

2. **Explain the difference between `list` and `tuple`.**
   Lists are mutable, use square brackets `[]`, and are slightly slower/heavier in memory. Tuples are immutable, use parentheses `()`, and can be used as dictionary keys if they contain hashable elements.

3. **What is the difference between `is` and `==`?**
   `==` checks value equality (`__eq__`). `is` checks identity (whether both variables point to the same object in memory via `id()`).

4. **How does Python manage memory?**
   Using a private heap space, reference counting, and a generational garbage collector to clean up cyclic references.

5. **What is the difference between shallow copy and deep copy?**
   `copy.copy()` creates a new outer object but references the same nested objects. `copy.deepcopy()` recursively copies all nested objects.

6. **What are `*args` and `**kwargs`?**
   `*args` collects extra positional arguments as a tuple. `**kwargs` collects extra keyword arguments as a dictionary.

7. **What is a Python decorator?**
   A function that takes another function (or class) as an argument, adds functionality without modifying its source code, and returns a new function.

8. **What is a generator and how does `yield` work?**
   A generator is an iterator defined using `yield`. Unlike `return`, `yield` pauses the function, saves its local state, and resumes on the next `next()` call, making it memory-efficient for large datasets.

9. **Explain list, dict, and set comprehensions.**
   Concise syntaxes for creating lists (`[x for x in seq]`), dicts (`{k: v for k, v in seq}`), and sets (`{x for x in seq}`) in a single readable expression.

10. **What is the difference between `@staticmethod`, `@classmethod`, and instance methods?**
    Instance methods receive `self` (instance). `@classmethod` receives `cls` (class) and can modify class state. `@staticmethod` receives neither and acts as a utility function namespaced inside the class.

11. **What are mutable vs. immutable types in Python?**
    Mutable: `list`, `dict`, `set`, `bytearray`. Immutable: `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`, `bool`.

12. **Why shouldn’t you use a mutable object as a default function argument?**
    Default arguments are evaluated once at function definition time, not on each call. Mutating a default list/dict persists changes across subsequent calls. Use `None` instead.

13. **What is PEP 8?**
    Python Enhancement Proposal 8 is the official style guide for Python code (4-space indentation, 79-char line length, naming conventions, etc.).

14. **Explain `pass`, `continue`, and `break`.**
    `pass` is a null placeholder statement. `continue` skips the rest of the current loop iteration. `break` exits the loop immediately.

15. **What is a `lambda` function?**
    An anonymous, single-expression function defined with the `lambda` keyword, often used with `map()`, `filter()`, or `sorted()`.

16. **How does `try`, `except`, `else`, and `finally` work?**
    `try` runs code; `except` handles raised exceptions; `else` runs only if no exception occurred; `finally` always runs for cleanup.

17. **What are dunder (magic) methods?**
    Special methods surrounded by double underscores (e.g., `__init__`, `__str__`, `__repr__`, `__len__`, `__add__`) that enable operator overloading and built-in behavior.

18. **What is the difference between `__str__` and `__repr__`?**
    `__str__` is for human-readable output (`print()`). `__repr__` is for unambiguous, developer-facing representation (ideally valid Python code to recreate the object).

19. **What is `__init__` vs. `__new__`?**
    `__new__` is a static method that actually allocates and returns a new instance. `__init__` initializes the already-created instance.

20. **What is Method Resolution Order (MRO)?**
    The order in which Python looks up methods/attributes in inheritance hierarchies, calculated using the C3 linearization algorithm (`Class.__mro__`).

21. **Explain Python’s GIL (Global Interpreter Lock).**
    A mutex in CPython that allows only one thread to execute Python bytecode at a time, simplifying memory management but limiting true multi-core CPU parallelism for threads.

22. **When should you use `threading` vs `multiprocessing` vs `asyncio`?**
    `threading`: I/O-bound tasks with blocking libraries. `asyncio`: high-concurrency I/O-bound tasks (network, DB). `multiprocessing`: CPU-bound tasks to bypass the GIL.

23. **What are context managers and the `with` statement?**
    Objects implementing `__enter__` and `__exit__` (or using `@contextlib.contextmanager`) to guarantee resource setup and teardown (e.g., closing files, releasing locks).

24. **What is duck typing?**
    "If it walks like a duck and quacks like a duck, it's a duck." Type suitability is determined by the presence of methods/attributes rather than explicit class inheritance.

25. **What is the difference between `iterable` and `iterator`?**
    An iterable implements `__iter__()` (e.g., list). An iterator implements both `__iter__()` and `__next__()` and maintains state until `StopIteration`.

26. **What does `if __name__ == "__main__":` do?**
    Ensures the block only executes when the script is run directly, not when it is imported as a module into another script.

27. **What are Python closures?**
    An inner function that remembers and has access to variables from its enclosing lexical scope even after the outer function has finished executing.

28. **What is `__slots__`?**
    A class attribute that restricts dynamic attribute creation and replaces the per-instance `__dict__` with a fixed array, reducing memory usage and speeding up attribute access.

29. **How do you merge two dictionaries in Python 3.9+?**
    Using the union operator `merged = d1 | d2` or unpacking `merged = {**d1, **d2}`.

30. **What is `frozenset`?**
    An immutable version of a Python `set` that is hashable and can be used as a dictionary key or element of another set.

31. **Explain Python’s `LEGB` scope rule.**
    Variable lookup order: Local -> Enclosing -> Global -> Built-in.

32. **What is the difference between `del`, `remove()`, and `pop()` on lists?**
    `del lst[i]` deletes by index/slice. `lst.remove(val)` deletes the first matching value. `lst.pop(i)` removes and returns the element at index `i` (default last).

33. **What is slicing syntax `[start:stop:step]`?**
    Extracts a subsequence from `start` (inclusive) to `stop` (exclusive) moving by `step`. `seq[::-1]` reverses a sequence.

34. **What is `collections.defaultdict`?**
    A dictionary subclass that provides a default factory value (e.g., `list`, `int`) for missing keys instead of raising `KeyError`.

35. **What is `collections.Counter`?**
    A dictionary subclass designed for counting hashable objects, providing helpers like `.most_common(n)`.

36. **What is `collections.deque`?**
    A double-ended queue supporting $O(1)$ appends and pops from both ends, unlike lists which are $O(n)$ at the left end.

37. **Explain `zip()` and `enumerate()`.**
    `zip()` aggregates elements from multiple iterables into tuples. `enumerate()` adds a counter index to an iterable.

38. **What is `any()` vs `all()`?**
    `any()` returns `True` if at least one element is truthy. `all()` returns `True` only if every element is truthy.

39. **What is pickling and unpickling?**
    Serializing a Python object hierarchy into a byte stream (`pickle.dumps`) and deserializing it back (`pickle.loads`). Note: never unpickle untrusted data due to arbitrary code execution risks.

40. **How does `str.format()` compare to f-strings?**
    F-strings (Python 3.6+) are evaluated at runtime, are more concise/readable, and are faster than `.format()` and `%` formatting.

41. **What is abstract base class (`abc.ABC`)?**
    A class that cannot be instantiated directly and defines `@abstractmethod`s that subclasses must implement.

42. **What is monkey patching?**
    Dynamically modifying or extending a class or module at runtime (commonly used in unit tests to mock dependencies).

43. **What is the difference between `range()` and `xrange()`?**
    In Python 3, `range()` is lazy like Python 2’s `xrange()` and generates numbers on demand with $O(1)$ memory. `xrange()` was removed in Python 3.

44. **What are `type()` and `isinstance()`?**
    `type(obj)` returns the exact class of `obj`. `isinstance(obj, cls)` returns `True` if `obj` is an instance of `cls` or any of its subclasses (preferred in OOP).

45. **What is `nonlocal` vs `global`?**
    `global` declares a variable refers to module-level scope. `nonlocal` refers to a variable in the nearest enclosing (non-global) function scope.

46. **What is the walrus operator `:=`?**
    Introduced in Python 3.8, it assigns values to variables as part of an expression (e.g., `if (n := len(data)) > 10:`).

47. **What are Python `dataclasses`?**
    Introduced in 3.7 (`@dataclass`), they automatically generate boilerplate methods (`__init__`, `__repr__`, `__eq__`) for data-holding classes.

48. **What is structural pattern matching (`match`/`case`)?**
    Introduced in Python 3.10, it allows matching values against patterns (literals, sequences, dicts, class attributes) with optional guards.

49. **What are Python virtual environments (`venv`, `poetry`, `uv`)?**
    Isolated directories containing a Python interpreter and project-specific dependencies to avoid version conflicts across projects.

50. **What is the difference between `requirements.txt` and `pyproject.toml`?**
    `requirements.txt` is a plain list of packages for `pip install -r`. `pyproject.toml` is the modern PEP 518/621 standard declaring build systems, metadata, dependencies, and tool configs in one file.

---

## 2. Advanced Python & Concurrency (Questions 51–80)

51. **What are metaclasses?**
    Classes of classes (`type` is the default metaclass). They control how classes themselves are created and initialized.

52. **What are Python descriptors?**
    Objects implementing `__get__`, `__set__`, or `__delete__` to customize attribute access on owner classes (used internally by `@property`, `@staticmethod`, and Django ORM fields).

53. **Explain `@property`, setter, and deleter.**
    Decorators allowing methods to be accessed like attributes while adding validation, computation, or encapsulation.

54. **What is `functools.lru_cache`?**
    A decorator that caches function return values based on arguments (Least Recently Used eviction) to speed up repeated calls with the same inputs.

55. **What is `functools.wraps`?**
    A decorator used inside custom decorators to preserve the wrapped function’s metadata (`__name__`, `__doc__`, `__annotations__`).

56. **What is `asyncio`’s event loop?**
    The core scheduler that runs asynchronous coroutines, monitors I/O sockets/events, and switches execution whenever a coroutine hits `await`.

57. **What is the difference between a coroutine (`async def`) and a regular function?**
    Calling a coroutine returns a coroutine object rather than executing it; it must be scheduled on an event loop via `await`, `asyncio.run()`, or `asyncio.create_task()`.

58. **What does `asyncio.gather()` do?**
    Runs multiple awaitables concurrently and collects their results in the original order.

59. **What is a race condition and how do you prevent it?**
    When multiple threads/processes access shared mutable state concurrently and the outcome depends on execution order. Prevented with `threading.Lock`, `RLock`, `Semaphore`, or message queues.

60. **What is a deadlock?**
    A state where two or more threads wait indefinitely for locks held by each other. Avoided by consistent lock ordering, timeouts, or using lock-free structures.

61. **What is `concurrent.futures`?**
    A high-level module providing `ThreadPoolExecutor` and `ProcessPoolExecutor` for submitting tasks and retrieving `Future` objects.

62. **Explain Python type hints and `typing` module.**
    Optional static type annotations (`def f(x: int) -> str:`) checked by external tools like `mypy` or `pyright` without enforcing types at runtime.

63. **What is `typing.Protocol`?**
    Enables static duck typing (structural subtyping) so type checkers accept any class implementing the required methods without explicit inheritance.

64. **What are `weakref` references?**
    References that do not increase an object’s reference count, allowing the garbage collector to reclaim it (useful for caches).

65. **How does `dict` maintain insertion order in Python 3.7+?**
    CPython uses a compact hash table storing a dense array of entries plus a sparse indices array.

66. **What is string interning in Python?**
    Reusing immutable string objects in memory for identifiers and short strings to optimize comparisons and memory.

67. **What is the difference between `eval()` and `exec()`?**
    `eval()` evaluates a single expression and returns its value. `exec()` executes arbitrary Python statements and returns `None`. Both are security risks on untrusted input.

68. **How do you profile Python code performance?**
    Using `cProfile`, `timeit`, `line_profiler`, `memory_profiler`, or sampling profilers like `py-spy`.

69. **What is `itertools`? Name three useful functions.**
    A standard library module for fast, memory-efficient iterators. Examples: `chain()`, `groupby()`, `islice()`, `combinations()`, `permutations()`.

70. **What is `functools.partial`?**
    Fixes a subset of a function’s arguments/keywords and returns a new callable with fewer parameters.

71. **What is the difference between `bytes` and `str`?**
    `str` is a sequence of Unicode characters. `bytes` is a sequence of raw 8-bit values. Convert with `.encode('utf-8')` and `.decode('utf-8')`.

72. **What is WSGI vs ASGI?**
    WSGI (Web Server Gateway Interface) is synchronous (Gunicorn + Django/Flask). ASGI (Asynchronous Server Gateway Interface) supports async, WebSockets, and HTTP/2 (Uvicorn + FastAPI/Django).

73. **What happens during `import module`?**
    Python searches `sys.modules` cache, then `sys.meta_path` / `sys.path`, compiles `.py` to bytecode (`.pyc` in `__pycache__`), executes the module body once, and binds the module name.

74. **How do circular imports happen and how do you fix them?**
    When module A imports B and B imports A at top level. Fix by refactoring shared code into a third module, using local imports inside functions, or using `if TYPE_CHECKING:` for type hints.

75. **What is `sys.getrefcount()`?**
    Returns the current reference count of an object (note: passing it to the function temporarily adds 1 to the count).

76. **What is the difference between `os.path` and `pathlib.Path`?**
    `pathlib.Path` is the modern object-oriented filesystem path API (cleaner, cross-platform, chainable with `/`).

77. **What is `logging` preferred over `print()` in production?**
    `logging` supports severity levels (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`), structured JSON formatting, file rotation, and centralized handlers.

78. **What is `contextvars`?**
    Provides context-local state that works cleanly with both threads and `asyncio` tasks (ideal for request IDs or tenant context).

79. **What is cooperative vs preemptive multitasking?**
    Cooperative (`asyncio`): tasks explicitly yield control via `await`. Preemptive (`threading`): the OS scheduler interrupts and switches threads automatically.

80. **What is Python’s `__all__` variable?**
    A list of public symbol names exported by a module when a caller uses `from module import *`.

---

## 3. Django, Flask & FastAPI (Questions 81–130)

81. **Compare Django, Flask, and FastAPI.**
    Django: batteries-included full-stack framework (ORM, Admin, Auth). Flask: lightweight micro-framework giving full flexibility. FastAPI: modern async-first API framework with automatic OpenAPI docs and Pydantic validation.

82. **Explain Django’s MVT architecture.**
    Model (data/ORM), View (business logic/request handler), Template (HTML presentation). URLs route requests to Views.

83. **What is Django ORM and how does lazy evaluation work?**
    QuerySets don’t hit the database when constructed; SQL is executed only when iterated, sliced, converted to a list, or evaluated.

84. **What is the N+1 query problem in Django and how do you solve it?**
    Fetching $N$ parent objects then executing $N$ extra queries for related children. Fix using `select_related()` (SQL `JOIN` for ForeignKey/OneToOne) and `prefetch_related()` (separate query + Python join for ManyToMany/reverse FK).

85. **What is Django Middleware?**
    Hooks into Django’s request/response processing pipeline globally (e.g., CORS, authentication, CSRF, logging, rate limiting).

86. **What is the difference between `makemigrations` and `migrate`?**
    `makemigrations` generates migration Python files from model changes. `migrate` applies those migration files to the database schema.

87. **Explain `select_related` vs `prefetch_related`.**
    `select_related` uses a single SQL `INNER/LEFT JOIN` for single-valued relationships. `prefetch_related` executes a second query with `IN (...)` and joins in Python for multi-valued relationships.

88. **What are Django Signals and when should you avoid them?**
    Decoupled notifications (`post_save`, `pre_delete`) fired on model events. Avoid them for critical business logic because they obscure execution flow and make debugging/testing harder.

89. **What is Django’s `F()` expression?**
    References a database column value directly in SQL so updates happen atomically at the DB level without race conditions (e.g., `Product.objects.filter(id=1).update(stock=F('stock') - 1)`).

90. **What is Django’s `Q()` object?**
    Enables complex SQL queries combining conditions with logical `OR` (`|`), `AND` (`&`), and `NOT` (`~`).

91. **What is `values()` vs `values_list()`?**
    `values()` returns a QuerySet of dicts. `values_list()` returns tuples (or a flat list with `flat=True`). Both avoid instantiating full model objects.

92. **What is `bulk_create()` vs `create()` in Django?**
    `bulk_create()` inserts multiple objects in a single SQL query (much faster, but skips `save()` and signals).

93. **What is `get_or_create()` and `update_or_create()`?**
    Convenience atomic helpers that retrieve an object or create/update it if missing.

94. **What is Django REST Framework (DRF)?**
    A toolkit on top of Django providing Serializers, ViewSets, Routers, Permissions, Authentication, Throttling, and Pagination.

95. **What is the difference between `APIView`, `GenericAPIView`, and `ModelViewSet` in DRF?**
    `APIView`: manual `get`/`post` methods. `GenericAPIView`: adds queryset/serializer helpers and mixins. `ModelViewSet`: provides full CRUD actions wired automatically by a Router.

96. **What is a DRF Serializer?**
    Converts complex Django models/QuerySets to JSON (serialization) and validates/deserializes incoming JSON back into Python objects/models.

97. **What is `select_for_update()`?**
    Acquires a row-level database lock inside a `transaction.atomic()` block to prevent concurrent modifications (pessimistic locking).

98. **What is `transaction.atomic()`?**
    Wraps database operations in an ACID transaction that rolls back completely if an unhandled exception occurs.

99. **What are Django’s built-in protections against security vulnerabilities?**
    CSRF tokens, XSS auto-escaping in templates, SQL injection protection via parameterized ORM queries, clickjacking middleware (`X-Frame-Options`), and PBKDF2/Argon2 password hashing.

100. **How does Django handle static vs media files?**
     Static files are app assets (CSS/JS/images) collected via `collectstatic`. Media files are user-uploaded files stored in `MEDIA_ROOT` or cloud storage (e.g., S3).

101. **What are Custom Managers in Django?**
     Subclasses of `models.Manager` that add table-level methods or custom base QuerySets (e.g., `PublishedManager`).

102. **What is `abstract = True` vs proxy model vs multi-table inheritance?**
     Abstract: no DB table for parent; fields copied to child tables. Proxy: same DB table, different Python behavior/ordering. Multi-table: separate tables linked by implicit OneToOneField.

103. **What is Flask’s Application Context vs Request Context?**
     App context (`current_app`, `g`) holds app-level state. Request context (`request`, `session`) holds per-HTTP-request state.

104. **What are Flask Blueprints?**
     A way to organize a Flask app into modular, reusable components (routes, templates, static files) registered onto the main app.

105. **What is Flask’s `g` object?**
     A per-request namespace object used to store temporary data (e.g., current DB connection or authenticated user) shared across a single request.

106. **What is the Application Factory pattern in Flask?**
     Creating the Flask app inside a `create_app(config)` function rather than globally, making testing and multi-config deployment cleaner.

107. **How does SQLAlchemy differ from Django ORM?**
     SQLAlchemy uses the Data Mapper pattern (decoupling models from DB sessions) and offers fine-grained SQL control (`Core` + `ORM`). Django uses the Active Record pattern tightly coupled to the framework.

108. **What is Alembic?**
     A lightweight database migration tool commonly paired with SQLAlchemy (Flask/FastAPI).

109. **Why is FastAPI so fast?**
     Built on Starlette (async ASGI) and Pydantic (Rust-based validation core in v2), supporting non-blocking I/O and fast JSON serialization.

110. **What is Dependency Injection (`Depends`) in FastAPI?**
     A mechanism to declare reusable dependencies (DB sessions, auth checks, pagination params) that FastAPI automatically resolves, caches per request, and injects into path operations.

111. **What is Pydantic used for in FastAPI?**
     Request body parsing, data validation, type coercion, response serialization, and automatic OpenAPI/JSON Schema generation.

112. **What is the difference between `def` and `async def` endpoints in FastAPI?**
     `async def` runs directly on the event loop (must not block). Regular `def` runs in an external thread pool so blocking I/O doesn’t stall the event loop.

113. **What are FastAPI BackgroundTasks?**
     Lightweight tasks executed after returning an HTTP response (e.g., sending an email). For heavy or reliable jobs, use Celery/RQ/ARQ instead.

114. **What is Celery?**
     A distributed asynchronous task queue in Python used with brokers like Redis or RabbitMQ for background jobs and scheduled tasks (Celery Beat).

115. **What is Celery Beat?**
     A scheduler that kicks off periodic Celery tasks at regular intervals (like cron jobs).

116. **What is a `chain`, `group`, and `chord` in Celery?**
     `group`: runs tasks in parallel. `chain`: runs tasks sequentially passing results. `chord`: runs a group in parallel then triggers a callback task when all complete.

117. **What are Gunicorn and Uvicorn?**
     Gunicorn is a pre-fork WSGI HTTP server. Uvicorn is a lightning-fast ASGI server. In production, Gunicorn often manages Uvicorn worker processes (`-k uvicorn.workers.UvicornWorker`).

118. **What is CORS and how do you configure it?**
     Cross-Origin Resource Sharing controls whether browsers allow frontend origins to access backend APIs. Configured via `django-cors-headers`, `flask-cors`, or FastAPI `CORSMiddleware`.

119. **How do you implement pagination in REST APIs?**
     Offset/Limit (`?limit=20&offset=40`), Page Number (`?page=2`), or Cursor-based pagination (best for large, fast-changing datasets).

120. **What is rate limiting / throttling?**
     Restricting the number of requests a client/IP can make in a time window (e.g., Token Bucket or Sliding Window stored in Redis) to prevent abuse and DDoS.

121. **How do you handle file uploads securely?**
     Validate file extension and MIME type/magic bytes, enforce size limits, rename files with UUIDs, and stream directly to object storage (S3/GCS) instead of serving from app disk.

122. **What is Django’s `annotate()` vs `aggregate()`?**
     `aggregate()` computes summary values across the entire QuerySet (returns a dict). `annotate()` attaches computed values to each object in the QuerySet (SQL `GROUP BY`).

123. **What is Django’s `only()` vs `defer()`?**
     `only()` loads only the specified columns. `defer()` loads all columns except the specified ones.

124. **How does session authentication work in Django/Flask?**
     Server creates a session record (DB/Redis), sends an opaque session ID in an `HttpOnly` cookie, and looks up the user on subsequent requests.

125. **What is JWT authentication and its trade-offs?**
     Stateless JSON Web Tokens signed by the server. Pros: horizontally scalable without session DB lookup. Cons: hard to revoke before expiry without a blocklist/short-lived access + refresh token pattern.

126. **What is `response_model` in FastAPI?**
     Filters, validates, and converts endpoint return data to a Pydantic schema, preventing accidental leakage of sensitive fields like `password_hash`.

127. **What are Django’s `on_delete` options?**
     `CASCADE` (delete children), `PROTECT` (prevent delete), `SET_NULL` (set FK to null), `SET_DEFAULT`, `DO_NOTHING`.

128. **How do you optimize Django template rendering?**
     Use cached template loader in production, fragment caching (`{% cache %}`), avoid DB queries inside templates, and use `select_related`/`prefetch_related` in views.

129. **What is a `middleware` vs `decorator` in web frameworks?**
     Middleware applies globally to all (or path-matched) requests/responses. Decorators apply selectively to specific view functions.

130. **What is idempotency in backend endpoints?**
     Calling the same request multiple times produces the same state (e.g., `PUT`, `DELETE`, or `POST` with an `Idempotency-Key` header for payments).

---

## 4. Databases: SQL, PostgreSQL & NoSQL (Questions 131–170)

131. **What are ACID properties?**
     Atomicity (all or nothing), Consistency (valid state transitions), Isolation (concurrent transactions don't interfere), Durability (committed data survives crashes).

132. **Explain SQL normalization (1NF, 2NF, 3NF).**
     1NF: atomic values, no repeating groups. 2NF: 1NF + no partial dependency on a composite PK. 3NF: 2NF + no transitive dependency on non-key columns.

133. **When is denormalization appropriate?**
     In read-heavy systems or analytics where avoiding expensive joins outweighs storage overhead and write complexity.

134. **What are the different types of SQL JOINs?**
     `INNER JOIN`, `LEFT (OUTER) JOIN`, `RIGHT (OUTER) JOIN`, `FULL OUTER JOIN`, `CROSS JOIN`, and `SELF JOIN`.

135. **What is the difference between `WHERE` and `HAVING`?**
     `WHERE` filters rows before grouping. `HAVING` filters grouped rows after `GROUP BY` and aggregate functions.

136. **What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?**
     `DELETE`: removes specific rows, logged, can be rolled back, fires triggers. `TRUNCATE`: removes all rows quickly, resets sequences. `DROP`: removes the entire table structure and data.

137. **What is a database index and how does a B-Tree index work?**
     A sorted tree structure that speeds up lookups, range queries, and sorting from $O(n)$ to $O(\log n)$, at the cost of slower writes and extra disk space.

138. **What is a Composite Index and the leftmost prefix rule?**
     An index on multiple columns `(a, b, c)`. It can satisfy queries filtering on `(a)`, `(a, b)`, or `(a, b, c)`, but generally not `(b)` alone.

139. **What is a Covering Index?**
     An index that contains all columns needed by a query (`INCLUDE` in PostgreSQL), allowing Index-Only Scans without touching the table heap.

140. **What are GIN and GiST indexes in PostgreSQL?**
     GIN (Generalized Inverted Index) is used for `JSONB`, arrays, and full-text search. GiST is used for geometric/spatial data (PostGIS) and range types.

141. **What is `EXPLAIN ANALYZE`?**
     Executes a query and displays the actual query execution plan, node costs, row estimates vs actual rows, and execution times.

142. **What are SQL Window Functions?**
     Functions that compute values across a set of rows related to the current row without collapsing them (`ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`, `SUM() OVER (...)`).

143. **What is the difference between `RANK()` and `DENSE_RANK()`?**
     For ties `(100, 100, 90)`: `RANK()` gives `1, 1, 3`; `DENSE_RANK()` gives `1, 1, 2`.

144. **What is a CTE (Common Table Expression)?**
     A temporary named result set defined with `WITH` that improves query readability and supports recursive queries (`WITH RECURSIVE`).

145. **Explain `UNION` vs `UNION ALL`.**
     `UNION` removes duplicate rows (requires sort/dedup). `UNION ALL` keeps all rows and is faster.

146. **What is MVCC (Multi-Version Concurrency Control)?**
     PostgreSQL’s mechanism keeping multiple row versions so readers never block writers and writers never block readers.

147. **What are PostgreSQL isolation levels?**
     Read Committed (default), Repeatable Read, Serializable. (Read Uncommitted behaves as Read Committed in Postgres.)

148. **What is a dirty read, non-repeatable read, and phantom read?**
     Dirty read: reading uncommitted data. Non-repeatable read: re-reading a row gives changed committed data. Phantom read: re-running a range query returns newly inserted rows.

149. **What is connection pooling (e.g., PgBouncer)?**
     Reusing a pool of open database connections across many short-lived app requests to avoid the high overhead of TCP/auth handshakes per request.

150. **What is a primary key vs foreign key vs unique constraint?**
     Primary key uniquely identifies a row and cannot be NULL. Foreign key enforces referential integrity to another table’s key. Unique ensures no duplicate values (NULLs allowed in Postgres).

151. **What is `VACUUM` in PostgreSQL?**
     Reclaims disk space occupied by dead tuples left behind by `UPDATE`/`DELETE` operations under MVCC and updates planner statistics (`ANALYZE`).

152. **Compare SQL vs NoSQL databases.**
     SQL: structured schemas, ACID transactions, complex joins, vertical scaling. NoSQL: flexible schemas, horizontal scaling, tailored models (document, key-value, wide-column, graph).

153. **What is the CAP Theorem?**
     In a distributed system experiencing a Network Partition (`P`), you must choose between Consistency (`C`) and Availability (`A`).

154. **What is MongoDB’s Aggregation Pipeline?**
     A multi-stage data processing framework (`$match`, `$group`, `$project`, `$sort`, `$lookup`) that transforms documents on the server.

155. **When should you embed vs reference documents in MongoDB?**
     Embed for small, bounded, one-to-few data always read together. Reference for unbounded one-to-many or frequently updated shared data.

156. **What is Redis and what are its core data structures?**
     An in-memory data store used for caching, sessions, rate limiting, and pub/sub. Structures: Strings, Hashes, Lists, Sets, Sorted Sets (`ZSET`), Streams, Bitmaps, HyperLogLog.

157. **Explain caching strategies: Cache-Aside, Write-Through, Write-Behind.**
     Cache-Aside: app checks cache, fetches DB on miss, populates cache. Write-Through: writes go to cache and DB synchronously. Write-Behind: writes go to cache and flush asynchronously to DB.

158. **What is a cache stampede (thundering herd) and how do you prevent it?**
     When a hot cache key expires and many concurrent requests hit the DB simultaneously. Prevent with mutex locks, probabilistic early expiration, or stale-while-revalidate.

159. **What is Redis eviction policy `allkeys-lru` vs `volatile-lru`?**
     `allkeys-lru` evicts the least recently used key across all keys. `volatile-lru` only evicts among keys that have a TTL set.

160. **What is database sharding?**
     Horizontally partitioning data across multiple independent database servers using a shard key (e.g., `user_id` hash or region).

161. **What is Read Replication?**
     A primary node handles writes and replicates WAL/binlogs to one or more read replicas that scale read-heavy traffic.

162. **What is optimistic vs pessimistic locking?**
     Optimistic: checks a `version` column on update (fails if modified concurrently). Pessimistic: locks rows with `SELECT ... FOR UPDATE` before modifying.

163. **What is the difference between `JSON` and `JSONB` in PostgreSQL?**
     `JSON` stores exact text (faster writes, preserves whitespace). `JSONB` stores decomposed binary (faster queries, supports indexing with GIN, deduplicates keys).

164. **What is a materialized view?**
     A precomputed query result stored physically on disk for fast reads, refreshed periodically (`REFRESH MATERIALIZED VIEW CONCURRENTLY`).

165. **How do you handle schema migrations with zero downtime?**
     Expand-and-contract pattern: add nullable column -> deploy code writing both -> backfill -> switch reads -> drop old column.

166. **What is a surrogate key vs natural key?**
     Natural key comes from business data (e.g., email/SSN). Surrogate key is an artificial identifier (e.g., UUID or auto-increment integer).

167. **What are UUIDv4 vs UUIDv7 for primary keys?**
     UUIDv4 is completely random, causing B-Tree index fragmentation. UUIDv7 is time-ordered, giving sequential inserts with distributed uniqueness.

168. **What is SQL injection and how do you prevent it?**
     Attackers injecting malicious SQL via unsanitized input. Prevent with parameterized queries / prepared statements and ORMs.

169. **What is `COALESCE()` in SQL?**
     Returns the first non-NULL value from its list of arguments (e.g., `COALESCE(nickname, first_name, 'Guest')`).

170. **What is Elasticsearch typically used for alongside PostgreSQL?**
     Full-text search, fuzzy matching, autocomplete, faceting, and log/event analytics at scale.

---

## 5. APIs, REST, GraphQL & WebSockets (Questions 171–200)

171. **What are the core constraints of REST?**
     Client-server separation, statelessness, cacheability, uniform interface, layered system, and optional code-on-demand.

172. **Explain HTTP methods: GET, POST, PUT, PATCH, DELETE.**
     `GET` (read, safe/idempotent), `POST` (create, not idempotent), `PUT` (full replace, idempotent), `PATCH` (partial update), `DELETE` (remove, idempotent).

173. **What are the key HTTP status code families?**
     `1xx` informational, `2xx` success (`200`, `201`, `204`), `3xx` redirection (`301`, `302`, `304`), `4xx` client error (`400`, `401`, `403`, `404`, `409`, `422`, `429`), `5xx` server error (`500`, `502`, `503`, `504`).

174. **What is the difference between `401 Unauthorized` and `403 Forbidden`?**
     `401` means unauthenticated (missing or invalid credentials). `403` means authenticated, but lacking permission for the resource.

175. **What is the difference between `502 Bad Gateway` and `504 Gateway Timeout`?**
     `502`: upstream server sent an invalid response or crashed. `504`: upstream server took too long to respond.

176. **How do you version REST APIs?**
     URL path (`/api/v1/users`), custom header (`X-API-Version: 1`), or query parameter (`?version=1`).

177. **What is OpenAPI / Swagger?**
     A standardized specification (YAML/JSON) describing REST endpoints, schemas, and auth, enabling interactive docs and SDK generation.

178. **What is GraphQL and how does it compare to REST?**
     A query language where clients request exactly the fields they need through a single endpoint, avoiding over-fetching and under-fetching.

179. **What are GraphQL Queries, Mutations, and Subscriptions?**
     Queries fetch data (read). Mutations modify data (write). Subscriptions push real-time updates over WebSockets.

180. **What is the N+1 problem in GraphQL and how does DataLoader solve it?**
     Field resolvers firing a DB query per item in a list. DataLoader batches and caches lookups within a single request tick.

181. **What is gRPC?**
     A high-performance RPC framework using HTTP/2 and Protocol Buffers (binary serialization), popular for low-latency microservice-to-microservice communication.

182. **Compare WebSockets, Server-Sent Events (SSE), and Long Polling.**
     WebSockets: full-duplex bidirectional persistent connection. SSE: unidirectional server-to-client stream over HTTP. Long Polling: client repeatedly holds HTTP requests open until data arrives.

183. **What is a Webhook?**
     A reverse API where a server sends an HTTP `POST` callback to a registered client URL when an event occurs (e.g., Stripe payment succeeded).

184. **How do you secure Webhooks?**
     Verify HMAC-SHA256 signatures in headers using a shared secret, check timestamps to prevent replay attacks, and return `200` quickly while processing asynchronously.

185. **What is OAuth 2.0?**
     An authorization framework allowing third-party apps to access resources via access tokens without sharing user passwords (e.g., Authorization Code + PKCE flow).

186. **What is OpenID Connect (OIDC)?**
     An authentication layer built on top of OAuth 2.0 that issues an `id_token` (JWT) verifying the user’s identity.

187. **What are HTTP Cookies flags `HttpOnly`, `Secure`, and `SameSite`?**
     `HttpOnly`: blocks JS `document.cookie` access (mitigates XSS). `Secure`: HTTPS only. `SameSite=Lax/Strict`: mitigates CSRF.

188. **What is ETag and HTTP conditional caching?**
     Server returns an `ETag` hash; client sends `If-None-Match`. If unchanged, server responds with `304 Not Modified` and empty body.

189. **What is a CORS Preflight (`OPTIONS`) request?**
     A browser check sent before non-simple cross-origin requests (e.g., `PUT`, `DELETE`, custom headers) to verify allowed methods/headers/origins.

190. **What is HATEOAS?**
     Hypermedia As The Engine Of Application State—embedding navigable links (`_links`) in API responses so clients discover available actions dynamically.

191. **What is the difference between `application/json` and `multipart/form-data`?**
     `application/json` sends structured text payloads. `multipart/form-data` encodes binary files alongside form fields.

192. **What is API Gateway?**
     A single entry point for backend services handling routing, TLS termination, auth, rate limiting, logging, and request transformation.

193. **What is the BFF (Backend for Frontend) pattern?**
     Dedicated lightweight backend services tailored to specific client needs (web vs mobile) that aggregate downstream microservices.

194. **What is `429 Too Many Requests` and `Retry-After`?**
     Indicates the client hit a rate limit; `Retry-After` tells the client how many seconds to wait before retrying.

195. **How does TLS/HTTPS work at a high level?**
     Asymmetric cryptography authenticates the server via certificates and establishes a shared symmetric session key used to encrypt all HTTP traffic.

196. **What is DNS resolution flow?**
     Browser cache -> OS cache -> Recursive resolver -> Root server -> TLD server (`.com`) -> Authoritative nameserver -> returns IP address.

197. **What is HTTP/2 vs HTTP/1.1?**
     HTTP/2 introduces binary framing, multiplexing multiple requests over a single TCP connection, header compression (HPACK), and eliminates HTTP head-of-line blocking.

198. **What is HTTP/3?**
     Built on QUIC over UDP, eliminating TCP head-of-line blocking and reducing connection handshake latency.

199. **What is a Reverse Proxy (e.g., Nginx)?**
     Sits in front of app servers to handle SSL termination, load balancing, static asset serving, gzip compression, and buffering slow clients.

200. **What is structured error handling in APIs (RFC 7807)?**
     Returning consistent JSON error objects containing `type`, `title`, `status`, `detail`, and `instance` (never leaking raw stack traces in production).

---

## 6. Frontend: HTML5, CSS3 & JavaScript (Questions 201–235)

201. **What is semantic HTML and why does it matter?**
     Using meaningful tags (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`) improves accessibility (screen readers), SEO, and maintainability.

202. **What is the CSS Box Model?**
     Content -> Padding -> Border -> Margin. `box-sizing: border-box` includes padding and border inside the declared width/height.

203. **Compare Flexbox and CSS Grid.**
     Flexbox is one-dimensional (row OR column). CSS Grid is two-dimensional (rows AND columns simultaneously).

204. **What is CSS specificity?**
     Weight order determining which rule wins: `!important` > inline styles > IDs (`#`) > classes/attributes/pseudo-classes (`.`) > elements (`div`).

205. **What is the difference between `display: none`, `visibility: hidden`, and `opacity: 0`?**
     `display: none` removes the element from layout. `visibility: hidden` hides it while keeping space. `opacity: 0` makes it transparent while keeping space and click events.

206. **What are `em`, `rem`, `vh`, and `vw`?**
     `em`: relative to parent font-size. `rem`: relative to root `<html>` font-size. `vh`/`vw`: 1% of viewport height/width.

207. **Explain `let`, `const`, and `var` in JavaScript.**
     `var` is function-scoped and hoisted with `undefined`. `let` and `const` are block-scoped with a Temporal Dead Zone (TDZ); `const` prevents reassignment.

208. **What is hoisting in JS?**
     Moving variable and function declarations to the top of their scope during compilation. Function declarations are fully hoisted; `let`/`const` stay in the TDZ.

209. **What is a closure in JavaScript?**
     A function bundled with references to its lexical environment, allowing inner functions to retain access to outer variables after the outer function returns.

210. **Explain the JavaScript Event Loop (Call Stack, Microtasks, Macrotasks).**
     Call stack executes sync code -> drains all Microtasks (`Promise.then`, `queueMicrotask`) -> runs one Macrotask (`setTimeout`, I/O) -> repeats.

211. **What is the difference between `==` and `===` in JS?**
     `==` performs type coercion. `===` checks strict equality (value and type).

212. **What are Promises and `async`/`await`?**
     A Promise represents an eventual value (`pending`, `fulfilled`, `rejected`). `async`/`await` is syntactic sugar over Promises for readable async code.

213. **What is the difference between `Promise.all()`, `Promise.allSettled()`, and `Promise.race()`?**
     `all`: rejects on first rejection. `allSettled`: waits for all and returns status objects. `race`: settles with the first settled promise.

214. **Explain `call()`, `apply()`, and `bind()`.**
     All explicitly set `this`. `call(ctx, a, b)` invokes immediately with comma args; `apply(ctx, [a, b])` with array args; `bind(ctx)` returns a new bound function.

215. **How do arrow functions handle `this` differently?**
     Arrow functions do not have their own `this`; they inherit it lexically from the enclosing scope.

216. **What is Event Bubbling vs Event Capturing?**
     Capturing goes top-down (`window` -> target). Bubbling goes bottom-up (target -> `window`, default).

217. **What is Event Delegation?**
     Attaching a single event listener to a parent element to handle events from dynamic child elements via `event.target`.

218. **What is `debounce` vs `throttle`?**
     Debounce delays execution until `X` ms after the last event (search input). Throttle limits execution to at most once every `X` ms (scroll/resize).

219. **Compare `localStorage`, `sessionStorage`, and `Cookies`.**
     `localStorage`: ~5MB, persists across sessions. `sessionStorage`: ~5MB, cleared when tab closes. Cookies: ~4KB, sent automatically with HTTP requests, support `HttpOnly`/`Secure`.

220. **What is prototypal inheritance?**
     Objects inherit properties and methods directly from other objects via their `[[Prototype]]` chain.

221. **What is the difference between `null` and `undefined`?**
     `undefined`: variable declared but not assigned. `null`: intentional absence of any object value.

222. **What is destructuring and spread/rest (`...`) syntax?**
     Destructuring unpacks arrays/objects into variables. Spread expands iterables/objects; rest collects remaining elements.

223. **What are `map()`, `filter()`, and `reduce()`?**
     `map` transforms each item into a new array. `filter` keeps items matching a predicate. `reduce` folds an array into a single accumulated value.

224. **What is the DOM and Critical Rendering Path?**
     HTML -> DOM + CSSOM -> Render Tree -> Layout -> Paint -> Composite.

225. **What is `<script defer>` vs `<script async>`?**
     `async`: downloads in parallel and executes immediately when ready (order not guaranteed). `defer`: downloads in parallel and executes in order after HTML parsing completes.

226. **What is TypeScript and why use it in full-stack apps?**
     A typed superset of JavaScript that catches bugs at compile time, improves IDE autocomplete, and enforces API contracts across frontend and backend.

227. **In TypeScript, what is `interface` vs `type`?**
     `interface` is extensible and supports declaration merging (ideal for object shapes). `type` supports unions, intersections, tuples, and primitives.

228. **What is `any` vs `unknown` in TypeScript?**
     `any` disables type checking. `unknown` forces type narrowing/checking before use (type-safe alternative).

229. **What are Web Accessibility (a11y) basics?**
     Keyboard navigation, proper focus states, color contrast ratios, alt text on images, semantic HTML, and ARIA attributes when native HTML isn't enough.

230. **What is Core Web Vitals?**
     LCP (Largest Contentful Paint - loading), INP (Interaction to Next Paint - responsiveness), CLS (Cumulative Layout Shift - visual stability).

231. **What is `fetch()` vs `axios`?**
     `fetch` is built into browsers and requires manual `!res.ok` checks and `res.json()`. `axios` offers interceptors, automatic JSON parsing, timeouts, and cancellation helpers.

232. **What is a Service Worker?**
     A background script running separate from the main thread that enables offline caching, PWAs, and push notifications.

233. **What is tree shaking?**
     Dead-code elimination performed by bundlers (Vite, Webpack) on ES modules (`import`/`export`) to reduce final JS bundle size.

234. **What is the Shadow DOM?**
     An encapsulated DOM subtree attached to an element (Web Components) isolating its styles and markup from the rest of the page.

235. **What is reflow vs repaint?**
     Reflow (layout) recalculates element positions/dimensions (expensive). Repaint updates visual styles like color without changing layout.

---

## 7. React & Modern Frontend Architecture (Questions 236–260)

236. **What is React’s Virtual DOM and Reconciliation?**
     A lightweight in-memory JS representation of the DOM. React diffs the previous and next Virtual DOM trees (Fiber architecture) and batches minimal real DOM updates.

237. **Why do lists in React require a unique `key` prop?**
     Keys help React identify which items changed, were added, or removed. Avoid array index keys if list items can be reordered, inserted, or deleted.

238. **What is the difference between `state` and `props`?**
     `props` are read-only inputs passed from parent to child. `state` is mutable data managed internally by a component.

239. **Explain `useState` and functional state updates.**
     Manages component state. Use `setCount(prev => prev + 1)` when the next state depends on the previous state to avoid stale closures.

240. **Explain `useEffect` and its dependency array.**
     Runs side effects (fetching, subscriptions, DOM sync) after render. `[]` runs once on mount; `[a, b]` runs when `a` or `b` change; returning a function performs cleanup.

241. **What is `useRef`?**
     Holds a mutable `.current` value across renders without triggering re-renders, commonly used to access DOM elements or store timer IDs.

242. **Compare `useMemo`, `useCallback`, and `React.memo`.**
     `useMemo` caches a computed value. `useCallback` caches a function reference. `React.memo` memoizes a component to skip re-rendering if props haven't changed.

243. **What is the Context API and its performance pitfall?**
     Avoids prop drilling by sharing data down the tree. Pitfall: when context value changes, every consuming component re-renders (split contexts or use Zustand/Redux for frequent updates).

244. **What is `useReducer`?**
     An alternative to `useState` for complex state logic with multiple sub-values and explicit dispatched actions.

245. **Compare Redux Toolkit, Zustand, and React Query (TanStack Query).**
     Redux Toolkit / Zustand manage global client state. TanStack Query manages server state (caching, background refetching, pagination, mutations).

246. **What are Custom Hooks?**
     Functions starting with `use` that encapsulate and reuse stateful logic across components.

247. **What are the Rules of Hooks?**
     Only call Hooks at the top level (never inside loops, conditions, or nested functions) and only from React function components or custom hooks.

248. **What are controlled vs uncontrolled components?**
     Controlled: form input value is driven by React `state` via `value` + `onChange`. Uncontrolled: DOM holds its own value, accessed via `ref`.

249. **What are Error Boundaries?**
     Class components implementing `getDerivedStateFromError` / `componentDidCatch` to catch JS errors in child component trees and show fallback UI.

250. **What is Code Splitting with `React.lazy` and `Suspense`?**
     Dynamically imports components into separate JS chunks loaded only when needed, reducing initial bundle size.

251. **What is prop drilling and how do you avoid it?**
     Passing props through many intermediate components that don't use them. Solve with component composition (`children`), Context API, or state stores.

252. **What is SSR vs CSR vs SSG?**
     CSR (Client-Side Rendering): browser downloads JS and renders UI. SSR (Server-Side Rendering): server renders HTML per request (better SEO/initial load). SSG (Static Site Generation): HTML built at compile time.

253. **What is React Hydration?**
     Attaching event listeners and React state to server-rendered HTML on the client so it becomes interactive.

254. **What is a `Portal` (`createPortal`) in React?**
     Renders a child component into a DOM node outside the parent component’s hierarchy (ideal for modals, tooltips, and dropdowns).

255. **What is `StrictMode` in React?**
     A dev-only wrapper that double-invokes certain renders/effects to surface impure code, missing cleanups, and deprecated APIs.

256. **What is lifting state up?**
     Moving shared state to the closest common ancestor so sibling components stay synchronized.

257. **How do you prevent race conditions in `useEffect` data fetching?**
     Use an `AbortController` signal or a boolean `cancelled` flag inside the effect cleanup function.

258. **What are React Server Components (RSC)?**
     Components rendered exclusively on the server that send zero JavaScript to the client, enabling direct DB access and smaller bundles.

259. **What is Tailwind CSS and its pros/cons?**
     A utility-first CSS framework generating minimal production CSS. Pros: rapid UI dev, design consistency, no dead CSS. Cons: verbose `className` strings in JSX.

260. **What is optimistic UI update?**
     Updating the UI immediately upon user action (e.g., liking a post) before the server responds, and rolling back if the API call fails.

---

## 8. Testing, Security & Performance (Questions 261–280)

261. **Explain the Testing Pyramid.**
     Many fast Unit tests at the base, moderate Integration tests in the middle, and few End-to-End (E2E) tests at the top.

262. **What are `pytest` fixtures?**
     Reusable setup/teardown functions decorated with `@pytest.fixture` and injected by name into test functions (supporting `function`, `class`, `module`, `session` scopes).

263. **What is `@pytest.mark.parametrize`?**
     Runs the same test function across multiple input/expected-output datasets without duplicating code.

264. **What is mocking (`unittest.mock.patch` / `pytest-mock`)?**
     Replacing external dependencies (APIs, DBs, clocks) with controlled fakes so tests stay fast, isolated, and deterministic.

265. **How do you test React components effectively?**
     Using React Testing Library + Vitest/Jest—testing user-visible behavior (roles, labels, text) rather than internal implementation details.

266. **What is E2E testing (Playwright / Cypress)?**
     Automating a real browser to verify complete user journeys (login, checkout, form submission) across frontend and backend.

267. **What is XSS (Cross-Site Scripting) and how do you prevent it?**
     Injecting malicious scripts into pages viewed by users. Prevent with output escaping (React/Django auto-escape), CSP headers, and avoiding `dangerouslySetInnerHTML`.

268. **What is CSRF (Cross-Site Request Forgery) and how do you prevent it?**
     Tricking a logged-in user’s browser into sending unintended state-changing requests. Prevent with CSRF tokens and `SameSite` cookies.

269. **What is SSRF (Server-Side Request Forgery)?**
     Tricking a backend server into making HTTP requests to internal/metadata endpoints (e.g., AWS `169.254.169.254`). Prevent with URL allowlists and blocking private IP ranges.

270. **How should passwords be stored in a database?**
     Hashed with a slow, salted memory-hard algorithm like Argon2 or bcrypt—never plaintext, MD5, or plain SHA-256.

271. **What is the Principle of Least Privilege?**
     Giving users, services, and DB accounts only the minimum permissions necessary to perform their function.

272. **What is a Content Security Policy (CSP)?**
     An HTTP response header specifying trusted sources for scripts, styles, images, and frames to dramatically reduce XSS impact.

273. **What are secrets management best practices?**
     Never commit `.env` or API keys to Git. Use environment variables injected by secret managers (AWS Secrets Manager, HashiCorp Vault, Doppler).

274. **What is Observability (the 3 pillars)?**
     Logs (discrete events), Metrics (numerical time-series like latency/error rate), and Distributed Traces (following a request across microservices with OpenTelemetry).

275. **What is p50, p95, and p99 latency?**
     Percentiles showing response times: p95 means 95% of requests are faster than this threshold (captures tail latency better than averages).

276. **How do you diagnose a slow API endpoint?**
     Check distributed traces/APM -> inspect DB `EXPLAIN ANALYZE` and N+1 queries -> check external API latency -> profile CPU/memory -> add caching or indexes.

277. **What is `ruff` and `black` in Python tooling?**
     `black` is an opinionated code formatter. `ruff` is an ultra-fast Rust-based linter and formatter replacing Flake8, isort, and Black.

278. **What is a memory leak in Python or JS?**
     In Python: lingering global caches, unclosed resources, or reference cycles with `__del__`. In JS/React: forgotten event listeners, timers, or subscriptions not cleaned up.

279. **What is a Circuit Breaker pattern?**
     Stops calling a failing downstream service for a cooldown period to prevent cascading failures, returning a graceful fallback instead.

280. **What is graceful degradation vs retry with exponential backoff?**
     Graceful degradation keeps core features working with reduced functionality when a dependency fails. Exponential backoff retries transient failures with increasing delays + jitter.

---

## 9. DevOps, Docker, CI/CD & System Design (Questions 281–300)

281. **What is Docker and how does it differ from a Virtual Machine?**
     Docker containers share the host OS kernel and isolate processes via namespaces/cgroups (lightweight, fast startup). VMs virtualize full hardware and run separate guest OSes.

282. **What is a multi-stage Docker build?**
     Using one stage to build/compile dependencies and copying only the final artifacts into a minimal runtime image (e.g., `python:3.12-slim`) for smaller, more secure images.

283. **What is `CMD` vs `ENTRYPOINT` in a Dockerfile?**
     `ENTRYPOINT` sets the main executable that always runs. `CMD` sets default arguments that can be overridden at `docker run`.

284. **What is Docker Compose?**
     A tool to define and run multi-container local stacks (e.g., FastAPI + React + PostgreSQL + Redis + Celery) with a single `compose.yaml`.

285. **What is Kubernetes (K8s) used for?**
     Container orchestration: automated deployment, horizontal pod autoscaling, self-healing, rolling updates, and service discovery across clusters.

286. **What is a CI/CD pipeline?**
     Continuous Integration (auto-lint, type-check, test, build on every PR) and Continuous Delivery/Deployment (automated rollout to staging/production).

287. **Explain Blue-Green vs Canary deployments.**
     Blue-Green switches 100% of traffic from the old environment to the new one for instant rollback. Canary gradually shifts a small percentage (e.g., 5% -> 25% -> 100%) to validate safely.

288. **What is Horizontal vs Vertical scaling?**
     Vertical scaling adds CPU/RAM to one machine. Horizontal scaling adds more instances behind a load balancer.

289. **What is a Load Balancer and L4 vs L7?**
     Distributes incoming traffic across healthy servers. L4 routes at TCP/UDP level; L7 routes at HTTP/HTTPS level (paths, headers, cookies).

290. **What is a CDN (Content Delivery Network)?**
     Geographically distributed edge servers that cache static assets (JS/CSS/images/video) close to users to reduce latency and origin load.

291. **What is the difference between `git merge` and `git rebase`?**
     `merge` preserves history with a merge commit. `rebase` replays commits onto a new base branch for a linear history (avoid rebasing shared public branches).

292. **What is Infrastructure as Code (Terraform)?**
     Defining cloud resources (VPCs, RDS, S3, ECS/EKS) declaratively in version-controlled config files for reproducible environments.

293. **What is a Message Queue (RabbitMQ) vs Event Streaming (Kafka)?**
     RabbitMQ routes messages to workers and deletes them once acknowledged (great for task queues). Kafka stores durable partitioned logs allowing multiple consumer groups to replay events.

294. **What is a Dead Letter Queue (DLQ)?**
     A holding queue where messages/tasks that repeatedly fail processing are moved for inspection and manual replay without blocking healthy traffic.

295. **What is a Health Check endpoint (`/healthz` vs `/readyz`)?**
     Liveness (`/healthz`): verifies the app process is alive. Readiness (`/readyz`): verifies dependencies (DB/Redis) are reachable so the load balancer can send traffic.

296. **How would you design a URL Shortener (like bit.ly)?**
     Generate short Base62 codes from a counter/distributed ID generator, store mappings in Postgres/NoSQL, cache hot redirects in Redis, return HTTP `301`/`302`, and log analytics asynchronously via a queue.

297. **How would you design a distributed Rate Limiter?**
     Use Redis with atomic Lua scripts implementing a Sliding Window Log or Token Bucket keyed by `user_id`/`IP`, returning `429 Too Many Requests` when exhausted.

298. **How would you design a Real-Time Notification System?**
     Ingest events into a message queue -> worker checks user preferences -> fan out via WebSockets/SSE (in-app), FCM/APNs (push), and SES/SendGrid (email).

299. **How would you handle a high-traffic File Upload & Processing pipeline?**
     Generate presigned S3 upload URLs so clients upload directly to S3 -> S3 event triggers SQS/Celery worker -> worker processes/resizes and updates Postgres -> notify client via WebSocket/polling.

300. **What are the top architectural traits of a great Python Full Stack Developer?**
     Clean end-to-end API contracts, strong database/query optimization skills, security-first thinking, automated testing & observability, and the ability to balance simplicity with scalability.