# ExyCSS - Setup
The setup of the framework on your site is simple. There is two ways and you can choose yours.  
We are going to download the framework files (CSS and JavaScript) and import Roboto Font and Material Icons (This last is optional but recommended).
# First method : minified CSS
If you want to directly start with a minimalist file, then [download the .zip file](https://exybore.becauseofprog.fr/download/exycss.zip) and extract it in your directory. It will be like this :  
```
MySite/
  |
  |- css/
  |   |
  |   |- exy.css
  |   |- exy.min.css
  |
  |- js/
  |   |
  |   |- exy.js
  |   |- exy.min.js
  |
  |- index.html
```
Time to start our website. Go to the main page and put this basic code :  
```html
<!DOCTYPE html>
<html>
  <head>
    
    <!-- Import the stylesheet and script -->
    <link rel="stylesheet" href="css/exy.min.css" type="text/css" />
    <script type="text/javascript" href="js/exy.min.js"></script>

    <!-- Let's import the font and the icons -->
    <link href="https://fonts.googleapis.com/css?family=Roboto:300,400,400i,500,700,900" rel="stylesheet">
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />

    <!-- Meta who make the website responsive -->
      <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <!-- Charset meta -->
    <meta charset="utf-8" />
  
  </head>
  
  <body>
    
    <!-- The website's code here -->

  </body>
</html>
```

# Second method : all package
If you want to have a complete look of all the framework, then [download the complete pack](https://exybore.becauseofprog.fr/download/exycss-complete.zip) and extract it in your website's directory. It will be like this :  
```
MyWebsite/
    |
    |- components/
    |        |
    |        |- buttons.css
    |        |- footer.css
    |        |- header.css
    |        |- text.css
    |        |- tools.css
    | 
    |- fundamentals/
    |       |
    |       |- basehtml.css
    |       |- borders.css
    |       |- color.css
    |       |- grid.css
    |
    |- javascript/
    |      |
    |      |- nav.js
    |
    |- media/
    |    |
    |    |- images.css
    |
    |- index.html
```
Time to start our website. Go to the main page and put this basic code :  
```html
<!DOCTYPE html>
<html>
  <head>
    <title>ExyCSS Showcase</title>

    <!-- Import stylesheets -->
    <link rel="stylesheet" type="text/css" href="media/images.css">
    <link rel="stylesheet" type="text/css" href="components/text.css">
    <link rel="stylesheet" type="text/css" href="components/buttons.css">
    <link rel="stylesheet" type="text/css" href="components/tools.css">
    <link rel="stylesheet" type="text/css" href="components/header.css">
    <link rel="stylesheet" type="text/css" href="components/footer.css">
    <link rel="stylesheet" type="text/css" href="fundamentals/basehtml.css">
    <link rel="stylesheet" type="text/css" href="fundamentals/color.css">
    <link rel="stylesheet" type="text/css" href="fundamentals/grid.css">
    <link rel="stylesheet" type="text/css" href="fundamentals/borders.css">

    <!-- Import JavaScript files -->
    <script src="javascript/nav.js" type="text/javascript"></script>

    <!-- Import the font and the icons -->
    <link href="https://fonts.googleapis.com/css?family=Roboto:300,400,400i,500,700,900" rel="stylesheet">
    <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons" />

    <!-- Meta who make the website responsive -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <!-- Charset meta -->
    <meta charset="utf-8" />
  </head>

  <body>

    <!-- Our website's code here -->

  </body>
</html>
```
  
Now it's time to start our website ! You just have to refer to the documentations on the menu located at the right.  
Be careful when you read the fundamentals : they're very important for the framework comprehension !