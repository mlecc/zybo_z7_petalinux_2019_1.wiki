

Petalinux creates a template of a module for you automatically, as well as all auxiliary files necessary to build the module and include it in the Linux Kernel

``` peta_zybo/$ petalinux-create -t modules --name <name_of_module> --enable ```

For this example, we will be using the module named "waffles", this is arbitrary, it can be anything within reason

``` peta_zybo/$ petalinux-create -t modules --name waffles --enable ```

After the module template code is generated let's go see where it is located.

Whenever we are making changes, all user created content goes in the *project_spec* directory.

The kernel module files are located in the following location with the <petalinux_top_dir> set as peta_zybo:

``` <petalinux_project_top_dir>/project-spec/meta-user/recipes-modules ```

``` peta_zybo/project-spec/meta-user/recipes-modules ```

List the contents of the waffles module

``` peta_zybo/$ ls project-spec/meta-user/recipes-modules/waffles/files ```

In your favorite text editor, open *waffles.c*
``` peta_zybo/$ vim project-spec/meta-user/recipes-modules/waffles/files/waffles.c ```


