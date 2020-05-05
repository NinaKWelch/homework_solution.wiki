**NOTE FOR STUDENTS: DON'T USE THIS PAGE FOR TUTORIAL. THIS PAGE IS FOR ME TO WRITE THE TUTORIALS BEFORE I POST ADDITIONAL MATERIAL TO THE MAIN PAGE**

# Page 2

1. Copy the footer code from _index.html_ and use it to replace the footer on _page2.html_

2. Copy the `header` and `nav` tags with classes from _index.html_ to _page2.html_ (don't replace the links though)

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

3. Save your document

4. View the changes to the page 2 layout in your browser

You will notice that nothing has changed! This is because we haven't linked the stylesheet to _page2.html_ yet

5. Add the link to stylesheet at the `head` of _page2.html_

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

- When the link starts with two period marks (`../`), it means that the file you are linking to is in a different folder and you have to go back one folder to establish a link. For example, the path form _page2.html_ to _index.html_ is **page2.html > _pages_ folder > _css_ folder > main.css** because _page2.html_ file is in the _pages_ folder
 
6. 