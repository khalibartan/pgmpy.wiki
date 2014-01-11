### Running Tests
We are using `nosetests3` in pgmpy. For running the test you can go to the top directory of the project and run `nosetests3`. For a more detailed output you could run with `verbose` option: `nosetests3 -v`

### Writing Tests
Each test class should be inherited from `unittest.TestCase`. The test methods are inside these test classes and each test method's name should start with `test` otherwise nose won't recognize it as a test case.

In each class you can define `setUp` and `tearDown` methods. `setUp` is called before executing each test and `tearDown` is called after the execution is complete. So normally `setUp` contains all the code that common in all the tests. For example in our case of testing the models created by `BayesianModel` we have to initialize the `BayesianModel` every time for each test to run. So, we can put the initialization of the class in the `setUp` method. Similarly, in our case we need to delete the `BayesianModel` object after the test is run so we put the deletion code in `tearDown` method.

### Some commonly used methods
`assertEqual(a, b):` Checks a == b  
`assertNotEqual(a,b):` Check a!= b  
`assertTrue(a):` Checks bool(a) is True  
`assertFalse(a):` Checks bool(a) is False  
`assertListEqual(a, b):` Checks if list a == b. Since `assertListEqual` matches lists by their order, if we want to just match the elements without considering their order we use either sorted() or set() depending on whether there are multiple occurrences of some elements or not.  
`assertRaises(exception, callable, *args, **kwds):` Checks if `exception` is raised on calling `callable` with *args and **kwds.  

### Links
Unittest: http://docs.python.org/2/library/unittest.html  
Nose: https://nose.readthedocs.org/en/latest/