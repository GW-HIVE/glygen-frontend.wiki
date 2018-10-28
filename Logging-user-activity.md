# User tracking and activity logging

### Overview
To understand errors on our website and to get certain usage statistics, tracking user's activity on the website is a important. Analysis of this user acitivity data also helps in creating individually focused recommendations. Details like page visited, certain navigational click events, errors, etc. are sent to the Web service.

## How it works?
The main processing is handled by the javascript file activity_tracker.js <br/>
It's included in every page of the website and there's a `body onload` call to it's tracking function. This `<body onload="tracking()">` call makes sure that there is always a pop up prompt unless the user has selected a choice and also makes sure the page visits are logged before any user click events.

Now this is a two step process;
1. The user is prompted with a choice of being tracked or not where they are assigned a **user ID**.
2. The **logging** happens in the background.

### Assigning User ID
The user is given a choice whether they want their activity on the website to be tracked or not.
* If the user selects "Allow" then a unique ID is assigned and stored in the localStorage() of the user's browser.
* If the user doesn't make a choice then the user is assigned "Undecided" as the ID.
* Else the user is assigned "Anonymous" as an ID.

This ID is stored in the localStorage of the browser, also referred as the HTML5 Web Storage.

### Logging activity
On various events and interactions (mentioned in detail further below) on the webpage `activityTracker()` function is triggered. <br/>
This function collects the following data and sends to the server over an ajax connection;
* "id": Search list or Detail ID. It's empty if the page being logged doesn't have an ID.
* "user": The user ID assigned
* "type": type of log event ("user" or "error")
* "page": current page path after the domain URL
* "message": This is a message describing a log. It's empty for only page visit logs.

The `type`, `id`, and `message` are sent from the respective events of pages to this function.

## What is being logged?
To start with, every page visit is logged using the `<body onload="tracking()">` call. And any further interaction with the page elements is logged as well.
### Choice given to the user
As explained above a choice in a banner at the top of the page is given to the user for being logged.
* If the user clicks "**Allow**" then the following is sent to the web service: 
  ```javascript
  {id: "", user: "9ohs3u6dser0r0s3bhenfgq7jbld8tmd", type: "user", page: "index.html", message: "Enabled Logging"}
  ```
* If the user clicks "**Don't Allow**" then the following is sent to the web service:
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glygen_settings.html", message: "Disabled Logging"}
  ```
The log events for every page are as follows:
### index.html
#### Home init WS (homepage.js)
  success is not being explicitly logged as homepage visit is already logged by the `onload` page visit call.

  error:
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "index.html", message: err + ": " + errorThrown + ": home_init WS error"}
  ```

#### Try Me Questions (try_me.js)
*  Try me ajax failure
   ```javascript
   {id: "", user: "Anonymous", type: "error", page: "index.html", message: "Try me failure"}
   ```

1. What are the enzymes involved in the biosynthesis of Man5 in human?
   ```javascript
   {id: "G55220VL", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q1 - Man5 BioEnzyme"}
   ```
   error:
   ```javascript
   {id: "G55220VL", user: "Anonymous", type: "error", page: "index.html", message: "Try me - Q1 - Man5 BioEnzyme: no result found"}
   ```

2. Which proteins have been shown to bear a bi-antennary fully sialated N-Glycan and which site is this glycan attached to?
   ```javascript
   {id: "G73866ZM", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q2 - bi-antennary fully sialated N-Glycan"}
   ```
   error:
   ```javascript
   {id: "G73866ZM", user: "Anonymous", type: "error", page: "index.html", message: "Try me - Q2 - bi-antennary fully sialated N-Glycan: no result found"}
   ```

3. Which glycans might have been synthesized in mouse using Mgat1?
   ```javascript
   {id: "", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q3 - glycans in mouse using MGAT1"}
   ```
   no result found on server:
   ```javascript
   {id: "", user: "Anonymous", type: "user", page: "index.html", message: "Try me - Q3 - glycans in mouse using MGAT1: no result found"}
   ```
   error:
   ```javascript
   {id: "", user: "Anonymous", type: "error", page: "index.html", message: "Try me - Q3 - glycans in mouse using MGAT1: "+results.error_code}
   ```

### glycan_search.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glycan_search.html", message: ""}
  ```
#### Simplified Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Performing Simplified Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Simplified Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycan_search.html", message: "Simplified Search: no result found for query={...}"}
   ```
#### Advanced Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Performing Advanced Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycan_search.html", message: "Advanced Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycan_search.html", message: "Advanced Search: no result found for query={...}"}
   ```
(Successful server response is not logged for search pages as they are redirected to the list page.)
### protein_search.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "protein_search.html", message: ""}
  ```
