[[images/package_diagram.png]]

The root directory contains the following packages:

`views\` <br>
`models\` <br>
`routes\` <br>
`tests\` <br>
`public\` <br>
`bin\`

The models package contains the schemas for every document type that can be stored in the database. The routes require these schemas when interacting with the database through HTTP requests. The www file in the bin package processes the HTTP requests and passes them to the router, which then handles each request appropriately. The routes utilize the results of these requests to render the template fines in the views package. The views package uses resources such as images, javascripts, and stylesheets found in the public package. Finally, The tests package contains test scripts which validate the functions contained in the routes.