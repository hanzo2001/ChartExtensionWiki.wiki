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

 - Neither **Pie** nor **Donut** charts are able to handle any [[feature|https://github.com/hanzo2001/ChartExtensionWiki/wiki/Features]] that operates on columns.
 - These charts are not candidates for applying the [[Range Stack|https://github.com/hanzo2001/ChartExtensionWiki/wiki/The-Range-Stack]], they have no zooming capacity.