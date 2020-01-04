# Floats

float: left;
woo! 
This takes whatever element you have selected, floats it to the left or right side of the parent, and tells any inline element also within that parent to wrap around it! 

## Three Flows
These elements are no longer in the same flow as the rest of the elements. By having left and right floats, you get three "flows" in the page, rather than one. 
### Clear
The 'clear' property can be used to reset the left, right, or both flows. 
>.right-thingy {
>
>float: right;
>
>clear: left;

Here we set right-thingy elements to be a part of the 'right flow' and force the space to the left of the element to be clear. 

# Issues
Here are some issues. 

* Sometimes the content of a floated element will hang outside of the element, without affecting the flow of the document. So it might obscure surrounding elements. 
* The parent element does not inherit any height from it's floated children. If a parent contains only floated elements, its height will be 0, which creates a problem for the succeeding elements. See pictures. 
