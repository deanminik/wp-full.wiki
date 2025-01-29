```
// Allow .ico file uploads
function allow_ico_uploads( $mimes ) {
    $mimes['ico'] = 'image/x-icon';
    $mimes['ico'] = 'image/vnd.microsoft.icon'; // Add additional MIME type
    return $mimes;
}
add_filter( 'upload_mimes', 'allow_ico_uploads' );

```
