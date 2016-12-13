# SimpleScraper Reference Documentation #

SimpleScraper is a RESTful API designed to be a micro-service solution for trivial and straightforward web scraping/crawling tasks, in order to avoid coding your own scraper. Various endpoints support grabbing DOM elements by class or id, gathering all page links for scraping, and returning entire DOM content for text-mining etc. Developed using Spring Boot.

Use discretion when crawling or scraping in accordance with terms of use of each site; this API is a tool but is not responsible for illegal or unauthorized use!

## General Information

All responses are returned in JSON, and the object hereafter referred to as ***DomNode*** is used to represent the most relevant aspects of each DOM element returned. A DomNode is considered as an entity classified by it's HTML tag, and a "child" of a DomNode is defined as an HTML tag element nested inside its parent element. All requests returning content are structured as DomNode objects, designed as follows:


