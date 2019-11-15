# That's some dirty data <!-- omit in toc -->

- [Goals](#goals)
- [Preparations](#preparations)
- [Titles](#titles)



# Goals
The data needs to be cleaned before using it to visualize. The names from the creators are way to long, but also hide some additional information:

What needs to be cleaned:
* [x] Academic or military titles need to be stored separately (Sgt. Prof. Drs. Ing)
* [ ] Titles for male or female are sometimes in the data (Dhr. Mevr. Mw.)
* [x] Noble titles (jkh)
* [ ] First names are some times in () between the initials and surname
* [ ] Name can be split into initials, first name(s) and surname
* [ ] Creator name can be a company, military department, museum, photographic studio etc.


# Preparations
When the data is fetched, it is transformed into a map. So when starting, the data is an array of Maps.

The `Array.map()` function will be used on the data array.(`//3.`) This wil give us access to each Map (`//4`)from which we will be able to get the name and set other properties and it wil return(`//5`) a new array with the updated maps

> While the following example is for titles, the other items on the list use the same setup, since they all need to return the array of creator maps.

*main.mjs*
```js
fetchResults(url, queryString)
	.then((rawData) => transformUtilities.toMap(rawData)) // 1. 
	.then((data) => cleaningUtilities.extractTitles(creators)) //2.
	.then((objects) => {
		console.log(objects);
	});
```

*nmvw-sparql-module/cleaningUtilities.mjs*
```js
export function extractTitles(creators) {

	return creators.map((creator) => { // 3.
		// 4. 
		return creator; // 5.

	});
}
```

Annotations:
1. These are the functions we used to transform the data in previous page: [Data Play-doh](https://github.com/iSirThijs/functional-programming/wiki/data_transform)
2. Here we call the function to do the first cleaning: [Titles](#titles)
3. We use `Array.map()` on the creators array. 
4. Here we can make te logic to extract the titles

>**Why `Array.map()`?**
> 
> `Array.map()` is an higher order function. Which means we pass a callback function as argument. `Array.map()` will loop over every item in the array, execute the callback function on each item an put the `return` value in a new array. This new array is then returned to the next `.then()` call in the chain. 

# Titles
The first part is extracting the academic and noble titles. This is a tricky one, since a person can have more then 1 titles(or none at all). There are also certain rules on the order of the titles. 

**Based on [wikipedia](https://nl.wikipedia.org/wiki/Titulatuur_in_het_Nederlands_hoger_onderwijs) the (simplified) order is:**
1. Official Titles like Professor(Prof.), Milatary tiltles like Major or sergeant(Sgt.)
2. Noble Titles like Jonkheer (jkh.)
3. Academic Titles:
   1. Meester (mr.)	
   2. Doctor (dr.)
   3. Doctorandus (drs.) and Ingenieur(WO) (ig.)
   4. Ingenieur(HBO) (ing.)

## Approach <!-- omit in toc -->
There where multiple approaches on extracting the title from the name. After first trying to get 1 title, the others were fairly simple. There is however a caveat: The order as described above has to be followed and the every time the name was stripped of a title, the name has to be passed to the next title because someone might have more then one title

I had possible ideas about how to do this.
* Use promises and a `.then()` chain
* Loop over an Array

I decided to loop over an array. This because with promises the code becomes async, but there aren't any async operations going on there. Seems like a little overhead. 

## Let's start <!-- omit in toc -->
First we need to set some variables.
* `name` has to be taken from the `creator`  Map with *`Map`*.`get()`
* A place to store the extracted titles (in an Array): `let creatorTitles = new Set();`
* A place to store the titles order and regex: `let titlesArray = new Set();`

*nmvw-sparql-module/cleaningUtilities.mjs*
```js
export function extractTitles(creators) {

	return creators.map((creator) => { 
		let name = creator.get('creator');
		let creatorTitles = new Set();
		let titlesArray = new Set();
		
		return creator;

	});
}
```

>**Let's `new Set()`tle this:**
> 
> As you probably noticed, I'm using `Set`. Set is an ES6 feature (along with `Map`). `Set` is the array equivalent of `Map` (see also [Data Play-doh](https://github.com/iSirThijs/functional-programming/wiki/data_transform)).
>
> Why use it here? The order titles has placement rules as described above. Using set, the insertion order is retained. This is useful because this also applies on looping over the array: It loops over the set in insertion order. The same is true for the extracted titles: using set to store these will keep their order right.

## Regex <!-- omit in toc -->
Next thing to do is fill the titles array with the titles and their Regular Expression. We use the regular expression to split the name after the title has been found.

```js
let titlesArray = new Set([
			['Professor', RegExp(/^([Pp]rof)\.? ?/)],
			['Sergeant', RegExp(/^([Ss]ergeant)\.? ?/)],
			['Sergeant', RegExp(/^([Ss]gt)\.? ?/)],
			['Jonkheer', RegExp(/^([Jj]hr)\.? ?/)],
			['Meester', RegExp(/^([Mm]r)\.? ?/)],
			['Doctor', RegExp(/^([Dd]r[^s])\.? ?/)],
			['Doctorandus', RegExp(/^([Dd]rs)\.? ?/)],
			['Ingenieur', RegExp(/^([Ii]r)\.? ?/)],
		]);
```

### The Regex Explained <!-- omit in toc -->
`/^([Pp]rof)\.? ?/`
* `^` *- Will match the begining of the string, since that's where titles live*
* `([Pp]rof)` *- Matching group 1: Mathces both `Prof` and `prof`*
  * `[Pp]` *- Will match both upper and lower case `p`*
  * `rof` *- Will match the last part of the title*
* `\.` *- Escapes the next character `\`* 
* `.` *- Matches a dot, because its escaped*
* `?` *- The previous charachter(`\.`) is optional: has to be there 0 or 1 time*
* `_?` *- Empty space(`_`) thats optional `?`*



## Let's loop <!-- omit in toc -->
Now that we have an array of titles, it is time to loop over it and extract the titles.

*nmvw-sparql-module/cleaningUtilities.mjs*
```js
export function extractTitles(creators) {

	return creators.map((creator) => {
		let name = creator.get('creator');
		let creatorTitles = new Set();
		let titlesArray = new Set([
			['Professor', RegExp(/^([Pp]rof)\.? ?/)],
			['Sergeant', RegExp(/^([Ss]ergeant)\.? ?/)],
			['Sergeant', RegExp(/^([Ss]gt)\.? ?/)],
			['Jonkheer', RegExp(/^([Jj]hr)\.? ?/)],
			['Meester', RegExp(/^([Mm]r)\.? ?/)],
			['Doctor', RegExp(/^([Dd]r[^s])\.? ?/)],
			['Doctorandus', RegExp(/^([Dd]rs)\.? ?/)],
			['Ingenieur', RegExp(/^([Ii]r)\.? ?/)],
		]);

		titlesArray.forEach(title => {
			// logic to extract here here
		
		});

		return creator;

	});
}
```

## let's split <!-- omit in toc -->
Now we can use *`String`*`.split()` to return an array with the extracted title and name. 

```js
titlesArray.forEach(title => {
	let [ titleName, titleRegex ] = title; // 1.
	
	let splitName = name.split(titleRegex); // 2.

	//3. 
	if (splitName.length > 1) {
		// console.log(splitName);
		creatorTitles.add(titleName); // 4. 
		name = splitName[2]; // 5. 
	}

});

```

1. title is an array `['Professor', RegExp(/^([Pp]rof)\.? ?/)]`. Destructuring the title will give us a more readable name. 
   * ` titleName = 'Professor'`
   * ` titleRegex = RegExp(/^([Pp]rof)\.? ?/)`
2. We use `.split()` on name and store the resulting array in splitName
3. `if` statement to see if there is a title.
   * the length of splitName will be 1 if the title is not there
   * the lenght of splitName will be bigger then 1 if the title is there
4. The title is added to the set defined above
5. last part of splitName is the name stripped of the extracted title and needs to be passed on, so we reassign name with this stripped version. This way the next iteration of the array will have a name without the extracted title and can get the next title.

## Don't forget to save <!-- omit in toc -->
After extracting we need to save the titles and the cleaned name back to the creator map. If there are no titles however, we will save `undefined` back to the creator map. This is to maintain consistency in the data (eg. some maps having a key called titles and some not).

Creator is now updated with the cleaned name and the titles of the creator. Now let's `return creator` to put it into the new Array.

*nmvw-sparql-module/cleaningUtilities.mjs*
```js
titlesArray.forEach(title => {
	let [ titleName, titleRegex ] = title;
	
	let splitName = name.split(titleRegex);

	if (splitName.length > 1) {
		// console.log(splitName);
		creatorTitles.add(titleName);
		name = splitName[2];
	}

});

if(creatorTitles.size == 0) creator.set('name', name).set('titles', undefined);
else creator.set('name', name).set('titles', Array.from(creatorTitles));

return creator

```

## That's it folks <!-- omit in toc -->
That's how the extraction of titles works. Below is the full functions exported by the module


*nmvw-sparql-module/cleaningUtilities.mjs*
```js
export function extractTitles(creators) {

	return creators.map((creator) => {
		let name = creator.get('creator');
		let creatorTitles = new Set();
		let titlesArray = new Set([
			['Professor', RegExp(/^([Pp]rof)\.? ?/)],
			['Sergeant', RegExp(/^([Ss]ergeant)\.? ?/)],
			['Sergeant', RegExp(/^([Ss]gt)\.? ?/)],
			['Jonkheer', RegExp(/^([Jj]hr)\.? ?/)],
			['Meester', RegExp(/^([Mm]r)\.? ?/)],
			['Doctor', RegExp(/^([Dd]r[^s])\.? ?/)],
			['Doctorandus', RegExp(/^([Dd]rs)\.? ?/)],
			['Ingenieur', RegExp(/^([Ii]r)\.? ?/)],
		]);

		titlesArray.forEach(title => {
			// console.log(name);
			let [ titleName, titleRegex ] = title;
			
			let splitName = name.split(titleRegex);

			if (splitName.length > 1) {
				// console.log(splitName);
				creatorTitles.add(titleName);
				name = splitName[2];
			}
		
		});

		if(creatorTitles.size == 0) creator.set('name', name).set('titles', undefined);
		else creator.set('name', name).set('titles', Array.from(creatorTitles));

		return creator;

	});
}
```