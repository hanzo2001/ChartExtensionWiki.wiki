This extension expects to be able to fetch data from a backend server. Communication is established through a GET request to a URL and can also be accompanied by parameters (`jQuery.getJSON(url, dataObject)`). The signature in the initial options object is quite simple:

```javascript
var wrap = $('#id').CreateChart({
    url : 'https://mybackendserver.com',
    params : {
        key : 'valuePairs',
        ...
    },
    ...
});
```
The data is fetched asynchronously and listened to by promises.

### Expected Data Format ###

The extension expects a **JSON** object with the following signature:

```javascript
{
    cols : [],
    rows : [[], [], ...]
}
```
#### Columns ####

Column definitions are expected to come in from the backend because it is closer to the data definitions. Each column element has to be parseable by `DataTable.prototype.addColumn(descriptionObject)` ([[docs|https://developers.google.com/chart/interactive/docs/reference#methods]]). 

Property|Optional|Comment
--------|--------|-------
type|No|One of `'string'`, `'number'`, `'boolean'`, `'date'`, `'datetime'`, and `'timeofday'`
role|Yes|A role for the column. Please consult the [[docs|https://developers.google.com/chart/interactive/docs/roles]] to understand roles and what each individual chart accepts
label|Yes|A label to be displayed for the column.
id|Yes|An ID for the column.
pattern|Yes|A number (or date) format string specifying how to display the column value.

### Rows ###

Rows are expected to come in as arrays of values. The array of rows has to be parseable by `DataTable.prototype.addRows(arrayOfRowObjects)` ([[docs|https://developers.google.com/chart/interactive/docs/reference#methods]]). The rowObjects can be simple arrays of values, and all arrays must have the same length.

### Error Handling ###

There is an error handler that will report on three kinds of exceptions. Once the exception is raised the initialization process is interrupted (a `promise` _fails_). A message will inform the user that something 

Cause|Description
-----|-----------
Http error code|any HTTP code that is considered an error (`500`, `404`, etc) will raise a `BackendHttpErrorException`. The message will display the error code, the error string and the target URL.
Json parser error|if the data coming in from the server is not well formed JSON, the parser will raise the exception. Any error thrown in PHP will also cause a **parser error** so this is message is cause for concern on behalf of the developer.
Timeout error|if a timeout is defined in jQuery (there is none by default), then an exception is raised when the request time runs out.