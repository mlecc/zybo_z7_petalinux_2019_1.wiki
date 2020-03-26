

Petalinux creates a template of a module for you automatically, as well as all auxiliary files necessary to build the module and include it in the Linux Kernel

``` /peta_zybo/$ petalinux-create -t modules --name <name_of_module> --enable ```

For this example, we will be using the module named "waffles", this is arbitrary, it can be anything within reason

``` /peta_zybo/$ petalinux-create -t modules --name waffles --enable ```


peta_zybo/project-spec/meta-user/recipes-modules
