## Javascript
### 1. Setting default parameters of functions
I found a bug in the following function parameters creating ajax load problems on IE11.

Original method: 
```javascript
function populateFromKeyValueStore(controlId, key, prefix, suffix, contentsIndex=0) {}
```

Modified to work on IE as well:
```javascript
function populateFromKeyValueStore(controlId, key, prefix, suffix, contentsIndex) {
    contentsIndex = contentsIndex || 0;
}
```

The original method is very much correct but our old friend IE has some issue compiling it, so instead of setting default values in the function parameter, set them inside the function as described above.

### 2. Error callback function for ajax call
These functions are in `utility.js` file.
* For all List page errors call: `ajaxListFailure()`.
* For all other pages call: `ajaxFailure()`.