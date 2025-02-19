## Redirect form 

```js
//REDIRECT FORM 
document.addEventListener('DOMContentLoaded', function () {
    // GO THANKS PAGE: Listen for the 'wpcf7mailsent' event and redirect after 10 seconds
    document.addEventListener('wpcf7mailsent', function (event) {
      setTimeout(function () {
        window.location.href = window.location.origin + "/gracias/";
      }, 10000);
    });
  });
```
## Redirect thank page  
```js
document.addEventListener('DOMContentLoaded', function () {  
    // GO FROM THANKS PAGE TO HOME: If the current URL is the thanks page, redirect to home after 10 seconds
    var thanksPage = window.location.origin + "/gracias/";
    if (window.location.href === thanksPage) {
      setTimeout(function () {
        window.location.href = window.location.origin;
      }, 10000);
    }
  });

```
## Redirect after 404 

This code uses the XMLHttpRequest() object to send an HTTP request to the current URL, and checks the status code of the response. If the status code is 404 (not found), it redirects the user to the home page using the window.location.href property.

You can add this code to your theme's header.php file and it should work.

Note that this script will make a request to the same page and will work as long as the browser doesn't have the page cached and the user is not navigating through a cached version of the page.


```js
// GO FROM 404 TO HOME: Check if the current page returns a 404 status and redirect to home after 10 seconds
/***Add this code before the </body> close tag in your 404.php file in your betheme or another theme. Also, wrap the code with <script> tag***/
(function () {
    var currentUrl = window.location.href;
    var xhr = new XMLHttpRequest();
    xhr.open('HEAD', currentUrl);
    xhr.onreadystatechange = function () {
        if (xhr.readyState === XMLHttpRequest.DONE) {
            if (xhr.status === 404) {
                setTimeout(function () {
                    window.location.href = window.location.origin;
                }, 10000);
            }
        }
    };
    xhr.send();
})();
```
