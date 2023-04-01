There are libraries to work with WordPress using javascript 

For example with Node in the **npm** you can find **@wordpress/scripts** package 

[Install node, using some dependencies from node](https://github.com/deanminik/wp-full/commit/b787ceb2cc2d6568fe3f375d3f329496189fd74f)

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/27482276?start=0#overview

### Important to install the dependency of node 
If you have node.j in your pc  then 
```
npm run start
``` 
**
```
npm run build 
```
is when you modify the package json 
 
Start introducing the npm package to get all javascript needs 
https://www.npmjs.com/package/@wordpress/scripts

**If you do not have node.js**

Download the latest or recommended node. 

Every theme has its own package.js

So inside of a package js there are dependencies, add this ones:

```
 "dependencies": {
    "@glidejs/glide": "^3.4.1",
    "@wordpress/scripts": "*",
    "axios": "^0.21.1",
    "normalize.css": "^8.0.1"
  }
```
![image](https://user-images.githubusercontent.com/43184649/229322923-b26a172e-808e-489c-be80-b66c1c9d200c.png)

Those are to install all those ingredients after installing command 

```
npm install 
```

If you get an error after use npm install like this 
npm ERR! code ENOENT
npm ERR! syscall open
npm ERR! path /home/lite/Local Sites/testingwordpress/app/public/package.json
npm ERR! errno -2
npm ERR! enoent ENOENT: no such file or directory, open '/home/lite/Local Sites/testingwordpress/app/public/package.json'
npm ERR! enoent This is related to npm not being able to find a file.
npm ERR! enoent 

npm ERR! A complete log of this run can be found in:
npm ERR!     /home/lite/.npm/_logs/2022-05-02T01_57_49_406Z-debug-0.log

The solution is you are not inside the folder theme that you are using 

Then npm run start 
This will be listening to your new code,  in src directory in index.js add a alert  you can see the changes in your terminal.

When you save it this will build in the build directory for production. Important -> you do not edit the build directory 

To stop just ctrl c  


