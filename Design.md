## RESTful API
### API Design
In order to design the RESTful API it was necessary to consider what the end-user could possibly want and how to effectively service these needs. The best way to do this seemed to be to provide two types of API calls for each model type. One such call returns a specific Celebrity, Crime, or Charge element, and the other returns a list of all Celebrity elements, all Crime elements, or all Charge elements. The returned list does not contain all the information about the given Celebrity, Crime, or Charge, instead it provides identifying information: id and name, as well as a URI to that specific elements API call. The reason being, each data element contains a plethora of attributes and listing all this information when receiving an API request for all the Celebrities, Crimes, or Charges is inefficient. Furthermore, listing all that information simply makes it harder for the end-user to find the specific object they are looking for since they have to sift through additional irrelevant data. On the other hand, we could have provided a even simpler API by having the calls which get all model elements simply return a list of element ids. We rejected this option as we felt that a likely use case of the API would involve listing the names of all the elements in a model, without any additional element information. By including names in element abbreviations, the user is able to construct such a list without querying every element's API call to get it's name. Additionally, we included the URI of the single element's API call, so that users need not manually construct URIs from element ids. As an example use of the API, suppose someone wanted to find all the information on Carlos Irwin Estévez (Charlie Sheen). First, one would ask for all the Celebrities. Then, identify the 'id' attribute of Charlie Sheen and, finally, make an API request for that specific element either by constructing the element's API endpoint from the 'id', or by querying the provided URI. The following are all the API endpoints (which should be appended to the main website URI when making a get request); note that {id} is the integer id of the model element in question. 

### API Endpoints
|Endpoint           |Return type|
|-------------------|-----------|
|/api/celebrity     |JSON List  |
|/api/celebrity/{id}|JSON Object|
|/api/crime         |JSON List  |       
|/api/crime/{id}    |JSON Object|
|/api/charge        |JSON List  |
|/api/charge/{id}   |JSON Object|

### Examples
Celebrity Collection `/api/celebrity`

       [{
          "uri": "http://23.253.252.30/api/celebrity/1", "name": "John Smith", "id": 1
        }, {
          "uri": "http://23.253.252.30/api/celebrity/1", "name": "Jane Doe", "id": 2
        }]

Celebrity `/api/celebrity/{id}`

       {
            "aliases":
            [{
                "alias": "Jimmy John", "id": 1
            }, {
                "alias": "J", "id": 2
            }],
            "birthday": "10-20-2003",
            "charges":
            [{
                "id": 1, "uri": "http://23.253.252.30/api/charge/1"
            }, {
                "id": 2, "uri": "http://23.253.252.30/api/charge/2"
            }],
            "crimes":
            [{
                "id": 1, "name": "Rhymin",
                "uri": "http://23.253.252.30/api/crime/1"
            }, {
                "id": 3, "name": "Stealin",
                "uri": "http://23.253.252.30/api/crime/3"
            }],
            "description": "Description that may contain markup<br />.",
            "id": 1,
            "imdb_url": "http://www.imdb.com/name/nm0123456/",
            "name": "John Smith",
            "picture_url": "http://some.domain/resource",
            "twitter_handle": "@JSmith",
            "wiki_url": "http://en.wikipedia.org/wiki/JohnSmith"
        }

Crime Collection `/api/crime`

       [{
            "uri": "http://23.253.252.30/api/crime/1", "name": "Rhymin", "id": 1
        }, {
            "uri": "http://23.253.252.30/api/crime/2", "name": "Cheatin", "id": 2
        }, {
            "uri": "http://23.253.252.30/api/crime/3", "name": "Stealin", "id": 3
        }]

Crime `/api/crime/{id}`

       {    
            "celebrities":
            [{
                "id": 1, "name": "John Smith", "uri": "http://23.253.252.30/api/celebrity/1"
            }, {
                "id": 2, "name": "Jane Doe", "uri": "http://23.253.252.30/api/celebrity/2"
            }],
            "charges":
            [{
                "id": 1, "uri": "http://23.253.252.30/api/charge/1"
            }, {
                "id": 2, "uri": "http://23.253.252.30/api/charge/2"
            }],
            "description": "Rhymin in the face of the law.",
            "id": 1,
            "name": "Rhymin",
            "wiki_url": "http://en.wikipedia.org/wiki/Rhymin"
        }

