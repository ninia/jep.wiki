While Jep runs Python code using the standard CPython interpreter, not all Python packages work correctly with Jep.  This is usually due to running Python as an embedded interpreter with sub-interpreters instead of as a standalone process.  Depending on how a package's code is written, it may not work well in an embedded interpreter.

Below are a list of packages that have been tested with Jep, rated on a 5 star scale of how well they work with Jep.  **Note that packages may move to different ratings as more testing/usage occurs and when new versions are released.**  (Please add to the list if you are fairly confident that your assessment applies across multiple platforms).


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
* numpy


***
### ★★★
(works somewhat with Jep, but there are some issues)
* None identified yet


***
### ☆☆☆
(seems to work with Jep but it needs more testing to accurately assess)
* scipy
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