# Worksheet: `cp`

[Right-click and "Save link as..." to download this worksheet.](https://github.com/adorableio/YWebCA/wiki/worksheets/cp.md)

Let's nuke `~/temp` again. Then open Bash, go home, and...

	$ mkdir -p temp/mangoes
	$ cd temp/mangoes
	$ touch one.txt

## Let's learn `cp`

	$ cp one.txt two.txt

What happened?

Open `two.txt` in Sublime, type some stuff, save it, and close it. Now, in Bash...

	$ cp two.txt three.txt

Open `three.txt` in Sublime. What's going on? Type some more stuff, save, and close it. Now open `two.txt` in Sublime. What do you see? What's in `one.txt`?

*Additional notes:*  

### Be careful...

Try this...

	$ cp three.txt one.txt

What happened?

*Additional notes:*  

-----

## The `-r` switch

Make at least two directories. Put two directories in each of those. Now create some empty files in each of the "leaf" directories.

This is what I have (but you can do whatever you like):

	katamari:temp LipGlossary$ ls -R
	fruit	veg

	./fruit:
	kiwis	mangoes

	./fruit/kiwis:
	brown.txt	green.txt

	./fruit/mangoes:
	ripe.txt	young.txt

	./veg:
	carrots	peppers

	./veg/carrots:
	orange.txt	purple.txt

	./veg/peppers:
	bell.txt	red.txt

Try moving around and using `cp -r` on different things, files *and* directories. It takes two arguments, a *source* and a *destination*.

Describe what the `-r` switch does:

-----

So if our syntax is the following...

	$ cp -r source destination

What if...

1. `source` is a file and
	1. `destination` is a file?
	2. `destination` is a directory?
2. `source` is a directory and
	1. `destination` is a file?
	2. `destination` is a directory?

How does using a terminating slash (i.e. `source/` or `destination/`) with directories help or hurt you with these situations?

-----

### The big takeaway:

**If** you do

	$ cp -r source/ destination

**and**

1. `source` exists and is a directory
2. `destination` exists and is a directory

**then** the *contents* of `source` are *added* into `destination`. Essentially the folders are *merged* into the destination.
