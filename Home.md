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
  - connect.php - provides the connection information for our database from cPanel
  - getSample.php - demonstrates how to handle a GET request
  - postSample.php - demonstrates how to handle a POST request