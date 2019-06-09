# Prototype

## Heroku Link to our prototype - 

[https://fast-garden-45802.herokuapp.com/](https://fast-garden-45802.herokuapp.com/) 

## API To be Used - 

### [GitHub jobs](https://jobs.github.com/api)

The GitHub Jobs API allows us to search, and view jobs with JSON over HTTP.

To get the JSON representation of any search result or job listing, we can append .json to the URL and use on the HTML GitHub Jobs site.

For example, when searching for Python jobs near New York on the site I am taken to this url :

[https://jobs.github.com/positions?description=python&location=new+york](https://jobs.github.com/positions?description=python&location=new+york)

To get the JSON representation of those jobs I just use positions.json :

[https://jobs.github.com/positions.json?description=python&location=new+york](https://jobs.github.com/positions.json?description=python&location=new+york)

## Example API QUERY :

[https://jobs.github.com/positions.json?description=ruby&location=Boston](https://jobs.github.com/positions.json?description=ruby&location=Boston)

Sample OUTPUT 

```json
[
    {
        "id": "47328346-e90c-11e8-9429-c09930ae6ec9",
        "type": "Full Time",
        "url": "https://jobs.github.com/positions/47328346-e90c-11e8-9429-c09930ae6ec9",
        "created_at": "Thu Nov 15 19:26:24 UTC 2018",
        "company": "Acadian Asset Management",
        "company_url": "http://acadian-asset.com",
        "location": "Boston, MA",
        "title": "Full Stack Developer & Senior Analyst (Investment Analytics)",
        "description": "<p>Position Overview:\nWe are seeking an experienced Software Engineer to help us design and build Acadian’s advanced browser-based, interactive, analytical platform that helps us better understand, explain, and improve our quantitative investment process. This is a hands-on, full-stack development role that provides growth and learning opportunities. The Software Engineer will utilize and hone a variety of technical skills while gaining and applying quantitative investment knowledge. Our small team is embedded within the investment group, providing the opportunity to see your work in action. Join us to leverage your software development skills and work with world class technology and investment experts.</p>\n<p>Responsibilities:</p>\n<ul>\n<li>Design, build, test, and support multi-tiered distributed, clustered, web-based applications and platforms</li>\n<li>Engineer, design, and build scalable, interactive, responsive, informative, and beautiful data visualization and exploration tools</li>\n<li>Team up with quantitative portfolio managers and researchers to develop and execute process improvement initiatives through software development</li>\n</ul>\n<p>Qualifications:</p>\n<ul>\n<li>Experience building browser-based applications using JavaScript, CSS, and HTML</li>\n<li>Experience programming using a server-side scripting language such as Python (Node, Ruby, Julia, etc.)</li>\n<li>Degree in Computer Science or equivalent knowledge and technical work experience</li>\n<li>Hands on experience running http server such as Apache / NGINX</li>\n<li>Prior investment/financial industry knowledge is not required</li>\n</ul>\n<p>Other technologies we use:</p>\n<ul>\n<li>SQL, NoSQL, MongoDB, Redis</li>\n<li>Numpy, Scipy, Pandas</li>\n<li>D3, AngularJS, Node</li>\n<li>Docker, Slurm, ZeroMQ, AWS</li>\n</ul>\n<p>It is the policy of Acadian Asset Management LLC to provide equal employment opportunity to all qualified persons without regard to race, creed, color, sex, age, national origin, marital status, veteran status, citizenship status, disability, or sexual orientation.</p>\n",
        "how_to_apply": "<p><a href=\"https://www.acadian-asset.com/careers\">https://www.acadian-asset.com/careers</a></p>\n",
        "company_logo": "https://jobs.github.com/rails/active_storage/blobs/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaHBBdTlXIiwiZXhwIjpudWxsLCJwdXIiOiJibG9iX2lkIn19--703f54fc6dc8eda27790b08f4867a4593f252f09/e875225d-b3cc-454b-9e2f-a7e80cdb65fa"
    }
]

```

Pagination
The API also supports pagination. /positions.json, for example, will only return 50 positions at a time. You can paginate results by adding a page parameter to your queries.

Pagination starts by default at 0.

Examples :

[https://jobs.github.com/positions.json?description=ruby&page=1](https://jobs.github.com/positions.json?description=ruby&page=1)

[https://jobs.github.com/positions.json?page=1&search=code](https://jobs.github.com/positions.json?page=1&search=code)