#### Simplified Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Performing Simplified Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Simplified Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "protein_search.html", message: "Simplified Search: no result found for query={...}"}
   ```
#### Advanced Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Performing Advanced Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "protein_search.html", message: "Advanced Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "protein_search.html", message: "Advanced Search: no result found for query={...}"}
   ```
(Successful server response is not logged for search pages as they are redirected to the list page.)
### glycoprotein_search.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "glycoprotein_search.html", message: ""}
  ```
#### Simplified Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Performing Simplified Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Simplified Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycoprotein_search.html", message: "Simplified Search: no result found for query={...}"}
   ```
#### Advanced Search
* Clicking search button
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Performing Advanced Search"}
   ```
* Search error:
  ```javascript
  {id: "", user: "Undecided", type: "error", page: "glycoprotein_search.html", message: "Advanced Search: "+results.error_code + " for query={...}"}
   ```
* No search result found:
  ```javascript
  {id: "", user: "Undecided", type: "user", page: "glycoprotein_search.html", message: "Advanced Search: no result found for query={...}"}
   ```
(Successful server response is not logged for search pages as they are redirected to the list page.)
### All Search pages Ajax errors
* searchInitFailure() in the utility.js file
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "glycan_search.html", message: err + ": " + errorThrown + ": search_init WS error"}
  ```
* ajaxSearchFailure() in the utility.js file
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "protein_search.html", message: err + ": " + errorThrown}
  ```
### glycan_list.html
### protein_list.html
### glycoprotein_list.html
### glycan_detail.html
Here the `tracking()` function is not called in the `<body>` tag. Activity is logged in the success or error functions of the js file.
* success / page visit
  ```javascript
  {id: glytoucan_ac, user: "Anonymous", type: "user", page: "glycan_detail.html", message:"successful response"}
  // example:
  {id: "G17689DH", user: "Anonymous", type: "user", page: "glycan_detail.html", message: "successful response"}
  ```
* error code:
  ```javascript
  {id: glytoucan_ac, user: "Anonymous", type: "error", page: "glycan_detail.html", message: response.error_code}
  ```
* Ajax error:
  ```javascript
  {id: glytoucan_ac, user: "Anonymous", type: "error", page: "glycan_detail.html", message: err + ": " + errorThrown}
  ```

### protein_detail.html
Here the `tracking()` function is not called in the `<body>` tag. Activity is logged in the success or error functions of the js file.
* success / page visit
  ```javascript
  {id: uniprot_canonical_ac, user: "Anonymous", type: "user", page: "protein_detail.html", message:"successful response"}
  ```
* error code:
  ```javascript
  {id: uniprot_canonical_ac, user: "Anonymous", type: "error", page: "protein_detail.html", message: response.error_code}
  ```
* Ajax error:
  ```javascript
  {id: uniprot_canonical_ac, user: "Anonymous", type: "error", page: "protein_detail.html", message: err + ": " + errorThrown}
  ```

### glycoprotein_detail.html
The same as [protein_detail](Logging-user-activity#protein_detail.html) as it calls the same protein_detail.js file. just the page value will be `{..., page: "glycoprotein_detail.html", ...}`

### quick_search.html
### quick_protein_list.html
### locus_list.html
### protein_orthologus.html
### quick_glycan_list.html
### contact.html
* Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "contact.html", message: ""}
  ```
* Success case is not logged.
* Error_code response
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "contact.html", message: "contact form: "+response_messageText}
  ```
* Ajax response error
  ```javascript
  {id: "", user: "Anonymous", type: "error", page: "contact.html", message: err + ": " + errorThrown}
  ```
### download for all list and detail pages
* download success
  ```javascript
  {id: detail_ID/list_ID, user: "Anonymous", type: "user", page: "glycan_detail.html", message: "successful download"}
  ```
* error:
  ```javascript
  {id: detail_ID/list_ID, user: "Anonymous", type: "error", page: "protein_list.html", message: "Download error: "+ error_code_message}
  ```

### glygen_settings.html (My GlyGen)
Here the `tracking()` function is not called in the `<body>` tag, instead it's called in a `<script>` tag at the end of the file. This was done because onload call was making some elements of this page to function improperly.
* The toggle button logs the messages the same as the [choice option in the banner](Logging-user-activity#choice-given-to-the-user)
### about.html / resources.html / feedback.html
Page visit log
  ```javascript
  {id: "", user: "Anonymous", type: "user", page: "about.html", message: ""}
  ```

***

## javascript error logs