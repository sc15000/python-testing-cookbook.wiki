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