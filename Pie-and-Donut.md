### Pie Chart ###

A **Pie** is a great candidate for displaying **data distributed in rows**. With a quick glance, a user can discriminate quickly between data entries that _hold more pie_ than the rest.

#### Data distributed in rows? ####

The data structure is confined to two columns. The first column discriminates each data point, while the second column holds the weight of each point. The data structure may hold more columns but the [[roles|https://developers.google.com/chart/interactive/docs/gallery/piechart#data-format]] allowed is very limited.

### Donut Chart ###

A **Donut** is a pie with a `pieHole` in the middle:

```javascript
{
    chartOptions : {
        // a number from 0 to 1
        pieHole : <number>
    }
}
```

### Limitations ###

 - Neither **Pie** nor **Donut** charts are able to handle any [[feature|Features]] that operates on columns.
 - These charts are not candidates for applying the [[Range Stack|The Range Stack]], they have no zooming capacity.

### Examples ###

![PieCHart](http://i22.photobucket.com/albums/b350/hanzo2000/Screen%20Shot%202016-05-17%20at%2012.32.58_zpsgc2pyf7f.png)

```javascript
$('#chart').TempBuddyChart({
	chartType : 'PieChart',
	url : 'url',
	params : {action: 'indianLangs'},
	chartOptions : {
		width: 600,
		height : 300,
		title: 'Indian Language Use',
		pieSliceText: 'label',
		sliceVisibilityThreshold : 0.002,
		slices: {
			4: {offset: 0.2},
			12: {offset: 0.3},
			14: {offset: 0.4},
			15: {offset: 0.5}
		}
	},
	features : ['removeRowOnSelect']
});
```

![DonutChart](http://i22.photobucket.com/albums/b350/hanzo2000/Screen%20Shot%202016-05-17%20at%2013.09.58_zpsqeadfv7k.png)

```javascript
$('#chart').TempBuddyChart({
	chartType : 'DonutChart',
	url : 'url',
	params : {action: 'personnelByTitle'},
	chartOptions : {
		width: 500,
		height : 400,
		title: 'Employee distribution',
		titlePosition: 'out'
	},
	features : ['printableVersion']
});
```