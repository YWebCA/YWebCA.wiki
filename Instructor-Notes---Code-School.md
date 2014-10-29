# Code School

## Front-End Foundations

### Level 1 - HTML

Please note that this course covers HTML4 content, not HTML5 standards.

-----

#### The Anchor Tag

Fun fact: the `<a>` tag can be used to link to elements within a page. For example, in `index.html` you could have

    <h3><a id="anchorID">Check out this heading!</a></h3>

Then you could link to it with the relative path

    <a href="#anchorID">Click me!</a>

from somewhere else in `index.html`. The relative path from a different page is

    <a href="index.html#anchorID">No, click ME!</a>

-----

### Level 2 - CSS

#### 2.1 - CSS Selectors

We will discuss how the DOM works in class. This is vital stuff! Please understand it before digging in.

*Don't panic* if selectors are super confusing (we all have to look them up from time to time). MDN covers it really well and we will be doing an exercise to cement it.

##### Important vocabulary:

This is a "rule":

    selector:pseudo-selector {
        property: value;    /* This line is called a "declaration" */
    }

#### 2.3 - Hexadecimal Color

##### Basic Color Theory

TODO

##### Counting in Binary

TODO

##### Short Hex Colors

TODO

#### 2.7 - The Box Model

##### Display: Block / Inline / Inline-block

As you know, block elements automatically take up all the width they're given and push things down the page. Inline elements only take up the space they need and push things down the line.

An inline-block element is a hybrid: it acts like an inline element, but it has a static width and height. Inline elements' dimensions are computed by the browser for rendering purposes, but block and inline-block elements "know" how big they are. This means that, later on, when we're manipulating elements with JavaScript, you can ask the DOM how big block and inline-block elements are. Inline elements have "undefined" dimensions if you ask them.

-----

### Level 3 - Classes and Layout

#### 3.1 - CSS Selectors

TODO: Doesn't explain WHAT a class is. Doesn't differentiate it from IDs. Doesn't mention how the DOM sees these things (i.e. e#id and e.class).

#### 3.5 - divs and Layout

TODO: Ack, not semantic! Explains the "auto" centering method. Fixed width warning. Apparently [ Journey into Mobile ] covers this.

-----

### Level 4 - Images

#### 4.1 - Content Images

TODO: Breaks SEO by removing the `<h1>` and replacing it with an image. Also, they are kind of wrong about centering inline blocks--you CAN center them with text-align (on the parent).
