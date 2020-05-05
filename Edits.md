**NOTE FOR STUDENTS: DON'T USE THIS PAGE FOR TUTORIAL. THIS PAGE IS FOR ME TO WRITE THE TUTORIALS BEFORE I POST ADDITIONAL MATERIAL TO THE MAIN PAGE**

# Page 2

1. Copy the footer code from _index.html_ and use it to replace the footer on _page2.html_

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

You will notice that nothing has changed! This is because we haven't linked the stylesheet to _page2.html_ yet

6. Add the link to stylesheet at the `head` of _page2.html_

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

Noticed that the link is different than in _index.html_. There is an additional period mark at the start. This has to do with our folder structure:

- When the link starts with one period mark (`./`), it means that the file you are linking to is at the same folder that the document you are linking it from. For example, the path form _index.html_ to _main.css_ is **index.html > _css_ folder > main.css** because _index.html_ file and _css_ folder are both in the root folder

- When the link starts with two period marks (`../`), it means that the file you are linking to is in a different folder and you have to go back one folder to establish a link. For example, the path form _page2.html_ to _main.css_ is **page2.html > _pages_ folder > _css_ folder > main.css** because _page2.html_ file is not in the root folder
 
7. Save your document

8. View the changes to the page 2 layout in your browser

Now the changes should have taken place and your header and footer have the styles that were added earlier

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
</section>
```

The [figure](https://www.w3schools.com/tags/tag_figure.asp) is semantic HTML tag and specifies self-contained content, like photos and videos.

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

This is another way to build a gallery, but with **fixed** width and height for media elements. Because we are using [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) for layout, we must prevent the flex sizing of child elements with `flex: none;`.

To make the video larger on tablet and larger screens, we can use media queries. Just remember to keep the right ratio.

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

Your page 2 should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_500/v1588665640/web_8_igk60i.png) ![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_375/v1588665894/mobile_2_foxqla.png)
***



![]()

![]()

![]()