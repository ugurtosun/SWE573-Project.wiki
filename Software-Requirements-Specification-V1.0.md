## Project Description: 

Scientific document search is an activity that may be struggled because of several problems. One of most common problem is that same concept or phenomenon could could be decribed in different ways of natural language. Each community or author might have their own terminology. Also, inrevelant result might be listed according to keywords. This application aims to provide an contrubition to scientific document search activity with semantic tags which are associated to Wikidata URLs, and return more useable and meaningful results to search queries.

### Entrez Programming Utilities (E-utilities)

The Entrez E-utilities provide the public APIs to access all Entrez databases including PubMed, PMC, Gene, Nuccore and Protein. In the scope of our project, we need to access and fetch several information from PubMed database. The Entrez E-utilities API is very approriate tool to useage for our purpose. 

## Glossary

**Activity:** An activity describes user's actions such as searching, tagging, following etc.

**User:** The user is a part of system as a end-user. A user could perform several activities defined in requirements part of document.

**Admin:** The super user having more permissions than normal user. For example even normal user could not edit and delete other users' tags, admin users would have edit or delete others' tags.  

**Article:** A literature belonging a focused area of medicine which will be searched and retrieved from Pubmed.

**Multi keywords:** Multi keywords term is used to describe a search query having more than one keyword. It has separated and combined version. 

**Separated multi keywords:** Separated keywords is used to describe a search query have more than one words, in case of searching activity these words will searching separately in target text. For example "cancer disease" with separated option will search each keyword individually in target text.   

**Combined multi keywords:** Combined keywords is used to describe a search query with multiple keywords. In searching activity these keywords are searching in combined way. For example in "brain tumor" query, the results should not include "brain" and "tumor" words individually, it should be appear as "brain tumor" results.  

**Wikidata object:** Wikidata is a free and open knowledge base that can be read and edited by both humans and machines. Wikidata provides an structured objects as a graph. For example a Wikidata page of "brain" as a organ could be visited with link (https://www.wikidata.org/wiki/Q1073)


## Functional Requirements

### 1. Search

```
1.1 User shall be able to search scientific articles*.

  1.1.1. User shall be able to make simple search with using single or multi keywords*.

  1.1.2. User shall view the title of the articles in result list.

  1.1.3. User shall view the abstract of the articles in result list.

  1.1.4. User shall view the authors of the articles in result list.

  1.1.5. User shall view the tags of the articles in result list.

    1.1.5.1 User shall view the semantic tags tagged to article.

    1.1.5.2 User shall be redirected to Wikidata page* of semantic tag* when he/she clicks the semantic tag.

  1.1.6 User shall be able to make advanced search*

    1.1.6.1 User shall be able to part of article which will include keywords.

    1.1.6.2 User shall be able to list articles within specific date-time range. 

    1.1.6.3 User shall be able to make multi keywords search with separated* or combined* options. 

```

### 2. Articles

```
2.1 Articles shall be retrieved from Pubmed medical scientific documents repository

2.2 Articles shall have a title, abstract, publish information, authors and tags parts.

2.3 User shall be able to visit article detailed homepage.

2.4 Logged user shall be able to tag article.

  2.4.1 User shall be able to tag article with custom tag or semantic tag

  2.4.2 User shall be able to use already defined tags for tagging article

  2.4.3 User shall be able to create new tag

  2.4.4 Tag shall has a tag name. 

  2.4.5 Tag shall has a tag description optionally.

  2.4.6 Tag shall has a link with a Wikidata object optionally

2.5 An article shall be able to be tagged with multiple tags 

2.6 User shall be able to visit Wikidata object page with using Wikidata tag
```

### 3. Activity

```
3.1 User should be able to follow specific articles

3.2 User should be able to follow specific authors

3.3 User should be able to follow specific tags

3.4 User should be able to get notification about changes on following article

3.5 User should be able to get notification about new publications and activities of following authors

3.6 User should be able to get notification about new publications and activities of following tags
```

### 4. Other Functional Requirements

```
4.1 Admin user shall be able to ban a normal user

4.2 Admin user shall be edit and delete a tag created or tagged by other users

4.3 User shall be able to sign up to system with email address
 
```

### 5. Nonfunctional Requirements

```
5.1 Application shall be a web application

5.2 Admin users shall be exist in the system

5.3 Articles should be fetched from Pubmed medical scientific article database

  5.3.1 Articles should be fetched with using The Entrez E-utilities API

5.4 Each search activity should not pass 5 seconds.

5.5 The application shall be in English.
```
