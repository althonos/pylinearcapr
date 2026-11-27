# Contributing to PyLinearCapR

For bug fixes or new features, please file an issue before submitting a
pull request. If the change isn't trivial, it may be best to wait for
feedback.

## Setting up a local repository

Make sure you clone the repository in recursive mode, so you also get the
wrapped code of LinearCapR which is exposed as a ``git`` submodule:

```console
$ git clone --recursive https://github.com/althonos/pylinearcapr
```

## Running tests

Tests are written as usual Python unit tests with the `unittest` module of
the standard library. Running them requires the extension to be built
locally:

```console
$ python -m pip install -v -e . --no-build-isolation
$ python -m unittest -vv pylinearcapr.tests
```

## Coding guidelines

This project targets Python 3.8 or later. The CI runs tests for Python 3.10 and later, 
so compatibility for Python 3.8 and 3.9 is offered on a best effort basis.

Python objects should be typed; since it is not supported by Cython,
you must manually declare types in type stubs (`.pyi` files). In Python
files, you can add type annotations to function signatures (supported in
Python 3.5) and in variable assignments (supported from Python
3.6 onward). 

### Interfacing with C/C++

When interfacing with C or C++, and in particular with pointers, use
assertions everywhere you assume the pointer to be non-NULL. Also consider
using assertions when accessing raw C arrays, if applicable.

For C++, consider using smart pointers (`std::unique_ptr` and `std::shared_ptr`)
rather than raw pointers when wrapping FFI types in Python objects.