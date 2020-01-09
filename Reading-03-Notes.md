301 Read 03 notes

 # Flexbox and Templating

## Handlebars.js

This is a templating engine based on Mustache template language.

You add handlebars by going to handlebarsjs.com, downloading the latest version, and adding the script to your library with a <script> tag. You can also use a CDN version.

**Templates**

You can include templates in your page with the <script> tag.

Template syntax contains HTML and text mixed with handlebars expressions. Expressions are wrapped in 2x/3s curly braces. {{}} {{{}}}

Expressions tell handlebars to include the val of vars or to execute helper FNs.

Templates need to be compiled into JS FN before use.

**Expressions {{}}**

Data printed via expression is automatically HTML escaped. If you want to print raw HTML, then you should use triple curly {{{}}}.

**Context**

This is the object where properties you include in curly braces are looked up. Every template will have a context. 

**Helpers**

Handlebars won’t let you write JS directly within templates. You use helpers instead. These are JS FN you call from templates.

To call a helper, use it as an expression {{helpername}}.

You can pass param as well: {{helpername 123}}.

To create helper, use registerHelper FN.

**Block helpers**

Block helpers are like regular helpers. But they have opening and closing tags built in, like #if and #each.

Use Handlebars.registerHelper() to create a block helper.

## Flexbox

Flexbox provides a more efficient way to layout sites. It gives the container the ability to alter dimensions. Mostly for responsive use on diff screen sizes. It is direction agnostic too.

Flexbox is best for components of an app and small-scale layouts. Grid is better for larger scale layouts.

Flexbox is a module and not a single property.  

**Main axis**
* Main-start
* Main-end
* Main-size

**Cross axis**
* Cross-start
* Cross-end
* cross-size

**Properties for the Parent | flex container**

**display**

**Flex-direction**
* Row, ltr, rtl
* Row-reverse, ltr, rtl
* Column
* Column-reverse
* Row-reverse

**Flex-wrap**
* nowrap
* Wrap
* wrap-reverse

**Flex-flow**
* Shorthand for:
* Flex-direction
* Flex-wrap
* Default: row nowrap

**Justify-content**
* Flex-start
* Flex-end
* Start
* End
* Left
* Right
* Center
* space-between
* Space-around
* Space-evenly
* Safe | unsafe

**Align-items**
* Stretch (default)
* Flex-start / start/ self-start
* Flex-end / end / self-end
* Center
* Baseline
* Safe / unsafe

**Align-content**
* Flex-start / start
* Flex-end / end
* Center
* Space-between 
* space-around
* Space-evenly
* Stretch (default)
* Safe / unsafe

**Properties for the Children | flex items**

**Order**

**Flex-grow**
* Neg numbers invalid

**Flex-shrink**
* Neg numbers invalid

**Flex-basis**
* <length>
* Auto
* Content

**flex**
* Shorthand for:
* Flex-grow | flex-shrink | flex-basis
* Default: 0 1 auto

**Align-self**
* Auto, flex-start, flex-end, center, baseline, stretch



