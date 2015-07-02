### Build

CPython extensions generally need to be built with the same compiler that
built Python. That's usually MSVC.  MSVC needs to be installed prior to
building Jep.

**New in 3.4**: Jep can be built on Windows with `python setup.py build`.


**Known Issues**
* [setup.py fails on Windows if Java has a space in the path](https://github.com/mrj0/jep/issues/12)
* [Windows build doesn't work with Microsoft Visual C++ Compiler for Python](https://github.com/mrj0/jep/issues/13)
* [Jep build fails with mingw](https://github.com/mrj0/jep/issues/10)

Therefore, unless you are an expert at building on Windows and want to help solve some of these issues, you will need Microsoft Visual Studio.  Microsoft Visual Studio Express is available for free.  You will also need to install Java to a location without spaces in the path and set the JAVA_HOME environment variable in the system settings.

The setup.py build should produce a jep.pyd file and rename it to jep.dll.  [pyd files are very similar to DLLs](https://docs.python.org/2/faq/windows.html#is-a-pyd-file-the-same-as-a-dll).  If Python were to load the library, we'd probably want a pyd file, but since the library will be loaded from Java, we need a DLL.  The DLL will retain a manifest in the file so the operating system can load it correctly.  If by chance you somehow end up with both jep.pyd and jep.dll, you must remove the jep.pyd file as it will get loaded first and will not work correctly.


**Alternative (_deprecated_) build**: Open Jep as a project in Microsoft Visual Studio and build within Visual Studio.  The [windows](https://github.com/mrj0/jep/tree/master/windows) directory exists to support this alternative.  If using a version of Jep prior to 3.4, this is the recommended way to build on Windows.