# Let's SPARQL
We are gonna need some data to make the concept work. This page explains the SPARQL queries used.

## Main view
The main view of the app are the bubbles with creators and a count of how many objects are made by them. So for this to work I need the names of the creators and a count of their works. This is done using the following sparql query and without JavaScript(except for some cleaning)

```
SELECT ?creator (COUNT(?creator) as ?creatorCount)
WHERE {
  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?obj edm:object ?type .
  ?obj dc:creator ?creator . 
}
GROUP BY ?creator
ORDER BY DESC(?creatorCount)
```

## Second View
The second view uses a creator and counts its works, distributed against the categories these works are in. This view is a bit more tricky due to some limitations in how SPARQL gets the data.

Let's do the first try:
```
SELECT ?catLabel (COUNT(?catLabel) as ?catAmount)
WHERE {
  #Select everything under photos
  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?obj edm:object ?type .
  
  #Select creator
  ?obj dc:creator ?creator .
  # In the JS code, this line below is changed with the creator selected at that time
  VALUES ?creator {"Dr. H.F. (Hendrik Freerk) Tillema"}
  
  # category
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower* ?cat .
  ?obj edm:isRelatedTo ?cat .
  ?cat skos:prefLabel ?catLabel .
  
}
GROUP BY ?catLabel
```

This query results into this: 
![](images/to-much-categories.png)

The problem is there are now 137 results thus 137 categories. But there are only 19 main categories, which means this SPARQL query also brings back the children of these categories. This is because we use `skos:narrower*` instead of `skos:narrower`. Using the latter in the query will however not count the subcategories. The solution is in JavaScript in which we will loop over the main categories and sum the counts of their subcategories. 

Consider the following SPARQL query:
```
SELECT ?catLabel ?cat
WHERE {
  # category
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?cat .
  ?cat skos:prefLabel ?catLabel .
} GROUP BY ?catLabel
```

This will return the labels of the main categories. This will be transformed and put in an array of URI's

We can loop over the array and insert every URI into the query alongside the creator, get the counts of their children, sum this and put it into a new array.

```
SELECT ?catLabel (COUNT(?catLabel) as ?catAmount)
WHERE {
  #Select everything under photos
  <https://hdl.handle.net/20.500.11840/termmaster1397> skos:narrower* ?type .
  ?obj edm:object ?type .
  
  #Select creator
  ?obj dc:creator ?creator .

  
  VALUES ?creator {# In the JS code, this line is changed with the creator at that time}
  
  # category
  < # In the JS code, this line below is changed with a main category URI from the array > skos:narrower* ?cat .
  ?obj edm:isRelatedTo ?cat .
  ?cat skos:prefLabel ?catLabel .
  
}
GROUP BY ?catLabel
```
