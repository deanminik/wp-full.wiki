## Add css files 

In terms of performance, using filemtime() to get the last modified time of the CSS file as the version number is better than defining a constant for the version number.

The reason for this is that using filemtime() ensures that the version number changes whenever the CSS file is modified, which allows the browser to cache the file for a longer period of time when it hasn't changed. This can reduce the number of requests and improve website performance.

On the other hand, defining a constant for the version number will always result in the same version number being used, even if the CSS file has been modified. This can cause the browser to unnecessarily fetch the file more frequently, even if it hasn't changed.

Therefore, in terms of performance, it is recommended to use filemtime() to get the last modified time of the CSS file as the version number when enqueuing CSS files in WordPress, like this:

```php
    wp_enqueue_style( 'custom_css', get_theme_file_uri( '/scss/custom.css' ), array(), filemtime( get_theme_file_path( '/scss/custom.css' ) ) );
```

If you are using a Child theme like this: 
```php
 <?php
// Exit if accessed directly
if (!defined('ABSPATH'))
    exit;

// BEGIN ENQUEUE PARENT ACTION
// AUTO GENERATED - Do not modify or remove comment markers above or below:

if (!function_exists('chld_thm_cfg_locale_css')):
    function chld_thm_cfg_locale_css($uri)
    {
        if (empty($uri) && is_rtl() && file_exists(get_template_directory() . '/rtl.css'))
            $uri = get_template_directory_uri() . '/rtl.css';
        return $uri;
    }
endif;
add_filter('locale_stylesheet_uri', 'chld_thm_cfg_locale_css');

if (!function_exists('child_theme_configurator_css')):
    function child_theme_configurator_css()
    {
        wp_enqueue_style('chld_thm_cfg_child', trailingslashit(get_stylesheet_directory_uri()) . 'style.css', array(
            'hello-elementor',
            'hello-elementor',
            'hello-elementor-theme-style',
            'hello-elementor-header-footer'
        ));
    }
endif;
add_action('wp_enqueue_scripts', 'child_theme_configurator_css', 10); 
``` 

Then you can add the code:

```php
wp_enqueue_style( 'custom_css', get_theme_file_uri( '/scss/custom.css' ), array(), filemtime( get_theme_file_path( '/scss/custom.css' ) ) 

``` 
Like this:

```php
<?php
// Exit if accessed directly
if ( !defined( 'ABSPATH' ) ) exit;

// BEGIN ENQUEUE PARENT ACTION
// AUTO GENERATED - Do not modify or remove comment markers above or below:

if ( !function_exists( 'chld_thm_cfg_locale_css' ) ):
    function chld_thm_cfg_locale_css( $uri ){
        if ( empty( $uri ) && is_rtl() && file_exists( get_template_directory() . '/rtl.css' ) )
            $uri = get_template_directory_uri() . '/rtl.css';
        return $uri;
    }
endif;
add_filter( 'locale_stylesheet_uri', 'chld_thm_cfg_locale_css' );

if ( !function_exists( 'child_theme_configurator_css' ) ):
    function child_theme_configurator_css() {
        // Enqueue child theme style.css
        wp_enqueue_style(
            'chld_thm_cfg_child',
            trailingslashit( get_stylesheet_directory_uri() ) . 'style.css',
            array( 'hello-elementor', 'hello-elementor-theme-style', 'hello-elementor-header-footer' )
        );

        // Enqueue custom CSS
        wp_enqueue_style(
            'custom_css',
            get_theme_file_uri('/scss/custom.css'),
            array(), // Add dependencies here if needed
            filemtime(get_theme_file_path('/scss/custom.css')) // Cache-busting by using file modification time
        );
    }
endif;
add_action( 'wp_enqueue_scripts', 'child_theme_configurator_css', 10 );

```
To integrate your existing wp_enqueue_style call with the recommended approach, you simply need to place your existing code inside a function and then hook that function to the wp_enqueue_scripts action. This ensures that WordPress knows when and how to load your custom stylesheet.

## Add JS Files
Add this code into the functions.php file in your theme or child theme

```php
function enqueue_child_theme_scripts() {
    // Define the path to your custom JS file
    $script_path = get_stylesheet_directory() . '/js/custom.js';
    
    // Generate a version number based on the file's last modification time.
    // This ensures browsers load the updated file when changes occur.
    $version = file_exists($script_path) ? filemtime($script_path) : false;
    
    // Enqueue the script
    wp_enqueue_script(
        'child-custom-js', // A unique handle for your script
        get_stylesheet_directory_uri() . '/js/custom.js', // URL to the script
        array('jquery'), // Dependencies (if any), here we depend on jQuery
        $version, // Version number for cache busting
        true // Load in the footer
    );
}
add_action('wp_enqueue_scripts', 'enqueue_child_theme_scripts');
```

### Explanation

#### `get_stylesheet_directory_uri()` vs. `get_template_directory_uri()`
Since you're using a child theme, use `get_stylesheet_directory_uri()` to ensure you're loading the file from your child theme rather than the parent theme.

#### `filemtime()`
This function returns the last modified time of the file. By using this as the version number, your browser will always load the newest version of your file after you make changes.

#### Dependencies and Footer Loading
- **Dependencies:**  
  You can adjust the dependencies array (currently set to `array('jquery')`) if your script depends on other libraries.
- **Footer Loading:**  
  Setting the last parameter to `true` loads the script in the footer, which is often recommended for better performance.

This method is widely used in WordPress development to efficiently manage script loading and ensure that any updates to your JavaScript file are recognized immediately. 


## Add webp images 

### Enable upload for webp image files.
```php
function webp_upload_mimes($existing_mimes) {
    $existing_mimes['webp'] = 'image/webp';
    return $existing_mimes;
}
add_filter('mime_types', 'webp_upload_mimes');
```
### Enable preview / thumbnail for webp image files.

```php
function webp_is_displayable($result, $path) {
    if ($result === false) {
        $displayable_image_types = array( IMAGETYPE_WEBP );
        $info = @getimagesize( $path );
        if (empty($info)) {
            $result = false;
        } elseif (!in_array($info[2], $displayable_image_types)) {
            $result = false;
        } else {
            $result = true;
        }
    }
    return $result;
}
add_filter('file_is_displayable_image', 'webp_is_displayable', 10, 2);
```


## Redirect page with php 

```php
$current_url = home_url($_SERVER['REQUEST_URI']);
if (strpos($current_url, '/soluciones-por-industria/puertos/') == true) {
	header("Location: https://www.matra.co.cr/content/");
	die();
}
```

