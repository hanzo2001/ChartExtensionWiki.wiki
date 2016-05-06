### Introduction ###

The `rangeStack` option is simple feature with complex inner-workings. It is the reason there are two distinct initialization procedures. At its core the `rangeStack` is a stack of dates that is generated when a user zooms into a chart (`dragToZoom`), leaving a history trail that can be traced back.

### Caveats and Limitations ###

The `explorer` option demands the domain data to be continuous (numbers or dates). In the case of `rangeStack`, it is limited only to dates.

This feature depends on a set of predefined `explorer` settings that cannot be overriden (yet):

```javascript
explorer = {
	actions : ['dragToZoom'],
	maxZoomIn : 0.05,
	maxZoomOut : 1,
	zoomDelta : 0.1,
	axis : 'horizontal'
}
```
