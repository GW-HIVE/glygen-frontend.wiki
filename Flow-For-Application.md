## Homepage: On Explore Menu user will have Three option to choose 
              1)Glycan-Search
              2)Protein-Search
              3)Glycoprotein- Search.
### Each Search will page will be invoked using search-init web service. This web form is used to initialize the search fields of the search webpage:
### Search Workflow:
================
User enters search criteria on the search page.
1.JavaScript generates a JSON search query calls search WS.
2.Search WS returns the result list ID
3.Result list ID is passed to the list page
4.Result list ID is passed to list WS together with information about sorting and number of requested results
5.List WS returns requested number of results.
6)In a list webpage, a web service is used to return the list based on a search on the search page. 
From the list page, ID can be clicked for more details about it. This ID is used as part of this web service to retrieve the individual elements.
