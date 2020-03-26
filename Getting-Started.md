The following guide will help you get started with your custom kernel driver development

In my eternal journey of life exploring FPGAs and mastering every aspect that I can I have been diving into developing a system to take advantage of multi-core processing. Looking through all of the Documentation that Xilinx provides, I have implemented just about every example design provided (albeit just about everything is from years ago).

The most helpful resources probably come from [UG1078]<https://www.xilinx.com/support/documentation/application_notes/xapp1078-amp-linux-bare-metal.pdf>

*Please be advised* This guide will be using practices that I have developed over years of working with the Xilinx toolset and my own experience with Linux. Many of the file path locations that I use are my own personal decisions, e.g if you prefer to install petalinux or vivado in different directories, be my guest, I will be sharing my workflow and providing tips to hopefully make everyone love FPGAs!!! If only....ok now for the fun stuff!

If you have a better way of performing a task, please feel free to reach out to me and let me know! 

I am not perfect so please give constructive criticism!
***

### Prerequisites
- Knowledge of Linux ( This tutorial was developed on a host machine using Ubuntu 18.04
- Knowledge of how to use Vivado, build a basic block design project
- Vivado and Petalinux versions used for this guide is 2019.1 ( vivado and petalinux versions must match! )
- This has not been tested with other versions of Vivado and petalinux, but as long as the versions match, everything should be the same....until Vitis! We will save that for another tutorial

### Vivado 2019.1
- Download Vivado 2019.1 ( make sure to include the SDK )
``` https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2019-1.html ```  
- Install Vivado
``` $ sudo chmod +x  ```  

### Petalinux 2019.1
- Download Petalinux 2019.1
```https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/2019-1.html```  
``` sudo chmod +x petalinux-v2019.1-final-installer.run ```  
``` sudo mv petalinux-v2019.1-final-installer.run ```

### 


```bash
auto eth0
iface eth0 inet static
  address 192.168.137.2
  netmask 255.255.255.0
  gateway 192.168.137.1
  dns-nameservers 8.8.8.8
```

Be sure to set your hosts IP address to `192.168.137.1`.

### Connection
Put the SD card back in your embedded platform, connect it to your host computer and determine the device by looking in the `/dev` folder.
Make a serial connection to it using socat: 

```bash
sudo socat - /dev/ttyUSB1,rawer,b115200,crnl
```

`rawer` makes terminal pass input and output almost unprocessed and turns off echo, `b115200` sets the baudrate to 115200 and `crnl` sets up correct line termination.

Now you should have a serial connection to your target device, where `bash` commands can be issued.

### Changing Shell 
As default the Linux installation uses `sh` shell. 
Many prefer the `bash` shell as it provides useful features such as tab completion and command history.
Changing to the `bash` shell is done and specifying it as login shell is done:

```bash
chsh -s /bin/bash
```

### Creating a new User

It is not advisable to run all commands as root, so we will create a new user and add it to the `sudo` group:

```bash
useradd -m -d /home/<user> <user>
passwd <user>
adduser <user> sudo
login <user>
```

### SSH

 `openssh-client` is installed on the device and the device can now be reached from your host computer by connecting the Ethernet cable (remember to have same IP address range) and running:

```bash
ssh <user>@192.168.137.2
```

Now you should have access to your platform.
Have fun :)


***
Maintainers: 

Thomas Søndergaard Christensen <thsc@mmmi.sdu.dk> 