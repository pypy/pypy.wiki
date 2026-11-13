The ultimate goal is to be able to translate PyPy with a Python 3 PyPy as the
host, so that Python 2 is no longer needed to build PyPy (allowing us to drop
support for PyPy 2.7). This work is currently tracked in [pypy/pypy#5601](https://github.com/pypy/pypy/issues/5601).

This has been attempted several times previously, and this plan learns
from those attempts. The idea was originally discussed at length on pypy-dev
in [April 2015](https://mail.python.org/pipermail/pypy-dev/2015-April/013321.html).
A few years later, in 2020, it was attempted by Matti on the
[`rpython3`](https://github.com/pypy/pypy/tree/branches/rpython3) branch.
Oliver Margetts tried it a year later, but was also ultimately unsuccessful,
however he wrote up his findings in the [RPython 3 considerations](https://github.com/pypy/pypy/wiki/RPython-3-considerations) document.
Finally, this effort started with a thread by Ronny Pfannschmidt on pypy-dev in [August](https://mail.python.org/archives/list/pypy-dev@python.org/thread/CSYDZXNRPJTJUHRRXRJRCNSYY4AREIR3/) and [September](https://mail.python.org/archives/list/pypy-dev@python.org/thread/UMDQ2X4VNAJUVYVKCLKHP6EBT2VLCR3Y/) 2026.

To guide this attempt, this plan has been prepared. Importantly,
RPython the *language* does not change in this plan.
What changes is the *host*, that is, the Python that runs the translation
toolchain. This will temporarily make RPython a little messier,
but will (hopefully) reduce the maintenance burden in the long run.

Some additional points:

- PyPy 2.7 support stays, until the final switch.
- Version checks are centralised in `rpython/tool/twothree.py`,
  and nowhere else (to ease tracking and future clean-up).

This rough plan (if you could call it that ;-) is based around some
milestones listed below, to track progress towards the ultimate goal.

## Get evert module to import

This is general 2 to 3 work, mostly finishing off the host-code PRs from Renny's stack.
I'd estimate a few days of work, but largely reviewing the mechanical changes.
However, _importing_ is not _working_. Several of these PRs deliberately leave behaviour
on Python 3 open, this will have to be fixed in the following milestones.

## Start running a subset of the test suite on Python 3

Get a CI job that runs part of the tests on PyPy 3.11, starting from an allow-list
and then growing it.

This needs a `pytest` that runs on Python 3. The currently vendored pytest
3.10.1 supports Python 3, in principle, however fails to import
because it bundles a Python 2 backport of `typing` that shadows the
standard library one. But, with that out of the way it does run on PyPy 3.11
(in a quick test), so an initial CI job may only need a small step to remove it
on Python 3. (It won't work on CPython 3.12 and later, but that can be
addressed in the future).

We'd probably be able to start with tests that need no flow space,
e.g `rpython/tool`, `rpython/tool/algo`, `rpython/config`, and `rarithmetic`,
`rbigint`, `rstring`, `parsing` etc. This would prevent some regressions in
Python 3 support, which is important here as this work will likely
take some time. But, this is also where `str`/`bytes` and `int`/`long` questions
first come into play, although I think in a place small enough to reason about.

To get some idea about how this will go, I asked Claude to apply the remainder
of Ronny's general 2 to 3 stack, and run the test suite.
Here is a summary of the results:

<details>

**Note**: Lightly edited 🤖 text.

Claude tried running the `rpython` test suite on PyPy 3.11 to see what a
first CI subset could look like. This is a rough experiment, not a careful
measurement.

The setup was based on Ronny's stack up to and including the last general 2to3
PR (so no Python 3 flow space), PyPy 3.11, and a modern pytest (9.2) in place of
the vendored one. On top of that, it needed a few little patches: two import
lines in `lltype.py` that the stack misses (these were recently added), converting
the remaining `iteritems`/`iterkeys`/`itervalues` calls, `PYTHONPATH` set to the
repo root, and the real `py` package installed.

Modules that import on PyPy 3.11:

| | Modules importing |
|---|---|
| `main` today | 285 of 1335 |
| With the general 2to3 PRs | 1293 of 1323 |

Test results overall (the x86 backend tests are not included, as their
`conftest.py` does not load on a modern `pytest`):

| | Count |
|---|---|
| Tests collected | 10,289 |
| Passed | 2,514 (24%) |
| Failed or errored | 7,775 |
| Test files passing completely | 71 of 408 (757 tests) |

By directory:

| Directory | Passed | Failed/errored |
|---|---|---|
| `rtyper/tool` | 38 | 0 |
| `translator/platform` | 16 | 1 |
| `jit/codewriter` | 425 | 102 |
| `jit/tl` | 55 | 5 |
| `jit/tool` | 40 | 9 |
| `tool` | 124 | 41 |
| `translator/tool` | 11 | 3 |
| `rtyper/lltypesystem` | 313 | 160 |
| `rlib/unicodedata` | 32 | 18 |
| `config` | 25 | 16 |
| `rlib/parsing` | 254 | 187 |
| `rlib/test` | 657 | 681 |
| `flowspace` | 51 | 103 |
| `rlib/rstruct` | 31 | 66 |
| `jit/backend/llsupport` | 46 | 268 |
| `jit/metainterp` | 252 | 2,449 |
| `annotator` | 32 | 651 |
| `rtyper/test` | 35 | 899 |
| `memory` | 20 | 926 |
| `translator/c` | 21 | 765 |
| `translator/backendopt` | 7 | 174 |
| `translator/test` | 10 | 64 |
| `jit/backend/llgraph` | 8 | 134 |

The most common causes of failure:

| Failures | Cause |
|---|---|
| 4,780 | `ord()` given an int in `flowspace/bytecode.py`: the flow space reading Python 3 bytecode |
| 926 | `.sort()` on a dict items view |
| 264 | indexing `dict.keys()` |
| 254 | `len()` or indexing on `map`/`filter` |
| 232 | `/` on ints giving a float |
| 163 | C compilation errors in test setup (not looked into) |

Some thoughts based on this:

- A file-level allow-list is possible as soon as the general 2to3 PRs are in,
  mostly in `tool`, `jit/codewriter`, `jit/tl`, `rtyper/tool`, `rtyper/lltypesystem`,
  `translator/platform` and parts of `rlib`.
- Close to half of all tests (46%) fail at the same place, the first time anything
  asks for a flow graph. So `annotator`, `rtyper/test`, `jit/metainterp`,
  `memory` and `translator/c` wait on the flow space (as expected).
- The remaining causes are small mechanical fixes, but fixing one mostly reveals
  the next: converting every `iteritems` call moved only 13 tests to passing.
  I would not expect the subset to grow much beyond the directories above until
  the flow space works.
- For CI we need a decision on pytest: the vendored copy does not import on
  Python 3 at all. Temporarily, we could apply patches in the CI to run these tests
  with a modern `pytest`, to not disrupt work.

</details>


## The flow space on PyPy 3.11

The flow space is the one component that reads the host's bytecode, so it is
the one large and tricky rewrite. I suggest we target PyPy 3.11 first, rather
than CPython. Primarily because PyPy's bytecode stayed closer to 2.7's,
tt still keeps one opcode per operator, `CALL_FUNCTION` and
`CALL_METHOD`, `JUMP_ABSOLUTE` etc. CPython 3.11 replaced these with
`BINARY_OP`, `PRECALL`/`CALL`, relative jumps, inline caches and adaptive
specialisation. We can look into this as a future follow-up.
Also, CPython is a slow translation host.

Some things that will have to change from 2.7, and are significant work:

- The block stack is gone. `SETUP_EXCEPT`, `SETUP_FINALLY`, `SETUP_LOOP`,
  `POP_BLOCK`, `BREAK_LOOP`, `CONTINUE_LOOP` and `END_FINALLY` are replaced
  by an exception table (`co_exceptiontable`, `PUSH_EXC_INFO`,
  `CHECK_EXC_MATCH`, `RERAISE`, `POP_EXCEPT`). Renny's stack's exception-table
  work seems to be reusable (as it's generally CPython-oriented).
- `with` (`BEFORE_WITH`, `WITH_EXCEPT_START`), stack shuffles (`COPY`,
  `SWAP`), comparisons (`IS_OP`, `CONTAINS_OP`), calls (`CALL_FUNCTION_EX`,
  `LOAD_METHOD`), collection building (`LIST_EXTEND`, `DICT_MERGE`, ...).
- Slices and `print` are no longer opcodes.
- Division is always true division unless written `//`.
- Also need to check instruction encoding and jump-offset units. The
  opcode names were compared, not their argument formats.

A little plan:

1. Get passing `rpython/flowspace/test` on PyPy 3.11 (and still on 2.7).
2. Then, `rpython/annotator/test`.
3. Finally, `rpython/rtyper/test`, possibly using the llinterpreter (?) but no C compiler.

Supporting CPython as a host is a separate, later question.

## Decide on some host semantics that will leak into RPython

Several decisions that the annotator and rtyper need before anything
non-trivial translates. These need discussion, more-so than code.

- **`str`**: RPython `str` is a byte string. On a Python 3 host a `str`
  literal is text. Decide what a host `str`, a host `bytes` and a prebuilt
  constant of each mean. Maybe deprecate RPython `unicode`, as previously
  suggested by Matti?
- **`int` & `long`**: they are one host type on Python 3. RPython could tell
  them apart by range (suggested by Ronny).
- **Division**: `/` on ints. We can log what the annotator sees first,
  then convert?
- **Object model**: there are no unbound methods and no default ordering or
  `__cmp__`, and a class that defines `__eq__` without `__hash__` is
  unhashable.

A possible concrete target is getting `rpython --annotate` and `--rtype`
to succeed on `translator/goal/targetnopstandalone.py` and on richards.

## Producing a compiled binary

Once annotation and rtyping work, the rest of the pipeline has to run on
Python 3 too, that includes the GC transformer, the exception transformer
and the C backend. This is host code that mostly writes out text and runs
subprocesses, so I'd expect the work to be closer to the general 2 to 3 work,
and probably `str`/`bytes` at the boundaries (generated C, compiler output)
being the main source of trouble.

A rough plan for this (which will probably change quite a bit once we reach
this point ;-):

1. Get `targetnopstandalone` to compile and run (without the JIT).
2. Then, richards (also without the JIT).
3. Then, both with `--opt=jit`, which brings in the codewriter and the JIT
   support code.
4. Finally, compare the generated C against what a Python 2 host produces for
   the same target. It should be the same, or the differences should be
   explainable. This is probably the strongest check we have that nothing
   changed silently. We could do some fuzzing here.

## Translating pyrolog

[cfbolz/pyrolog](https://github.com/cfbolz/pyrolog) would be the first real
interpreter to translate. It is small, but it still exercises the JIT,
`rbigint`, `rlib.parsing` and `rffi`, so it could shake out problems that
the toy targets above do not, but is far simpler than trying to translate
PyPy.

Pyrolog itself would probably needs a little porting first, though this
looks to be general 2 to 3 work as above.

We would try to get it to annotate, rtype, and compile (with and without
the JIT). This'll let us run its test suite and benchmarks against a
binary built with a Python 2 host (a more concrete test for this work).

This is an arbitrarily chosen target, happy to take suggestions if
people have better ideas!

## Translating PyPy with PyPy!

This is the big one! And, the last step is porting the interpreter-level
code in `pypy/` itself. This, by some rough estimates, will be the largest
piece of general 2 to 3 churn. This'll likely just target PyPy 3.12 to save us
duplicate work?

Some ideas, but we're a long way off so this will change:

1. Port the interpreter-level code in `pypy/`.
2. Then, translate PyPy with a PyPy 3 host, and compare it against a binary
   built with a Python 2 host on the test suite and benchmarks.
3. Then, we can bootstrap! A PyPy 3 that translates the next PyPy 3. :-)
4. Finally, switch the buildbots, release builds to the Python 3 host,
   and most importantly, celebrate!

After this can we decide when to remove Python 2 host support,
`twothree.py` and the compatibility things.
