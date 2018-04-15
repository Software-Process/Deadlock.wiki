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
To start testing, use command ''npm test''
```
it('New company saved to test database without being approved', function(done) {
      var testCompanyExample = testCompanyAccount({
        username: 'Company username',
        email: 'company123@gmail.com',
        admin: "",
        company: "no",
        picture: 1,
        bannerColor: '#116CF6'
      });

      testCompanyExample.save(done);
    });
```

The above is a unit test is testing the ability to create and save a company into the database. 

```
it('Should retrieve a company from test database', function(done) {
            testCompanyAccount.findById(companyID)
            .exec()
            .then(function(doc){
                //Asserting that the question has been successfully saved to the database
                expect(doc.picture).to.equal(1);
                done();
            })
            .catch(function(err){
                console.log(err);
                res.status(500).json({
                    error:err
                });
            });
        });
```

The above syntax is used for get requests, retrieving the question from the database.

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
 it('Able to approve the company', function(done) {
            testCompanyAccount.update({_id : companyID}, {$set : {'company' : 'yes'}})
            .exec()
            .then(function(doc) {
                //Assert that the company has successfully updated
                testCompanyAccount.findById(companyID)
                .exec()
                .then(function(doc1) {
                    expect(doc1.company).to.equal("yes");
                    done();
                })
                .catch(function(err) {
                    console.log(err);
                    res.status(500).json({
                        error:err
                    });
                });
            })
            .catch(function(err) {
                console.log(err)
                res.status(500).json({error:err})
            })
        });
```
The above is testing whether we are able to update the values in a schema. For example, this one approves the company.

Travis CI will automatically run the tests under /tests directory with the proper formatting. 

To test functions, we first have to export them. For example, below is the code used to export a function called getPropertyWithTag.

```
module.exports = {router,getPropertyWithTag};
```
It is then imported into the Spec file where the function will be tested.

```
const mongoose = require('mongoose');
const Schema = mongoose.Schema;
var expect = require('chai').expect;
var testing = require('../routes/question');
```

Below is the code to assert the function with different inputs. This is to ensure the proper behavior of the function when it is called.
```
describe('The functions in question', function() {	
    it('Verify function getPropertyWithTag with tag C++', function(){	
        expect(testing.getPropertyWithTag('C++')).to.equal('tagCPlusPlus');	
    });
    
    it('Verify function getPropertyWithTag with tag C#', function(){	
        expect(testing.getPropertyWithTag('C#')).to.equal('tagCSharp');	
    });

    it('Verify function getPropertyWithTag with tag Visual Basic', function(){	
        expect(testing.getPropertyWithTag('Visual Basic')).to.equal('tagVisualBasic');	
    });

    it('Verify function getPropertyWithTag with tag Java', function(){	
       expect(testing.getPropertyWithTag('Java')).to.equal('tagJava');	
    });	
});
```

