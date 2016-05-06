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

The feature setup is handled during the **finalization phase** as soon as the chart triggers the `ready` state, which means that features cannot override any presentation features (colors, backgrounds, shapes, etc). These changes have to be made in the main `options` object, and some things can be manipulated in the **pre** and **post** processing phases.