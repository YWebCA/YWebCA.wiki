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

	tr:nth-of-type(2) { ... }

However, this quadrant's table has a table header (`<thead>`) that is one row and a table body (`<tbody>`) that is seven rows. So selecting our second row of the entire grid will be

	tbody tr:first-child { ... }

We don't need to select `table tbody` because it would be reduntant. A `tbody` can only exist in a `table` and each `table` can only have one `tbody`. Moreover, there is only one `table` in the document, so we don't have to specify which `table`.

#### Northeast

In this quadrant the rows are conveniently labeled with `class="row"`, so selecting the second row is as simple as

	.row:nth-of-type(2) { ... }

#### Southwest

This quadrant's cells are arranged not in rows but in `<div>` columns. Thus, the second row of cells are structured as

![Selecting the second row of the southwest quadrant](https://github.com/adorableio/YWebCA/wiki/images/selectors-sw-row.jpg)

So we need all the second children of each column. Fortunately, the columns are labeled with `class="col"`.

	.col .cell:nth-child(2) { ... }

#### Southeast

This quadrant is much like the northeast except that instead of `div`s, the elements in play are nested `ul`s. There is an added complication that the rows are not conveniently labeled.

Let's try selecting the second row:

	ul li:nth-child(2) { ... }

	/* OR, more simply */
	li:nth-child(2) { ... }

While this works, you may notice that this *also* selects the second cell of each row. So how do we get just the row?

	ul li:nth-child(2) ul { ... }

	/* OR, more simply */
	li:nth-child(2) ul { ... }

If we just wanted all the second cells (which means the second column), it would be

	ul li ul li:nth-child(2) { ... }

	/* OR, more simply */
	li li:nth-child(2) { ... }

	/* OR, let's use classes */
	li.cell:nth-of-type(2) { ... }

### A Double Checkerboard

	/* odd rows and odd cells, verbose version
	thead .cell:nth-of-type(odd),
	tr:nth-of-type(even) .cell:nth-of-type(odd),
	.row:nth-of-type(odd) .cell:nth-of-type(odd),
	.col:nth-of-type(odd) .cell:nth-of-type(odd),
	ul li:nth-of-type(odd) ul li:nth-of-type(odd) {
	  background-color: cyan;
	}
	*/ /* OR: overshoot and later color every other cell black */
	.cell:nth-of-type(odd) { background-color: cyan; }

	/* even rows and even cells, verbose version
	tbody tr:nth-of-type(odd) .cell:nth-of-type(even),
	.row:nth-of-type(even) .cell:nth-of-type(even),
	.col:nth-of-type(even) .cell:nth-of-type(even),
	ul li:nth-of-type(even) ul li:nth-of-type(even) {
	  background-color: magenta;
	}
	*/ /* OR: overshoot and later color every other cell yellow */
	.cell:nth-of-type(even) { background-color: magenta; }

	/* odd rows and even cells */
	thead .cell:nth-of-type(even),
	tr:nth-of-type(even) .cell:nth-of-type(even),
	.row:nth-of-type(odd) .cell:nth-of-type(even),
	.col:nth-of-type(even) .cell:nth-of-type(odd),
	ul li:nth-of-type(odd) ul li:nth-of-type(even) {
	  background-color: yellow;
	}

	/* even rows and odd cells */
	tbody tr:nth-of-type(odd) .cell:nth-of-type(odd),
	.row:nth-of-type(even) .cell:nth-of-type(odd),
	.col:nth-of-type(odd) .cell:nth-of-type(even),
	ul li:nth-of-type(even) ul li:nth-of-type(odd) {
	  background-color: black;
	}
