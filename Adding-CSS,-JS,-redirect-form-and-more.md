## Add css files 
Add this code into you functions.php file

```php
function enqueue_child_theme_styles() {
    // Define the path to your custom CSS file.
    $css_path = get_stylesheet_directory() . '/css/custom.css';
    
    // Generate a version number based on the file's last modification time.
    // This ensures that browsers load the updated file when changes occur.
    $version = file_exists($css_path) ? filemtime($css_path) : false;
    
    // Enqueue the stylesheet.
    wp_enqueue_style(
        'child-custom-css', // A unique handle for your stylesheet.
        get_stylesheet_directory_uri() . '/css/custom.css', // URL to the stylesheet.
        array(), // Dependencies (if any). Leave empty if there are none.
        $version, // Version number for cache busting.
        'all' // Media for which this stylesheet has been defined (e.g., 'all', 'screen').
    );
}
add_action('wp_enqueue_scripts', 'enqueue_child_theme_styles');

```

### Quick Breakdown

#### File Path & Versioning

- **File Path:**  
  We set the path to your CSS file.
- **Versioning:**  
  We use `filemtime()` to automatically update the version number whenever the file changes. This is a great way to bust cache.

#### Enqueueing the Style

- **Function:**  
  `wp_enqueue_style` is used to properly load your stylesheet.
- **Dependencies:**  
  Adjust the dependencies array if your stylesheet depends on other styles.
- **Media Parameter:**  
  The media parameter `'all'` means the stylesheet applies to all devices.

This method works just like your JS file versioning—ensuring that users always get the latest version of your CSS without the hassle of manual cache clearing.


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

