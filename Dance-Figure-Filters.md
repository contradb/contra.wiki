# Advanced Search on ContraDB
## Introduction
You can search dances for patterns of figures. [This video](https://www.youtube.com/watch?v=pAEUoKCn63o) walks you through it. 

## Filter Operator Reference

### figure
The dance matches if and only if (iff) there is a figure somewhere in the dance.
### formation
The dance matches iff it's formation matches.
### and
Matches iff all the subexpressions match the dance.
### or
Matches iff any of the subexpressions match the dance.
### no
Matches iff the subexpression does not match the dance. 
### then
Like `and`, but the subexpressions have to match in the order they
appear in the dance. For example, You can use this to check for dances
with a roll away immediately followed by a swing, whereas with `and`
you could only check to see if the dance had both a roll away and a
swing.
Note: this search wraps around the end of the dance, so `allemande
then allemande` will match a dance where the first and last figures
are allemandes. 
`then` gets more interesting when it's subexpressions are more than
simple figures - e.g. `anything but` and `only`, but for that we need
a more complicated understanding of queries.

## Queries Actually Match Specific Figures

Up until now, it's been possible to think of each query matching or
not matching on a dance as a whole. But in order to do more complicated
queries, we'll need to think of a query matching or not matching on each
figure, and also on the dance as a whole. 
If a query doesn't match a dance, then none of it's figures match.  A
query can match a dance, and match zero or more figures - we'll see an
example of a dance matching with zero figures with `and`, below.
### or
Figures match if any subexpression matches that figure. The dance
matches if any subexpression matches.
### and
The dance matches if all the subexpressions match the
dance. Individual figures match if they match in all
subexpressions. So it's common to have a matching dance that has zero
matching subexpressions. E.g. `chain and hey` will match lots of
dances, but since no single figure is both a chain and a hey, no
figures will ever match.
### and-figurewise
[proposed 8-2018]
The dance matches if all the subexpressions overlap at least one figure. If the subexpressions match, but can't find a common figure, then and-figurewise will not match the dance. Otherwise, the common figures are the result of the match.
### no
The dance matches iff the subexpression doesn't match. 
If the dance matches, then all figures match.
This is important if you're using `then`: `swing then no hey`
will match the same dances as `swing and no hey`.
### anything but
What we were maybe trying to get in the previous example was a search
for dances that had a swing followed by any move besides a hey, but that
were still allowed to have heys elsewhere in the dance. Enter
`anything but`. `anything but` matches only figures that are not
matched by their subexpression. `swing then anything but hey` - 
will match dances with a swing followed by any figure not a hey.
[8-2018 propose to rename `anything-but` to `not-figurewise` in the spirit of `and-figurewise`]
### all
The dance matches only if every figure matches - this isn't too
practical, and anyway `all x` is equivalent to `anything but no x`,
but it seems somehow to complete the set. Here's one possible
application: imagine teaching contra to a preschool, and you want to
find only dances with certain figures. You could use: `all (swing or
allemande or circle or do si do or progress or ...)` to search for dances 
that use only simple moves.
