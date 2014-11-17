# Level 1: Frost-Proof Fundamentals

## Errata

At 3:12 the supplemental text reads *the second color definition for <strong>.downhill</strong> overrides the first*. Here, *.downhill* should read *.intro*.

-----

## Compound Selectors

Remember this from our [discussion of ID and class selectors](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#ids-and-classes)?

![Compound Selectors Example](https://github.com/adorableio/YWebCA/wiki/images/compound-selectors1.jpg)

	.apples     { ... }    /* red, yellow, and magenta */
	e           { ... }    /* green and yellow         */
	tag         { ... }    /* blue and magenta         */
    e.apples    { ... }    /* yellow                   */
    tag.apples  { ... }    /* magenta                  */

These sorts of selectors have a name: **compound selectors**. The above example illustrates how you can select subsets of all elements with a class by targeting their element type. Another use of compound selectors is to select elements that have more than one class.

![Compound Selectors Example](https://github.com/adorableio/YWebCA/wiki/images/compound-selectors2.jpg)

	.apples { ... }            /* magenta and blue */
	.oranges { ... }           /* cyan and blue    */
	.apples.oranges { ... }    /* blue             */
	.oranges.apples { ... }    /* blue             */

-----

# Level 2: Clear Carving

## Clearfix Boilerplate

	.clearfix:before,
    .clearfix:after {
        content: "";
        display: table;
    }
    .clearfix:after { clear: both; }
    .clearfix { zoom: 1; }  /* IE6&7 */