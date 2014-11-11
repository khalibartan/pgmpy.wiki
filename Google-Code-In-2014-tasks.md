### Django Backend for pgmpy_viz
pgmpy_viz is a Django app that enables the user to visualize algorithms run on models. pgmpy_viz in the backend uses pgmpy which is a library for Probabilistic Graphical Models. This project focuses on adding features to the backend of this app.

##### Expected Outcomes:
1. A django backend capable of managing session using Django's SessionMiddleware.
2. The frontend will send the models in a POST request. The backend should be capable of parsing this data and converting this to format that pgmpy can undestand.
3. Implement a few Django views to allow user to run various algorithms on the created model.

##### Skills Required:
Python, Django

##### Potential Mentor:
Ankur Ankan (ankurankan@gmail.com)

##### Difficulty:
Moderate

### Implement functionality to create models in the Front End
PGM(Probabilitic Graphical Models) has two kinds of models: Bayesian and Markov. A Bayesian model is a directed graph with some data associated to each of its nodes. A Markov model is an undirected graph with some data associated to each of its edges. 

So, we need the functionality to let the user create these graphs in the front end. Currently we are using cytoscape.js for constructing graphs it the front end.

##### Expected Outcome:
The user should be able to construct and edit both directed and undirected graph in the browser.

##### Skills Required:
JavaScript, HTML, CSS

##### Potential Mentor:
Soumya Kundu (samkent.1729@gmail.com)

##### Difficulty:
Moderate

### Implement functionality to create CPD and Factor tables
PGM (Probabilistic Graphical Models) mainly has two kinds of models: Bayesian and Markov. A Bayesian Model is a directed graph with a table  (known as Conditional Probability Distribution (CPD) table) of data associated with each of its nodes. The size of this CPD table depends on the number of parents of the node and the number of states (given by the user) of each of these nodes. In case of Markov model, the model is an undirected graph with a table (known as Factor) associated with each of its edge. The size of the Factor table depends on the variables on which it is defined and number of states (given by the user) of these variables.

##### Expected Outcome:
Functionality to create CPD and Factor tables for different nodes and edges in the Front End.

##### Skills Required:
javascript, HTML, CSS

##### Potential Mentor:
Shashank Garg (garg.shashank.5@gmail.com)

##### Difficulty:
Moderate

### Adding more tests to pgmpy
Some of the parts of code in pgmpy doesn't have any tests right now. This task would be for improving the test coverage.

##### Expected Outcome:
Improve the test coverage

##### Skills Required:
Python, unit tests

##### Potential Mentor:
Ankur Ankan (ankurankan@gmail.com)

##### Difficulty:
Easy