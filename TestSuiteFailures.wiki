== Tests skipped for bad reasons ==

These test files are skipped, WHY?

* test_ioctl
* test_wait3, test_wait4: {{{os.wait3}}} and {{{os.wait4}}} should be implemented
* test_strtod
* test_iterlen
* test_compiler
* test_multiprocessing

== Current failures in the Python 2.7 test suite ==

The buildbot is [[http://buildbot.pypy.org/summary?branch=%3Ctrunk%3E|here]]

We are fully compatible with the stdlib suite.
