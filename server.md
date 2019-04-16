# Server documentation

The server is based on Express and uses PUG files as templates to render HTML views and LowDB as JSON database.

## Express
To start the server, open the folder containing the server.js and execute the command ``npm start``. This will start the server on port 3000. The port can be changed in the server.js file at line 4.

## LowDB
In the server folder there is also a folder called db. In here you can find all the JSON files used as database. These databases are called:
* ``db`` for the current team count (red and blue)
* ``db_vragen`` for the current question
* ``db_results`` for the previous questions and results

When the server starts up and there are no database JSON files, it will make these with a few default values. The code for this looks like this:
```javascript
db.defaults({
    teamrood: 0,
    teamblauw: 0
}).write();

db_vragen.defaults({
    vraag: "Pepsi of Cola?",
    rood_antwoord: "Pepsi",
    blauw_antwoord: "Cola"
}).write();

db_results.defaults({
    old_data: []
}).write();
```

For more documentation on how LowDB works you can look [here](https://github.com/typicode/lowdb)

## Pug
In the server folder there is also a folder called ``Views``. In here you can find the PUG files. Using express we render HTML using these pug files when you go to certain links. 

An example:
When going to ``localhost:3000/`` it will render the ``index.pug`` file in the views folder. 

There is also a folder called ``Public``. In here all the public files, such as the CSS and images used in the rendered html, can be found.

In this folder there are also a few Javascript files that the HTML uses to update the index file or to generate charts in the ``results.pug``

More information about pug can be found [here](https://pugjs.org/api/getting-started.html)

#### Chart.JS
For the results page we use chart.js to render pi charts to show the results of a vote.
More information about chart.js can be found on the [official chart.js documentation page](https://www.chartjs.org/)