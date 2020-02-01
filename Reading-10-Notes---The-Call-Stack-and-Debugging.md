# Reading 10 - The Call Stack and Debugging

***

## [Article 1 - Call Stack via MDN](https://developer.mozilla.org/en-US/docs/Glossary/Call_stack)

A call stack is a mechanism for an interpreter, to keep track of its place in a script with multiple functions - including which function is being run and which functions are called from within that function.

* When a FN is called, the interpreter adds it to the call stack and then starts running the fn
* Any Fns that are called by that FN are added to the stack further up, and run where their calls are reached
* When the current FN is done, the interpreter takes it off the stack and resumes running where it left off 
* If the stack takes up more space (memory space?) than it had assigned to it, it results in a "stack overflow" error

This all seems similar to the stack we learned about in 201. And reminds me of "The Stack" in Magic: the Gathering. There is a similar concept there also called The Stack. One of the acronyms that helps players remember the mechanics of the interaction is LIFO, Last in, First out. In the second article, I realized that this term came from the programming stack nomenclature. 

## [Article 2 - Understanding the JavaScript call stack](https://www.freecodecamp.org/news/understanding-the-javascript-call-stack-861e41ae61d4/)

The JavaScript engine is a single-threaded (one operation at a time) interpreter comprising of a heap and a single call stack. The stack is primarily used for function invocation (calls). As the call stack is single, executions are done one at a time, from top to bottom. This means it is synchronous - things happen in the order called.

**What is the call stack?**

A call stack is a data structure that uses the Last In, First Out (LIFO) principle to temporarily store and manage function invocations.

When a function is called, all of its bits and pieces are pushed into the call stack to form a stack frame. The stack frame is a memory location in the stack. The memory is cleared when the function returns as it is popped out of the stack.

The stack maintains a record of position and knows the next function to call. It then removes it after it is fully executed. 

**Stack Overflows**

Stack overflows happen when there is a recursive function without an exit point. The browser has a maximum stack call that it can handle before throwing a stack error.

## [Article 3 - JavaScript error messages && debugging](https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c)

**Types of error messages**

1. Reference errors: usually occurs when you try to use a variable that is not yet declared
2. Syntax errors: occurs when you have something that cannot be parsed IRT syntax, like trying to parse an invalid object using JSON.parse
3. Range errors: trying to manipulate an object with a length while giving it an invalid length // best practice is to not mutate variables when possible
4. Type errors: occurs when the data types used are incompatible, or when accessing a property that hasn't been defined/declared

**Debugging**

Liberal use of `console.log()` will save you here. You can also use debugger statements or add conditional breakpoints

**Call stack**

This is part of Chrome dev tools Sources tab. It allows you to visualize the call stack as your interpreter runs. That allows you see what your code is doing. It also shows you which line invoked each part of the stack. This feature is easier to use when you name your functions as it will not display anonymous functions. You can also use `console.trace()` where you want to log stack things.

**Handling errors**

You should try to catch errors when possible so your code has fallbacks to default states. You should also use descriptive Catch messages which can function almost like console.logs within your code, telling you what broke and where it is. This should also keep your app running even if there is a bug. This is better than having the entire thing crash.
 
**Tools to avoid runtime errors**

JavaScript is not a compiled language so errors will happen at runtime. You can only see what is wrong after you run the code. You can use tools like:
- quokka, to eval code as you type
- eslint, to make sure your code fits a style guide
- TypeScript, can make JavaScript behave like a strongly typed language







