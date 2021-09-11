# Some individual notes per test file

## easy (eg error messages)

* `test_pyexpat`
* `test_struct`
* `test_cmd_line_script` (syntax error)
* `test_code`: different flags, investigate and maybe adapt the test
* `test_coroutines`
* `test_ctypes`:
* `test_eof`: should be skipped, I like pypy's more 😉
* `test_extcall`: msg (cpython's is nicer)
* `test_file`: missing warning
* `test_frozen`: skip?
* `test_generators`: TypeError vs AttributeError (isidentical: it seems like pypy is correct)
* `test_mmap`: error message, a return value
* `test_peepholer`: a missing peepholer case, should be straightforward
* `test_positional_only_arg`: pypy has nicer messages, skip?
* `test_socket`

## harder

* `test_marshal`: some interning silliness for old marshal versions, maybe we don't care?
* passing a feature_version that is not -1 to ast.parse
* `test_audit`: various audit hook calls are missing
* `test_bdb`: different trace events, some seem to come from structseq, those should be hidden maybe?
* `test_call`: vectorcall problems
* `test_cmd_line`: various utf-8 problems?
* `test_collections`: some weird problem when pickling namedtuples
* `test_descr`: missing Carlo Verre hackcheck from CPython Objects/typeobject.c
* `test_dict`: reverse dict iterator pickling, mutation while deleting
* `test_dis`: various differences, needs investigation whether they are a problem
* `test_doctest`: some ast position maybe?
* `test_exceptions`, error messages, positions, test_generator_doesnt_retain_old_exc2
* `test_future`: offsets are wrong?
* `test_grammar`: messages, a warning, a missing syntax error
* `test_imp`: frozen modules need a `__spec__`
* `test_io`: issues
* `test_multiprocessing_fork`: timeout, fork problem?
* `test_os`: something about os.dup2 is off
* `test_thread`: message
* `test_trace`: line number difference
* `test_traceback`: line number difference
* `test_importlib`: segfault because of a c-extension **del**

## unclear

* `test_compileall`: weird OSErrors
* `test_concurrent_futures`
* `test_dbm_gnu`, `test_dbm_ndbm` : same error
* `test_hashlib`
* `test_idle`
* `test_inspect`
* `test_multibytecodec` needs getstate, setstate https://bugs.python.org/issue33578
* `test_multiprocessing_forkserver`
* `test_multiprocessing_spawn`
* `test_poll`
* `test_readline` : missing `set_auto_history`
* `test_regrtest`
* `test_repl`
* `test_runpy` : missing KeyboardInterrupt
* `test_signal`
* `test_sqlite`
* `test_ssl`
* `test_struct`
* `test_subprocess`
* `test_sysconfig`
* `test_tempfile`
* `test_threaded_import`
* `test_timeit`
* `test_unittest`
* `test_utf8_mode`
* `test_zlib`
* `test_asyncio`
* `test_warnings`

# Aug 23

For a run of commit we now have {'Ran': 9102, 'failures': 227, 'errors': 40, 'skipped': 1483}

```plaintext
      3 AssertionError: "f\(\) got some positional-only arguments passed as keyword arguments: 'a'" does not match "f() got a positional-only argument passed as keyword argument: 'a'"
      3 AssertionError: Items in the second set but not the first:
      3 AssertionError: RuntimeError not raised
      3 OverflowError: can't convert negative number to unsigned
      3 SyntaxError: f-string: expecting '}'
      3 SyntaxError: invalid syntax
      3 TypeError: f() got a positional-only argument passed as keyword argument: 'a'
      4 AssertionError: '0' != '1'
      6 AssertionError
      6 AssertionError: RuntimeWarning not triggered
      6 RuntimeError: no running event loop
      8 AssertionError: Process return code is 1
     11 AssertionError: False is not true
```

and missing attributes

```plaintext
      1 AttributeError: cannot delete attribute
      1 AttributeError: module 'asyncio.futures' has no attribute '_CFuture'
      1 AttributeError: module '_testcapi' has no attribute 'bad_get'
      1 AttributeError: 'NoneType' object has no attribute 'origin'
      1 AttributeError: 'statvfs_result' object has no attribute 'f_fsid'
      1 AttributeError: unreadable attribute
      2 AttributeError: 'function' object has no attribute '__objclass__'
```

# July 29

For a run of commit we now hav {'Ran': 10247, 'failures': 332, 'errors': 69, 'skipped': 1523}

```plaintext
      3 AssertionError: "f\(\) got some positional-only arguments passed as keyword arguments: 'a'" does not match "f() got a positional-only argument passed as keyword argument: 'a'"
      3 AssertionError: Items in the second set but not the first:
      3 AttributeError: 'super' object has no attribute '_msg_callback'
      3 OverflowError: can't convert negative number to unsigned
      3 SyntaxError: f-string: expecting '}'
      3 SyntaxError: invalid syntax
      3 TypeError: f() got a positional-only argument passed as keyword argument: 'a'
      3 TypeError: 'function' object does not support vectorcall
      4 AssertionError: '0' != '1'
      4 AttributeError: module 'sys' has no attribute 'getrefcount'
      5 AssertionError: RuntimeError not raised
      6 AssertionError
      6 AssertionError: "(?i)certificate.verify.failed" does not match "unable to get local issuer certificate"
      6 RuntimeError: no running event loop
      7 AssertionError: 0 != 1
     11 AssertionError: False is not true
     19 AssertionError: Process return code is 1
     19 AssertionError: RuntimeWarning not triggered
```

and missing attributes

```plaintext
      1 AttributeError: cannot delete attribute
      1 AttributeError: module 'asyncio.futures' has no attribute '_CFuture'
      1 AttributeError: module '_testcapi' has no attribute 'bad_get'
      1 AttributeError: module '_testcapi' has no attribute 'HeapCTypeSubclassWithFinalizer'
      1 AttributeError: 'NoneType' object has no attribute 'origin'
      1 AttributeError: 'SSLContext' object has no attribute 'num_tickets'
      1 AttributeError: 'statvfs_result' object has no attribute 'f_fsid'
      1 AttributeError: unreadable attribute
      2 AttributeError: 'function' object has no attribute '__objclass__'
      2 AttributeError: module 'signal' has no attribute 'strsignal'
      2 AttributeError: module '_testcapi' has no attribute 'check_pyobject_forbidden_bytes_is_freed'
      2 AttributeError: module '_testcapi' has no attribute 'check_pyobject_freed_is_freed'
      2 AttributeError: module '_testcapi' has no attribute 'check_pyobject_null_is_freed'
      2 AttributeError: module '_testcapi' has no attribute 'check_pyobject_uninitialized_is_freed'
      2 AttributeError: 'NoneType' object has no attribute 'exc_type'
      3 AttributeError: 'super' object has no attribute '_msg_callback'
      4 AttributeError: module 'sys' has no attribute 'getrefcount'
```

# June 16

For a run of commit [4e33e3b1e60e](/pypy/pypy/-/commit/5195f89fab567f2061eb7ab7f4ff95fda292f4bb) we now have {'Ran': 10718, 'failures': 391, 'errors': 173, 'skipped': 1497}

```plaintext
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

```plaintext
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

For a run of commit [a6bb5c887004](/pypy/pypy/-/commit/1ac0ba0e28d3001b3d8d4cd8e3fb76fa7af40530) we now have {'Ran': 11945, 'failures': 470, 'errors': 433, 'skipped': 1615}, with the top errors:

```plaintext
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

```plaintext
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

Concentrating right now on the lib-python errors, and using the tips from [Analysing lib python errors](/pypy/pypy/-/wikis/Analysing-lib-python-errors).

We have `{'Ran': 11221, 'failures': 503, 'errors': 567, 'skipped': 1414}`. When ranking the errors, the top 3 are

```plaintext
     90 RuntimeError: There is no current event loop in thread 'MainThread'.
     98 ModuleNotFoundError: No module named '_posixshmem'
    228 RuntimeError: no running event loop
```

The missing attributes (by grepping for `AttributeError`) are

```plaintext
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