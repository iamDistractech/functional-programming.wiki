# D3 shenanigans
To visualize the data, i'm going to use d3. D3 stands for 'Data Driven Documents'. It is a javascript library thats used to create visualizations using webstandards like HTML, SVG, CSS and JavaScript

## The bubble chart
As explained in the concept page, the end result is a bubble chart where the size of the bubble shows the creators contribution towards the collection

## The code
I've used the following [example](https://observablehq.com/@d3/bubble-chart) to understand how making a bubble chart works

### Data packing and Hierarchy
The data has to go in somewhere, so the function to create the bubbles has data as a parameter.

We need a way to know how to lay-out and size the bubbles. Luckily d3 has a module that allows you to do this for you: `d3.pack()`.

> Pack is used for a bubble chart, there is also treemap which is the same kind of visualization but slightly different. Since the bubble map is the one we want, `pack()` is used

The next thing to determine is to a hierarchy(`d3.hierarchy()`). A bubble chart has a hierarchy, which can be used to group bubbles together based on a categories for example. Our data has no categories(yet) so we need to flatten the hierarchy. We do this by not setting the parent element, which defaults to `null` for root. The data (which is an array) will be set as the root children.

We can now get our bubbles by calling `root.leaves()`. This will return an array of objects with the data and some additional properties that are computed, like `r` radius and `x` `y` for positioning. (also a reference to it's parent, in this case the root(which also has a reference to its childeren))


```js
export function drawCircles(data) {

	const pack = data => d3.pack()
		.size([width, height])
		(d3.hierarchy({children: data})
			.sum(d => d.creatorCount));

	const root = pack(data);

	
}
```

### Drawing the bubbles
Now that the data is packed and it's values computed, it's time to draw the circles using it.

#### SVG box
First we need to create the SVG viewbox in index.html. I have created a tag with the ID `#bubbleChart` there. 

We first select the main element via ID. Next we can append the SVG box to it and set some attributes. This can all be chained. 

Since we want to return this SVG box and also append the circles we want to reference to it via a variable.

```js
export function drawCircles(data) {
	const width = '932';
	const height = '932';

	const pack = data => d3.pack()
		.size([width, height])
		(d3.hierarchy({children: data})
			.sum(d => d.creatorCount));

	const root = pack(data);

	const svg = d3.select('#bubbleChart')
		.append('svg')
		.attr('viewBox', [0, 0, width, height])
		.attr('font-size', 10)
		.attr('font-family', 'sans-serif')
		.attr('text-anchor', 'middle');

}
```

#### The bubbles
Well then it's time for the bubbles. It works quite the same as the SVG box, with a few notable differences.

* We need to assign the packed data to the bubbles
* We need to use the packed data to set it's radius and it's position.

We make a `g` group element first, this way we can add text later:
```js
const bubble = svg.selectAll('g')
		.data(root.leaves()) // assigns the data to the group
		.enter() // creates additional groups if there is more data
			.append('g') // new group append to svg (if there is more data)
			.attr('id', d => d.id) // use an arrow function to assign the id's
			.attr('transform', d => `translate(${d.x},${d.y})`); // use an arrow function to assign the position of the calculated data
```

Next we append the actual visual circle:
```js
bubble.append('circle')
	.attr('r', d => (d.r)) // use an arrow function to assing the radius to the circle
	.attr('fill', 'grey') // set color and opacity
	.attr('fill-opacity', 0.7);
```

#### Return of the chart
Now the only thing we need to do is return the created SVG box with the appended nodes: `return svg.node()`.



### Full Code
```js
export function drawCircles(data) {
	const width = '932';
	const height = '932';

	const pack = data => d3.pack()
		.size([width, height])
		(d3.hierarchy({children: data})
			.sum(d => d.creatorCount));

	const root = pack(data);

	const svg = d3.select('#bubbleChart')
		.append('svg')
		.attr('viewBox', [0, 0, width, height])
		.attr('font-size', 10)
		.attr('font-family', 'sans-serif')
		.attr('text-anchor', 'middle');


	const bubble = svg.selectAll('g')
		.data(root.leaves())
		.enter()
		.append('g')
		.attr('id', d => d.id)
		.attr('transform', d => `translate(${d.x},${d.y})`);

	bubble.append('circle')
		.attr('r', d => (d.r))
		.attr('fill', 'grey')
		.attr('fill-opacity', 0.7);
	

	return svg.node();
}
```