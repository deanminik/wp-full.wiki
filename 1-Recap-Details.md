## WordPress debug log or error reporting

To enable WordPress debug log or error reporting, you can follow these steps:

    Access your website's root directory via FTP or File Manager.

    Look for the wp-config.php file and make a backup copy.

    Edit the wp-config.php file and find the following line:

    define('WP_DEBUG', false);

    Replace the "false" with "true" to enable WordPress debug mode:

    define('WP_DEBUG', true);

    If you want to log the errors to a file, add the following code after the WP_DEBUG line:

```
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```
    Save the changes to the wp-config.php file and upload it back to your server.

Once WordPress debug mode is enabled, you can find the debug log file in the /wp-content/ directory with the name "debug.log". The file will contain a record of all PHP errors, warnings, and notices that occur on your website.

**I can not see the debug.log inside wp-content **

If you are unable to find the debug.log file inside the wp-content directory, it is possible that WordPress debug mode is not enabled or there was some issue with creating the log file.

 it is possible that the directory doesn't have write permissions. In this case, you can try creating the debug.log file manually and set the appropriate file permissions.

To add permission to a file in Linux, you can use the chmod command followed by the permission settings and the file name.
To add all permissions (read, write, and execute) for the owner, group, and others, you can use the following command:
```
chmod 777 /path/to/file

```
**However, giving full permissions to a file can be a security risk, so use it with caution. It's recommended to give the minimum permissions necessary for the file to function properly.**

