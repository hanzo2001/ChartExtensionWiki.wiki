Welcome to the wiki for documenting the **ChartExtension** options and extensible features.

The **ChartExtension** is a simple wrapper on top of the Google Visualization API to facilitate the generation of charts in one step. The extension lives and depends on **jQuery**, and, as such, it is easily initialised as so:

`$('#someId').CreateChart(options_object);`

It is safe to run this code inside a `jQuery` _onLoad_ handler `$(function(){ ...code... })`.

This wiki will attempt to document all the available options as well as the few features that exist on top of the original API. As a bonus, certain features can be added to the extension and configured through the options as well.

An example of the usage:

```javascript
$('#dashboard').CreateChart({
	chartType : 'AreaDashboard',
	url : 'http://localhost/modularizedcharts/ajax.php',
	params : {
		action: 'hiredPersonnelByMonth'
	},
	rangeStack : true,
	containerId : 'dashboard',
	chartOptions : {
		//width : 800,
		height : 300
	},
	controlOptions : {
		filter : 'Year/Month'
	}
})
```