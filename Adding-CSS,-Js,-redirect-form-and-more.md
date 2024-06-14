## Add css files 

In terms of performance, using filemtime() to get the last modified time of the CSS file as the version number is better than defining a constant for the version number.

The reason for this is that using filemtime() ensures that the version number changes whenever the CSS file is modified, which allows the browser to cache the file for a longer period of time when it hasn't changed. This can reduce the number of requests and improve website performance.

On the other hand, defining a constant for the version number will always result in the same version number being used, even if the CSS file has been modified. This can cause the browser to unnecessarily fetch the file more frequently, even if it hasn't changed.

Therefore, in terms of performance, it is recommended to use filemtime() to get the last modified time of the CSS file as the version number when enqueuing CSS files in WordPress, like this:

```
    wp_enqueue_style( 'custom_css', get_theme_file_uri( '/scss/custom.css' ), array(), filemtime( get_theme_file_path( '/scss/custom.css' ) ) );
```

If you are using a Child theme like this: 
```



  

  <form action="/Output/" method="post" onsubmit="FormatInput(); return false;" id="formatform">
  
 
--
  |   |   |   | Welcome to the new PHP Formatter! We've given PHP Formatter a new design as well as a new engine! The new engine features: Blazingly fast, on the fly formatting of all scripts!PHP 4 and PHP 5 supportHandy syntax check functionAbility to create your own coding styles, or to use builtin stylesProper handling of doc comments, and alternative control structures
  |   |   | 123456789101112131415161718192021222324252627282930           <?php// Exit if accessed directlyif (!defined('ABSPATH'))    exit;// BEGIN ENQUEUE PARENT ACTION// AUTO GENERATED - Do not modify or remove comment markers above or below:if (!function_exists('chld_thm_cfg_locale_css')):    function chld_thm_cfg_locale_css($uri)    {        if (empty($uri) && is_rtl() && file_exists(get_template_directory() . '/rtl.css'))            $uri = get_template_directory_uri() . '/rtl.css';        return $uri;    }endif;add_filter('locale_stylesheet_uri', 'chld_thm_cfg_locale_css');if (!function_exists('child_theme_configurator_css')):    function child_theme_configurator_css()    {        wp_enqueue_style('chld_thm_cfg_child', trailingslashit(get_stylesheet_directory_uri()) . 'style.css', array(            'hello-elementor',            'hello-elementor',            'hello-elementor-theme-style',            'hello-elementor-header-footer'        ));    }endif;add_action('wp_enqueue_scripts', 'child_theme_configurator_css', 10);                                                            Formatting took: 227 ms                           PHP Formatter made by Spark Labs         Copyright Gerben van Veenendaal | 123456789101112131415161718192021222324252627282930 | <?php// Exit if accessed directlyif (!defined('ABSPATH'))    exit;// BEGIN ENQUEUE PARENT ACTION// AUTO GENERATED - Do not modify or remove comment markers above or below:if (!function_exists('chld_thm_cfg_locale_css')):    function chld_thm_cfg_locale_css($uri)    {        if (empty($uri) && is_rtl() && file_exists(get_template_directory() . '/rtl.css'))            $uri = get_template_directory_uri() . '/rtl.css';        return $uri;    }endif;add_filter('locale_stylesheet_uri', 'chld_thm_cfg_locale_css');if (!function_exists('child_theme_configurator_css')):    function child_theme_configurator_css()    {        wp_enqueue_style('chld_thm_cfg_child', trailingslashit(get_stylesheet_directory_uri()) . 'style.css', array(            'hello-elementor',            'hello-elementor',            'hello-elementor-theme-style',            'hello-elementor-header-footer'        ));    }endif;add_action('wp_enqueue_scripts', 'child_theme_configurator_css', 10);
123456789101112131415161718192021222324252627282930 | <?php// Exit if accessed directlyif (!defined('ABSPATH'))    exit;// BEGIN ENQUEUE PARENT ACTION// AUTO GENERATED - Do not modify or remove comment markers above or below:if (!function_exists('chld_thm_cfg_locale_css')):    function chld_thm_cfg_locale_css($uri)    {        if (empty($uri) && is_rtl() && file_exists(get_template_directory() . '/rtl.css'))            $uri = get_template_directory_uri() . '/rtl.css';        return $uri;    }endif;add_filter('locale_stylesheet_uri', 'chld_thm_cfg_locale_css');if (!function_exists('child_theme_configurator_css')):    function child_theme_configurator_css()    {        wp_enqueue_style('chld_thm_cfg_child', trailingslashit(get_stylesheet_directory_uri()) . 'style.css', array(            'hello-elementor',            'hello-elementor',            'hello-elementor-theme-style',            'hello-elementor-header-footer'        ));    }endif;add_action('wp_enqueue_scripts', 'child_theme_configurator_css', 10);



  </form>
  
  
  
 

PHP Formatter
HomeFeaturesContactAbout
				
Welcome to the new PHP Formatter!
We've given PHP Formatter a new design as well as a new engine! The new engine features:

    Blazingly fast, on the fly formatting of all scripts!
    PHP 4 and PHP 5 support
    Handy syntax check function
    Ability to create your own coding styles, or to use builtin styles
    Proper handling of doc comments, and alternative control structures



			
InputStyleFormat
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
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
Download Formatting took: 227 ms
PHP Formatter made by [Spark Labs](http://www.sparklabs.nl/)  
Copyright Gerben van Veenendaal
``

Then you can add the code:
``
wp_enqueue_style( 'custom_css', get_theme_file_uri( '/scss/custom.css' ), array(), filemtime( get_theme_file_path( '/scss/custom.css' ) ) 

``` 
Like this 

```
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

## Add webp images 

### Enable upload for webp image files.
```
function webp_upload_mimes($existing_mimes) {
    $existing_mimes['webp'] = 'image/webp';
    return $existing_mimes;
}
add_filter('mime_types', 'webp_upload_mimes');
```
### Enable preview / thumbnail for webp image files.

```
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

```
$current_url = home_url($_SERVER['REQUEST_URI']);
if (strpos($current_url, '/soluciones-por-industria/puertos/') == true) {
	header("Location: https://www.matra.co.cr/content/");
	die();
}
```

