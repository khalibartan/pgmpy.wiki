###Introduction###
Probabilistic Graphical Models (PGM) use graphs to denote the conditional dependence structure between random variables. They are most commonly used in probability theory, statistics (particularly Bayesian statistics) and machine learning.  

pgmpy is a Python library to implement Probabilistic Graphical Models and related algorithms. The main focus is on providing a consistent API and flexible approach to its implementation. This is the first time 
pgmpy is applying for GSoC under the Python Software Foundation's umbrella.  

###Want to get involved?###
If you're interested in participating in GSoC 2014 as a student, mentor, or interested community member, you should join the pgmpy's [mailing list] (https://groups.google.com/forum/#!forum/pgmpy) and post any questions, comments, etc. to pgmpy@googlegroups.com

You can also contact the mentors with your ideas.  
Anavil Tripathi: anaviltripathi@gmail.com  
Shikhar Nigam: snigam3112@gmail.com  
Soumya Kundu: samkent.1729@gmail.com  

Additionally, you can find us on IRC at #pgmpy on irc.freenode.org.  If no one is available to answer your question, please be patient and post it to the mailing list as well.  

###Getting Started###
Reference book for PGM: [Probabilistic Graphical Models - Principles and Techniques](http://www.amazon.in/Probabilistic-Graphical-Models-Principles-Computation/dp/0262013193)

#####pgmpy#####

1. Install dependencies: `$ sudo pip3 install networkx numpy scipy cython`
2. Clone the repo: `$ git clone https://github.com/pgmpy/pgmpy`  
3. Install pgmpy: 
```
$ cd pgmpy/
$ sudo python3 setup.py install
```
#####pgmpy_viz#####
1. Install dependencies: `$ sudo pip3 install django`  
2. Clone the repo: `$ git clone https://github.com/pgmpy/pgmpy_viz`   
3. Run local server: 
```
$ cd pgmpy_viz/
$ python3 manage.py runserver
```
Go to `localhost:8000` in your browser to access the pgmpy_viz page.

###Example:###

```python3
from pgmpy import BayesianModel as bm
student = bm.BayesianModel()
# instantiates a new Bayesian Model called 'student'

student.add_nodes_from(['diff', 'intel', 'grade'])
# adds nodes labelled 'diff', 'intel', 'grade' to student

student.add_edges_from(['diff', 'grade'], ['intel', 'grade'])
# adds directed edges from 'diff' to 'grade' and 'intel' to 'grade'


student.set_states({'diff': ['hard', 'easy']})
student.set_rule_for_states('diff', ['easy', 'hard'])
student.set_cpd('diff', [[0.2],[0.8]])
#easy=0.2
#hard=0.8

student.set_states({'intel': ['avg', 'dumb', 'smart']})
student.set_rule_for_states('intel', ['dumb', 'avg', 'smart'])
student.set_cpd('intel', [[0.5], [0.3], [0.2]]) 
#dumb=0.5
#avg=0.3
#smart=0.2

student.set_states({'grades': ['A','C','B']})
student.set_rule_for_parents('grades', ['diff', 'intel'])
student.set_rule_for_states('grades', ['A', 'B', 'C'])
student.set_cpd('grade',
                [[0.1,0.1,0.1,0.1,0.1,0.1],
                [0.1,0.1,0.1,0.1,0.1,0.1], 
                [0.8,0.8,0.8,0.8,0.8,0.8]]
                )

#diff:       easy                 hard
#intel: dumb   avg   smart    dumb  avg   smart
#gradeA: 0.1    0.1    0.1     0.1  0.1    0.1  
#gradeB: 0.1    0.1    0.1     0.1  0.1    0.1
#gradeC: 0.8    0.8    0.8     0.8  0.8    0.8

student.set_observation({'intel': 'smart', 'diff': 'easy'})
# observed parameters are that intel of student is smart and
# difficulty is easy

student.reset_observation('intel')
# reset observations for intel

active_trail = student.is_active_trail('grade', 'intel')
# returns True if active trail exists between grade and intel

```

###Ideas###

####1. Tutorials and examples for pgmpy and pgmpy_viz####
Currently there are no tutorials for the pgmpy library, making it very difficult for beginners to get acquainted with it. You are expected to write tutorials explaining how to use the library and record screencasts for pgmpy_viz.  

__Difficulty level:__ Easy  
__Skills required:__ Basic understanding of PGM  

####2. Parsing from and writing to standard PGM file formats####
There are various standard file formats for representing the PGM data. [Here](https://github.com/pgmpy/pgmpy/issues/65 )  is a list of some of these formats. pgmpy needs functionality to read networks from and write networks to these standard file formats. 
Currently only ProbModelXML is supported. pgmpy uses [lxml] (http://lxml.de) for XML formats and we plan to use [pyparsing] (http://pyparsing.wikispaces.com/) for non XML formats.  

__Difficulty level:__ Medium  
__Skills required:__ Intermediate python  

####3. Adding features to pgmpy_viz####
pgmpy_viz is a browser-based application that runs pgmpy in the back-end. It allows the user to create and visualize graphical models. pgmpy_viz is currently using Django. Django, however, has a lot of features that will not be needed in our project. Therefore, the project needs to be ported to Flask. 
Currently, we have functionality for creating models and we need to add features for analysing the models.  

__Difficulty level:__ Medium  
__Skills required:__ HTML5, CSS, JavaScript, Flask  

####4. Implementing Markov Networks####
There are two common branches of graphical representation of distributions. They are Bayesian networks(DAGs) and Markov networks(Undirected graphs which may be cyclic). Since, Markov networks may be cyclic, they can be used to represent cyclic dependencies. Bayesian networks cannot be used to do so. 
Currently, pgmpy supports Bayesian Networks. Further support for implementing Markov Networks is required.  

__Difficulty level:__ Hard  
__Skills required:__ Good understanding of Markov Networks, Intermediate python, Cython

####5. Implementing Algorithms:####
PGM involves many theorems and algorithms such as Belief-Propogation, Variable Elimination etc. The library will eventually implement every PGM algorithm. The current proposed set of algorithms to be implemented are [algorithms](https://github.com/pgmpy/pgmpy/wiki/Basic-algorithms-to-be-implemented). 

__Difficulty level:__ Hard  
__Skills required:__ Good understanding of PGM. Intermediate python, Cython


####6. Blue Sky Project####
If you have any interesting ideas please discuss it over mailing list. 


###Interested students###
If you are interested in participating in GSoC with pgmpy, please introduce yourself on the mailing list and add your name to this list below. 

__Name__ | __Project__
---------|-------------
MyName   |ProjectName