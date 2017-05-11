# Setup issues and compilation issues

1. When I source the `demo-setup` script, I get an error like:
```
ERROR: Version conflict -- dependency tree requires versions conflicting with current setup of product dunetpc: version v06_34_00 vs v06_33_00_01
```
This is the UPS `setup` command detecting that you already have a version of the named product (in the example, `dunetpc`) active. The second version number (here, `v06_33_00_01`) is the currently-active version. The first version number is the version you have tried to `setup`, and for which the `setup` failed.

Note that the reported conflict might be for a package deep in the chain of product dependencies. The UPS `setup` command, as used for `gallery` and related products, is being used to help prevent incompatiblities that can lead to very-difficult-to-diagnose errors at compile-, link-, or run-time, so the checking is done for all products being used.

A possible solution to this problem is to use `unsetup_all` to de-activate all the UPS products you have currently active, followed by the `source demo-setup` to set up the environment used in the demo.

2. When I try to compile, I get an error about a missing `"#include "canvas/Utilities/InputTag.h"`.
 
The problem is likely to be that the required environment variables are not set.
 
To fix this, first make sure you have the `ups` system available (probably by setting up your experiment software). Then source the `demo-setup` script.
 
If you encounter errors because of incompatible UPS products already being set up, try using `unsetup_all`, and the source the `demo-setup` script again.

# Understanding your data file

1. How can I get a listing of the branches in an _art_/ROOT data file?

The following command will print (to standard output) the name of the branches carrying event data products in the file `filename`.

``` bash
root -b -l -q filename  dump_branches.C | cut -f 3 | cut -d' ' -f 1
```
