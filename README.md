# Py by Example — A Comprehensive, Practical Guide

A practical, example‑first reference for modern Python (3.11+). Each section shows a tiny, runnable snippet you can paste into a file and run.

> How to run examples
>
> 1. Create & activate a virtual env (optional but recommended):
>
>    ```bash
>    python3 -m venv .venv
>    source .venv/bin/activate  # Windows: .venv\Scripts\activate
>    python -V                  # ensure 3.11+
>    ```
>
> 2. Save a snippet to `example.py`, then run: `python example.py`
>
> 3. For third‑party libraries (e.g., `requests`, `httpx`, `fastapi`, `pytest`), install as needed:
>
>    ```bash
>    python -m pip install requests httpx fastapi uvicorn pytest python-dotenv SQLAlchemy
>    ```

---

## Table of Contents

1. [Hello, Python](#hello-python)
2. [Numbers & Math](#numbers--math)
3. [Strings & Formatting](#strings--formatting)
4. [Collections (list/tuple/set/dict)](#collections-listtuplesetdict)
5. [Control Flow (if/for/while/match)](#control-flow-ifforwhilematch)
6. [Functions, Args, Type Hints](#functions-args-type-hints)
7. [Comprehensions & Generators](#comprehensions--generators)
8. [Modules, Packages, `__main__` & venv](#modules-packages-__main__--venv)
9. [Files, Paths, JSON/CSV/YAML, Zip/Gzip](#files-paths-jsoncsvyaml-zipgzip)
10. [Errors & Exceptions](#errors--exceptions)
11. [OOP: Classes, Dataclasses, Dunder](#oop-classes-dataclasses-dunder)
12. [Concurrency: threads, processes, asyncio](#concurrency-threads-processes-asyncio)
13. [HTTP: requests/httpx & a tiny API (FastAPI)](#http-requestshttpx--a-tiny-api-fastapi)
14. [Command‑line apps (argparse & click)](#commandline-apps-argparse--click)
15. [Subprocess](#subprocess)
16. [Dates, Times & Timezones](#dates-times--timezones)
17. [Regex](#regex)
18. [Logging](#logging)
19. [Configuration via Env Vars & .env](#configuration-via-env-vars--env)
20. [Testing with pytest](#testing-with-pytest)
21. [Static Typing: `typing`, `Protocol`, `mypy`](#static-typing-typing-protocol-mypy)
22. [Packaging with `pyproject.toml`](#packaging-with-pyprojecttoml)
23. [SQLite & SQLAlchemy](#sqlite--sqlalchemy)
24. [Itertools & Functools gems](#itertools--functools-gems)
25. [Context Managers](#context-managers)

---

## 1) Hello, Python

```python
print("hello, python")

# Executable script on Unix:
#   #!/usr/bin/env python3
#   print("hi")
#   chmod +x script.py && ./script.py
```

---

## 2) Numbers & Math

```python
import math, decimal, fractions, random

x = 10
pi = math.pi
root2 = math.sqrt(2)

# precise decimals
price = decimal.Decimal("19.99") * 3

# rational arithmetic
half = fractions.Fraction(1, 2)
third = fractions.Fraction(1, 3)
sum_frac = half + third  # 5/6

# random
r = random.randint(1, 6)
print(x, round(pi, 3), root2, price, sum_frac, r)
```

---

## 3) Strings & Formatting

```python
name = "Ada"
lang = "Python"

# f-strings
print(f"Hello {name}, welcome to {lang} {3+8}!")

# slicing & methods
s = "  spam & eggs  "
print(s.strip().upper().replace(" ", "-"))  # SPAM-&-EGGS

# formatting numbers
n = 1234.5678
print(f"{n:,.2f}")          # 1,234.57
print("{:08b}".format(13))  # 00001101
```

---

## 4) Collections (list/tuple/set/dict)

```python
from collections import Counter, defaultdict, deque
import heapq

# list
nums = [3, 1, 2]
nums.append(4)
nums.sort(reverse=True)

# tuple (immutable)
pt = (10, 20)

# set (unique members)
tags = {"py", "etl", "py"}

# dict
user = {"id": 1, "name": "Rannie"}
user["role"] = "Head of Eng"

# counting
c = Counter("hello world")

# defaultdict
freq = defaultdict(int)
for w in ["a", "b", "a"]:
    freq[w] += 1

# deque (fast append/pop both ends)
d = deque([1,2,3]); d.appendleft(0); d.pop()

# heap (priority queue)
h = []
heapq.heappush(h, 5); heapq.heappush(h, 1); heapq.heappush(h, 3)
print(heapq.heappop(h))  # 1
```

---

## 5) Control Flow (if/for/while/match)

```python
x = 42
if x > 50:
    print("big")
elif 20 <= x <= 50:
    print("mid")
else:
    print("small")

for i, v in enumerate([10, 20, 30], start=1):
    print(i, v)

for a, b in zip([1,2], ["x","y"]):
    print(a, b)

# loop else runs if no break
for n in [1,2,3]:
    if n == 99:
        break
else:
    print("no break occurred")

# pattern matching (3.10+)
http_status = 404
match http_status:
    case 200 | 201:
        print("ok")
    case 400:
        print("bad request")
    case 404:
        print("not found")
    case _:
        print("other")
```

---

## 6) Functions, Args, Type Hints

```python
from __future__ import annotations
from typing import Any, Iterable

# default args, *args, **kwargs
def greet(name: str = "World", *extras: str, cap: bool = False, **meta: Any) -> str:
    msg = f"Hello {name} {' '.join(extras)}".strip()
    if cap:
        msg = msg.upper()
    if meta.get("punct"):
        msg += meta["punct"]
    return msg

print(greet("Ada", "Lovelace", cap=True, punct="!"))

# closures

def make_adder(delta: int):
    def add(x: int) -> int:
        return x + delta
    return add

add5 = make_adder(5)
print(add5(10))  # 15

# iterable typing

def total(xs: Iterable[int]) -> int:
    return sum(xs)
print(total([1,2,3]))
```

---

## 7) Comprehensions & Generators

```python
# list/dict/set comprehensions
squares = [n*n for n in range(6)]
parity = {n: ("even" if n%2==0 else "odd") for n in range(5)}
uniq = {c for c in "abracadabra"}

# generator expression (lazy)
first_three = (n for n in range(10) if n < 3)
print(list(first_three))

# generator function

def countdown(n: int):
    while n > 0:
        yield n
        n -= 1

for n in countdown(3):
    print(n)
```

---

## 8) Modules, Packages, `__main__` & venv

```python
# project/
# ├── app/
# │   ├── __init__.py
# │   └── core.py
# └── main.py

# app/core.py
VALUE = 123

# main.py
from app import core

def main():
    print(core.VALUE)

if __name__ == "__main__":
    main()
```

> Virtual Envs: `python -m venv .venv && source .venv/bin/activate`

---

## 9) Files, Paths, JSON/CSV/YAML, Zip/Gzip

```python
from pathlib import Path
import json, csv, gzip, zipfile

p = Path("data.txt")
p.write_text("hello\n")
print(p.read_text())

# JSON
obj = {"id": 1, "tags": ["py", "etl"]}
Path("data.json").write_text(json.dumps(obj, indent=2))
print(json.loads(Path("data.json").read_text())["tags"])  # ['py', 'etl']

# CSV
rows = [["id","score"],[1,98],[2,87]]
with open("scores.csv", "w", newline="") as f:
    writer = csv.writer(f); writer.writerows(rows)

# Gzip
with gzip.open("hello.txt.gz", "wt") as f:
    f.write("hi gz")

# Zip multiple files
with zipfile.ZipFile("bundle.zip", "w") as z:
    z.write("data.txt"); z.write("scores.csv")
```

> YAML (third‑party): `python -m pip install pyyaml`
>
> ```python
> import yaml
> data = yaml.safe_load("""name: Ada\nskills: [math, code]\n""")
> print(data)
> ```

---

## 10) Errors & Exceptions

```python
class ParseError(Exception):
    pass

try:
    x = int("not-a-number")
except ValueError as e:
    raise ParseError("bad integer") from e
else:
    print("parsed ok")
finally:
    print("always runs")
```

---

## 11) OOP: Classes, Dataclasses, Dunder

```python
from dataclasses import dataclass

class Account:
    def __init__(self, owner: str, balance: float = 0.0):
        self.owner = owner
        self.balance = balance
    def deposit(self, amt: float):
        self.balance += amt
    def __repr__(self):
        return f"Account({self.owner!r}, balance={self.balance})"

@dataclass
class User:
    id: int
    name: str
    is_admin: bool = False

u = User(1, "Rannie")
a = Account("ops", 100); a.deposit(25)
print(u, a)
```

---

## 12) Concurrency: threads, processes, asyncio

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed
import time, asyncio

# Threads (I/O-bound)

def fetch(n: int) -> str:
    time.sleep(0.2)
    return f"done {n}"

with ThreadPoolExecutor(max_workers=4) as ex:
    futs = [ex.submit(fetch, i) for i in range(6)]
    for f in as_completed(futs):
        print(f.result())

# Processes (CPU-bound)

def fib(n: int) -> int:
    return n if n < 2 else fib(n-1)+fib(n-2)

with ProcessPoolExecutor() as ex:
    print(list(ex.map(fib, [20, 22, 24])))

# asyncio (single-threaded, cooperative)
async def do_task(i: int) -> str:
    await asyncio.sleep(0.2)
    return f"async {i}"

async def main():
    results = await asyncio.gather(*(do_task(i) for i in range(5)))
    print(results)

asyncio.run(main())
```

> Rule of thumb: threads for I/O, processes for CPU; asyncio for high‑concurrency I/O without blocking.

---

## 13) HTTP: requests/httpx & a tiny API (FastAPI)

**Client (sync):**

```python
import requests
resp = requests.get("https://httpbin.org/get", params={"q":"python"}, timeout=5)
print(resp.status_code, resp.json()["args"])  # 200 {'q': 'python'}
```

**Client (async):**

```python
import asyncio, httpx

async def main():
    async with httpx.AsyncClient(timeout=5) as client:
        r = await client.get("https://httpbin.org/json")
        print(r.status_code, r.headers.get("content-type"))

asyncio.run(main())
```

**Tiny API (FastAPI):**

```python
# save as api.py, then: uvicorn api:app --reload
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    id: int
    name: str

@app.get("/ping")
def ping():
    return {"pong": True}

_db: dict[int, Item] = {}

@app.post("/items")
def create_item(item: Item):
    _db[item.id] = item
    return item

@app.get("/items/{item_id}")
def read_item(item_id: int):
    return _db.get(item_id)
```

---

## 14) Command‑line apps (argparse & click)

**argparse (stdlib):**

```python
# cli.py
import argparse

p = argparse.ArgumentParser()
p.add_argument("name")
p.add_argument("--shout", action="store_true")
args = p.parse_args()
msg = f"Hello {args.name}"
print(msg.upper() if args.shout else msg)

# run: python cli.py Ada --shout
```

**click (third‑party):**

```python
# python -m pip install click
import click

@click.group()
def cli():
    pass

@cli.command()
@click.argument("x", type=int)
@click.argument("y", type=int)
def add(x, y):
    """Add two numbers."""
    click.echo(x + y)

if __name__ == "__main__":
    cli()
```

---

## 15) Subprocess

```python
import subprocess

out = subprocess.run(
    ["echo", "hello"],
    capture_output=True,
    text=True,
    check=True,
)
print(out.stdout.strip())
```

---

## 16) Dates, Times & Timezones

```python
from datetime import datetime, timedelta
from zoneinfo import ZoneInfo  # 3.9+

now_utc = datetime.now(tz=ZoneInfo("UTC"))
now_mnl = now_utc.astimezone(ZoneInfo("Asia/Manila"))
print(now_mnl.isoformat())

# parse/format
stamp = datetime.strptime("2025-09-08 14:30", "%Y-%m-%d %H:%M")
print(stamp + timedelta(days=7))
```

---

## 17) Regex

```python
import re
text = "error: code=500 msg=boom"
m = re.search(r"code=(\d+)", text)
print(m.group(1))  # 500

print(re.sub(r"error", "warn", text))
```

---

## 18) Logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
logger = logging.getLogger("app")

logger.info("service started")
try:
    1/0
except ZeroDivisionError:
    logger.exception("boom")
```

---

## 19) Configuration via Env Vars & .env

```python
import os
from dotenv import load_dotenv  # python -m pip install python-dotenv

load_dotenv()  # reads .env if present
DB_URL = os.environ.get("DATABASE_URL", "sqlite:///example.db")
print(DB_URL)
```

**.env**

```dotenv
DATABASE_URL=postgresql://user:pass@localhost:5432/app
```

---

## 20) Testing with pytest

```python
# test_sample.py
import pytest

def add(x, y):
    return x + y

@pytest.mark.parametrize("x,y,ans", [(1,2,3),(0,0,0)])
def test_add(x, y, ans):
    assert add(x,y) == ans
```

Run: `pytest -q`

---

## 21) Static Typing: `typing`, `Protocol`, `mypy`

```python
from typing import Protocol, runtime_checkable, Optional, TypedDict
from dataclasses import dataclass

@runtime_checkable
class Greeter(Protocol):
    def greet(self, name: str) -> str: ...

@dataclass
class SimpleGreeter:
    prefix: str = "Hello"
    def greet(self, name: str) -> str:
        return f"{self.prefix} {name}"

def welcome(g: Greeter, name: str, title: Optional[str] = None) -> str:
    full = f"{title} {name}" if title else name
    return g.greet(full)

print(welcome(SimpleGreeter(), "Ada", title="Dr."))

class UserTD(TypedDict):
    id: int
    name: str

u: UserTD = {"id": 1, "name": "Rannie"}
```

Type‑check: `python -m pip install mypy && mypy yourfile.py`

---

## 22) Packaging with `pyproject.toml`

**Minimal package layout:**

```
project/
├─ pyproject.toml
├─ src/
│  └─ mypkg/
│     ├─ __init__.py
│     └─ cli.py
└─ README.md
```

**pyproject.toml (setuptools example):**

```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "mypkg"
version = "0.1.0"
description = "Demo package"
readme = "README.md"
requires-python = ">=3.11"
dependencies = ["requests"]

[project.scripts]
mypkg = "mypkg.cli:main"
```

**src/mypkg/cli.py**

```python
def main():
    print("mypkg CLI")
```

Build & install locally:

```bash
python -m pip install build
python -m build
python -m pip install dist/mypkg-0.1.0-py3-none-any.whl
mypkg
```

---

## 23) SQLite & SQLAlchemy

**Stdlib SQLite:**

```python
import sqlite3

con = sqlite3.connect(":memory:")
cur = con.cursor()
cur.execute("CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT)")
cur.execute("INSERT INTO users(name) VALUES (?)", ("Ada",))
con.commit()
rows = cur.execute("SELECT id, name FROM users").fetchall()
print(rows)
```

**SQLAlchemy 2.x ORM:**

```python
from typing import List
from dataclasses import dataclass
from sqlalchemy import create_engine, Integer, String, select
from sqlalchemy.orm import DeclarativeBase, mapped_column, Mapped, Session

engine = create_engine("sqlite+pysqlite:///:memory:", echo=False)

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    name: Mapped[str] = mapped_column(String)

Base.metadata.create_all(engine)

with Session(engine) as s:
    s.add_all([User(name="Ada"), User(name="Grace")])
    s.commit()
    names = s.scalars(select(User.name)).all()
    print(names)
```

---

## 24) Itertools & Functools gems

```python
import itertools as it
from functools import lru_cache

# groupby (needs pre-sorted key)
people = [
  {"team":"A","name":"Ana"},
  {"team":"A","name":"Al"},
  {"team":"B","name":"Bo"},
]
for team, group in it.groupby(sorted(people, key=lambda p: p["team"]), key=lambda p: p["team"]):
    print(team, [p["name"] for p in group])

# accumulate
print(list(it.accumulate([1,2,3,4])))  # [1,3,6,10]

# memoization
@lru_cache(maxsize=256)
def fib(n: int) -> int:
    return n if n<2 else fib(n-1)+fib(n-2)
print(fib(30))
```

---

## 25) Context Managers

```python
# with open(...) is a context manager
with open("log.txt", "w") as f:
    f.write("hello")

# custom context manager using class
class Timer:
    import time
    def __enter__(self):
        from time import perf_counter
        self.t0 = perf_counter(); return self
    def __exit__(self, exc_type, exc, tb):
        from time import perf_counter
        self.elapsed = perf_counter() - self.t0
        print(f"took {self.elapsed:.3f}s")
        return False  # don't suppress exceptions

with Timer():
    sum(range(1_000_000))

# contextlib.contextmanager
from contextlib import contextmanager

@contextmanager
def open_upper(path: str):
    f = open(path, "r")
    try:
        yield (line.upper() for line in f)
    finally:
        f.close()

# usage:
# with open_upper("data.txt") as lines:
#     for line in lines:
#         print(line)
```

---

### Where to go next

* Cookbook‑style tips: `collections`, `itertools`, `functools`, `pathlib`, `concurrent.futures` docs
* Web APIs: FastAPI + Pydantic, Django REST Framework
* Data: Pandas/Polars, DuckDB, PySpark
* ML: scikit‑learn, XGBoost, LightGBM

> Use this as a living doc. Add your own sections (e.g., ETL pipelines, data validation, task queues) following the same example‑first style.

---

## Sources & Further Reading

### Core Python (official)

* Python 3 Tutorial – docs.python.org: [https://docs.python.org/3/tutorial/](https://docs.python.org/3/tutorial/)
* Python 3 Standard Library – index: [https://docs.python.org/3/library/](https://docs.python.org/3/library/)
* Virtual Environments (`venv`): [https://docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html)
* Modules & Packages: [https://docs.python.org/3/tutorial/modules.html](https://docs.python.org/3/tutorial/modules.html)

### By Section / Topic

**(2) Numbers & Math**

* `math`: [https://docs.python.org/3/library/math.html](https://docs.python.org/3/library/math.html)
* `decimal`: [https://docs.python.org/3/library/decimal.html](https://docs.python.org/3/library/decimal.html)
* `fractions`: [https://docs.python.org/3/library/fractions.html](https://docs.python.org/3/library/fractions.html)
* `random`: [https://docs.python.org/3/library/random.html](https://docs.python.org/3/library/random.html)

**(3) Strings & Formatting**

* Formatted string literals (f-strings): [https://docs.python.org/3/reference/lexical\_analysis.html#f-strings](https://docs.python.org/3/reference/lexical_analysis.html#f-strings)
* Text sequence type & methods: [https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str)
* Format specification mini-language: [https://docs.python.org/3/library/string.html#format-specification-mini-language](https://docs.python.org/3/library/string.html#format-specification-mini-language)

**(4) Collections**

* `collections` (Counter, defaultdict, deque): [https://docs.python.org/3/library/collections.html](https://docs.python.org/3/library/collections.html)
* `heapq`: [https://docs.python.org/3/library/heapq.html](https://docs.python.org/3/library/heapq.html)

**(5) Control Flow / Pattern Matching**

* `if/for/while`: [https://docs.python.org/3/tutorial/controlflow.html](https://docs.python.org/3/tutorial/controlflow.html)
* `match` statement: [https://docs.python.org/3/reference/compound\_stmts.html#the-match-statement](https://docs.python.org/3/reference/compound_stmts.html#the-match-statement)

**(6) Functions & Type Hints**

* Function defs & call semantics: [https://docs.python.org/3/reference/compound\_stmts.html#function-definitions](https://docs.python.org/3/reference/compound_stmts.html#function-definitions)
* `typing` module: [https://docs.python.org/3/library/typing.html](https://docs.python.org/3/library/typing.html)

**(7) Comprehensions & Generators**

* Comprehensions: [https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions)
* Generator expressions & functions: [https://docs.python.org/3/reference/expressions.html#generator-expressions](https://docs.python.org/3/reference/expressions.html#generator-expressions)

**(8) Packages & `__main__`**

* `__main__` and execution: [https://docs.python.org/3/library/\_\_main\_\_.html](https://docs.python.org/3/library/__main__.html)

**(9) Files, Paths, JSON/CSV/YAML, Zip/Gzip**

* `pathlib`: [https://docs.python.org/3/library/pathlib.html](https://docs.python.org/3/library/pathlib.html)
* `json`: [https://docs.python.org/3/library/json.html](https://docs.python.org/3/library/json.html)
* `csv`: [https://docs.python.org/3/library/csv.html](https://docs.python.org/3/library/csv.html)
* `gzip`: [https://docs.python.org/3/library/gzip.html](https://docs.python.org/3/library/gzip.html)
* `zipfile`: [https://docs.python.org/3/library/zipfile.html](https://docs.python.org/3/library/zipfile.html)
* PyYAML docs: [https://pyyaml.org/wiki/PyYAMLDocumentation](https://pyyaml.org/wiki/PyYAMLDocumentation)

**(10) Errors & Exceptions**

* Exceptions: [https://docs.python.org/3/tutorial/errors.html](https://docs.python.org/3/tutorial/errors.html)

**(11) OOP & Dataclasses**

* Classes: [https://docs.python.org/3/tutorial/classes.html](https://docs.python.org/3/tutorial/classes.html)
* `dataclasses`: [https://docs.python.org/3/library/dataclasses.html](https://docs.python.org/3/library/dataclasses.html)

**(12) Concurrency (threads/processes/asyncio)**

* `concurrent.futures`: [https://docs.python.org/3/library/concurrent.futures.html](https://docs.python.org/3/library/concurrent.futures.html)
* `asyncio`: [https://docs.python.org/3/library/asyncio.html](https://docs.python.org/3/library/asyncio.html)

**(13) HTTP Clients & FastAPI**

* Requests: [https://requests.readthedocs.io/](https://requests.readthedocs.io/)
* HTTPX: [https://www.python-httpx.org/](https://www.python-httpx.org/)
* FastAPI: [https://fastapi.tiangolo.com/](https://fastapi.tiangolo.com/)
* Pydantic v2: [https://docs.pydantic.dev/latest/](https://docs.pydantic.dev/latest/)
* Uvicorn: [https://www.uvicorn.org/](https://www.uvicorn.org/)

**(14) Command‑line Apps**

* `argparse`: [https://docs.python.org/3/library/argparse.html](https://docs.python.org/3/library/argparse.html)
* Click: [https://click.palletsprojects.com/](https://click.palletsprojects.com/)

**(15) Subprocess**

* `subprocess`: [https://docs.python.org/3/library/subprocess.html](https://docs.python.org/3/library/subprocess.html)

**(16) Dates, Times & Timezones**

* `datetime`: [https://docs.python.org/3/library/datetime.html](https://docs.python.org/3/library/datetime.html)
* `zoneinfo`: [https://docs.python.org/3/library/zoneinfo.html](https://docs.python.org/3/library/zoneinfo.html)

**(17) Regex**

* `re`: [https://docs.python.org/3/library/re.html](https://docs.python.org/3/library/re.html)

**(18) Logging**

* `logging`: [https://docs.python.org/3/library/logging.html](https://docs.python.org/3/library/logging.html)

**(19) Configuration**

* `os` (env vars): [https://docs.python.org/3/library/os.html#os.environ](https://docs.python.org/3/library/os.html#os.environ)
* python-dotenv (README): [https://github.com/theskumar/python-dotenv](https://github.com/theskumar/python-dotenv)

**(20) Testing**

* pytest: [https://docs.pytest.org/](https://docs.pytest.org/)

**(21) Static Typing**

* `typing` (Protocols, TypedDict, etc.): [https://docs.python.org/3/library/typing.html](https://docs.python.org/3/library/typing.html)
* mypy: [https://mypy.readthedocs.io/](https://mypy.readthedocs.io/)

**(22) Packaging & `pyproject.toml`**

* Packaging Python Projects (PyPA): [https://packaging.python.org/en/latest/tutorials/packaging-projects/](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
* PEP 621 – Project metadata in `pyproject.toml`: [https://peps.python.org/pep-0621/](https://peps.python.org/pep-0621/)
* Setuptools `pyproject.toml` user guide: [https://setuptools.pypa.io/en/latest/userguide/pyproject\_config.html](https://setuptools.pypa.io/en/latest/userguide/pyproject_config.html)

**(23) SQLite & SQLAlchemy**

* `sqlite3`: [https://docs.python.org/3/library/sqlite3.html](https://docs.python.org/3/library/sqlite3.html)
* SQLAlchemy 2.x ORM: [https://docs.sqlalchemy.org/en/20/](https://docs.sqlalchemy.org/en/20/)

**(24) Itertools & Functools**

* `itertools`: [https://docs.python.org/3/library/itertools.html](https://docs.python.org/3/library/itertools.html)
* `functools` (incl. `lru_cache`): [https://docs.python.org/3/library/functools.html](https://docs.python.org/3/library/functools.html)

**(25) Context Managers**

* `contextlib`: [https://docs.python.org/3/library/contextlib.html](https://docs.python.org/3/library/contextlib.html)

### Extras & Style

* PEP 8 – Style Guide for Python Code: [https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/)
* Real Python (quality tutorials): [https://realpython.com/](https://realpython.com/)
