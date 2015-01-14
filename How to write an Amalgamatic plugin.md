* The `package.json` file should contain a `keywords` array that includes the string `amalgamatic-plugin`.

* Your module must export a `search()` function that takes two parameters: a `query` object and a `callback`. The `query` object contains a `searchTerm` property indicating the search terms provided by the user. You may specify other optional properties. The `callback` should be invoked with the NodeJS convention of an `err` object as the first argument (set to `null` if there was no error) and the actual `data` object as the second argument. The `data` object should contain a `data` property with an array as its value. The array should contain objects, each with a `name` property and a `url` property. So:

````
exports.search = function (query, callback) {
    // Your awesome code goes here.
};
````

````
var query = {
    searchTerm: 'user search terms go here',
    optionalParam: 'you can add optional parameters too'
};    
````

````
var callback = function (err, data) {
    // User defines their callback here.
};
````

````
var data = {
    data: [
            {name: 'label for first search result', url: 'URL for first search result'},
            {name: 'label for second search result', url: 'URL for second search result'}
            ...
          ]
};
````

You can also add additional optional data to either individual records in your `data.data` array (e.g., a relevancy score for the result) or in the `data` object for things that apply to the entire result set (e.g., if only 10 results are returned but you want to indicate that there were 1024 results found, that's a good place to do it).