# Code School: CSS Cross-Country

###### Table of Contents

* Level 1: Frost-Proof Fundamentals&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-1-frost-proof-fundamentals)
* Level 2: Clear Carving&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/2)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-2-clear-carving)
* Level 3: Box Bindings&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/3)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-3-box-bindings)
* Level 4: Grooming Your Code&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/4)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-4-grooming-your-code)
* Level 5: CSS Safety&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/5)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-5-css-safety)
* Level 6: Image Issues&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/6)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-6-image-issues)
* Level 7: Sprightly Slaloms&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/7)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-7-sprightly-slaloms)
* Level 8: Pseudo Sitzmark&emsp;&bull;&emsp;[video](http://cssxcountry.codeschool.com/levels/8)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/CSS-Cross-Country#level-8-pseudo-sitzmark)
* Wrapup&emsp;&bull;&emsp;[video](https://www.codeschool.com/account/courses/css-cross-country)

<br/>

## Level 1: Frost-Proof Fundamentals

[Watch the video.](http://cssxcountry.codeschool.com/levels/1)

<br/>

### Errata

At 3:12 the supplemental text reads *the second color definition for <strong>.downhill</strong> overrides the first*. Here, *.downhill* should read *.intro*.

<br/>

### Refactoring

**Refactor** is a word you're going to hear *a lot*. It means to restructure your code to make it

1. Easier to understand
2. More concise
3. More efficient
4. More modular
5. More general/reusable

Refactoring is intended to clean up the internal structure of your code but not alter its behavior (except, perhaps, to make it more efficient). Regardless, it's always a good idea to do because, remember: programming languages are for people.

If you accidentally introduce bugs or break your code in a refactor, you might hear some cheeky developers call this "refucktoring." Like a lot of old-school programming jargon, it's probably best not to use this one in polite company. ;)

<br/>

### Compound Selectors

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

<br/>

## Level 2: Clear Carving

[Watch the video.](http://cssxcountry.codeschool.com/levels/2)

<br/>

### Clearfix Boilerplate

    .clearfix:before,
    .clearfix:after {
        content: "";
        display: table;
    }
    .clearfix:after { clear: both; }
    .clearfix { zoom: 1; }  /* IE6&7 */

<br/>

## Level 3: Box Bindings

[Watch the video.](http://cssxcountry.codeschool.com/levels/3)

<br/>

### Box Sizing

Remember that the browser's default `box-sizing` is `content-box`. `border-box` is supported by all modern browers, but only Firefox supports `padding-box` as a possible value. The new CSS3 `box-sizing` attribute is super handy, but you should know how to use the default setup well because older browers don't support `border-box`. This video assumes `content-box`, the default.

<br/>

### A First Look at Scoping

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

<br/>

### Z-Indexing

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

<br/>

## Level 4: Grooming Your Code

[Watch the video.](http://cssxcountry.codeschool.com/levels/4)

<br/>

### CSS Property Shorthands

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

<br/>

### Centering Arbitrary Things

We've seen a few times now that if you want to center things, there are different techniques to use based on what that thing is. Did you know you can center things vertically, too?

[Here is an article from CSS-Tricks](http://css-tricks.com/centering-css-complete-guide/) that shows all the ways CSS can be beaten into submission to make your layout work. Very few of them are "pretty," but they'll get the job done.

While you're at it, you might acquaint yourself with the [Flexible Box Layout Module](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Flexible_boxes)) which is amazing but [pretty new (and not supported in older browsers)](http://caniuse.com/#search=flex).

<br/>

## Level 5: CSS Safety

[Watch the video.](http://cssxcountry.codeschool.com/levels/5)

<br/>

### Design Themes

Burried in this brief chat about specificity lies a very important point. Any time you are building CSS (this is easier to do from scratch), you want to work from general to specific. Write "default" styles for basic elements like headlines, paragraphs, links, list items, blockquotes, i/b/em/strong, etc. Even before you do that, create a default background and copy styling for your body.

Once your basic defaults are in place, start building large "widgets." Make the big decisions about how you're going to apply semantic containers to your content. Decide where those containers are going to show up on the page. Then use the semantic hierarchy of your content to inform how those large sections will be styled.

Now it's time for the nitty-gritty. Styling specifics, like how a particular list looks in a particular section, should be overrides of the default styles. Special states like "active" or "featured" should be classes that can be applied to different kinds of elements. Here, it's okay to use selectors like `aside li.featured`, but definitely save these things for last, when you know why and how to visually offset that featured list item in the context of an aside.

<br/>

## Level 6: Image Issues

[Watch the video.](http://cssxcountry.codeschool.com/levels/6)

<br/>

### What's a CMS?

CMS stands for Content Management System.

Imagine that you don't know anything about building web pages, but you hire a nice developer to build an online store for you. They do a great job and you pay them handsomely for their work. What happens when you want to update your storefront? Call your developer who's vacationing in the French Riviera with all your money? This is where a CMS comes in. When you hired that developer, you should have also commissioned a CMS that you can access to easily change the content of your website without having to change the code.

Imagine that you're an in-house developer for a big retailer who maintains a portion of their commerce site. Every other day the marketing department comes to you with a new featured item or promotion and needs you to upload ad images and change prices on hundreds of items. Your email inbox is bursting at the seams and you don't get any time to actually work on the code you have. What do you do? Hire a data entry guy and find the time to train them? This is where a CMS comes in. Give the marketing team access to the database and they can use all that time they spent emailing you to change all that junk themselves.

Imagine that you're an artist who just launched a web comic. You built your website all by yourself and it's exactly how you want it. But you're a busy person with publishers breathing down your neck, and having to take the time every Wednesday at midnight to upload your comic and news post to your server and hook up all the nav links and the archive is taking all the fun out of the project. Some days it feels like you spend more time on the website than actually drawing the thing. What do you do? Change or reduce your update schedule and risk losing fans? This is where a CMS comes in. You could use the system to quickly upload a batch of comics that would dynamically populate your featured and archive sections and even deploy on your Wednesday midnight schedule, all while you get some much-deserved sleep (or go on a month-long meditation retreat).

There are thousands of CMSes out there, written in any language you can imagine. Wordpress is a very popular one because it's free and written in PHP (which is well-supported by hosts), but it's complicated and quirky enough that there are expert developers who do nothing but Wordpress builds and maintenance. For those reasons, we will not be using Wordpress in this course, although you're more than welcome to figure it out on your own. You probably don't even have to know PHP thoroughly to make it work.

[900dpi](http://900dpi.com/) is a hosted CMS, managed through Dropbox, built for web-savvy designers. As this is a front-end course, 900dpi seems a great way to get your feet wet with a CMS with the added bonus of Dropbox's version control.

<br/>

## Level 7: Sprightly Slaloms

[Watch the video.](http://cssxcountry.codeschool.com/levels/7)

<br/>

### Text Replacement

Okay, so I am not a fan of `text-indent` as a solution for this problem. First of all, the text still affects the size of the container. Second, this sort of thing is technically against Google's recommendations and could be subject to blacklisting. I mentioned this fix in [Front-End Foundations 4.1](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#41---content-images):

#### HTML
    <header>
        <h1>Super awesome searchable title with keywords</h1>
    </header>

#### CSS
    header { background-image: url('images/site-logo.png'); }
    h1 { 
        position: absolute;
        color: transparent;
    }

Your mileage may vary.

<br/>

### Sprites and Animation

Sprites are a bit new to web design, but did you know that they're one of the oldest methods of animating computer graphics?

![Sonic the Hedgehog Sprite Sheet](https://github.com/adorableio/YWebCA/wiki/images/sprites.png)

All of the possible poses for a character or objects in a room are arranged on sheets like this, such that animation is as easy as running a string of coordinates with delays for each frame change. 2D computer animation functions on the exact same principles as hand-drawn animation. Change the image quickly enough and it seems to move.

CSS animation and the 3D stuff we normally think of as animation functions in much the same way, but all those incremental changes are calculated by the computer with a method called interpolation. In linear interpolation the animation between the beginning and end states is even from beginning to end. When we talk about "easing," we are talking about changing the timing function from linear to something else, which affects the timing of the transition and thus the character of the animation.

Check out [easings.net](http://easings.net) for a cool timing function cheat sheet.

<br/>

### Placeholder URLs

In this lesson and elsewhere you may have seen something like this:

    <a href="#">Some link text.</a>

What's with that `href="#"` thing? The short answer is it's a placeholder for a URL.

And here's the long answer.

As you should remember, a link is an anchor element that has an `href` attribute. So, in the event that we want to create a link but don't know the URL yet (perhaps because we haven't yet written the page), we need to give our anchor an `href` attribute of some kind. `href=""` is not a valid value and won't actually turn our anchor into a link. So the common standin is just a hash (`#`).

So why a hash? Well, where have we seen hashes before? Suppose the HTML:

    <div id="wrapper"> ... </div>

To select it with CSS would look like:

    #wrapper { ... }

And we know that in the DOM that element's "full name" is `div#wrapper`.

So there are some hashes. Big deal. But also remember that we can link to any id on a page. If our wrapper element is in the page `home.html` on the server `example.com`, we can link to it like so:

    <a href="http://www.example.com/home.html#wrapper">link to wrapper element</a>

We use the hash notation to denote an id somewhere in the page we're requesting.

Can you guess where this link goes?

    <a href="http://www.example.com/home.html#">mystery link</a>

Because there is no id specified, it goes to the top of the `home.html` page!

To take it one step further, let's turn that absolute path into a relative one. If we're creating a link to the `div#wrapper` element on the same page we're already on, we can use the relative path `href="#wrapper"`. And if we're just linking to the top of the page, we can use `href="#"`. And that is why a URL of hash is a popular placeholder for links.

(If you were to actually click it, it would just take you to the top of the page.)

<br/>

## Level 8: Pseudo Sitzmark

[Watch the video.](http://cssxcountry.codeschool.com/levels/8)

<br/>

### Algebra

We warned you that there would be math. Well, here it is. the `nth` pseudo-selectors take functions that specify which elements to select, in the form

    an + b

This function describes operations that are applied to integer values of <i>n</i> to get a desired result.

     n         an + b
    ---  -------------------
     0    a(0) + b = b
     1    a(1) + b = a + b
     2    a(2) + b = 2a + b
    etc.

An easy example is targeting all the even elements with the function `2n`:

     n     2n + 0     2n
    ---  ----------------
     0    2(0) + 0    0
     1    2(1) + 0    2
     2    2(2) + 0    4
     3    2(3) + 0    6

As you can see, `:nth-of-type(2n)` would target the second, fourth, and sixth elements, etc. What about the odd ones?

     n     2n + 1     =
    ---  ---------------
     0    2(0) + 1    1
     1    2(1) + 1    3
     2    2(2) + 1    5
     3    2(3) + 1    7

You can create any linear function using integers for <i>a</i> and <i>b</i>. The following one targets the first three elements:

     n     -1n + 3     =
    ---  ----------------
     0    -1(0) + 3    3
     1    -1(1) + 3    2
     2    -1(2) + 3    1
     3    -1(3) + 3    0

Don't get it? Try [this article on CSS-Tricks](http://css-tricks.com/how-nth-child-works/), [this page of recipes](http://css-tricks.com/useful-nth-child-recipies/), and/or [this super-cool sandbox](http://css-tricks.com/examples/nth-child-tester/).
