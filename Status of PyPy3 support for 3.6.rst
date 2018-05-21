3.6 test failures
==================

List of test failures: http://buildbot.pypy.org/summary?builder=pypy-c-app-level-linux-x86-64&branch=py3.6

Tasks
++++++++++

* TypeError: 'PosixPath' does not support the buffer interface

  * The error message is misleading! what it really means is that some function needs to use os.fspath to turn a PosixPath into a bytes or str object
  * test_compileall
  * test_lzma
  * test_subprocess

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


* other bytecode changes that we may or may not want to implement:

  * implement modified MAKE_FUNCTION, delete MAKE_CLOSURE
  * BUILD_CONST_KEY_MAP
  * various changes to call bytecodes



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
* test_posix (wrong error message, DeprecationWarning missing)
* test_richcmp (exception msgs)
* test_string_literals
* test_unpack_ex (wrong error messages?)
* test_zipimport (missing DeprecationWarning)
* test_utf8source (wrong error mesagge?)
* test_warnings (bad test)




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
* test_re
* test_readline
* test_regrtest
* test_sqlite
* test_string_literals
* test_time
* test_timeit
* test_traceback
* test_typing