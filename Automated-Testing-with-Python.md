## Automated Testing with Python

We'll dive right in. In order to get the most commonly used Python testing framework running in its most basic form, we need to:

1. import the `unittest` module into our test script file, as this contains the test execution engine and the test case base class.
2. prefix each test method with `test`, thereby allowing unittest to automatically discover the test(s).
3. run the `unittest` executor (`main()`)

Additionally, for readibility, it is convention to name the test case class as for the DUT but appended with `Test`.

###Example

``` python
*import unittest*
...
DUTClass(object):
   ...
DUTClass*Test*(*unittest.TestCase*)

   def *test*_high_values(self):
      ...
   
   def *test*_low_values(self):
      ...

if __name__ == "__main__"
   *unittest.main()*
```