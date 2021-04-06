## Project Description: 

Scientific document search is an activity that may be struggled because of several problems. One of most common problem is that same concept or phenomenon could could be decribed in different ways of natural language. Each community or author might have their own terminology. Also, inrevelant result might be listed according to keywords. This application aims to provide an contrubition to scientific document search activity with semantic tags which are associated to Wikidata URLs, and return more useable and meaningful results to search queries.

### Entrez Programming Utilities (E-utilities)

The Entrez E-utilities provide the public APIs to access all Entrez databases including PubMed, PMC, Gene, Nuccore and Protein. In the scope of our project, we need to access and fetch several information from PubMed database. The Entrez E-utilities API is very approriate tool to useage for our purpose. 

### This application should provides the several functionalities;

* User shall sign-in to application
* User shall login to application
* User shall search scientific document from PubMed which is medical scientific doument repository.
* User shall tag scientific documents with custom tags
* User shall tag scientific documents with with semantic tags that are associated to Wikidata URLs (eg:https://www.wikidata.org/wiki/Q389735).
* User shall access to Wikidata source of search results
* User shall view the title of the document retrieved from PubMed according to search criteria.
* User shall view the abstract of the document retrieved from PubMed according to search criteria.
* User shall view the authors of the document retrieved from PubMed according to search criteria.
* User shall view the keywords of the document retrieved from PubMed according to search criteria.
* The application should perform filtering activity for multi word tag searchs. (left amygdala example)
* The application should fetch title, abstract, authors and keywords of articles with using Entrez public APIs.

### Questions:

* What kind of application will be served ? Web, mobile or desktop application ?
* What is purpose of tagging articles with Wikidata object. In later steps, calculate distance between articles and creating article clusters ? 
* Which user will be informed about activities? 
* Which activities will be notified to user? (tag follower users etc.)
* How many Wikidata object would be associated to a single scientific article ? 
* Does user could delete a semantic tag added by other user ? 
* Does user could delete a semantic tag added by himself ?
* Will be there any admin user and some permission differences between user ?  
