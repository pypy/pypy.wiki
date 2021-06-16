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
* ``test_marshal``: some interning silliness for old marshal versions, maybe we don't care?
* ``test_pickle``: there's a problem around picklebuffers/buffers in general: when we go from bytes->PickleBuffer->memoryview of said buffer, in CPython we get the original bytes object back, because `Py_buffer.obj` stores a reference to the underlying `PyObject*`. In PyPy, this is not the case. There's a test that checks that, which we can't pass. Maybe other buffer features are similarly affected.

# June 16

For a run of commit 4e33e3b1e60e we now have
{'Ran': 10718, 'failures': 391, 'errors': 173, 'skipped': 1497}
```
      6 RuntimeError: no running event loop
      6 ZeroDivisionError: division by zero
      7 AssertionError: 0 != 1
      8 TypeError: strftime() got an unexpected keyword argument 'format'
      9 AssertionError: False is not true
     13 AssertionError: Process return code is 1
     15 AttributeError: 'arg' object has no attribute 'type_comment'
     16 AssertionError: "into" does not match "disabled at the moment!"
     16 ValueError: _feature_version only accepts -1 for now
     19 AssertionError: RuntimeWarning not triggered
     66 ValueError: disabled at the moment!
```

and missing attributes
```
      1 AttributeError: 'Attribute' object has no attribute 'end_col_offset'
      1 AttributeError: cannot delete attribute
      1 AttributeError: module 'asyncio.futures' has no attribute '_CFuture'
      1 AttributeError: module '_testcapi' has no attribute 'bad_get'
      1 AttributeError: 'NoneType' object has no attribute 'origin'
      1 AttributeError: 'SSLContext' object has no attribute 'num_tickets'
      1 AttributeError: unreadable attribute
      2 AttributeError: 'function' object has no attribute '__objclass__'
      2 AttributeError: module 'signal' has no attribute 'strsignal'
      2 AttributeError: 'NoneType' object has no attribute 'exc_type'
      3 AttributeError: 'super' object has no attribute '_msg_callback'
     15 AttributeError: 'arg' object has no attribute 'type_comment'
```

# June 9 2021 pm

For a run of commit a6bb5c887004 we now have
{'Ran': 11945, 'failures': 470, 'errors': 433, 'skipped': 1615}, with the top errors:
```
     16 AssertionError: "into" does not match "disabled at the moment!"
     16 AssertionError: Process return code is 1
     16 ValueError: _feature_version only accepts -1 for now
     18 AssertionError: Time generator is not finished
     19 AssertionError: RuntimeWarning not triggered
     66 ValueError: disabled at the moment!
     90 RuntimeError: There is no current event loop in thread 'MainThread'.
    224 RuntimeError: no running event loop
```

and missing attributes
```
      1 AttributeError: 'Attribute' object has no attribute 'end_col_offset'
      1 AttributeError: 'function' object has no attribute '__objclass__'
      1 AttributeError: module 'asyncio.futures' has no attribute '_CFuture'
      1 AttributeError: module 'signal' has no attribute 'raise_signal'
      1 AttributeError: module '_testcapi' has no attribute 'bad_get'
      1 AttributeError: 'NoneType' object has no attribute 'origin'
      1 AttributeError: 'SSLContext' object has no attribute 'num_tickets'
      1 AttributeError: unreadable attribute
      2 AttributeError: cannot delete attribute
      2 AttributeError: 'NoneType' object has no attribute '_cancelled'
      3 AttributeError: 'super' object has no attribute '_msg_callback'
      4 AttributeError: 'NoneType' object has no attribute 'exc_type'
      8 AttributeError: 'memoryview' object has no attribute 'toreadonly'
     15 AttributeError: 'arg' object has no attribute 'type_comment'
```


# June 9 2021 am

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