### Chapter 2 - Modules of functions

(sharing your code)

38 Pages Long

**Description:**

In this Chapter you learn about Multi line comments. Turning a function into a module and then share that module with the world with PyPI. You will go through how to use the distribution utilities as well as receive instruction as to how to register with PyPi. In the end you have a module of your own on PyPi and installed on your system and ready to use for import.

**The Code:**

No "new"code in this chapter you simple take the print_lol() function and create a module out of it. You do add some arguments to it making it better towards the end. Most of this chapter went over how to create and share modules though.

**python distribution commands:**
> (all commands should be run from the directory where your setup.py is for the module your working with t the moment)

**Build a distribution file:**
 
`python3 setup.py sdist`

**Install your distro to local python copy:**
 
`sudo python3 setup.py install`

**Register your system with PyPI:**
 
`python3 setup.py register`

**Upload your module to PyPI: **

`python3 setup.py sdist upload`


**A sample setup.py file:**

from distutils.core import setup

setup (
        name         = 'name of the module',
        version      = '1.0.0',
        py_modules   = ['usually just the same as name'],
        author       = 'The Author of the code',
        author_email = 'author@email.com',
        url          = 'url the code lives',
        description  = 'A short description',
        license      = 'GPLv3'
)

**Python Lingo:**

1. Use a "triple-quoted string" to include a multiple-line comment in your code.
2. "PyPI" is the Python Package Index and is well worth a visit.
3. A "namespace" is a place in Python's memory where names exist.
4. Python's main namespace is known as `__main__`.


**IDLE Notes:**

1. Press F5 to "run" the code in the IDLE edit window.
2. When you press F5 to "load" a module's code into the IDLE shell, the module's names are specifically imported into IDLE's namespace. This is a convenience when using IDLE. within your code, you need to use the import statement explicitly.


**Python Tools Covered:**

* A **module** is a text file that contains python code.
* The **distribution utilities** let you turn your module into a shareable package.
* the `setup.py` program provides metadata about your module and is used to build, install, and upload your package distrubution.
* Import your module into other programs using **import** statement.
* Each module in python provides its own **namespace**, and the namespace name is used to qualify the module's functions when invoking them using the `module.function()` form.
* Specifically import a function from a module into the current namespace using thee from module `import function` form of the import statement.
* Use `#` to comment-out a line of code or to add a short, one-line comment to your program
* The built-in functions (BIFs) have their own namespace called `__builtins__`, which is automatically included in every Python program. 
* The `range()` BIF can be used with for to iterate a fixed number of times.
* Including `end=''` as a argument to the `print()` BIF switches off its automatic inclusion of a new-line on output.
* Arguments to your functions are **optional** if you provide them with a **default value**. 