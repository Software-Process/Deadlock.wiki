## Preparation

#### New dependencies

* mocha
* chai
* chai-http

#### File modifications

##### package.json

"scripts": {
    "start": "nodemon ./bin/www",
    "test": "mocha  --exit" //line to be added
  },

## Syntax

```
it('New user saved to test database', function(done) {
      var testName = testUser({
        _id: '5a9a2faaed11053a7c92964d',
        userName: 'soenClass',
        password: 'soen341',
        biography: 'This is the user for the 341 class',
      });
 
      testName.save(done);
    });
```

The above sends a properly-formatted request to the server (.get followed by the route to be used). On success (if the received status code matches), the test shows as successful, on failure is reports the code expected (hardcoded), and the code received. 

```
it('Should retrieve username from test database', function(done) {
      testUser.find({userName: 'soenClass'}, (err, name) => {
        if(err) {throw err;}
        if(name.length === 0) {throw new Error('No data!');}
        done();
      });
    });
```

The above syntax is used for post requests, sending a json object in a post request and checking the answer. 

Travis CI will automatically run the tests under /tests directory with the proper formatting. 





