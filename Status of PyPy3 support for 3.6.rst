3.6 test failures
==================

Simple
------

* test_builtin
* test_codecs
* test_compile (DeprecationWarning, dont_merge_constants)
* test_complex
* test_csv?
* test_float
* test_inspect?
* test_int, test_long
* test_platform (tests need fixing)
* test_posix
* test_richcmp (exception msgs)
* test_string_literals
* test_unpack_ex
* test_zipimport
* test_warnings (bad test)

Segfaults
---------

* test_grammar
* test_opcodes 



Harder
------

* test_asyncgen
* test_compile (PathLike)
* test_compileall
* test_descr
* test_modulefinder
* test_os
* test_pickle, test_pickletools
* test_socket
* test_subclassinit
* test_super: __class__, __classcell__ etc.
* test_thread, test_threading?? : weakref mess
* test_types
* test_typing?
* test_unpack
* test_zlib
* test_asyncio

Tasks
-----

* TypeError: 'PosixPath' does not support the buffer interface