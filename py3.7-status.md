# 3.7 test failures

List of test failures: http://buildbot.pypy.org/summary?branch=py3.7

See also [What’s New In Python 3.7](https://docs.python.org/3/whatsnew/3.7.html)

## Larger tasks

* test_asyncio: coroutine origin tracking https://bugs.python.org/issue32591
* PEP552: deterministic PYCs
* test_exceptions: https://github.com/python/cpython/commit/ae3087c6382
* test_subprocess: signals aren't properly restored in subprocesses, restore_signals is ignored


## Simple failures

* test_imp: _imp.source_hash() PEP552
* test_io: API changes
* test_unpack_ex: error msg?
* test_typing: class names
* test_site: fix test

## To investigate

* test_cmd_line
* test_cmd_line_script
* test_concurrent_futures:  ??
* test_coroutines: error messages
* test_datetime: ?
* test_frozen: ?
* test_idle: ?
* test_importlib: ?
* test_readline: ?
* test_regrtest: ?
* test_extcall: error messages
* test_imaplib: error messages
* test_multiprocessing_main_hand: marshal, ??
* test_sysconfig_pypy: fix test??
* test_timeit: ?
* test_ssl: failures are different

## Blocked by other stuff
* test_capi
* test_dis: 3.6
* test_list: kwarg
* test_string_literals: 3.6
* test_struct: error msg
* test_threaded_import: 3.6
* test_utf8_mode: ?

## Known missing
* a `_opcode.stack_effect` function (the `_opcode` module is new for 3.7) which could be implemented from `pypy.interpreter.astcompiler.assemble._opcode_stack_effect()` but would require tweaks