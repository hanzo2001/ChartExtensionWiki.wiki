## Required ##

The _mandatory_ items in the options for the initialization process are as follows

- **url**: set the *url* to the target script on the server to which the ajax call will be directed.
- **chartType**: set the *type* of chart you want to present.



**IMPORTANT!**, make sure you know what's coming in from the server, the extension expects a **JSON** object with the following signature:

```javascript
{
    cols : [],
    rows : [[], [], ...]
}
```

The number of elements in the columns must be the same as the number of elements in each row.

## Optional ##

A quick rundown of available options follows.

