### Adding customized features ###

Adding a feature is as simple as adding a new member function to the `CreateChart.features` object. The context of the function will be the ***Wrap*** itself.

```javascript
$.fn.CreateChart.features['feature_name'] = function () {
    var wrap = this;
    ...
}
```

### Using features ###

Simply add your features to an array in the options object and they will be applied in the order they are defined in as follows:

```javascript
var wrap = $('#id').CreateChart({
    ...
    features : ['firstFeature', 'secondFeature', ... ]
});
```

### Considerations ###

The feature setup is handled during the [[finalization phase|Initialization phases]] as soon as the chart triggers the `ready` state, which means that features cannot override any presentation features (colors, backgrounds, shapes, etc). These changes have to be made in the main `options` object, and some things can be manipulated in the **pre** and **post** processing phases. Any attempts to change the appearance of a chart will require a `redraw`.

### Out-of-the-box ###

Feature|Comment
-------|-------
`responsiveness`|The chart will resize and scale as long as it's dimensions are not fixed
`removeRowOnSelect`|Adds functionality to the `select` event by removing a row of data from the `DataView` object and leaving behind a crumb to recall it back. When the last row is removed, the chart resets to its natural state. This feature only makes sense in the context of data that is distributed [[in rows|Different Charts for Different Data]]. This feature may be combined with `removeColOnSelect` but may not make much sense when data is distributed in columns. Please see addendum at the end.
`removeColOnSelect`|Adds functionality to the `select` event by removing a column of data from the `DataView`. Once the last column is removed, the view is reset to its original state. No breadcrumbs are left behind (_yet_). This feature can only be used in the context of charts that have data distributed [[in columns|Different Charts for Different Data]] and also have more than one column of data. This feature may be combined with `removeRowOnSelect`.
`printableVersion`|Generates a link that will open a new tab with a printable version of the chart in its current state.

### `removeRowOnSelect`: addendum ###

The user has a the chance to process the label for the breadcrumbs generated after a row is removed. When the feature is activated a new entry in the main configuration options is taken into consideration: `removedRowLabelFactory`. This option allows the user to filter the content that will be used to populate the breadcrumb's labels. In the next example the input label is a `Date` object, if you are only interested in knowing what month the row represents then do the following:

```javascript
$('#<id>').CreateChart({
    url : '...',
    params : { ... },
    features : ['removeRowOnSelect'],
    removedRowLabelFactory : function (dateObject) {
        return dateObject.getMonth();
    }
});
```

By default, the _label factory_ will pass the value transparently (`function (v) {return v;}`).