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

### Questions [Updated after interview]:

* What kind of application will be served ? Web, mobile or desktop application ?
> This application will designed as a web application

* What is purpose of tagging articles with Wikidata object. In later steps, calculate distance between articles and creating article clusters ? 
> Actually the main functionality of tagging articles with one or more Wikidata object is that linking the article with huge amount of data from outside.

* Which user will be informed about activities?
> Users shall be able to follow articles, tags and authors. Users will be informed according to their interests (follows)
 
* Which activities will be notified to user? (tag follower users etc.)
> About new articles of followed authors or tags, users will be notified.
> <br> Also a following article changes such as adding a Wikidata object will inform the follower users of the article. 


* How many Wikidata object would be associated to a single scientific article ? 
> One or more Wikidata object would be linked to an article. (Maybe a limitation will be needed) 

* Does user could delete a semantic tag added by other user ? 
> Only admin users will have permission to delete tags added by other users

* Does user could delete a semantic tag added by himself ?
> Users shall be able to delete tags or Wikidata object link from article if tags or objects were added by this user. 

* Will be there any admin user and some permission differences between user ?  
> In the application, the admin users shall be exists. 