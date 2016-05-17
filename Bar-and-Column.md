### Bar and Column ###

Both these charts are almost exactly the same, one is the horizontal version of the other. These charts can also behave like **Pie** and **Donut** charts if the underlying data distribution is restricted.

By default, these chart types are setup for data distributed in columns and have no restrictions on features. If you want to determine clearly that the chart will only be handling data distributed in rows, then set the following configuration option. This will disable the prototype methods that work with columns.

```javascript
$('#id').CreateChart({
    ...
    dataStruct: 'inRows',
    ...
});
```

### Examples ###

![ColumnChart](http://i22.photobucket.com/albums/b350/hanzo2000/Screen%20Shot%202016-05-17%20at%2015.47.58_zpswduihrjo.png)

```javascript
// add a preprocessor to help filter some data on the client side
$.fn.TempBuddyChart.preprocessors.columnSelector = function (cols) {
	var s = cols.length;
	var dice = function(row) {
		for(var v, i, r=[], i=0; i<s; i++){
			v = row[cols[i]], (v !== undefined) && r.push(v);
		}
		return r;
	};
	cols.sort(function(a,b){return a-b;});
	this.rows = this.rows.map(dice);
	this.cols = dice(this.cols);
};
// create the chart
$('#chart').TempBuddyChart({
	chartType : 'ColumnChart',
	url : url,
	params : {
		action: 'boxOffice'
	},
	chartOptions : {
		title: 'Box Office Earnings in First Two Weeks of Opening',
		width: 900,
		height: 500,
		series : {
			'0' : {color:'#fa4'}
		}
	},
	preprocesses : [
		{call:'columnSelector',params:[[0,2]]}
	],
	features : ['printableVersion']
});
```

![BarChart](http://i22.photobucket.com/albums/b350/hanzo2000/Screen%20Shot%202016-05-17%20at%2016.09.58_zps9ub3cmnw.png)

```javascript
// a quick type caster for a single column
$.fn.TempBuddyChart.preprocessors.cast2str = function (col) {
	this.cols[col].type = 'string';
	this.rows.forEach(function(row){
		row[col] = row[col]+'';
	});
	console.log(this);
};
// create the chart
$('#chart').TempBuddyChart({
	chartType : 'BarChart',
	url : url,
	params : {
		action: 'boxOffice'
	},
	chartOptions : {
		title: 'Super Hero earnings distribution for first two weeks',
		width: 900,
		height: 500,
		isStacked: 'percent'
	},
	preprocesses : [{call:'cast2str',params:[0]}],
	features : ['printableVersion']
});

