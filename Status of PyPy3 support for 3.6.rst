3.6 test failures
==================

Classification of test files
+++++++++++++++++++++++++++++

Simple
------

* test_bytes (need to skip tests that rely on ctypes.pythonapi)
* test_codecs
* test_compile (DeprecationWarning, dont_merge_constants)
* test_complex
* test_dict_version (should probably just be skipped, works very differently in pypy)
* test_exceptions (error message)
* test_float
* test_fstring
* test_int (a corner case of underscore-support)
* test_platform (tests need fixing)
* test_posix
* test_richcmp (exception msgs)
* test_string_literals
* test_unpack_ex
* test_zipimport
* test_warnings (bad test)

Segfaults
---------

* test_opcodes 



Harder
------

* test_asyncgen
* test_compile (PathLike)
* test_descr
* test_modulefinder
* test_os
* test_pickle, test_pickletools
* test_socket
* test_thread, test_threading?? : weakref mess
* test_typing?
* test_unpack
* test_zlib
* test_asyncio


Unclear
--------

* test_capi
* test_cmd_line
* test_cmd_line_script
* test_ctypes
* text_extcall
* test_grammar
* test_idle (a strange importing problem)

Tasks
++++++++++

* TypeError: 'PosixPath' does not support the buffer interface

  * test_compileall
  * test_lzma

* support for underscores in float constants ``100_000_000.5``

  * test_complex
  * test_decimal
  * test_float


* support for ``format(100000, "_")``

  * test_long


* various pickling problems

  * test_csv
  * test_descr
  * test_pickle
  * test_pickletools


* wordcode support

  * test_dis
  * test_modulefinder
  * test_opcodes
  * test_peepholer