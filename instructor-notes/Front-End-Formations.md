# Code School: Front-End Formations

###### Table of Contents

* Level 1: Overview & Updates&emsp;&bull;&emsp;[video 1.1](http://frontend.codeschool.com/levels/1/challenges/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Formations#11)
* Level 2: HTML5 Elements
    * 2.1 &ndash; Part 1&emsp;&bull;&emsp;[video](http://frontend.codeschool.com/levels/2/challenges/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Formations#21)
    * 2.7 &ndash; Part 2&emsp;&bull;&emsp;[video](http://frontend.codeschool.com/levels/2/challenges/7)
* Level 3: HTML5 Forms&emsp;&bull;&emsp;[video](http://frontend.codeschool.com/levels/3/challenges/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Formations#31)
* Level 4: CSS3 Styles
    * 4.1 &ndash; Part 1&emsp;&bull;&emsp;[video](http://frontend.codeschool.com/levels/4/challenges/1)
    * 4.11 &ndash; Part 2&emsp;&bull;&emsp;[video](http://frontend.codeschool.com/levels/4/challenges/11)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Formations#411)
* Level 5: Fonts & Interactions&emsp;&bull;&emsp;[video](http://frontend.codeschool.com/levels/5/challenges/1)&emsp;&bull;&emsp;[notes](https://github.com/adorableio/YWebCA/wiki/Front-End-Formations#51)

<br />

-----

<br />

## Level 1 - Overview & Updates

### 1.1

[Watch the video.](http://frontend.codeschool.com/levels/1/challenges/1)

<br />

#### Overview

The instructor pronounces "meta" strangely, so if you're confused about what this "meeta" thing is, he's just saying it weird.

You will also see people disagree about how to pronounce "char" and "charset." Old school programmers are more likely to pronounce it "car" and "car-set" because they know that "char" is short for "character." I think it's more common nowadays to hear it pronounced like "char" as in to blacken or sear (I say "char"), but both ways are fine. Definitely do not try to correct anyone who says "car."

<br />

#### Doctype

	<!DOCTYPE html>

This just means to use the latest version of HTML, which is now HTML5. You probably won't have to use an HTML 4 doctype. If you do, you can just copy it from somewhere (they're long and annoying).

<br />

#### Meta Declaration

The meta declaration defines metadata for the page to be rendered. It doesn't have a closing version tag. Mostly we don't have to worry about what all these attributes mean because they're either obsolete or very rare.

HTML 4

    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

HTML5

    <meta charset="UTF-8">

The `charset` sets a <i>charset declaration</i>, which is the charset (or <i>character set</i>) used for the serialized form of the webpage. Basically: what character set did we code the page in? All users are encouraged to use UTF-8, which is a very simplified character set and the reason why we have to use codes like `&trade;` (&trade;) and `&copy;` (&copy;) even though we can use these characters in other programs and they show up on web pages.

UTF-8 stands for <i>Universal Character Set &ndash; Transformation Format &ndash; 8-bit</i>. It uses eight bits&mdash;eight binary places&mdash;to encode characters. That's only 256 characters! (And most of them are invisible characters and system commands.)

<br />

#### Script Tag

The HTML `<script>` element is used to embed or reference an executable script within an HTML or XHTML document.

HTML 4

    <script type="text/javascript" src="file.js"></script>

The `type` attribute identifies the scripting language of code embedded within a `script` element or referenced via the element’s `src` attribute. This is specified as a MIME type (examples of supported MIME types include `text/javascript`, `text/ecmascript`, `application/javascript`, and `application/ecmascript`). If this attribute is absent, the script is treated as JavaScript. So if you're embedding JavaScript in an HTML5 page, you don't need a `type`. Thus...

HTML5

    <script src="file.js"></script>

<br />

### Link Tag

The HTML Link Element (`<link>`) specifies relationships between the current document and an external resource. Possible uses for this element include defining a relational framework for navigation. This element is most often used to link to style sheets.

HTML 4

    <link rel="stylesheet" type="text/css" href="file.css">

The `type` attribute is used to define the type of the content linked to. The value of the attribute should be a MIME type such as `text/html`, `text/css`, and so on. The common use of this attribute is to define the type of style sheet linked and the most common current value is `text/css`, which indicates a Cascading Style Sheet format and is assumed if you leave `type` out. Hence...

HTML5

    <link rel="stylesheet" href="file.css">

<br />

-----

<br />

## Level 2 - HTML5 Elements

### 2.1

[Watch the video.](http://frontend.codeschool.com/levels/2/challenges/1)

<br />

#### Italic, Bold, Emphasis, & Strong

While the italic and emphasis and the bold and strong tags may appear to have the same respective effects, there are important differences. The `<i>` and `<b>` tags represent changes to the *syntax* of your copy. `<em>` and `<strong>` tags represent changes to the *semantics* of your copy. Syntactical changes mean an actual change to the format of the copy. Semantic changes mean a change to the meaning of the copy.

The HTML `<i>` Element represents a range of text that is set off from the normal text for some reason, for example, technical terms, foreign language phrases, or fictional character thoughts. It is typically displayed in italic type. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i)

The HTML `<b>` Element represents a span of text stylistically different from normal text, without conveying any special importance or relevance. It is typically used for keywords in a summary, product names in a review, or other spans of text whose typical presentation would be boldfaced. Another example of its use is to mark the lead sentence of each paragraph of an article. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/b)

The HTML `<em>` element (or HTML Emphasis Element) marks text that has stress emphasis. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em)

The HTML Strong Element (`<strong>`) gives text strong importance. It has the same semantic effect as highlighting a word or phrase. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong)

<br />

#### Classes

"So, what's a class?" you may wonder, and rightly so, as we haven't covered it yet. `class` is an attribute (that almost any HTML element can have) which you can use to label an element in a meaningful way. You us it like this:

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

*For more information see the [instructor notes for Front-End Foundations Level 3.1](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#ids-and-classes).*

<br />

### 2.7

[Watch the video.](http://frontend.codeschool.com/levels/2/challenges/7)

<br />

-----

<br />

## Level 3 &ndash; HTML5 Forms

### 3.1

[Watch the video.](http://frontend.codeschool.com/levels/3/challenges/1)

<br />

#### Focus

Focus is a word you'll hear a lot, especially in talking about web forms, but, more than likely, no one every told you what this means. The focus means which component of the user interface is active and selected to recieve input. Different windows in your OS's GUI (graphical user interface) can have focus, and different form elements on a web page can have focus. A focused element can receive keyboard input and respond to scrolling and other touchpad gestures.

You're probably already accustomed to changing focus in web forms by clicking into the different input boxes. You can also use the tab key to focus any clickable element on a page, even links.

##### OS X Quirks

Normally one changes which window has focus by clicking on or into the window that you want to focus. OS X's menu bar is contextual and will change to reflect whichever application has focus. Remember that windows can be hidden behind each other or in different desktops. Use Missiong Control (three-finger swipe up) to see all your desktops and all windows in them. Command-Tab will allow you to cycle through all open applications.

Did you know: you don't have to focus a component to scroll it. Just position the mouse over the component and scroll away. This is very convenient for scrolling text areas within web pages or quickly scrolling a documentation page while typing in another window.

##### OS X Tools

[Check out this useful guide to Apple gestures.](http://support.apple.com/en-us/HT4721)

[All the OS X keyboard shortcuts you ever wanted.](http://support.apple.com/en-us/HT201247)

Can't memorize these things? Try [Cheatsheet](http://www.cheatsheetapp.com/CheatSheet/). By holding the Command key, Cheatsheet pops up an extensive list of hotkeys, both for OS X and for whichever application currently has focus. Neat, huh?

(You can also try putting hotkeys in your Anki deck.)

<br />

#### Regular Expressions Preview

Regular expressions are sequences of characters that specify search patterns. Regular expressions are a "regular language" and can only search other regular languages. What makes a language regular is difficult to describe succinctly and without a lot of math, but it's useful to understand that regular languages are very simple and there are certain kinds of logic they can't express. By way of example, HTML is way more complex than a regular grammar and cannot be parsed with regular expressions, but regular expressions *can* do things like find every valid telephone number in a document.

We will tackle regular expressions more in-depth when we get to JavaScript. Check out [this MDN article](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) to get a jump on it.

Grammars are a very complicated topic in computer science that people have made careers out of. For the truly curious, here are some terms to Google:
* Chomsky hierarchy
* Regular language / Regular grammar
* Automata theory
* Finite automata / Finite state-machine

And [a great thread on StackOverflow about whether or not HTML is a context-free language](http://stackoverflow.com/questions/5175840/is-html-a-context-free-language) (spoiler: [it isn't](http://stackoverflow.com/a/1732454)).

<br />

-----

<br />

## Level 4 &ndash; CSS3 Styles

### 4.1

[Watch the video.](http://frontend.codeschool.com/levels/4/challenges/1)

<br />

### 4.11

[Watch the video.](http://frontend.codeschool.com/levels/4/challenges/11)

<br />

#### RGBa and HSLa

##### RGB

You should remember how hexadecimal colors work from [Front-End Foundations](https://github.com/adorableio/YWebCA/wiki/Front-End-Foundations#23---hexadecimal-color). `rgb()` is much the same, except that the components for red, green, and blue channels are specified in *decimal* rather than hexadecimal. Because 0xff equals 255 in the decimal system, white would be

    rgb(255,255,255)

`rgba()` adds the alpha channel, which is defined as a range from 0 (totally transparent) to 1 (totally opaque). So semi-transparent gray would look like

    rgba(128,128,128,0.5)

See the `rgb()` and `rgba()` sections [in this MDN article](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value).

##### HSL

HSL is a system of defining colors that stands for hue-saturation-lightness. HSL is nice because it's more intuitive than mixing amounts of light (like RGB), and if you're animating with CSS3, you tend to get better-looking color shifts interpolating over HSL space.

**Hue** is represented as an angle in the color wheel where 0 or 360 degrees is red. Because it's a circle, the value "wraps around" such that you can even have negative values. -120 and 240 are both the same hue of blue. 480 and 120 are the same hue of green. So if we wanted to animate a continuous rainbow, we could set the saturation and lightness and just animate the hue.

**Saturation** represents how vibrant or how colorful a color is. 100% is full color and 0% is totally gray. In color theory we call desaturated colors "neutral." So a color with a saturation of 20% is more neutral than an 80% saturated color.

**Lightness** represents how light or dark a color is. 100% is white, 0% is black, and 50% is "normal". In color theory we would call lightness greater than 50% to be tints of the given hue, and lightness lower than 50% to be shades of the given hue.

Like `rgba()`, `hsla()` adds an alpha channel to represent the opacity of a color where 0 is totally transparent and 1 is completely opaque.

See the `hsl()` and `hsla()` sections [in this MDN article](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value).

<br />

#### Opacity Tips and Tricks

The video gives presents the example of what can happen when you play with the opacity of parent elements and then have the unintended effect of dimming all the children as well.

HTML

    <div class="parent">
        <p class="child">Oh noes!</p>
    </div>

CSS

    .parent {
        background-image: url('images/bg.png');
        opacity: 0.5;
    }

So what can you actually do? Well, a couple things. If you're in a restricted environment (i.e. you can't touch the HTML), you can make the background a solid color and use `rgba()` or `hsla()`.

    .parent {
        background-color: hsla(120,100%,50%,0.5);
    }

If you have a background image, you can use Photoshop or another image editing program to make a version of the image that's semi-transparent and save it as a PNG-24 with transparency. Then make sure the background color is transparent so it doesn't show through.

    .parent {
        background-image: url('images/trans-bg.png');
        background-color: transparent;
    }

Don't want to edit the image? Try this:

    .parent::before {
        content: '';
        position: absolute;
        z-index: 1;
        width: 100%;
        height: 100%;
        background-image: url('images/bg.png');
        opacity: 0.5;
      }
      .child {
        position: absolute;
        z-index: 2;
      }

It's kind of insane, but it'll work. The `content` property is required for the `:before` element to render. The `z-index` of the pseudo-element must be lower than that of the child, so both need to be positioned absolutely for `z-index` to apply. This workaround is necessary because pseudo elements render *after* (i.e. on top of) normal elements, and we want ours underneath.

Oh, and watch that if you change the positioning of the parent, you'll have to give it a fixed-value height. I think. It's screwy. I would try really hard to avoid this situation in the first place.

If you *can* change the HTML file, the fix is actually pretty simple:

HTML

    <div class="parent">
        <div class="bg"></div>
        <p class="child">Oh noes!</p>
    </div>

CSS

    .parent { position: relative; }
    .bg {
        position: absolute;
        width: 100%;
        height: 100%;
        background-image: url('images/bg.png');
        opacity: 0.5;
    }
    .child { position: relative; }

Absolute positioning gets the `bg` `div` out of the way of any children that may follow. Relatively positioning the parent keeps the `bg` `div` in place. And make sure the `bg` `div` is the first child of the parent.

<br />

#### Grammar Warning!

**The video screws this up!**

*This* is an **ellipse**:

![Ellipse](https://github.com/adorableio/YWebCA/wiki/images/ellipse.png)

*This* is an **ellipsis**:

![Ellipsis](https://github.com/adorableio/YWebCA/wiki/images/ellipsis.jpg)

Please note that the plural forms: *ellipses*, while spelled the same, are pronounced differently.

> ellipse  &rarr; ellipses = [eh-LIPS-es]

> ellipsis &rarr; ellipses = [eh-LIPS-EES]

<br />

-----

<br />

## Level 5: Fonts & Interactions

### 5.1

[Watch the video.](http://frontend.codeschool.com/levels/5/challenges/1)

<br />

#### `@font-face`

Get used to this, because it's going to be where you spend a lot of your CSS-writing time: compatibility issues abound in CSS3. `@font-face` is one of the gnarliest examples (so if you can work with this, normal polyfill will be a breeze).

You may be aware that fonts come in a ton of different formats, and it seems that every operating system and browser has their own favorite format. So, in order to use custom fonts in our webpages, we need to be able to provide all those different file formats to our users, regardless of what operating system and browser combination they have.

Here's a template you can use for all your `@font-face` needs.

    @font-face {
        font-family: 'Font Name';
        src: url('FontName.eot');                           /* IE9 Compatibility Modes */
        src: url('FontName.eot?') format('eot'),            /* IE6-IE8 */
             url('FontName.woff') format('woff'),           /* Modern Browsers */
             url('FontName.ttf')  format('truetype'),       /* Safari, Android, iOS */
             url('FontName.svg#svgFontName') format('svg'); /* Legacy iOS */
        font-style: normal;
        font-weight: normal;
    }

Don't have all those formats? Try [FontSquirrel's @font-face Kit Generator](http://www.fontsquirrel.com/tools/webfont-generator).

*Make sure that when you use custom web fonts that you have the appropriate licensing to distribute those fonts. If you can, put a comment near your `@font-face` rule that points to the license.*

Want to use multiple custom fonts on a page? You can specify `@font-face` multiple times.

    @font-face {
        font-family: 'Font1';
        ...
    }
    @font-face {
        font-family: 'Font2';
        ...
    }

##### [Smashing Magazine has written a wonderful and very thorough article about the crazy world of web fonts. If you have any questions, look at this.](http://www.smashingmagazine.com/2011/03/02/the-font-face-rule-revisited-and-useful-tricks/)

<br />

#### `font-style` and `font-weight`

The video shows an example of using the custom font OpenSansBold as the bold version of OpenSansRegular by specifying the `font-weight`. What they showed was a little confusing, so here's how it would look all written out in your code:

    @font-face {
        font-family: 'OpenSansRegular';
        src: url('OpenSansRegular-webfont.eot');
        font-weight: normal;
    }
    @font-face {
        font-family: 'OpenSansRegular';        /* same font-family */
        src: url('OpenSansBold-webfont.eot');  /* different file   */
        font-weight: bold;                     /* different weight */
    }

Sort of similarly, if you were using a cursive font like [Leckerli One](http://www.google.com/fonts#QuickUsePlace:quickUse/Family:Leckerli+One), you should specify `font-style: cursive`.

<br />

#### `transform: scale()`

When the video talks about a "unitless number," what they mean is a percentage. `scale(1.2)` means to scale by 120%. `scale(0.3)` means to scale by 30%. It's not the secret code they make it out to be.

<br />

#### Fun with Transitions

Three demos using transitions have been [uploaded to the main repository](https://github.com/adorableio/YWebCA/tree/master/css/transitions).

`universal-transitions.html` shows how you can set all the transitions on your page with a one-declaration rule. It's a great starting point for more tweaking with duration, easing, and delay.

`wrapper-trigger.html` shows how targeting an element can effect a change on sibling or child elements.

`asymmetrical-transitions.html` demonstrates how the transition into and out of a state can be different. Take careful note of when which transition is doing the work.

`multiple-transitions.html` shows how you can specify properties to have separate transitions. Carefully timining delays, you can create interesting animated effects.

##### Jargon Note

All of these demos could be called "prototypes" or "proofs of concept." Tests like these can be thrown together quickly and in an environment where experimenation will not harm a larger project.

In technical prototypes, primary-colored rectangles or Google image search results standing in for production art and designed effects are often called "programmer art."

Designers are more likely to refer to programmer art as "FPO", meaning "for placement only," a hold-over from designing layouts in the pre-digital era.
