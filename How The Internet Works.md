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

#### Advanced: Request/Response Cycle
TODO: Explain how the server uses the request to build a response.
This might also be an opportunity to talk about sessions and cookies and how they provide the server context (state) for the request.

TODO: CRUD stuff

# Putting It All Together: The Pieces Of A Web Address

`http://en.wikipedia.org/wiki/YWCA`

* `http://` is the __protocol__. As mentioned earlier, it is _how_ you are interacting with the server.
* `en.wikipedia.org` is the __server name__. It is _where_ you are requesting from.
* `/wiki/YWCA` is the __resource name__. It is _what_ you are requesting.
