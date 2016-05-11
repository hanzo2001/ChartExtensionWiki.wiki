### Adding customized features ###

Adding a feature is as simple as adding a new member function to the `Chart.features` object.

```javascript
$.fn.Chart.features['feature_name'] = function () {
    /* the context is set to the Wrap instance
     * which gives access to every other feature
     */
    var wrap = this;
    ...
}
```

### Using features ###

Simply add your features to an array in the options object and they will be applied in the order they are defined in as follows:

```javascript
var wrap = $('#id').Chart({
    ...
    features : ['firstFeature', 'secondFeature', ... ]
    ...
});
```

### Considerations ###

The feature setup is handled during the **finalization phase** as soon as the chart triggers the `ready` state, which means that features cannot override any presentation features (colors, backgrounds, shapes, etc). These changes have to be made in the main `options` object, and some things can be manipulated in the **pre** and **post** processing phases. Any attempts to change the appearance of a chart will require a `redraw`.

### Out-of-the-box ###

Feature|Comment
-------|-------
`responsiveness`|The chart will resize and scale as long as it's dimensions are not fixed
`removeRowOnSelect`|Adds functionality to the `select` event by removing a row of data from the `DataView` object and leaving behind a crumb to recall it back. When the last row is removed, the chart resets to its natural state. This feature only makes sense in the context of data that is distributed [[in rows|Different Charts for Different Data]]. This feature must not be combined with `removeColOnSelect`
`removeColOnSelect`|Adds functionality to the `select` event by removing a column of data from the `DataView`. Once the last column is removed, the view is reset to its original state. No breadcrumbs are left behind (_yet_). This feature can only be used in the context of charts that have data distributed [[in columns|Different Charts for Different Data]] and also have more than one column of data. This feature must not be combined with `removeRowOnSelect`
`printableVersion`|Generates a link that will open a new tab with a printable version of the chart in its current state.