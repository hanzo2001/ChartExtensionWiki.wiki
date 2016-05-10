### Introduction ###

The ***Wrap*** is an instance that holds all the parameters and objects that allows for the highest level of customization. The entire initialization process is wrapped inside a Wrap object that will be made available to event handlers and gives access to every feature the google API has to offer, with some caveats.

There are actually two types of Wrap, one being the very simple chart creator with one subset of features, the other is actually a wrapper for a whole dashboard with another subset of features. Due to the fairly extreme differences between using a _dashboard_ and just drawing a _chart_, many compromises have to be taken into consideration.

### Prototype methods ###
No matter what type of ***Wrap*** you are working with, they all have the same prototype interface

Method signature|Function
----------------|--------
changeType(type)|A quick method to swap the chart's type and redraw it. **Remember**, there are [[different charts for different data|https://github.com/hanzo2001/ChartExtensionWiki/wiki/Different-Charts-for-Different-Data]], so don't mix what charts which expect data distributed in rows from those that expect it in columns.
`getSelectedRow()`|if you are listening on a `select` event then you should call this method to find out what row was selected or null if none was selected
`getSelectedCol()`|just like `getSelectedRow` but returns the selected column or null if none was selected
`toggleResponsiveness(force)`|when called without a parameter it will only toggle the availability of the responsiveness feature. If the `force` parameter is passed then you can either force shutdown the feature or activate it if it was not already
`refreshData(params)`|get data from the server, rebuild and repaint the whole chart with the new data leaving current options unchanged. With a timeout function it's possible to make the chart respond in _almost_ real time to changes to underlying data.
`on(event, handler)`|shorthand method to attach permanent event listeners to a chart (or until the chart is cleared)
`once(event, handler)`|shorthand method to attach a single one-time event listener that will detach itself once fired (or until the chart is cleared). Very handy for attaching listeners to the `ready` event
`removeRow(index)`|removes a row from the **DataView** positioned at `index` and redraws the chart. When the last row is removed, the **DataView** is reset and all rows repopulate the chart. If the removed row has a label (ie: in **Pie** and **Donut** charts, rows are identified by their first column), then this function will return the label of the row and the underlying index to which it belongs: `{label:<string>, index:<number>}`. If there is no such index in the **DataView** it returns null
`recoverRow(index)`|re-add a row on `index` that was removed previously removed with `removeRow`
`resetRows()`|simply resets the **DataView** to hold and display all the rows again
`removeColumn(index)`|removes a whole column of data from the **DataView** positioned at `index` and redraws the chart. When the last column is removed, the **DataView** is reset and all columns repopulate the chart. Internally, the ***Wrap*** will attempt to preserve the indexes of the `option.series` object (if configured) so the remaining column styles don't mutate wildly.
`recoverColumn(index)`|an unused method that attempts to recover a column at `index` that was removed by `removeColumn`|This is a beta-feature that does not take into account the `option.series` object and is therefore considered incomplete.
`resetColumns()`|simply resets the **DataView** to hold and display all the columns again

The methods that operate on data columns are only allowed on charts that expect their data to be distributed in columns. 

### Extending the prototype ###

To extend the ***Wrap*** prototype there is a handy `extend`er on the `CreateChart` that is bound to `Wrap.prototype`.

```javascript
$.fn.CreateChart.extend({
    methodName : function () {
        var wrap = this;
        /* methodBody */
    }
});
```

### Accessing the underbelly (the Google API) ###

The ***Wrap*** object allows access to every **Google API** object created. To both wrap types the following property is exposed:

```javascript
// for a simple chart
wrap.chart = <google.visualization[chartType]>
// for a special chart
wrap.chart = <google.visualization.ChartWrapper.getChart()>
// which in reality amounts to the same case as a simple chart
wrap.chart = <google.visualization[chartType]>

```

In the case of using the special wrapper, it may be required to access one of the **ChartWrapper**, the **ControlWrapper** or the **Dashboard** itself. In this case the following object is left exposed:

```javascript
wrap.wrapper = {
    chart    : <google.visualization.ChartWrapper>,
    control  : <google.visualization.ControlWrapper>,
    dashboard: <google.visualization.Dashbobard>
}
```