# Level 1: Frost-Proof Fundamentals

## Errata

At 3:12 the supplemental text reads *the second color definition for <strong>.downhill</strong> overrides the first*. Here, *.downhill* should read *.intro*.

-----

## Refactoring

**Refactor** is a word you're going to hear *a lot*. It means to restructure your code to make it
1. Easier to understand
2. More concise
3. More efficient
4. More modular
5. More general/reusable

Refactoring is intended to clean up the internal structure of your code but not alter its behavior (except, perhaps, to make it more efficient). Regardless, it's always a good idea to do because, remember: programming languages are for people.

If you accidentally introduce bugs or break your code in a refactor, you might hear some cheeky developers call this "refucktoring." Like a lot of old-school programming jargon, it's probably best not to use this one in polite company. ;)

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

-----

# Level 3: Box Bindings

## Box Sizing

Remember that the browser's default `box-sizing` is `content-box`. `border-box` is supported by all modern browers, but only Firefox supports `padding-box` as a possible value. The new CSS3 `box-sizing` attribute is super handy, but you should know how to use the default setup well because older browers don't support `border-box`. This video assumes `content-box`, the default.

-----

## A First Look at Scoping

As we learned in the video, positioning an element as `absolute` makes it use the frame of reference of the nearest positioned ancestor. Now this is "near" in terms of ancestry&mdash;that is, a parent is "closer" than a grandparent. And, again, "positioned" means given a `position` *other than* `static`.

This is a first look at the *very important* computer science topic known as **scope**. Scope, in short, is the frame of reference for an object or the environment in which you're working.

Consider the following:

    <main>
        <section>
            <article>
                <h1></h1>
            </article>
        </section>
    </main>

If I select `main` with CSS, the changes I make are inherited by its descendents, like concentric circles a Venn diagram. If I select `article`, any changes I make will affect `article`'s descendents, but not its ancestors. `section` cannot "see into" `article`'s scope. `h1`, however, *is* "within scope" and will inherit those changes.

Positioning an element absolutely does not change its scope in terms of CSS, but it does change its scope in terms of positioning. The element is removed from the normal flow. Its new positioning scope will be that of the closest related ancestor that is also positioned. If it doesn't have positioned ancestors, the scope will be the document, which is to say: the `html` element (*not* the `body` element, which, by default, is not positioned).

-----

## Z-Indexing

So why is this thing called "z-index"? So far we've done a little bit of thinking about the browser window (really, the `html` element) having coordinates. The upper left corner of the element is the origin (0,0); to move to the right is the positive *x* direction; to move down is the positive *y* direction. Thus, left is negative *x* and up is negative *y*. This means that *z* is the space between the "front" and the "back" of the screen, all smooshed into one layer.

The browser uses the "left hand rule" to determine which way is positive and negative *z*. Hold the first three fingers of your left hand so that they are all at right angles to each other. Position your hand so your thumb is the *x*-axis, pointing in the positive direction (right), and your index finger is the *y*-axis, pointing in the positive direction (down). Your middle finger is now pointing in the positive *z* direction: toward you.

`z-index` can take any positive integer value (0 is default), so elements with lower values are "farther back" or "underneath" elements with higher values, which will display "in front" or "on top".

It's important to note that `z-index` has the same scoping as `position`. If an element is positioned with a `z-index` of 9000, its positioned children can have very low z-indices, and they will still appear on top of aunts/uncles with z-indices in the hundreds.

    <div class="parent">
        <div class="child1"></div>
        <div class="child2"><div>
    </div>
    <div class="aunt">
    <div class="uncle">

    *      { position: absolute; }
    uncle  { z-index: 500;       }  /* bottom of the stack */
    aunt   { z-index: 678;       }  /* on top of uncle     */
    parent { z-index: 9000;      }  /* on top of siblings  */
    child1 { z-index: 1;         }  /* underneath child2   */
    child2 { z-index: 2;         }  /* top of the stack    */

-----

# Level 4: Grooming Your Code

## CSS Property Shorthands

    font: 16px/18px bold italic sans-serif;
    /* size/line-height weight style family */

Note: the slash notation for `size/line-height` comes from typography. Saying a paragraph is set 10/14 means the cap height (or size of the font) is 10 points and the leading is 14 points. Font sizes are measured by the height of a capital letter "E".

    background: #000 url(image.jpg) no-repeat center top;
    /* color image repeat x-pos y-pos */

    list-style: disc inside none;
    /* type position image */

The following patterns apply to `margin`, `padding`, `border-width`, `border-style`, and `border-color`:

   property: 0 10px 0 10px;
    /* top right bottom left */

    property: solid dashed solid;
    /* top right&left bottom */

    property: #000 dark-red;
    /* top&bottom right&left */

Border also has its own shorthand for setting all four sides the same:

    border: 3px solid #ccc;
    /* width style color */

-----

## Centering Arbitrary Things

We've seen a few times now that if you want to center things, there are different techniques to use based on what that thing is. Did you know you can center things vertically, too?

[Here is an article from CSS-Tricks](http://css-tricks.com/centering-css-complete-guide/) that shows all the ways CSS can be beaten into submission to make your layout work. Very few of them are "pretty," but they'll get the job done.

While you're at it, you might acquaint yourself with the [Flexible Box Layout Module](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Flexible_boxes)) which is amazing but [pretty new (and not supported in older browsers)](http://caniuse.com/#search=flex).
