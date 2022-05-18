Welcome to the wp-full wiki!

## Dependencies 

### Install node
It is useful to install node in your computer, to use some packages for example this one. 
https://www.npmjs.com/package/@wordpress/scripts
<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1hV56SfDKG0imITBowPrYucne7tDkxXSe">

The reason is to use jsx like react and with some packages, we can create a method to build jsx to js.

### After node installation  
Select the directory to add the dependencies from node, so open the terminal inside that directory and add the following commands

```
npm init -y
```   

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1dA80ryR3hT474awzBHIUcqfsB2D07HKy">


Then npm install @wordpress/scripts --save-dev
--save-dev this is to mark as a dev dependency 

```
npm install @wordpress/scripts --save-dev
```

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1rdCwPi-CxZ6Rq0cf55nlfUZN8xz-BADP">
<br/>
<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1CoVjfZQBti0C79suq1pHWOGkW9-4z7zb">

Then create a directory called src

```
npm run start 
```

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=16Pr7X_JnChfjoc_WsZZwVm7olJ8eQres">

start to read all saved changes and create the build directory that contains the converted jsx to js 
build to create all the stuff needs 

So if you make changes in the src this will be replicated in the build 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1lcps8pjcPc58XvRp-wiQzfOeLbasJaVM">

### On Visual Studio Code difficult to work jsx?

Go to settings json to be able to work with html inside the react js 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1aR53RkRm3VG5B5wi_scKdiLvQqhTNaO2">

### Problems reading the changes automatically from jsx to our build directory?

First, if you tried to use npm run start after installation and constructor of build command. And it is not working, start with the following steps. 

Install the **watch**via npm. 
It checks all the files inside a directory and when you change something or on-save, it will re-run all the scripts inside package.json. So steps -
Install watch by "npm install watch"

```
npm install watch
```
When watch is installed, add "watch": "watch 'npm run build' ./directory-you-want-to-track"

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1f2A325yaUmi_6LtHWHbWqkpMzq6v10dh">
Run "npm run watch"

```
npm run watch
```

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=13meVAPUUI3lh9KH9AOmuJgoPnt6EpX6B">


