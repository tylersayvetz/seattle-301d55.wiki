# jQuery() OR $()

## jQuery is nothing more than a LINKED JS FILE

***

It does not do anything that pure JS cannot accomplish. It does, however, allow for programmers to accomplish a lot on the front end with obscenely short shorthand. For this reason is it very popular. 
It is used mainly for manipulating the DOM and elements on the page dynamically (again, nothing pure JS isn't capable of). We can also use it to make Ajax requests to our servers.

## It starts with $. 
$ is an **arbitrary** symbol that developers of jQuery decided to use to identify and envoke their library. 

Start your jQuery life with $(document).ready(() => {then put your jQuery code in here!} Why? We need to make sure the page is fully loaded before jQuery should be allowed to operate. Note: 
>$(function() { is shorthand for the same thing }

***


> $("#head").addClass('hella');

In the first part of the statement, we see that jQuery uses CSS tags to select items in the DOM. The following '.' is called the 'member operator'. After that is the method (from the Jquery library).
We see here that we are adding class="hella" into the HTML document, and onto any element with ID="head".

>$("li").html();

returns the innerHtml of the first li element it finds. 



## Implicit Looping

>$("li").text();

important tidbit: this returns the innerText of ALL of the li elements, chained together in a string. Many jQuery methods behave this way. Doing _explicit_ iteration is possible when needed:
>$("li").each( ( some args ) => { some function } );

each() also captures a 'this' declaration, so 'this's used inside an each() function will refer to the element it is currently iterating.

## Chaining
Chaining is the use of multiple jQuery methods on one line.
> $("li").hide().delay(400).fadeIn(500);

This will execute each of these methods in succession. 
(NOTE: delay() will not delay .show() or .hide() which do not use the "effects queue". (credit: jQuery docs) )

## Setting up your jQuery
jQuery just a file, so it is usually linked from an outside website at the top of your HTML markup.

><script src=bla bla bla some CDN website></script>

Unfortunately, it isn't always going to load before your page loads. In this case, we can use a fallback option. The fallback can be the file stored locally. This is achieved with a second script, right below the first, which says something like:
><script>
>window.jQuery || document.write('<script .... another script tag referencing a local file..>)
></script>

Note the double pipes (||) (french fries) denoting 'or'. You can work through that statement.


***

***


Ok that's the high-level conceptual behind jQuery. Remember it is NOT a language, but a very embellished Swiss Army Knife of a library. In most cases, it has way more functionality than you will even begin to use and is thus considered heavy-weight. But it works great! Use on.. 
***
