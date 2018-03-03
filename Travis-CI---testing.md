### New dependencies used:

* mocha
* chai
* chai-http

### Syntax

```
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

