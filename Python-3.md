## Why Python 3?

Python 2 is end-of-life on 1 January 2020. We must transition off Python 2 long before
that so support for Alerta on Python 2 will end on 31 August 2018.

There are many advantages to a Python 3 only code base, namely:

* simplified code (remove multiple imports, retire `six`)
* typing of method signatures and variables for static type checking
* unicode / bytestring / string interop problems should be less
* fewer deployment combinations to test, document and support

## Migration from Python 2

It is strongly recommended not to attempt to do an "in place" upgrade
of an existing Alerta 5.x (python 2.7) installation to Alert 6.x (python 3).

It is recommended to instead deploy a parallel stack for Alerta 6.x and
cutover from 5.x to 6.x when ready. Both releases can point to the same
database at the same time.

## Python 3 Changes

### Type hints

[PEP-0484](https://www.python.org/dev/peps/pep-0484/) added type hints to Python. To take advantage of [typing](https://docs.python.org/3/library/typing.html) in Python 3 the following versions are recommended.

Minimum version: 3.5.2 (released 2016-06-27)
Recommended version: 3.6.1 (released 2017-03-21) or higher

What is to be typed?

* functions using type annotations
* variables using type comments

variable annotations not added until version 3.6 in [PEP-0526](https://www.python.org/dev/peps/pep-0526/) so should use comments for now
