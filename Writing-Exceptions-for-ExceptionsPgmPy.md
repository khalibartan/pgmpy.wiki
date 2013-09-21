Some Simple Rules
=================
1. Custom Exceptions are always made by inheriting from Exception.
2. If the custom exception is of an error-type, suffix name with 'Error'.


Custom Exceptions
=================

Code similar to that seen above can be used to create custom exceptions and pass information along with them. This can be extremely useful when trying to debug complicated projects. Here is how that code would look; first creating the custom exception class:

```python
class CustomException(Exception):
    def __init__(self, value):
        self.parameter = value
    def __str__(self):
        return repr(self.parameter)
```

And then using that exception:

```python
try:
    raise CustomException("My Useful Error Message")
except CustomException, (instance):
    print "Caught: " + instance.parameter
```


( http://en.wikibooks.org/wiki/Python_Programming/Exceptions#Custom_Exceptions ) 


Diagram Showing All Exceptions
==============================
![Exception Diagram](http://3.bp.blogspot.com/-pCvF9Sfkeys/UZJRPKemWdI/AAAAAAAAMFE/xCSvGs3IqZA/s1600/built-in_exceptions.png)
http://3.bp.blogspot.com/-pCvF9Sfkeys/UZJRPKemWdI/AAAAAAAAMFE/xCSvGs3IqZA/s1600/built-in_exceptions.png 

Python Official Docs
====================
http://docs.python.org/3/library/exceptions.html 