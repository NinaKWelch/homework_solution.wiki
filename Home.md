# Step by step guide to completing Module 2 homework

Before you start, check out the demo at at https://ninakwelch.github.io/homework_solution/.

Take a minute to play around resizing the screen or use the Chrome Dev Tools to see how the layout looks on different screens. You can do this by clicking on the **Device Toolbar** icon on top left of the toolbar.

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_600/v1588216200/devtools_1_aerupc.png)

When you are ready to start coding, open the homework starter code in your code editor (VSCode). The starter code was sent to you via email on 28.04. The instructions how to set up are also in the email.

## Folder Structure

It is important to keep your projects organised, so having separate folders for your pages, images, css and javaScript files helps a lot. However, your _index.html_ (your homepage) should always be at the root folder.

Root folder is the folder that contains all the folders and files for your project. I have called it _homework_.

When you open the project in VSCode, your menu on the left should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/v1588217120/folders_f6renp.png)

You can open and close the folders by clicking on them.

### Create a new CSS folder

- Click on the _index.html_ file to make sure you are at the root folder level (it should get highlighted in blue)

- Click on the _New Folder_ icon (you can see it in the pic above), name the new folder **css** and hit enter to save

- When **css** folder is highlighted in blue, click on the _New File_ icon, name the new file _main.css_ and hit enter to save

When you save the file it will also open in you code editor. At this point your set up should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588218646/vscode_1_jykztc.png)

***
# Now that everything is set up, let's add some styles!

## Resets and Globals

1. Add this reset to your _main.css_ file

```
/* CSS RESETS */
*,
*::before,
*::after {
   box-sizing: border-box; 
}
```

Anything between `/* here */` is a CSS comment and will be ignored when your pages are rendered. Commenting is a good way to mark the different sections in your CSS file so they are easy to find, when you want to make changes. 

You can also comment out a section of your code, if you want to try something else, without deleting the code you have already written. 

