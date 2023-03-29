WordPress by default offers **Post and Pages** but with custom post types, we can add more than them, like pets, teachers etc 
https://github.com/deanminik/wp-full/commit/2fbeea963266152084e947c57c3f5cfdc3992273

**More parameters**

To see more parameters of register_post_type visit this website: https://developer.wordpress.org/reference/functions/register_post_type/ try to see the entire page, there are a lot and also the comments from users help 

**Icons**

https://developer.wordpress.org/resource/dashicons/#camera-alt

In this case, we are going to add examples like: 
events
professors 

## Create a Custom Post Type:
We can add this code into functions.php but the best way is to create a folder inside **wp_content** called **mu-plugins** and create a php file with whatever name and this code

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
and you will get this. 

**'show_in_rest' => true,** and   **'supports' => array('title', 'editor', 'excerpt'),**
This is to activate the modern blocks editor that is supported by javascript both work together 
if you delete "editor", the classic editor appears again 

   

![image](https://user-images.githubusercontent.com/43184649/227759659-59ec5682-4390-4e91-a1e0-1400a9b73f62.png)

## Call a Custom Post Type
https://github.com/deanminik/wp-full/commit/7cb13b264b38d773625fdfec6cf7e830b0e8f068?diff=unified

1-Select a page like front-page.php to show a small list of posts
 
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
3-For single pages there is a detail 
If you do not see any content after clicking a post on the single page you should follow this:

Go to settings -> permalinks and click the save changes button.

![image](https://user-images.githubusercontent.com/43184649/227760022-a81e4758-8f28-43a2-89ac-b822a12aa920.png)

Then if you refresh the single page of that post, you will see the content 

Also, it is important to create a specific single page like single-name_of_the_custom_post.php for example **single-event.php**

```
<?php
get_header();
while (have_posts()) {
    the_post(); ?>
    <h1 class="page-banner__title"><?php the_title(); ?></h1>
    <a href="<?php echo get_post_type_archive_link('event'); ?>">
        Events Home
    </a>
    <?php the_content(); ?>
<?php }
get_footer();
?>
```
## Call (all) Custom Post Types 
Create an archive file like **archive-event.php** and you can use this code.

```
<?php get_header(); ?>
<div class="page-banner">
    <div class="page-banner__bg-image" style="background-image: url(<?php echo get_theme_file_uri('images/ocean.jpg') ?>)"></div>
    <div class="page-banner__content container container--narrow">
        <h1 class="page-banner__title">
            All Events
        </h1>
        <div class="page-banner__intro">
            <p>See what is going on in our world</p>
        </div>
    </div>
</div>
<div class="container container--narrow page-section">
    <?php
    while (have_posts()) {
        the_post(); ?>
        <div class="event-summary">
            <a class="event-summary__date t-center" href="#">
                <span class="event-summary__month">Mar</span>
                <span class="event-summary__day">25</span>
            </a>
            <div class="event-summary__content">
                <h5 class="event-summary__title headline headline--tiny"><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></h5>
                <p><?php echo wp_trim_words(get_the_content(), 18); ?><a href="<?php the_permalink(); ?>" class="nu gray">Learn more</a></p>
            </div>
        </div>

    <?php }

    echo paginate_links();

    ?>

</div>
<?php get_footer(); ?>

```

## Extract excerpt
https://github.com/deanminik/wp-full/commit/e6dce7563ad591f6ce781bfc805968335cb09329#diff-b4536d49e39d18a20d66da09fe075ea370c9ab17352b3188a13e873399ee8b60

![image](https://user-images.githubusercontent.com/43184649/227845710-0c1a4279-2bea-4230-a99e-5fd5853b877e.png)
![image](https://user-images.githubusercontent.com/43184649/227845796-ac1f6cf5-af74-4412-9b58-e3e67c576bbc.png)



```
<p><?php if (has_excerpt()) {
        echo get_the_excerpt();
    } else {
        echo wp_trim_words(get_the_content(), 18);
    }; ?></p><a href="<?php the_permalink(); ?>" class="nu gray">Read more</a></p>
```
