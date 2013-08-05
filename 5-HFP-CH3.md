### Chapter 3 - Lets get organized

(functions)

35 Pages Long

**Description:**

This Chapter covers the use of functions. Both built in functions and the creation of your own. The chapter covers the DRY (Don't repeat yourself) principal. It also covers the difference between print() and return(). You also go over stack frames, local variables and why and when something is either in scope or out of scope. The books code for the twitter connection is out of date and does not work. I have provided and alternative, No matter what you decide to do. At least finish the chapter reading and exercise wise. Its still a very valuable chapter. 


**The Code:**

The code in this book reuses the code from chapter two for the same Starbuzz Company. The main feature was sending a message to the CEO's twitter account. This turned out to be a brutal task since the entire concept of sending to twitter using the given function in the book is invalid to date. All functions found online are currently only working in python version 2. In the end when I was re-reading the chapter, I noticed the CEO of Starbuzz just wanted to receive the message on his Cell Phone. So I cut out the middle man (twitter) and rewrote the code to send directly to his phone via text message. It worked out great and I ended up learning way more in this chapter then functions. I do still include the code for connecting to twitter (as far as i got with it) if you wish to try.

twitter code = [GetCoffeePrice2.py](https://github.com/jacobamey/Learning-Python/blob/master/HF-Programming/HFP-CH3/GetCoffeePrice2.py)


Text message code = [GetCoffeePriceText.py](https://github.com/jacobamey/Learning-Python/blob/master/HF-Programming/HFP-CH3/GetCoffeePriceText.py)  -  This is working as of (8/4/2013)

_Note:_ I have a Verizon phone. So I use @vtext.com. If you have a different carrier you will have to look up what your @ extension is. All Carriers to my knowledge to reference your number in email form though. You just need to figure out what yours is if its not Verizon.

I also do not have an SMTP Server. So I hijacked my Google account to send the message for me.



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

[Post from Author](http://forums.oreilly.com/topic/20756-sending-messages-to-twitter)

Twitter say that from 16th August they no longer support basic authentication.
Is there any advice on how this code can be modified?

Note from the Author or Editor:
The solution to this Twitter change of policy is, thanks to David, "fixed" here: http://forums.oreilly.com/content/Head-First-Programming/20756/Sending-Messages-To-Twitter/ 

The fix the Author provides does not really work either. As it stands tweepy is not working with python version 3. 

[Tweepy GitHub](https://github.com/tweepy/tweepy)

Since thats the version I want to learn with It still left me behind. I already came up with my own solution above which in my opinion is better. The Starbuzz CEO still gets his message to his phone. But he does not have to have a twitter account, be signed in to his account and does not have to worry about twitter having issues. He simply receives a text message. Easy alternative to give a finished solution I think.
