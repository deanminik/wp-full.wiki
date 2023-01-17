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