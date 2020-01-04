Welcome to the seattle-301d55 wiki!

# RWD
RWD stands for 'responsive web design' and refers to a website that can change the way it is laid out based on the viewport, or screen, that the user is viewing it through. One way this is accomplished is by way of some 'smart' CSS and HTML tags, which conditionally style a page.

## Percentage sizes:
Stylizing the size of elements as a percent of their parent container will cause them to scale with the viewport size. This is great, with some limitations. If the viewport gets too small, the size of a scaled element will become so small as to be impractical for the user. This type can also be called "flexible grid". 

## Media Queries:
Another way to make a page adaptive / responsive to the viewing port is to invoke different CSS on the page based on conditions of the viewport. These conditions can be width, height, aspect ratio, dpi, resolution, and some others. 

* A "media query" is a selector that starts with '@media' and contains all of the styles that will be applied if the following conditions evaluate as true. ..basically the 'if (conditions) {do something}' of CSS.  Ex: 
> @media all and (max-width: 1024px) {...**styles go in here**..}

Here we see 'and' is a logical operator, 'all' is the media type. If this is left blank, 'all' is implied. In this case, the contained styles will be applied if media type is 'all' and the screen width is less than 1024px. 
>Logical operators are: **and, not, only**.

Here is another example: 
>@media not screen and (color) {...}

Here, 'all' is implied before 'not'. 'Screen' and '(color)' are evaluated first. So, these styles will apply to all media types whose screens are not color. (black and white screens).

Here is a commonly seen RWD media query: 
>@media all and (min-width: 320px) and (max-width: 780px) {...}

These styles will be applied if the width of the viewport is between the two numbers. The things within the () are called "media features".

### Breakpoints:
It is important to determine the points at which your website will switch styles to accommodate a different screen. Setting these points to common screen sizes is a bad idea because screen sizes are ever-changing and doing this actually doesn't address the problem. 
The task _IS_: when the website starts to break, change the styling. The task is _NOT_: when the screen size is small, change the styling. 

### Mobile first:
Mobile First is the act of having the default styles (styles not contained within a media query) set to display well on a mobile device, and then having queries below that, which cater to larger screens. ex:
>@media screen and (min-width: 400px)  {...}
>
>@media screen and (min-width: 600px)  {...}
>
>@media screen and (min-width: 1000px) {...}
>
>@media screen and (min-width: 1400px) {...}

and/or:

>body {
>
>  background: #ddd;
>
>}
>
>@media screen and (min-width: 800px) {
>
>  body {
>
>    background-image: url("bg.png") 50% 50% no-repeat;
>
>  }
>
>}

## Iframes and embedded media
When anything needs to be embedded in your site, iframe elements can be useful in containing them. 







