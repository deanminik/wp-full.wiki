## Loop in WordPress

### Post

It is common to use this code in a single.php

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


<?php
 while (have_posts()) {
    the_post(); ?>
    <h2><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></h2>
    <?php the_content(); ?>
    <hr>
<?php } ?>

![](https://drive.google.com/file/d/1gaDpCV-phb-Snp_8KPgPDOdAOAPvF9iZ/view?usp=sharing)


Detail: the previews code with the permalink is used in an archive.php, in a single.php just delete the <a href="<?php the_permalink(); ?>"></a> because we do not want a url in the title inside the post 
