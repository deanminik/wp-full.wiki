Useful to call posts or pages in a custom way combined with a while loop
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