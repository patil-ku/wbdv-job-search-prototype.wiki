# Server link for our project
https://wbdv-project-su1-officium.herokuapp.com/

## API To be Used - 

### [GitHub jobs](https://jobs.github.com/api)

The GitHub Jobs API allows us to search, and view jobs with JSON over HTTP.

To get the JSON representation of any search result or job listing, we can append .json to the URL and use on the HTML GitHub Jobs site.

For example, when searching for Python jobs near New York on the site I am taken to this url :

[https://jobs.github.com/positions?description=python&location=new+york](https://jobs.github.com/positions?description=python&location=new+york)

To get the JSON representation of those jobs I just use positions.json :

[https://jobs.github.com/positions.json?description=python&location=new+york](https://jobs.github.com/positions.json?description=python&location=new+york)