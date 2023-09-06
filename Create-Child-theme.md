## 1. Create a New Directory for Your Child Theme:

    Access your WordPress site's files either through an FTP client or a file manager in your web hosting control panel.
    Navigate to the "wp-content/themes" directory.
    Create a new directory for your child theme. Name it something meaningful, like "mytheme-child" (replace "mytheme" with the name of your parent theme).

## 2. Create a Stylesheet (style.css) for Your Child Theme:

    Inside the child theme directory you just created, create a new file named "style.css."
    Open "style.css" with a text editor and add the following code at the top:

```
/*
 Theme Name: Hello Child
 Theme URI: arweb.com
 Description: Child theme of Hello Elementor
 Author: Dean 
 Template: name of the parent theme folder 
 Version: 1.0.0
 Text Domain: name of the parent theme folder
*/

/* Add your custom CSS below this line */
```

## 3. Create a functions.php File:

    In the same child theme directory, create a new file named "functions.php."
    Open "functions.php" and add the following code:

```
<?php

add_action('wp_enqueue_scripts', 'theme_enqueue_css_and_js', 11);
function theme_enqueue_css_and_js()
{
    wp_enqueue_style('parent-style', get_template_directory_uri() . '/style.min.css');
    wp_enqueue_style(
        'child-style',
        get_stylesheet_directory_uri() . '/style.css',
        array('parent-style')
    );
}
```

    This code enqueues the parent theme's stylesheet and allows you to add custom functions below it.

## 4. Activate Your Child Theme:

    Go to your WordPress dashboard and navigate to "Appearance" > "Themes."
    You should see your child theme listed. Activate it.

## 5. Customize Your Child Theme:

    You can now make customizations to your child theme. Any changes you make to the "style.css" file or add to the "functions.php" file in your child theme will override the corresponding files in the parent theme.

## 6. Updating Your Child Theme:

    When the parent theme receives updates, you can safely update it without losing your customizations in the child theme.

By following these steps, you've successfully created a child theme in WordPress, and you can start customizing your website while maintaining the flexibility to update the parent theme.