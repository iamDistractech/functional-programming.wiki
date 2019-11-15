# Data Play-doh
So we got some data from the Sparql queries. The data isn't looking very pretty: It's an array of objects which also has objects. That's a lot of depth. To be able to use it, it has to be transformed to something with less depth. 

This is an excerpt from how the returned data look like:

```json
{
  "head": {
    "link": [],
    "vars": [
      "catLabel",
      "cat"
    ]
  },
  "results": {
    "distinct": false,
    "ordered": true,
    "bindings": [
      {
        "catLabel": {
          "type": "literal",
          "value": "visserij"
        },
        "cat": {
          "type": "uri",
          "value": "https://hdl.handle.net/20.500.11840/termmaster2809"
        }
	  },
	  ...
	]
  }
}
```

We want the data to be in an either an object(multiple values) or an array(single values)

### into a new array
If there is only 1 value returned from the SPARQL query, its better to make an array rather than a object

```js
	// restructures the objects to an array
	function transformRawInArray(unprocessedResults) {
		return unprocessedResults.reduce((transformedResults, result) => {
			//get the value pair from the old object
			for (let key in result) {
				return result[key].value;
			}
		}, []);
	}
```

### into a new object
If there are multiple values returned from the sparql query, it will be better to put the data into an array of objects, every object being an entry with its value

```js
	// restructures the objects to a cleaner object
	function transformRawInObject(rawResults) {
		return unprocessedResults.reduce((transformedResults, result) => {
			let pairs = [];
			
			// create a key - value pair from the old object
			for (let key in result) {
				let pair = [key, result[key].value];
				pairs.push(pair);
			}

			// create a new object from these key-value pairs and push them into a new array
			let transformedResult = Object.fromEntries(pairs);
			return transformedResults;
		}, []);
	}
```

### into a new map
There is a better option to use instead of array's and objects. They are set and map. In this case with multiple data values, a new Map wil be made. 

> Map has a few advantages over an object. First it's iterable, allowing us to use `forEach()` instead of `for .. in` loop. Second a map has more options for manipulation like `Map.has`, `Map.get`. A map can only have unique key-value pairs and at last it remembers the insertion order. 

Making a new map is almost the same as an object, only instead of using `Object.fromEntries(pairs)`, we'll use `new Map(pairs)`

