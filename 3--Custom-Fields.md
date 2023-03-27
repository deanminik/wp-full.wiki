For example, if we want to add a date of the next event, we can create a space to add that information if WordPress does not allow that by default 

## Add customs fields old and bad way 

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

Then go to this option

![image](https://user-images.githubusercontent.com/43184649/227851399-d3a2aefb-62a6-4fb2-b692-3ef7970d2fd5.png)

![image](https://user-images.githubusercontent.com/43184649/227851471-64ffe781-f8f9-4775-9105-d135777808a3.png)

and activate this 

![image](https://user-images.githubusercontent.com/43184649/227851555-773f3446-3cc0-4a30-b137-5070b282d118.png)

You will see something like this 
![image](https://user-images.githubusercontent.com/43184649/227851711-25bdcdbc-ae4d-4f6f-a64d-40296bcfab02.png)

## There are two options more efficient to add customs fields
https://github.com/deanminik/wp-full/commit/51a3ce5b6c2c782e6b3c7ee434084279e1652ac2

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7356484#overview

### Advanced Custom Fields (ACF)
if you added this **custom-fields** before just delete from the custom post type register array 

```
    function university_post_types() {
      register_post_type('here_name_of_the_custom_post_type_to_register', array(
        'show_in_rest' => true,
        'supports' => array('title', 'editor', 'excerpt'),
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

then install this plugin 
https://wordpress.org/plugins/advanced-custom-fields/

**Important** For local installations like xammp if the plugin is asking for username and password of your server just add local, root and empty passw
![image](https://user-images.githubusercontent.com/43184649/227860151-075e3f07-64e3-47a9-b5e6-56ed9f524c29.png)

**If that didn't work use your linux or windows user and password**

![image](https://user-images.githubusercontent.com/43184649/227865761-e041b14b-2663-4a1f-8213-8202e758336b.png)

![image](https://user-images.githubusercontent.com/43184649/227866684-afc97fb1-72ae-4fd5-be83-d934b1f9a999.png)

![image](https://user-images.githubusercontent.com/43184649/227866771-575315c8-c9a0-442c-be3c-2e58dd4eac47.png)

![image](https://user-images.githubusercontent.com/43184649/227867034-82a40d4a-27f5-4fcb-a3d4-09a237eec022.png)

#### Call the value of the custom field value 

```
  $eventDate = new DateTime(get_field('event_date'));
  echo $eventDate->format('M'); ?></span>
  <span class="event-summary__day"><?php echo $eventDate->format('d'); ?></span>
```
CMB2 (Custom Metaboxes 2)
