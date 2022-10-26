## Report mode

### How to use reportMode

Por defecto se usa un deporte modo estático, para poder hacer uso de un reporte dinámico se tiene que hacer las siguientes configuraciones:

En `testOptions.json`, modificar los siguientes valores:

| File | Property | Default value | New value |
| ---- | -------- | ------------- | ----- |
| testOptions.json | reportMode | staticDeep | dynamicDeep |
| testOptions.json | columnNames | `"columnNames": [ "enterprise", "department", "feature", "scenario" ]` | `"columnNames": [ "system", "functionality", "scenario"]` |
