(up to Oct 2016 and the PyPy2.7-v5.6 release)
In which I (mattip) document some of my trials and tribulations with cpyext compatibility, as a warning to those who want to traverse these waters in a new project. My test case is numpy, so posted results relate to the current result of running the numpy test suite (`pypy runtests.py` in the upstream numpy directory). The general technique is to update numy to latest `HEAD`, then

```
#!shell

rm -rf build
CFLAGS '-g -O0' <pypy> setup.py build
<pypy> runtests.py 2>&1 | tee tests.out

```
and look through tests.out for something interesting. Once I find a failing test I want to fix, I trim it down to a minimal `test.py` file, run under gdb on a debug version of CPython concurrently with PyPy and try to find what went wrong using python and gdb debugging.

[TOC]

## Jan 17, 2017 ##
------------------

A short entry to close out this series: Numpy 1.12 was released, and I am happy that PyPy 5.6
and up can simply pip install it, no special hacks or fixes needed. Only the ``updateifcopy``
flag on nditers does not work, every other failure should be reported as an issue.

## Oct 19, 2016 ##
------------------

Today I tried pandas and wxPython. 

Pandas was relatively painless to try, simple git clone from github, then ``pypy setup.py build_exe --inplace``. I needed to disable the ``manglenat()``
function which directly manipulates a datetime struct, but once I did that it built. Of course, it
segfaulted when trying to load, I spent much of the rest of the day tracking it down. The results
are on the missing-tp_new branch, culminating in commit b17ba1051274 which shows the crux of the
problem.

On the side I tried wxPython, which turns out has a nice hidden github repo at https://github.com/wxWidgets/Phoenix. I did need to create my own pypy-config script, based on the debian python27-config which I found in /usr/bin. I quickly hit some snags, some of our function declarations are non-standard, and the sip wrappers directly access fields of c-structures that on PyPy are opaque.
Hopefully it will not be too much work to get everyting working.

## Oct 17, 2016 ##
------------------

NumPy version 1.12.0.dev0+b8da06b

Python version 2.7.12 (805c9cde0fb5, Oct 16 2016, 23:09:39)[PyPy 5.5.0-alpha0 with GCC 4.8.2]

Ran 6340 tests in 290.575s FAILED (KNOWNFAIL=6, SKIP=33, errors=5, failures=7)

Note that these results are with the current HEAD of both numpy and pypy. Problems remaining::

- ``__hash__``, ``__radd__``, and ``__rmod__`` should fail in the lookup, but traverse up the
  mro and find the ``numpy.generic`` implementation. I have begun trying to solve this on the
  rmod-radd-slots branch, but am not happy with the solution.

- I have been unable to resolve the issues created by wrapping the ``__buffer__`` attribute
  on built-in types to the ``tp_as_buffer.bf_getbuffer`` C-API slot. I committed hacks to
  work around it, but it would be better to resolve the issue

- ``nditer`` depends on the ``UPDATEIFCOPY`` flag, which triggers a copy when ``__del__``
  is called. This requires a work-around in NumPy.

## Oct 4, 2016 ##
------------------

The ``memoryview`` problems were due to a low limit on the length of the format string PyPy
uses in the ``Py_buffer`` in ``PyMemoryView_GET_BUFFER`` and ``PyObject_GetBuffer``. We took an
easy path for Py_buffer - the format, strides, and shape arrays are all fixed-length and allocated
with the ``Py_buffer`` c-structure. Once I upped the format limit to 128, many more tests pass.

The __hash__ problems are similar to the __radd__ and __rmod__ ones - the wrong function is called
due to an improper method resolution. I will have to think a bit more about how to solve them.

