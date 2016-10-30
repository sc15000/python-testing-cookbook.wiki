`unittest` provides a means to configure the DUT and/or framework prior to running the test - the `setUp()` method - optionally followed by the complementary `tearDown()`. This allows us to put the system into a specific, known state prior to each test, as well as return it to its original state, allowing the next test to follow. If you find yourself leading and/or following several test methods with the same sequence of steps, this is a good indication that you'd benefit by abstracting it all away into a single `setUp()` and `teardown()` methods, as appropriate.



