About trying to get the [darling](https://github.com/darlinghq/darling) macOS emumlator running on Ubuntu 18.04 so I can run tests

Oct 21 2019
-----------

Over the past few weeks I have been trying to get the emulator to compile the cpyext untranslated tests. Here is what I did so far:

- Install according to the directions on the website
- Enter the shell `darling shell` and cd into a pypy checkout
- Outside the shell, download the [XCode 11 command line tools](https://developer.apple.com/download/more/) and install it inside the shell with `nstaller -pkg *.pkg -target /
- Also download a 64-bit only python from https://www.python.org/downloads/release/python-2716/ and install it
- Copy pycparser into the "system" python `cp -r ../pypy2-HEAD/lib_pypy/cffi/_pycparser /Library/Python/2.7/site-packages/pycparser
- Copy the headers and libs from the toolkit to the system location 

```
  cp -r /Library/Developer/CommandLineTools/SDKs/MacOSX10.14.sdk/usr/include /usr
  cp -r /Library/Developer/CommandLineTools/SDKs/MacOSX10.14.sdk/usr/lib /usr
```

This was enough so I could run `CC=clang python pytest.py pypy/module/cpyext/test/test_longobject.py -x` and start to get some failures.