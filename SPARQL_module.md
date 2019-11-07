To access the dataset from NMVW, a SPARQL query must be run. A SPARQL query is run as a GET request with an query (?q=). This query is a string (URI encoded). The string contains the information of which data should be returned. I've put the functions to aid in creating and running a SPARQL query in a separate module on github: [nmvw-sparql-module](https://github.com/iSirThijs/nmvw-sparql-module)


The module has a few utility functions that can help create a query string from components. It will also help fetch the data and transform into a better format or structure. The goal is however to make this modular, allowing users to only use the parts they need. 

Check out the repo for more info, install and usage. 

