

Petalinux creates a template of a module for you automatically, as well as all auxiliary files necessary to build the module and include it in the Linux Kernel

``` peta_zybo/$ petalinux-create -t modules --name <name_of_module> --enable ```

For this example, we will be using the module named "waffles", this is arbitrary, it can be anything within reason

``` peta_zybo/$ petalinux-create -t modules --name waffles --enable ```

Petalinux has created a skeleton template code for the waffles module. It is a simple hello world type of linux kernel program. Let's build the kernel with the new module and see if we can verify its operation. 

``` peta_zybo/$ petalinux-build ```

Once it has successfully completed, the module will be built and inserted into the linux kernel. There are two ways to test the kernel, reprogram the FPGA or use SCP to transfer the kernel to the ZYBO

If you are unsure where the kernel driver is located, lets use the find command!

Navigate to the top level Petalinux project directory (peta_zybo)

```  peta_zybo/$ find ./ -name "*.ko"  ```

Or to be even more specific

```  peta_zybo/$ find ./ -name "*waffles.ko"  ```

This should display a bunch of modules, what we are interested in is (keep in mind, the 4.19.0.xxx may be different):

``` peta_zybo/build/tmp/sysroots-components/plnx_zynq7/waffles/lib/modules/4.19.0-xilinx-v2019.1/extra/waffles.ko ```


If the Zybo is still booted with Linux, get the ip address using the ifconfig

``` root@peta_zybo:~# ifconfig ```

Using SCP, transfer the kernel module over to the Zybo
``` scp ./build/tmp/sysroots-components/plnx_zynq7/waffles/lib/modules/4.19.0-xilinx-v2019.1/extra/waffles.ko root@192.168.200.54:/home/root ```

List currently loaded modules using lsmod, don't worry about any messages regarding tainting the kernel

```  
root@peta_zybo:~# lsmod  
    Not tainted  
uio_pdrv_genirq 16384 0 - Live 0xbf000000  
```

### Load the waffles kernel module

```  
root@peta_zybo:~# modprobe waffles  
waffles: loading out-of-tree module taints kernel.  
<1>Hello module world.  
<1>Module parameters were (0xdeadbeef) and "default"  
```  

### To un-load the module
```  
root@peta_zybo:~# rmmod waffles
Goodbye module world.  
``` 


### Modify kernel code

After the module template code is generated let's go see where it is located.

Whenever we are making changes, all user created content goes in the *project_spec* directory.

The kernel module files are located in the following location with the <petalinux_top_dir> set as peta_zybo:

``` <petalinux_project_top_dir>/project-spec/meta-user/recipes-modules ```

``` peta_zybo/project-spec/meta-user/recipes-modules ```

List the contents of the waffles module

``` peta_zybo/$ ls project-spec/meta-user/recipes-modules/waffles/files ```

In your favorite text editor, open the kernel module c file *waffles.c*

``` peta_zybo/$ vim project-spec/meta-user/recipes-modules/waffles/files/waffles.c ```


