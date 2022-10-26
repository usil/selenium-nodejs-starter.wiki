## Report mode

This tool has two ways of displaying the report of the executed tests:
 * [staticDeep](#staticDeep)
 * [dynamicDeep](#dynamicDeep)

> By default the `staticDeep` mode is used.

### staticDeep
---
The report with a static depth indicates that the column names indicated in `columnNames`, has to be the same amount in the folder structure in `./tests`.

Example :

Test definition :

    .tests
    ├── ...
    ├── enterprise                    # In the example USIL
    │   ├── department                # In the example marketing
    |       ├── feature               # In the example google-seo
    |           ├── scenario1         # In the example shouldAppearFirstFour
    |               ├── scenario1.js  # In the example shouldAppearFirstFour.test.js
    └── ...

Generated report :

| enterprise | department | feature | scenario | Status |
| ------------- | ---------------- | --------- | ----------- | --------- |
| usil | marketing | google-seo | shouldApperFirstFour | passed |


### dynamicDeep
---
In the report with a dynamic depth set only 3 columns by default, adjusting the folder structure defined in `./test`.

Example :

Test definition :

    .tests
    ├── ...
    ├── enterprise                    # In the example USIL
    │   ├── department                # In the example marketing
    |       ├── feature               # In the example google-seo
    |           ├── scenario1         # In the example shouldAppearFirstFour
    |               ├── scenario1.js  # In the example shouldAppearFirstFour.test.js
    └── ...

Generated report :

| system | functionality | scenario | Status |
| --------- | ---------------- | ----------- | --------- |
| usil | marketing/google-seo | shouldApperFirstFour | passed |


### How to use reportMode
---

By default a static sport mode is used, in order to make use of a dynamic report the following settings must be made:

In `testOptions.json`, modify the following values:

| File | Property | Default value | New value |
| ---- | -------- | ------------- | ----- |
| testOptions.json | reportMode | staticDeep | dynamicDeep |
| testOptions.json | columnNames | `"columnNames": [ "enterprise", "department", "feature", "scenario" ]` | `"columnNames": [ "system", "functionality", "scenario"]` |
