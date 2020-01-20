# Reading 07 APIs

## HTTP
**Rest**
Rest is an architectural style that the entire world wide web is built upon.
 
## APIs
Allows machines to talk to other machines anywhere else in the world. Seems like APIs provide a common “machine language” such that all machines can understand each other. 

**URL**
Everything a machine needs to talk about has a corresponding URL. The rest of the world has agreed upon this nomenclature for resource reference. URLs can be thought of as nouns.

**HTTP**
Verbs and Nouns. When you visit a web page, the browser does an HTTP GET (verb) on the URL (noun) you typed in. Then returns a web page.

**GET**
Images on webpages are nouns as well. And the browser does GET verbs to find and use them. All of the web “nouns” can have a GET verb applied to them. 

A browser mostly GETs stuff. HTTP is for more than GETing though. When a browser GETs a resource, it returns it in a human-readable form. 

When a machine GETS a resource via API, it is returned in machine-readable form. 

So humans need to make machine-readable forms of all their information they would like to share. 

**POST, PUT, PATCH**
HTTP POST is used when one system needs to add something to another system.

PUT is used for replacing stuff.

PATCH is used for a partial update.  