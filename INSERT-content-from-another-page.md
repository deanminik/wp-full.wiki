## Insert content from a DEFAULT PAGE

To include the content of one page within another in WordPress using a shortcode, you can use the do_shortcode function in a custom shortcode. Here are the steps to create a shortcode that will embed the content of a page by its ID.


Add Custom Shortcode to Your Theme's functions.php File:

Open your theme's functions.php file and add the following code to create a custom shortcode:

```php
function embed_page_by_id_shortcode($atts) {
    // Extract shortcode attributes
    $atts = shortcode_atts(
        array(
            'id' => '', // Default value
        ),
        $atts,
        'embed_page'
    );

    // Get the page content by ID
    $page = get_post($atts['id']);

    if ($page && $page->post_type == 'page') {
        // Return the page content
        return apply_filters('the_content', $page->post_content);
    } else {
        return '<p>Page not found or ID is not a page.</p>';
    }
}
add_shortcode('embed_page', 'embed_page_by_id_shortcode');
``` 

Use the Shortcode in Your Page/Post:

After adding the above code to your functions.php file, you can use the [embed_page] shortcode in your pages or posts. For example, to embed the content of the page with ID 156, use the following shortcode:

```
[embed_page id="156"]
```

## Insert content from ElEMENTOR TEMPLATE

If the page you're trying to embed is created with Elementor and contains Elementor-specific content, the standard method of fetching post content might not render it correctly because Elementor uses its own method to store and render content.

To handle Elementor content properly, you need to ensure the Elementor content is processed and rendered correctly. Here’s how you can adjust the shortcode to handle Elementor templates:

    Adjust the Custom Shortcode to Process Elementor Content:

    Open your theme's functions.php file and modify or add the following code:

```php
function embed_elementor_template_by_id_shortcode($atts) {
    // Extract shortcode attributes
    $atts = shortcode_atts(
        array(
            'id' => '', // Default value
        ),
        $atts,
        'embed_elementor_template'
    );

    // Get the post content by ID
    $post_id = $atts['id'];
    $post = get_post($post_id);

    if ($post && $post->post_type == 'elementor_library') {
        // Elementor content rendering
        return \Elementor\Plugin::instance()->frontend->get_builder_content_for_display($post_id);
    } elseif ($post && $post->post_type == 'page') {
        // Handle normal page content
        return apply_filters('the_content', $post->post_content);
    } else {
        return '<p>Post not found or ID is not a valid Elementor template or page.</p>';
    }
}
add_shortcode('embed_elementor_template', 'embed_elementor_template_by_id_shortcode');
```
Use the Shortcode in Your Page/Post:

After adding the above code to your functions.php file, use the [embed_elementor_template] shortcode in your pages or posts. For example, to embed the content of the Elementor template with ID 156, use the following shortcode:

```
[embed_elementor_template id="156"]
```
