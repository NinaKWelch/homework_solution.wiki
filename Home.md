# Step by step guide to completing the module 2 homework

Before you start, check out the demo at at https://ninakwelch.github.io/homework_solution/.

Take a minute to play around resizing the screen or use the Chrome Dev Tools to see how the layout looks on different screens. You can do this by clicking on the **Device Toolbar** icon on top left of the toolbar.

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_600/v1588216200/devtools_1_aerupc.png)

Once you are ready to start coding, open the homework starter code in your code editor (VSCode). The starter code was sent to you via email on 28.04. The instructions how to set up are also in the email.

## Folder Structure

It is important to keep your project organised, so it is easy to manage. When you open the project, your project should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/v1588217120/folders_f6renp.png)

The _index.html_ (your homepage) should always be at the root folder. Root folder is the folder that contains all the folders and files for your project. I have called it _homework_. All the the pages can be inside another folder. Here we have the second page inside the _pages_ folder.

You can open and close the folders by clicking on them.

### Create a new CSS folder

- Click on the _index.html_ file in the menu to make sure you are at the root folder level (it should get highlighted in blue)

- Click on the _New Folder_ icon (you can see it in the pic above), name the new folder **css** and hit enter to save

- When **css** folder is highlighted in blue, click on the _New File_ icon, name the new file _main.css_ and hit enter to save

When you save the file it will also open in you code editor. At this point your set up should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588218646/vscode_1_jykztc.png)


***

## Now that everything is set up, let's add some styles!

***


### Resets and Globals

1. Add this reset to your _main.css_ file

```
/* CSS RESETS */
*,
*::before,
*::after {
   box-sizing: border-box; 
}
```