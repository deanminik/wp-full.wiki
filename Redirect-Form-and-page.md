## Redirect form 
```
//form 
jQuery(document).ready(function () {
		if (jQuery(".row-form")) {
			document.addEventListener('wpcf7mailsent', function (event) {
				setTimeout(function () {
					location.reload();
				}, 10000);
			}, false);
		}
	});
// end form 
```
## Redirect thank page  
```
var thanks = "https://www.westcoastrealtycr.com/thanks/"
var pageURL = $(location).attr("href");
if (pageURL == thanks) {
	console.log("thanks page")
    setTimeout(function () {
      window.location = "https://www.westcoastrealtycr.com";
    }, 10000);
  }

```
## Redirect after 404 

This code uses the XMLHttpRequest() object to send an HTTP request to the current URL, and checks the status code of the response. If the status code is 404 (not found), it redirects the user to the home page using the window.location.href property.

You can add this code to your theme's header.php file and it should work.

Note that this script will make a request to the same page and will work as long as the browser doesn't have the page cached and the user is not navigating through a cached version of the page.
```
<script>
    // Get the URL of the current page
    var currentUrl = window.location.href;

    // Create an HTTP request to check the status of the URL
    var http = new XMLHttpRequest();
    http.open('HEAD', currentUrl);
    http.onreadystatechange = function() {
        if (this.readyState === 4) {
            // Check if the status code is 404 (not found)
            if (this.status === 404) {
                // Add a delay of 5 seconds before redirecting
                setTimeout(function(){
                    // Redirect to the home page
                    window.location.href = '<?php echo home_url(); ?>';
                }, 5000);
            }
        }
    };
    http.send();
</script>
```
