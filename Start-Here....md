This is a collection of useful tips and key principles of automated testing, with an emphasis on Python as the chosen tool for implementation.

Kent Beck introduced the first automated test framework in 1999 with SmallTalk. Shortly thereafter, a colleague released JUnit, a Java test framework. Python's corresponding "PyUnit" - `unittest` - followed after 2001 when the Agile Manifesto, signed by 17 highly experienced software developers cemented Automated Testing in the future of Software Development.

The premise is simple: no self-respecting engineer would release a product - either hardware or software - to a customer without first having tested it. For all but the very simplest of products, the likelihood of hitting the requirements, bug-free, first time, is effectively zero. With the increasing complexity of modern products, manual testing is no longer a cost-effective method to achieve comprehensive verification of a product's features and scoping its limitations.

By automating tests - that is, developing a test framework complemented with one or more test suites - we get a world of improvements:

* Being automated, the test framework can run suites of tests either in the background, increasing engineer productivity (since productivity directly influences profits, no business should discount the idea of automating product testing).
* A machine can perform an immeasurably greater amount of work than an engineer in a given amount of time.
* Tests are simple and easy to run; engineers are therefore not deterred from running them frequently, thereby catching bugs sooner rather than later making their remedying far less costly and time-consuming.
* A well-written framework ca support a variety of test suites, which can target different layers of the product. For example, Unit tests, Module Tests, Integration tests etc. can all be accomplished with the same framework. 

Use the links below to navigate to more detail:

* [Automated Testing Principles](www.github.com/sc15000/python-testing-cookbook/...)
* [Python Automated Testing basics with the `unittest` module](www.github.com/sc15000/python-testing-cookbook/...)
* [Glossary of Terms](www.github.com/sc15000/python-testing-cookbook/...)