### Unsatisfied Link Error: no jep in java.library.path
This error informs you that the Java process cannot find Jep's built C library.  The name of the library is somewhat platform dependent, it is usually **libjep.so** on Linux, **libjep.jnilib** on OS X, and **jep.dll** on Windows.  A few different ways exist to fix the problem:

1. Place the shared library where Python has its other shared libraries.  This is usually python/lib with *nix systems and python/dlls with Windows systems.
1. Set an environment variable that tells Java the directory of the Jep shared library.
    * On Linux, set `LD_LIBRARY_PATH`.
    * On OS X, set `DY_LD_LIBRARY_PATH`.
    * On Windows, set `PATH`.
1. Pass the argument `-Djava.library.path` to your Java process with the location of the Jep shared library.

See http://stackoverflow.com/questions/20038789/default-java-library-path for more information.


### Fatal Python error
This error is usually seen when there are multiple versions of Python installed on a system.  To correct the problem, ensure that the environment variables `PATH` and `LD_LIBRARY_PATH` are consistent (ie both referencing the same install of python).


###TODO
1. Get exact wording of errors
2. Add section on LD_PRELOAD