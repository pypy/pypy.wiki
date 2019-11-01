# 3.7 test failures

List of test failures: http://buildbot.pypy.org/summary?branch=py3.7

See also [What’s New In Python 3.7](https://docs.python.org/3/whatsnew/3.7.html)

## Larger tasks

* `_contextvars`: PEP 567
* changes in `tokenize` (investigate)
* regex changes
* fix `_testcapi` so that it compiles
* add support for more than 255 args in functions
* Many changes in `ssl`


## Simple failures

* test___future_   PEP 563
* test_array  nan stuff
* test_baseexception: fix repr [bpo-30399](https://bugs.python.org/issue30399)
* test_binascii  [bpo-30103](https://bugs.python.org/issue30103)
* test_bytes  [bpo-28927](https://bugs.python.org/issue28927), [bpo-32677](https://bugs.python.org/issue32677)
* test_class   error msg
* test_complex  Deprecation
* test_ctypes: [bpo-36504](https://bugs.python.org/issue36504)
* test_dataclasses: error msg, ?
* test_frame: frame repr
* test_generators: PEP 479 [bpo-32670](https://bugs.python.org/issue32670)
* test_grammar: [bpo-10544](https://bugs.python.org/issue10544)
* test_hmac: hmac.digest() [bpo-32433](https://bugs.python.org/issue32433)
* test_itertools: [bpo-30537](https://bugs.python.org/issue30537)
* test_math: implement `math.remainder()`
* test_funcattrs: bad test?
* test_imp: _imp.source_hash() PEP552
* test_io: API changes
* test_long: large shifts
* test_memoryio: read1
* test_raise: TraceBackType [bpo-30579](https://bugs.python.org/issue30579)
* test_socket: [bpo-32373](https://bugs.python.org/issue32373), [bpo-32454](https://bugs.python.org/issue32454), [bpo-26273](https://bugs.python.org/issue26273), [bpo-29728](https://bugs.python.org/issue29728), [bpo-27584](https://bugs.python.org/issue27584), [bpo-28134](https://bugs.python.org/issue28134)
* test_sqlite: [bpo-27645](https://bugs.python.org/issue27645), [bpo-31843](https://bugs.python.org/issue31843), 3.6
* test_uu: binascii [bpo-30103](https://bugs.python.org/issue30103)
* test_json: error msg
* test_unpack: error msg?
* test_unpack_ex: error msg?
* test_types: fix test?
* test_typing: fix test?
* test_site: fix test

## To investigate

* test_cmd_line
* test_cmd_line_script
* test_codecs
* test_collections: 256 args, ?
* test_concurrent_futures:  ??
* test_coroutines: syntax, ??
* test_decimal: import decimal??
* test_defaultdict: 
* test_descr: ?
* test_format: ?
* test_frozen: ?
* test_fstring: ?
* test_idle: ?
* test_queue: impl detail?
* test_readline: ?
* test_regrtest: ?
* test_runpy: marshal
* test_shutil: ?
* test_doctest: ?
* test_exceptions: ?, error msg
* test_string: ?
* test_subprocess: ?
* test_mmap: segfault?!?
* test_multiprocessing_main_hand: marshal, ??
* test_sysconfig_pypy: fix test??
* test_timeit: ?
* test_unicodedata: ?
* test_urllib2_localnet: ?
* test_yield_from: -
* test_zipfile: ?
* test_zipimport: ?
* test_zipimport_support: ?

## Blocked by other stuff

* test_ast  parsing
* test_asyncgen: syntax error
* test_bdb  3.6
* test_c_locale_coercion
* test_capi
* test_codeccallbacks  3.6
* test_compile 256 args
* test_compileall  _testcapi
* test_context: _contextvars
* test_contextlib: _contextvars
* test_contextlib_async: _contextvars
* test_datetime: _testcapi
* test_dbm_gnu: 3.6
* test_dis: 3.6
* test_extcall: 
* test_float: _testcapi, kwarg
* test_flufl: 3.6
* test_future: annotations
* test_httplib: ssl
* test_imaplib: ssl
* test_inspect: _testcapi
* test_int: kwarg
* test_keywordonlyarg: 256 args
* test_list: kwarg
* test_logging: fork
* test_pdb: _contextvars
* test_poplib: ssl
* test_posix: fork, 3.6
* test_py_compile: PEP552
* test_pyclbr: tokenize changes
* test_pydoc: tokenize changes
* test_random: fork
* test_re: re change
* test_ssl: added attributes, etc.
* test_string_literals: 3.6
* test_struct: error msg
* test_sundry: tokenize
* test_support
* test_syntax: 256 args, fix tests
* test_sys: sys flags, 
* test_sys_settrace: _contextvars
* test_threaded_import: 3.6
* test_time: PEP564
* test_tokenize: tokenize
* test_trace: tokenize
* test_tuple: kwarg
* test_unittest: _testcapi
* test_urllib: ssl
* test_utf8_mode: ?
* test_xmlrpc: ssl
* test_asyncio: _contextvars
* test_import: _testcapi
* test_importlib: _testcapi