Charge Collection `/api/charge`

       [{
            "uri": "http://23.253.252.30/api/charge/1", "id": 1
        }, {
            "uri": "http://23.253.252.30/api/charge/2", "id": 2
        }]

Charge `/api/charge/{id}`

       {    
            "attorney": "Name or Null",
            "celebrity":
            {
                "id": 1, "name": "John Smith", "uri": "http://23.253.252.30/api/celebrity/1"
            },
            "classification": "Class A Misdemeanor",
            "crime":
            {
                "id": 1, "name": "Rhymin", "uri": "http://23.253.252.30/api/crime/1"
            },
            "date": "10-20-2003",
            "description": "Actor John Smith was found Rhymin in the early morning.",
            "location": "Austin, Texas"
        }

## Models (built with PostgreSQL DB)
The three pillars of the website are Celebrities, Crimes, and Charges; for each pillar there is a flask model. An instance of the Celebrity model, unsurprisingly, corresponds to a specific celebrity. A Crime instance is a type of crime. Lastly, a Charge is little more than a tuple containing a celebrity and a crime, and corresponds to a specific instance of the celebrity in question being charged with performing the crime in question. In addition to these models corresponding to the three pillars, there is another model: CelebrityAlias. This model is quite simple, containing a celebrity and a string alias; it is not discussed in detail. The following UML diagram shows the relationships between the models. The CrimeDescription table is extraneous and not in use.

