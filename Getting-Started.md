
***

### Prerequisites
- Knowledge of Linux ( This tutorial was developed on a host machine using Ubuntu 18.04
- Knowledge of how to use Vivado, build a basic block design project
- Vivado and Petalinux versions used for this guide is 2019.1 ( vivado and petalinux versions must match! )
- This has not been tested with other versions of Vivado and petalinux, but as long as the versions match, everything should be the same....until Vitis! We will save that for another tutorial

*(please note that the download filename may be different)*

### Vivado 2019.1
- Download Vivado 2019.1 ( make sure to include the SDK )
``` https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2019-1.html ```  
- Install Vivado
``` $ sudo chmod +x  Xilinx_Vivado_SDK_Web_2019.1_0524_1430_Lin64.bin ```
  
``` $ sudo ./Xilinx_Vivado_SDK_Web_2019.1_0524_1430_Lin64.bin ```

### Petalinux 2019.1
- Download Petalinux 2019.1

```https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/2019-1.html ```  

Change permissions of the installer
``` sudo chmod +x petalinux-v2019.1-final-installer.run ``` 
 
Make a directory in the /opt for petalinux, the name does not matter, I chose "plnx_2019.1" because its useful
``` $ sudo mkdir /opt/plnx_2019.1 ```

Move the installer to the directory created in the previous step
``` $ sudo mv petalinux-v2019.1-final-installer.run ```

Since the /opt folder requires root permissions, and you don't want to install as root, change the ownership of the petalinux directory
``` $ sudo chown $USER:$USER -R /opt/plnx_2019.1 ```

Run the installer
``` $ ./petalinux-v2019.1-final-installer.run ```

### Setup Environment
I prefer to create aliases for everything, again, my preference.

Create an alias in ~/.bashrc
Open ~/.bashrc with your favorite text editor
``` $ vim ~/.bashrc ```

Add the following lines to create an alias to setup vivado and petalinux

``` alias setup_vivado_2019_1="source /tools/Xilinx/Vivado/2019.1/settings64.sh" ```  
``` alias setup_petalinux_2019_1="source /opt/plnx_2019.1/settings.sh" ```

Close the editor, and source bashrc to add the aliases to your environment (you can also just open a new terminal window)
``` $ source ~/.bashrc ```

In a terminal window, execute the aliases you just created to setup the environment
``` $ setup_vivado_2019_1 && setup_petalinux_2019_1 ```






Have fun :)

***
Maintainers: 

Matt Leccadito <leccaditomt@gmail.com> 