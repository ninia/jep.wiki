# Annual Minor Releases

We attempt to do a minor version release of Jep approximately once a year. Typically this occurs around the time of a new release of Python so we can ensure any compatibility issues are resolved. We try to follow Semantic Versioning and keep backwards compatibility with old releases but Jep has alot of exposed internals in python that can occasionally change in a minor release, we will include a comment in the release notes documenting any potential compatibility issues.

# Occasional Patch Releases
Patches are typically released as needed when there is a regression, stability problem, or build problem that needs to be resolved. Typically only the latest minor version will be patched. We try very hard not to introduce any changes in an incremental release that could affect compatibility.

# Note

Keep in mind Jep currently has no paid developers or corporate sponsors so there are no firm release dates, it depends on my personal schedule as much as any technical issues.

# Upcoming Releases

## Jep 4.1

Jep 4.1 will resolve any compatibility issues that arrise from Python 3.11 so it will be released after Python 3.11. Python 3.11 is currently scheduled for 2022-10-03 so Jep 4.1 will be released shortly after that

Jep 4.1 will transition from distutils to setuptools because distutils is being [removed from python 3.12](https://peps.python.org/pep-0632/). Although the Jep changes are complete we are really hoping to test against an early development build of 3.12 before releasing Jep 4.1.

### New features

* Build now uses setuptools instead of distutils.
* Java classes can now override special python methods, such as `__repr__` and `__add__`, to control python behavior.
* Improved automatic location of libpython for some some conda or venv installations.

## Jep 4.2

Jep 4.2 will likely be released in the second half of 2023.

There is no Python 3.12 release schedule yet but we will try to fix any compatibility issues with Python 3.12 before releasing Jep 4.2

Oracle is planning to release a [LTS Version of Java 21 in September 2023](https://www.oracle.com/java/technologies/java-se-support-roadmap.html), we will try to test compatibility with OpenJDK 21 before releasing Jep 3.12.

### New Features

TBD