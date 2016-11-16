In which I (mattip) document cpyext compatibility progress, this time with cython.

[TOC]

## Nov 16, 2016 ##
------------------

Running the cython test suite takes about half an hour, by default it runs both c and cpp tests:

Ran 8868 tests in 1640.512s FAILED (failures=152, errors=39, skipped=2)

After fixing most of the places where cython forces a newly allocated PyTuple before calling SetItem, the tests can run to completion. It seems the next most serious problem is the lack of a PyBaseExceptionObject, but when I reran the tests with --xml-output, I started to get more segfaults.