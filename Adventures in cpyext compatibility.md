In which I document some of my trials and tribulations with cpyext compatibility, as a warning to those who want to traverse these waters in a new project. My test case is numpy, so each post will start with the current result of running the numpy test suite (`pypy runtests.py` in the upstream numpy directory)

July 22, 2016
-------------
numpy git version: 93240e0d8ea23644a5b7874037e658c54966ff54

pypy hg version: e7904b16dcf8

platform: ubuntu 64 bit

... and CRASH, segfault. So lets run again, using CFLAGS='-g -O0' to build numpy, and running `gdb --args pypy runtests.py`

This time the tests run to conclusion.

Ran 5886 tests in 384.962s, FAILED (KNOWNFAIL=12, SKIP=27, errors=110, failures=61)

So maybe it comes from c compiler optimizations?

Out of time, will have to continue another day

July 25, 2016
-------------

Ran the tests in windows. Now I get much worse results, about 200 more tests are failing. Comparing with the linux run it turns out windows fails doing `np.ndarray(np.int64())`. Tracked it down to `numpy/core/src/multiarray/conversion_utils.c`, function `PyArray_IntpConverter`, where it calls `PyNumber_Check`. Added some tests to make sure this is not a simple cpyext failure (pypy commit `419c923b6e54`). Trying to build numpy with --debug, remember that means we need a debug pypy build. Start a translation...


