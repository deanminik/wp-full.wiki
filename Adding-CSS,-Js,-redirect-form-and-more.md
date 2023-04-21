## Add css files 

In terms of performance, using filemtime() to get the last modified time of the CSS file as the version number is better than defining a constant for the version number.

The reason for this is that using filemtime() ensures that the version number changes whenever the CSS file is modified, which allows the browser to cache the file for a longer period of time when it hasn't changed. This can reduce the number of requests and improve website performance.

On the other hand, defining a constant for the version number will always result in the same version number being used, even if the CSS file has been modified. This can cause the browser to unnecessarily fetch the file more frequently, even if it hasn't changed.

Therefore, in terms of performance, it is recommended to use filemtime() to get the last modified time of the CSS file as the version number when enqueuing CSS files in WordPress, like this:

```
    wp_enqueue_style( 'custom_css', get_theme_file_uri( '/scss/custom.css' ), array(), filemtime( get_theme_file_path( '/scss/custom.css' ) ) );
```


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

