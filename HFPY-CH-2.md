### Chapter 2 - Modules of functions

(sharing your code)

38 Pages Long

**Description:**




 

**The Code:**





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
