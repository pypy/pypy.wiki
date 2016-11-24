In which I (mattip) document cpyext compatibility progress, this time with cython.

[TOC]

## Nov 16, 2016 ##
------------------

Running the cython test suite takes about half an hour, by default it runs both c and cpp tests:

Ran 8868 tests in 1640.512s FAILED (failures=152, errors=39, skipped=2)

After fixing most of the places where cython forces a newly allocated PyTuple before calling SetItem, the tests can run to completion. It seems the next most serious problem is the lack of a PyBaseExceptionObject, but when I reran the tests with --xml-output, I started to get more segfaults. It turns out it is really hard to avoid the refnanny code in ``annotation_typing`` since the GETREF is emitted as part of the SingleAssignmentNode for a tuple. But then I discovered the --no-refnanny flag, so now I am running tests with:


```
#!shell

pypy runtests.py annotation_typing --xml-output TEST_XML --no-cleanup --no-refnanny -vv 2>&1 |tee ../test_cython.txt
```

## Nov 24, 2016 ##
------------------

Backing up a step, how to duplicate this work. Download a nightly tarball from http://buildbot.pypy.org/nightly/trunk and create a virtualenv with it. Then call

``path/to/pypy/bin/pip install git+https://github.com/numpy/numpy.git``

and run tests with

``pypy runtests.py --no-refnanny -vv --no-cpp 2>&1 | tee ../test_cython.txt``

After fixing a few simple issues, and discovering the --no-cpp flag, I now get

Ran 4632 tests in 931.486s FAILED (failures=80, errors=18, skipped=1)

Issued first pull request against the list of skipped tests when run with PyPy