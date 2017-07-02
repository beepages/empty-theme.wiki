# Getting started
[Download the empty theme](https://github.com/beepages/empty-theme) and extract to your `/theme/current/` folder to get the required files for your theme.

# Basics

Before files are shown, they are parsed by BeePages for file references and parameter accesses. The main theme files are the starting point for the theme to display what is desired. It can load other files and parameters from there. Every file is checked for file references as they are loaded.

### Main files
* `home.html` The landing page of your theme
* `post.html` Provides the layout for posts
* `page.html` Provides the layout for normal pages
* `glossary.html` The layout for the post listing page
* `notfound.html` Loads when a URL cannot be found
* `style.html` A placeholder CSS file
* `scripts/glossary.js` Loads the post list data to be displayed

### Configuration files
* `theme.bzt` Lists the generators (files that are parsed by BeePages to be displayed)
* `config.json` Name, author, and version of your theme, along with parameters specific to your theme

# Loading files
You can load any file to be synchronously inserted into your file, using `[[file/path/here.ext]]`
Use `[[::filename.ext]]` to load files that are in the same directory as the current file. `[[::` is the references the current folder instead of the root folder.

# Parameters
Parameters are accessed using `{{parameterName}}` and are inserted when your file is loaded. Parameters are defined in the route file in the root folder (loads pieces of the URL), or in `config.json`.
Predefined parameters include
* `{{postID}}` The ID of the post that is to be loaded
* `{{SITENAME}}` The name of the site using the theme
* `{{pageName}}` The name of the page / post

# Loading from the `data/` folder
Instead of using `[[./data/my_file.ext]]` there is a shortcut \``my_file.ext`\`