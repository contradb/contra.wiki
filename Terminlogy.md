# Figure Terminology

I can't believe how specific ContraDB had to get in it's breakdown of Contra terminology. This is a guide for ContrDB developers to make sense of it all.

**TLDR:** A dance has many figures. The data each figure stores is different, like for an allemande you've gotta know who is allemanding, but for long lines, it's obviously everybody and we don't bother to store that. What to store for each figure is determined by a figure definition in the JavaScript file `figures.es6`.

## Move

A move is encoded as a string. It can contain at a minimum letters, spaces, single quotes (e.g. `"Rory O'Moore"`) and ampersands (e.g. `"Arch & Dive"`).

## Alias

An alias is popular shorthand for a move meeting certain conditions. 
* `'see saw'` is an alias for the move `'do si do'` with the parameter set to left shoulder. 
* `'swat the flea'` is an alias for the move `'box the gnat'` with the parameter set to the left hand.
* `'meltdown swing'` will soon (4-2018) be an alias for `'swing'`, with the prefix parameter set to something like `'meltdown'`.
* Most moves are aliased to themselves, for example `alias('allemande')` → `'allemande'`

You can see a list of all the aliases by visiting http://contradb.com/figures

## Figure Definition

In the file `figures.es6` there exist specifications of all the figures.

### Formal Parameters

Each figure takes zero or more _params_, of various types. Each type is presented to the user by a specialized UI element called a _chooser_. For example, one chooser type is `chooser_revolutions`, used in circle, and allemande (and used twice in allemande orbit - once for the inner couple, and once for the outer couple). 

Params set defaults. Examples:

* the default subject of the move swing is `'partners'`.
* the default shoulder of the move do si do is `true` (meaning right shoulder).
* the default shoulder of the alias see saw is `false` (meaning left shoulder), overriding do si do's weaker default. 


# WIP HERE

## Figure

### Actual Parameters

## Dancers


# Dialects

## Idiom

### Term

### Substitution


# Dance

# Choreographer

# Program
## Activity