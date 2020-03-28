
The folder structure should be as follows:

<ul>
  <li>zybo_z7_petalinux_2019_1/
    <ul>
      <li>vivado/</li>
      <li>peta_zybo/</li>
    </ul>
  </li>
</ul>

#### Create a Petalinux Project
The petalinux-create command creates the petalinux project in the directory specified by project_name, and will use the *zynq* template since we are working with a Zybo, which has the Zynq-7000

``` $ petalinux-create -t project -n <project_name> --template zynq ```

For this tutorial, the project name will be peta_zybo, in the top level dir, execute the following:

``` ~/zybo_z7_petalinux_2019_1/$ petalinux-create -t project -n peta_zybo --template zynq ```
``` ~/zybo_z7_petalinux_2019_1/$ cd peta_zybo ```

I typically like to copy the hw description file into the petalinux directory to minimize any areas for error within the petalinux tools, paths always become an issue, especially relative paths. 

We need to copy over the HW description file. This should already happen in a previous step but, make sure that the HW def file is exported to the SDK, In Vivado *File->Export->Export Hardware* and make sure to check the *Include Bitstream* box.

``` ~/zybo_z7_petalinux_2019_1/peta_zybo/$ cp ../vivado/base/base.sdk/base_wrapper.hdf ./ ```
``` ~/zybo_z7_petalinux_2019_1/peta_zybo/$ petalinux-config --get-hw-description=./ --silentconfig```

At this point petalinux is configured with the Vivado HW base design, everything from here forward is linux centric, petalinux tools will now build the linux kernel and bootloader, and generate necessary First Stage BootLoader (FSBL), device tree, and image files.

Please remember, this is NOT configured for an SD card, this is intentionally done this way because I believe the SD card should be used when the design is in a more final stage, otherwise we will be continuously messing with the SD card.

To begin the building process execute the following:

``` petalinux-build ```

And that's it! This shouldn't take but a couple of minutes, since its a minimal design.

Once it is finished building everything, connect the Zybo, make sure the jumper is in JTAG mode, and boot linux over JTAG. I have noticed various issues using the *-PREBUILT* construct, something where it just hangs on loading, so I found this following command works the best:

``` petalinux-boot --jtag --fpga --bitstream images/linux/system.bit --v --kernel ```


### Important locations
Location of all kernel-source module source code

<peta_top_dir>/build/tmp/work-shared/plnx-zynq7/kernel-source/drivers

<peta_top_dir>/project-spec/meta-user/

scp $(find ./ -name "*waffles.ko") root@192.168.200.54:/home/root



