There are libraries to work with WordPress using javascript 

For example with Node in the **npm** you can find **@wordpress/scripts** package 

[Install node, using some dependencies from node](https://github.com/deanminik/wp-full/commit/b787ceb2cc2d6568fe3f375d3f329496189fd74f)

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/27482276?start=0#overview

# Important to install the dependency of node 
 
Start introducing the npm package to get all javascript needs 
https://www.npmjs.com/package/@wordpress/scripts
or see this manual.
https://developer.wordpress.org/block-editor/reference-guides/packages/packages-scripts/


**If you do not have node.js**

Download the latest or recommended node. 

***

## Follow these steps

Create a new directory in the plugins 

Create a php file and add this code to register

```
<?php 
/**
 * Plugin Name: IdeaPro Custom Block
 * Description: Custom block for IdeaPro
 */

```
Then create a ideapro-custom-block.js that's just an example you can call it whatever you want 

Go to WordPress to see the plugin, and active it 

![image](https://user-images.githubusercontent.com/43184649/229328417-5f4cb4c0-a745-4cbc-a2fd-b3aef30abd58.png)

Inside the plugin folder call the node package with 

```
npm init -y

```

In the package js add this code: 

```
"dependencies": {
    "@glidejs/glide": "^3.4.1",
    "@wordpress/scripts": "*",
    "axios": "^0.21.1",
    "normalize.css": "^8.0.1"
  }
```

also this inside script section:
```
 "start": "wp-scripts start",
 "build": "wp-scripts build"
```
this should be like this:

![image](https://user-images.githubusercontent.com/43184649/229329323-f6ddbe53-20ee-4924-80da-8b533e209097.png)

Then use this command to install node packages that with called in our package.js it is like a list that we want to use.

```
npm install
```
![image](https://user-images.githubusercontent.com/43184649/229324110-fb0b63f5-0863-4be6-b936-d042d2dbecc7.png)

Then create a folder called src and all a file called index.js like this 

![image](https://user-images.githubusercontent.com/43184649/229329722-dc5d45c8-2f43-4d52-b164-e21485da86db.png)

Then run this: **Use it every time you stop the terminal**

```
npm start
```
To create the build folder and start reading for changes.

![image](https://user-images.githubusercontent.com/43184649/229329762-39d1150d-99de-4eb4-9d22-eeaa92a130f2.png)


If you write something in src/index.js that would be replicated in build/index.js. The reason that we are using react.

![image](https://user-images.githubusercontent.com/43184649/229329817-0c83e454-aa79-4e64-8968-8311dbfc5b74.png)

The difference with **npm build** is that build just run once, instead start that is waiting for changes.

To see your code working we have to register our js file in WordPress so use the PHP file with the name of the plugin folder 

Like this:

```
function tutsplus_enqueue_custom_js()
{

    wp_enqueue_script('custom',   plugin_dir_url(__FILE__) . '/build/index.js');
}

add_action('wp_enqueue_scripts', 'tutsplus_enqueue_custom_js');
```

So practically src will be your playground.

**With this kind of package you can work with scss, css to see changes**

## Add CSS files
Create a directory like css and inside add scss files you want, then add this code into your src/index.js

```
import "../css/style.scss";
```
If you save it you will see new files inside de build folder with css files, so just add the code to register the css in the php file of the plugin 

![image](https://user-images.githubusercontent.com/43184649/229330748-6c53b827-3afb-4205-87a0-2673ef65bdb3.png)

## Live search 

To create a live search of results we need to work with the **REST API** of WordPress used in the js file adding endpoints like:

```
wp-json/wp/v2/posts?search=congreso
```
![Untitled design(2)](https://user-images.githubusercontent.com/43184649/229689926-c7a9fad9-837b-43f5-8ea5-ffb66d711dc3.gif)


for more details follow this

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7740996#overview

[Search functions in js](https://github.com/deanminik/wp-full/commit/63ed00de1838af85cfd219ce1bdb976af5c2b346)

If you want to work with live search we need javascript to work here without reloading the page 

![image](https://user-images.githubusercontent.com/43184649/229376763-402a4d30-225a-43f3-8d72-0d75dadbfb40.png)

So create a plugin to do not make a mess with the theme, follow the previous steps if you do not remember. Then inside the src folder, create a new folder called modules.

Create a new file called Search.js we are going to use object-oriented programming so add this code to teste it 

```  
class Search {
    constructor() {
        alert('Search Module Loaded');
    }

}

export default Search;
```

Then go to index.js and imported like this 

```
//Modules 

import Search from "./modules/Search";

// Instantiate a new object using our modules/classes

const search = new Search();

```
So if you refresh you will see the alert, before refreshing uses the command **npm start** to rebuild the index.js 

![image](https://user-images.githubusercontent.com/43184649/229377316-5e2cb49e-84f0-4e4a-86b7-0f797b8b43cc.png)


https://github.com/deanminik/wp-full/blob/63ed00de1838af85cfd219ce1bdb976af5c2b346/wp-content/themes/fictional-university-theme/src/modules/Search.js

https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7741004#overview
https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7742838?start=60#overview
https://www.udemy.com/course/become-a-wordpress-developer-php-javascript/learn/lecture/7837908#questions/11735072

### Steps

Create the HTML elements like the input field inside the PHP file that you would like to show to receive inputs and show outputs. For example footer, header, etc 

```
<div class="search-overlay">
	<div class="search-overlay__top">
		<div class="container">
			<i class="fa fa-search search-overlay__icon" aria-hidden="true"></i>
			<input type="text" class="search-term" placeholder="What are you looking for?" id="search-term">
			<i class="fa fa-window-close search-overlay__close" aria-hidden="true"></i>
		</div>
	</div>
	<div class="container">
		<div id="search-overlay__results">

		</div>
	</div>
</div>
```
**In the index.js add this code**

```
import "../css/style.scss";

//Modules 

import Search from "./modules/Search";

// Instantiate a new object using our modules/classes

window.addEventListener("DOMContentLoaded", function () {
   // Wrap the code that creates the Search object in a window.addEventListener("DOMContentLoaded", ...) 
   //event listener to ensure that the DOM is fully loaded before the code is executed.
    const search = new Search();
});

```
As you could see, we imported the CSS file. Because we added a spinner created in CSS and called in the search.js meanwhile we are waiting for results of the request of the endpoints
Here is the page.
There are many pages of generator spinners: 

https://www.cssportal.com/css-loader-generator/ 

https://loading.io/css/

**Here is the code of this example, create the css folder and inside the scss file**
```
.lds-ripple {
    display: inline-block;
    position: relative;
    width: 80px;
    height: 80px;
  }
  .lds-ripple div {
    position: absolute;
    border: 4px solid #cef;
    opacity: 1;
    border-radius: 50%;
    animation: lds-ripple 1s cubic-bezier(0, 0.2, 0.8, 1) infinite;
  }
  .lds-ripple div:nth-child(2) {
    animation-delay: -0.5s;
  }
  @keyframes lds-ripple {
    0% {
      top: 36px;
      left: 36px;
      width: 0;
      height: 0;
      opacity: 0;
    }
    4.9% {
      top: 36px;
      left: 36px;
      width: 0;
      height: 0;
      opacity: 0;
    }
    5% {
      top: 36px;
      left: 36px;
      width: 0;
      height: 0;
      opacity: 1;
    }
    100% {
      top: 0px;
      left: 0px;
      width: 72px;
      height: 72px;
      opacity: 0;
    }
  }

```
also the HTML for the spinners used in the search.js with innerHTML function. See the Search.js for more details to understand how it works 

``` 
div class="lds-ripple"><div></div><div></div></div>
```

**From the Search.js**

In this part of the js file in this function **getResult** This is an example in a **Synchronous** way and this is a bad way because the request will be low to make two requests waiting to complete
 
```
  getResults() {

    fetch('https://conape.go.cr/wp-json/wp/v2/posts?search=' + this.searchFieldInput.value)

      .then(response => response.json())
      .then(result_from_endpoint_posts => {

        fetch('https://conape.go.cr/wp-json/wp/v2/pages?search=' + this.searchFieldInput.value)

          .then(response => response.json())
          .then(result_from_endpoint_pages => {

            var combineResultsFromPagesAndPosts = result_from_endpoint_posts.concat(result_from_endpoint_pages);

            this.resultsDiv.innerHTML = `
              <h2>General information</h2>
               ${combineResultsFromPagesAndPosts.length ? ' <ul>' : '<p>No general information matches that search.</p>'}
               ${combineResultsFromPagesAndPosts.map(item => `<li><a href="${item.link}">${item.title.rendered}</a></li>`).join('')}
               ${combineResultsFromPagesAndPosts.length ? ' </ul>' : ''}
               `;
            this.isSpinnerVisible = false;

          })
      })
      .catch(error => console.error(error));

  }
```

In this part of the js file in this function **getResult** This is an example in an **Asynchronous** best way 

```
getResults() {

    // Fetch posts and pages with search query
    
    const posts_getJSON = fetch(`https://conape.go.cr/wp-json/wp/v2/posts?search=${this.searchFieldInput.value}`).then(response => response.json());
    const pages_getJSON = fetch(`https://conape.go.cr/wp-json/wp/v2/pages?search=${this.searchFieldInput.value}`).then(response => response.json());

    // Wait for both promises to resolve before continuing
    Promise.all([posts_getJSON, pages_getJSON]).then(([posts, pages]) => {
      // Combine posts and pages into one array
      const combineResults = posts.concat(pages);

      // Set the HTML content of the results div with a template literal

      //Note:we are using "map" to make a new version of the array from the result from the endpoint
      this.resultsDiv.innerHTML = `
      <h2 class="search-overlay__section-title">General Information</h2>
      ${combineResults.length ? '<ul class="link-list min-list">' : '<p>No general information matches that search </p>'}  
      ${combineResults.map(item => `<li><a href="${item.link}">${item.title.rendered}</a></li>`).join('')}
      ${combineResults.length ? '</ul>' : ''}
    `;

      // Hide the spinner
      this.isSpinnerVisible = false;
    }).catch(() => {
      // If there's an error, show an error message in the results div
      this.resultsDiv.innerHTML = '<p>Unexpected error; please try again</p>';
    });

  }

```

**Know this is the complete Search.js**

```
// 1. Class declaration and constructor
// This class represents a search functionality and its constructor initializes all the necessary properties and elements that the search feature will need.

class Search {
  constructor() {
    // This property references the search input field by its ID, "search-term".
    this.searchFieldInput = document.querySelector("#search-term");
    // This method binds the "typingLogic" method to the "keyup" event of the search input field.
    this.events();
    // This property holds a reference to the timer used to avoid making server requests on every keydown event.
    this.typingTimer;
    // This property references the search results div by its ID, "search-overlay__results".
    this.resultsDiv = document.querySelector("#search-overlay__results");
    // This property keeps track of whether the spinner animation is currently visible or not.
    this.isSpinnerVisible = false;
    // This property stores the previous value of the search input field to compare it to the current value and avoid unnecessary requests.
    this.previousValue;
  }

  // 2. Events
  // This method binds the "typingLogic" method to the "keyup" event of the search input field.
  events() {
    this.searchFieldInput.addEventListener("keyup", this.typingLogic.bind(this));
  }

  // 3. Methods
  // This method handles the logic of the search functionality based on the user input and makes the necessary requests to the server.
  typingLogic() {
    if (this.searchFieldInput.value != this.previousValue) {
      clearTimeout(this.typingTimer); //This reset the timer instead sending request to our server every time we active the event keydown
      if (this.searchFieldInput.value) {
        if (!this.isSpinnerVisible) {
          // This displays the spinner animation when the user is typing in the search input field.
          this.resultsDiv.innerHTML = '<div class="lds-ripple"><div></div><div></div></div>';
          this.isSpinnerVisible = true;
        }
        // This sets a timer to delay the server request to avoid making it on every key press.
        this.typingTimer = setTimeout(this.getResults.bind(this), 2000);
      } else {
        // This clears the search results and hides the spinner animation if the user clears the search input field.
        this.resultsDiv.innerHTML = '';
        this.isSpinnerVisible = false;
      }
    }
    // This updates the previousValue property with the current value of the search input field to compare it to the next input.
    this.previousValue = this.searchFieldInput.value;
  }

  // This method makes the server request and displays the search results.
  getResults() {

    // Fetch posts and pages with search query
    
    //External Domain https://conape.go.cr/
    const posts_getJSON = fetch(`https://conape.go.cr/wp-json/wp/v2/posts?search=${this.searchFieldInput.value}`).then(response => response.json());
    const pages_getJSON = fetch(`https://conape.go.cr/wp-json/wp/v2/pages?search=${this.searchFieldInput.value}`).then(response => response.json());
    
    //Internal Domain 
    // const posts_getJSON = fetch(`${fromPhpFileWithVariablesToShareInJsFiles.root_url}/wp-json/wp/v2/posts?search=${this.searchFieldInput.value}`).then(response => response.json());
    // const pages_getJSON = fetch(`${fromPhpFileWithVariablesToShareInJsFiles.root_url}/wp-json/wp/v2/pages?search=${this.searchFieldInput.value}`).then(response => response.json());

    // Wait for both promises to resolve before continuing
    Promise.all([posts_getJSON, pages_getJSON]).then(([posts, pages]) => {
      // Combine posts and pages into one array
      const combineResults = posts.concat(pages);

      // Set the HTML content of the results div with a template literal

      //Note:we are using "map" to make a new version of the array from the result from the endpoint
      this.resultsDiv.innerHTML = `
      <h2 class="search-overlay__section-title">General Information</h2>
      ${combineResults.length ? '<ul class="link-list min-list">' : '<p>No general information matches that search </p>'}  
      ${combineResults.map(item => `<li><a href="${item.link}">${item.title.rendered}</a></li>`).join('')}
      ${combineResults.length ? '</ul>' : ''}
    `;

      // Hide the spinner
      this.isSpinnerVisible = false;
    }).catch(() => {
      // If there's an error, show an error message in the results div
      this.resultsDiv.innerHTML = '<p>Unexpected error; please try again</p>';
    });

  }

}

// This exports the Search class to be used in other modules.
export default Search;

```
**If you need to add custom post types in the result, you have to create custom json result. So go to point 9 to learn more about REST API**

### [Traditional WordPress searching in case the user doesn't have access to javascript using the search page](https://github.com/deanminik/wp-full/commit/57b6bba0113d09b8cc748c1eb61664dfe2002217)
