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

Column definitions are expected to come in from the backend because the it is closer to the data definitions. Each column element has to be parseable by `DataTable.prototype.addColumn(descriptionObject)` ([[docs|https://developers.google.com/chart/interactive/docs/reference#methods]]). 

Property|Optional|Comment
--------|--------|-------
type|No|One of `'string'`, `'number'`, `'boolean'`, `'date'`, `'datetime'`, and `'timeofday'`
role|Yes|A role for the column. Please consult the docs to understand roles and what each individual chart accepts
label|Yes|A label to be displayed for the column.
id|Yes|An ID for the column.
pattern|Yes|A number (or date) format string specifying how to display the column value.

### Rows ###

Rows are expected to come in as arrays of values. Each row has to be parseable by `DataTable.prototype.addRows(arrayOfRowObjects)` ([[docs|https://developers.google.com/chart/interactive/docs/reference#methods]]). The rowObjects can be simple arrays of values, and all arrays must have the same length.

### Caveats ###

There is still no error checking in case there is a communications error. I have to fix this somehow. Maybe through a `failure` handler that causes the `promise` to `fail`. 

