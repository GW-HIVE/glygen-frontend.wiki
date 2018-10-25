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
  ```json
  {id: "", user: "9ohs3u6dser0r0s3bhenfgq7jbld8tmd", type: "user", page: "index.html", message: "Enabled Logging"}
  ```
* If the user clicks "**Don't Allow**" then the following is sent to the web service:
  ```json
  {id: "", user: "Anonymous", type: "user", page: "glygen_settings.html", message: "Disabled Logging"}
  ```
The log events for every page are as follows:
### index.html
### glycan_search.html
### protein_search.html
### glycoprotein_search.html
### glycan_list.html
### protein_list.html
### glycoprotein_list.html
### glycan_detail.html
Here the `tracking()` function is not called in the `<body>` tag. Activity is logged in the success or error functions of the js file.
### protein_detail.html
Here the `tracking()` function is not called in the `<body>` tag. Activity is logged in the success or error functions of the js file.
### glycoprotein_detail.html
Here the `tracking()` function is not called in the `<body>` tag. Activity is logged in the success or error functions of the js file.
### quick_search.html
### quick_protein_list.html
### locus_list.html
### protein_orthologus.html
### quick_glycan_list.html
### contact.html
### glygen_settings.html (My GlyGen)
Here the `tracking()` function is not called in the `<body>` tag, instead it's called in a `<script>` tag at the end of the file. This was done because onload call was making some elements of this page to function improperly.
### about.html / resources.html / feedback.html

***

## javascript error logs