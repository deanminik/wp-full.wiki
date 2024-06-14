# How to Work with SASS for CSS

Hi! To work with SASS on your computer, please follow these recommendations:

## 1. Install Node.js on Your Computer
- Visit the [Node.js website](https://nodejs.org/en/) and download the installer for your operating system.
- Follow the installation instructions to set up Node.js.

![Node.js Logo](https://nodejs.org/static/images/logo.svg)

## 2. Set Up Your SASS Project
- Open your terminal and navigate to the folder where you want to set up SASS.

### Initialize a `package.json` File
- Run the following command to create a default `package.json` file:
    ```sh
    npm init -y
    ```

![Package.json Icon](https://img.icons8.com/color/48/000000/npm.png)

### Install SASS
- Run the following command to install SASS as a development dependency:
    ```sh
    npm install sass --save-dev
    ```

![SASS Logo](https://github.com/deanminik/wp-full/assets/43184649/51e1548d-80a3-40a4-87c2-083a8f9121f8)


- After installation, you will see a `node_modules` directory and a `package.json` file in your project folder.

## 3. Compile SASS to CSS
- To watch for changes in your SASS files and compile them to CSS, use the following command:
    ```sh
    npx sass --watch custom.scss:custom.css
    ```

![Terminal Icon](https://img.icons8.com/color/48/000000/console.png)

## Additional Tips:
- **Use Variables:** SASS allows you to define variables for colors, fonts, and other CSS properties, making your styles more manageable.
    ```scss
    $primary-color: #3498db;
    body {
        background-color: $primary-color;
    }
    ```
- **Nesting:** SASS supports nesting, which helps keep your styles organized.
    ```scss
    nav {
        ul {
            margin: 0;
            padding: 0;
            list-style: none;
            li { display: inline-block; }
        }
    }
    ```
- **Mixins:** Reuse common patterns with mixins.
    ```scss
    @mixin border-radius($radius) {
        -webkit-border-radius: $radius;
           -moz-border-radius: $radius;
            -ms-border-radius: $radius;
                border-radius: $radius;
    }
    .box { @include border-radius(10px); }
    ```

## Resources
- [SASS Documentation](https://sass-lang.com/documentation)
- [Node.js Documentation](https://nodejs.org/en/docs/)
