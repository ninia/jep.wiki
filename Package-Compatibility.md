While Jep runs Python code using the standard CPython interpreter, not all Python packages work correctly with Jep.  This is usually due to running Python as an embedded interpreter with sub-interpreters instead of as a standalone process.  Depending on how a package's code is written, it may not work well in an embedded interpreter.

Below are a list of packages that have been tested with Jep, rated on a 5 star scale of how well they work with Jep.  **Note that packages may move to different ratings as more testing/usage occurs and when new versions are released.**  (Please add to the list if you are fairly confident that your assessment applies across multiple platforms).

If you are using a package that is a CPython extension, i.e. it has C or Cython code, and encounter some odd behavior or errors, please see the [[Workarounds for CPython Extensions|Workarounds for CPython Extensions]] page for some ideas about how you may be able to avoid those errors.

***
### ★★★★★
(works great with Jep, no known issues)
* Any pure python packages, i.e. only python files (no C, cython, etc)
  * dateutil
  * pupynere
  * pytz
* shapely


***
### ★★★★
(works well with Jep, a few minor issues have been identified)
* cvxpy


***
### ★★★
(works somewhat with Jep, but there are some issues and workarounds may need to be employed)
* numpy
 * Don't ignore the thread warnings or you can deadlock
 * Starting in Jep 3.6 it is recommended to add numpy to the shared modules in the JepConfig for any Jep instance where numpy is used.
 * When numpy is not a shared module, or for versions of Jep before 3.6 numpy must be used with care:
    * In Python 2 any instance of Jep that imports numpy should not be closed
    * In Python 3 numpy can only be used from one Jep instance
* scipy
 * same pitfalls as numpy


***
### ☆☆☆
(seems to work with Jep but it needs more testing to accurately assess)
* matplotlib


***
### ★★
(works somewhat with Jep, but it has major issues and is probably a bad idea)
* Tkinter


***
### ★
(does not work safely with Jep at all)
* pytables


***
### TBD (to be determined, needs tested)
* ipython
* pillow