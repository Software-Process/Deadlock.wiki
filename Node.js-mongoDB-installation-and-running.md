_In order to run and use a MongoDB database, Node.Js and MongoDB must be installed._
# Downloading Node.Js
1. Node.js can be downloaded from https://nodejs.org/en/
2. Download the version recommended for your OS (For 64-bit Windows it is currently 8.9.4 LTS.) 
3. Install Node.js

## Verify that Node.js has installed correctly
1. Open the terminal (Start -> Run and type "cmd")
2. Type "node". If the terminal enters into a programming state (i.e. it shows '>'), then Node has successfully been installed

Note: In the programming state (">"), it is possible to run JavaScript code. However, it is not meant to be used as an editor. 

# Downloading MongoDB
![](https://i.imgur.com/3um46U9.png)
1. MongoDB can be downloaded from https://www.mongodb.com/download-center#community
2. Click the "Community Server" tab 
3. Download and install the current stable release (3.6.2) package

### Installation Notes
* Note where MongoDB is being installed (It will most likely install in the C drive unless specified) 

* Ensure that MongoDB Compass Community is also installed, it is a GUI program that organizes a database and allows us to see the content of the database. 

* Create an empty directory in C:\data\db

# Installing MongoDB driver using Node
1. Once Node.js and MongoDB have been installed, open the terminal, and navigate to the root directory of the project, should be the same directory with the main node.js file (should be app.js)
2. Type "node install mongodb"

This will install the official MongoDB driver into the directory

# Running a database locally
1. Open another terminal
2. Navigate to the directory where MongoDB is installed ("C:\Program Files\MongoDB\Server\3.6\bin")
3. Once in the bin folder, type "mongod" or "mongod.exe". This will launch the server. 

Note that in order for the database to stay active, this terminal must be kept open. In order to close the server press "Ctrl + C" or simply close the terminal.