# CSS-Grid: The most important aspects
Here i like to collect the stuff you need to read about to understand CSS-grid and get started
## Properties for the parent/container element
* display: grid / inline-grid: Let's you use the grid
* grid-template-columns: Take values to represent the columns for the explicit grid (100px 100px 100px)
* grid-template-rows: Take values to represent the rows for the explicit grid (200px 500px 100px)
* grid-auto-rows: Takes values to represent the rows for the implicit grid (500px, Bug: One value only)
* grid-auto-columns: Takes values to represent the rows for the implicit grid (500px)
* grid-auto-flow: Takes not explicitly positioned elements and positions them row or column first (row / column)

One important aspect here is, that if you have more rows or columns than you have defined the rest will become _implictly_ defined

## Properties for the children elements
* grid-column & grid-row: Redefines the space this item needs (span 2, 2 / 3, span 2 / -1), Shorthand Method
* grid-column-start & grid-column-end - Defines the start and end point as told by tracknumber (same for rows)

## Measurements
* fr - You can use 1fr oder 2fr etc. to say "X of all parts"
* auto - Will take up the space determined by the content
* % - Will take the space in % but it fill automatically add the gap so you can get horizontal scrolling
* px, em etc. - as you expect

## Helpers
* repeat(times, what) - Example: grid-template-column: repeat(4, 1fr) or repeat(4, 1fr 2fr)

[The very good CSS-Tricks Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
