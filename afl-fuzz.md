# Overview

* Instrumenting programs for AFL

When source code is available, instrumentation can be injected by a companion tool that works as a drop-in replacement for gcc or clang in any standard build process for third-party code.

The instrumentation has a fairly modest performance impact; in conjunction with other optimizations implemented by afl-fuzz, most programs can be fuzzed as fast or even faster than possible with traditional tools.


# Reference
* https://lcamtuf.coredump.cx/afl/ 
* https://afl-1.readthedocs.io/en/latest/fuzzing.html