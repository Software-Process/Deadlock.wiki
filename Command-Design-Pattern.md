# REST API

This website utilizes RESTful API (Representational state transfer) which is a type of architecture used for designing networked applications. REST is defined as being stateless, consisting of client-server protocols and replies on HTTP requests.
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
 