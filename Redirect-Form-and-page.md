## Redirect form 
```
//form 
 $(".wpcf7-form-control.wpcf7-submit" ).click(function(){
     setTimeout(() => {
      if ( $('.wpcf7-form').attr('data-status') == 'sent' ) {
        window.location = "https://www.westcoastrealtycr.com/thanks/";
  
      }else{
      
      }
     }, 2000);
   
   });
// end form 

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
You can use the status_header() function in WordPress to check the status code of a URL and redirect to the home page if it returns a 404 (not found) status. Here is an example code snippet:
```
function redirect_404() {
    global $wp_query;
    if ( $wp_query->is_404 ) {
        wp_redirect( home_url() );
        exit;
    }
}
add_action( 'template_redirect', 'redirect_404' );
```
