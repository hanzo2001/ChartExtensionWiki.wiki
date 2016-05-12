These three chart types are the most versatile and least restricted. They are perfect for displaying continuous data (the domain column is either numerical or a date) as well as discrete data points in a continuous fashion. All `features` work on  them as well as the `rangeStack`.

### Combo Chart ###

The **Combo** chart is the most versatile of all charts allowing the user to combine other chart types into one display. The **Combo** can have distinctly stylized data columns, each one belonging to a different type. To achieve this effect simply add settings to the `chartOptions` in the main configuration object.

In the following example, a **Combo** chart will be generated and each data column will be represented in a different way. For more information on the `series` option please look at the [[docs|https://developers.google.com/chart/interactive/docs/gallery/combochart#configuration-options]]

```javascript
$('#id').CreateChart({
    ...
    chartType: 'ComboChart',
    chartOptions: {
        // default: 'line'; other values: 'area', 'bars', 'candlesticks', 'steppedArea'
        seriesType: 'line',
        series: {
            '1' : {type: 'area', /* other series options */  },
            '2' : {type: 'bars', /* other series options */  },
            '3' : {type: 'candlesticks', /* other series options */  },
            '4' : {type: 'steppedArea', /* other series options */  }
        },
        ...
    }
});
```

The series configuration will be preserved even when the `feature` for removing columns is in use.