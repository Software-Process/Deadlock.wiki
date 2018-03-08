# REST API

This website implements RESTful API (Representational state transfer) which is a type of architecture used for designing networked applications. REST is defined as being stateless, consisting of client-server protocols and relies on HTTP requests.
* Stateless : The client session is not stored on the server side but rather the client side. A server response consists of all the information necessary to be interpreted by the receiver.
* Client-server : Users request data from a server through a connection and the server provides a response to the request
* HTTP : Syntax in which information is formatted, received and transmitted by web browsers and servers.

## How does it work?
Here are a few types of HTTP requests:
* GET : Used to retrieve data
* POST : Used to submit data 
* PUT : Used to update specified data
* DELETE : Used to delete data
* PATCH : Used to update partial data


Example: Suppose a user wants to access a particular question on the Q&A website by clicking on aquestion link. The HTTP request would be:
```
Given the URL:  /question/5a9f73fa8edff41028b6a065 

router.get('/:questionId', function(req, res, next) { 
  // Access question collection in the database
  // Retrieve information using the id provided in the URL
  // Redirect user to the question page populated with question data
}
``` 
This shows that the user requested to see a question which informed the database to return the question data given the id of the question which resembles the command design pattern.

# Command Design Pattern
 Command is a behavioral design pattern that consists of a Client, an Invoker and a Command. The client refers to the entity that is performing actions, calls or requests. The invoker represents the system which responds to the client's requests and provides a response. The command represents the client's request and consists of a single method which can be interpreted by the invoker. This design pattern is used to encapsulate all information needed to perform an action in a single method. 

## How does it works?
The command design pattern can be seen in this Q&A website where the client is the user session, the commands are the GET, POST, PATCH, PUT and DELETE HTTP requests that the user performs while navigating on the website and the invoker corresponds to the database which contains the collections of the various data types. The script (.hbs) files in the views folder consist of user interaction elements such as links and buttons that perform commands (GET, PUSH, etc) using forms that are handled by the corresponding javascript file in the routes folder.  