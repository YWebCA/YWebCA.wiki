# Code School

## Front-End Foundations

### Level 1 - HTML

Please note that this course covers HTML4 content, not HTML5 standards.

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

##### Counting in Binary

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

##### Basic Color Theory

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

-----

## Front-End Formations

### Level 1 - Overview & Updates

#### 1.1

The instructor pronounces "meta" strangely, so if you're confused about what this "meeta" thing is, he's just saying it weird.

You will also see people disagree about how to pronounce "char" and "charset." Old school programmers are more likely to pronounce it "car" and "car-set" because they know that "char" is short for "character." I think it's more common nowadays to hear it pronounced like "char" as in to blacken or sear (I say "char"), but both ways are fine. Definitely do not try to correct anyone who says "car."

### Level 2 - HTML5 Elements

#### 2.1

##### Italic, Bold, Emphasis, & Strong

While the italic and emphasis and the bold and strong tags may appear to have the same respective effects, there are important differences. The `<i>` and `<b>` tags represent changes to the *syntax* of your copy. `<em>` and `<strong>` tags represent changes to the *semantics* of your copy. Syntactical changes mean an actual change to the format of the copy. Semantic changes mean a change to the meaning of the copy.

The HTML `<i>` Element represents a range of text that is set off from the normal text for some reason, for example, technical terms, foreign language phrases, or fictional character thoughts. It is typically displayed in italic type. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i)

The HTML `<b>` Element represents a span of text stylistically different from normal text, without conveying any special importance or relevance. It is typically used for keywords in a summary, product names in a review, or other spans of text whose typical presentation would be boldfaced. Another example of its use is to mark the lead sentence of each paragraph of an article. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/b)

The HTML `<em>` element (or HTML Emphasis Element) marks text that has stress emphasis. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em)

The HTML Strong Element (`<strong>`) gives text strong importance. It has the same semantic effect as highlighting a word or phrase. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong)

##### Classes

"So, what's a class?" you may wonder, and rightly so, as we haven't covered it yet. `class` is an attribute that any HTML element can have which you can use to label that element in a meaningful way. You us it like this:

    <tag class="myClassName"> ... </tag>

FYI, lots of elements can have the same class, like this:

    <tag class="apples"> ... </tag>
    <ul class="apples">
        <li class="fuji"> ... </li>
        <li class="gala"> ... </li>
    </ul>

and an element can have more than one class at once, like this:

    <tag class="class1 class2"> ... </tag>

In older versions of HTML and CSS, this was primarily so you could easily select all the elements of a particular class to style them with CSS. Nowadays, people like to use descriptive, semantic class names to label elements, even if they aren't going to select them for any special CSS styling.