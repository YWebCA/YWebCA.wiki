# Code School: Front-End Foundations

###### Table of Contents

* Level 1: HTML
    * [video 1.1 HTML Tags](http://campus.codeschool.com/courses/front-end-foundations/level/1/section/1/video/1)
    * [video 1.8 HTML Links](http://campus.codeschool.com/courses/front-end-foundations/level/1/section/2/video/1)
    * [notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#level-1---html)
* Level 2: CSS
    * 2.1 CSS Selectors&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/2/section/1/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#21---css-selectors)
    * 2.3 Hexadecimal Color&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/2/section/2/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#23---hexadecimal-color)
    * 2.7 The Box Model&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/2/section/3/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#27---the-box-model)
* Level 3: Classes and Layout
    * 3.1 CSS Selectors&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/3/section/1/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#31---css-selectors)
    * 3.5 divs and Layout&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/3/section/2/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#35---divs-and-layout)
* Level 4: Images
    * 4.1 Content Images&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/4/section/1/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#41---content-images)
    * 4.10 Background Images&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/4/section/2/video/1)
    * 4.15 Floating Images&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/4/section/3/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#415---floating-images)
* Level 5: Fonts and Forms
    * 5.1 Adjusting Font Styles&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/5/section/1/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#51---adjusting-font-styles)
    * 5.8 Creating Web Forms&emsp;&bull;&emsp;[video](http://campus.codeschool.com/courses/front-end-foundations/level/5/section/2/video/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#58---creating-web-forms)

<br />

-----

<br />

## Level 1 - HTML

Please note that this course covers HTML4 content, not HTML5 standards.

<br />

### The Smallest Possible HTML5 Document

    <!DOCTYPE html>
    <html>
        <head>
            <meta charset="UTF-8" />
            <title>The Smallest Possible HTML5 Document</title>
        </head>
        <body>
            <h1>Hello world!</h1>
        </body>
    </html>

This is called "boilerplate."

<br />

### The Anatomy of an Element Tag

![Element Tag Diagram](https://github.com/adorableio/YWebCA/wiki/images/tag-diagram.jpg)

<br />

### The Anchor Tag

Fun fact: the `<a>` tag can be used to link to elements within a page. For example, in `index.html` you could have

    <h3><a id="anchorID">Check out this heading!</a></h3>

Then you could link to it with the relative path

    <a href="#anchorID">Click me!</a>

from somewhere else in `index.html`. The relative path from a different page is

    <a href="index.html#anchorID">No, click ME!</a>

![What Makes an Anchor a Link](https://github.com/adorableio/YWebCA/wiki/images/anchor-link1.jpg)

![The Power of Anchors](https://github.com/adorableio/YWebCA/wiki/images/anchor-link2.jpg)

<br />

-----

<br />

## Level 2 - CSS

### 2.1 - CSS Selectors

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/2/section/1/video/1)

<br />

#### Curious about what the DOM is and how it works? Check out [this sweet Wikipedia article](http://en.wikipedia.org/wiki/Document_Object_Model).

<br />

#### Important vocabulary:

This is a "rule":

    selector:pseudo-selector[attribute=value] {
        property: value;    /* This line is called a "declaration" */
    }

<br />

#### Pseudo-selectors

**Pseudo-selectors**, or **pseudo-class selectors**, are sufixes you can add to selectors to specify particular states or sequences of the elements you're selecting. They use the syntax

    selector:suffix { ... }

<br />

#### Please see [this MDN artcile](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors) for a great explanation of everything to do with selectors.

<br />
-----
<br />

### 2.3 - Hexadecimal Color

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/2/section/2/video/1)

<br />

#### Counting in Binary

The everyday number system we use is called "decimal," which means "base ten." This means that every digit can hold ten values: zero through ten. The decimal places should be familiar to you:

    ... millions hundred-thousands ten-thousands thousands hundreds tens ones

The tens place holds ten-multiples of ones. The hundreds place holds ten-multiples of tens. The thousands place holds ten-multiples of hundreds. Etcetera.

The binary system is exactly the same, except "binary" means "base two." So the binary places look like this:

    ... sixty-fours thirty-twos sixteens eights fours twos ones

The twos place holds two-multiples of ones. The fours place holds two-multiples of twos. The eights place holds two-multiples of fours. Etcetera.

In binary, we often use leading zeros to fill up empty places. There are a number of complicated, computer architecture related reasons for this, but a common reason is so it's clear we're using binary.

    Binary  Decimal
    0000    0
    0001    1    1 in the ones place
    0010    2    1 in the twos place
    0011    3    1 two + 1 one -> 2 + 1 = 3
    0100    4    1 in the fours place
    0101    5    1 four + 1 one -> 4 + 1 = 5
    0110    6    1 four + 1 two -> 4 + 2 = 6
    0111    7    1 four + 1 two + 1 one -> 4 + 2 + 1 = 7
    1000    8    1 in the eights place
    1001    9    1 eight + 1 one -> 8 + 1 = 9
    1010    10   1 eight + 1 two -> 8 + 2 = 10

Hexadecimal, or base-sixteen, is the same idea. The "hex" places look like this:

    ... 65,536s 4096s 256s sixteens ones

Similar to how it takes a lot more digits to express a number with a small base, it takes way fewer digits to express a number with a large base.

Because we don't have enough decimal numbers to describe 16 values with one digit, we use letters.

    Hex    Decimal        Hex    Decimal
    0      0              10     16
    1      1              11     17
    2      2              12     18
    3      3              13     19
    4      4              14     20
    5      5              15     21
    6      6              16     22
    7      7              17     23
    8      8              18     24
    9      9              19     25
    a      10             1a     26
    b      11             1b     27
    c      12             1c     28
    d      13             1d     29
    e      14             1e     30
    f      15             1f     31

Because hex numbers without letters in them look just like decimal numbers, we often prefix hex numbers with `0x`. So the decimal number 24 in hexadecimal is 0x18.

In HTML and CSS, we only use hexadecimal for colors, and all colors begin with a hash (`#`).

Using what you learned here, can you count in *octal*?

<br />

#### Basic Color Theory

You've been mixing colors your entire life. You know that the primary colors are red, yellow, and blue. You mix red and yellow to get orange, yellow and blue make green, and red and blue make purple. Using red, yellow, and blue, you can make any color, even black.

Paint (and everything) looks the color it does because it traps certain colors of light and reflects other colors. Blue paint *reflects* blue light but *absorbs* other colors of light. Mixing pigment is called "subtractive color mixing" because you can add pigment to *subtract* the kinds of light that are reflected. If you mix all colors of paint together you get black paint, which doesn't reflect any light at all&mdash;it absorbs all colors.

Mixing light is "additive color mixing." If you mix all colors of light together you get *white* light. So the primary colors of light are different: they're red, green, and blue. Red and green make yellow, green and blue make cyan, and red and blue make magenta. These are the colors you're mixing when you make colors for the web. Because monitors project light (rather than actually change color), we coloring with light.

Actually, I lied earlier. The primary colors of pigment are *not* red, yellow, and blue. They're actually magenta, yellow, and cyan. You might recognize these colors from printer ink cartridges. You might also notice that these are the secondary colors you get when you mix the primary colors of light. That is not a mistake. Remember how I said that things have colors because they absorb other colors of light? Magenta ink is magenta because it *absorbs* one primary color of light (green) and *reflects* two primary colors of light (red and blue).

I know it's confusing, so here are some pictures.

![RGB and CMYK diagram](https://github.com/adorableio/YWebCA/wiki/images/color-diagram.png)

![light reflection diagram](https://github.com/adorableio/YWebCA/wiki/images/reflection-diagram.png)

You don't have to memorize this stuff to use colors in web design, but I hope it demystifies how RGB color space works as opposed to the color wheel you're probably more accustomed to.

<br />

#### Short Hex Colors

In other people's code you may come across colors that look like `#000` or `#fff`&mdash;three-digit hex colors instead of six-digit hex colors. These work the same way except with one digit per red, green, and blue channels instead of two. This means that you can only define 1/16th of the colors you could define with a six-digit hex code.

To translate a three-digit hex color to a six-digit hex color, you "clone" the value for each channel. So `#34f` is the exact same color as `#3344ff`.

Why do people do this? Probably for laziness. We don't recommend three-digit hex colors just for the fact that they don't work in all browsers.

<br />
-----
<br />

### 2.7 - The Box Model

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/2/section/3/video/1)

<br />

#### Display: Block / Inline / Inline-block

As you know, block elements automatically take up all the width they're given and push things down the page. Inline elements only take up the space they need and push things down the line.

An inline-block element is a hybrid: it acts like an inline element, but it has a static width and height. Inline elements' dimensions are computed by the browser for rendering purposes, but block and inline-block elements "know" how big they are. This means that, later on, when we're manipulating elements with JavaScript, you can ask the DOM how big block and inline-block elements are. Inline elements have "undefined" dimensions if you ask them.

<br />

-----

<br />

## Level 3 - Classes and Layout

### 3.1 - CSS Selectors

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/3/section/1/video/1)

<br />

#### IDs and Classes

`id`s and `class`es are used to label elements. You can assign an `id` or `class` as attributes, like this:

    <tag id="myIdName"> ... </tag>
    <elem class="myClassName"> ... </elem>

Any element can have an ID. [These elements can have classes assigned to them](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/class#Elements).

The DOM can track and use IDs because IDs must be unique, which means that only one element on a page can have an ID of a particular name. So *don't* do this:

    <tag id="notUnique"> ... </tag>
    <elem id="notUnique"> ... </elem>

Classes are more general labels. You can assign the same class to multiple elements, and you can assign multiple classes to elements. So this is all good:

    <tag class="apples"> ... </tag>
    <ul class="apples">
        <li class="fuji"> ... </li>
        <li class="gala"> ... </li>
    </ul>
    <elem class="oranges bananas"> ... </elem>

In the above example, both the `tag` and `ul` elements have the class "apples". The `elem` element has two classes: "oranges" and "bananas".

IDs and classes are useful because we can select them with CSS (and also JavaScript).

    #idName    { ... }    /* selects an id   */
    .className { ... }    /* selects a class */

These will be familiar if you look at the DOM tree in your developer tools.

    <div id="test"> ... </div>

is identified in the DOM tree as `div#test`.

    <div class="example"> ... </div>

is identified in the DOM tree as `div.example`.

You can select things this way in CSS. If you refer back to the fruits example, consider the following CSS:

    .apples    { ... }    /* selects all elements with class "apples" */
    tag.apples { ... }    /* selects all tags with class "apples"     */
    ul.apples  { ... }    /* selects all uls with class "apples"      */

Question: what would this selector do?

    tag .apples { ... }

Answer: all tag elements &rarr; all descendents &rarr; elements with the class "apples".

![Venn Diagram of Answer](https://github.com/adorableio/YWebCA/wiki/images/class-selector-ex.jpg)

<br />

#### Modifiers and Descendants

Consider the following CSS:

    .row.pretty.tiny.nano { ... }

Why are all these classes strung together? If we remember `tag.apples` (from the previous note), we know that it selects all tag elements with the class "apple". By that logic, our new, wacky rule selects every element that has *all* the classes "row", "pretty", "tiny", and "nano". So, something like this:

HTML:

    <div class="row pretty tiny nano"> ... </div>

It's worth noting that those classes can come in any order, both in the CSS and in the HTML.

But what does the following CSS select?

CSS:

    .row .pretty .tiny .nano { ...}

Now the classes are not modifying each other. The spaces signal that we are looking for descendants, just like when we select something like `.row li` (list items in elements of class "row"). So this rule is looking inside elements with class "row" for elements with class "pretty", and then inside those for elements with class "tiny", and then inside those for elements with class "nano". So this rule would select something like this:

HTML:

    <div class="row">
      <div class="pretty">
        <div class="tiny">
          <div class="nano">
            I am selected!
          </div>
        </div>
      </div>
    </div>

The same idea is in play when we consider the following:

    .row:hover { ... }     /* activates when hovering on rows

    .row :hover { ... }    /* activates when hovering on elements inside rows

So watch your whitespace!

<br />
-----
<br />

### 3.5 - divs and Layout

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/3/section/2/video/1)

<br />

#### div.class versus Semantic Elements

Please remember that this course teaches HTML 4, not HTML5. All of this material is correct, but bear in mind that, when writing your own pages, you might choose to use semantic elements instead of divs with classes.

<br />

#### Magic Numbers

In computer science, a **magic number** is a "hard coded" number that you choose because it makes the difference between making your code work or breaking it. Consider the example CSS:

    header img {
        width: 5000px;
    }

That width is almost certainly larger than anyone's monitor, so it would break the page. We clearly don't want to do that. But what if we were to do this:

    header img {
        width: 1024px;
    }

That seems pretty reasonable. We want our header image to take up most or all of the width of someone's screen. If we center it on the page, it should look great. But what if our user is looking at our page on their phone? The page will be too big and the phone's browser will shrink the view to fit everything on the screen and our copy will probably be too small to read (and good luck tapping any buttons).

If we choose a width that will fit on phones, it's going to be too narrow for desktops. So, clearly, a fixed value for the width is unacceptable. We want a *dynamic* value. Dynamic means that it is calculated when we *run* our code, not when we write it. Dynamic means that the value can be determined by the state of things around it. Here's a great idea:

    header img {
        width: 100%;
    }

In this example all `img`s will take up 100% of the width of their `header` parents, whatever width the headers turn out to be.

It's useful to know that dynamic values can still be magic numbers. Consider the following:

    magic = ( width * height ) - 28

What does that 28 mean? If we change it, will it ruin our calculations? So even though the variable `magic` is dynamic (because it's calculated at runtime based on the values of `width` and `height`), it's still a magic number because it has a magic number in its calculation.

It's always good practice to avoid magic numbers as much as humanly possible. If you absolutely have to use a magic number, it's best to declare it separately and in a place that's easy to find, like at the top of your code, and document what it does. This makes your constants easy to reuse and change.

    /********    CONSTANTS    ********/

    paddingOffset = 28    /* accounts for universal padding */

    ...

    magic = ( width * height ) - paddingOffset

If you don't understand what the above code means yet, don't panic. We'll talk in-depth about variables and operations when we get to JavaScript.

<br />

### 3.9 Researching New Properties

`list-style-type`, what's that? Try looking it up on the [Mozilla Developer Network](https://developer.mozilla.org). Still don't get it? Try Googling the term plus "example" or "tutorial".

<br />

-----

<br />

## Level 4 - Images

### 4.1 - Content Images

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/4/section/1/video/1)

<br />

#### A Note on SEO

Search Engine Optimization (or SEO) is something most developers don't want to think about&mdash;they'd rather concentrate on making the site run well. Most designers don't want to think about it either&mdash;they'd rather make the site beautiful. SEO is a marketing thing, right?

Yes. *However*, both developers and designers need to be thinking about accessibility so that sites run well and are beautiful. Accessibility, of course, means making sites easy for humans to use. Accessibility *also* means making sites easy for the robots that help out us humans. This often means screen readers and other assistive technology, but it also means web-crawling bots like Google. Search engines. So we end up having to worry about SEO after all.

We won't go into the weeds now, but put this idea in your head:

So far we have been structuring our content semantically so that our DOM tree&mdash;the virtual structure of our page&mdash;matches a conceptual outline of our content. This is really useful to you and other humans that will look at your code. Bots also use this outline to try to figure out what our page is about so people can search for it.

Imagine you're skimming a newspaper. Which words on the page are you actually reading? The big headlines, right? Similarly, bots prioritize the keywords in page headlines (`h1` through `h6`) in order to decide what a page is about. So it's vital that your most important headlines have some searchable keywords in them.

In the video, the instructor actually removed the `h1` element and replaced it with an image. While that's great for users with eyeballs, it's not at all helpful to bots or the visually impaired. So what can you do?

There are a number of strategies for combining good web design and good SEO on this particular issue, but this is my favorite:

##### HTML
    <header>
        <h1>Super awesome searchable title with keywords</h1>
    </header>

##### CSS
    header { background-image: url('images/site-logo.png'); }
    h1 { 
        position: absolute;
        color: transparent;
    }

<br />

#### Centering Inline Elements

The video is a little misleading: you *can* center inline elements&#8230;by using the `text-align: center` property on the element's *parent*. Obviously, if its parent doesn't have the 'text-align' property, you can't do it. And, hopefully equally obviously, doing this will also center all of the siblings of the element you want to center.

<br />
-----
<br />

### 4.10 - Background Images

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/4/section/2/video/1)

<br />
-----
<br />

### 4.15 - Floating Images

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/4/section/3/video/1)

<br />

#### Floats versus Inline Blocks

Don't get me wrong: floating things is super important and you will be doing it a lot. However, the problem that the instructor poses has another solution.

First he tries wrapping the image and the text in their own divs and setting those divs to `display: inline`. This doesn't work. But what he glosses over is the possibility of `display: inline-block`. Check this out:

    <!doctype html>
    <html>
      <head>
        <meta charset="UTF-8">
        <style>
          .inline-block {
            display: inline-block;
            vertical-align: middle;
          }
        </style>
      </head>
      <body>
        <figure>
          <img class="inline-block"
               src="https://github.com/adorableio/YWebCA/wiki/images/bunneh.jpg"
               width="200px"
               />
          <figcaption class="inline-block">
            <h1>Hey!</h1>
            <p>Here is an adorable bunny!</p>
          </figcaption>
        </figure>
      </body>
    </html>

Some food for thought. Floats are annoying, so it's nice to have alternatives.

<br />

-----

<br />

## Level 5: Fonts and Forms

### 5.1 Adjusting Font Styles

[Watch the video.](http://campus.codeschool.com/courses/front-end-foundations/level/5/section/1/video/1)

<br />

#### Typography Preview

##### What's an Em?

We'll get more into typography later, but an **em** is a typographic term that specifies a unit of measure relative to the width a font's capital letter "M". So 1em is the width of the letter "M" in the font we're currently using. 0.5em is half of the width of a capital "M", which is also called an **en** (whether or not it is actually the width of a capital "N").

Because ems are dependent on the font in use (and its size), it's a relative value (like percentages) rather than a fixed value (e.g. pixels and points). And also because ems are dependent on font, ems are great to use when styling copy (especially in deciding how much padding and margins need to happen to balance headlines and paragraphs). Alter the font or the font size and all your em-defined styles will scale appropriately.

##### Line Height

`line-height` is a CSS property that is equivalent to the typographic concept of **leading** (pronounced LED-ding), which gets its name from the days when small type was made out of lead. Physical leading is thin strips of lead that are used to add space between lines of type. Leading is measured by the distance from the baseline of one line of type to the baseline of the next, in picas (1/6th of an inch) and points (1/12th of a pica or 1/72th of an inch).

[Here's an article on picas and points.](http://www.fonts.com/content/learning/fontology/level-1/type-anatomy/points-and-picas)

If you don't use any leading in typesetting a paragraph, the type is said to be "set solid." You can set type solid in CSS by setting the `line-height` to the same value as the `font-size`.

    body {
        font-size: 12pt;
        line-height: 12pt;
    }

Give your type more room by increasing `line-height`. Use "negative leading" (with metal type, you would actually have to shave the letters) by decreasing `line-height` below the value of `font-size`.

A good rule of thumb for leading is to make sure your `line-height` is 120%-140% larger than your `font-size`.

###### A Pedantic Designer's Blank Canvas

    html { font-size: 16px; }
    body {
        font-size: 81.3%;    /* 1em = 10pt, relative to the browser's default size */
        line-height: 1.2em;
    }

We use a percentage here, instead of just saying "10pt," so that if a device's browser globally resizes all the type on a page, our whole layout scales proportionately.

##### Visualize it

![Whiteboard infographic showing typographic concepts](https://github.com/adorableio/YWebCA/wiki/images/typography.jpg)

<br />
-----
<br />

### 5.8 Creating Web Forms

[Watch the video.](ttp://campus.codeschool.com/courses/front-end-foundations/level/5/section/2/video/1)

Reminder: this course doesn't go into the nitty-gritty of assistive-technology-friendly design. HTML5 also added a lot of new things to consider. We'll cover forms more extensively after we have some understanding of JavaScript, in the [Advanced Extras module](https://github.com/adorableio/YWebCA/wiki/Advanced-Extras).

<br />

#### Attribute Selectors

This video introduces a new tool to refine your selectors: attribute selectors.

    element[attribute=value] { ... }

 These allow you to narrow your selection based on the attributes and/or values your elements have. Let's look at the following example:

    a { ... }

selects all anchors.

    a[href] { ... }

selects all links (anchors that have href attributes).

    a[href=example.com] { ... }

selects all links to `example.com`. Note the *lack* of quotes surrounding the value. Remember, this is CSS&mdash;a completely different language from HTML.

So we can get pretty complicated and specific with our selectors.

    form label + input:nth-of-type(2n)[type=button] { ... }

    all <form>s in the document
        -> all descendents of <form>s
            -> all <label>s
                -> all <input>s that are the next-door siblings
                    -> every even numbered one
