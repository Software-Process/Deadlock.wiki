# Architecture Model

## Multi-Layered Architecture
![model](https://user-images.githubusercontent.com/33661351/37125212-96933e3e-2239-11e8-856e-c40c33088542.PNG)

### Reasoning
The architecture for our web application is illustrated by the above model. The reasoning behind this choice of model is that the application was developed in layers. 

The bottom-most layers represent the core functions that will provide services to the above layers and will be used throughout the entire system. For example, the question application logic relies on the user layer since the user account management/creation layer allows for additional functionality in the form of accepting replies and saving who votes on which question. Database management and querying is an example of an infrastructure layer, since all of the above layers depend on the data that is being stored inside the database.

However, some of the upper layers of the architecture (namely, systems such as the user interface) handle specific domains of the application such as the presentation layer, in which data has been queried and processed and is ultimately displayed to the user. Such systems tend to be more specialized in their function (for example, layout or styling) when compared to the lower level layers such as data management or application logic.
