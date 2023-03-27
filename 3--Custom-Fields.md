For example, if we want to add a date of the next event, we can create a space to add that information if WordPress does not allow that by default 

So in your file that contains the custom post type and update this line

**'supports' => array('title', 'editor', 'excerpt', 'custom-fields'),** adding custom-fields

like this:

```
    function university_post_types() {
      register_post_type('here_name_of_the_custom_post_type_to_register', array(
        'show_in_rest' => true,
        'supports' => array('title', 'editor', 'excerpt', 'custom-fields'),
        'rewrite' => array('slug' => 'name_of_the_custom_post_IN_PLURAL'),
        'has_archive' => true,
        'public' => true,
        'show_in_rest' => true,
        'labels' => array(
          'name' => 'here_name_of_the_custom_post_type_to_wordpress_dashboard',
          'add_new_item' => 'Add New something',
          'edit_item' => 'Edit something',
          'all_items' => 'All something',
          'singular_name' => 'something'
        ),
        'menu_icon' => 'dashicons-calendar'
      ));
    }
     
    add_action('init', 'university_post_types');
```