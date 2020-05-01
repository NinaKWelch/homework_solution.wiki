**NOTE FOR STUDENTS: DON'T USE THIS PAGE FOR TUTORIAL. THIS PAGE IS FOR ME TO WRITE THE TUTORIALS BEFORE I POST ADDITIONAL MATERIAL TO THE MAIN PAGE**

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

6. Save your document

Your footer should look like this

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588319128/web_5_jhpm4k.png)