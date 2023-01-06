# To load Dashicons for non logged in users

    Open directory {your-website-folder/wp-content/themes/}

    Go into the folder of your active child theme ( if you don't have active child theme, open the folder of your active parent theme )

    Find there functions.php file and add the provided code at the end of it ( make sure, there isn't ?> php closing tag at the end of file. if so, just remove it ):

```
     function ww_load_dashicons(){
         wp_enqueue_style('dashicons');
     }
     add_action('wp_enqueue_scripts', 'ww_load_dashicons');
```

    Save changes. Dashicons will loads on your website for all users.
