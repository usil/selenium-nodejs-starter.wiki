# Settings - Report

This tool has two ways of displaying the report of the executed tests:
 * [staticDeep](#staticDeep)
 * [dynamicDeep](#dynamicDeep)

> By default the `staticDeep` mode is used.

## staticDeep

In this default mode, if the **columnNames** has n items, the folder structure should have the same deep in `./tests`.

Example :

Tests structure :

    .tests
    ├── looney tunes
    │   ├── coyote
    |       ├── guns
    |           ├── bomb
    |               ├── shouldExplode.test.js
    |               ├── shouldBeAbleToDeactivate.test.js
    ├── cartoon network
    │   ├── dexter
    |       ├── laboratory
    |           ├── door
    |               ├── shouldOpen.test.js
    |               ├── shouldShowAWarning.test.js    
    └── ...

columnNames: `company, character, category, item`

Will generate this report :

| company | character | category | item| status |
|:--|:--|:--|:--|:--|
| looney tunes | coyote | guns | bomb | passed |
| cartoon network | dexter | laboratory | door | passed |


## dynamicDeep

In this mode, no matter if you have several folders different for each test, the report will group the folder path in the second column and will show the name of *.test.js file in the penultimate column

Example :

Tests structure :

```
.tests
├── looney tunes
│   ├── coyote
|       ├── guns
|           ├── bomb-x
|               ├── class-1
|                   ├── shouldExplode.test.js
|                   ├── shouldBeAbleToDeactivate.test.js
├── cartoon network
│   ├── dexter
|       ├── laboratory
|           ├── door
|               ├── shouldOpen.test.js
|               ├── shouldShowAWarning.test.js    
└── ...
```

columnNames: `company, foo, scenario`

Will generate this report :

| company | foo | scenario| status |
|:--|:--|:--|:--|
| looney tunes | coyote/guns/bomb-x/class-1 | shouldExplode | passed |
| looney tunes | coyote/guns/bomb-x/class-1 | shouldBeAbleToDeactivate | passed |
| cartoon network | dexter/laboratory/door | shouldOpen | passed |
| cartoon network | dexter/laboratory/door | shouldShowAWarning | passed |



## How to use reportMode

**default mode**

testOptions.json

```json
{
  "virtualUserMultiplier": 1,
  "customColumns": ["enterprise", "department", "feature", "scenario"]
}
```

**dynamicDeep mode**

testOptions.json

```json
{
  "reportMode": "dynamicDeep",
  "customColumns": ["enterprise", "department", "feature", "scenario"]
}
```

---

# Settings - Screenshot
When executing our tests, for various reasons evidence is required, either because the test fails or otherwise, for this we have the `driverScreenshot` utility, which allows us to take screenshots of the selenium driver during the execution of the test.

## How to take a screenshot
To take a screenshot of the browser; import the `driverScreenshot` utility.

```javascript
// Import the utility
const { driverScreenshot } = require("../../../src/helpers/testHelpers");
```

After importing it into the test, run the utility on the test cases:
```javascript
  it(`Link for the ${findString} appears in the first 4 positions`, async () => {
    const linkIndex = await seoHelpers.getSearchPosition(
      driver,
      findString,
      url
    );

    // Take screenshot
    driverScreenshot(driver, __filename);

    expect(linkIndex).toBeGreaterThan(-1);
    expect(linkIndex).toBeLessThan(4);
  });
```

In case it is used to take screenshots when some test fails, it can be used as follows:
```javascript
const seoHelpers = require("../../../../../src/helpers/seo.helpers");
const getBrowserDriver = require("../../../../../src/browsers/browserDriver");

const url = process.env.url;
const findString = process.env.searchText;

describe(`Link ${url} appears on the first 4 positions in the google search`, () => {
  /**
   * driver - Driver for selenium
   * testStatus - Test status
   * testRunning - Test running
   */
  let driver,
      testStatus = false,
      testRunning = null;

  /**
   * Test: ID TEST + Test case
   */
  let itTest = `44babf87 - Link for the ${findString} appears in the first 4 positions`;

  beforeAll(async () => {
    driver = await getBrowserDriver();
  });

  beforeEach(async () => {
    await driver.get("http://www.google.com");
    testStatus = false;
  });

  it(itTest, async () => {
    testRunning = itTest;

    const linkIndex = await seoHelpers.getSearchPosition(
      driver,
      findString,
      url
    );

    expect(linkIndex).toBeGreaterThan(-1);
    expect(linkIndex).toBeLessThan(4);

    testStatus = true;
  });

  afterEach(() => {
afterEach(async () => {

    console.log(expect

      .getState()

      .currentTestName);

  })
    if (!testStatus) {
      console.log(`Screenshot for the failed test: ${testRunning}`)
      driverScreenshot(driver, __filename, expect.getState().currentTestName)
    }
  })

  afterAll(async () => {
    await driver.quit();
  });
});

```

> For the `it`, you can define your test ID, in case it is defined this will be taken for the name of the screenshot: `44babf87 - shouldAppearFirstFour`, Otherwise, it will take the date on which the test is performed.