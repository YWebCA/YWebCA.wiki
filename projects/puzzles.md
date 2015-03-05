# Logic Puzzles

## Cut the Cake

![A rectangular sheet cake](https://github.com/adorableio/YWebCA/wiki/images/rectangle-cake.jpg)

Given a rectangular sheet cake of arbitrary size and dimension, and given that a rectangular piece has been removed from the cake (the piece is of an arbitrary size, position, and dimension), how can you cut the cake into two equal parts with one straight-line cut of a knife?

Try to find solutions of three different kinds: a geometric solution, a lateral-thinking solution, and a "brute force" solution. Can you think of more solutions?

<br />

## Un-Loop the Loop

![Loop Challenge](https://github.com/adorableio/YWebCA/wiki/images/loop-challenge.jpg)

Open [JSFiddle.net]. In the JavaScript file box, start with the following snippet:

	var count  = 0;
	var output = '';

		// create a loop here

	console.log( output );

Your task is to write a loop that generates the following console output:

	0, 1, 2, 3, 4, 5, 6

Each digit should be separated by a comma and a space. There should be no characters following the `6`.

<br />

## The Knight and the Knave

You find yourself lost deep in a magical forest.  After many hopeless twists and turns you come upon a small clearing in which stand two identical statues and a buubbling fountain. Each towering sentinel of worn and moss-covered limestone depicts a faceless person, richly garbed, armored, and armed with a decorated polearm. Upon closer inspection, the fountain has two identical spouts and the rim bears the inscription:

<i>DRINK THEE FROM ONE FONT TO GAIN THE EYES OF THE WAYFARER, DRINK THEE FROM ONE FONT TO FERRY THYSELF TO THY DEATH</i>

As you contemplate the scene, a bright-eyed raven alights on a nearby branch and cocks its head at you.

"These two statues can also speak, you know," says the raven. "The benefit is that they remember which side of the fountain won't kill you, while I do not. You can ask the pair a *single* question&mdash;you only get one&mdash;and they will both answer you, 'Yes,' or, 'No.'""

You approach the sentinels to begin your inquiry but the raven gives a warning squwak.

"Not so fast!" The raven then gives a sort of croaking chuckle. "The *real* problem is this: One is a knight, who speaks only the truth. The other is a knave, who speaks only lies."

"How is this a problem?" you ask the silly raven.

"Well, think on it." The raven chuckles again. "If you ask the knight if he tells the truth, he will surely say, 'Yes.' But won't the knave say the same?"

And with that, the raven flies away.

How can you find your way out of the forest?

<br />

## Exclusive Or

When we think of the `OR` operator, represented by `||`, we are speaking of an "inclusive-or." This is the truth table for inclusive-or:

| A     | B     | A OR B |
|:-----:|:-----:|:------:|
| true  | true  | true   |
| true  | false | true   |
| false | true  | true   |
| false | false | false  |

"Exclusive-or" is an operation with the following truth table:

| A     | B     | A XOR B |
|:-----:|:-----:|:-------:|
| true  | true  | false   |
| true  | false | true    |
| false | true  | true    |
| false | false | false   |

Construct an expression with basic logical operators (`&&`, `||`, and `!`) and the inputs `A` and `B` that is equivalent to `A XOR B`.
