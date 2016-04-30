[Home](Home) > Installation

For installation instructions regarding specific languages, check out the
following:

- [CoffeeScript / JavaScript](installation.coffeescript)
- [Java](https://github.com/universal-automata/liblevenshtein-java/blob/gh-pages/docs/wiki/latest/installation.md)

Below, you will find instructions for how to clone the base, `liblevenshtein`
repository and checkout its submodules (which include the source code for all
supported languages):

```
% git clone https://github.com/dylon/liblevenshtein.git
Cloning into 'liblevenshtein'...
remote: Counting objects: 787, done.
remote: Compressing objects: 100% (431/431), done.
remote: Total 787 (delta 387), reused 693 (delta 330)
Receiving objects: 100% (787/787), 737.31 KiB | 1.14 MiB/s, done.
Resolving deltas: 100% (387/387), done.
Checking connectivity... done.

% cd liblevenshtein

% git submodule init
Submodule 'coffeescript' (git@github.com:dylon/liblevenshtein-coffeescript.git) registered for path 'coffeescript'
Submodule 'java' (git@github.com:dylon/liblevenshtein-java.git) registered for path 'java'
Submodule 'shared' (git@github.com:dylon/liblevenshtein-shared.git) registered for path 'shared'

% git submodule update
Cloning into 'coffeescript'...
remote: Counting objects: 73, done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 73 (delta 20), reused 63 (delta 10)
Receiving objects: 100% (73/73), 26.80 KiB | 0 bytes/s, done.
Resolving deltas: 100% (20/20), done.
Checking connectivity... done.
Submodule path 'coffeescript': checked out 'dbe5a0197e09390e0a85bb48d43da6d9f4fe69d8'
Cloning into 'java'...
remote: Counting objects: 446, done.
remote: Compressing objects: 100% (246/246), done.
remote: Total 446 (delta 122), reused 360 (delta 36)
Receiving objects: 100% (446/446), 52.65 KiB | 0 bytes/s, done.
Resolving deltas: 100% (122/122), done.
Checking connectivity... done.
Submodule path 'java': checked out '39e3b90e1adca41747025c7137cfc9c1448cf165'
Cloning into 'shared'...
remote: Counting objects: 21, done.
remote: Compressing objects: 100% (16/16), done.
remote: Total 21 (delta 6), reused 19 (delta 4)
Receiving objects: 100% (21/21), 7.29 KiB | 0 bytes/s, done.
Resolving deltas: 100% (6/6), done.
Checking connectivity... done.
Submodule path 'shared': checked out '8c1ccd5d7cb537e82c87380b7b21f0f922a1484b'
```

[liblevenshtein](https://github.com/universal-automata/liblevenshtein) is maintained by [@dylon](https://github.com/dylon)
