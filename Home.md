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
# Now that everything is set up, let's add some styles to the Homepage!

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

`serif` and `sans-serif` are supported by all, so one of them should always be your final fallback.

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

## Image Gallery

1. Go to _index.html_

2. Replace the `div` element around images with `section` tag

3. Give the `section` element an `id` of `gallery` with classes of `flex-container` and `image-gallery`

4. Remove the `width` attributes form `img` tags

5. Change the `alt` attribute for the images so that it [better describes what is in the picture](https://www.w3schools.com/tags/att_img_alt.asp)

```
<section id="gallery" class="flex-container image-gallery">
  <img src="./img/pic1.jpeg" alt="whaleshark">
  <img src="./img/pic2.jpeg" alt="badger">
  <img src="./img/pic3.jpeg" alt="cow">
</section>
```

`section` is a [semantic element](https://www.w3schools.com/html/html5_semantic_elements.asp), just like `header`, `main`, `footer` and `img`. All these give the browser and search engines a better idea about the content of your page. 

`div` and `span` are non-semantic, but still very useful for layout purposes:

- `div` is a [block-level element](https://www.w3schools.com/html/html_blocks.asp) that is often used to style blocks of content
- `span` is an inline element that you can use to style parts of a text

***
### IDs

I've added the `id="gallery"` just for demonstrative purposes. Usually it is better not to use ids for styling because of their place in the [CSS specificity hierarchy](https://www.w3schools.com/css/css_specificity.asp).

The use of ids is also limited - the **same** id can only be used **once** in a document, whilst same class names can be used many times over.

Why are ids used?

One way would be to use the id for navigating your page. Let's say your page has tons of content. You could add a link like `<a href="#gallery">Go to Gallery</a>` to your code. When this link is clicked, the page will scroll to the gallery section.

Also, if you had hundreds of images in your gallery, adding the code manually would be a pain. Instead, you would use JavaScript to create the content dynamically. In this case the id can be used to find the section, where the images should be added.
***

6. Save your document

If you view the changes, you will see that the images are huge and they break the layout. This is because we have removed the `width` attribute and now the images are displayed in their original size.

7. Go to _main.css_

8. Add these css selectors, properties and classes

```
/* IMAGE GALLERY */
.image-gallery {
    flex-wrap: wrap; 
    align-items: center; 
}

.image-gallery img {
    width: 100%;   
}
```

Because our `section` element has two classes - `flex-container` and `image-gallery`, we do not need to write the same properties twice. By combining the two classes we are writing [DRY CSS](https://teamtreehouse.com/library/dry-css) like pros!

Also, we are so on trend, as our approach to design is [mobile first](https://teamtreehouse.com/library/using-a-mobile-first-approach) - start with the mobile layout and then use [media queries](https://www.w3schools.com/css/css_rwd_mediaqueries.asp) to change the layout for larger screens.

Let's do that now!

9. Add a media query for with a breakpoint of 700px 

10. Use css selectors, properties and values to change the layout for larger screens

```
/* larger screens */
@media only screen and (min-width: 700px) {
    .image-gallery {
        margin: 70px 0;
    }

    .image-gallery img {
        width: 25%; 
        margin-right: 3%; 
    }

    .image-gallery img:nth-of-type(2) {
        order: 2; 
        margin-right: 0; 
    }

    .image-gallery img:nth-of-type(3) {
        order: 1; 
    }
}
```

On **mobile screens**, our images are as wide as the screen and stacked on top of each other. 

Because the image width property value is in **percentages**, the width of the image will adjust to the size of the screen and can never be wider that the screen (100% is equal to the width of the container). However, the container can also be the parent element. 

For example, if we have a parent `div` with a width property of 50% and then a child `div` with a width property of 50%, the child will be half of the width of the parent.

On **larger screens** each of our images have a width of 25% in relation to the screen width. In addition we have a right margin of 3% to separate the images form each other. Because I have used percentages for the margin, it will change in the same proportion as the images.

Here is good to point out that [CSS styles are cascading](https://teamtreehouse.com/library/the-cascade-importance). You can use this to your advantage by writing default styles and then modifying them further down the line.

In this case, I have set a default right margin to all images, but right after it, I have removed the margin from the last image: `.image-gallery img:nth-of-type(2) { margin-right: 0; }`. Why? Because if there is a right margin for the last image, the alignment will be slightly off.

But why is the second image (`img:nth-of-type(2)`) the last image?

If you look at the [design wireframe](https://blog.teamtreehouse.com/learn-to-wireframe) for the homework, you will see that the image of a cow should be in the center. However, if you look at the code, the cow is the last image.

With Flexbox, we can [switch the order of the child elements](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) as we have done here.

11. Save your document

Your image gallery should look like this on larger screens

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588317611/web_4_imqz5y.png)
***

## Footer

Last, but not least, let's jazz up the footer!

1. Go to _index.html_

2. Wrap the heart symbol inside a `span` element with a class of 'heart'

```
<p>Made with <span class="heart">&hearts;</span> by Code First Girls &copy; 2019</p>
```

You can include [unicode symbols](https://www.w3schools.com/charsets/ref_utf_symbols.asp) in your text and style them like you would style your text. If you like [emojis](https://www.w3schools.com/charsets/ref_emoji.asp), you can add them the same way, but with emojis, you can only change the size.

3. Save the document

4. Go to _main.css_

5. Add these css selectors, properties and classes

```
/* FOOTER */
footer.flex-container {
    background-color: black;
    padding: 50px 0;
    color: white;
    font-size: 0.85em;
}

footer p span.heart {
    font-size: 1.7em;
    color: red;
}
```

Here, I have used the `footer` as part of the selector. Alternatively, I could have created another class and used that instead. 

For the `span` element, adding a class is sensible, as you may have other `span` tags in your footer paragraph, so without the `heart` class, the style would apply to all `span` tags inside the `footer` element.

For the `font-size` I have used `em` units. Ems are [Relative length units](https://www.w3schools.com/cssref/css_units.asp) just like percentages. As our default `font-size` is set to `16px`, 0.85em = 16px x 0.85, which is 13.6px.

Using a fixed unit for your default font-size and relative units for the rest is handy, if you ever want to change the default font-size, all the others will change in the same proportion. One change to change them all!

6. Save your document

Your footer should look like this

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588319128/web_5_jhpm4k.png)
***

### Congratulations, you have completed the homework for the homepage!
***

# Let's do Page 2!

1. Copy the `footer` code from _index.html_ and use it to replace the `footer` on _page2.html_

2. Add the `container` class to your `main` element on _page2.html_

```
<main class="container">
  //...
</main>
```

3. Copy the `header` and `nav` tags with classes from _index.html_ to _page2.html_ (don't replace the links though)

```
<header class="topbar">
  <!-- Nav -->
  <nav class="main-navigation">
    <ul>
      <li><a href="../index.html">Home</a></li>
      <li><a href="http://www.google.com" target="_blank">Google</a></li>
    </ul>
  </nav>
</header>
```

4. Save your document

5. View the changes to the page 2 layout in your browser

You will notice that nothing has changed! This is because we haven't linked the stylesheet to _page2.html_.

6. Add the stylesheet with a `link` element to the `head` element on _page2.html_

```
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>HTML Homework</title>
  <!-- stylesheet -->
  <link rel="stylesheet" href="../css/main.css">
</head>
```

Noticed that the `href` attribute is a little different than in _index.html_. There is an additional **period mark** at the start. This has to do with our folder structure:

- When the link starts with one period mark (`./`), it means that the file you are linking to is in the same folder that the document you are linking it from. For example, the path form _index.html_ to _main.css_ is **index.html > _css_ folder > main.css** because _index.html_ file and _css_ folder are both in the root folder

- When the link starts with two period marks (`../`), it means that the file you are linking to is in a different folder and you have to go back one folder to establish a link. For example, the path form _page2.html_ to _main.css_ is **page2.html > _pages_ folder > _css_ folder > main.css** because _page2.html_ file is not in the root folder
 
7. Save your document

8. View the changes to the page 2 layout in your browser

Now the changes should have taken place and your header and footer have the styles that were added earlier.

## Page 2 Hero 

1. Remove the `article` element, the `hr` element and the second `p` element form the hero on _page2.html_

2. Wrap the `h2` element and the first `p` element inside a `div`

3. Wrap this `div` inside another `div` with classes of `hero` and `hero-image`

```
<div class="hero hero-image">
  <div>
    <h2>Welcome to Page 2!</h2>
    <p>
      Lorem ipsum dolor sit amet consectetur adipisicing elit. Enim nemo dolor consequatur fugit voluptatem facilis
      saepe iure debitis distinctio cum libero atque laborum perferendis, officia quo quod eum, velit corrupti.
    </p>
  </div>
</div>
```

4. Save your document

5. View the changes to the page 2 layout in your browser

Your page 2 should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588662010/web_6_f1qbpi.png)
***

6. Open main.css

7. Add a `hero-image` class selector with properties and values:

```
/* HERO */
.hero-image {
    background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url("../img/pic1.jpeg");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
```

4. Save your document

5. View the changes to the page 2 layout in your browser

The image of a whale shark should now be in the background and if you narrow your browser window, the image will be responsive and the height of the hero will adjust with the text.

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_500/v1588662720/web_7_pg8yfr.png) ![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_375/v1588662706/mobile_1_wgxder.png)
***

You can read more about responsive images and backgrounds [here](https://www.w3schools.com/css/css_rwd_images.asp).

The `linear-gradient` value of `background-image` property adds a scrim over the image so the text becomes more visible. There is no transition from one colour to another though, because the same colour is used at both ends. More about this property [here](https://www.w3schools.com/css/css3_gradients.asp).

## Video

1. Remove the `width` and `height` attributes form the `video` element on _page2.html_

2. Wrap the `video` element inside a `figure` element

3. Wrap the `figure` element inside a `section` element with an `id` of `media` and classes of `flex-container` and `media-gallery`

```
<section id="media" class="flex-container media-gallery">
  <figure>
     <video controls>
       <source src="../video/movie.mp4" type="video/mp4">
     </video>
  </figure>
</section><!-- end of media -->
```

The [figure](https://www.w3schools.com/tags/tag_figure.asp) is a semantic HTML tag and specifies self-contained content, like photos and videos.

4. Save your document

5. Open _main.css_

6. Add these CSS selectors, properties and values:

```
/* MEDIA GALLERY */
.media-gallery {
    margin: 50px 0;
}

.media-gallery figure {
    flex: none;
}

.media-gallery video {
    width: 320px; 
    height: 180px;
}
```

This is another way to build a gallery, but with **fixed** width and height for media elements. Because we are using [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) for layout, we must prevent the flex sizing of child elements with `flex` property value of `none`.

To make the video bigger on larger screens, we can use media queries. Just remember to keep the right ratio.

```
/* LARGER SCREENS */
@media only screen and (min-width: 700px) {
  .media-gallery video {
     width: 480px;
     height: 270px;
  }
}
```

7. Save your document

8. View the changes to the page 2 layout in your browser

Your video on page 2 should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_500/v1588665640/web_8_igk60i.png) ![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_375/v1588665894/mobile_2_foxqla.png)
***

## Table

1. Add a class of `table-alternate-row` to the `table` element on _page2.html_

2. Replace the `div` that wraps the `table` element with a `section` element and give it an `id` of `poll` and class of `flex-container`

3. Add a class of `text-center` to the `thead` element

```
<section id="poll" class="flex-container">
  <table class="table-alternate-row">
    <thead class="text-center">
       //...
    </thead>
    <tbody>
      //...
    </tbody>
  </table>
</section><!-- end of poll -->
```

4. Save your document

5. Open _main.css_

6. Add these CSS selectors, properties and values:

```
/* TABLE */
.table-alternate-row {
    margin-bottom: 50px; 
}

.table-alternate-row,
.table-alternate-row td {
    border: 1px solid gray;
    border-collapse: collapse;
}

.table-alternate-row td,
.table-alternate-row th {
    font-size: 0.8em;
    padding: 0.5em 1em;
}

.table-alternate-row th {
    color: black;  
}

.table-alternate-row tbody tr:nth-of-type(odd) {
    background-color: #444; 
    color: lightgray; 
}
```

Because we are adding borders around the table and around the cells, we need to use the `border-collapse` property with a value of `collapse` to remove the double borders.

The `.table-alternate-row tbody tr:nth-of-type(odd)` descendant selector selects every **odd numbered** (1, 3, 5...) `tr` element that is a **descendant** of `tbody` element that has a **parent** element with a class of `table-alternate-row`.

You can find a comprehensive list of all the CSS selectors [here](https://www.w3schools.com/cssref/css_selectors.asp).

7. Save your document

8. View the changes to the page 2 layout in your browser

Your table on page 2 should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588668570/web_9_vic9aj.png)
***

### That's it! Your homework is complete. Continue with some [extra features](https://github.com/NinaKWelch/homework_solution_extras/wiki)
***

## Demo

https://ninakwelch.github.io/homework_solution/

## Links

- [completed index.html](https://github.com/NinaKWelch/homework_solution/blob/master/index.html)
- [completed page2.html](https://github.com/NinaKWelch/homework_solution/blob/master/pages/page2.html)
- [completed main.css](https://github.com/NinaKWelch/homework_solution/blob/master/css/main.css)