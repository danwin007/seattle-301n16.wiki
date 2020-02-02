# EJS - ExpressJS
[Youtube playlist 1-5](https://www.youtube.com/watch?v=IqpfBGsALqc&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt&index=2&t=0s)
***

## 1 - Getting Started

Looks like EJS is a package acquired via NPM.

`npm install ejs`

Implementing via js file:

`app.set('view engine', 'ejs');`

Create new folder: 'views' with 'index.ejs'


## 2 - Injecting values into the views

Going to take route (/) and render in ejs.

Response.render() takes 3 params: (1 is string of filename of 'view', 2 is object of local variables, 3 is callback)

Create object of local variables within the response.render inside app.get(/).

`{foo: bar,}`

This makes the foo variable available inside of the EJS view (index.ejs). Then you can add the foo variable within the index.ejs between the ejs tags (can't quite tell what the tags are as the YouTube video is not HD enough to make out the characters).

## 3 - For loops and arrays

Not sure what to take away from this part. Looks like the person added an object with arrays within the response.render and used EJS to get them to display to the index.ejs page. I didn't catch any for loops in there.

## 4 - If/else statement

I'm noticing that it looks like the EJS tags are code blocks within the existing code blocks. Like a different layer that is weaved into the existing code. Is this wrong? It looks like javascript written within HTML. This is kinda wild.

If a, then this HTML

If b, then that HTML

If I'm understanding this correctly, then this is pretty cool. But also seems kinda messy since you're mixing JS with HTML within the same file. 




