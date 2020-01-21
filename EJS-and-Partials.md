# What is EJS?
Ejs is a library available on NPM. It enables building composite pages via the use of an .ejs file extension. By using `res.render(some file.ejs)`, we can "render" a page via a collection of partial pages, templates, etc. These are known as views. through the use of EJS, we are introduced to the concept and practice of server-side rendering.
## The views directory.
EJS requires the creation of a `/views` directory in the root folder. It can most likely be reconfigured to look for any directory, but views is the default. In here is where we are going to stick our "html" from now on. HTML is in "" beacuse they are no longer .html files, but rather .ejs. (They read almost the same). 
## Rendering
How do we get content to display to the user? Very simply, you can just `res.render(.ejs file)`. Because of EJS, .render() automatically looks in the views directory, so no need to put an absolute path or anything. 

## <%stuff%>
The `<%` and `%>` characters are used in .ejs files to escape HTML syntax. From here is it basically JS, but what we use it for is partial injection. 