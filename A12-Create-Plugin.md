
## Allow SVG

Create a folder directory.

Create a php file with this:

```
<?php
/*
Plugin Name: SVG Upload
Plugin URI: 
Description: Allows uploading SVG images to the WordPress media library.
Version: 1.0.0
Author: deanimik
Author URI: https://github.com/deanminik
License: GPLv2 or later
*/
// Allow SVG uploads
function add_svg_to_upload_mimes( $upload_mimes ) {
    $upload_mimes['svg'] = 'image/svg+xml';
    $upload_mimes['svgz'] = 'image/svg+xml';
    return $upload_mimes;
}
add_filter( 'upload_mimes', 'add_svg_to_upload_mimes', 10, 1 );
function allow_svg_upload( $mimes ) {
    $mimes['svg'] = 'image/svg+xml';
    $mimes['svgz'] = 'image/svg+xml';
    return $mimes;
}
add_filter( 'mime_types', 'allow_svg_upload' );
```

## [Add content in a single post](https://github.com/deanminik/wp-full/commit/da614a9e40b62c91ea290d977abbc0a69bafc818)

## Word count

![image](https://user-images.githubusercontent.com/43184649/230115862-37e0d64a-d9b0-432b-bfd6-7a52c8ada7df.png)
![image](https://user-images.githubusercontent.com/43184649/230116161-f4ad441b-01fd-4716-9184-dd1d3d7a5995.png)
![image](https://user-images.githubusercontent.com/43184649/230116287-22d4197a-0cf7-4d60-9389-184aefa93b98.png)

### [Plugin 2 how many words, characters, dashboard, etc Start using classes](https://github.com/deanminik/wp-full/commit/8c4c5c8d33a8a579824c1bda8beacd1fcb9ad7f1)

#### [Register text and checkbox fields, display error message](https://github.com/deanminik/wp-full/commit/e2912b470544a8bd709d877e83cbebb20ac008bd)
#### [Counting words, characters and read time ready](https://github.com/deanminik/wp-full/commit/ec86f79df5fad082dd774e59e7ee08c8d7775bda)
#### [Add a spanish language to a plugin](https://github.com/deanminik/wp-full/commit/a69f52a49de9bb7b1390973fadff813da0614961)



## Word filter

![image](https://user-images.githubusercontent.com/43184649/230116723-e4035569-ff25-4c48-a8f8-729ff1303d90.png)
![image](https://user-images.githubusercontent.com/43184649/230116872-55bc0a95-355e-444c-bf32-a1f3c62dd2c5.png)
![image](https://user-images.githubusercontent.com/43184649/230116966-3760d23a-8ebb-42b6-976c-d2d8161acbca.png)

### [Plugin 3 filter, add menu and submenu admin sidebar](https://github.com/deanminik/wp-full/commit/75a72b071cf7e1ca27f16a39994783c7ef4277de)
#### [Custom Admin Menu Icon](https://github.com/deanminik/wp-full/commit/ea322dc69dbbe14a66cd9e847907cc8d782b5157)
#### [Alternative: Manually Handling Admin Form Submit](https://github.com/deanminik/wp-full/commit/5e16dabb97ccfb4384030b0b50329ce425a25c1f)
#### [Finishing Word Filter Plugin](https://github.com/deanminik/wp-full/commit/e2517797b0433f398727e371ad617032bb063ac2)


## Block type 

![image](https://user-images.githubusercontent.com/43184649/230117349-79c4234a-3f24-4688-991a-839082ca4bab.png)
![image](https://user-images.githubusercontent.com/43184649/230117555-160617eb-b276-4e0b-927e-18b1872c1d04.png)
![image](https://user-images.githubusercontent.com/43184649/230117704-97390465-5dab-4cb6-b451-2275a6d0fc09.png)
![image](https://user-images.githubusercontent.com/43184649/230117808-3700a96e-c71e-46f6-a462-647948c2b6cf.png)
![image](https://user-images.githubusercontent.com/43184649/230118205-af089eff-0d4b-474f-9546-4b3c84f04b31.png)

### [Start creating custom block posts on Gutenberg builder](https://github.com/deanminik/wp-full/commit/0a484df602eec7def42306d09cd68a14b7d9d298)
#### [The best way to work using JSX instead of normal js, node](https://github.com/deanminik/wp-full/commit/f6ac5f5f84c90a2eef6cef1c1883eb77a1845f6d)
#### [Block type attribute: text input to edit the block](https://github.com/deanminik/wp-full/commit/d1efd2fed7f1e6a3d05344b4d13f40866368dde5)
#### [Output of Our Block the error message](https://github.com/deanminik/wp-full/commit/606522fa291abe6df261e9497ebe038448e9f13d)
#### [A better way of the previous example without attribute deprecated](https://github.com/deanminik/wp-full/commit/785c776aa03516c6a56c21d085b96df4f8bb5168)

## Database generates query

### Create your own table 

![image](https://user-images.githubusercontent.com/43184649/231020752-29959f93-e24e-4aab-815f-19e9fb6ef2aa.png)

![image](https://user-images.githubusercontent.com/43184649/230119030-9c642590-905c-4216-a792-6e625bfdc13d.png)
![image](https://user-images.githubusercontent.com/43184649/230119584-2489ae62-3b29-49f9-9d77-14544b526c4d.png)

This commit contain the files to work with the default table of posts and metapost  
### [CHECKPOINT Custom SQL DATABASE](https://github.com/deanminik/wp-full/commit/6712ff114d9b7b357f743ef7df2aa5a147b095bd)


This commit is with the files to work with a new custom table 
### [Creating our custom table and insert method](https://github.com/deanminik/wp-full/commit/5a8bea60c370475e4432454312a3b100a42a3aab)

#### [Querying Our Table](https://github.com/deanminik/wp-full/commit/2e5e45e99a5094fa99c1e08312b3d4d2f583e6fe)

#### [Building dynamic Queries](https://github.com/deanminik/wp-full/commit/1a13f7edb7d4ce193049fb40b0a051af16b9dc99)

#### [Form to create a pet in our database](https://github.com/deanminik/wp-full/commit/82fae2dc5bc3da38150b150b0dccd67a3beacece)

#### [Delete pet from front-page](https://github.com/deanminik/wp-full/commit/6cb85a88473ec305baf15fa53ccdda85bf2936af)
