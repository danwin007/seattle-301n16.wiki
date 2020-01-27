# Reading 09 Notes - Refactoring

## Concepts of Functional Programming in Javascript

https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa

**Functional Programming**
* A programming paradigm - a style of coding that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data

**Pure Functions**
* Returns the same result if given the same arguments - aka deterministic
* Does not cause any observable side effects

TLDR, pure functions do not rely on unstable outside data? It does not read or depend on external files? It does not rely on random number generators.

“Does not cause any observable side effects”
* Does not modify a global object or parameter passed by reference
* Every function is isolated and unable to impact the parts of the system

Pure functions are stable, consistent, and predictable. Easier to test. Don’t need to mock anything. Can unit test pure functions with diff contexts.

**Immutability**
* Immutable data’s state cannot be changed after it is created. If you want to change an immutable object, you instead create a new object with a new value. 
* We can use recursion to handle immutability in iteration aka for loops - not sure what recursion means???

**Referential Transparency**
* If a function consistently yields the same result for the same input
* This is the consequence of having a pure function with immutable data


**Functions as first-class entities**
* Idea that functions are treated as values and used as data simultaneously
* Can be referred to from constants and variables
* Can be passed as a parameter to other functions
* Be returned as a result from other functions

**Higher-order functions**
* Takes one or more functions as arguments
* Returns function as result

**Filter**
I didn’t really understand the declarative section of this part

**Map**
* Transforms a collection by applying a function to all of its elements and building a new collection from the returned values
* Is good for these philosophies because it creates a new array rather than changing existing arrays

**Reduce**
Didn’t really understand this part either


## Refactoring Javascript for Performance and Readability

https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec

Good code lives in the middle ground between speed and comprehension.

_LOL the rest of the article I did not understand._
