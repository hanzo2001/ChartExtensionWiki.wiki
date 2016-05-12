## Required ##

The _mandatory_ items in the options for the initialization process are as follows

- **url**: set the *url* string to the target script on the server to which the ajax call will be directed.
- **chartType**: set the *type* of chart you want to present.

With this minimal configuration you can paint a chart as long as the data coming in is correctly formatted and the **chartType** is capable of handling the data.

```javascript
$('#id').CreateChart({
    url : 'http://yourhost.yourdomain...',
    chartType : 'any chart type'
});
```

The supported types are: **PieChart**, **DonutChart**, **BarChart**, **ColumnChart**, **LineChart**, **AreaChart**, **ComboChart**. Other types may work but many features will have undefined behavior. In addition, the underlying data structure of the other charts is not as simple as the ones documented here.

## Optional ##

A quick rundown of available options follows.

Option Name | Description
------------|------------
`params`|a plain javascript object that will be passed as the data in a jQuery Ajax call.
`chartOptions`|you may set any option available to a chart as described in the [google API](https://developers.google.com/chart/interactive/docs/). Avoid using the `explorer` option.
`firstTimeLoad`|(consider changing this name)_ pass in the name of a known handler that will be run every time the chart is redrawn. The context will be set to the ***Wrap*** object which will grant access to everything.
`preprocesses` and `postprocesses`|pass in an array of objects that will reference a known preprocessor or postprocessor method
`rangeStack`|a boolean option which when set to true will switch the initialization process to the special ***Wrap***. There are more details and requirements on another page.
`features`|an array of names of predefined features that you wish to add to a chart once it is drawn. For example, `responsiveness` can be added to a chart so long as it does not have a fixed width.