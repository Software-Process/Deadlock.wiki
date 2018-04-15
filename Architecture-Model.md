# Architecture Model

## Model-View-Controller (MVC) Architecture
![architecture diagram soen 341 5](https://user-images.githubusercontent.com/33661351/38781746-f553a2aa-40b7-11e8-8286-198a81225688.png)

### Development View Model of Software Architecture
A diagram of how the architecture is viewed at development time can be seen on the following wiki: https://github.com/Software-Process/Software-Process.github.io/wiki/Package-Structure.
 
This package structure diagram allows the developer to easily enforce the overall MVC architecture of the system by providing very clear separations between the model, view and controller (or routes in this case). In general, the MVC architecture is to separate manipulation and presentation of data into two different components to make it easier on the developer when future changes have to be made to the system. This website does so by providing two very distinct types of files, the routes' .js files and the views' .hbs (handlebar) files. The handlebar files have a unique function that allow back-end data to be presented to the user, regardless of what happens to this data in the back-end manipulation. This way, whenever any development has to be done to this site, the developer does not need to keep in mind drastic side-effects to either the front-end or back-end functionality due to the overall architecture of the system.



