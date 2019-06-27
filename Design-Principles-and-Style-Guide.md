This page outline some basic design principles and style guide adopted for [Cleverhans v4](https://github.com/tensorflow/cleverhans/milestone/4) and following versions.

# Design principles

**Cleverhans v4** is library for adversarial examples research designed with following principles in mind:

* Light-weight
* Multi-framework
* Adversarial attacks are core of the library.

# Style guide

## General language rules

1. Cleverhans v4 supports only Python 3.

2. Cleverhans v4 generally follows [PEP8](https://www.python.org/dev/peps/pep-0008/) style with following exceptions:
  * Use 2 spaces per indentation level (instead of 4).
  * Maximum line length is 120 characters (instead of 79).

3. Python linter with [custom set of rules](https://github.com/tensorflow/cleverhans/blob/master/.pylintrc) is used for automatic validation of the code.
   Note that linter can only catch basic violations of style guide, contributors and reviewers should use their own judgement in addition to linter.

## Error handling

1. Use exceptions instead of assertions to validate function arguments.
   
   ```
   # YES:
   def some_function(arg1, arg2, arg3):
     if arg1 < 0.0:
       raise ValueError('Invalid argument arg1')
     ...

   # NO:
   def some_function(arg1, arg2, arg3):
     assert arg1 >= 0.0
     ...
   ```

2. Use assertions only to verify 'impossible' conditions
   ```
   def square(x):
     y = x*x
     assert y >= 0
     return y
  ```