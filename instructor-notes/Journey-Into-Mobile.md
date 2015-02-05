# Instructor Notes: Journey Into Mobile

###### Table of Contents

* Level 1: Foundations for Mobile&emsp;&bull;&emsp;[video](http://mobileweb.codeschool.com/levels/1)&emsp;&bull;&emsp;[instructor notes](https://github.com/adorableio/YWebCA/wiki/Journey-Into-Mobile#Level-1-Foundations-for-Mobile)
* Level 2: Fluid Layouts&emsp;&bull;&emsp;[video](http://mobileweb.codeschool.com/levels/2)&emsp;&bull;&emsp;<del>instructor notes</del>
* Level 3: Adaptive Adventures&emsp;&bull;&emsp;[video](http://mobileweb.codeschool.com/levels/3)&emsp;&bull;&emsp;[instructor notes](https://github.com/adorableio/YWebCA/wiki/Journey-Into-Mobile#level-3-adaptive-adventures)
* Level 4: Responsive Adventures&emsp;&bull;&emsp;[video](http://mobileweb.codeschool.com/levels/4)&emsp;&bull;&emsp;[instructor notes](https://github.com/adorableio/YWebCA/wiki/Journey-Into-Mobile#level-4-responsive-adventures)
* Level 5: Responsive Media&emsp;&bull;&emsp;[video](http://mobileweb.codeschool.com/levels/5)&emsp;&bull;&emsp;[instructor notes](https://github.com/adorableio/YWebCA/wiki/Journey-Into-Mobile#level-5-responsive-media)
* Wrap Up&emsp;&bull;&emsp;[video](https://www.codeschool.com/account/courses/journey-into-mobile)

<br/>

-----

<br/>

## Level 1: Foundations for Mobile

[Watch the video.](http://mobileweb.codeschool.com/levels/1)

<br/>

### The Universal Web

What does that mean? The <b>universal web</b> is thinking of content on the World Wide Web completely agnostic of the device used to access it. From a design standpoint, this means that we should have a particular device in mind when we design our content, layout, and styles.

<br/>

### Oh noes, maths!

Before you whine and gnash your teeth about having to do math to be a designer, take a peek at [pxtoem.com](http://www.pxtoem.com). It takes care of most of those common conversions for you.

<br/>

-----

<br/>

## Level 2: Fluid Layouts

[Watch the video.](http://mobileweb.codeschool.com/levels/2)

<br/>

-----

<br/>

## Level 3: Adaptive Adventures

[Watch the video.](http://mobileweb.codeschool.com/levels/3)

<br/>

### Queries

So...what is a query, anyway? The English language definition is a "question" or "inquiry."

But we see this term a lot in tech, and it's usually in reference to databases. A database query is basically a search you run on a database&mdash;you put in a query and you get out a chunk of data as a result. Sometimes, rather than processing the search, a database can return you a "query object" that you can save or manipulate or resubmit or even query a different database in order to get the exact data you want. So a query isn't the result you get but the question you ask.

Query as in "media query" is also a sort of non-English definition. You can think of it like the CSS querying the user's device, and only if the device meets the conditions of the media query are its contents are applied. Or you can think of it as the device querying for the CSS it should be showing and only renders the CSS for the media queries that fit.

Whichever way you think if it, CSS media queries are an if-then situation. *If* these conditions are in play, *then* we do this CSS. If not, then we don't.

    @media screen and (max-width: 320px) { ... }

means that *if* we're dealing with a screen (and not `print`, etc.) **and** *if* our width is 320px or less, *only then* will the CSS inside be rendered.

We usually put media queries at the bottom of our CSS files because we want the media-specific styles to override the general styles that are cascading from above.

<br/>

### Errata

At 8:53 the instructor says, "As we adapt to a mobile environment we're gonna clear all of those floats..." which is incorrect. He *removes* the floats.

As you remember, to clear a float is to make following elements not wrap around or flow around floated elements but to follow them as though the floated elements were block-level rather tha inline.

In this example, the instructor wants the elements in question to not float at all but to occupy their default (static) positions.

The instructor makes this mistake again at 9:40 as well as in future levels.

<br/>

### Nested CSS

You may have noticed that media queries have added a new structural syntax to our CSS: nesting. The query looks like any old selector, followed by curly braces and with stuff inside. But that stuff inside isn't declarations, it's *whole rules*.

Now we can't normally do that in CSS, so don't start nesting things elsewhere. However, nesting *is* a feature of most CSS pre-processors, such as Sass. So if you really like that idea, take a look at Sass. CSS pre-processors are very popular among web developers (designers, not so much).

<br/>

### Property value `inherit`

A lot of CSS properties will accept the value of `inherit`. Why? What does it do? Consider the following:

HTML

    <section class="parent">
        <article class="child">
            ...
        </article>
    </section>

CSS

    section.parent { width: 50%; }
    article.child  {}

If you don't give `article.child` a width, it will take up as much room as it can: all of the parent's width, which is 50% of its parent's (the grandparent's) width.

Say, later on, you do give `article.child` a width but in your mobile site, you want it to go back to its default no-given-width state. You can't say `width: none`. And you don't want to do `width: 100%` because it might have some padding or border that will break your layout. But you *can* say `width: inherit`.

By default, a lot of properties of a lot of elements inherit their values from their parents, so if you want them to act in a default way, you can tell them to `inherit` to undo styles that have been done. Another keyword that may help you undo messy CSS or avoid math and magic numbers is `auto`. Check the MDN to see which properties accept which value and what effects they have.

Another great undo button is `position: static`, which is the default positioning of all elements, and actually isn't considered a position at all (absolutely positioned children will ignore it).

<br/>

-----

<br/>

## Level 4: Responsive Adventures

[Watch the video.](http://mobileweb.codeschool.com/levels/4)

<br/>

### Challenge 5

The question is worded poorly. They mean the width at which the logo and nav stack.

(Try 720px.)

<br/>

-----

<br/>

## Level 5: Responsive Media

[Watch the video.](http://mobileweb.codeschool.com/levels/5)

<br/>

### Polyfill and Prefixing

By now you may have run into properties like `-moz-transform` and `-webkit-min-device-pixel-ratio`. What's up with this stuff?

The CSS specification is a living document. As we've talked about before, there are new features being added to the spec all the time, and as those features move through experimental phases and into the standard, they are slowly adopted by the different browsers. Look at [the caniuse.com entry for media querying with `min-resolution` and `max-resolution`](http://caniuse.com/#feat=css-media-resolution). We can see that it's only partially supported, and that's even with the current versions of browsers. Even if you plan for all of your users to have Chrome or Firefox, what if they have an older version that does support the features you want to use?

Polyfill in CSS is an attempt to make your code more cross-browser compatible and backwards-compatible in the event that your users have older versions of browsers or browsers that are slow about adopting features.

Remy Sharp seems to have coined the term: "A polyfill, or polyfiller, is a piece of code (or plugin) that provides the technology that you, the developer, expect the browser to provide natively." He also cites a couple of his peers:

Alex Sexton defines polyfill as "a form of Regressive Enhancement." If "progressive enhancement" is when you add something to make something new better, and "graceful degradation" is when you design something to break in a way that doesn't feel broken (for example, if you're buttons still look good even if the rollover animation doesn't work), then "regressive enhancement" sounds right for what we're doing.

Paul Irish defines polyfill as "a shim that mimics a future API providing fallback functionality to older browsers." (A shim, in woodworking or typesetting, is a sliver of material used to fill a small gap. Makes sense.)

There are tons and tons of JavaScript plugins meant to help you out of all sorts of jams. But the most common, easiest, quickest, and safest way to get newer features to work in older browsers is by prefixing. By using proprietary prefixes, you are essentially telling older browsers to use their vendor-specific, experimental implementations of features that are now being more widely adopted&mdash;at least widely enough that you feel confident in using them. Thus, you might also hear these called "vendor prefixes".

And here's what they would look like used with the `transition` property:

    selector {
        -webkit-transition: ...
           -moz-transition: ...
            -ms-transition: ...
             -o-transition: ...
                transition: ...
    }

It's really common to see them indented this way for readability.

Now here are some pitfalls:

1. Not all vendor prefixes exist for the properties you're looking for. You have to look each one up individually.
2. Some of the vendor-specific properties and values are entirely different from each other (e.g. `display: flex` or `opacity`).
3. You have to keep all this stuff up to date every time a new browser releases or you decide to stop supporting a version.

So what can you do? Fortunately, there are tools to help you out with your prefixing nightmares, too. [CSS-Tricks has a wonderful article on vendor prefixes](http://css-tricks.com/how-to-deal-with-vendor-prefixes/) which you should refer to when the time comes to make your project production-ready.

**So an important note: this is not something to worry about while you're actively developing your site. This is something to do when you're *done*.**

That is, unless something isn't rendering properly in your test browser. If you're testing with Chrome and, in the developer tools, you see a yellow warning triangle next to a property, that means that property doesn't exist or is unsupported, so it won't render. `-webkit-` vendor prefixes might help get your fancy new feature working.
