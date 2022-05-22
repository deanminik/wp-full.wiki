# We are using basic files to start a new plugin shared by the tutorial

Then we need to install the dependencies inside your plugin folder 

To call the package.json file
```
npm init -y 
```
<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1vfZxYB_n1cnypibHITzw_PjCjiQfLyKB">

To use the WordPress tools using the node models
```
npm install @wordpress/scripts
```
<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1VfxhL_IbinDeqVxQqiTA1SMN2l1FV5iQ">

Then open the package json file 
at this inside the scripts object
"build": "wp-scripts build",
    "start": "wp-scripts start",

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1FXx50XgQwcJNx4Y5ILO37qfUh-MqZQST">

Finally
npm run start  

If you get an error like this:
"Watchpack Error (watcher): Error: ENOSPC: System limit for number of file watchers reached, watch "
And also it is not watching, just close all taps and close  visual code 

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1BOCnFtpAe4rAQ-_pms_Dk0bUlOll0ob_">

<img height=100% width=100% src="https://drive.google.com/uc?export=view&id=1XMi0A3UKuPXnRvmp3eNvhi18W2c3A28j">

Go to wordpress dashboard and activate our plugin 