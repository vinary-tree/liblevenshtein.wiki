[Home](Home) > [Building](building) > CoffeeScript / JavaScript

After [installing the dependencies](installation.coffeescript), simply run
`cake build` and/or `cake minify` (if you want the minified, JavaScript
libraries).

```
% cake build

% cake minify
:compileJava UP-TO-DATE
:processResources UP-TO-DATE
:classes UP-TO-DATE
:minify_levenshtein_distance
:minify_levenshtein_transducer
:minify_liblevenshtein
:minify

BUILD SUCCESSFUL

Total time: 8.392 secs
```

You should then find these JavaScript files under `lib/`:

```
% tree lib/
lib/
└── liblevenshtein
    ├── collection
    │   ├── dawg.js
    │   └── max-heap.js
    ├── index.js
    ├── levenshtein
    │   ├── builder.js
    │   ├── distance.js
    │   └── transducer.js
    ├── levenshtein-distance.js
    ├── levenshtein-distance.min.js
    ├── levenshtein-transducer.js
    ├── levenshtein-transducer.min.js
    ├── liblevenshtein.js
    ├── liblevenshtein.min.js
    └── util
        ├── mutate.js
        ├── operations.js
        ├── permutations.js
        └── truth-table.js

4 directories, 16 files
```

An explanation of the major files follows (the others are intermediate in their
construction):

1. [`levenshtein-transducer.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-transducer.js) ([`levenshtein-transducer.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-transducer.min.js))
  - Consists of the Levenshtein transducer and its direct dependencies.
2. [`levenshtein-distance.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-distance.js) ([`levenshtein-distance.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/levenshtein-distance.min.js))
  - Consists of the memoized, Levenshtein distance functions.
3. [`liblevenshtein.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/liblevenshtein.js) ([`liblevenshtein.min.js`](http://dylon.github.io/liblevenshtein/javascripts/2.0.1/liblevenshtein.min.js))
  - Consists of every file in the library.

Once you've built the library, you may wish to [use the
library](usage.coffeescript) or [run its tests](testing.coffeescript).

[liblevenshtein](https://github.com/universal-automata/liblevenshtein) is maintained by [@dylon](https://github.com/dylon)
