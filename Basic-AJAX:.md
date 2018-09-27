
## 1. GitHub specification 

 https://github.com/GW-HIVE/glygen-backend-api/tree/master/specs

##   2. Test Web API 

           http://tst.api.glygen.org/

##  3. Cross check specification with API data.

1.	Key -values
2.	Format.
          (If there is any missing key values or wrong format or any error on API Please take screenshot of API page and create ticket for Robel or Data Team)

## 4. Configuring AJAX:

        $.ajax({
             dataType: "json",
             url: “init.json"
            timeout: 1000,
            success: displayHomeInitData,
            error: displayFailHomeInitData,

## 5.Ajax consisting of two important function and those are 
     Success : where API data able to see on UI .
     Error: Due to various reason, you are not able see to API data on UI but you will see error message for failure. 


### function displayHomeInitData(jsonResponse) {
    
  alert(JSON.stringify(jsonResponse));
 
    })


Error:


### function displayFailHomeInitData ( ){

 alert(“I am error”);

}













