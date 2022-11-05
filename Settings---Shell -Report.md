# Settings - Shell Report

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