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
var chai = require('chai');
var chaiHttp = require('chai-http');
var server = require('../app');
var should = chai.should();

chai.use(chaiHttp);
describe('Questions', function() {
    it('should list ALL questions on /questions GET', function(done) {
        chai.request(server)
            .get('/questions')
            .end(function(err, res){
                res.should.have.status(200);
                done();
            });
    });
```

The above sends a properly-formatted request to the server (.get followed by the route to be used). On success (if the received status code matches), the test shows as successful, on failure is reports the code expected (hardcoded), and the code received. 

```
it('should add a SINGLE question on /questions POST', function(done) {
  chai.request(server)
    .post('/questions')
    .send({'title': 'Java', 'text': 'Script'}) // and any other required 
    .end(function(err, res){
      res.should.have.status(200);
      res.should.be.json;
      res.body.should.be.a('object');
      res.body.should.have.property('SUCCESS');
      res.body.SUCCESS.should.be.a('object');
      res.body.SUCCESS.should.have.property('title');
      res.body.SUCCESS.should.have.property('text'); // as well as any others
      res.body.SUCCESS.should.have.property('_id'); // this will also check if an id is assigned properly
      res.body.SUCCESS.title.should.equal('Java');
      res.body.SUCCESS.text.should.equal('Script');
      done();
    });
});
```

The above syntax is used for post requests, sending a json object in a post request and checking the answer. 

Travis CI will automatically run the tests under /tests directory with the proper formatting. 





