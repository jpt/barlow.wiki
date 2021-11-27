As of 4/24/2019, Barlow has a number of improvements that I have not yet commit.

I believe the right way to go about merging these changes into Barlow is via two separate milestones: 1.5 and 2.0

# Barlow 1.5 

The following work is complete but needs to be merged in:

- New, more legible numerals
- ~New spacing (iKern)~ (completed and merged in 1.422 07/02/19)
- Better Spanish legibility (partial - 1.422 07/02/19 -- /questiondown and /exclamdown are in, new tilde is not)
- ~Better Norwegian legibility~ (completed and merged in 1.422 07/02/19)
- Improved Windows support (partial - 1.422 07/02/19 -- still some issues, see #54)
- ~Generally improved metadata/mastering~ (merged in 1.422 07/02/19)

In progress:

- Improved contrast (horizontals are a few units thinner at black)
- Improved italic angle (from 7° to 9° -- may break SemiCondensed, though)
- Minor glyph improvements to many others
- Bitcoin glyph
- Improved diacritic legibility

Then there are changes that I have made that are _major gylph changes_, and will need some kind of consensus:

- "a," "s," "g," "S," "o" "O", "D," "G," "C," "Q," "E," "F," "M"


Before 1.5 can be truly complete, I need to address these issues:

- Improve italics (some kinks)
- Improve SemiCondensed (current working file with all improvements has kinks and other interpolation oddities)
- Improve variable font

I want to finish 1.5 by EOY 2019, hopefully sooner.

# Barlow 2.0

For 2.0, I would like to add a new Extended width, which I have already completed, but requires more QA. 

In addition:

- Add Semi Extended width 
- Add real italics (could come in 1.5)
- Add Cyrillic support (2.5? I really want this)


