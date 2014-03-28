[Home](Home) > [Building](building) > CoffeeScript / JavaScript

Afterward [installing the dependencies](installation.coffeescript), simply run
`cake build` or `cake minify` (if you want the minified, JavaScript library as
well).  You should then find these JavaScript files under `build/`:

1. [`levenshtein-transducer.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-transducer.js) ([`levenshtein-transducer.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-transducer.min.js))
  - Consists of the Levenshtein transducer and its direct dependencies.
2. [`levenshtein-distance.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-distance.js) ([`levenshtein-distance.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-distance.min.js))
  - Consists of the memoized, Levenshtein distance functions.
3. [`liblevenshtein.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/liblevenshtein.js) ([`liblevenshtein.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/liblevenshtein.min.js))
  - Consists of every file in the library.

libLevenshtein is maintained by @dylon
