# June 9 2021

Concentrating right now on the lib-python errors, and using the tips from [Analysing lib python errors](Analysing-lib-python-errors).

We have `{'Ran': 11221, 'failures': 503, 'errors': 567, 'skipped': 1414}`. When ranking the errors, the top 3 are
```
     90 RuntimeError: There is no current event loop in thread 'MainThread'.
     98 ModuleNotFoundError: No module named '_posixshmem'
    228 RuntimeError: no running event loop

```
The missing attributes (by grepping for `AttributeError`) are
```
      1 AttributeError: 'Attribute' object has no attribute 'end_col_offset'
      1 AttributeError: 'BoolOp' object has no attribute 'end_lineno'
      1 AttributeError: 'ClassDef' object has no attribute 'end_lineno'
      1 AttributeError: 'FunctionDef' object has no attribute 'end_lineno'
      1 AttributeError: 'function' object has no attribute '__objclass__'
      1 AttributeError: 'ImportFrom' object has no attribute 'end_lineno'
      1 AttributeError: 'ListComp' object has no attribute 'end_lineno'
      1 AttributeError: module 'asyncio.futures' has no attribute '_CFuture'
      1 AttributeError: module 'multiprocessing.managers' has no attribute 'SharedMemoryManager'
      1 AttributeError: module 'signal' has no attribute 'raise_signal'
      1 AttributeError: module 'sys' has no attribute 'getrefcount'
      1 AttributeError: module '_testcapi' has no attribute 'bad_get'
      1 AttributeError: 'NoneType' object has no attribute 'origin'
      1 AttributeError: 'SSLContext' object has no attribute 'num_tickets'
      1 AttributeError: 'Starred' object has no attribute 'end_lineno'
      1 AttributeError: 'str' object has no attribute 'co_firstlineno'
      1 AttributeError: unreadable attribute
      1 AttributeError: 'While' object has no attribute 'end_lineno'
      2 AttributeError: 'Assign' object has no attribute 'end_lineno'
      2 AttributeError: 'BinOp' object has no attribute 'end_lineno'
      2 AttributeError: cannot delete attribute
      2 AttributeError: module 'socket' has no attribute 'if_nameindex'
      2 AttributeError: 'NoneType' object has no attribute '_cancelled'
      3 AttributeError: 'super' object has no attribute '_msg_callback'
      4 AttributeError: 'NoneType' object has no attribute 'exc_type'
      8 AttributeError: 'memoryview' object has no attribute 'toreadonly'
     12 AttributeError: module '_testcapi' has no attribute 'EncodeLocaleEx'
     15 AttributeError: 'arg' object has no attribute 'type_comment'
     16 AttributeError: module 'sys' has no attribute '_base_executable'
     18 AttributeError: module '_testcapi' has no attribute 'DecodeLocaleEx'
```


# Some individual notes per test file

## easy (eg error messages)

* ``test_typing``
* ``test_dictcomps``
* ``test_mmap``
* ``test_pyexpat``
* ``test_struct``

## harder

* ``test_tuple``: tuple hashing works differently now, might make sense to follow CPython
* ``test_unicode``, ``test_userstring``: ``.capitalize()`` bugs!
