## Contents
* [Basic Use of unittest](#basic_unittest)
* [Test Preparation and Cleanup](#test_prep_and_cleanup)
* [Increasing Test Output Verbosity](#verbosity)
* [Specifying Which Tests to Run](#specifying_tests)
* [Combining Tests from Multiple Test Case Classes into a Single Suite](#multiple_test_cases)
* [Alternative test suite definition: Defining test suites elsewhere, within module-level functions](#alternative_suite_def)

---
## Basic Use of unittest<a name="basic_unittest"></a>

We'll dive right in. In order to get the most commonly used Python testing framework running in its most basic form, we need to:

1. import the `unittest` module into our test script file, as this contains the test execution engine and the test case base class.
2. prefix each test method with `test`, thereby allowing unittest to automatically discover the test(s).
3. run the `unittest` executor (`main()`)

Additionally, for readability, it is convention to:

4. name the test case class as for the DUT but appended with `Test`.

###Summary Example

``` python
import unittest # 1
...
DUTClass(object):
   ...
DUTClassTest(unittest.TestCase) # 4

   def test_high_values(self): # 2
      ...
   def test_low_values(self): # 2
      ...

if __name__ == "__main__"
   unittest.main() # 3
```

### Full Example
See [Basic unittest example](../blob/master/unittest_basic.py)

#### Key Notes
* Provided are `assertEquals`, `assertTrue`, `assertFalse`, `assertRaises`. 
* Some are more useful than others. `assertEquals`, for example, will at least report the compared values on failure, whereas `assertTrue` will literally tell you that `True != False`, which is pretty pointless.
* When comparing anything but Python's basic built-ins (lists, integers, strings, dictionaries), you'll need to define the object's `__cmp__()` method.

## Test Preparation and Cleanup<a name="test_prep_and_cleanup"></a>
`unittest` provides a means to configure the DUT and/or framework prior to running the test - the `setUp()` method - optionally followed by the complementary `tearDown()`. This allows us to put the system into a specific, known state prior to each test, as well as return it to its original state, allowing the next test to follow. If you find yourself leading and/or following several test methods with the same sequence of steps, this is a good indication that you'd benefit by abstracting it all away into a single `setUp()` and `teardown()` methods, as appropriate.

**_CAUTION: Don't be lulled into a false sense of security - any objects/data stores external to the test framework (i.e. outside of its control) are your responsibility to restore to their prior state following a test. This particularly applies to anything that has a history/memory, such as databases and file storage._**

### Summary Example

``` python

class DUTTest(unittest.TestCase):
   def __init__(self):
      ...
   def setUp(self):
      """
      Every test method in this class - i.e. each test - will follow a call to this method 
      """
      print "Preparing DUT for test"
      ...
   def tearDown(self):
      """
      Every test will be followed by a call to this method
      """
      ...
   def test_first_test_item(self):
      """
      Will be run after setUp(), and followed by tearDown()
      """
      ...
   def test_second_test_item(self):
      """
      Will be run after setUp(), and followed by tearDown()
      """
      ...
   ...
```

### Full Example
See [unittest example with `setUp()` and `tearDown()`](../blob/master/unittest_setup_teardown.py)

#### Key Notes
* There is no setUp() or tearDown() method for any of the higher levels of the framework, such as test class, module etc., so every class and module must have its own setUp() and tearDown() methods defined. `unittest2` provides this which, as a unittest backport of Python 2.7 and beyond new features, has an almost identical usage.
* `tearDown()` lends well to integration testing, where external processes such as databases may have been opened or modified during the test and need rolling back and/or closing subsequently.

---

## Varying Test Output Verbosity <a name="verbosity"></a>

Increasing the amount of feedback provided by unittest as the tests are executed is achieved through the use of `unittest`'s `TextTestRunner` object:

### Summary Example

```python
...
if __name__ == "__main__":
   # First, create a suite of tests to pass to TextTestRunner
   suite = unittest.TestLoader().loadTestsFromTestCase(RomanNumeralConverterTest)
   unittest.TextTestRunner(verbosity=2).run(suite)
```

By specifying `TextTestRunner`'s `verbosity` parameter, unittest will print the docstring of each test as its method is executed.

### Full Example
See [unittest example with increased output verbosity](../blob/master/unittest_verbose.py)

#### Key Notes
The 3 available verbosity options are:
* 0 - quiet - prints no test progress
* 1 - default - prints a `.` for each successful test and an `E` or `F` for each that is either written in error or fails, respectively.
* 2 - verbose - `.`/`E`/`F` are replaced with the name of the test method being executed as well as the method's docstring

Verbosity can alternatively be specified from the command line via `--quiet` and `--verbose` options.

## Specifying Which Tests to Run <a name="specifying_tests"></a>
`unittest`'s `TestSuite()` class offers a means to select specific tests to run at the exclusion of all others. This is a particularly useful feature when focusing on a particular bug, which might only manifest in a subset of a Test Case Class's test methods.

1. At the command-line, we specify the tests to be run, which forms the command-line argument list.
2. The argument list is then iterated through within the code, where we add each successive named test to the test suite. 3. We then run the test suite as before.

### Summary Example
```python
   import sys
   if len(sys.argv) > 1:
      suite = unittest.TestSuite()
      for test in sys.argv[1:]
         suite.addTest(RomanNumeralConverter(test)) # We add a test, via its string name, from any Test Case class within scope
   else
      suite = unittest.TestLoader().loadTestsFromTestCase(RomanNumeralConverter)

   unittest.TextTestRunner().run(suite)

```

### Full Example
See [unittest example with specified tests](../blob/master/unittest_specific_tests.py)

#### Key Notes
* Notice that the key is in the fact that we can use `TestCaseClass(test_name)` to select a test method
* Be sure to correctly spell the test method name when entering on the command-line; notice that our basic code does not first verify that the test method actually exists as an attribute of the Test Case class, so rather than simply skip the unknown test, the script raises an unhandled exception and aborts.

## Combining Tests from Multiple Test Case Classes into a Single Suite <a name="multiple_test_cases"></a>
An obvious limitation of previous examples is that we could only select tests from a single test case class to run in a single test run/suite. Here, we present a simple way to combine tests from any number of Test Cases.

We do this simply by creating a suite for each Test Case class of interest and passing those suites as a list to the `TestSuite()` object:

### Summary Example
```python
   suite1 = unittest.TestLoader().loadTestsFromTestCase(RomanNumeralConverterBasicTest)
   suite2 = unittest.TestLoader().loadTestsFromTestCase(RomanNumeralConverterEdgeCasesTest)

   suite = unittest.TestSuite([suite1, suite2])

   unittest.TextTestRunner().run(suite)
```


### Full Example
See [unittest example with multiple, combined test suites](../blob/master/unittest_multiple_test_cases.py)

#### Key Notes
* In practice, it is preferred for maintainability to define each test case class in a separate file, using another "test runner" script to import them and add their test methods to the suites.

## Alternative Test Suite Definition <a name="alternative_suite_def"></a>
It is possible to define the test suites elsewhere in the module, outside of both `__main__` and the `TestCase` class. For example, we can define module-level functions that each compile a different set of `TestCase` tests into a suite and returns it to the caller. All that then remains is to call that function within `__main__` to get the suite, and pass it to the `TextTestRunner().run()` executor.

### Summary Example

```python
def all():
    """All Test Cases in this module

        Compiling a suite list
    """
    suite1 = unittest.TestLoader().loadTestsFromTestCase(RomanNumeralConverterBasicTest)
    suite2 = unittest.TestLoader().loadTestsFromTestCase(RomanNumeralConverterEdgeCasesTest)
    return unittest.TestSuite([suite1, suite2])  

def basic_excluding_one():
    """All Test Cases in the Basic set, except the 'ones' test
       
        Using 'map' to pass each chosen test method by string to its Test Case class 
        constructor, which returns a TestCase object
    """
    return unittest.TestSuite(
            map(RomanNumeralConverterBasicTest, ["test_parsing_millenium", "test_parsing_century"]))

def empty_and_one():
    """Selecting just the invalid, empty-string test and the valid, ones test
     
        Individual test case addition
    """
    suite = unittest.TestSuite()
    suite.addTest(RomanNumeralConverterEdgeCasesTest("test_empty_roman_numeral"))
    suite.addTest(RomanNumeralConverterBasicTest("test_parsing_one"))
    return suite
...
if __name__ == "__main__":
     # Iterate through the list of TestSuite() generator functions
    for suite_func in [all, basic_excluding_one, empty_and_one]:
        print "Running suite '%s'" % suite_func.__name__
        suite = suite_func() # Calling the function returns a TestSuite() object
        unittest.TextTestRunner(verbosity=2).run(suite) # run the TestSuite() object, as per normal
```

### Full Example
See [Alternative Test Suite Definition](../blob/master/unittest_suites_definition_alt.py) 

#### Key Notes
The example in this and those of the previous sections show the variety of methods available for compiling test suites:
* Adding test methods explicitly, one-by-one
* Combining test suites into a single suite via a list - i.e. _TestSuite() objects can be passed to the TestSuite() constructor just as TestCase() test methods can_.
* Compiling test suites on the fly, vs creating a callable elsewhere in the module that will return a pre-prepared TestSuite()
* The convenience of being able to load all test methods from a `TestCase()` (`TestLoader().loadTestFromTestCase()`)

### Selecting a Test Suite from the command-Line
As varied as these methods are, they still all have the weakness that, embedded within the module somewhere is defined the selection of which suites to actually run. Better still would be to e.g. use Python's `argparse` module to detect a request for a list of all suites to be presented to the test engineer on the command-line, with a brief description of each. From this list, the tester can select the desired test suite as apropriate and by doing so avoids the need to open any script, rooting around trying to glean where the suites are defined, what they mean and how to omit or select them.
This is the problem we shall remedy here.

By using Python's powerful technique of introspection (self-discovery), we can design the user interface (i.e. from the command-line) in such a way that as new suites are created over time,as and when the DUT matures needing more tests, we need only write the test suite discovery method once. Subsequent suites are defined as before; create a module-level function that returns a TestSuite() object, and provide the function with a docstring, to be printed at the command-line.

By using this approach, we've made the API clear and simple, meaning that, although it is indeed often the case that she who writes the test runs the test, it doesn't *have* to be that way. The interface is simple enough that, should the test engineer be absent one day, the design authorities for the DUT(s) being tested can easily run the tests in their absnece. This encapsulation of intellectual material and abstraction behind simple interfaces is a principle of good programming practice.