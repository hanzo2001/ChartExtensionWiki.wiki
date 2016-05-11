### Introduction ###

When the data has been fetched from the backend and before it has touched any of the **Google API** objects, the possibility exists to massage the data (i.e.: change string data to Date objects, type changes, unit conversions, extending rows, etc). More than one preprocessor can be set up and each will be called in the order they are required

### Using a preprocessor ###

To invoke a preprocessor simply setup an object in the main options `preprocesses` array. The following example shows how to apply a preprocessor to change formatted `string` data into `Date` objects on column 2:

```javascript
$('#id').CreateChart({
    ...
    preprocesses : [
        call : 'dateFrom_Y-M-D',
        params : [2]
    ]
    ...
});
```
The signature of the preprocessor is `function (columnIndex)`.

### Adding more preprocessors ###

The preprocessor must be available before the data comes back from the backend, otherwise the process will be ignored and the initialization procedure will continue. Adding a preprocessor is easy, simply extend the preprocessor object with a function, whose context will be the actual raw data, as follows:

```javascript
$.fn.CreateChart.preprocessors.<method_name> = function (<params>) {
    var data = this;
    ...
};
```

The `method_name` should be unique or you'll be overriding another preprocessor. There are no restrictions on the `params` but remember to document what each are for and that the order of parameters is important. For clarity, the preprocessor will be called in the following manner:

```javascript
$.fn.CreateChart.preprocessors.<method_name>.apply(rawData,params||[]);
```