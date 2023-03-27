For example, if we want to add a date of the next event, we can create a space to add that information if WordPress does not allow that by default 

So in your file that contains the custom post type and update this line

**'supports' => array('title', 'editor', 'excerpt', 'custom-fields'),** adding custom-fields