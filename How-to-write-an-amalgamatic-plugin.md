A plugin for amalgamatic:

* Should be named amalgamatic-_plugin_name_
* Must export a `search()` function that takes two parameters: a `query` object and a `callback`. The `query` object contains `searchTerm` property indicating the search terms provided by the user. You may specify other optional properties. The `callback` should be invoked with the NodeJS convention of an `err` object as the first argument (set to `null` if there was no error) and the actual `data` object as the second argument. The `data` object should contain a `data` property with an array as its value. The array should contain objects, each with a `name` property and a `url` property.
* The `package.json` should contain a `keywords` entry that includes `amalgamatic-plugin`.