The reset we have just written is a standard reset for [responsive layouts](https://www.w3schools.com/html/html_responsive.asp). Responsive layouts are fluid, they will change depending on the screen size. 

The `*` selector [selects all elements](https://www.w3schools.com/cssref/sel_all.asp), so here, every element on our HTML page will have a `box-sizing` property with a value of `border-box`. You can find more about box-sizing [here](https://www.w3schools.com/css/css3_box-sizing.asp).

`::before` and `::after` are [pseudo-elements](https://www.w3schools.com/css/css_pseudo_elements.asp) and they need to be specified here, so that the `box-sizing` will apply to them as well.

Using `border-box` gives us better control over our responsive layouts. If we set a `width` property for an element, then any border or padding will not make the element wider. 

2. Add some global styles to _main.css_

```
/* GLOBAL STYLES */
/* remove default margin and set default font */
body {
    margin: 0; /* set top, right, bottom and left margins all to 0 */
    font-family: Arial, Helvetica, sans-serif;
    font-size: 16px;
    color: #555;
}
```

Usually it is better to use **classes** rather than HTML elements or ids to style your content, but setting your **default font** using the `body` element is a standard practice.

The [font-family property](https://www.w3schools.com/cssref/pr_font_font-family.asp) can include many fonts - if the browser does not support the first font, it tries the next font and so on. 

`serif` and `sans-serif` are supported by all, so one of then should always be your final fallback.

3. Next, add some global class selectors that we can use more than once

```
.container {
    margin-top: 55px;
}

.flex-container {
    display: flex;
    justify-content: center;
}

.text-center {
    text-align: center;
}
```

The `flex-container` class is what we will use to center much of our content. `display: flex;` and `justify-content: center;` are properties of the [Flexbox layout](https://css-tricks.com/snippets/css/a-guide-to-flexbox/). 

4. Save your document. The shortcut for Mac is **command + S** and for Windows **ctrl + S**

## Applying styles

1. Open _index.html_ file

2. Add a link to the stylesheet in your `head` section of the document

```
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>HTML Homework</title>
  <!-- stylesheet -->
  <link rel="stylesheet" href="./css/main.css">
</head>
```

Because we are using HTML5, there is no need to add the `type="text/css"` attribute.

3. Add `container` class to the `main` element

```
<main class="container">
  //...
</main>
```

4. Add `flex-container` class to the `footer` element

```
<footer class="flex-container">
  //...
</footer>
```

5. Add a new `div` as the first child of the `main` element with classes of `hero` and `flex-container` and rearrange the code like so:

```
<main class="container">
  <div class="hero flex-container">
    <div class="text-center">
      <h1>Welcome to my first HTML page!</h1>
       <p>
          Lorem ipsum dolor sit amet consectetur, adipisicing elit. Veniam labore ullam hic doloremque est debitis
          temporibus tenetur nisi quibusdam nesciunt quo, eligendi quos error libero minus quod. Autem, sunt unde.
      </p>
    </div>
  </div><!-- end of hero -->
  //...
</main>
```

This is our **hero** section. Notice that you can use more than one class per element (we'll be adding the hero class to our styles next):

```
<div class="hero flex-container">
```

6. Save your document

7. View the changes to the layout in your browser (you should have this set up - instructions were in the email)

Your homepage should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588224218/web_1_homjtx.png)
***

## Hero 

1. Open _main.css_

2. Add these CSS selectors, properties and values:

```
/* HERO */
.hero {
    background-color: #222426;
    color: #fff;
}

.hero > div {
    max-width: 560px;
    padding: 100px 30px;
}

.hero p {
    line-height: 1.5em;
}

.hero div.text-center p {
    padding: 0 30px;
}
```

The `.hero > div` is called a [child selector](https://www.w3schools.com/css/css_combinators.asp) and here, we are using it to apply styles to only those `div` elements that are the direct descendants of the parent element with a class of `hero`. 

The `.hero p` and `.hero div.text-center p` are both [descendant selectors](https://www.w3schools.com/css/css_combinators.asp).

- `.hero p` will apply to all `p` child elements inside a parent element with a class of `hero`
- `.hero div.text-center p` selector is very specific. It will apply to any `p` child element that is found inside a parent `div` with a class of `text-center` which in turn is a child element of a parent with a class of `hero`

3. Save your document and refresh the browser window

Your homepage should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588225276/web_2_jsmwpl.png)
***

## Main Navigation

1. Open _index.html_

2. Add a `header` element with a class of `topbar`

3. Move the `nav` element inside the `header` tags and give it a class of `main-navigation` 

```
<body>
  <header class="topbar">
    <!-- Nav -->
    <nav class="main-navigation">
      <ul>
        <li><a href="./pages/page2.html">Page 2</a></li>
        <li><a href="http://www.google.com" target="_blank">Google</a></li>
      </ul>
    </nav>
  </header>
 //...
</body>
```

The `target="_blank"` attribute instructs the browser to open the link in another tab. That is useful, if you don't want people to leave your page when they click on an external link.

4. Open _main.css_ 

5. Add these css selectors, properties and values 

```
/* MAIN NAVIGATION */
.main-navigation ul {
   list-style: none; /* removes bullet points */
   display: flex;
}

.main-navigation ul li {
    margin-right: 30px;
}

.main-navigation a {
    color: rgb(85, 26, 139); /* same as #551A8B */
}

.main-navigation a:hover,
.main-navigation a:active {
    opacity: 0.7; 
}
```

We're using `display: flex;` to place the navigation links side by side - this property has to be set in the parent element (`nav`).

Links have a default colour, so you can change it by targeting the `a` element.

The link element has four states (`a:link`, `a:visited`, `a:hover` and `a:active`) and they are called [pseudo classes](https://www.w3schools.com/css/css_pseudo_classes.asp). They will always have to be applied in that order for them to work properly. However, you don't have to use them all.

I have used [rgb value](https://www.w3schools.com/colors/colors_rgb.asp) for the link colour and then `opacity` to make the link text look lighter on a white background when you hover over or click on it.

On a dark background colour, the text would look darker as opacity just adds transparency. 

4. Next, add these css selectors, properties and values

```
/* HEADER */
.topbar {
  background-color: #fff;
  position: fixed;
  top: 0;
  z-index: 1000;
  width: 100%;
  height: 55px;
}

.topbar a {
    text-decoration: none; /* removes default underline */
}
```

5. Save your document and refresh the browser window

Your homepage should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588227718/web_3_qitgd5.png)

Now, the navigation will stay at the top of the browser window even if you scroll down the page. This happens, because we have used the [fixed position property](https://www.w3schools.com/cssref/pr_class_position.asp) and then specified that the navigation should be fixed to the top.

The [z-index](https://www.w3schools.com/cssref/pr_pos_z-index.asp) can only be used with the `position` property and I've given it a very high value to make sure the navigation layer is always on top of any other content.

The fixed position pops the `header` out of the normal flow of the document, so we have to make sure our main content has enough margin on top to be fully visible when the page loads.
***


