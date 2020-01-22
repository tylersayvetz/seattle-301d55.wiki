# What is EJS?
Ejs is a library available on NPM. It enables building composite pages via the use of an .ejs file extension. By using `res.render(some file.ejs)`, we can "render" a page via a collection of partial pages, templates, etc. These are known as views. through the use of EJS, we are introduced to the concept and practice of server-side rendering.
## The views directory.
EJS requires the creation of a `/views` directory in the root folder. It can most likely be reconfigured to look for any directory, but views is the default. In here is where we are going to stick our "html" from now on. HTML is in "" beacuse they are no longer .html files, but rather .ejs. (They read almost the same). 
## Rendering
How do we get content to display to the user? Very simply, you can just `res.render(.ejs file)`. Because of EJS, .render() automatically looks in the views directory, so no need to put an absolute path or anything. 

## <%stuff%>
The `<%` and `%>` characters are used in .ejs files to escape HTML syntax. From here is it basically JS, but what we use it for is partial injection. An injection is accomplished server-side by passing in an object as an argument to the render function in the route. 

## Partials
EJS gives us the ability to register entire partial pages (maybe we call these "components") and render them inside template pages. This composition gives us what is known as a "view". Here is an example of a header. We register it as a partial because it will be re-used across multiple pages. 
```
<div class="header">
  <h1>Book-Links</h1>
  <nav>
    <a href="/">Home</a>
    <a href="/search/new">Search</a>
  </nav>
</div>
```

Note how this is an incomplete HTML document. That is on purpose because this will literally be injected into another HTML document. It is a partial. Here is a code snippet of how we will inject it. The path to the partial is specified.


```

  <body>

    <%- include('../partials/header') %>

```

This line will be used in server.js to render the composite pages into a 'view'. Note how we pass a second argument, the object. This object will be used in the rendering of the view, prior to it being sent to the front-end. These variables actually never go to the front end in variable form, but rather as plain text in the resultant HTML page.

```
res.render('pages/index', {shelf: results, count: results.length});
```






