### Introduction ###

The purpose of the special ***Wrap*** is to allow an end user to register each zoom into a chart in a stack of zoom ranges. The zoom ranges will be made available as clickable elements that allow the end user to jump back at any range previously selected.

The special ***Wrap*** does not hold a simple chart but a `google.visualization.Dashboard` object ([reference](https://developers.google.com/chart/interactive/docs/gallery/controls#dashboard)). The `Dashboard` object requires a `ControlWrapper` which exposes one of the crucial methods required to inject a range when the end user wants to jump back, the `setState` method.

### Limitations ###

The special ***Wrap*** will expect data of a certain type. The _domain_ column of the `DataTable` must be of type `date`. The `chartType`s allowed are `ColumnChart`, `LineChart` and `AreaChart`.

All attempts at making the special and simple ***Wrap*** exactly the same have been tried. However, by design, there are differences born out of the intrinsic differences between working with a simple chart and a dashboard.

### Initialization details ###

The initialization process is quite similar to the simple ***Wrap*** but has a couple of more steps. There are more options involved, a small HTML skeleton is created, objects required for listening to mutations and a stack of ranges are created to help handle the zoom process.

Due to the complexity of the design, the `redraw` method of the special ***Wrap*** must also be setup  differently.