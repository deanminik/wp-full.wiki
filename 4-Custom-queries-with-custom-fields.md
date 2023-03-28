Useful to call posts or pages in a custom way combined with a while loop
this code can used in specific pages 
```

            <?php
            $today = date('Ymd');
            $homepageEvents = new WP_Query(array(
                'posts_per_page' => -1, // -1 shows all events 
                'post_type' => 'event',
                'meta_key' => 'event_date',//this came from the custom field 
                'orderby' => 'meta_value_num',//came from the value of the custom field
                'order' => 'ASC',
                'meta_query' => array(
                    array(//show our posts according to this specifications 
                        'key' => 'event_date', // from here is to show only future events
                        'compare' => '>=', // event_data_value >= $today
                        'value' => $today, // event_data_value >= $today
                        'type' => 'numeric' // we are comparing numbers 
                    )
                )
            ));
            while ($homepageEvents->have_posts()) {
                $homepageEvents->the_post();
             
            }
```

## Archive manipulation query 
this code in **function.php** is to manipulate archive pages 

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7440942#overview

https://github.com/deanminik/wp-full/commit/d59fd52966d95f3dd156e961a901e6b7e01ea175#diff-9f7b36ef973cce9f731a9699dc2f35729a947d95fd95c7adbe9ee3d03fd2e448
```
function university_adjust_queries($query)
{
    if (!is_admin() and is_post_type_archive('event') and $query->is_main_query()) {
        $today = date('Ymd');
        // $query->set('posts_per_page', '1');
        $query->set('meta_key', 'event_date');
        $query->set('orderby', 'meta_value_num');
        $query->set('order', 'ASC');
        $query->set('meta_query', array(
            array(
                'key' => 'event_date',
                'compare' => '>=',
                'value' => $today,
                'type' => 'numeric'
            )
        ));
    }
}
add_action('pre_get_posts', 'university_adjust_queries');
```

![image](https://user-images.githubusercontent.com/43184649/228090751-d80eabf1-01fb-47cb-8242-278786150565.png)


