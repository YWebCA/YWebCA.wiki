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

Imagine the following:

	$ cp -r sourceFolder destinationFolder

What happens when I type `sourceFolder/` (*with* the terminating slash)?

What happens when I type `destinationFolder/` (*with* the terminating slash)?
