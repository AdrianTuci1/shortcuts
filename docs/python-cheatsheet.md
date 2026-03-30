# Python Cheatsheet

Acest document este gandit ca referinta practica pentru Python folosit in scripting, backend, data work si automatizari.

## 1. Tipuri de baza

| Tip | Exemplu | Observatii |
|---|---|---|
| `int` | `42` | precizie arbitrara |
| `float` | `3.14` | atentie la erori de reprezentare binara |
| `str` | `"hello"` | imutabil |
| `bool` | `True` | subclasa de `int` |
| `list` | `[1, 2, 3]` | ordonata, mutabila |
| `tuple` | `(1, 2)` | ordonata, imutabila |
| `set` | `{1, 2}` | unicitate, fara ordine garantata |
| `dict` | `{"a": 1}` | mapare cheie -> valoare |

## 2. Scurtaturi utile

### Unpacking

```python
a, b = 1, 2
first, *middle, last = [1, 2, 3, 4, 5]
```

### Swap

```python
a, b = b, a
```

### Membership

```python
"x" in {"x", "y"}
2 in [1, 2, 3]
```

### Ternary

```python
status = "adult" if age >= 18 else "minor"
```

## 3. List, set, dict comprehensions

```python
squares = [x * x for x in range(10)]
evens = {x for x in range(20) if x % 2 == 0}
index = {name: i for i, name in enumerate(names)}
```

Cand sunt bune:

- transformari clare
- filtrari scurte
- mapari concise

Cand devin greu de citit:

- mai multe niveluri imbricate
- conditii multe
- logica complexa

## 4. Slicing

```python
arr[:3]
arr[3:]
arr[::2]
arr[::-1]
```

`slice` este elegant, dar pe liste creeaza de obicei o copie.

## 5. Truthiness

Sunt evaluate ca false:

- `False`
- `None`
- `0`
- `0.0`
- `""`
- `[]`
- `{}`
- `set()`

Pattern comun:

```python
if not items:
    ...
```

## 6. `is` vs `==`

- `==` compara valori
- `is` compara identitatea obiectului

```python
a == b
a is b
value is None
```

Regula practica:

- foloseste `is None`
- foloseste `==` pentru egalitate de continut

## 7. Walrus operator `:=`

Permite asignare in expresie.

```python
if (line := file.readline()):
    print(line)
```

Bun pentru:

- loop-uri de citire
- verificari unde vrei sa eviti recalculul

Nu-l forta daca scade claritatea.

## 8. Functii: `*args`, `**kwargs`

```python
def f(a, *args, **kwargs):
    ...
```

- `*args` aduna argumentele pozitionale suplimentare
- `**kwargs` aduna argumentele numite suplimentare

### Keyword-only arguments

```python
def connect(host, *, timeout=5, ssl=True):
    ...
```

Foarte util pentru API-uri clare.

## 9. Iterare eleganta

### `enumerate`

```python
for i, item in enumerate(items, start=1):
    ...
```

### `zip`

```python
for a, b in zip(list_a, list_b):
    ...
```

### `sorted`

```python
sorted(users, key=lambda u: u["age"], reverse=True)
```

### `any` si `all`

```python
any(x > 10 for x in nums)
all(x >= 0 for x in nums)
```

## 10. Generatori

```python
def read_chunks(stream):
    while chunk := stream.read(1024):
        yield chunk
```

Avantaje:

- memorie redusa
- pipeline-uri lazy
- bune pentru fisiere mari si stream-uri

## 11. Context managers

```python
with open("data.txt") as f:
    text = f.read()
```

Rol:

- deschidere si inchidere sigura de resurse
- tranzactii
- lock-uri
- conexiuni

Poti crea unul propriu cu `contextlib.contextmanager`.

## 12. Decoratori

```python
def log_calls(fn):
    def wrapper(*args, **kwargs):
        print(fn.__name__)
        return fn(*args, **kwargs)
    return wrapper
```

Utili pentru:

- logging
- caching
- validare
- masurare de timp
- autentificare

## 13. Structuri foarte utile din `collections`

| Structura | Cand o folosesti |
|---|---|
| `defaultdict` | grupare si initializare implicita |
| `Counter` | frecvente |
| `deque` | coada eficienta la ambele capete |
| `namedtuple` | tuple-uri cu nume de campuri |
| `ChainMap` | compunere de dictionare |

Exemplu:

```python
from collections import Counter, defaultdict, deque
```

## 14. Module utile din standard library

| Modul | Utilitate |
|---|---|
| `pathlib` | lucrul elegant cu fisiere si directoare |
| `itertools` | combinatii, chaining, iteratie avansata |
| `functools` | `lru_cache`, `partial`, `reduce` |
| `dataclasses` | modele de date simple |
| `typing` | type hints |
| `datetime` | date si timp |
| `json` | serializare |
| `subprocess` | rulare procese externe |
| `asyncio` | I/O concurent |

## 15. `dataclass`

```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int
```

Buna pentru:

- DTO-uri
- modele simple de configurare
- rezultate structurate

## 16. Type hints

```python
from typing import Iterable

def total(values: Iterable[int]) -> int:
    return sum(values)
```

Ajuta la:

- claritate
- IDE support
- verificare cu mypy sau pyright

## 17. Exceptii

```python
try:
    risky()
except ValueError as exc:
    ...
finally:
    cleanup()
```

Reguli bune:

- prinde exceptii specifice
- nu ascunde erorile fara logging
- foloseste exceptii pentru situatii exceptionale, nu pentru control-flow obisnuit

## 18. Fisiere si cai cu `pathlib`

```python
from pathlib import Path

root = Path("data")
for file in root.glob("*.csv"):
    print(file.name)
```

`pathlib` este de obicei mai clar decat `os.path`.

## 19. `itertools` esential

```python
from itertools import chain, combinations, groupby
```

Foarte util pentru:

- combinatii
- iterare fara copii inutile
- pipeline-uri lazy

## 20. Async basics

```python
import asyncio

async def fetch():
    await asyncio.sleep(1)

asyncio.run(fetch())
```

Cand il folosesti:

- multe operatii I/O bound
- API calls
- sockets
- task-uri concurente, nu CPU-heavy

Pentru CPU-bound, gandeste-te la multiprocessing sau executors.

## 21. Pattern-uri utile in data engineering si scripting

### Citire sigura din dict

```python
timeout = cfg.get("timeout", 30)
```

### Sortare dupa mai multe chei

```python
users.sort(key=lambda u: (u["team"], u["name"]))
```

### Grupare rapida

```python
groups = defaultdict(list)
for row in rows:
    groups[row["country"]].append(row)
```

### Cache simplu

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def fib(n: int) -> int:
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)
```

## 22. Checklist rapid de stil

- foloseste nume clare
- prefera `pathlib` pentru fisiere
- scrie functii mici si testabile
- foloseste comprehensions doar cand raman usor de citit
- foloseste type hints in codul care traieste mult
- separa I/O de logica de business
- nu abuza de metaprogramare daca o bucla simpla este suficienta
