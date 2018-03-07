## Preparation

#### New dependencies

* mocha
* chai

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

The above sends a properly-formatted request to the server. On success (if the received status code matches), the test shows as successful, on failure is reports the code expected (hardcoded), and the code received. 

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

```
 it('Dont save incorrect title format to database', function(done) {
      //Should not be able to save this item
      var wrongSave = questionTest({
        notTitle: 'Not a title'
      });
      wrongSave.save(err => {
        if(err) { return done(); }
        throw new Error('Should generate error!');
      });
    });
```
The above is to prevent the ability to send wrongly formatted questions to the database.

```
 it('Able to update title from the test database', function(done) {
      var oldTitle = {title: 'This is a title'};
      var newTitle = {title: 'This is a new title'};

      questionTest.update(oldTitle, newTitle, (err, name) => {
        if(err) {throw err;}
        if(name.length === 0) {throw new Error('No data!');}
        done();
      });
    });
```
The above is testing whether we are able to update the questions in the database for example a new title.

```
 it('Should delete data from the test database', function(done) {
      var testName = questionTest({
        _id: '5a9a2faaed11053a7c92964d',
        title: 'This is a new title',
        text: 'Hello',
        author: 'Peter',
        date : '2018-08-08',
      });
      questionTest.deleteOne(testName, (err, name) => {
        if(err) {throw err;}
        if(name.length === 0) {throw new Error('No data!');}
        done();
      });
    });
```
The code above is to test whether we can successfully delete a question from the database.


For testing functions, we must first export the functions in the Javascript files by adding
```
module.exports = {checkFilled, clear};
```

This code will export the functions checkFilled and clear. This will allow the spec to grab those functions and tests them using this format. We import these functions by using:

```
const chai = require('chai');
var assert = chai.assert;
var expect = require('chai').expect;

var testing = require('../public/javascripts/question-prompt');

```
After importing the functions into the spec file, we are not able to test them with the following format:

```
describe('The functions in question-propmpt', function() {

    it('Verify function checkFilled', function(){

        expect(testing.checkFilled).to.be.a('function');
    });

    it('Verify function clear', function(){

        expect(testing.clear).to.be.a('function');
    });

});
```

Travis CI will automatically run the tests under /tests directory with the proper formatting. 





