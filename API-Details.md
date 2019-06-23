## API's that were used for the projects are - 

### [GitHub jobs](https://jobs.github.com/api)

The GitHub Jobs API allows us to search, and view jobs with JSON over HTTP.

To get the JSON representation of any search result or job listing, we can append .json to the URL and use on the HTML GitHub Jobs site.

For example, when searching for Python jobs near New York on the site I am taken to this url :

[https://jobs.github.com/positions?description=python&location=new+york](https://jobs.github.com/positions?description=python&location=new+york)

To get the JSON representation of those jobs we just use positions.json :

[https://jobs.github.com/positions.json](https://jobs.github.com/positions.json)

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

### [Company details API](https://www.fullcontact.com/developer/company-api/)


 Use the company method with a domain as the lookup parameter to find information about a specific company by domain. You must also include the apiKey parameter in the query. This endpoint supports GET requests only.

Authentication
All requests to all endpoints require you to specify your unique API key. The API Key is assigned to you by FullContact and is used to identify and authorize each request. Your API key should be kept private, and should never be displayed publicly.

The primary and recommended method for authenticating with FullContact is to specify the API key in the HTTP request header using an extended header field with the name X-FullContact-APIKey.

Sample OUTPUT 
```json
{
    "status" : 200,
    "requestId" : "9ffd07d9-2ef9-4fd6-994a-228472a5be6f",
    "category" : [ {
    "name" : "Other",
    "code" : "OTHER"
    } ],
    "logo" : "https://d2ojpxxtu63wzl.cloudfront.net/static/e9f3aeb8965684906efa7ae514988ffb_0837a93ef09a70f8b9ff73efac18176225fd0b9cb8bf84a60c5926701b4c5033",
    "website" : "https://www.fullcontact.com",
    "languageLocale" : "en",
    "industries": [ {
    "type": "SIC",
    "name": "Computer Peripheral Equipment, Nec",
    "code": "3577"
    },
    ...],
    "organization" : {
    "name" : "FullContact Inc.",
    "approxEmployees" : 50,
    "founded" : "2010",
    "overview" : "Solving the world's contact information problem!",
    "contactInfo" : {
        "emailAddresses" : [ {
        "value" : "support@fullcontact.com",
        "label" : "support"
        }, {
        "value" : "team@fullcontact.com",
        "label" : "sales"
        } ],
        "phoneNumbers" : [ {
        "number" : "+1 (888) 330-6943",
        "label" : "other"
        } ],
        "addresses" : [ {
        "addressLine1" : "1200 17th Street",
        "locality" : "Denver",
        "region" : {
            "name" : "Colorado",
            "code" : "CO"
        },
        "country" : {
            "name" : "United States",
            "code" : "US"
        },
        "postalCode" : "80202",
        "label" : "work"
        } ]
    },
    "links" : [ {
        "url" : "https://www.fullcontact.com/developer",
        "label" : "other"
    }, {
        "url" : "https://fullcontact.com/blog",
        "label" : "blog"
    },
    ... ],
    "images" : [ {
        "url" : "https://d2ojpxxtu63wzl.cloudfront.net/static/edaa53d9a080aea37ddfb85d775620a9_98a2d7beef6a5b4a53f43da4dd1a90bda21dc18f755394fdbf9b6cf3283853a0",
        "label" : "twitter"
    }, {
        "url" : "https://d2ojpxxtu63wzl.cloudfront.net/static/80885c5e8b570e69bdc55d29aad115cd_a1ce9fb51ea43971d861e452034056d807422a391ac8e27f76ee4a9e803698d1",
        "label" : "googleplus"
    }, {
        "url" : "https://d2ojpxxtu63wzl.cloudfront.net/static/4be5211e4b0129d1c8d41e84f257f343_3d84b3de68d6060243972af12a8ca67c4a595fd86a4419d50bf429e6d778ce2d",
        "label" : "other"
    },
    ... ],
    "keywords" : [ "APIs", "Boulder", "Contact Management", "Denver", "Developer APIs", "Social Media", "Techstars" ]
    },
    "socialProfiles" : [{
    "bio" : "We're solving the world's contact information problem. Get your contacts under control with @FullContactApp & check out @FullContactAPI for our APIs.",
    "followers" : 6277,
    "following" : 1758,
    "typeId" : "twitter",
    "typeName" : "Twitter",
    "url" : "https://twitter.com/FullContactInc",
    "username" : "FullContactInc",
    "id" : "142954090"
    }, {
    "bio" : "FullContact provides a suite of cloud-based contact management solutions for businesses, developers, and individuals.",
    "typeId" : "crunchbasecompany",
    "typeName" : "CrunchBase",
    "url" : "http://www.crunchbase.com/organization/fullcontact",
    "username" : "fullcontact"
    },
    ... ],
    "traffic" : {
    "topCountryRanking" : [ {
        "rank" : 7770,
        "locale" : "us"
    }, {
        "rank" : 11728,
        "locale" : "in"
    }, {
        "rank" : 11388,
        "locale" : "gb"
    } ],
    "ranking" : [ {
        "rank" : 18640,
        "locale" : "global"
    }, {
        "rank" : 7770,
        "locale" : "us"
    } ]
    }
}
```
