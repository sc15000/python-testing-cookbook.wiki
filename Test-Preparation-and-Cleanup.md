`unittest` provides a means to configure the DUT and/or framework prior to running the test - the `setUp()` method - optionally followed by the complementary `tearDown()`. This allows us to put the system into a specific, known state prior to each test, as well as return it to its original state, allowing the next test to follow. If you find yourself leading and/or following several test methods with the same sequence of steps, this is a good indication that you'd benefit by abstracting it all away into a single `setUp()` and `teardown()` methods, as appropriate.

**_CAUTION: Don't be lulled into a false sense of security - any objects/data stores external to the test framework (i.e. outside of its control) are your responsibility to restore to their prior state following a test. This particularly applies to anything that has a history/memory, such as databases and file storage._**



