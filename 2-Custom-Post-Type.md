WordPress by default offers **Post and Pages** but with custom post types, we can add more than them, like pets, teachers etc 
https://github.com/deanminik/wp-full/commit/2fbeea963266152084e947c57c3f5cfdc3992273

In this case, we are going to add examples like: 
events
professors 

## Create a custom post type:
We can add this code into functions.php but the best way is to create a folder inside **wp_content** called **mu-plugins** and create a php file with whatever name and this code

``` 
    function university_post_types() {
      register_post_type('here_name_of_the_custom_post_type_to_register', array(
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
and you will get this. 

![image](https://user-images.githubusercontent.com/43184649/227759659-59ec5682-4390-4e91-a1e0-1400a9b73f62.png)

## Call Custom Post Type
https://github.com/deanminik/wp-full/commit/7cb13b264b38d773625fdfec6cf7e830b0e8f068?diff=unified

1-Select the page like page.php, front-page.php, single.php or archive to show the data.
 
2-Create a custom query like this 

``` 
<?php
$homepageEvents = new WP_Query(array(
    'posts_per_page' => 2,
    'post_type' => 'name_of_the post_type_you_want_to_call'
));
while ($homepageEvents->have_posts()) {
    $homepageEvents->the_post(); 

    // html code 
  
}

``` 
