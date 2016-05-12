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

