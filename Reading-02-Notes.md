# Read 02 - jQuery, Events, and THE DOM

## jQuery

jQuery is a JS library that you attach to your pages. Allows you to find elements with CSS selectors and modify the elements with jQ methods.

This tool actually creates special functions called `jQuery()`. The shorthand version is `$()`. The jQ fn has a single parameter: a CSS-style selector. **ex: $('li.hot') **

This is similar to DOM manipulations but lets you do the same thing with much fewer lines of code. 

First you use jQ to select an element. Then you use a jQ method to do something to that element.

**ex: $('li.hot').addClass('complete');**

This is better than traditional DOM manipulations because:
* it is cross browser, no need for fallback code
* it's easier to select elements
* event handling is simpler
* methods affect all selected elements without needing to loop through
* there are many different methods for popular tasks
* once an element is selected, you can apply multiple methods to it

jQuery doesn't do anything you can't already do with JavaScript. However, it makes coding much simpler.

**jQuery Selection**

When you select elements, a jQ object is returned. This is known as a matched set or a jQuery selection. The selected elements are placed into an array and given an index.


**jQuery methods that get and set data**

When using jQ to get info, the method will get data from the first element in the matched set. In other words, it accesses the first index item in the jQ object. To get data from a different element in the array, you will need to traverse or filter the selection. 

When using jQ to set info, the method will update all of the elements in the matched set. It touches every element in the array.

jQ objects store references to their corresponding nodes in the DOM. They do not copy the nodes.
jQ object creation takes processing resources. So it is more efficient to store a jQ object in a variable to access later, rather than create the same jQ object again. jQ object references often include a $ to help you know it's a jQ var.

ex: `$listItems = $('li');`

**LOOPING and CHAINING**

In jQuery, you do not need to loop as often since you can update all elements in the selection at once. This is known as Implicit Iteration. 

You can also use multiple methods on the same selection by using dot notation for each method. This is known as Chaining. You can chain on the same line or break the code out, placing each method on its own line for ease of reading. Most methods used to Update the selection can be chained. Methods that Retrieve data from the DOM CANNOT be chained.


## Method Outline

Page Readiness
- .ready()
- $(document).ready(function){ // script });
- $(function() { //script });

Get El Content
- .html()
- .text()
- .append()

Updating El
- .html()
- .text()
- .replaceWith()
- .remove()

Inserting El
- .before()
- .after()
- .prepend()
- .append()

Getting & Setting Attr Val
- .attr()
- .removeAttr()
- .addClass()
- .removeClass()

Getting & Setting CSS Properties
- .css()

Working w Each El in a Selection
- .each()
- this // $(this)

Event Methods 
- .on()



