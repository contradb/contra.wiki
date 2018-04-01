# Figure Terminology

I can't believe how specific ContraDB had to get in it's breakdown of Contra terminology. This is a guide for ContrDB developers to make sense of it all.

**TLDR:** A dance has many figures. The data each figure stores is different, like for an allemande you've gotta know who is allemanding, but for long lines, it's obviously everybody and we don't bother to store that. What to store for each figure is determined by a figure definition in the JavaScript file `figures.es6`.

## Move

A move is encoded as a string. It can contain at a minimum letters, spaces, single quotes (e.g. `"Rory O'Moore"`) and ampersands (e.g. `"Arch & Dive"`).

## Alias

An alias is a type of move, that prints with a different move string and is a popular shorthand for a move meeting certain conditions. 
* `'see saw'` is an alias for the move `'do si do'` with the parameter set to left shoulder. 
* `'swat the flea'` is an alias for the move `'box the gnat'` with the parameter set to the left hand.
* `'meltdown swing'` will soon (4-2018) be an alias for `'swing'`, with the prefix parameter set to something like `'meltdown'`.
* Most moves are aliased to themselves, for example `alias('allemande')` → `'allemande'`

You can see a list of all the aliases by visiting http://contradb.com/figures. 

Because aliases are kind of a late feature addition, and because aliases are technically moves, many functions that claim to operate on moves may actually operate on aliases just fine. The terminology distinction is mainly significant in code that cares (e.g. search and figure editor). 

## Figure Definition

In the file `figures.es6` there exist specifications of all the figures, alphabetized by move name. Here's an example:

```
defineFigure("do si do",
             [param_subject_pairz, param_right_shoulder_spin, param_once_around, param_beats_8],
             {stringify: doSiDoStringify, alias: doSiDoAlias});

```

### Formal Parameters

Each figure takes zero or more _params_, of various types. Each type is presented to the user by a specialized UI element called a _chooser_. For example, one chooser type is `chooser_revolutions`, used in circle and allemande.

#### params 

Params set defaults. Examples:

* the default subject of the move swing is `'partners'`.
* the default shoulder of the move do si do is `true` (meaning right shoulder).
* the default shoulder of the alias see saw is `false` (meaning left shoulder), overriding do si do's weaker default. 

#### choosers

choosers are tied to specific UI widgets for presentation. The boolean chooser is a check box, the revolutions chooser is a select box for an angle. 

If you're wondering why we need both choosers and booleans, consider the case of the allemande orbit figure, which typically has the center couple rotate once and a half, and the outer couple rotate a half. The figure for allemande orbit has two params for revolutions, and each uses the same chooser_revolutions. 

## Figure

Figures in dances pair a move with some actual parameters. If you look at the json, it is literally 

```
{move:"do si do", parameter_values:["ladles",false,360,8]}
```
[Editors note: at time of writing, the data format is changing a bit. In older versions of contradb this move would actually be "see saw". Assuming things merge, this doc will be correct by the time you read this 3-31-2018]

### Actual Parameters

These have types defined above in the figure definition. Also, generically, all actual parameters can accept `nil`. In they can also accept the string `'*'` in searches, which has the intuitive wildcard meaning. 

## Dancers

We use a lot of select boxes for choosing sets of dancers, so there is a large taxonomy of ways to specify dancers. The highlights are:

* `pair`: one pair of dancers, e.g. `"gentlespoons"`.
* `pairs`: two pairs of dancers, paired off, e.g. `"neighbors"`. 
* `pairz`: one or two pairs of dancers, e.g. allemande is sometimes neighbors and sometimes gentlespoons. 

# Dialects

## Idiom

### Term

### Substitution


# Dance

# Choreographer

# Program
## Activity