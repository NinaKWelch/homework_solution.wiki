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

`div` and `span` are non-semantic, but still very useful for layout purposes.

- `div` is a [block-level element](https://www.w3schools.com/html/html_blocks.asp) that is often used to style blocks of content
- `span` is an inline element that you can use to style parts of a text


### IDs

I've added the `id="gallery"` just for demonstrative purposes. Usually it is better not to use ids for styling because their place in the [CSS specificity hierarchy](https://www.w3schools.com/css/css_specificity.asp).

Their use is also limited, because the **same** id can only be used **once** in a document, whilst same class names can be used many times over.

Why are ids used?

One way would be to use the id for navigating your page. Let's say your page has tons of content. You could add a link like `<a href="#gallery">Go to Gallery</a>` to your code. When this link is clicked, the page would scroll to the gallery section.

Also, if you had hundreds of images in your gallery, adding the code manually would be a pain. Instead, you would use JavaScript to create the content dynamically. In this case the id can be used to find the section, where the images should be added.

6. Save your document

If you view the changes, you will see that the images are huge and they break the layout. This is because we have removed the `width` attribute and now the images are displayed in their original size.

7. Go to _main.css_

8. 