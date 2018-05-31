[GlyGenFlow](https://github.com/GW-HIVE/glygen-frontend/wiki/images/Glygenwebpage_flow.png)

##  Search Workflow:



### The user enters search criteria on the search page.
 1. JavaScript generates a JSON search query calls search WS.
1.  Search WS returns the result list ID
1.  Result list ID is passed to the list page
1.  Result list ID is passed to list WS together with information about sorting and number of requested results
1.  List WS returns requested a number of results.
1.  In a list webpage, a web service is used to return the list based on a search on the search page. 
1.  From the list page, ID can be clicked for more details about it. This ID is used as part of this web service to retrieve the individual elements.
