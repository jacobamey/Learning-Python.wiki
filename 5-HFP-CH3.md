### Chapter 3 - Lets get organized

(functions)

35 Pages Long

**Description:**

This Chapter covers the use of functions. Both built in functions and the creation of your own. The chapter covers the DRY (Don't repeat yourself) principal. It also covers the difference between print() and return(). You also go over stack frames, local variables and why and when something is either in scope or out of scope. 


**The Code:**

The code in this book re uses the code from chapter two for the same starbuzz company. The main feature was sending a message to the CEO's twitter account. This turned out to be a brutal task since the entire concept of sending to twitter using the given function is invalid to date. All functions found online are currently only working in python version 2. In the end when I was re reading the chapter I noticed the CEO of starbuzz just wanted to receive the message on his Cell Phone. So I cut out the middle man (twitter) and re wrote the code to send directly to his phone via text message. It worked out great and ended up learning way more in this chapter the functions. I do still include code for connecting to twitter (as far as i got with it) if you wish to try.

twitter code = [GetCoffeePrice2.py](https://github.com/jacobamey/Learning-Python/blob/master/HF-Programming/HFP-CH3/GetCoffeePrice2.py)


Text message code = [GetCoffeePriceText.py](https://github.com/jacobamey/Learning-Python/blob/master/HF-Programming/HFP-CH3/GetCoffeePriceText.py)  -  This is working as of (8/4/2013)

_Note:_ I have a Verizon phone. So I use @vtext.com. If you have a different carrier you will have to look up what your @ extension is. All Carriers to my knowledge to reference your number in email form though. You just need to figure out what yours is if its not Verizon.




**Main Concepts Covered:**

1. Avoid code duplication with functions.
2. Parameters are variables that you can pass to functions.
3. Functions can return values.
4. Computers use stack frames to record and track variables.
5. When you call a function, a new stack frame is created for the function use.
6. Stack frames (and local variables) are thrown away when you exit a function.
7. A variable is said to be "in scope" whenever it's value can be seen by some code.

**Python Tools Covered:**

* Use `def` to create (define) functions.
* Use `return()` to send a value back to the code that called the function.
* Pass Parameters to functions by placing them between parentheses `a_function()`.


**ERATA:**