For example, if we have some events and we want to relate it to some topic or program you should do this: 

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7451310#overview

https://github.com/deanminik/wp-full/commit/b5d6e427c7e32d1f45df89ffa138798de6efd359#diff-b4536d49e39d18a20d66da09fe075ea370c9ab17352b3188a13e873399ee8b60

![image](https://user-images.githubusercontent.com/43184649/228649000-2ed8bf59-7b1e-485a-8a2e-e8050cb3206e.png)

Go to the file in which you have registered the custom post types
wp-content/mu-plugins/name-post-types.php.
If there are other posts just add the new one below.

Like this:

```
<?php
function university_post_types()
{   //EVENT POST TYPE
    register_post_type('event', array(
        'show_in_rest' => true,
        'supports' => array('title', 'editor', 'excerpt'),
        'rewrite' => array('slug' => 'events'),
        'has_archive' => true,
        'public' => true, //add a space in the dashboard call posts but the url will be called event
        'labels' => array(
            'name' => 'Events', //to change post to event in the dashboard 
            'add_new_item' => 'Add a new event',
            'edit_item' => 'Edit event',
            'all_items' => 'All Events',
            'singular_name' => 'Event'
        ),
        'menu_icon' => 'dashicons-calendar' //https://developer.wordpress.org/resource/dashicons/#location

    ));

    // PROGRAM POST TYPE
    register_post_type('program', array(
        'show_in_rest' => true,
        'supports' => array('title', 'editor'),
        'rewrite' => array('slug' => 'programs'), //always in plural 
        'has_archive' => true,
        'public' => true,
        'labels' => array(
            'name' => 'Programs',
            'add_new_item' => 'Add a new program',
            'edit_item' => 'Edit program',
            'all_items' => 'All Programs',
            'singular_name' => 'Program',
        ),
        'menu_icon' => 'dashicons-awards'

    ));
}
add_action('init', 'university_post_types');

```
Then create the **single-name-of-the-new-post-type.php** or **custom-archive.php** or follow the steps in wiki **2 custom post type **

**Important**

Remember the **WordPress dashboard/setting/permalink and save.** and refresh to see the result 

To see more parameters of register_post_type visit this website: https://developer.wordpress.org/reference/functions/register_post_type/ try to see the entire page, there are a lot and also the comments from users help 

**So for example, we have this event.**

![image](https://user-images.githubusercontent.com/43184649/228669233-24c8ac3c-add4-48e6-a77c-8770b63549e1.png)

Go to custom fields. 

Create a new field group with this name for example **Related Program** 

Add a new field like this.

![image](https://user-images.githubusercontent.com/43184649/228670231-75fe9835-be3b-42f8-98b9-1b943fa1f6ea.png)

the next options are important.

Select the custom post type.

![image](https://user-images.githubusercontent.com/43184649/228670605-7d0811ed-e5ce-4850-8fbf-f8c4e8cacb35.png)
![image](https://user-images.githubusercontent.com/43184649/228670734-315635be-1a46-46bd-a601-0fb145258565.png)

Select where you want to add this custom field. 

![image](https://user-images.githubusercontent.com/43184649/228670958-95320c31-82f0-4875-b931-7265c50eca9d.png)

So if you go to any event post and scroll down you will see the custom field like this. Calling the Custom post type with the posts you have created
![image](https://user-images.githubusercontent.com/43184649/228671396-91133014-f570-49fc-976d-7a6258ed4586.png)


## Displaying relationships in a single custom post 

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7466254#overview

https://github.com/deanminik/wp-full/commit/8f911792ab31ab7ccbbeabc01db5882c9488b0df

Go to single-custom.php like single-event.php.

Search for a place inside the file to show the content with the relationship and add this code 

```
<?php
$relatedPrograms = get_field('related_programs');//related_programs cam from custom field name 
//Also related_programs is a array of content 

if ($relatedPrograms) { //has something yes -> true, no -> false 
    echo '<h2 class="headline headline--medium">Related Program(s)</h2>';
    echo '<ul class="link-list min-list">';
    foreach ($relatedPrograms as $program) { ?> 
        <li><a href="<?php echo get_the_permalink($program); ?>"><?php echo get_the_title($program); ?></a></li>
<?php }
    echo '</ul>';
}
?>
```

![image](https://user-images.githubusercontent.com/43184649/228681689-5ea82b7f-df3e-4dc3-9bdd-b4a786bb7833.png)


And at the same time you can do the same for the progra single page si this custom query.

```
   array(
                    'key' => 'related_programs',
                    'compare' => 'LIKE', //contains the id of the currently post 
                    'value' => '"' . get_the_ID() . '"'
                )
```

![image](https://user-images.githubusercontent.com/43184649/228685183-5ffc32b4-1be0-47e7-b1e6-4ead1589b150.png)


See for more details here. 
https://github.com/deanminik/wp-full/commit/8f911792ab31ab7ccbbeabc01db5882c9488b0df#diff-83fea5473fccfc947e397a4d9abdc9a96d9acb39187b8c8248a222bb5cee3832
 

If add more relationships post and and your are missing the ID

see this commit 

https://github.com/deanminik/wp-full/commit/8fdd27f77331982b419a92401b89c0beab094add#diff-b4536d49e39d18a20d66da09fe075ea370c9ab17352b3188a13e873399ee8b60

And watch this video **Professors Post Type** more and less in the minute 15 

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7484308#overview