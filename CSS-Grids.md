# CSS Grids

## Purpose
Css grids allow us to place elements on a page with high accuracy and little effort

## The container..
Get started by making your container have a **display: grid;** property.

Define the amount of columns you want in your grid with **_grid-template-columns:_** (same with rows) 

Define their height and width with: percentages, px, or fr.
### 3fr
'fr' is a unit (like em) of distance. It is a _fraction_ of the total number of 'fr' declarations on an element.
Ex: 
>`grid-template-columns: 2fr 3fr 1fr;`

This will cause the first column to be 2/6 of the total width.
