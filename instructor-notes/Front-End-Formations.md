# Level 1 - Overview & Updates

## 1.1

The instructor pronounces "meta" strangely, so if you're confused about what this "meeta" thing is, he's just saying it weird.

You will also see people disagree about how to pronounce "char" and "charset." Old school programmers are more likely to pronounce it "car" and "car-set" because they know that "char" is short for "character." I think it's more common nowadays to hear it pronounced like "char" as in to blacken or sear (I say "char"), but both ways are fine. Definitely do not try to correct anyone who says "car."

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
