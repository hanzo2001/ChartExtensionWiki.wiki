## Required ##

The _mandatory_ items in the options for the initialization process are as follows

- **url**: set the *url* to the target script on the server to which the ajax call will be directed.
- **chartType**: set the *type* of chart you want to present.

**IMPORTANT!**, make sure you know what's coming in from the server, the extension expects a **JSON** object with the following signature:

```javascript
{
    cols : [],
    rows : [[], [], ...]
}
```

The number of elements in the columns must be the same as the number of elements in each row.

## Optional ##

A quick rundown of available options follows.

- **params:** a plain javascript object that will be passed as the data in a jQuery Ajax call.
- **chartOptions:** you may set any option available to a chart as described in the [google API](https://developers.google.com/chart/interactive/docs/). Avoid using the `explorer` option.
- **firstTimeLoad:** _(consider changing this name)_ pass in the name of a known handler that will be run every time the chart is redrawn. The context will be set to the ***Wrap*** object which will grant access to everything.
- **preprocesses** and **postprocesses:** pass in an array of objects that will reference a known preprocessor or postprocessor method with the following syntax:

```javascript
{
    makeProc  : 'preprocessor_factory_name',
    forColumn : number
    params    : [array_of_params]
}
```
- **rangeStack:** a boolean option which when set to true will switch the initialization process to the special ***Wrap***. There are more details and requirements on another page.
- **features:** and array of names of predefined features that you wish to add to a chart once it is drawn. For example, `responsiveness` can be added to a chart so long as it does not have a fixed width.