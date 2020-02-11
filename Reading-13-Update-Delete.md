# Update / Delete

https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data

## Sending form data

**Client/Server architecture**

The HTML form on a page is simply a user-friendly way to prep an HTTP request to a remote server.

### Client side

Data structure defined by the <form> element. All form attributes are meant to config the request once <submit> button is hit. 

**Action**

Defines where the data is sent. Its value must be a relative/absolute URL. If no value is defined, the data will be sent to the URL of the containing form. Names and values on form controls are sent to server as name=value pairs joined with ampersands.

The action value should be a file on the server that can handle incoming data. The server then responds, handling the data and loading the URL defined by the action attribute, causing a new page load or refresh depending on where the action points.

**Method**

Defines how the data is sent. The most common methods are GET and POST.

All HTTP requests consist of two parts: a Header and a Body. Header contains metadata usually about the browser. Body contains info the server needs to process the request.

GET

Used when the browser needs to ask the server to send back a given resource. If the body is empty, the form sends data in this method by appending data to the URL in the action. The data is appended in a series of name/value pairs following a ? And separated by =, with each pair broken up with &.

POST

Used when the browser asks for a server response that takes into account the data provided int he body of the HTTP request. Forms sent using this method have data appended to the body of the HTTP request. Data is not appended to the URL. 

**Viewing HTTP Requests**

HTTP requests are not displayed to the user. You can view them using dev tools after submitting the form:
* open dev tools
* select “network”
* select “all”
* select “foo.com” in the “name” tab
* select “headers”

The only thing displayed to the user is the URL called. If you need to send sensitive data, like a password, never use GET. POST is also preferred for sending large amounts of data as many servers limit the length of URLs they accept.

### Server side

When receiving data, the server gets a string of key/value pairs that must be parsed. The way you access the string depends on the dev platform and frameworks you are using. 

Data framework tools:
* php
* python
* django for python
* larval for php
* express / node.js
* Ruby on Rails for ruby

It is uncommon to use server-side tech directly. More common to use a framework that makes it easier to use the server-side tech.

### Sending files

Files are binary data. All other data is text data. Because HTTP is a text protocol, there are special ways to handle binary data.

**enctype attribute** 

This lets you specify the value of the content-type HTTP header. This header tells the server what kind of data is being sent. To send files, you need to take these extra steps:
* set method attribute to POST, as file content can’t be put inside URL params
* set value of encrypt to <multipart/form-data> because the data will be split into multiple parts, one for each file and one for the text data included
* include one or more <input type=“file> controls to allow users to select the files to be uploaded

**Security issues** 

HTML forms are common server attack points. The problem comes from the way the server handles data. 

You fight these threats by never trusting your users. All data must be checked and sanitized. 
* escape potentially dangerous characters
* limit the amount of incoming data, allow only what is necessary
* sandbox uploaded files

