# Settings - Screenshot

When executing our tests, for various reasons evidence is required, either because the test fails or otherwise, for this we have the `takeScreenshot` utility, which allows us to take screenshots of the selenium driver during the execution of the test.

## Screenshot on failed tests

By default, screenshots are taked on errors without any extra code or configurations

Coming soon will add a feature to disable it.

## Screenshot on success tests
To take a screenshot of the browser; import the `driverScreenshot` utility.

```javascript
// Import the utility
const { takeScreenshot } = require("../../../src/helpers/testHelpers");
```

After importing it into the test, run the utility on the test cases:
```javascript
  it(`Link for the ${findString} appears in the first 4 positions`, async () => {
    // some selenun and test code
    // Take screenshot
    takeScreenshot(driver, expect.getState().testPath, expect.getState().currentTestName)

  });
```
