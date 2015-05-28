### Unsatisfied Link Error: no jep in java.library.path
This error informs you that the Java process cannot find Jep's built C library.  The name of the library is somewhat platform dependent, it is usually **libjep.so** on Linux, **libjep.jnilib** on OS X, and **jep.dll** on Windows.  A few different ways exist to fix the problem:

1. Place the shared library where Python has its other shared libraries.  This is usually python/lib with *nix systems and python/dlls with Windows systems.
1. Set an environment variable that tells Java the directory of the Jep shared library.
    * On Linux, set `LD_LIBRARY_PATH`.
    * On OS X, set `DY_LD_LIBRARY_PATH`.
    * On Windows, set `PATH`.
1. Pass the argument `-Djava.library.path` to your Java process with the location of the Jep shared library.

See http://stackoverflow.com/questions/20038789/default-java-library-path for more information.


### Fatal Python error: PyThreadState_Get: no current thread
This error is usually on *nix systems when LD_PRELOAD needs to be set.  This is more likely to be encountered if the libjep.so is in a separate location from the python library.  LD_PRELOAD should be set to the specific python library, such as `EXPORT LD_PRELOAD="/absolute/path/to/libpython2.7.so"`.  See the jep script produced by setup.py for your platform for the correct settings.
