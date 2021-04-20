# Scenario 1: Search Articles

### User: Any user (normal or admin privileges)

### Role: Bob is a medical researcher who mainly focusing on mental diseases.

### Pre-conditions: 

* Bob should be logged in with valid username and password pair. 
* Home page should be loaded.

### Scenario:

* Bob writes "alzheimer" to search field.
* Then he clicks the search button.
* The list of result articles will be shown in the page
* Bob clicks an article title which is listed in result of the search
* When click the article, Bob will be redirected the page of article which includes detailed information.

### Acceptance Criteria:

* The results shown have to related to searching criterias.
* All articles shown in result should have its own details page.
* In the result list, the title of the article, authors, publish year, tags and Wikidata object tag should be shown.

# Scenario 2: Tagging Articles

### User: Any user (normal or admin privileges)

### Role: Alice is a neuroscientist who also mainly focusing on mental diseases.

### Pre-conditions: 

* Alice should be logged in with valid username and password pair. 
* Alice should be in a detail page of an article.
* Alice reads the details of article, and she notice that the article is related to a tag.
* In the detail page of article, "tag article" button should be visible.

### Scenario:

* When Alice clicks the "tag article" button, the tagging pop-up is shown.
* She could select a already defined tags or create a new tag.
* She creates a new tag buttonç
* In the tagging screen, she enters tag name, description of tag (optional), and a Wikidata object URL (optional).
* After entering desired areas, she clicks save tagging button.

### Acceptance Criteria:

* Article should be tagged after save tagging action.
* All followers of the article should be notified about new tagging action.
* Details page of the article should be updated as showing new tag.

# Scenario 3: Searching With Multiple Words

### User: Any user (normal or admin privileges)

### Role: Ernesto is a senior Spanish medicine student who is working on his graduate thesis.

### Pre-conditions: 

* Ernesto should be logged in with valid username and password pair. 
* Home page should be loaded.

### Scenario:

* Esnesto writes "lung" and "cancer" keywords to search field.
* He selects "combined words search option" to make search with combined key-words.
* Then he clicks the search button.

### Acceptance Criteria:

* The results should be related to "lung cancer", should not about "lung" and "cancer" keywords individually.
* The results shown have to related to searching criterias.
* All articles shown in result should have its own details page.
* In the result list, the title of the article, authors, publish year, tags and Wikidata object tag should be shown.