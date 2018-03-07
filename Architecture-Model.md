# Architecture Model

## Multi-Layered Architecture
![model](https://user-images.githubusercontent.com/33661351/37124437-338a9240-2236-11e8-82f7-be5ce57cfcbc.PNG)

### Reasoning
The architecture for our web application can be simplified with above model. The reasoning behind this choice of model is that the application was built in layers. The bottom-most layers represent the core functions that will provide services to the above layers and will be used throughout the entire system. For example, the question application logic relies on the user layer since the user account management / creation layer allows for bonus functionality in the form of accepting replies and saving who votes on which question. The database management is at the bottom since all of the above layers depend on the data that is being stored inside the database.
