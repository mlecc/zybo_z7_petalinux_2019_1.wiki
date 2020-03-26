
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

``` ~/zybo_z7_petalinux_2019_1/peta_zybo/$ cp ../vivado/base/base.sdk/base_wrapper.hdf .
``` ~/zybo_z7_petalinux_2019_1/peta_zybo/$ petalinux-config --get-hw-description=./ ```





