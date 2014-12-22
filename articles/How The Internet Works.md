The internet is a complicated thing, but its concepts are pretty simple.

The goal of this document is to provide an overview of how the pieces fit together, along with supplementary resources should you want to dig deeper.

## So, what is the internet?
At its simplest, the internet is a group of computers talking to each other (i.e. a computer network).

If computers were buildings, the internet would include them and all of the infrastructure connecting them: streets, plumbing, electrical wires, etc.

The "web" is a subset of the internet: it's like the streets, highways, and all the buildings you can _drive_ to.

__Q__: Can you guess what a web browser would be, in this analogy?
__A__: A car.

## What happens when you type a web address into your browser?
Keeping with the previous analogy, imagine that you're going to pick up a pie from a new bakery.

### Step 1: Getting There
Typing "google.com" into your web browser is a lot like typing the bakery's address into your vehicle's GPS.
You know where you need to go, but you may not know how to get there. So you rely on the GPS to direct you.
Similarly, your computer doesn't actually know how to get to google.com!
Instead, it relies on special computers (called [DNS Servers](http://computer.howstuffworks.com/dns.htm)) to direct it to google.com.

Just as two buildings can't have the same address, neither can two computers.
A computer's unique address is called an IP address.
DNS servers essentially translate google.com into an IP address that your computer can talk to directly.

#### Aside
In this `browser -> DNS -> server` pattern, DNS is what's called an _abstraction layer_.
These layers are extremely useful and thus ubiquitous in computer architecture and programming.

When you have two things that directly interact, changing one means changing the other:
if you were talking directly to Google's server (via an IP address) and they then changed their IP address, you'd be lost!
You would have to track down their new IP address, and update your browser accordingly.

You can solve this problem by introducing an abstraction layer, which defines _how_ things interact.
Think of it as a contract: if you promise to talk to "google.com" and Google promises to respond from there, Google is free to change its server's IP without you having to know or care.
As an added bonus, "google.com" is a lot easier to remember than an IP address (i.e. 173.194.116.7).

### Step 2: Obtaining Pie
Once you've arrived at the bakery, you need to get your pie!
You ask the baker for a pie. In response, he reaches into the display case and fetches your delicious treat.

The internet is made up of these kinds of interactions:
1. Someone (the client) requests a thing (resource)
2. Someone else (the server) acknowledges that request, and responds with the resource
3. The client receives the requested resource.

There are many kinds of transactions, and these are the streets, plumbing, and electric wires we mentioned earlier.
Advanced: [list of protocols with descriptions](http://en.wikibooks.org/wiki/A-level_Computing/AQA/Computer_Components,_The_Stored_Program_Concept_and_the_Internet/Structure_of_the_Internet/Protocols)

The Hypertext Transfer Protocol, or HTTP (roads), is the main form of transaction between a web browser and a web server.
This makes sense: web pages are ultimately just text!

# Putting It All Together: The Pieces Of A Web Address

`http://en.wikipedia.org/wiki/YWCA`

* `http://` is the __protocol__. As mentioned earlier, it is _how_ you are interacting with the server.
* `en.wikipedia.org` is the __server name__. It is _where_ you are requesting from.
* `/wiki/YWCA` is the __resource name__. It is _what_ you are requesting.

#### Advanced: HTTP and REST
Now that we've got a basic idea of what HTTP is, let's dive a little deeper into how it's used in web development.

We've seen that HTTP focuses on the concept of a resource (a pie, for example).
In fact, URL stands for Universal Resource Locator; it describes the resource you are requesting.
As we saw, typing a URL into your browser sends that request to the server.

In the simplest case, that resource is a static web page, one that doesn't change.
In the early days of the web, this was the norm.

Nowadays, though, things aren't so simple. We interact with web sites in much more complex ways.
We sign up for and log in to accounts. We create and curate lists. We upload and view files.

In computer science, these interactions are generalized into four functions known lovingly as [CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete).
Using pie as an example, here are the CRUD functions:

* __Create__: baking a pie
* __Read__: getting the pie out of the fridge
* __Update__: taking a slice of pie
* __Delete__: throwing the pie away

HTTP defines several [methods](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) for talking to a server.
Here are the main HTTP methods and their CRUD analogues:

* __GET__: Read
* __POST__: Create
* __PUT__: Update
* __DELETE__: Delete

The simplest case, typing a URL into your browser, is always a GET.
This makes sense: you're _get_ting a web page.
Another example is filling out your billing info and hitting the "Buy Now" button.
This is usually a POST method: you're sending your information to the server, and asking it to _create_ an order.

[REST](http://en.wikipedia.org/wiki/Representational_state_transfer) formalizes CRUD for the web.
Unlike HTTP, REST is not an official standard; it is an architectural style meant to standardize our web interactions.
It defines what the combination of an HTTP method and a URL _means_.

Here's a nice table from Wikipedia:

![RESTful HTTP Methods](https://github.com/adorableio/YWebCA/wiki/images/REST.png)

A web service that conforms to this style is said to be "RESTful."

For a more in-depth explanation of HTTP and REST, see [this page](http://code.tutsplus.com/tutorials/a-beginners-guide-to-http-and-rest--net-16340)
