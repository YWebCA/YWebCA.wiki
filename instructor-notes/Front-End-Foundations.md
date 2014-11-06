# Level 1 - HTML

Please note that this course covers HTML4 content, not HTML5 standards.

## The Anatomy of an Element Tag

![Element Tag Diagram](https://github.com/adorableio/YWebCA/wiki/images/tag-diagram.jpg)

## The Anchor Tag

Fun fact: the `<a>` tag can be used to link to elements within a page. For example, in `index.html` you could have

    <h3><a id="anchorID">Check out this heading!</a></h3>

Then you could link to it with the relative path

    <a href="#anchorID">Click me!</a>

from somewhere else in `index.html`. The relative path from a different page is

    <a href="index.html#anchorID">No, click ME!</a>

-----

# Level 2 - CSS

## 2.1 - CSS Selectors

We will discuss how the DOM works in class. This is vital stuff! Please understand it before digging in.

*Don't panic* if selectors are super confusing (we all have to look them up from time to time). MDN covers it really well and we will be doing an exercise to cement it.

##### Important vocabulary:

This is a "rule":

    selector:pseudo-selector {
        property: value;    /* This line is called a "declaration" */
    }

-----

## 2.3 - Hexadecimal Color

### Counting in Binary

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

-----

### Basic Color Theory

You've been mixing colors your entire life. You know that the primary colors are red, yellow, and blue. You mix red and yellow to get orange, yellow and blue make green, and red and blue make purple. Using red, yellow, and blue, you can make any color, even black.

Paint (and everything) looks the color it does because it traps certain colors of light and reflects other colors. Blue paint *reflects* blue light but *absorbs* other colors of light. Mixing pigment is called "subtractive color mixing" because you can add pigment to *subtract* the kinds of light that are reflected. If you mix all colors of paint together you get black paint, which doesn't reflect any light at all&mdash;it absorbs all colors.

Mixing light is "additive color mixing." If you mix all colors of light together you get *white* light. So the primary colors of light are different: they're red, green, and blue. Red and green make yellow, green and blue make cyan, and red and blue make magenta. These are the colors you're mixing when you make colors for the web. Because monitors project light (rather than actually change color), we coloring with light.

Actually, I lied earlier. The primary colors of pigment are *not* red, yellow, and blue. They're actually magenta, yellow, and cyan. You might recognize these colors from printer ink cartridges. You might also notice that these are the secondary colors you get when you mix the primary colors of light. That is not a mistake. Remember how I said that things have colors because they absorb other colors of light? Magenta ink is magenta because it *absorbs* one primary color of light (green) and *reflects* two primary colors of light (red and blue).

I know it's confusing, so here are some pictures.

![RGB and CMYK diagram](https://github.com/adorableio/YWebCA/wiki/images/color-diagram.png)

![light reflection diagram](https://github.com/adorableio/YWebCA/wiki/images/reflection-diagram.png)

You don't have to memorize this stuff to use colors in web design, but I hope it demystifies how RGB color space works as opposed to the color wheel you're probably more accustomed to.

##### Short Hex Colors

In other people's code you may come across colors that look like `#000` or `#fff`&mdash;three-digit hex colors instead of six-digit hex colors. These work the same way except with one digit per red, green, and blue channels instead of two. This means that you can only define 1/16th of the colors you could define with a six-digit hex code.

To translate a three-digit hex color to a six-digit hex color, you "clone" the value for each channel. So `#34f` is the exact same color as `#3344ff`.

Why do people do this? Probably for laziness. We don't recommend three-digit hex colors just for the fact that they don't work in all browsers.

-----

## 2.7 - The Box Model

### Display: Block / Inline / Inline-block

As you know, block elements automatically take up all the width they're given and push things down the page. Inline elements only take up the space they need and push things down the line.

An inline-block element is a hybrid: it acts like an inline element, but it has a static width and height. Inline elements' dimensions are computed by the browser for rendering purposes, but block and inline-block elements "know" how big they are. This means that, later on, when we're manipulating elements with JavaScript, you can ask the DOM how big block and inline-block elements are. Inline elements have "undefined" dimensions if you ask them.

-----

# Level 3 - Classes and Layout

## 3.1 - CSS Selectors

### IDs and Classes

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

    #idName    { ... }    /* selects an id */
    .className { ... }    /* selects a class */

These will be familiar if you look at the DOM tree in your developer tools.

    <div id="test"> ... </div>

is identified in the DOM tree as `div#test`.

    <div class="example"> ... </div>

is identified in the DOM tree as `div.example`.

You can select things this way in CSS. If you refer back to the fruits example, consider the following CSS:

    .apples    { ... }    /* selects all elements with class "apples" */
    tag.apples { ... }    /* selects all tags with class "apples" */
    ul.apples  { ... }    /* selects all uls with class "apples"

Question: what would this selector do?

    tag .apples { ... }

Answer: all tag elements &rarr; all children &rarr; elements with the class "apples".

![Venn Diagram of Answer](https://github.com/adorableio/YWebCA/wiki/images/class-selector-ex.jpg)

-----

## 3.5 - divs and Layout

### div.class versus Semantic Elements

Please remember that this course teaches HTML 4, not HTML5. All of this material is correct, but bear in mind that, when writing your own pages, you might choose to use semantic elements instead of divs with classes.

-----

### Magic Numbers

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

-----

# Level 4 - Images

## 4.1 - Content Images

TODO: Breaks SEO by removing the `<h1>` and replacing it with an image. Also, they are kind of wrong about centering inline blocks--you CAN center them with text-align (on the parent).
