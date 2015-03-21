# A Brief Overview

## Separation of Concerns

Unlike other PHP apps, that embed the HTML/CSS within the PHP scripts, we are going to be placing a separate layer between the HTML/CSS front-end and the PHP back-end with a data-binding JS framework called [KnockoutJS](http://knockoutjs.com/).  

We also do not want unnecessary code repetition. So we are utilizing PHP to serve up parts of our web page view that remain the same, such as the navigation bar and the footer for instance.

## Overall Folder Structure

- index.php - our homepage
- layout  
  - header.php - the navbar / header items of the html - links stylesheets and scripts (although scripts should be at the bottom in the footer for faster loading)
  - footer.php - finishes off the body and html tag, eventually, we'll move the script links down here to encourage faster loading
- js
  - app.js - the so-called Knockout ViewModel we are using, this enables the data-binding with the Document Object Model (which is the HTML structures/tags we're using in index.php)
  - jquery.js - jQuery - a better version of Javascript - allows us to interact with DOM elements
  - knockout.js - KnockoutJS - the js for the overall library we are using for our viewmodel
- php
  - connect.php - provides the connection information for our database from cPanel, always will be included in our other php functions
  - getSample.php - demonstrates how to handle a GET request
  - postSample.php - demonstrates how to handle a POST request

We should always try to have our php functions in a separate folder, because we want our PHP functions to try not to have any HTML embedding. We simply just want to use our PHP functions solely to receive data from the database to pass to the front-end.  

Our layout folder will always have a header and a footer - those remain constant so that we can include them on index.php or about.php. Don't be fooled. Even though index.php has a php extension, we still want to only have pure HTML in index.php or any other .php files that are not within the php folder. They only have the php extension so that they can do an `include header.php` and an `include footer.php`. So when you're designing your pages, try to incorporate data-binding as much as possible within your HTML so that we don't have to embed actual PHP code. It's just easier to understand that way.  

Of course, here I just added all of the frameworks/libraries we needed in the js folder, but in general, I've installed all of those through bower on the actual project. So those dependencies should be covered.

## Back-end PHP

The file connect.php is the php file that all of our php functions will connect to. It's important to always do a `include_once 'connect.php'` at the top of all of your php files. It will give you a connection to our database server.  

From there, within your own php files, you can select the database (in this case, we will just have one) and then do a `mysql_query`. `sprintf(SQL Query)` is a safe way to prep the query statement for data retrieval/insertion. If you look at the postSample.php, you can actually use C-string-like value replacements for strings or ints should you pass in values you want to plug into your queries from the Javascript.    

### getSample.php

After querying, the main thing to notice is the while loop. I create an empty array that can then be dynamically sized. mysql_fetch_array fetches one row from the SQL result at a time until it's null and there's nothing to fetch. We can then add that to a row in our array. Always do that every time because the result returned from the query is not always compatible to be sent back the front-end/data-binding layer as JSON. Always do the following statement to send the data received from SQL as JSON. 

```php
echo json_encode($resultArray)
```  

### postSample.php

We can use `$_POST['attributeName']` to get the value that we passed in from our AJAX requests so that we can then execute our Update / Insert / Delete queries. You can also do this for Select queries too. It's just a way to pass custom parameters from the front-end to the back-end.  

I forgot to do this on getSample.php, but it's good practice to close your connection after you've used it.  

We always do a `if(!$query)` error check. It's good practice and it can be propagated back to the AJAX request so that we can notify the user if something went wrong.  

## Data-binding KnockoutJS

I highly recommend the tutorials that the website for Knockout provides. They were super helpful for me to understand just how Knockout could bridge the gap between front-end and back-end in terms of data display.  

The main function of Knockout is to data-bind. What this means is that if a user were to change a value that they typed in a text box for instance or if we wanted instantaneous UI updates of new data we just received from the database, this can all be done almost asynchronously or instantaneously with Knockout.  

Knockout uses a modified format of Model-View-Controller that they lovingly dub Model-View-View-Model. Model indicates our data layer. So for our purposes, Model is our php functions that return back some kind of data. View indicates our HTML/CSS front-end layer, what the user sees. This is index.php. View-Model is app.js, which is primarily Knockout functions and everything of that sort. So let's dive in deeper.  

