# Unittests 

For the expressJs server there were made a few unittests. These test are made using mocha, chai and supertest.

To run the unittest, go to the root folder of the server using a commandline, and type: ``npm test``

After this commando there will be 13 tests executed.

* Homepagina
* Vote page
* Vote on red
* Vote on blue
* Wrong vote
* Raspberry pi question en answers
* Check & Update red and blue
* Fail updating with bad input
* New question form
* Submit new question form
* Submit new question form with wrong password
* Post to /nieuwe_vraag wihtout data.
* Check results


You can find the unittest file here: [test/appTest.js](https://github.com/lilfish/Delta-Paaspop-RVB/tree/master/Server/test/appTest.js)

*For students: [This tutorial](https://www.youtube.com/watch?v=r8sPUw4uxAI) explains best how this test works and can be made.*