The next problem: NumPy ndarrays created with the `` UPDATEIFCOPY`` flag do too much work when the __del__ method is called. Since PyPy does not call the desctructor as reliably as CPython, the desired copy procedure is not called (the code actually lives in ``array_dealloc()``. 


## Sept 30, 2016 ##
------------------

Spent quite a while analyzing some method lookup failures, when gentype methods are getting called on
PyPy and either complex-specific ones or None are called on CPython. It seems a couple of things were
involved. First, NumPy calls ``PyType_Ready`` on the user-defined NumPy types, but later (when importing
scalar math) overrides many of the tp_as_number functions with new ones. While not strictly prohibited
by the documented functioning of ``PyType_Ready``, PyPy finds it problematic to deal with this. The problem
is that as part of the PyType_Ready processing, PyPy wraps the function pointer in a RPython method. So
rather than storing the pointer itself, cpyext now stores the pointer-to-function-pointer, allowing it to
be assinged to later. However, this whole wrapping procedure is triggered by such a function pointer existing
when ``PyType_Ready`` is called. All the float and complex types were calling ``PyType_Ready`` with a ``NULL``
pointer in ``tp_as_number``, so the slots were not reserved. This was fixed in a pull request to Numpy.

There were also some minor CPython-PyPy incompatibilities, with ``'a'.strip(buffer(' ')`` raising an error
in CPython, and a stray comma in a warning message turning the message into a tuple.

I also found an incompatibility with ``__rmod__``, ``__radd__`` on ``np.string_`` types. PyPy resolves these
by traversing the mro(), and finds generic.__radd__, where CPython does not. It is not clear yet how to fix
this, I proposed a fix to PyPy on the rmod,radd branch but am hesitant to change this wothout further comment.

Now I am down to under 20 failures, with __hash__ and memoryview still failing
```
#!python



x = np.array(([[1, 2], [3, 4]],), dtype=[('a', ('i', (2, 2)))])
y = memoryview(x)
assert y.format == 'T{(2,2)i:a:}'
assert y.shape == None # FAILS
assert y.ndim == 0
assert y.strides == None 
assert y.suboffsets == None
assert y.itemsize == 16

assert np.array([]).__hash__ is None # actual test is isinstance(x, collections.Hashable)
```



## Sept 18, 2016 ##
------------------

Looking at a formatting error, there was an "long expected, int received" TypeError. Investigating lead to
``PyLong_FromLongLong`` returning a ``PyIntObject`` not a ``PyLongObject``. Trying to fix this exposed a
problem creating ``W_LongObject``s from ``r_bigints``, and if that is all gibberish to you that's OK cuz it
took @arigo to fix the mess in commit 8bbafbedd0b2. Thanks @arigo!

On to the next failure, a cryptic "no file with expected extention" OSError. It turns out the ``imp`` and
``sys`` modules each hold a dictionary, returned by ``get_config_vars()``, and the ``'SO'`` entry describes the suffix used to find a c-extension compiled module. PyPy uses ``.pypy41.so`` on Linux, but the value in
the dictionary was the CPython extension ``.so``. Fixing this allowed nose to collect more tests, so the
results are a bit different now

NumPy version 1.12.0.dev0+8c1ca4c

Python version 2.7.10 (a3e17bbc7b47, Sep 17 2016, 20:25:08)[PyPy 5.5.0-alpha0 with GCC 5.4.0 20160609]

Ran 5959 tests in 232.556s FAILED (KNOWNFAIL=6, SKIP=35, errors=10, failures=16)



## Sept 16, 2016 ##
------------------

After trying a number of alternatives, I settled on a fallback path to call old ``bf_getwritebuffer`` or
``bf_getreadbuffer`` if the newer ``bf_getbuffer`` fails (and correspondingly, call the one of old ones if 
``bf_getbuffer`` fails first).

NumPy version 1.12.0.dev0+fcf039f

Python version 2.7.10 (ae44485a5595+, Sep 16 2016, 12:56:07)[PyPy 5.5.0-alpha0 with GCC 5.4.0 20160609]

Ran 5896 tests in 237.896s FAILED (KNOWNFAIL=6, SKIP=35, errors=12, failures=16)

## Sept 15, 2016 ##
------------------

Formatting change - first the text, then the results.

Now on new hardware, with clean install of Ubuntu 16.04. Cleaned up and merged the changes to
PyPy's ``Py_buffer`` C-API object to add space for the ``format``, ``strides``, ``shape`` arrays. 
This solves the
problem of memory leakage since deallocating the Py_buffer also frees the associated memory.

Next target ``ndarray.resize``. NumPy uses refcount semantics to determine if a ``ndarray``'s
buffer can safely be resized without destroying other variables that may reference it's buffer.
After a discussion on IRC of possible techniques to overcome this, we decided to simply disallow
the method, (which tries to resize in-place) and to recommend use of `numpy.resize`` which copies.
I issued a pull request to NumPy to implement this.

Now to tackle the remaining "TypeError: expected a readable buffer object" errors. These seem to occur
when calling ``PyObject_AsReadBuffer`` on an app-level class which inherits from a C-API defined type,
i.e. when using ``np.record``. Writing some tests on the ``buffer-interface2`` branch quickly exposed two problems. The first was a need to use the RPython method ``str_getreadbuffer`` (which cleverly uses a
``pyobj``'s storage as the readbuffer for a RPython ``w_str`` for subclasses of ``w_str``. The second
was that our system for creating a type pyobj from a RPython w_type and filling in all the method slots
depends on the use of dunder methods ``__str__`` -> ``tp_str`` and so on. But in the case of the
``tp_as_buffer`` methods, there is no corresponding dunder method. Headway into this problem was made
for `bf_getbuffer`` by creating a PyPy-specific ``-_buffer__`` method. Rather than extending this
somewhat cumbersome technique, I prefered to simply copy any missing methods from the already-wrapped
methods in the first base class that implements them. Results: three more errors gone. There are still
three more buffer-related failures.

NumPy version 1.12.0.dev0+9bcf40d

Python version 2.7.10 (1079c793b219+, Sep 14 2016, 20:19:19)[PyPy 5.5.0-alpha0 with GCC 5.4.0 20160609]

Ran 5896 tests in 237.877s FAILED (KNOWNFAIL=6, SKIP=35, errors=14, failures=16)

## Sept 5, 2016 ##
------------------

NumPy version 1.12.0.dev0+90668d0

Python version 2.7.10 (52eb4d9855de+, Sep 05 2016, 05:03:19)[PyPy 5.4.1-alpha0 with GCC 5.4.0 20160609]

Ran 6245 tests in 832.712s FAILED (KNOWNFAIL=6, SKIP=33, errors=17, failures=14)

Time to run the tests went up drastically since my computer's fan died so heat protection is 
kicking in. Another 4 tests passed since I implemented PyMemoryView_GET_BUFFER for byte objects.
The buffer-interface branch is almost ready for merge, but there is a snag. We leak the CArray
pointers to the view->strides, view->shape, and view->format. It seems we need to refactor those
back up into the RPython objects, mimicking the CPython object model :(


## Sept 2, 2016 ##
------------------

NumPy version 1.12.0.dev0+90668d0

Python version 2.7.10 (802bf4e38a0d, Sep 02 2016, 06:52:05)[PyPy 5.4.1-alpha0 with GCC 5.4.0 20160609]

Ran 6245 tests in 348.630s FAILED (KNOWNFAIL=6, SKIP=33, errors=21, failures=13)

After a little detour for PyPy2.7 5.4 release, and a bit of fiddling with numpypy to try to use it in testing the buffer interface, I found a small problem with CPyBuffer. Fixing this helped, now need to implement PyObject_GetBuffer using PyMemoryView_GETBUFFER. This is a bit of a rabbit hole,
since the only way to test on python 2.7 (where array.array does not support the new buffer protocol) is to implement the new buffer protocol on numpypy. Oh well, why not.

## Aug 26, 2016 ##
------------------

NumPy version 1.12.0.dev0+4433421

Python version 2.7.10 (c32a98778d43, Aug 26 2016, 03:04:40)[PyPy 5.4.0 with GCC 5.4.0 20160609]

Ran 6245 tests in 294.121s FAILED (KNOWNFAIL=6, SKIP=33, errors=21, failures=23)

Fixed the issue with operator overload for app-level classes, 15 more tests now pass. That is probably as good as we get for the 5.4.0 PyPy2.7 release.


## Aug 23, 2016 ##
------------------

NumPy version 1.12.0.dev0+76eff9c

Python version 2.7.10 (e97ba225e392+, Aug 20 2016, 23:43:07)[PyPy 5.3.2-alpha0 with GCC 5.4.0 20160609]

Ran 6240 tests in 285.124s FAILED (KNOWNFAIL=6, SKIP=33, errors=36, failures=23)

Fixing the placement of `PyTuple_New()` fixed over 20 tests, now we are down to 59 failures.
Over 10 appear to be some kind of problem with operator overload for a app-level subclass.

## Aug 21, 2016 ##
------------------

NumPy version 1.12.0.dev0+76eff9c

Python version 2.7.10 (e97ba225e392+, Aug 20 2016, 23:43:07)[PyPy 5.3.2-alpha0 with GCC 5.4.0 20160609]

Ran 6240 tests in 279.571s FAILED (KNOWNFAIL=6, SKIP=33, errors=36, failures=48)

After working on the memoryview-attributes branch, I fixed a total of three tests!
Looking at the failures, 28 of them come from test_defchararray.py, so time to focus on
either fixing (if it's simple) or skipping (if it's hard) the deprecated char.array subclass.

(Later...) Found the problem: trying to reassign to a tuple after using it in a function call (in `_vec_string_with_args`). I will submit a patch to upstring numpy. I wonder how many more of these types of issues there are?


## Aug 13, 2016 ##
------------------

NumPy version 1.12.0.dev0+e38c3d6

Python 2.7.10 (9efa812a5f35+, Aug 12 2016, 14:55:46)
[PyPy 5.3.2-alpha0 with GCC 5.4.0 20160609] on linux2

Ran 6240 tests in 292.055s FAILED (KNOWNFAIL=6, SKIP=33, errors=38, failures=49)

Sometimes it pays to walk away and come back later. I had placed the `_GNU_SOURCE` too late in
the include files, and did not notice that the function was still undeclared while building numpy.

After fixing properly, another 7 errors/failures disappeared.

Some of the remaining failures seem to have something to do with the buffer protocol. So I will see what I can dig up there next



## Aug 12, 2016 ##
------------------

Spent most of the day trying to understand the numpy build system. It turns out the extra defines are a byproduct of numpy removing already-defined `HAVE_*` macros. In `check_math_capabilities` from `core/setup.py`, any macro from `OPTIONAL_STDFUNCS_MAYBE` already in `Python.h` is removed from `OPTIONAL_STDFUNCC` to prevent redefining. So the extra `HAVE_*` attributes were a red herring and a waste of a couple of hours.

But I did find why `strtold_l` is undefinded: it turns out CPython unconditionally defines `_GNU_SOURCE 1`. Adding this to our pyconfig.h cleaned up the warning, but something is still fishy, calling:

```
#!shell

pypy -c "import numpy as np; print np.longdouble('1.234')"
```
still gives the wrong answer. If I compile

```
#!c


#define _GNU_SOURCE 1
#include <stdlib.h>
#include <xlocale.h>
#include <locale.h>
#include <stdio.h>

int main(int argc, char *argv[])
{
    locale_t clocale;
    char ** endptr;
    long double result;
    endptr[0] = NULL;
    clocale = newlocale(LC_ALL_MASK, "C", NULL);
    result = strtold_l("1.234", endptr, clocale);
    printf("%Lf\n", result);
    freelocale(clocale);
}
```
 
it prints 1.234 as expected. Even stopping at the call to `strtold_l` in `numpyos.c:610` yields a bad value, so it is definitely something fishy with strtold_l. What could be wrong?


## Aug 9, 2016 ##
-----------------

NumPy version 1.12.0.dev0+46f8090

Python version 2.7.10 (6a3c7c1c12ef+, Aug 09 2016, 18:58:12)[PyPy 5.3.2-alpha0 with GCC 5.4.0 20160609]

platform Ubuntu x64, 16.04

Ran 6240 tests in 293.167s FAILED (KNOWNFAIL=12, SKIP=33, errors=39, failures=55)

These results are after implementing getslice for PySequenceFast. 

There is a strange difference between CPython and PyPy in the configure.h produced at the beginning of setup.py. For some reason PyPy has more `HAVE_*` attributes enabled. The compiler flags are also quite different. What could be going on? 

I noticed this while trying to track down bogus `strtold_l()` results on PyPy. `np.longdouble('1.234')` give a garbage answer. When looking at the output of `setup.py build`, I see that on PyPy there is:

```
#!shell

numpy/core/src/multiarray/numpyos.c: In function ‘NumPyOS_ascii_strtold’:
numpy/core/src/multiarray/numpyos.c:610:18: warning: implicit declaration of function ‘strtold_l’ [-Wimplicit-function-declaration]
         result = strtold_l(s, endptr, clocale);
```

but it compiles cleanly on CPython. ???. Investigating ...

## Aug 8, 2016 ##
-----------------

NumPy version 1.12.0.dev0+46f8090

Python version 2.7.10 (01f46383f3ce, Aug 04 2016, 18:37:45)[PyPy 5.3.2-alpha0 with GCC 5.4.0 20160609]

platform Ubuntu x64, 16.04

After submitting a pull request to skip the `getsizeof()` and `getrefcount()` tests, (which turned out to be messy since the calls to `getrefcount` are sprinkled throughout the test suite), the current failures are

Ran 6240 tests in 286.345s FAILED (KNOWNFAIL=12, SKIP=33, errors=54, failures=55)

Not quite under the 100 mark but getting close. Next up: implementing using a slice of a PySequcence_Fast, which we never got around to doing. Should not be too involved.

## Aug 5, 2016 ##
-----------------

NumPy version 1.12.0.dev0+55b766d

Python version 2.7.10 (01f46383f3ce, Aug 04 2016, 18:37:45)[PyPy 5.3.2-alpha0 with GCC 5.4.0 20160609]

platform Ubuntu x64, 16.04

Found a problem with a test not closing file handles, turned to the [mailing list](https://mail.scipy.org/pipermail/numpy-discussion/2016-August/075877.html) for guidance. In the mean time I skipped the test for pypy.

Ran 6246 tests in 284.958s FAILED (KNOWNFAIL=12, SKIP=26, errors=94, failures=55)

The breakdown of the failures can be seen [here](https://gist.github.com/mattip/d6ee771534a17e4f23192d520e961886), 34 of the failures are due to missing `getrefcount()` and 9 due to missing `getsizeof()`. 22 of the bare `AssertionError: ` come from test_defchararray.py, which should be deprecated. I guess it's time to hack on numpy to make the missing `getrefcount` and `getsizeof` optional, since they do not fit the pypy object and garbage collection model.


##Aug 4, 2016 (now on linux)##
------------------------------

numpy git version: 55b766d

pypy version d046815fc8d5

platform Ubuntu x64, 16.04

Ran 6246 tests in 280.476s FAILED (KNOWNFAIL=12, SKIP=25, errors=106, failures=63)

Found that doing `fread()` or `fwrite()` to a FILE* obtained from `PyFile_AsFile()` will mess up the W_File.stream. Added a test, and found the problem. `PyFile_AsFile()` returns a buffered FILE* while PyPy uses a bare OS int fid which is unbuffered. Reading from the `FILE*` in C code messes up the PyPy object. It seems I can "fix" this by forcing the `FILE*` to be unbuffered via `setvbuf()` which is supported on all platforms, but at the cost of less efficient C-API use of the `FILE*`. There is a branch use-file-star-for-file to convert rpython to use `FILE*`, once that lands we can revert this change.

##Aug 2, 2016##
-----------------

numpy git version: 93240e0d8ea23644a5b7874037e658c54966ff54

pypy version 12bb1db94194 (cpyext-realloc branch)

platform win32

Ran 5850 tests in 400.989s FAILED (KNOWNFAIL=7, SKIP=24, errors=114, failures=56)

Results are comparable to linux. Time to move back to linux and continue improvements there, it is so much easier to debug with gdb. There is stil a naggly crash when pypy exits, perhaps connected to the failing -A cpyext tests on win32, but I'm still working on the 80-20 principle and looking for the bigger wins.

##July 30, 2016##
-----------------

numpy git version: 93240e0d8ea23644a5b7874037e658c54966ff54

pypy version 0cafa40b38a9

platform win32

Ran 5850 tests in 397.266s FAILED (KNOWNFAIL=7, SKIP=24, errors=206, failures=56)

Still fails to close cleanly, some kind of error during cleanup

Comparing the test output to a linux run; there are tests that fail only on win32 with the message
`SystemError: Function returned a NULL result without setting an exception`, for instance when calling
`pypy -c "import numpy as np; a = np.empty(5, dtype='U'); print a[0]"`. It seems to be that linux is `Py_UNICODE_WIDE`, but win32 is not. So in numpy's `PyArray_Scalar`, the memory allocated by `PyObject_Malloc()` is reallocated using `PyObject_Realloc`, which is returning NULL. Time to fix the skipped test of `test_object_realloc` in `test_object.py`. 

##July 29, 2016##
-----------------
numpy git version: 93240e0d8ea23644a5b7874037e658c54966ff54

pypy version 9841a4cd0c36

platform win32

test suite does not run to completion, fails in test_array_format

Armin tracked the previous failure down to `PyNumber_Check` calling out to a C-API function, which is sensitive to whether a previous C-API call set the error state. We verified this by looking again at `PyArray_IntpConverter`, which calls `PySequence_Size`. Since np.int64 sets the error state (it has no `__len__` descriptor), the subsequent call to `longlong_float` in `PyNumber_Check` notices that the error state is set, and fails. We settled on a solution that avoids calling out to a C-API function in `PyNumber_Check`, but need to remember this failure chain for future reference since we didn't actually solve the problem.

Next problem - the call in test_array_format to `np.array2string(x, formatter={'int':lambda x: oct(x)})` segfaults (still on win32). This can be simplified to a crash in `oct(np.int32(2))`. Using the debug technique from yesterday, and recompiling everything with `/Od /Zi`, it seems `PyLong_Type.tp_as_number` has a `NULL` value for `nb_oct`. On linux this correctly raises, on windows it happily calls the `NULL` function and crashes.

Note to self - we should try removing all the XXX-marked argument wrapping from the cpython_api decorator, it should shave some time off cpyext calls.

##July 28, 2016##
-----------------

It turns out building a debug version for win32 is more difficult than simply `make clean & make lldebug0`. Since windows uses a different runtime for true debug builds, all the support libraries must be recompiled to enable the `_DEBUG` flag. However, it is enough to simply edit the Makefile and change the `Ox` flag to `Od`, this is the same as `O0` on Linux. But now how to build a debug version of NumPy? Well, don't. Rather, build a debuggable non-optimized version of Numpy jsut like PyPy with debug information; which means compiling with `/Od /Zi` and linking with `/DEBUG`. Since it seems distutils does not respect the `CFLAGS` environment variable, I needed to modify the `lib-python\2.7\distutils\msvc9compiler.py` and force `self.compile_options` from `/Ox` to `/Od, /Zi` (to be sure it worked, I replaced the options on both win32 and win64), and add `/DEBUG` to `self.ldflags_shared' Once I copied the new *.dll, *.exe, *.pdb to the bin directory of my test virtualenv, and installed numpy into it, I could successfully "attach to process" in the Visual Studio debugger to a pypy running this script `pypy.exe -c "import numpy; import pdb;pdb.set_trace(); numpy.ndaray(numpy.int64(1))"` when the interpreter was waiting at the breakpoint.

Yeah!! after a week I have figured out how to use a MSVC debugger with PyPy and a C-extension module.

Oh, wait, that was just the tooling. Now what is happening? Here is what I discovered so far:

- Numpy int64 is actually PyArrLongLongType_Type. 
- The tp_as_number functions are set up properly and setting a breakpoint on longlong_float, longlong_int, longlong_long works. 
- When `PyNumber_Check` is called by `PyArray_IntpConverter` (in `numpy conversion_utils.c`), I can hit the breakpoint inside longlong_float, (called by `space.float_w(w_obj)` in `PyNumber_Check`, and it seems to return cleanly. 
- However it seems an exception is thrown *around calling longlong_float* so the exception handler in `PyNumberCheck` kicks in and the call fails. I know this because I added some code to the exception handler to try to print the exception (`except OperationError as e: print space.str_w(e.get_w_value(space))`) and I get `An exception was set, but function returned a value` which I assume relates to the call to `space.float_w(w_obj)` which calls `longlong_float`

So need to think about this a bit. How can the longlong_float call succeed but an exception is raised? Why is windows different from linux? GC issues?

## July 25, 2016 (win32) ##
---------------------------

Ran the tests in windows. Now I get much worse results, about 200 more tests are failing. Comparing with the linux run it turns out windows fails doing `np.ndarray(np.int64())` but succeeds in calling `np.ndarray(np.int32())`. Tracked it down to `numpy/core/src/multiarray/conversion_utils.c`, function `PyArray_IntpConverter`, where it calls `PyNumber_Check`. Added some tests to make sure this is not a simple cpyext failure (pypy commit `419c923b6e54`). Trying to build numpy with --debug, remember that means we need a debug pypy build. Start a translation... 

In the mean time try to track down where nb_int might be failing.

## July 22, 2016 ##
-------------------
numpy git version: 93240e0d8ea23644a5b7874037e658c54966ff54

pypy hg version: e7904b16dcf8

platform: ubuntu 64 bit

... and CRASH, segfault. So lets run again, using CFLAGS='-g -O0' to build numpy, and running `gdb --args pypy runtests.py`

This time the tests run to conclusion.

Ran 5886 tests in 384.962s, FAILED (KNOWNFAIL=12, SKIP=27, errors=110, failures=61)

So maybe it comes from c compiler optimizations?

Out of time, will have to continue another day