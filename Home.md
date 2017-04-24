## SimpleScraper Reference Documentation #

SimpleScraper is a RESTful API designed to be a micro-service solution for trivial and straightforward web scraping/crawling tasks, in order to avoid coding your own scraper. Various endpoints support grabbing DOM elements by class or id, gathering all page links for crawling, and returning entire DOM content for text-mining etc. Developed using Spring Boot.

Use discretion when crawling or scraping in accordance with terms of use of each site; this API is a tool but is not responsible for illegal or unauthorized use!

__Root URL: https://simplescraper.herokuapp.com/__

## General Information

All responses are returned in JSON, and the object hereafter referred to as ***DomNode*** is used to represent the most relevant aspects of each DOM element returned. A DomNode is considered as an entity classified by it's HTML tag, and a "child" of a DomNode is defined as an HTML tag element nested inside its parent element. 

The "tagType" field holds a string value for the HTML tag type. The field "ownText" represents the text string contained within the HTML tags for this DomNode. The "id" and "className" fields are string representations of the CSS __id__ and __class__ selectors, respectively. The field "scriptData" contains a combined string of any `<script></script>` parameters that exist within the DomNode. The field "dataSet" returns a HashMap of any custom HTML5 data attributes in the DomNode. Finally, "children" is an array of DomNode objects, if the parent DomNode object possesses children. All fields with the exception of "tagType" can return `null`.

All requests returning content are structured as DomNode objects, designed as follows:

![JSON example response](https://cloud.githubusercontent.com/assets/17655405/21154469/51054470-c123-11e6-943d-c71fcd4dcf0d.png)


### Encoding

Endpoint requests are only encoded for the portion of the URI that will be scraped/crawled. The encoded portion needs to be double-encoded in UTF-8. 


***Example:***

If the desired endpoint is:

`GET https://simplescraper.herokuapp.com/getFullDomStructure/scrapeURL`

the `scrapeURL` would be constructed as follows, where the `rawUrl` is the URL you wish to scrape:

![URL construction](https://cloud.githubusercontent.com/assets/17655405/21155488/35bfcf24-c127-11e6-9c0f-a04b4abaf126.png)

and the encoded portion would result in:

![encoded URL](https://cloud.githubusercontent.com/assets/17655405/21155587/8aa09f78-c127-11e6-9a5e-1f3ba406379b.png)

The full request would be formatted as:

`GET https://simplescraper.herokuapp.com/getFullDomStructure/https%253A%252F%252Fwww.example.com%252Ftest`  

### Class & Id Encoding:

For CSS classes that include spaces, the space must be encoded _once_ with a `+` character. Classes without a space do not need to be encoded, but they _can_ be encoded *once* if desired. 

CSS id attributes do not need to be encoded, but if desired they can be encoded *once*.
<br>


### Global Errors

A `406` response code indicates that the HTTP headers do not include `Accept: application/json`. This is common when requesting a URL ending with `.html`, `.htm` etc. Endpoint-level errors are described in detail for each endpoint.


#Endpoints

<br>
## /getFullDomStructure/:url

__Description:__ Returns entire available DOM content for specified URL as an array of nested DomNode objects.

__Method:__ GET

__Response Format:__ JSON

__Example Request:__ `GET https://simplescraper.herokuapp.com/getFullDomStructure/https%253A%252F%252Fspring.io%252Fguides%252Fgs%252Fhandling-form-submission%252F`

__Success Response:__


Code: `200`

Content:
![Example response.](https://cloud.githubusercontent.com/assets/17655405/21362972/6afcad24-c69f-11e6-9bd1-508e0c567895.png)
*This is a simplified response; requesting the entire DOM on a modern large-scale web page will return a large JSON.


__Error Response:__


Code: `400 Bad Request` <br>
Content: `{"error" : "MALFORMED URL."}`

OR

Code: `204 No Content` <br>
Content: `{"error" : "DOM STRUCTURE IS MISSING OR OTHERWISE NOT UNDERSTOOD BY THIS API."}`



<br>
## /getDomNodeListByClassStarting/:className/:url

__Description:__ Returns an array of nested DomNode objects for the classname starting with the string `:className`.

__Method:__ GET

__Response Format:__ JSON

__Example Request:__ `GET https://simplescraper.herokuapp.com/getDomNodeListByClassStarting/row-fluid/https%253A%252F%252Fspring.io%252Fguides%252Fgs%252Fhandling-form-submission%252F`

__Success Response:__


Code: `200`

Content:
<br>
![Example response.](https://cloud.githubusercontent.com/assets/17655405/21393406/1ee70f88-c749-11e6-8d58-851d12f17677.png)



__Error Response:__


Code: `400 Bad Request` <br>
Content: `{"error" : "MALFORMED URL."}`

OR

Code: `204 No Content` <br>
Content: `{"error" : "CLASS COULD NOT BE FOUND."}`



<br>
## /getDomNodeById/:id/:url

__Description:__ Returns a DomNode object for a specified `:id` existing within a `:url`, and its children if applicable.

__Method:__ GET

__Response Format:__ JSON

__Example Request:__ `GET https://simplescraper.herokuapp.com/getDomNodeById/sidebar/https%253A%252F%252Fspring.io%252Fguides%252Fgs%252Fhandling-form-submission%252F`

__Success Response:__


Code: `200`

Content:
<br>
![Example response.](https://cloud.githubusercontent.com/assets/17655405/21393879/39eaf216-c74b-11e6-9123-3ebe9953f79d.png)


__Error Response:__


Code: `400 Bad Request` <br>
Content: `{"error" : "MALFORMED URL."}`

OR

Code: `204 No Content` <br>
Content: `{"error" : "ID COULD NOT BE FOUND."}`



<br>
## /getAllPageLinks/:abs/:url

__Description:__ Returns an array of strings for each link on the specified page.

__URL Params:__ :abs = `true` or `false`.

`true`: specifying the absolute parameter as true will format all URLs as absolute path references. (Best for crawling purposes).

`false`: specifying the absolute parameter as false will format all URLs as relative path references.

__Method:__ GET

__Response Format:__ JSON

__Example Request:__ `GET https://simplescraper.herokuapp.com/getAllPageLinks/true/https%253A%252F%252Fspring.io%252Fguides%252Fgs%252Fhandling-form-submission%252F"`

__Success Response:__


Code: `200`

Content:
<br>
![Example response.](https://cloud.githubusercontent.com/assets/17655405/21429887/a043494e-c815-11e6-8031-c562cd796dde.png)


__Error Response:__


Code: `400 Bad Request` <br>
Content: `{"error" : "MALFORMED URL."}`

OR

Code: `204 No Content` <br>
Content: `{"error" : "NO LINKS FOUND. POTENTIALLY CORRUPT DOM STRUCTURE."}`



<br>
## /validUrl/:url

__Description:__ Verifies whether or not a requested `:url` will work with other endpoints within the API.

__Method:__ GET

__Response Format:__ JSON

__Example Request:__ `GET https://simplescraper.herokuapp.com/validUrl/https%253A%252F%252Fspring.io%252Fguides%252Fgs%252Fhandling-form-submission%252F"`

__Success Response:__


Code: `200`

Content: `{"validUrl" : true}`
<br>


__Error Response:__


Code: `200` <br>
Content: `{"validUrl" : false}`

