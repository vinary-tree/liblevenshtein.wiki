[Home](Home) > [Installation](installation) > CoffeeScript / JavaScript

Either clone the `liblevenshtein`, parent repository ([described
here](installation)) and `cd` into the `coffeescript/` subdirectory, or clone
the `liblevenshtein-coffeescript`, child repository, directly as follows:

```
% git clone https://github.com/dylon/liblevenshtein-coffeescript.git
Cloning into 'liblevenshtein-coffeescript'...
remote: Counting objects: 73, done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 73 (delta 20), reused 63 (delta 10)
Unpacking objects: 100% (73/73), done.
Checking connectivity... done.

% cd liblevenshtein-coffeescript

% git submodule init
Submodule 'shared' (https://github.com/dylon/liblevenshtein-shared.git) registered for path 'shared'

% git submodule update
Cloning into 'shared'...
remote: Counting objects: 21, done.
remote: Compressing objects: 100% (16/16), done.
remote: Total 21 (delta 6), reused 19 (delta 4)
Unpacking objects: 100% (21/21), done.
Checking connectivity... done.
Submodule path 'shared': checked out 'c6fa273fdae4f7bba2224e1673fb836810b1b145'
```

Ensure you have `npm` ([Node.js](http://nodejs.org/)) and `gradle` installed.
Then, execute `npm install`:

```
% npm install
npm http GET https://registry.npmjs.org/nodeunit
npm http GET https://registry.npmjs.org/wrench
npm http GET https://registry.npmjs.org/docco
npm http GET https://registry.npmjs.org/seed-random
npm http GET https://registry.npmjs.org/coffee-script
npm http 200 https://registry.npmjs.org/docco
npm http 200 https://registry.npmjs.org/coffee-script
npm http 200 https://registry.npmjs.org/seed-random
npm http 200 https://registry.npmjs.org/nodeunit
npm http 200 https://registry.npmjs.org/wrench
npm http GET https://registry.npmjs.org/mkdirp
npm http GET https://registry.npmjs.org/tap
npm http GET https://registry.npmjs.org/commander
npm http GET https://registry.npmjs.org/marked
npm http GET https://registry.npmjs.org/fs-extra
npm http GET https://registry.npmjs.org/underscore
npm http GET https://registry.npmjs.org/highlight.js
npm http 200 https://registry.npmjs.org/mkdirp
npm http 200 https://registry.npmjs.org/marked
npm http 200 https://registry.npmjs.org/tap
npm http 200 https://registry.npmjs.org/commander
npm http GET https://registry.npmjs.org/nopt
npm http GET https://registry.npmjs.org/slide
npm http GET https://registry.npmjs.org/runforcover
npm http GET https://registry.npmjs.org/difflet
npm http GET https://registry.npmjs.org/deep-equal
npm http GET https://registry.npmjs.org/buffer-equal
npm http GET https://registry.npmjs.org/glob
npm http 200 https://registry.npmjs.org/underscore
npm http 200 https://registry.npmjs.org/highlight.js
npm http 200 https://registry.npmjs.org/fs-extra
npm http 200 https://registry.npmjs.org/runforcover
npm http GET https://registry.npmjs.org/ncp
npm http GET https://registry.npmjs.org/jsonfile
npm http GET https://registry.npmjs.org/rimraf
npm http 200 https://registry.npmjs.org/deep-equal
npm http 200 https://registry.npmjs.org/difflet
npm http 200 https://registry.npmjs.org/nopt
npm http 200 https://registry.npmjs.org/slide
npm http 200 https://registry.npmjs.org/buffer-equal
npm http 200 https://registry.npmjs.org/glob
npm http 200 https://registry.npmjs.org/ncp
npm http GET https://registry.npmjs.org/bunker
npm http GET https://registry.npmjs.org/abbrev
npm http GET https://registry.npmjs.org/charm
npm http GET https://registry.npmjs.org/traverse
npm http GET https://registry.npmjs.org/deep-is
npm http 200 https://registry.npmjs.org/jsonfile
npm http GET https://registry.npmjs.org/inherits
npm http GET https://registry.npmjs.org/minimatch
npm http 200 https://registry.npmjs.org/rimraf
npm http 200 https://registry.npmjs.org/traverse
npm http 200 https://registry.npmjs.org/inherits
npm http 200 https://registry.npmjs.org/bunker
npm http 200 https://registry.npmjs.org/abbrev
npm http 200 https://registry.npmjs.org/deep-is
npm http GET https://registry.npmjs.org/burrito
npm http 200 https://registry.npmjs.org/charm
npm http 200 https://registry.npmjs.org/minimatch
npm http GET https://registry.npmjs.org/lru-cache
npm http GET https://registry.npmjs.org/sigmund
npm http 200 https://registry.npmjs.org/burrito
npm http GET https://registry.npmjs.org/uglify-js
npm http 200 https://registry.npmjs.org/sigmund
npm http 200 https://registry.npmjs.org/lru-cache
npm http 200 https://registry.npmjs.org/uglify-js
seed-random@2.2.0 node_modules/seed-random

wrench@1.5.8 node_modules/wrench

coffee-script@1.7.1 node_modules/coffee-script
└── mkdirp@0.3.5

docco@0.6.3 node_modules/docco
├── commander@2.2.0
├── underscore@1.6.0
├── marked@0.3.2
├── highlight.js@8.0.0
└── fs-extra@0.8.1 (jsonfile@1.1.1, rimraf@2.2.6, ncp@0.4.2, mkdirp@0.3.5)

nodeunit@0.8.6 node_modules/nodeunit
└── tap@0.4.8 (deep-equal@0.0.0, buffer-equal@0.0.0, slide@1.1.5, mkdirp@0.3.5, nopt@2.2.0, difflet@0.2.6, glob@3.2.9, runforcover@0.0.2)
```

Afterwards, you may wish to [build the library](building.coffeescript).

[liblevenshtein](https://github.com/universal-automata/liblevenshtein) is maintained by [@dylon](https://github.com/dylon)
