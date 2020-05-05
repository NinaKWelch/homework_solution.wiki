**NOTE FOR STUDENTS: DON'T USE THIS PAGE FOR TUTORIAL. THIS PAGE IS FOR ME TO WRITE THE TUTORIALS BEFORE I POST ADDITIONAL MATERIAL TO THE MAIN PAGE**

# Page 2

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

# That's it! Your homework is complete.

Some extras coming soon...