## Preparation

#### New dependencies

* mocha
* chai
* chai-http

#### File modifications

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





