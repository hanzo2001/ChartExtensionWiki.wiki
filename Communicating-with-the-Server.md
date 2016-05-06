This extension expects to be able to fetch data from a backend server. Communication is established through a GET request to a URL and can also be accompanied by parameters (`jQuery.getJSON(url, dataObject)`). The signature in the initial options object is quite simple:

```javascript
var wrap = $('#id').CreateChart({
    url : 'https://mybackendserver.com',
    params : {
        key : 'valuePairs',
        ...
    },
    ...
});
```
The data is fetched asynchronously and listened to by promises.

### Expected Data Format ###



### Caveats ###

There is still no error checking in case there is a communications error. I have to fix this somehow. Maybe through a `failure` handler that causes the `promise` to `fail`. 

