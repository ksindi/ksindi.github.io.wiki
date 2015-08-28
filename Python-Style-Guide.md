_Placeholder_

This style follows the [Google Python Style Guide](http://google-styleguide.googlecode.com/svn/trunk/pyguide.html); this document describes only those respects in which the style from what is laid out in that document.

# Summary

- When in doubt refer to Effective Python, PEP8, PyCharm or Clean Code

- Python Language Rules
  -  Imports: Import only modules and only by name __(no wildcard imports)__
  -  Function Arguments: Pass positional arguments positionally and keyword arguments by keyword.

- Python Style Rules
- Programs are much easier to maintain when all files have a consistent style. Here is the canonical Python style.

-  Indentation: 4 spaces (**no tabs**)
-  Interpreter: either omitted or `#!/usr/bin/python`
-  Imports grouping, order and sorting: One per line, grouped and ordered by packages, sorted alphabetically
-  Naming: *`foo_bar.py` not `foo-bar.py`

# Python Language Rules
## Imports


Imports are always put at the top of the file, just after any module comments and `__doc__` strings and before module globals and constants. Imports should be grouped with the order being most generic to least generic:

-   standard library imports
-   third-party library imports
-   Google App Engine imports
-   django framework imports
-   SoC framework imports
-   SoC-based module imports
-   application specific imports
-   imports from "tests/" - test utilities and Melange-specific test modules

Sorting should be done alphabetically.

Resolution of clashing names between soc-framework and soc-module modules should be done by prefixing the soc-module module with the name of the soc-module from which it was imported:

foo_utils and bar_utils


### Group and order
```
import os  # python level modules
import sys  # notice they are separate

import numpy as np  # PyPI libraries

from models.graphics import views as graphics_views  # custom libraries
```

Even if the module is in the same package, do not directly import the module without the full package name. This might cause the package to be imported twice and have unintended side effects.

# Function Arguments
TODO

## Python 3 Compatability
TODO

## Python Style Rules

## Use __all__ to surface modules

### Indentation

Indent your code blocks with 4 spaces.

## Naming

### Names to avoid[](#Names_to_avoid)

-   single character names, except for counters or iterators
-   dashes (`-`) in any package/module name
-   `__double_leading_and_trailing_underscore__` names (reserved by Python)

### Naming convention[](#Naming_convention)

*Note that some naming conventions differ from [PEP8](http://www.python.org/dev/peps/pep-0008/) and instead follow the original Google Python Style guide from which this style guide originated.*

-   "Internal" means internal to a module or protected or private within a class.
-   Prepending a single underscore (`_`) has some support for protecting module variables and functions (not included with `import * from`).
-   Prepending a double underscore (`__`) to an instance variable or method effectively serves to make the variable or method private to its class (using name mangling).
-   Place related classes and top-level functions together in a module. Unlike Java, there is no need to limit yourself to one class per module. However, make sure the classes and top-level functions in the same module have [high cohesion](http://en.wikipedia.org/wiki/Cohesion_(computer_science)).
-   Use `CapWords` for class names, but `lower_with_under.py` for module names.

## Naming examples

|**Type**|**Public**|**Internal**|
|*Packages*|`lower_with_under`||
|*Modules*|`lower_with_under`|`_lower_with_under`|
|*Classes*|`CapWords`|`_CapWords`|
|*Exceptions*|`CapWords`||
|*Functions*|`firstLowerCapWords()`|`_firstLowerCapWords()`|
|*Global/Class Constants*|`CAPS_WITH_UNDER`|`_CAPS_WITH_UNDER`|
|*Global/Class Variables*|`lower_with_under`|`_lower_with_under`|
|*Instance Variables*|`lower_with_under`|`_lower_with_under` *(protected)* or `__lower_with_under` *(private)*|
|*Method Names*<sup>\*</sup>|`firstLowerCapWords()`|`_firstLowerCapWords()` *(protected)* or `__firstLowerCapWords()` *(private)*|
|*Function/Method Parameters*|`lower_with_under`||
|*Local Variables*|`lower_with_under`||

<sup>\*</sup> Consider just using [direct access to public attributes](/p/soc/wiki/PythonStyleGuide#Access_control) in preference to getters and setters, as function calls are expensive in Python, and `property` can be used later to turn attribute access into a function call without changing the access syntax.
