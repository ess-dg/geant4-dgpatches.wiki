The geant4-dgpatches repo is a fork of the official Geant4 github repo at https://github.com/Geant4/geant4 .

We use it to create customised versions of Geant4 releases, if needed. Obviously this is something we in general strive to avoid, but occasionally it can be that the situation warrents it. For instance, in Sep 2019 we want to compile everything with C++17, including externals like Geant4. However, the version of Geant4 currently used by us (10.4.3) did not compile with C++17. Thus, we created a branch of the 10.4.3 release and used it to backport the fixes from 10.5.0 which were needed for C++17 compilation (taking care to keep the fixes minimal and technical in nature).

For reference, a tar-ball with the patched Geant4 code can be created from our repo like this:
```
git archive --prefix=geant4.10.04.p03/ -o geant4.10.04.p03_dgpatch1.tar.gz essdg_10.04.p03_dgpatch1
```
