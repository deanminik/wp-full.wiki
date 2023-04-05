## Endpoints
https://developer.wordpress.org/rest-api/

**xampp**

http://localhost/wpfull/wp-json/wp/v2/posts

http://localhost/wpfull/wp-json/wp/v2/pages

https://conape.go.cr/wp-json/wp/v2/media

or

http://localhost:port/wp-json/wp/v2/posts

### Adding parameter 

#### Show the most recent posts 
https://conape.go.cr/wp-json/wp/v2/posts?per_page=2

#### Show the specific post by id of the array
https://conape.go.cr/wp-json/wp/v2/posts/8801

#### Show the specific post using a word inside the post
https://conape.go.cr/wp-json/wp/v2/posts?search=congreso

See here for more examples:

https://developer.wordpress.org/rest-api/using-the-rest-api/pagination/

## 404 error in xampp server

If you have an error like this:

![image](https://user-images.githubusercontent.com/43184649/229579010-2ff0b57f-9cbd-497a-975d-dce59c40e19d.png)

After adding in the url this to get the endpoint results in **XAMPP server as a local installation **

localhost/nameProject/wp-json/wp/v2/posts

Go to admin, settings, permalinks, choose "Post Name"
Click "Save Changes"

![image](https://user-images.githubusercontent.com/43184649/229580333-114a4ed1-b4e1-4387-b2e1-50c03f195590.png)

If you get this message, that means you have to search or create in case you do not find the file **.htaccess **

![image](https://user-images.githubusercontent.com/43184649/229580387-2a4470b6-f718-4778-8db2-820f5bd90d10.png)

Go to: /opt/lampp/htdocs/

![image](https://user-images.githubusercontent.com/43184649/229582805-9f6c3859-d586-47c7-9d71-a4fc9b40907b.png)

open .htaccess and add the code that WordPress creates for you.

![image](https://user-images.githubusercontent.com/43184649/229582537-6db5c7c8-835b-4530-9948-5086204005a2.png)

Then that should work. 

![image](https://user-images.githubusercontent.com/43184649/229582614-cb4ac50f-50c1-447b-a45f-1682c6d657aa.png)

## Add custom properties inside the JSON result 

Sometimes we need to add more properties inside the json array because WordPress doesn't add it 
See this commit, in this case by default WordPress doesn't show the author's name, this only returns the id.

[Modify the result of an^Crray of the request of the REST API](https://github.com/deanminik/wp-full/commit/74c2a8e866ee214dea7ac2a9f34166c05701468a)

72. REST API: Add New Custom Field
https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7837914#questions/11735072

![image](https://user-images.githubusercontent.com/43184649/229691734-76e12b94-0838-4836-bde1-cead748a664b.png)

Fortunately WordPress create the endpoint to reach the  name. So if we use that endpoint from the id 

![image](https://user-images.githubusercontent.com/43184649/229692093-bd80ac09-009d-4cce-8ef0-3876fbe2b813.png)

That works because we are local. but with the external server you could get an error like this:

![image](https://user-images.githubusercontent.com/43184649/229692281-f60820ef-80e3-44c8-95b8-9e0da1064ce3.png)


## Custom endpoints for Custom Post Types

Useful for creating json results from custom post types like, professor instead post or page.

![image](https://user-images.githubusercontent.com/43184649/229695144-3adb1440-2e44-4d41-9a66-12fdd9d99bd9.png)

follow this commit:

[REST API add new custom route URL](https://github.com/deanminik/wp-full/commit/3d24200e4eb8383148f4e4e1655711ce1c642ba8)

### [Create Your Own Raw JSON Data](https://github.com/deanminik/wp-full/commit/0288d1cb8e46ac23a08931b94596deeb17d83868)

### [Use keywords to search in URL, avoid SQL injection, multiple posts ty…](https://github.com/deanminik/wp-full/commit/c4d43332c44c108a201249571d0da12f31d75e81)
…pe searching - Organize the result according to the post type

### [Custom Layout & JSON based on Post Type](https://github.com/deanminik/wp-full/commit/dc37ed92efb35034b7857519a8e35c7e7c4e52a9)

### [Search Logic That's Aware of Relationships](https://github.com/deanminik/wp-full/commit/f6987307b4e3e97cbafd9e02b799071f797ad245)

### [Search Logic That's Aware of Relationships (Part 2)](https://github.com/deanminik/wp-full/commit/81ca5411273f37bad1168aaae031c64755e11258)
