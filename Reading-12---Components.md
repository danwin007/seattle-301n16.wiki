# Reading 12 - Components

## [Article - EJS Partials](https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433)

Partials are like HTML variables. They let you repeat a component across multiple pages by placing a variable on the page and updating that variable elsewhere. That way a single change can be reflected on multiple places across the site.

You can create these EJS partials by making a discrete `partial.ejs` file and putting in the html you want. You can then plop in `<%- partial.ejs %>` into the HTML where you want that custom code to be. Note the dash in the opening EJS tag.

Supah EZ!

## [Video - Intro to EJS in ExpressJS](https://www.youtube.com/watch?v=3_xEEH4fTEk&t=0s&index=7&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt)

This is simply a demo of the technique covered in the article. Seems like a super simple and useful technique!!
