### Introduction ###

At its core the `rangeStack` is a storage structure that is populated when a user zooms into a chart (`dragToZoom`), leaving a history trail that can be traced back to any point. The `rangeStack` option is simple feature with complex inner-workings. It is the reason there are two distinct initialization procedures.

### The `rangeStack` configuration object ###

Setting up the `rangeStack` can be done through a configuration object described in the following table. However, if the value of the `rangeStack` option is boolean `true`, then the **defaults** are loaded.

Key|Description|Type
---|-----------|----
`maxZoomIn`|(an `explore`r option) From the docs: "_The maximum that the explorer can zoom in_".|`Number` (between 0 and 1)
`zoomDelta`|(an `explore`r option) From the docs: "_determines how much a user zooms by_".|`Number` (between 0 and 1)
`printRange`|This method is in charge of receiving data from the chart and transforming it as a suitable label for a button. It will be passed one parameter and should return a string|`function (input) {return output;}`
`rangeMapper`|This method is in charge of transforming a pair of range data from the chart into another range for comparison purposes|`function(rangeA){return rangeB;}`
`mutationCount`|**Performance Issue**. The process of _observing_ the chart to detect when a user has zoomed in is quite taxing. Because of this, to reduce the number of analysis performed on the chart, the number of mutations of the chart must exceed a minimum to even begin considering a process of zoom|`Number` (test the chart with several values)
`epsilon`|**Tweaking issue**. In a continuous domain small diferences can throw a false zoom in process. The `epsilon` value is a threshold that a difference in range boundaries must surpass for a zoom in event to be registered|`Number`

### Default Values ###

The following describes the default values as they are defined in the constructor

```javascript
$.fn.CreateChart.defaults.rangeStack = {
	// detect changes larger than 1 day in miliseconds
	epsilon: 86400000,
	// [performance] ignore changes in the chart if they don't produce enough mutations
	mutationCount: 8,
	// prints the labels for the functions
	printRange : function (range) {
		return range.map(function(d){
			return d.getFullYear()+'-'+(d.getMonth()+1)+'-'+d.getDate();
		}).join(' to ');
	},
	// processes dates so they can be compared with simple arithmetic
	rangeMapper : function (v) {return v.getTime();},
	// calibrate as needed
	maxZoomIn : 0.05,
	zoomDelta : 0.1,
	// by default, filter is bound to the first column
	filterBy : 'filterColumnIndex',
	filterOn : 0
};
```

### Caveats and Limitations ###

For the zooming feature to work the chart has to fulfill one requirement: the chart has to be `explore`able. The **Google API** has a builtin option called `explorer` which, in turn, has one requirement: the domain data must be continuous (numbers or dates). In the case of `rangeStack`, the default behavior covers dates.

This feature depends on a set of predefined `explorer` settings that cannot be overridden and any attempt to apply custom `explorer` settings will be ignored. The fixed settings are as follows

```javascript
explorer = {
	actions : ['dragToZoom'],
	axis : 'horizontal',
	maxZoomOut : 1
}
```



