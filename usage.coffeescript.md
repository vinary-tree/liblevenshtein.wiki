[Home](Home) > [Usage](usage) > CoffeeScript / JavaScript

### File Structure and Organization

The compiled library consists of three files:

1. [`levenshtein-transducer.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.0/levenshtein-transducer.js) ([`levenshtein-transducer.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.0/levenshtein-transducer.min.js))
  - Consists of the Levenshtein transducer and its direct dependencies.
2. [`levenshtein-distance.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.0/levenshtein-distance.js) ([`levenshtein-distance.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.0/levenshtein-distance.min.js))
  - Consists of the memoized, Levenshtein distance functions.
3. [`liblevenshtein.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.0/liblevenshtein.js) ([`liblevenshtein.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.0/liblevenshtein.min.js))
  - Consists of every file in the library.

The file you are most likely interested in is `levenshtein-transducer.js`, which
is the main subject of this document.

Of course, you may use the CoffeeScript files.  Here is a brief overview of the
structure of the source code:

- `collection/` - Data structures used by the transducer
  - [`dawg.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/dawg.html) - Directed Acyclic Word Graph (i.e. MA-FSA, or Minimal Acyclic, Finite-State Automaton)
  - [`max-heap.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/max-heap.html) - Max heap, used as a priority queue.
- `levenshtein/` - Files specifically relating to Levenshtein distance
  - [`builder.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/builder.html) - Constructs Levenshtein transducers.
  - [`distance.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/distance.html) - Memoized functions for finding Levenshtein distance in the supported algorithms
  - [`transducer.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/transducer.html) - Driver for the Levenshtein transducer
- `util/` - Utility functions, used during testing.
  - [`mutate.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/mutate.html) - Randomly-mutates a term
  - [`operations.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/operations.html) - Set of elementary operations that can be performed on a term
  - [`permutations.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/permutations.html) - Generates all permutations of a list of elements
  - [`truth-table.coffee`](http://dylon.github.io/liblevenshtein/coffeescript/docs/truth-table.html) - Generates a truth table, which is used when selecting combinations of parameters.

Each file composes its own module within the `levenshtein` namespace.

### Usage

#### levenshtein-transducer.js

To use the library on your website, reference the desired file from the
`<head/>` of your document, like so:

```html
<!DOCTYPE html>
<html>
  <head>
    <!-- stuff ... -->
    <script type="text/javascript"
      src="http://dylon.github.com/liblevenshtein/javascripts/2.0.0/levenshtein-transducer.min.js">
    </script>
    <!-- more stuff ... -->
  </head>
  <body>
    <!-- yet another fancy document ... -->
  </body>
</html>
```

libLevenshtein is maintained by @dylon