![Models](https://raw.githubusercontent.com/plberg/cs373-idb/master/uml.jpg)

Additionally, below are the three main models in a form very similar to their SQLAlchemy definitions. There are some things worth noting which are not evident from the UML diagram. First, id is a unique identifier which is created automatically at instantiation. Also, the only required fields in Celebrity and Crime are the name fields, and the only required fields in Charge are celebrity and crime. Any interesting use of the models will instantiate most of the optional fields, but leaving them out makes design and testing easier. Finally, the relationship fields are implicit in the UML diagram, but explicit in the definitions.  These are not actually data held in the instances, but are database queries which are resolved dynamically. Thus they can only be called after all instances are added to the database. Note that the only relationships fields that are actually required to make the system work are Charge’s celebrity and crime fields. All other relationships could have been obtained by explicitly querying the database tables associated with the models, but the field notation is easier to use.

### Crime
The following attributes reflect the essential information regarding a general crime. The relations link a general crime to an actual, specific charge including the celebrity involved. In order to provide more in-depth information regarding a crime, and to avoid the possibility of the description length being limited by the database, a Wikipedia URL concerning the given crime.
  * id : integer (primary key, unique)
  * name : string
  * wiki_url : string (optional)
  * description : string (optional)
  * celebrities : relationship (Celebrity, though Charge)
  * charges : relationship (Charge)

### Celebrity
The following attributes represent all the relevant information about a given celebrity. The name, alias(es), and picture all serve to help identify the celebrity in question. The Wikipedia URL is provided in order to provide a source of in-depth information as opposed to the brief overview supplied by the description. The IMDB URL is there to supplement the Wikipedia URL with more information regarding celebrities' involvement in motion pictures. Finally, the crime and charge relations list all the crimes that the celebrity has been charged with.
  * id : integer (primary key, unique)
  * name : string
  * description : string (optional)
  * twitter_handle : string (optional)
  * birthday : datetime (optional)
  * wiki_url : string (optional)
  * imdb_url : string (optional)
  * picture_url : string (optional)
  * aliases : relationship (CelebrityAlias)
  * crimes : relationship (Crime, through Charge)
  * charges : relationship (Charge)

### Charge
A Charge is the relation that connects a specific celebrity to a specific crime. In order to uniquely identify a charge, the date and location of the crime are provided. Furthermore, the classification of the crime and the attorney associated with the given charge aid in the unique identification of the criminal charge in question.
  * id : integer (primary key, unique)
  * date : datetime (optional)
  * location : string (optional)
  * description : string (optional)
  * attorney : string (optional)
  * classification : string (optional)
  * celebrity_id : integer (foreign key, Celebrity.id)
  * crime_id : integer (foreign key, Crime.id)
  * crime : relationship (Crime)
  * celebrity : relationship (Celebrity)

## Source Code
* api.py: Contains all route definitions annd json response generations that re required by the api.
* app.py: Contains the flask app definition and configurations.
* initialize_db.py: Containt the entirety of the database as a combination of raw data and defined SQLAlchemy models. Used to update the database. This is inelegant, however very useful for our small data size and quick data and model turn around.
* tests.py: Contains all tests, which are discussed in detail later in this report.
* test_app.py: Contains the server app that has an API which runs the unit tests and returns their results.
* test_run.py: Analogous to run.py, but for the test dev server.
* test_uwsgi.sh: ~~Used for management of the uWSGI application that runs the test server. ./test_uwsgi.sh start will start the application and ./test_uwsgi.sh stop will stop the application.~~ DEPRICATED
* models.py: Contains detailed definitions of our three content pillars and four database tables.
* views.py: Eqivilant to api.py, except for routing the webpages and http responses.
* filters.py: Contains filter functions that are passed in to the jinja template evaluations. Use this to pass functions to templates.
* run.py: Runs the development server. Also used by uWSGI to define and import the application.
* server.sh: Used for management of both the nginx and uwsgi servers. Manages nginx configuration and ensures nginx has the most recent configuration loaded. Manages log and pid files for both test and prod uwsgi applications. Use 'sudo ./server.sh [ start | stop | restart ]' to start, stop, or restart the entire application.
* uwsgi.sh: ~~Used for mangement of the uWSGI application. ./uwsgi.sh start will start the application and ./uwsgi.stop will elegantly kill it.~~ DEPRICATED

## Search

To implement a search feature, we made use of the sqlalchemy-searchable module and TSVectors. For every model that we want to be indexed for search, we define an additional column as a TSVector, consisting of the names of every text column that we want indexed. We also must add a line in the init_db script to initialize the metadata for each table.

From there, the client sends both a search query string and a string identifying a table. We map the table string to a table, search vector, and transform method (and in the case of Celebrities, we join with CelebrityAlias to search aliases as well). From there, we use the sqlalchemy-searchable module to perform an intelligent search, with stop words and word stemming built in to the query. We also split the query by words, and join with "or" to perform a second query where the terms are or'ed together. We then strip the and query results from the or query results and concatenate the or results to the and results. This is then rendered to the client as the final search.

The transform functions define a name, url, and description for each search term, where the descriptions are generated as follows:  

 - We join every data member that was included in the search vectors together by spaces.  
 - Using regular expressions, we wrap every instance of the individual search terms in <mark> tags, to highlight them on the rendered html.  
 - Using more regular expressions, we truncate twenty characters on either side of the highlighted terms. 
 
This is slightly insufficient, as sqlalchemy-searchable does a far far more intelligent search than just string matching, so some terms that may have matched in the database search are not highlighted in the rendered html, though this is  minor issue

## Exercising SWETarts API

The manner in which we implemented the the exercising of the another group's API was to make a separate web page that pulled its information from that group's API. Using the API was fairly straight forward albeit slow at times due to the large amount of data that the API supplied. At first, the web page we implemented displayed too much data and was practically impossible to maneuver through. In order to solve this problem, we implemented a list with a drop down option. Upon clicking on a Superhero's name, the link drop downs and displays various tidbits of information about the given Superhero. 

There were several pros and cons that are involved with using this given API. One of the pros of using the API was that it provides a simple interface between the underlying database and the data it contains. This meant that we did not have to know anything about the implementation of the underlying database and were able to query with a simple RESTful API Get call. One of the biggest cons related to using this specific API was the choice of implementation. It was simple to get a condensed list of all the data in a given pillar of content, however, upon querying for a specific data object within a pillar of content, the data that was returned was enormous. This resulted in the API web page to load rather slowly since it was pulling a lot of data from a third party endpoint. Overall, the API exercise page was implemented rather smoothly.

## Configurations
Our nginx configuration has been simplified and included in our repo. Routing is defined locally in nginx.conf (which is copied to /etc/nginx/sites-enabled/default by server.sh) and strictly routes any http requests made to the server directly to our uWSGI applications via the following rules:
* /api/tests maps to 127.0.0.1:5050
* /tests/stats maps to 127.0.0.1:5051
* /stats maps to 127.0.0.1:5001
* everything else maps to 127.0.0.1:5000
This is not flexible as nginx will only find the servers in those locations, and the correct way to do this would be to tell uWSGI to write a socket file somewhere and change the nginx configuration to point to that file instead of the string literal. We had issues getting uWSGI to run correctly with the socket file configuration, but this is a planned improvement. All changes to the nginx configuration should be made to the local nginx.conf file and when the nginx configuration file is edited, use the command 'sudo ./server.sh restart' to reload nginx with the updated configurations.

Our uWSGI configuration is very simple and has been streamlined for server management. The entirety of the configuration is handled by server.sh. When running the start command, it initializes the application via nohup with the following flags:
* socket: Defines what ip address and port the application is listening on.
* wsgi-file: Defines the location of the python file which has the flask application imported globally (in our case, run.py).
* master: Sets up a master/worker configuration.
* processes: Sets up 4 worker processes.
* thread: Sets up two threads for those workers.
* callable: The name of the flask application as defined in the wsgi-file
* pidfile: Declares a file to overwrite with the pid of the master uWSGI process.

When server.sh is run with the stop command, it reads the defined pidfile and sends a SIGINT signal to the process there, which causes the master process to shutdown all worker processes then shut itself down. The script starts the server via the nohup program, to keep it running after logout, however this is not the recommended method of keeping a uWSGI application running. This should eventually be migrated over to uWSGI-Emperor to manage startup and maintenance of the uWSGI application. We opted to use nohup for simplicity sake.

server.sh can also be called with the restart option, which merely calls ./server.sh stop the ./server.sh start with a second pause in between to let the previously held sockets get re-allocated.

~~Our postgres configuration is particularly inelegant solution that was decided upon to reduce development overhead. We have two postgres users, postgres and parker. Parker is the actual owner of the celebs database, however the account goes mostly untouched. All processes intending to touch the server must be run as the postgres user. I repeat, you must ‘su postgres’ (password cs373) then execute commands like ‘python3 initialize_db.py’, ‘python3 run.py -p 5050’, or ‘./uwsgi.sh start’, otherwise the process will not have adequate permissions to read from the database.~~

Our postgres configuration has been revamped, and now all users should have access to both the prod and test databases. The prod database is celebsdb and the test database is testsdb. When a new user is created, please follow the instructions in the README on database configuration to create the user in postgres and give them permissions.

## Technologies Used

### Flask
A python framework for building websites. Flask also contains other useful frameworks like jinja and SQLAlchemy. An instance of the Flask application contains all logic necessary to run the server, http routing to functions, static file routing, and http responses. This server can be run directly,, this is used as the development server.

### SQLAlchemy
An object relational mapper and database wrapper. In the running flask application the models are reified as python objects. We also wish to hold the model instances in a database for persistent storage and for speed and ease of manipulation. A possible implementation would define the python class for each model separately from the database schema for each model, as well as a mechanism for mapping between these  model representations. SQLalchemy lets us define both the class and schema simultaneously and performs the mapping automatically.

### PostgreSQL
A relational database management system. This is used to hold the model instances which are dynamically injected into the web pages.

### Jinja
A template system for injecting values computed from python code into html pages.    

### Bootstrap
A css library which provides the look and feel of the website.

### APIary
This is not actually a part of the running system. It provides a way to design the API interface before working on the implementation, and hosts nicely formatted documentation of the API.

### uWSGI
The protocol in which our flask application serves local urls (127.0.0.1:5000). Most uWSGI setup is performed and handled by the flask application behind the scenes, however when running the application directly through uWSGI instead of python, certain configurations need to be supplied.

### nginx
The server routing software that listens on port 80 for HTTP requests and forwards them to our custom defined server directive, our uWSGI application. This allows serving our server through external urls like celebrapsheet.tk 