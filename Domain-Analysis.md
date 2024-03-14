# Web Application Development
* Web application development is the creation of application programs that reside on remote servers and are delivered to the user’s device over the Internet. A web application does not need to be downloaded and is instead accessed through a network. An end user can access a web application through a web browser such as Google Chrome. A majority of web applications can be written in JavaScript, Cascading Style Sheets (CSS), and HTML5.
* Web application development will typically have a short development life-cycle led by a small development team. Frontend development for web applications is accomplished through client-side programming. Cleint refers to a computer application such as a web browser. Client-side programming will typically utilize HTML, CSS and JavaScript. HTML programming will instruct a browser how to display the on-screen content of web pages, while CSS keeps displayed information in the correct format. JavaScript will run JavaScript code on a web page, making some of the content interactive.
* Server-side programming powers the client-side programming and is used to create the scripts that web applications use. Scripts can be written in multiple scripting languages such as Ruby, Java and Python. Server-side scripting will create a custom interface for the end-user and will hide the source code that makes up the interface.
* A database such as MySQL or MongoDB can be used to store data in web application development.

## Links

* Here is a brief look at what is a [web application](https://www.youtube.com/watch?v=lYbATjjjDxM).
* And this is a tutorial for detailed steps for developing a [web application](https://www.youtube.com/watch?v=nu_pCVPKzTk&t=2s).

# Mobile Application Development
* The definition of mobile application development is given as `the process of making software for smartphones, tablets and digital assistants, most commonly for the Android and iOS operating systems` by [IBM](https://www.ibm.com/topics/mobile-application-development).

* If you look to ship the application to multiple mobile platforms (most probably Android and iOS), you might go for an all-native approach and create different codebases for different platforms and use OS-specific APIs and programming languages to build a powerful, performant application (using Swift for iOS app development would be a good example). Or you might want to adopt a write-once-use-anywhere approach to speed up the development process. Apps developed using this approach are called `hybrid apps` and they are usually built using platform independent languages such as JavaScript, HTML, and CSS.
* Mobile app developers usually take advantage of powerful frameworks to increase their workflow. [React Native](https://reactnative.dev), for example, is a popular UI framework.
* The developers should also take into account that mobile devices come in every size and have varying technical specs and ensure that the app is fully-functional (both interactivity and performance-wise) in every possible mobile device.
* The developers must also take into account that mobile devices, although having improved drastically within the years, are still being run on battery with scarce resources. Therefore, mobile applications must be as light as possible, putting as less pressure on the hardware as possible.

# Linked Data and SPARQL Semantic Queries

Aim: Data needs to be accessible and available in a standardised format.

> Linked Data: A set of design principles for publishing structured machine-readable data that allow to link it with other data.

## Four Principles of Linked Data

There are several features of linked data that allow it to interlink with other data. The inventor of the World Wide Web, Tim Berners-Lee, outlined four principles to define them.

### 1. Use URIs as names for things
> URI: Uniform Resource Identifier is a sequence of characters which can give a unique name to virtually anything – digital online content, a real object or an abstract concept.
* URIs allow us to distinguish things and recognize things which are the same.
* URIs must be persistent, permanently assigned to a particular resource.

### 2. Use HTTP URIs so that people can look up those names
> HTTP: A set of rules for transferring data over the internet. It is the basis of communication between web servers and web browsers.

### 3. When someone looks up a URI, provide useful information using the RDF and SPARQL standards
* We need a standard format to represent the data and to use standard query language to find its metadata (information about the data).
> RDF: Resource description framework is a data model currently considered as a standard way to describe data. It defines relationships between data objects using ‘triples’, based on the subject–predicate–object structure which we know from our human language.

<img src="https://data.europa.eu/sites/default/files/img/media/image2.jpg" width=100% />

> SPARQL: A standardised query language to retrieve and manipulate data stored in RDF format.
* With SPARQL, you can search in multiple data sources in one go using SPARQL endpoints.
* The results of SPARQL queries can be returned in multiple formats, including RDF.

### 4. Include links to other URIs to discover more things
* Adding more links between pieces of data allows us to discover relationships, gives data more context and meaning and ultimately allows us to find more information.

Source: [European Data](https://data.europa.eu/en/publications/datastories/linking-data-what-does-it-mean)

## Additional Resources
* A great collection of resources on [Linked Data](https://www.w3.org/wiki/LinkedData) from W3C Wiki.
* MDN Web Docs on [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP).
* Apache Jena's [SPARQL Tutorial](https://jena.apache.org/tutorials/sparql.html).


# Wikidata and Wikidata API Research

Wikidata is a free, collaborative, multilingual, secondary knowledge base, collecting structured data to provide support for Wikipedia, Wikimedia Commons, the other wikis of the Wikimedia movement, and to anyone in the world.

Being much stronger than its simple definition, Wikidata API gives access to all the data in Wikipedia and Wikimedia by simple queries.

### Example GET Request
Modify the url parameter "search" as you wish.

curl 'https://www.wikidata.org/w/api.php?action=wbsearchentities&search=rabbits&format=json&language=en&uselang=en&type=item&limit=20'

Paste the response to this [Online JSON Parser](http://json.parser.online.fr/)

Even though it can be tuned, below are the most useful url parameters. 

* search : The text to search for
* type : Type of entity to search for - item (default), property etc.
* limit : Number of entities to fetch
* continue : Offset to search from (useful for paginating the response)

You can give it a try by just copying and modifying what you would like to search and examine the response.


### SPARQL

It also has an API called Sparql.

In very simple terms, one writes a query which is similar to an SQL query, specify some constraints and receives the results accordingly. Using [Wikidata Query Service](https://query.wikidata.org/), it is also possible to visualize the result in a location-based manner on the map. 

Resources to delve deeper into Sparql:
* [Official Video Tutorial](https://www.youtube.com/watch?v=kJph4q0Im98&ab_channel=WikimediaFoundation)
* [Official Documentation](https://wikidata.org/wiki/Wikidata:SPARQL_tutorial)

Note that you can find code versions of your Sparql queries in several programming languages like Python, Java, Javascript and so forth by clicking </>Code button in Wikidata Query Service after making a successful query.

### Responsibility Assignment Matrix(RAM) Research


**What is a Responsibility Assignment Matrix?**

The most important resource in a project coordination is human, so we need to maintain our labor correctly and make everything clear in project management. It is very important everyone to know what they are doing and what they are not doing. Here Responsibility Assignment Matrix comes in. It is a powerful tool in project management.



<img width="545" alt="ram-template" src="https://github.com/bounswe/bounswe2024group6/assets/57640531/e990f50e-088b-4a16-9c02-9d8546b7d718">

Here you can see a Responsibility Assignment Matrix Example (Source: [StakeHolderMap](https://www.stakeholdermap.com/project-templates/responsibility-assignment-template.html))
` `  
` `  

Responsiblity Assignment Matrices are also known as RACI Matrix. Here RACI is the abbreviation of Responsible, Accountable, Consulted, Informed. It is basically used to clarify that who is working which part of the project in teams doing a whole task in distributed parts. Here it is very important to clearly express the borders of the subtasks.

* **R - Responsible:** Responsible is the person or multiple persons who are in charge of execution of the task.
* **A - Accountable:** Accountable is the authority who finally checks, controls and approves the task. It is recommended having a unique accountable for every single task.
* **C - Consulted:** Consulted is the agent who is asked for opinions and progress of the task is discussed with.
* **I - Informed:** Informed is the group who is informed about the whole process of the given task.

Above given distribution is of course not the single method to do it. There are numerous versions of doing this but this is the commonly used one. PARIS notation is one of those. To exemplify: P - Perform, A - Accountable, C - Control, S - Suggest, I - Informed.

It should be created in the beginning of project, not in the middle or not in the end.

### Steps of creating Responsibility Assignment Matrix:

1. Identify the team members that are going to work on the project.
2. Identify the deliverables and define their borders extensively.
3. Meet the team members and discuss who can assume responsibility on which tasks.
4. Create Responsibility Assignment Matrix and share with team members.

Note That: There are online tools and websites that are helpful creating those tables.
