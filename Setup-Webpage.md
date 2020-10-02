# Basic Files

Create a few basic files to get started.  Here's an example folder structure with HTML/CSS/JS files:

```
+-- index.html
+-- js
|   +-- scripts.js
+-- css
|   +-- styles.css

```

# HTML Page

Here's a basic template for the `index.html` page using the above folder structure, with an additional reference to the jQuery library.

```
<!doctype html>

<html lang="en">
    <head>
        <meta charset="utf-8">

        <title></title>
        <meta name="description" content="">
        <meta name="author" content="">

        <link rel="stylesheet" href="css/styles.css?v=1.0">
    </head>

    <body>
    
        <script src="https://code.jquery.com/jquery-3.5.1.min.js" integrity="sha256-9/aliU8dGd2tb6OSsuzixeV4y/faTqgFtohetphbbj0=" crossorigin="anonymous"></script>
        <script src="js/scripts.js"></script>
    </body>
</html>
```