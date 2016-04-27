Welcome to the wiki for documenting the **ChartExtension** options and extensible features.

The **ChartExtension** is a simple wrapper on top of the Google Visualization API to facilitate the generation of charts in one step. The extension lives and depends on **jQuery**, and, as such, it is easily initialised as so:

`$('#someId').CreateChart(options_object);`

It is safe to run this code inside a `jQuery` _onLoad_ handler `$(function(){ ...code... })`.

This wiki will attempt to document all the available options as well as the few features that exist on top of the original API. As a bonus, certain features can be added to the extension and configured through the options as well.

## The Wrap

The whole process is wrapped inside a ***Wrap*** object that will be made available to event handlers and gives access to every feature the **google API** has to offer, with some caveats.

There are actually two types of ***Wrap***, one being the very simple chart creator with one subset of features, the other is actually a wrapper for a whole [dashboard](https://developers.google.com/chart/interactive/docs/gallery/controls) with another subset of features.

