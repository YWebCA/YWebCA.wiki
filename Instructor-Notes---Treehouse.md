## Treehouse &ndash; Front End Web Development

### [How to Make a Website](http://teamtreehouse.com/library/how-to-make-a-website)

#### Beginning HTML and CSS

I don't recommend this as a proper introduction, but it does cover semantic HTML and could supplement the speed of the Code School curriculum with a bit of a deeper dive.

#### HTML First

##### What is HTML?
This video is a bit jargony but a good intro to the Web after some basis in knowing how the Internet works. Supplement with some reading on serving documents and what a browser does (i.e. the request-response cycle and W3C standards).

##### Draw Wireframes
Always, always, always draw wireframes. Always.

##### Build Structure

##### Create the Content Containers

Make sure you understand what the DOM is and how it works. This video will not cover it.

#### Creating HTML Content

Nice slow, deep dive into the process of building out a site.

##### Use the Navigation Element

##### Structure the Image Gallery

##### Add Image Gallery Content

##### Build the Footer

##### Include External CSS

#### CSS: Cascading Style Sheets

##### What is CSS?
I think this might be a better introduction than Code School's. They touch on overrides right from the beginning. Don't worry if the selectors don't make a lot of sense&mdash;we'll cover that well separately.

##### Use ID Selectors
Remember that IDs have to be unique. That means that there can only ever be one element with that ID on a given page. If you want to apply the same styling to multiple elements, use a tag selector (all the list items: Figure 1), structural selector (all the even children of unordered lists: Figure 2), or a class (Figure 3).

<table>
    <tr>
        <td></td>
        <td>HTML tag</td>
        <td>CSS selector</td>
    </tr>
    <tr>
        <td>Figure 1</td>
        <td><pre><code>&lt;li&gt;&lt;/li&gt;</code></pre></td>
        <td><pre><code>li</code></pre></td>
    </tr>
    <tr>
        <td>Figure 2</td>
        <td><pre><code>&lt;ul&gt;
&nbsp;&nbsp;&lt;li&gt;Not this one&lt;/li&gt;
&nbsp;&nbsp;&lt;li&gt;THIS ONE&lt;/li&gt;
&nbsp;&nbsp;&lt;li&gt;Not this one&lt;/li&gt;
&nbsp;&nbsp;&lt;li&gt;THIS ONE&lt;/li&gt;
&lt;/ul&gt;</code></pre></td>
        <td><pre><code>ul li:nth-child(2n)</code></pre></td>
    </tr>
    <tr>
        <td>Figure 3</td>
        <td><pre><code>class="example"</code></pre></td>
        <td><pre><code>.example</code></pre></td>
    </tr>
</table>

##### Center the Wrapper
Centering *fixed-width `div`s* this way is very common, but it's difficult to explain how it works because it's a bit of a hack. At the very least, you must first understand the box model.

##### Take a Mobile-First Approach

#### Customizing Colors and Fonts

##### Use Color in CSS
A good description of hexadecimals and shorthand hex.

##### Use Classes in CSS

##### Organize CSS with Comments

Get creative with your block comments! Use punctuation, etc. to create patterns (called "[ASCII art](http://en.wikipedia.org/wiki/ASCII_art)").

Did you know that you can write comments in HTML, too? There are no single-line comments in HTML, so all comments start with `<!--` and end with `-->`. It is *not* recommended to use a double-hyphen (`--`) anywhere within the comment.

##### Pick Fonts and Set Relative Units

Make sure you understand the box model and the shorthand declarations for margin, padding, and border.
Still no box model. Doesn't explain margin/padding/border shorthand, either.

Curious about what an "em" is? It comes from typography, a little bit of which we will cover in class. The main reason to use percentages and ems is to avoid magic numbers. In programming, a magic number is a hard-coded value that has some rationale or constraints attached to it such that if those constraints were to change, the value would have to be changed by hand. Because the web is a mutable thing, we want to use values that will flow with our changing constraints (e.g. screen size and shape).

##### Resize Text
Some knowledge of typography basics will help this feel less like magic hand-waving.

#### Style Web Pages and Navigation

##### Style the Portfolio

I have a suspicion that the margin math in this video is incorrect. With your knowledge of the box model and margin collapsing, what do you think? Can you quickly write a page to confirm either way?

This tutorial also makes the cardinal sin of putting page-specific rules in the general CSS file that is linked on every page. Don't do that. Put page-specific rules in their own file and link it only to that page.

##### Style the Image Captions

I don't like how the instructor is making decisions for the "desktop version" of the page without explaining why, depriving you of the opportunity to see it when it's relevant. I can clarify these points for you if you'd like.

##### Polish the Navigation and Footer