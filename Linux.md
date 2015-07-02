LD_PRELOAD
-----------------
Due to some (common) difficulties with Java and C projects
that dlopen libraries, you may need to set the LD_PRELOAD environment
variable. That's in addition to setting LD_LIBRARY_PATH if you've
installed libjep into a directory not cached by ld.so.  See the contents of the installed ``jep`` script for an example how to do this. The script should have the correct values for your interpreter and virtualenv (if present).

LD_PRELOAD only applies to *nix systems, not Windows or OS X.  Even on Linux, it may not be required to be set on your system.  With the latest versions of Jep, LD_PRELOAD no longer seems to be required on *nix as it was before.