# Tests

As it is difficult to test visual aspects of a website, the unit tests for this project are only used to verify the correctness of the back-end. Specifically, there are unit tests which check that the models are correct, tests which check the database interactions, and tests which check the api functions.
Because the application has a database and a running server instance, the unit tests require setUp and tearDown methods to handle configuration. One problematic aspect of testing the server is that there is a single global server instance, the flask app. This makes it difficult to spin up multiple instances of the server application with different configurations, which would make testing simpler and would be a valuable change in future iterations.  The key part of the flask app that needs to be configured for testing is the app’s setting the app’s database. The database is simply a separate database from the production database; the tables in the database are created before each test and deleted after each test. The remainder of this section consists of a description of the different types of tests.

## Model Attribute Tests
These tests do not consider the database aspects of the model instances, but treat them as regular objects.  This just means that to test a given model we simply create an instance of the model and verify that the field values are correct. Because we do not add the model instance to the database, any fields which correspond to queries on other model tables will not have a meaningful value. So we check that all regular data fields contain the correct data, and all query fields return the empty list.

## Model database tests
These tests involve instantiating a single object of each model type, adding it to the database, then verifying that it may be obtained by querying the database. In addition to testing the models, this type of test gives confidence that the database is working correctly.

## Query Attribute Tests
As mentioned above, in addition to containing fields which are instance variables like in regular objects, model instances have fields which correspond to database queries. These tests check the correctness of these query fields. As these tests involve queries, all of the pertaining model instances must be added to the database before any assertions are checked. Note that the regular data fields are left as default values in these model instantiations as they are irrelevant and would only serve to obfuscate the code.For example, in one such test we create two charges each with the same celebrity, but with two different crimes. After adding them to the database, we check that calling the ‘crimes’ query field on the celebrity returns both crimes. 

## Query Duplicate Tests
These tests are very similar to the previous type of test, except that they check that the query calls do not return duplicates. For example, we create two charges with the same celebrity and the same crime, then verify that calling the ‘crimes’ query on the celebrity only returns a single copy of the crime.

## Local API Tests
Ideally we would unit test the api calls on a running server instance through the public internet. Unfortunately, we found this difficult with the flask application’s configuration, so we used a FlaskClient to test locally. This object simply takes a call with a url suffix, for example  ‘/api/celebrity’, maps this to the appropriate routing function and returns the result of the function call. We then test the returned value against expected JSON results. 