## Database
https://codex.wordpress.org/Database_Description
![image](https://user-images.githubusercontent.com/43184649/227752977-14b6cc4d-482a-435f-8993-121dfa6f416d.png)

WordPress has in total 12 tables by default to work 
The table wp_links is not useful but wp still implements that tab
le for older versions 

A relational database is made up of tables; The current structure of the WordPress database is made up of 11 tables by default.

![diagrama-estructra-base-datos-WordPress](https://user-images.githubusercontent.com/43184649/227745857-d31520b8-119c-4b0c-a298-68623873ea2d.svg)

### wp_options
those are options from the WordPress site
![image](https://user-images.githubusercontent.com/43184649/227745956-2c0b6aed-a74c-404f-bbb9-9dcac0d9fc67.png)

## Tables with Metadata
The main tables are associated with metatables 
![tablas-metadatos](https://user-images.githubusercontent.com/43184649/227746028-c0b6c043-2ae0-42e0-bad4-a393f7243b99.svg)
The WordPress database structure considers that each main table has its metadata table, which expands the number of fields that a particular record can have.

The name of the metadata table includes the name of the main table, for example for the main table wp_users its metadata table is called wp_usermeta.

### wp_comments: 
Esta es la tabla en donde se almacenan los comentarios del sitio, además incluy campos de monitoreo, como Ip del usuario, fecha, etc.

### wp_commentmeta:
Almacena metadatos de los comentarios, por ejemplo datos relacionados a la aprobación del comentario.

### wp_users:
 En esta tabla se almacenan los usuarios, tiene campos como correo, clave, usuario, etc.

### wp_usermeta:
Los metadatos del usuario incluyen: información personal adicional, personalizaciones del backend, configuraciones de plugins a nivel de usuario, etc.

### wp_posts
En esta tabla se almacena todo el contenido de nuestro sitio: entradas, páginas, menús, etc., tien campos como: título, contenido, tipo, etc.

### wp_postmeta:
Aqui se almacena información adicional para cada registro de contenido, por ejemplo si el contenido esta siendo editado, los campos personalizados, etc.

### wp_terms
En esta tabla se almacena el nombre de las taxonomías del contenido, por ejemplo: nombres de categorías, nombres de etiquetas, etc.

### wp_termmeta
 En esta tabla se almacén datos adicionales para cada nombre de taxonomía.

### Tables of Contents with Taxonomies
The content of the website is stored in the wp_content table, however this content is organized through taxonomies, previously we had indicated that the wp_terms table stores these taxonomy names.

However, in order for the content to be related to its taxonomy name, there are intermediate tables, as seen in the following image.
![tablas-taxonomia-contenido](https://user-images.githubusercontent.com/43184649/227746306-54f6cf89-ba76-4020-b6a9-eea0807e0356.svg)

**The intermediate tables that relate wp_content to wp_terms are:**

**wp_term_taxonomy:** 

The type of taxonomy is stored in this table, that is, although we have the name of the taxonomy in the wp_terms table, in this table we group it by type, some types are: category, post_tag, etc.

**wp_term_relationship:** 

Through this table a content record is related to its taxonomy type, for example a specific entry could have one or more categories and one or more tags

The following image will help us to better understand these tables that relate the content with the taxonomy name to which they correspond.

![tabla-wp-term-relationship](https://user-images.githubusercontent.com/43184649/227746367-0eed57d4-14d1-48b3-a868-d16f7003f685.svg)

We see that the entry "Hello World" has a category (category) and a label (tag), the category to which it is related is called "Blog" and the label to which it is related is the label called "Greeting".

**Conclusion**

As you have seen, WordPress by default has a database structure with few tables, all global settings are stored in one table, also the main tables have metadata tables, and to organize the content we have taxonomy tables.
https://decodecms.com/estructura-de-la-base-de-datos-de-wordpress/


You can start with this commit https://github.com/deanminik/wp-full/commits/3348b8fe99439f0d899a55377704f81ffa7eb743
## Manuals of WordPress
https://codex.wordpress.org/

https://developer.wordpress.org/

## Difference between echo and not echo 

![image](https://user-images.githubusercontent.com/43184649/223254654-838f5102-531e-4b27-826c-7ae020261d6b.png)

this will print 50 on the page, end that's because we are using **echo** within the function 

But if we use **return** instead  in the function, this won't print anything  

![image](https://user-images.githubusercontent.com/43184649/223256360-81dba880-cba8-4b20-a550-fbe9109f0afa.png)

So is better to use **return** to work with the result like this: 

![image](https://user-images.githubusercontent.com/43184649/223258395-c3db2558-b62b-476d-8eca-bf750055f964.png)

### When to use echo in wp 
To identify the functions, when the function starts with the word **get** that means we need to use **echo** 
because inside the function use **returns**

![image](https://user-images.githubusercontent.com/43184649/223260970-c5a28ef4-b3f9-4840-92d2-abf32bc26f01.png)

With **the** at the beginning, we do not need to use **echo**  because the functions did it for us. 




## Files
### index.php
It shows whatever you want at the beginning 

### single.php
For posts

### page.php
For normal pages

![image](https://user-images.githubusercontent.com/43184649/227130903-1224926b-584f-4cba-bd9d-e77f74ab1365.png)

### front-page.php
This is use for home page 

### header.php 
Create a header.php with the elements.
To call the header section in the page.php or single.php etc
add the: 
**get_header();**
But for WordPress we use 
**wp_header();** instead of the first one. But in the header.php
This is useful if you want to call the header bar tool of WordPress and the CSS files that you add using **wp_enqueue_style** in the **functions.php** file


### footer.php
Create a footer.php with the elements.
To call the footer section in the page.php or single.php etc
add the: 
**get_footer();**
But for WordPress we use 
**wp_footer();** But only in the footer.php

**functions.php**
This is the file to have a conversation with WordPress itself

### archive.php
To show posts according to the categorize 
**the_archive_title();**
**the_archive_description();**
https://github.com/deanminik/wp-full/commit/312c1df6a96911b5285663ea2e59433de4c95a38


## Loop in WordPress

### Post and pages

It is common to use this code in a single.php or pages.php. Just create those empty files and add this code below. 

**have_posts()**
Is the count of posts you have in your database.

**the_post()**
Are the elements inside every post, for example, thumbnails, titles, content, etc

**the_title()**
The title of every post

**the_permalink()**
Is the URL of the post, it is common to add it inside a <a></a> inside a title 

**the_content()**
The main text inside every post 

```
<?php
 while (have_posts()) {
    the_post(); ?>
    <h2><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></h2>
    <?php the_content(); ?>
    <hr>
<?php } ?>
```
<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1gaDpCV-phb-Snp_8KPgPDOdAOAPvF9iZ">



Detail: the previews code with the permalink is used in an archive.php, in a single.php just delete the <a href="<?php the_permalink(); ?>"></a> because we do not want a url in the title inside the post 

### Custom queries
Useful to call posts or pages in a custom way combined with **while loop** 
```
   $homepagePosts = new WP_Query(array(
                'posts_per_page' => 2,
                // 'category_name' => 'awards'
                // 'post_type' => 'page' 

            ));
```
you have to mix it with the function **wp_reset_postdata()** to clean the custom query after used it 
![image](https://user-images.githubusercontent.com/43184649/227438090-7ce67999-8437-4031-83d4-579ab35c9d1e.png)
https://github.com/deanminik/wp-full/commit/02a3b7d7e3d748f2a036da347cdc6e6b78b8e317?diff=unified

## functions.php

### Recommendations:
If you think that your functions.php will increase a lot with code, maintaining will be a mess. Then can create an **inc** or **include** folder with the respective php files to implement in the functions.php that will keep more organized code, just using require 

```
require get_theme_file_path('/inc/search-route.php');
```

also can see this commit as an example

[REST API add new custom route URL](https://github.com/deanminik/wp-full/commit/3d24200e4eb8383148f4e4e1655711ce1c642ba8)
 

### add_action();

In WordPress, "actions" are a way for developers to add or modify functionality in specific places throughout the site.

Think of actions as hooks that allow you to "hook" into certain parts of WordPress and execute your own code. When WordPress reaches a specific point in its code where an action is registered, it will execute all the functions that have been attached to that action.

For example, you might want to add a button to the end of a blog post that allows users to share the post on social media. You could use the "the_content" action hook, which fires at the end of the post content, to add your button. When WordPress reaches that point in the code, it will execute the function you've written to add the button.

Actions are an important part of WordPress development, as they allow developers to modify the behavior of WordPress without directly modifying its core code. This makes it easier to maintain and update your site, as you can make changes through actions and hooks rather than making direct modifications to the WordPress codebase.

This has 2 arguments, the first argument is to indicate what kind of instructions we are giving it, and depending on what are the instructions, wp will run that function several times. For example. **wp_enqueue_scripts** = Hi WordPress I want to load some CSS and js file for example.

The second parameter is the name of the function we want to call.
**add_action('wp_enqueue_scripts','add_my_styles');**
 
See this example in this commit.
https://github.com/deanminik/wp-full/blob/3348b8fe99439f0d899a55377704f81ffa7eb743/wp-content/themes/fictional-university-theme/functions.php

## PHP WordPress functions 

### (sanitize_text_field) to avoid sql injection in the url

```
sanitize_text_field($data['term']) // (s) means search  | (sanitize_text_field) to avoid sql injection in the url    

```
https://github.com/deanminik/wp-full/commit/c4d43332c44c108a201249571d0da12f31d75e81

### Share variables of WordPress in javascript files
Go to a function.php of your theme or main php file of your plugin folder and add this code:

```
function randomname()
{
    wp_enqueue_script('custom_js',   plugin_dir_url(__FILE__) . '/build/index.js');

    //This is how you pass PHP variables to your JavaScript files
    wp_localize_script('custom_js', 'fromPhpFileWithVariablesToShareInJsFiles', array(
        'root_url' => get_site_url()
    ));
}

add_action('wp_enqueue_scripts', 'randomname');
```
You can add as many properties inside the array as you need it.

Then go to the respective js file that you named in the  wp_enqueue_script and use the variables, for example, calling the endpoint:

```
 fetch(fromPhpFileWithVariablesToShareInJsFiles.root_url + '/wp-json/wp/v2/posts?search=' + this.searchFieldInput.value)
```
Useful if you do not want to hard code the domain 

### the_post_thumbnail();
To call the image from the post. This is for divs and adds inside the content.

``` 
<div class="one-third"> <?php the_post_thumbnail(); ?></div>
``` 

for img tag you can use 
```
<img class="professor-card__image" src="<?php the_post_thumbnail_url(); ?>">
```

For more details see this commit:

[Adding image (thumbnails), Also using regenerate thumbnails plugin](https://github.com/deanminik/wp-full/commit/4d94dbbdae170f52fde806defc6fefff9bc6420a)

### wp_trim_words(get_the_content,18)
![image](https://user-images.githubusercontent.com/43184649/227438976-9a5d5346-c0ca-4e87-ad4b-1089bdf44c9c.png)


### get_the_category_list
Get the category name of the post inside a loop 
```
echo get_the_category_list(', ')
```

### the_time('F')
It is the time of the post 
the_time('F') -> F for months 
the_time('Y') -> for years

**Reference**
https://www.lockedownseo.com/dates-and-times-in-wordpress

### get_theme_file_uri()
This is useful if you want to call the route of a directory and call it inside a style tag. Instead to add domain/wp-content/themeName/images  

```
<div class="page-banner__bg-image" style="background-image: url(<?php echo get_theme_file_uri('images/library-hero.jpg') ?>)"></div>
```

Also you can check it here 
https://github.com/deanminik/wp-full/commit/3348b8fe99439f0d899a55377704f81ffa7eb743#diff-9f7b36ef973cce9f731a9699dc2f35729a947d95fd95c7adbe9ee3d03fd2e448

### Loop with have_posts()
**the_post()**
**the_permalink()**
**the_title()**
**the_content()**
![carbon](https://user-images.githubusercontent.com/43184649/220289814-948b5118-e760-44cf-b699-425151140f0f.png)

```
while (have_posts()) {
    # code...
    the_post(); ?>
    <h2>
        <a href="<?php the_permalink(); ?>">
            <?php the_title(); ?>
        </a>
    </h2>
    <?php the_content() ?>
    <hr>
<?php }
```
### Add a title to the tabs of the windows

![image](https://user-images.githubusercontent.com/43184649/220294687-16620626-2963-4a4e-a644-cc6f0f5e85dd.png)

```
//ADDING TTILE DINAMICALLY 
function university_features(){
    add_theme_support('title-tag'); //title-tag is not the only one.
}
add_action('after_setup_theme','university_features');
```

### URL of the site
```
<li><a href="<?php echo site_url('/about-us/')?>">About Us</a></li>
```

### ID of the page child page

**wp_get_post_parent_id(get_the_ID());**

https://github.com/deanminik/wp-full/commit/00cfa242397d66ee214aa33cf49d27d2086cba50

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7153978?start=0#overview


