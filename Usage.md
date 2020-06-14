```shell
$ unimport [sources [sources ...]]
```

_If you do not get any output, congratulations means there is no unused import in your
project._

#### Let's with example with simple a Python code

**example.py**

```python
import t
from l import t
from x import y, z, t

def function(f=t):
    import x
    return f

from i import t, ii

print(t)
```

### `--check` flag

> Prints which file the unused imports are in.

When the `--diff`, `--permission` and `--remove` flags are used, the `--check` flag set
as `False` If you still want to see the results, use the `--check` flag.

#### Usage

- `$ unimport example.py`
- `$ unimport example.py --check`
- `$ unimport example.py --diff --check`
- `$ unimport example.py --check --diff --remove`

```shell
$ unimport example.py

t at example.py:1
t at example.py:2
y at example.py:3
z at example.py:3
x at example.py:6
ii at example.py:9
```

### `-d, --diff` flag

> Prints a diff of all the changes unimport would make to a file.

#### Usage

- `$ unimport example.py -d`
- `$ unimport example.py --diff`

```python
$ unimport example.py -d
--- example.py

+++

@@ -1,11 +1,8 @@

-import t
-from l import t
-from x import y, z, t
+from x import t

 def function(f=t):
-    import x
     return f

-from i import t, ii
+from i import t

print(t)
```

### `-p, --permission` flag

> Refactor permission after see diff.

#### Usage

- `$ unimport example.py -p`
- `$ unimport example.py --permission`

```python
$ unimport example.py -p
--- example.py

+++

@@ -1,11 +1,8 @@

-import t
-from l import t
-from x import y, z, t
+from x import t

 def function(f=t):
-    import x
     return f

-from i import t, ii
+from i import t

 print(t)
Apply suggested changes to 'example.py' [Y/n/q] ? >
```

## `-r, --remove` flag

> remove unused imports automatically.

#### Usage

- `$ unimport example.py -r`
- `$ unimport example.py --remove`

`$ unimport example.py -r`

```python
from x import t

def function(f=t):
    return f

from i import t

print(t)
```

### `--show-error` flag

> Show or don't show errors captured during static analysis.

Use this flag if you want to see errors ( like `SyntaxError` ) during analysis.

#### Usage

- `$ unimport example.py --show-error`

### `--include-star-import` flag

> Include star imports during scanning and refactor.

**/example.py**

```python
from os import *

for i in walk("."):
  print(i)
```

```shell
$ unimport example.py --include-star-import

os at example.py:1 from os import walk
```

```shell
$ unimport example.py --include-star-import --diff
--- example.py

+++

@@ -1,4 +1,4 @@

-from os import *
+from os import walk

 for i in walk("."):
   print(i)
```

### Typing Comments

**This feature is only available for python 3.8.**

Imports in the example below aren't flag as unused by import.

```python
from typing import Any
from typing import Tuple
from typing import Union
def function(a, b):
    # type: (Any, str) -> Union[Tuple[None, None], Tuple[str, str]]
    pass
```

For more information

[PEP 526 - Syntax for Variable Annotations](https://www.python.org/dev/peps/pep-0526/)

### Skip Import

Leave '# unimport: skip' or '# noqa' at the end of the line to skip imports **for
example:**

```python
import x # unimport:skip
```

```python
from x import ( # noqa
  t, y,
  f, r
)
```

### `__all__`

Unimport looks at the items in the `__all__` list, if it matches the imports, marks it
as being used.

```python
import os

__all__ = ["os"] # this import is used and umimport can understand
```
