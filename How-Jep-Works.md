### Basics
Jep uses JNI and the CPython API to start up a top/initial Python interpreter inside the JVM.  This top interpreter will never be used except to initialize and shut down python.  When you create a Jep instance in Java, a sub-interpreter will be created for that Jep instance and will remain in memory until the Jep instance is closed with jep.close().

### Sandboxed interpreters
Each Jep instance's interpreter is sandboxed apart from the other interpreters.  This means a change to the imported modules, global variables, etc in one interpreter will not be reflected in other interpreters.  However, this rule does not apply to CPython extensions.  There is no way to strictly enforce a CPython extension is implemented in a way that supports sandboxing.  A simple example would be if a CPython extension library has a global static variable that is used throughout the library.  A change to that static variable in one sub-interpreter would affect the other sub-interpreters since it is the same reference in memory.  Note that the same rule applies to Java static variables or singletons.  Since only one exists in the JVM, a change to that static variable will be reflected in all Python sub-interpreters.

### Threading complications
Due to complications and limitations of JNI, a thread that creates a Jep instance must be reused for all method calls to that Jep instance.  Jep will enforce this and throw exceptions mentioning invalid thread access.  (_In the future we hope to simplify or provide utilities for thread management_).

More than one Jep instance should not be run on the same thread at the same time.  While this is technically allowed, it can potentially mess up the thread state and lead to deadlock in the Python interpreter.  This will probably be changed to throw an exception if encountered in the future.

### Objects
Jep will automatically convert Java primitives and Strings sent into the Python sub-interpreter into Python primitives and String.  Java objects will be converted to PyJobjects which wrap the underlying Java object and present an interface understandable to Python.  From the point-of-view of the Python sub-interpreter, a PyJobject is just another Python object with a select set of attributes (fields and methods) on it.

Jep does not currently have as strong of support for manipulating Python objects with Java code.  Python strings and primitives will be automatically converted to their Java equivalent when passed/returned to Java.  For some common types Jep will attempt an automatic conversion to a Java type, but in general it is unsafe to attempt to pass a pure python object into Java.  (_We aim to improve this in a future release_).  For these scenarios, it is best to either manually convert the Python object to a Java object or manipulate the Python object by using Jep.eval() and methods defined in python.  For example, `jep.eval("x = foo(y)");`.

### Memory usage
Jep will use both Java heap memory and native (aka direct or system) memory.  All the Java objects will be using heap memory, while any Python objects will be using native memory.  The wrapper objects such as PyJobject will actually be using both heap memory for the Java object and native memory for the associated pointers of the PyJobject.

If an application shows a high amount of memory usage but low heap usage, it's possible that the application is leaking Python objects.  Using `Jep.set(String, Object)` will set a global variable in the sub-interpreter as will evals such as `jep.eval("x = 4 + 5");`.  Always make sure to close Jep instances when finished with them, and use local scope (e.g. variables existing only in methods) to try and ensure automatic cleanup.