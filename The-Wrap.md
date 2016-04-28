### Introduction ###

The ***Wrap*** is an instance that holds all the parameters and objects that allows for the highest level of customization. The entire initialization process is wrapped inside a Wrap object that will be made available to event handlers and gives access to every feature the google API has to offer, with some caveats.

There are actually two types of Wrap, one being the very simple chart creator with one subset of features, the other is actually a wrapper for a whole dashboard with another subset of features. Due to the fairly extreme differences between using a _dashboard_ and just drawing a _chart_, many compromises have to be taken into consideration.

### Prototype methods ###

Method | Signature | Description
-------|-----------|------------
on | `function(event,object,handler)` | Attach a listener to an event permanently
once | `function(event,object,handler)` | Attach a one-time listener to an event that will be immediately detached when triggered
toggleRowDisplay | - | If called after a select event it will attempt to remove a row from the **DataView** and then `redraw` the chart
toggleColDisplay | - | Like its sister function, will attempt to remove an entire column and then `redraw` the chart
getSelectedRow | - | When called attempts to fetch the row index that were in a selected state
getSelectedCol | - | When called attempts to fetch the column index that were in a selected state

### Extending the `prototype` ###

The `Wrap.prototype` can be easily extended as following:

```javascript
$.fn.ChartExtension.extend({
    methodName: function () {
        // this points to a Wrap
    }
});
```

### Accessing the underbelly (the Google API) ###

The ***Wrap*** object allows access to every **Google API** object created. To both wrap types the following property is exposed:

```javascript
// for a simple chart
wrap.chart = <google.visualization[chartType]>
// for a special chart
wrap.chart = <google.visualization.ChartWrapper>
```

In the case of using the special wrapper, it may be required to access one of the chart, the control or the dashboard itself. In this case the following object is left exposed:

```javascript
wrap.wrapper = {
    chart    : <google.visualization.ChartWrapper>,
    control  : <google.visualization.ControlWrapper>,
    dashboard: <google.visualization.Dashbobard>
}
```