# Selective Selectors

## Overview and Purpose

A thorough and comfortable knowledge of CSS selectors and the power they wield is vital to a mastery of CSS. This exercise is intended to give you experience navigating the DOM tree of a document written by another developer as well as drill you on the use of both common and obscure CSS selectors. As an added bonus, you'll have the opportunity to stretch your creative muscle to make something fun and potentially interactive.

### Before you begin...

You should have an understanding of id selectors, class selectors, attribute selectors, relational selectors, pseudo-selectors, and pseudo elements. Please use the [Code School courses](https://github.com/adorableio/YWebCA/wiki/CSS#code-school), [Mozilla Developer Network articles](https://github.com/adorableio/YWebCA/wiki/CSS#mozilla-developers-network), and [tools](https://github.com/adorableio/YWebCA/wiki/CSS#tools) linked in the [CSS Module](https://github.com/adorableio/YWebCA/wiki/CSS) to achieve this proficiency.

### What to expect

Like the HTML project, you will be working with code written by another developer, but you will not be changing the other developer's code&mdash;you'll be adding to it. You will work with the Chrome Developer Tools to understand the document's DOM tree and construct a CSS file with your text editor. Upon completion of this exercise, you should have a better understanding of CSS selectors and gained experience in a very common workflow in front-end development.

## Instructions

Acquire the necessary files for the project, either from the [YWebCA repository](https://github.com/adorableio/YWebCA/tree/master/css) or thumb drive.
* `selectors.html` &ndash; Open this in Chrome and open the Developer Tools.
* `selectors.css` &ndash; You do not have to look at this file at all. It is included in `selectors.html`. Just make sure it's in the same folder as `selectors.html`.
* `pattern.css` &ndash; Open this file in your text editor. This is where you will write all your code. Make sure `pattern.css` is in the same folder as `selectors.html`.

In Chrome you will see a dim gray 16x16 grid of cells. Your task is to imagine a 16x16 image or pattern to paint in these cells and implement it by writing `pattern.css`. Use Chrome Developer Tools to explore the DOM tree and understand what selectors you need to use to draw your pattern. In doing so, please try your best to use as many of these selectors as possible:

* id selector
* class selector
* attribute selector

* relationship selectors:
    * descendent
    * child / direct descendent
    * sibling

* pseudo-selectors
    * `:hover`
    * `:first-child`
    * `:last-child`
    * `:nth-child`
    * `:nth-last-child`
    * `:nth-of-type`
    * `:first-of-type`
    * `:last-of-type`

Use the pseudo-elements `:before` or `:after` to "sign" your work.

### Tips

* If you hover over an element in the DOM tree in Chrome Developer Tools, that element will be highlighted in the page so you can see where it's rendering.
* Use the `background-color` property to color in a cell.
* Try using the :hover state to make your image interactive!
* Use some CSS3 transitions and other fun stuff if you have time. Consider saving another copy of `pattern.css` to use as a sandbox after you're happy with your work.

### [Need a hint?](https://github.com/adorableio/YWebCA/wiki/selective-selectors-example)

## Deliverables

We will determine the deadline for the Selective Selectors exercise once everyone is into the CSS module and can make a reasonable projection. The deadline for the Selective Selectors exercise will be our first demo day. Everyone will have the opportunity to demo their exercise to the class. However complete your exercise is by your demo time is what you get to show.

It is in your best interest to polish your exercise after demo day so it's to a point where you would be proud to put it on your portfolio site&mdash;because that's where it's going!

## Next Steps

Finish up the CSS module, and then you'll be ready for the CSS Zen Garden project.