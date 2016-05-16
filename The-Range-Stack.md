### Introduction ###

The `rangeStack` option is simple feature with complex inner-workings. It is the reason there are two distinct initialization procedures. At its core the `rangeStack` is a storage structure that is populated when a user zooms into a chart (`dragToZoom`), leaving a history trail that can be traced back to any point.

### The `rangeStack` configuration object ###

Setting up the `rangeStack` can be done through a configuration object described in the following table.

Key|Description
---|-----------
`maxZoomIn`|this is an `explorer` option 
`zoomDelta|
`printRange`|
`rangeMapper`|

The following describes the default values as they are defined in the constructor

```javascript
WrapFactory.defaults.rangeStack = {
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

For the zooming feature to work, the **Google API** has a builtin option called `explorer` which has a certain set of requirements. The `explorer` demands the domain data to be continuous (numbers or dates). In the case of `rangeStack`, the default behavior covers dates.

This feature depends on a set of predefined `explorer` settings that cannot be overridden:

```javascript
explorer = {
	actions : ['dragToZoom'],
	axis : 'horizontal',
	maxZoomOut : 1
}
```
However, when using the `rangeStack` option, any attempt to apply custom `explorer` settings will be ignored.


