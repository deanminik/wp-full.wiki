WordPress by default offers **Post and Pages** but with custom post types, we can add more than them, like pets, teachers etc 
https://github.com/deanminik/wp-full/commit/2fbeea963266152084e947c57c3f5cfdc3992273

In this case, we are going to add examples like: 
events
professors 

## Steps:
Go to functions.php to register a new custom post type and add this code 

```
    <?php
     
    function university_post_types() {
      register_post_type('event', array(
        'public' => true,
        'show_in_rest' => true,
        'labels' => array(
          'name' => 'Events',
          'add_new_item' => 'Add New Event',
          'edit_item' => 'Edit Event',
          'all_items' => 'All Events',
          'singular_name' => 'Event'
        ),
        'menu_icon' => 'dashicons-calendar'
      ));
    }
     
    add_action('init', 'university_post_types');

```
