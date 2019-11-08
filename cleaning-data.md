The data returned from a Sparql query is not very pretty at first. To be able to use it, it has to be transformed and cleaned. 


Data will be returned from SPARQL Queries in JSON like this:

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
	  .....
	]
  }
}
```

## Transforming the data
The first thing to do is get the values of bindings into something better. Like an array or object with less depth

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

### into a new array
If there is only 1 value returned from the SPARQL query, its better to make an array rather than a object

```js
	// restructures the objects to an array
	function cleanResults(unprocessedResults) {
		return unprocessedResults.reduce((transformedResults, result) => {
			// create a key - value pair from the old object
			for (let key in result) {
				return result[key].value;
			}
		}, []);
	}
```

