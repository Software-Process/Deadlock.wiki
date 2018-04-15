# Architecture Model

## Model-View-Controller (MVC) Architecture
![architecture diagram soen 341 5](https://user-images.githubusercontent.com/33661351/38781746-f553a2aa-40b7-11e8-8286-198a81225688.png)

### Component Details

Model: The model part of this system is the MongoDB database which stores all of the information relative to the functionality of the site. For example, a piece of data that is stored in the database would be the information related to a specific user account, such as their username and password.

Controller/Routes: The routes part of this system allows the website to manipulate the data based on the command given to it. An example could be a user query in the form of a POST request to add a question to the database or an up-vote on reply. This part is crucial to functionality of the website since our views component does not directly access the database. Instead, a Node package called Handlebars is used to allow the routes component to render the data to the views component, regardless of its structure. 

Views: The views component of the architecture is the primary user interaction point of the system. It is from this component that server requests are sent to routes to be executed and the data is presented in user-friendly fashion. It functions similarly to the design pattern similar Observer in that we are able to use interfaces (Handlebars) that update themselves whenever the data is manipulated in the back-end. While this system does not explicitly use the typical approach of Observer, it uses the same methodology. 

### Development View Model of Software Architecture
A diagram of how the architecture is viewed at development time can be seen on the following wiki: https://github.com/Software-Process/Software-Process.github.io/wiki/Package-Structure.
 
This package structure diagram allows the developer to easily enforce the overall MVC architecture of the system by providing very clear separations between the model, view and controller (or routes in this case). In general, the MVC architecture is to separate manipulation and presentation of data into two different components. This website does so by providing two very distinct types of files, the routes' .js files and the views' .hbs (handlebar) files. The handlebar files have a unique function that allow back-end data to be presented to the user, regardless of what happens to this data in the back-end manipulation. This way, whenever any development has to be done to this site, the developer does not need to keep in mind drastic side-effects to either the front-end or back-end functionality, as long as the interface remains the same, due to the overall architecture of the system.




