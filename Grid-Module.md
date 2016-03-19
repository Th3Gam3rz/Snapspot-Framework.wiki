The grid module allows you to create responsive grids that resize based on the width of the browser window. A grid starts with a `grid` container, which contains one or several `row` containers which each contain multiple `col-*`.

## Using the Grid Module on your Site

To start using the grid module, just link the Core CSS (`snapspot.core.css`) and Grid CSS (`snapspot.grid.css`) files in your `head` tag. Alternatively, you can include every Snapspot module by linking the All CSS file (`snapspot.all.css`) in your `head` tag.

## The Grid Container

To start creating a responsive grid, you need to create a `div` which will contain all of the rows with the class `grid`. Now, you can start to add rows to your grid.

`<div class='grid'></div>`

## Rows

Rows are containers which are placed inside a Grid Container and hold Column Containers. To create a row, just place a `div` with the class `row` in your Grid Container. If you want to target mobile users with this row, add the class `mobile` to the div as well. If you want to go even further and support wider mobile displays, add the class `mobile-wide` instead of `mobile`.

_Tip: If you want to make columns' text justified when the display is narrow then add the class `mobile-justify` as well as `mobile-wide` or `mobile`!_

`<div class='row'></div>`

`<div class='row mobile'></div>`

`<div class='row mobile-wide'></div>`

## Columns

Columns work very similar to most other CSS frameworks. The grid module is based around rows that compromise of 12 columns. These 12 columns can the be split up into different groups. For example, you could have columns in the order, 2-4-4-2. The only rule here is that the number of columns you specify must add up to 12 (or less, but preferably 12).

To create a column, just place a `div` with the class `col-num` in a row, where `num` is the number of sections you want that column to take up. For the `num`, either the number or the word works. For example, `col-1` and `col-one` work the exact same way.

_Tip: If you want to create a column that takes up the whole row then try using the class `col-full`!_

`<div class='col-1'></div>`

`<div class='col-one'></div>`

`<div class='col-full'></div>`

## Debugging

If you want to debug your grid and see exactly where each column is without using an inspector then just add the class `col-debug` to any column div! This will create a black border on the left and right side of the column, and set the background colour to grey.
