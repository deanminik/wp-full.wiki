Sometimes we need to add info to a specific page. In this case, we are going to create a template to show **old** event from our custom posts  

1- Create a new page in wordpress.

2- Create a new php file with this name: **page-slugFromThepageYouHaveCreated** inside the theme folder. 

3- Make a test: add an echo with string and save it go to the page with the slug you have used end fresh to see if you can see the echo content 
This automatically related the page with template. 

4- Add whatever you want for example see this code in this commit also you can find the **custom pagination** at the end.

https://github.com/deanminik/wp-full/commit/1f1e5a0cfeb41640867bb54f4c505d4ec4d17af5#diff-ef2a89db18f3daa8bbc74c9986114689a38478aba868ebb07097489193f4dd90

![image](https://user-images.githubusercontent.com/43184649/228127240-4fdb7dd3-6c1c-4b84-84b1-4c56597a9562.png)

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7440944?start=0#overview


## Another example to injects template part
you can use this code in a new plugin or inside the functions file 
```
add_filter('template_include', function($template) {
  if (is_page('pet-adoption')) {
    return plugin_dir_path(__FILE__) . 'inc/template-pets.php';
  }
  return $template;
}, 99);

```
Inside the code of the template like inc/template-pets.php you can add or create whatever you want 
**Important to create a new page with the same slug **

If you do not understand the previous code check this commit 

[CHECKPOINT Custom SQL DATABASE](https://github.com/deanminik/wp-full/commit/6712ff114d9b7b357f743ef7df2aa5a147b095bd) 
