Add this code to the functions.php

```
//ADD RELATED POSTS
function display_related_posts_by_author() {
    global $post;
    
    // Get the ID of the current post's author
    $author_id = $post->post_author;
    
    // Set up arguments for the query to fetch related posts by the same author
    $args = array(
        'author' => $author_id,         // Filter by author
        'posts_per_page' => 3,          // Limit the number of posts to 3
        'post__not_in' => array($post->ID)  // Exclude the current post
    );
    
    // Perform the query
    $related_posts = new WP_Query($args);
    
    // Check if there are related posts
    if ($related_posts->have_posts()) {
        // Start an unordered list
        echo '<ul>';
        // Loop through each related post
        while ($related_posts->have_posts()) {
            $related_posts->the_post();
            // Start a list item
            echo '<li>';
            // Display the featured image, if available
            if (has_post_thumbnail()) {
                echo '<div class="featured-image">' . get_the_post_thumbnail($post->ID, 'thumbnail') . '</div>';
            }
            // Display the title of the related post as a link to the post
            echo '<a href="' . get_permalink() . '">' . get_the_title() . '</a>';
            // Display categories associated with the post
            echo '<div>Categories: ' . get_the_category_list(', ') . '</div>';
            // Display tags associated with the post
            echo '<div>Tags: ' . get_the_tag_list('', ', ') . '</div>';
            // Display an excerpt of the post content (limited to 15 words)
            echo '<div>' . wp_trim_words(get_the_excerpt(), 15) . '</div>';
            // Display a "Read more" link to the post
            echo '<a href="' . get_permalink() . '">Read more</a>';
            // End the list item
            echo '</li>';
        }
        // End the unordered list
        echo '</ul>';
    }
    // Reset post data to restore the original post
    wp_reset_postdata();
}

// Shortcode to display related posts by the same author
function related_posts_by_author_shortcode() {
    // Start output buffering
    ob_start();
    // Call the function to display related posts
    display_related_posts_by_author();
    // Return the buffered content
    return ob_get_clean();
}

// Register the shortcode
add_shortcode('related_posts_by_author', 'related_posts_by_author_shortcode');

```

**Add this shortcode to a specific page**

[related_posts_by_author]
