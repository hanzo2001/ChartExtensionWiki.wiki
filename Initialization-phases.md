The creation of the chart is divided into many smaller pieces for easier maintenance and improvement. To facilitate and guarantee the correct generation of the chart, the plugin makes use of **jQuery** _promises_ (**Deferred** objects).

- **Initialization:** the wrapper configuration options are setup and the API loading and Data fetching are wrapped in promises.
- **Fetch:** once the loading has finished successfully, a third promise is resolved and passed the data retrieved from the server along with a fourth promise.
- **Setup:** every object from the API and the extension is initialized. This phase has various customization points: the **preprocessor**, the **postprocessor** and a **permanent events** assignment point. These will be discussed later.
- **Finalize and draw:** this is the last step of the setup but it's where the first drawing occurs and the last promise is resolved. The first _drawing_ is not to be confused with the _redrawing_ process which will be discussed later.

The customization points allow for a fine tuning of the chart's interactivity, the data or both.

- **Preprocessing:** methods generated and called in this phase will have access to the raw data, no wrappers are involved. You can extend the amount of preprocessors by adding them to...

- **Postprocessing:** methods generated and called in this phase will have access to the **DataView** object. In this phase the user may use the available methods to filter out data, add calculated columns or make operations on the view. You can increase the methods available for postprocessing by extending...

- **Attaching Events:** any events attached on this phase are understood to be available permanently, unlike most other events that are usually setup to be fired once (usually on the `ready` event).