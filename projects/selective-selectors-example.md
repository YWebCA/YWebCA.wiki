# Selectors Examples (Using the Selective Selectors Exercise)

You should be able to discover, through Chrome Developer Tools, that the entire grid is wrapped in a `div#wrapper` element that has two children: `div#north` and `div#south`. These two halves each have two children to make four quadrants. Each quadrant has 64 elements with class `.cell`.

The following diagram shows the schemes used to set up each quadrant:

![Map of the quadrants](https://github.com/adorableio/YWebCA/wiki/images/selectors-quadrants.jpg)

## Northwest

The northwest quadrant uses `<table>` markup to create its rows and cells:

![Structure of the northwest quadrant](https://github.com/adorableio/YWebCA/wiki/images/selectors-nw.jpg)

## Northeast

The northeast quadrant uses nested `<div>`s to create rows (with class `.row`) and cells within those rows.

![Structure of the northeast quadrant](https://github.com/adorableio/YWebCA/wiki/images/selectors-ne.jpg)

## Southwest

The southwest quadrant uses nested `<div>`s to create columns (with class `.col`) and cells within those columns.

![Structure of the southest quadrant](https://github.com/adorableio/YWebCA/wiki/images/selectors-sw.jpg)

## Southeast

The southeast quadrant uses nested `<ul>`s to create rows. Each `<li>` within each row contains another `<ul>` which holds the `<li>` cells.

![Structure of the southeast quadrant](https://github.com/adorableio/YWebCA/wiki/images/selectors-se.jpg)

## Selecting

### Selecting Rows

#### Northwest

In table structure the `<tr>` element defines table rows. Selecting the second row of a table normally looks like this:

	table tr:nth-of-type(2) { ... }

However, this quadrant's table has a table header (`<thead>`) that's one row and a table body (`<tbody>`) that's eight rows. So selecting our second row of the entire grid will be

	table tbody tr:first-child { ... }

#### Northeast

In this quadrant the rows are conveniently labeled with `class="row"`, so selecting the second row is

	.row:nth-of-type(2) { ... }

#### Southwest



### A Double Checkerboard

	/* odd rows and odd cells */
	thead .cell:nth-of-type(odd),
	tr:nth-of-type(even) .cell:nth-of-type(odd),
	.row:nth-of-type(odd) .cell:nth-of-type(odd),
	.col:nth-of-type(odd) .cell:nth-of-type(odd),
	ul li:nth-of-type(odd) ul li:nth-of-type(odd) {
	  background-color: cyan;
	}

	/* even rows and even cells */
	tbody tr:nth-of-type(odd) .cell:nth-of-type(even),
	.row:nth-of-type(even) .cell:nth-of-type(even),
	.col:nth-of-type(even) .cell:nth-of-type(even),
	ul li:nth-of-type(even) ul li:nth-of-type(even) {
	  background-color: magenta;
	}

	thead .cell:nth-of-type(even),
	tr:nth-of-type(even) .cell:nth-of-type(even),
	.row:nth-of-type(odd) .cell:nth-of-type(even),
	.col:nth-of-type(even) .cell:nth-of-type(odd),
	ul li:nth-of-type(odd) ul li:nth-of-type(even) {
	  background-color: yellow;
	}

	tbody tr:nth-of-type(odd) .cell:nth-of-type(odd),
	.row:nth-of-type(even) .cell:nth-of-type(odd),
	.col:nth-of-type(odd) .cell:nth-of-type(even),
	ul li:nth-of-type(even) ul li:nth-of-type(odd) {
	  background-color: black;
	}
