# REPORT

## Wikidata Project

- public domain, database created by both editors and bots
- focuses on structured data that is meaningful for both humans and computers, covers the data from other Wikipedia projects
- uses SPARQL for queries

## SPARQL 

- Pronunced as "sparkle", semantic query language of triples
- Each statement constists of a triple of subject, predicate and  object.
- The entries of the triple are not merely strings, they are so-called URI's , specific URL which in a way define these objects in the correct context and unambigously. 
- For example, https://www.wikidata.org/wiki/Q7842 is the URI for Tokyo university.
- Or in turtle syntax w:Q7842. Wikidata's query builder at  https://query.wikidata.org/ helps a lot in finding these things with its auto-completion functionality.
- Of course, Q42 is reserved for Douglas Adams:)
- Now, the statement "Tokyo University is an instance of university." can be represented as "w:Q7842 wdt:P31 wd:Q3918.", where wdt:P31 means "instance of" and wd:Q3918 means university.
- To query all universities we write (very much like SQL):

		SELECT ?item WHERE {
		  ?item wdt:P31 wd:Q3918.
		  
		}

- Similarly, to get all female nobel peace prize winners (with human readable names also included): 

		SELECT ?Nobel_Peace_Prize ?Nobel_Peace_PrizeLabel WHERE {
		  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
		  ?Nobel_Peace_Prize wdt:P166 wd:Q35637.
		  ?Nobel_Peace_Prize wdt:P21 wd:Q6581072.
		}

 where for example P21 is for "is  of gender","Q6581072" stands for female.

- It is possible to write more complicated queries very much like standard SQL. There are many interesting examples in wikidata's documentation. 
- The URI's can also refer to other things like images and the query builder is capable of displaying them as a grid. It can also display the results in bubbleburst format.


For more information:

- [Wikidata's own SPARQL tutorial](https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial)
- [An excellent YouTube video on this topic](https://www.youtube.com/watch?v=FvGndkpa4K0)another great SPARQL tutorial)


How can we use it?

- excellent query builder at https://query.wikidata.org/. It also has many useful examples.
- to get information about a specific object, say "University" we can make request like  http://www.wikidata.org/wiki/Special:EntityData/Q3918.json .
- [Here](https://www.wikidata.org/wiki/Wikidata:Data_access) there is a detailed information.
- Url endpoint for queries :https://query.wikidata.org/sparql?query=SPARQL . (To use it, we first have to encode our query with a tool like [this](https://meyerweb.com/eric/tools/dencoder/))
- Visit [here](https://www.mediawiki.org/wiki/Wikidata_query_service/User_Manual#SPARQL_endpoint) for formatting options.
- SPARQLWRAPPER , wikidata library in pypi are some related third party libraries available.

## Similar Projects of Interest

- DBpedia, decentralized linked data database from wikipedia
- semantic MediaWiki, semantic annotations for wikis 
- [ontotext service](https://ontotext.com/technology-solutions/semantic-tagging/) for automatic creation of tags/annotations which uses data from wikidata.

## Where can we use it?

- When adding semantic tags or filling template fields users can perhaps select from suggestions very much like wikidata's query editor. 
- These semantic tags can then be used for more intelligent search functions.
- Although I don't exactly know whether it will be so much useful, we can also use tools like https://angryloki.github.io/wikidata-graph-builder/  provided by wikidata for creating visualisations of tags.



