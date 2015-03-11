# Logic Puzzles

## Cut the Cake

![A rectangular sheet cake](https://github.com/ywebca/YWebCA/wiki/images/rectangle-cake.jpg)

Given a rectangular sheet cake of arbitrary size and dimension, and given that a rectangular piece has been removed from the cake (the piece is of an arbitrary size, position, and dimension), how can you cut the cake into two equal parts with one straight-line cut of a knife?

Try to find solutions of three different kinds: a geometric solution, a lateral-thinking solution, and a "brute force" solution. Can you think of more solutions?

<br />

## Un-Loop the Loop

![Loop Challenge](https://github.com/ywebca/YWebCA/wiki/images/loop-challenge.jpg)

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

You find yourself lost deep in a magical forest.  After many hopeless twists and turns you come upon a small clearing in which stand two identical statues and a bubbling fountain. Each towering sentinel of worn and moss-covered limestone depicts a faceless person, richly garbed, armored, and armed with a decorated polearm. Upon closer inspection, the fountain has two identical spouts and the rim bears the inscription:

<i>DRINK THEE FROM ONE FONT TO GAIN THE EYES OF THE WAYFARER<br />
DRINK THEE FROM ONE FONT TO FERRY THYSELF TO THY DEATH</i>

As you contemplate the scene, a bright-eyed raven alights on a nearby branch and cocks its head at you.

"These two statues can also speak, you know," says the raven. "The benefit is that they remember which spout of the fountain won't kill you, while I do not."

You approach the sentinels to begin your inquiry but the raven gives a warning squwak.

"Not so fast! You only get one question for the pair, and they will both answer you, but only as 'Yes,' or, 'No.'" The raven then gives a sort of croaking chuckle. "But the *real* problem is this: One is a knight, who speaks only the truth. The other is a knave, who speaks only lies."

"How is this a problem?" you ask the silly raven.

"Well, think on it." The raven cackles again. "If you ask the knight if he tells the truth, he will surely say, 'Yes.' But won't the knave say the same?"

And with that, the raven flies away.

How can you find your way out of the forest?

<br />

## Theoretical Hardware

### Exclusive Or

When we think of the `OR` operator, represented by `||`, we are speaking of an "inclusive-or." This is the truth table for inclusive-or (remember that `0` is the same as `false` and `1` is the same as `true`):

| A | B | A OR B |
|:-:|:-:|:------:|
| 0 | 0 | 0      |
| 0 | 1 | 1      |
| 1 | 0 | 1      |
| 1 | 1 | 1      |

"Exclusive-or" is an operation with the following truth table:

| A | B | A XOR B |
|:-:|:-:|:-------:|
| 0 | 0 | 0       |
| 0 | 1 | 1       |
| 1 | 0 | 1       |
| 1 | 1 | 0       |

Construct an expression with basic logical operators (`&&`, `||`, and `!`) and the inputs `A` and `B` that is equivalent to `A XOR B`.

<br />

### Introduction to Logic Gates

Go to [Logicly](http://logic.ly/demo/) and build your solution to the previous puzzle as a logic circuit. Remember, you can only use AND, OR, and NOT gates.

![Exclusive Or template](https://github.com/ywebca/YWebCA/wiki/images/xor.png)

<br />

### Integrated Circuits

An integrated circuit is an abstraction that helps us build more complicated components. For example, if we want to use our exclusive-or operation as a piece of a bigger puzzle, we can abstract it into an integrated circuit:

![XOR integration](https://github.com/ywebca/YWebCA/wiki/images/integrated-1.jpg)

![XOR integration](https://github.com/ywebca/YWebCA/wiki/images/integrated-2.jpg)

![XOR integration](https://github.com/ywebca/YWebCA/wiki/images/integrated-3.jpg)

Actually, there already is an XOR gate. It looks like this:

![XOR gate](https://github.com/ywebca/YWebCA/wiki/images/integrated-4.jpg)

Test your exclusive-or circuit against an XOR gate in Logicly. Do they do the same thing? (Because they should!)

![Comparison test](https://github.com/ywebca/YWebCA/wiki/images/integrated-5.png)

<br />

### 1-Bit Adder

Did you know that doing long-hand addition in binary is exactly the same as doing long-hand addition in decimal? Observe:

	   0 0 1 0 0 1 1 0          3 8
	 + 1 0 0 1 0 1 0 0      + 1 4 8
	-------------------    ---------
	   1 0 1 1 1 0 1 0        1 8 6

In both cases when an addition overflows the place being added, we "carry the one" to the next place. In the decimal addition 8 + 8 is 16, so we put down the 6 and carry the 1 to get 1 + 3 + 4 in the tens place. In the binary addition 1 + 1 is 10 (binary for 2), so we put down the 0 and carry the 1 to get 1 + 0 + 0 in the eights place.

Thus, a truth table for adding two bits together is

| A | B | A + B | Carry |
|:-:|:-:|:-----:|:-----:|
| 0 | 0 | 0     | 0     |
| 0 | 1 | 1     | 0     |
| 1 | 0 | 1     | 0     |
| 1 | 1 | 0     | 1     |

Notice that the `A + B` column is the same as `A XOR B`.

Design a logic circuit (in Logicly, if you like) that takes two inputs, `A` and `B`, and has two outputs, `A + B` and a carry bit. You may use XOR gates in your solution.

<br />

### Playing with Truth Tables

Fill out the following truth table:

| A | B | C | A XOR B<br/>(D) | D XOR C | A AND B<br/>(E) | D AND C<br/>(F) | E OR F |
|:-:|:-:|:-:|:---------------:|:-------:|:---------------:|:---------------:|:------:|
| 0 | 0 | 0 |                 |         |                 |                 |        |
| 0 | 1 | 0 |                 |         |                 |                 |        |
| 1 | 0 | 0 |                 |         |                 |                 |        |
| 1 | 1 | 0 |                 |         |                 |                 |        |
| 0 | 0 | 1 |                 |         |                 |                 |        |
| 0 | 1 | 1 |                 |         |                 |                 |        |
| 1 | 0 | 1 |                 |         |                 |                 |        |
| 1 | 1 | 1 |                 |         |                 |                 |        |

<br />

### 1-Bit Full Adder

Use the truth tables from the previous puzzle to design a 1-bit adder that *accepts* a carry bit as an input. Here's the desired result:

| A | B | Carry In | A + B + C | Carry Out |
|:-:|:-:|:--------:|:---------:|:---------:|
| 0 | 0 | 0        | 0         | 0         |
| 0 | 1 | 0        | 1         | 0         |
| 1 | 0 | 0        | 1         | 0         |
| 1 | 1 | 0        | 0         | 1         |
| 0 | 0 | 1        | 1         | 0         |
| 0 | 1 | 1        | 0         | 1         |
| 1 | 0 | 1        | 0         | 1         |
| 1 | 1 | 1        | 1         | 1         |

<br />

### 2-Bit Full Adder

Connect two of your 1-bit adders to create a 2-bit adder.
