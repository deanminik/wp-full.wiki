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

![image](https://user-images.githubusercontent.com/43184649/229582074-392e1c2a-ba97-4e35-adc0-5fb7b2d10f0f.png)

open .htaccess and add the code that WordPress creates for you.

![image](https://user-images.githubusercontent.com/43184649/229582537-6db5c7c8-835b-4530-9948-5086204005a2.png)

Then that should work. 

![image](https://user-images.githubusercontent.com/43184649/229582614-cb4ac50f-50c1-447b-a45f-1682c6d657aa.png)



