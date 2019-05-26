# Unittests 

Voor de ExpressJS server zijn er ook special unittests gemaakt. Deze zijn gemaakt met Mocha, Chai en Supertest.

Om de unittest te runnen, ga naar de hoofdfolder van de server in een commandline en type ``npm test``

Hierna worden er 13 verschillende tests uitgevoerd:

* Homepagina
* Stem pagina
* Stemmen op rood
* Stemmen op blauw
* Fout gestemd
* Raspberry pi kwestie en vraag
* Check & Update red and blue
* Faal bij een slechte input 
* Nieuwe kwestie formulier
* Submit nieuwe kwestie formulier
* Submit nieuwe kwestie formulier met fout wachtwoord
* Post naar /nieuwe_vraag zonder data.
* Resultaten bekijken


De unittest kun je hier vinden: [test/appTest.js](https://git.fhict.nl/I393504/paaspop-rvb/blob/master/Server/test/appTest.js)

*Voor studenten: [Deze tutorial](https://www.youtube.com/watch?v=r8sPUw4uxAI) legt het beste uit hoe deze unittests werken.*