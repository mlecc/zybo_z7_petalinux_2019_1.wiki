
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
``` $ sudo chmod +x  Xilinx_Vivado_SDK_Web_2019.1_0524_1430_Lin64.bin```  

### Petalinux 2019.1
- Download Petalinux 2019.1
```https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/2019-1.html```  
``` sudo chmod +x petalinux-v2019.1-final-installer.run ```  
``` sudo mv petalinux-v2019.1-final-installer.run ```


### SSH

 `openssh-client` is installed on the device and the device can now be reached from your host computer by connecting the Ethernet cable (remember to have same IP address range) and running:

```bash
ssh <user>@192.168.137.2
```

Now you should have access to your platform.
Have fun :)


***
Maintainers: 

Matt Leccadito <leccaditomt@gmail.com> 