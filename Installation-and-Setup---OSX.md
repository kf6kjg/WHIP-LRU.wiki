# Prerequisites

I simply installed Visual Studio for MacOS, opened the project, and compiled.

# Installation
Either compile from sources or get a precompiled ZIP from releases.

Once you have the compiled source, symlink or copy the `lmdb.dylib` file from the `packages/LightningDB.*/runtimes/osx/native/` folder to the folder containing all the WHIP-LRU executables:

    $ ln -s packages/LightningDB.*/runtimes/osx/native/lmdb.dylib bin/liblmdb.dylib

or

    $ cp packages/LightningDB.*/runtimes/osx/native/lmdb.dylib bin/liblmdb.dylib

Pros and cons of each route? Symlink takes up little to no extra space. The copy will work with sandboxed applications such as the Flatpak edition of Monodevelop whereas the softlink will not.  Yes you could hardlink too.

# Setup
TBD