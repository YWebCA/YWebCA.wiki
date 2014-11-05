# Level 1 - Overview & Updates

## 1.1

### Overview

The instructor pronounces "meta" strangely, so if you're confused about what this "meeta" thing is, he's just saying it weird.

You will also see people disagree about how to pronounce "char" and "charset." Old school programmers are more likely to pronounce it "car" and "car-set" because they know that "char" is short for "character." I think it's more common nowadays to hear it pronounced like "char" as in to blacken or sear (I say "char"), but both ways are fine. Definitely do not try to correct anyone who says "car."

#### Doctype

HTML 4.01 Strict

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/
strict.dtd">

HTML 4.01 Transitional

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://
www.w3.org/TR/html4/loose.dtd">
1

HTML 4.01 Frameset

    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Frameset//EN" "http://www.w3.org/
TR/html4/frameset.dtd">

HTML5

	<!DOCTYPE html>

This just means to use the latest version of HTML, which is now HTML5.

#### Meta Declaration

The meta declaration defines metadata for the page to be rendered. It doesn't have a closing version tag. Mostly we don't have to worry about what all these attributes mean because they're either obsolete or very rare.

HTML 4

    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">

HTML5

    <meta charset="UTF-8">

The `charset` sets a <i>charset declaration</i>, which is the charset, or <i>character set</i>, used for the serialized form of the webpage. Basically: what character set did we code the page in? All users are encouraged to use UTF-8, which is a very simplified character set and the reason why we have to use codes like `&trade;` (&trade;) and `&copy;` (&copy;) even though we can use these characters in other programs and they show up on web pages.

UTF-8 stands for UTF-8 <i>Universal Character Set &ndash; Transformation Format &ndash; 8-bit</i>. It uses eight bits&mdash;eight binary places&mdash;to encode characters. That's only 256 characters! (And most of them are invisible characters and system commands.)

#### Script Tag

The HTML `<script>` element is used to embed or reference an executable script within an HTML or XHTML document.

HTML 4

    <script type="text/javascript" src="file.js"></script>

The `type` attribute identifies the scripting language of code embedded within a `script` element or referenced via the element’s `src` attribute. This is specified as a MIME type (examples of supported MIME types include `text/javascript`, `text/ecmascript`, `application/javascript`, and `application/ecmascript`). If this attribute is absent, the script is treated as JavaScript. So if you're embedding JavaScript in an HTML5 page, you don't need a `type`. Thus...

HTML5

    <script src="file.js"></script>

#### Link Tag

The HTML Link Element (`<link>`) specifies relationships between the current document and an external resource. Possible uses for this element include defining a relational framework for navigation. This Element is most often used to link to style sheets.

HTML 4

    <link rel="stylesheet" type="text/css" href="file.css">

The `type` attribute is used to define the type of the content linked to. The value of the attribute should be a MIME type such as `text/html`, `text/css`, and so on. The common use of this attribute is to define the type of style sheet linked and the most common current value is `text/css`, which indicates a Cascading Style Sheet format and is assumed if you leave `type` out. Hence...

HTML5

    <link rel="stylesheet" href="file.css">

-----

# Level 2 - HTML5 Elements

## 2.1

### Italic, Bold, Emphasis, & Strong

While the italic and emphasis and the bold and strong tags may appear to have the same respective effects, there are important differences. The `<i>` and `<b>` tags represent changes to the *syntax* of your copy. `<em>` and `<strong>` tags represent changes to the *semantics* of your copy. Syntactical changes mean an actual change to the format of the copy. Semantic changes mean a change to the meaning of the copy.

The HTML `<i>` Element represents a range of text that is set off from the normal text for some reason, for example, technical terms, foreign language phrases, or fictional character thoughts. It is typically displayed in italic type. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i)

The HTML `<b>` Element represents a span of text stylistically different from normal text, without conveying any special importance or relevance. It is typically used for keywords in a summary, product names in a review, or other spans of text whose typical presentation would be boldfaced. Another example of its use is to mark the lead sentence of each paragraph of an article. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/b)

The HTML `<em>` element (or HTML Emphasis Element) marks text that has stress emphasis. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em)

The HTML Strong Element (`<strong>`) gives text strong importance. It has the same semantic effect as highlighting a word or phrase. [Read more...](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong)

-----

### Classes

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
